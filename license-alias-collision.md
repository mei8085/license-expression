# 许可词典同名/别名冲突分析

针对 `license-expression` 库：当供应商许可词典注册**同名条目**或**互为别名的条目**时，解析器如何处理冲突、在哪里会"悄悄选一个而掩盖歧义"、以及发布词典前可阻断的诊断。

分析基于实证验证（构造冲突词典调用 `validate_symbols` / `Licensing` 并观察行为）。

## 1. 词典注册与冲突传播路径

```
Licensing(symbols)
  └─ as_symbols(symbols)                     # 字符串 → LicenseSymbol
  └─ validate_symbols(symbols)               # ← 唯一的冲突自检点 (__init__.py:280)
  │     errors 非空 → raise ValueError        # ← 阻断点 (__init__.py:290)
  └─ self.known_symbols = {key: symbol}      # __init__.py:294
  └─ self.known_symbols_lowercase = {...}    # __init__.py:297（后者静默覆盖前者）
  └─ get_advanced_tokenizer()                # __init__.py:615
        └─ Trie.add(key/alias → symbol)      # _pyahocorasick.py:101（重复 add 静默覆盖）
```

关键结论：**`validate_symbols` 是唯一的防线**。它之后的一切数据结构（小写映射、Aho-Corasick 自动机）对冲突都是"后注册者静默胜出"，不产生任何诊断。

## 2. 符号自检：`validate_symbols`（`__init__.py:1649`）

逐个 symbol 检查，返回 `(warnings, errors)`。实测行为：

| 场景 | 结果 | 级别 |
|---|---|---|
| 重复 key（大小写不敏感，如 `MIT` 与 `mit`） | `Invalid duplicated license key: 'mit'.` | **error** |
| 同一别名指向两个 key（`gpl-2.0` 与 `gpl-2.0-plus` 都声明别名 `GPLv2`） | `Invalid duplicated alias pointing to multiple keys: gplv2 point to keys: 'gpl-2.0-plus'.` | **error** |
| 别名 == 另一 symbol 的 key（`apache` 的别名 `Apache-2.0` 撞上 `apache-2.0` 条目） | 同上，按跨 key 别名冲突报错 | **error** |
| 别名是保留字（`and`/`or`/`with`） | `Invalid aliases: an alias cannot be an expression keyword...` | **error** |
| key 是保留字 | `Invalid key: a key cannot be an expression keyword...`（且 `LicenseSymbol.__init__` 单独也会拒绝） | **error** |
| 重复 exception key | `Invalid duplicated license exception key: ...` | **error** |
| 同一 key 内重复/空别名（`aliases=["MIT", "mit "]`） | 仅归入 `warning_dupe_aliases`，**不阻断** | warning（设计意图） |
| 别名 == 自身 key（`mit` 的别名 `MIT`） | 完全正常，无输出 | 无 |

实现要点：

- **别名==他人 key 能被捕获**，是因为每个 symbol 的小写 key 会被强制加入自己的别名集合再参与唯一性检查（`__init__.py:1715` 的 `aliases.add(keyl)`），于是 key 与别名在同一命名空间 `seen_aliases` 里查重。
- 别名校验前做了规范化：`" ".join(alias.lower().strip().split())`（`__init__.py:1705`），大小写和多余空格的变体视为同一别名。
- 跨 key 冲突判定在 `__init__.py:1722-1724`：`seen_aliases` 已存有该别名且指向**不同** keyl 才记为 `dupe_aliases`；指向同一 key 的重复别名被明确豁免（注释 line 1718-1719）。

### 自检实现中的两个缺陷

1. **`warnings` 永远为空列表**（`__init__.py:1766-1768`）：

   ```python
   warnings = []
   for dupe_alias in sorted(dupe_aliases):      # ← 遍历的是 error 集合 dupe_aliases
       errors.append(f"Duplicated or empty aliases ignored ...")  # ← 且追加到 errors
   ```

   收集好的 `warning_dupe_aliases`（同 key 重复/空别名）从未被消费；反而在**已存在跨 key 冲突**时，向 `errors` 追加一条把别名字符串误称为 "license key" 的误导性消息。后果：良性重复别名的提醒完全丢失，而真正的冲突消息被一条噪声消息稀释。

2. **冲突消息只列出后注册的 key**：`dupe_aliases[alias].append(key)` 只记录后出现的 key，首个持有该别名的 key（在 `seen_aliases[alias]` 里）不出现在消息中（`__init__.py:1746-1751`）。排查词典时需要人工反查第一个条目。

## 3. 阻断点：`Licensing.__init__`（`__init__.py:278-291`）

```python
warns, errors = validate_symbols(symbols)
...
if errors:
    raise ValueError("\n".join(warns + errors))
```

- `errors` 非空**总是**抛 `ValueError`，与 `quiet` 无关（`quiet` 只控制是否打印，实测 `quiet=True` 同样抛出）。这就是"发布词典前可阻断"的机制：词典只要带冲突就无法构造 `Licensing`，更无法进入解析。
- `get_scancode_licensing()` / `get_spdx_licensing()` / `load_licensing_from_license_index()` 都经过此构造器，因此 JSON 词典索引同样在加载时被阻断。
- 已验证随库 vendored 的 `scancode-licensedb-index.json`（2579 条）在 SPDX 命名空间（`spdx_license_key` + `other_spdx_license_keys`）无任何冲突，两种加载方式均成功。

## 4. 词法匹配层：若绕过自检，冲突被静默掩盖

自检之后没有任何结构会再次报警：

- **Trie/自动机**（`_pyahocorasick.py:101-136`）：`Trie.add` 文档明确写道 "If the tokens_string already exists in the Trie, its value is **replaced**"。词条先经 `get_tokens` 小写化（`_pyahocorasick.py:649`），所以 `GPLv2` 与 `gplv2` 落到同一节点。实测：先后 `add("gplv2", A)`、`add("GPLv2", B)` 后查询返回 B——**后注册者静默胜出**，解析结果取决于词典条目顺序。
- **`known_symbols_lowercase`**（`__init__.py:297`）：dict 推导式对大小写冲突同样后者覆盖前者，`simple_tokenizer`（`__init__.py:702`）用它查表。
- **`get_advanced_tokenizer`**（`__init__.py:638-647`）：先加 key 再加别名，若别名与他人 key 冲突，别名会覆盖先注册的 key 节点——不仅选错符号，还会让被覆盖的 key 再也无法识别。

因此"解析器不能悄悄选择一个"的保证完全依赖第 2、3 节的构造期阻断；任何绕过 `Licensing.__init__` 直接构建 tokenizer 的做法都会重新引入静默覆盖。

## 5. 规范输出：别名只影响识别，不影响输出

- 词法命中时 token 的 `value` 是**符号对象本身**而非别名串（`__init__.py:640, 647`），`render('{symbol.key}')` 一律输出规范 key。实测：`Licensing([LicenseSymbol("mit", aliases=["Expat"])])` 解析 `"expat and MIT"` → `mit AND mit`，两个不同写法归一到同一规范 key。
- 这意味着只要别名唯一，规范化是确定性的；反之，若冲突被静默覆盖，同一输入表达式在不同词典注册顺序下会规范成**不同的 key**，且无任何错误提示——这正是必须阻断的歧义。

## 6. 发布词典前可阻断的诊断清单

在词典发布流水线（CI）中执行，任一失败即阻断：

1. **构造即校验**：用词典直接 `Licensing(symbols)`（或 `load_licensing_from_license_index`），`ValueError` 即失败。这是最简且与库行为完全一致的检查。
2. **细分诊断**：调用 `validate_symbols(symbols)`，断言：
   - `errors == []` —— 覆盖重复 key、跨 key 别名冲突、别名==他人 key、保留字 key/别名、重复 exception key；
   - （修复缺陷 1 后）`warnings == []` —— 同 key 重复/空别名也应清理后再发布。
3. **建议的修复**（让诊断更可用）：
   - `__init__.py:1766-1768`：改为遍历 `warning_dupe_aliases` 并追加到 `warnings`，使良性重复别名以 warning 呈现而非静默丢弃；
   - `__init__.py:1746-1751`：冲突消息中同时列出 `seen_aliases[alias]`（首个持有者）与后续冲突 key，便于定位词典中两个条目。

## 7. 与正常唯一别名的区别

| 情形 | 判定 | 说明 |
|---|---|---|
| 别名全局唯一（规范化后） | ✅ 正常 | 识别走别名，输出走规范 key，行为确定 |
| 同一 key 重复声明同一别名 / 空别名 | ✅ 正常（warning 级） | 指向同一符号，无歧义；当前因缺陷 1 连 warning 也不可见 |
| 别名 == 自身 key 的大小写/空格变体 | ✅ 正常 | 被 `aliases.add(keyl)` 吸收，天然幂等 |
| 别名 == **另一** key 或其别名 | ❌ 冲突（error，阻断） | 同一写法会规范成两个不同 key，歧义 |
| key 大小写变体重复（`MIT`/`mit`） | ❌ 冲突（error，阻断） | 词法层大小写不敏感，二者不可共存 |
| key/别名为 `and`/`or`/`with` | ❌ 冲突（error，阻断） | 否则会覆盖自动机中的关键字节点，破坏整个语法 |
