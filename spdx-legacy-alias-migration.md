# SPDX 与 ScanCode 词表迁移分析：缺失 SPDX 键如何改变规范化结果

本文基于 `src/license_expression/__init__.py` 的实现，比较同一份物料清单（BOM）中的
许可证表达式在 ScanCode 词表与 SPDX 词表下建立索引、输出规范键的差异，解释弃用别名
（deprecated alias）与例外标记（`is_exception`）的不同语义，并给出不丢失原始审计
语义的迁移边界。

## 1. 两套词表的索引建立过程

两条加载路径共用同一份 vendored 索引 `data/scancode-licensedb-index.json`
（2579 条记录），但在 `build_*_licensing()` 处开始分叉：

### ScanCode 路径（`build_licensing`，`__init__.py:876`）

```python
lics = [{
    "key": l.get("license_key", ""),          # ScanCode 自有键，如 "gpl-2.0"
    "is_deprecated": l.get("is_deprecated", False),
    "is_exception": l.get("is_exception", False),
} for l in license_index]
```

- 每条记录都进入词表，**不过滤**：2579 条全部成为已知符号。
- 不携带 `aliases`，因此每个符号只有自己的键（外加小写形式）可被识别。

### SPDX 路径（`build_spdx_licensing`，`__init__.py:892`）

```python
lics = [{
    "key": l.get("spdx_license_key", ""),                # SPDX 规范键，如 "GPL-2.0-only"
    "aliases": l.get("other_spdx_license_keys", []),     # 旧 SPDX id / LicenseRef 等
    "is_deprecated": l.get("is_deprecated", False),
    "is_exception": l.get("is_exception", False),
} for l in license_index
if l.get("spdx_license_key")]                            # ← 关键过滤
```

- 以 `spdx_license_key` 为主键，`other_spdx_license_keys` 降级为别名。
- **`if l.get("spdx_license_key")` 会把没有 SPDX 键的记录整条丢弃**。当前索引中有
  132 条这样的记录（多为 ScanCode 专有或已弃用条目，如 `aladdin-md5`、
  `agpl-3.0-bacula`），结果 SPDX 词表只有 2447 个符号。

### 共同的索引结构（`Licensing.__init__`，`__init__.py:294-300`）

两条路径最终都构建：

- `known_symbols`：规范键 → 符号（大小写敏感，用于 `unknown_license_keys` 等查询）；
- `known_symbols_lowercase`：小写键 → 符号（供 `simple_tokenizer` 使用）；
- `advanced_tokenizer`：Aho-Corasick 自动机（`get_advanced_tokenizer`，
  `__init__.py:615`），把每个符号的**规范键和全部别名**（空白归一化后、匹配时
  忽略大小写）都注册进去，命中后统一映射回同一个符号对象。

因此索引期的差异只有两点：**SPDX 路径丢弃无 SPDX 键的条目**；**SPDX 路径为保留
条目注册了别名**，ScanCode 路径没有别名。

## 2. 输出规范键的过程

解析时，高级分词器把输入文本匹配到符号对象，`render('{symbol.key}')` 输出的是
**符号的规范键**，而非输入原文。同一条表达式在两套词表下的实测结果：

```
输入: gpl-2.0 and aladdin-md5 or GPL-2.0 WITH Classpath-exception-2.0

SPDX     -> (GPL-2.0-only AND aladdin-md5) OR GPL-2.0-only WITH Classpath-exception-2.0
             unknown: ['aladdin-md5']
ScanCode -> (gpl-2.0 AND aladdin-md5) OR gpl-2.0 WITH classpath-exception-2.0
             unknown: []
```

差异的三个来源：

1. **别名改写**：SPDX 词表中 `GPL-2.0`（SPDX 已弃用的旧 id）是
   `gpl-2.0` 记录的 `other_spdx_license_keys` 之一，命中后被改写为规范键
   `GPL-2.0-only`。ScanCode 词表没有别名，`gpl-2.0` 原样输出。
2. **缺失键降级为未知符号**：`aladdin-md5` 在 SPDX 词表中不存在（该记录无
   `spdx_license_key` 被过滤），解析器通过 `build_symbols_from_unknown_tokens`
   （`__init__.py:911`）把它包装成一个**即席 LicenseSymbol**，键就是原文、
   大小写保持输入原样。它不会报错（除非 `validate=True`），但
   `unknown_license_keys()` 会列出它——这正是"缺少 SPDX 键改变规范化结果"的
   机制：同一个键从"已知、可校验、参与规范输出"变成"未知、原样透传"。
3. **大小写**：已知符号输出词表中的规范大小写（`Classpath-exception-2.0`）；
   未知符号保留输入大小写，同一许可证在不同 BOM 中可能输出不同写法。

## 3. 弃用别名与例外标记的差异

### 弃用（`is_deprecated`）是纯元数据，别名才是迁移机制

- `is_deprecated` 被读入 `LicenseSymbol`（`__init__.py:1265`），但**解析、校验、
  渲染的任何路径都不消费它**（全库仅构造处引用）。弃用符号照常解析、照常通过
  `validate()`，不会降级为未知，也不会触发警告。
- 真正的"弃用迁移"发生在 SPDX 路径的**别名**上：SPDX 弃用的旧 id
  （如 `GPL-2.0`、`GPL-2.0+`）被放进 `other_spdx_license_keys`，解析时被静默
  改写为替代键（`GPL-2.0-only`、`GPL-2.0-or-later`）。这是一次**有损的语义
  合并**：`GPL-2.0` 在 SPDX 2.0 时代语义上是"only 或 later 未指明"，规范化后
  被确定性地解释为 `GPL-2.0-only`，原始的歧义信息丢失。
- ScanCode 路径不做这种合并：`gpl-2.0` 与 `gpl-2.0-only` 是不同符号，
  弃用状态只作为符号属性保留，供下游自行判断。

### 例外标记（`is_exception`）参与语法校验

`is_exception` 与 `is_deprecated` 不同，它在 `strict=True` 时是**硬约束**
（`replace_with_subexpression_by_license_symbol`，`__init__.py:1018`）：

- 左侧是例外 → `PARSE_INVALID_EXCEPTION`（101）；
- `WITH` 右侧不是例外 → `PARSE_INVALID_SYMBOL_AS_EXCEPTION`（102），实测
  `spdx.parse('MIT WITH Apache-2.0', strict=True)` 抛出 `ExpressionParseError`；
- 非 strict 模式下不检查，`MIT WITH something-unknown` 也能解析成
  `LicenseWithExceptionSymbol`。

两套词表的 `is_exception` 来自同一份索引、取值一致，因此例外校验行为在迁移中
不变；但注意 `LicenseSymbol.__eq__`/`__hash__` 以 `(key, is_exception)` 为同一性
（`__init__.py:1277-1296`），同一字符串在两侧词表中若一侧被过滤成未知符号
（`is_exception` 默认为 False），与词表内 `is_exception=True` 的同名符号**不相等**，
会影响表达式等价性比较（`is_equivalent`）和去重。

## 4. 不丢失原始审计语义的迁移边界

迁移的安全边界可以归纳为"哪些信息在规范化中不可逆"，对应以下规则：

1. **永远保留原始表达式字符串**。`render('{symbol.key}')` 的输出是规范化的、
   有损的（别名改写、大小写改写、未知键透传混在一起）。审计记录必须以原文为准，
   规范化结果只能作为派生字段，并标注所用词表（`spdx`/`scancode`）及索引版本
   （vendored 索引会随版本更新，同一原文跨版本可能规范出不同结果）。
2. **先对 132 条无 SPDX 键的记录建立显式映射，再切换词表**。这些键在 SPDX 词表
   中会静默降级为未知符号：不报错、不参与 `validate()` 校验、以输入原样输出。
   迁移前应扫描存量 BOM，凡 `unknown_license_keys()` 非空的表达式，为每个未知键
   决定目标（对应的 `LicenseRef-scancode-*` 键、另一个 SPDX 键，或保留为
   ScanCode 键并继续用 ScanCode 词表解析），而不是让分词器即兴处理。
3. **把弃用别名改写当作语义变更来审计，而不是格式变更**。`GPL-2.0` →
   `GPL-2.0-only` 这类改写改变了授权范围的含义。迁移边界应设在"只接受键的
   重命名、不接受语义合并"：对 `other_spdx_license_keys` 中非大小写/空白变体的
   别名（尤其是 SPDX 弃用 id），保留"原文 → 规范键"的映射表供审计回溯；
   需要保留"only-or-later 未指明"语义的场景不应走 SPDX 规范化。
4. **例外侧边界：`WITH` 右侧必须来自词表且 `is_exception=True`**。迁移时用
   `strict=True` 全量校验存量表达式；对因键缺失而从"已知例外"降级为"未知符号"
   （`is_exception=False`）的条目，strict 校验会从通过变为失败——这类失败是
   词表覆盖问题，不是表达式问题，应归入第 2 条的映射清单处理。
5. **等价性比较不可跨词表**。符号同一性依赖 `(key, is_exception)`，同一表达式
   在两套词表下解析出的符号树不可直接做 `is_equivalent`/`contains` 比较；跨词表
   对比必须先统一规范化到同一词表，或回退到原始字符串层面比对。

一句话总结：这套实现里，SPDX 迁移的风险不在解析器而在词表裁剪——
`build_spdx_licensing` 的过滤和别名改写是静默的，只有显式的未知键清单和
原文存档能把审计语义完整带过迁移边界。
