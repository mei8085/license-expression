# custom-license-location.md

## 供应链审计中的三类许可名称边界：分词优先级、未知片段保留与原文位置对应

- **对象代码**：`license-expression` 30.4.4（工作区分支 `task/851`，快照提交 `2efada2`，含合并 PR #126「Fix validate() to report errors for invalid SPDX expressions with trailing operators」）
- **核心实现**：`src/license_expression/__init__.py`（1829 行）、`src/license_expression/_pyahocorasick.py`（649 行，纯 Python Aho-Corasick + 重叠裁决）
- **内置数据**：`src/license_expression/data/scancode-licensedb-index.json`（2579 条索引；`get_spdx_licensing()` 据 `spdx_license_key` 构造出 **2447** 个规范符号；`get_scancode_licensing()` 构造 2579 个）
- **验证运行时**：Python 3.12.3 + `boolean.py` 5.0（项目要求 `boolean.py>=4.0`；另在 boolean.py 4.0 上抽查关键边界，行为一致）
- **测试基线**：`PYTHONPATH=src pytest tests/ -q` → **191 passed**；按 `pyproject.toml` 的 `--doctest-modules` 全量运行 → **203 passed**
- **取证方式**：通读实现后，用独立探针逐阶段记录 `Trie.iter` 原始候选 → `filter_overlapping` 后 Token → `build_symbols_from_unknown_tokens` 合并结果 → WITH 折叠结果 → `Licensing.tokenize` 三元组 → `parse()`/`validate()` 产物；所有位置均用 `S[start:end+1] == token.string` 做切片校验。下文每个数字都来自实测输出。

> 审计动机：供应链清单里的许可名称同时落在三种边界上——**登记键/别名边界**、**未登记自由文本边界**、**与运算符/括号/已知名竞争的句法边界**。库的规范化输出（`str(parsed)` / `ExpressionInfo.normalized_expression`）只保留规范键，会抹掉原始表面形式与位置；本报告追踪证据在流水线每一层的存废，并给出「静默映射」与「明确拒绝」的完整判定。

---

## 1. 结论速览

| 名称边界类别 | 实测代表输入 | 分词裁决结果 | 解析 / 规范表达式 | 未知键判定 | 原文可追溯性 |
|---|---|---|---|---|---|
| **A. 登记名边界**（已知 key/alias） | `GPL-2.0 OR mit AND Apache-2.0`（`get_spdx_licensing()`） | 5 个 Token 全部命中登记符号/关键字，最长匹配无竞争 | `GPL-2.0-only OR (MIT AND Apache-2.0)` | `unknown_license_keys=[]`；`validate()` 通过 | 5/5 Token `S[start:end+1]` 与原文逐字相等；表面串保留在三元组 `token_string` 与 `original_expression`，规范键在符号对象 `.key` |
| **B. 自由文本自定义名边界**（未知多词片段） | `Acme   Internal⇥License 2024 AND Vendor Proprietary EULA` | 8 个 `value=None` 原始词元；按 `AND` 分界，连续未知词元合并为 2 个 `LicenseSymbol` | `Acme Internal License 2024 AND Vendor Proprietary EULA`（**大小写保留、空白归一为单空格**） | 两个键均 unknown；`validate()` 明确返回 `Unknown license key(s): …`，`normalized_expression=None` | 原始词元位置全部精确；合并符号跨度 `[0,27]`、`[33,55]` 覆盖原文，但合并串与原始切片在多空白/制表符处**不逐字相等**（`slice_exact=False`） |
| **C. 竞争/句法边界**（关键字、重叠别名、后缀、括号） | `The GNU GPL 20 or later or MIT`（自定义登记含长短重叠别名） | AC 先产出 8 个候选（含被包含的短别名 `The GNU GPL 20` 与经 fail 链产出的内部 `or`）；重叠过滤按「最长、最左、包含丢弃」只留长别名 | `GPL-2.0+ OR MIT` | `unknown_license_keys=[]`；`validate()` 通过 | 被压制候选可在 `Trie.iter(include_unmatched=True)` 层观察到；语法拒绝时异常携带 `error_code/position/token_string` |

两个审计最关心的判定：

1. **会静默映射成已知许可的输入**（解析不报错、规范化后表面名称消失）：
   - 任意大小写变体的登记键：`mit`/`MiT` → `MIT`；`apache-2.0` → `Apache-2.0`（匹配大小写折叠，`_pyahocorasick.py:649`）。
   - 登记别名，尤其是 SPDX 历史/短名：`GPL-2.0`、`GPL 2.0`、`LicenseRef-GPL-2.0` → `GPL-2.0-only`；`LGPL-2.1` → `LGPL-2.1-only`；`GPL-2.0+` → `GPL-2.0-or-later`（实测）。
   - **本身包含运算符单词的多词别名**：登记 `The GNU GPL 20 or later` 后，其中的 `or` 被吸收进许可名，不会被当作操作符（实测 → `GPL-2.0+`）。
   - 数据驱动的宽别名塌缩：内置 SPDX 构建把 `LicenseRef-MIT-Bootstrap`、`LicenseRef-Apache` 等登记为 `MIT`/`Apache-2.0` 的别名，输入这些看似独立的 `LicenseRef-*` 会**静默规范到宽泛许可**（实测）。
   - 另有一类**非许可映射的静默改写**：同质操作符链尾部的单个悬空 `OR`/`AND` 被 boolean 栈静默丢弃——`MIT OR MIT OR` → `MIT OR MIT`，且 `validate()` 无错误通过（详见 §5.2）。
   - **不会**静默映射的近似输入（安全边界）：`mit2`、字母后缀 `gpl-2.0-plus`、裸 `BSD`（内置 SPDX 索引中无此键/别名）、`LicenseRef-Acme-Internal-1.0` 均原样保留为 unknown；`MIT license2` 这类「别名差一个后缀」则因已知词与未知词相邻而被语法层明确拒绝（code 5），而不是映射到 `MIT`。

2. **会被明确拒绝的输入**（`parse` 抛异常或 `validate()` 回填 `errors`）：
   - 语法：前置/重复操作符（code 6，带精确位置）、相邻符号（code 5）、多余/不配对括号（code 2/4/3）、孤立 `WITH`（库自定义 code 103，带位置）。
   - 尾随操作符的大部分形态：单操作数尾 `A AND`/`A OR` 触发 `AND/OR requires two or more`（`ExpressionError`）；混合优先级尾随（`A AND B OR`）同样被拒——这正是合并 PR #126 新增 `test_validate_trailing_*` 覆盖的情形。
   - 字符集：自定义名含 `, / !` 等白名单外字符 → `LicenseSymbol` 抛 `Invalid license key: the valid characters are…`（`__init__.py:1204,1236-1241`）。
   - 严格 WITH 角色错配：`Apache-2.0 WITH MIT`（右侧不是 exception，code 102，位置 16）、`Classpath-exception-2.0 WITH MIT`（左侧是 exception，code 101，位置 0）——注意 `validate()` 默认 `strict=True`，而 `parse()` 默认 `strict=False`。
   - 未知键：仅在 `parse(validate=True)` 时抛 `Unknown license key(s): …`；`validate()` 不抛异常而是返回 `ExpressionInfo`（`normalized_expression=None` + `errors` + `invalid_symbols`）；裸 `parse()` 对未知自定义许可**有意放行**。
   - 登记期拒绝：把 `and/or/with` 用作 key 或 alias、重复 key、别名跨键指向 → `ExpressionError`/`ValueError`（`__init__.py:1246-1250,1649-1770`）。
   - 两个需要审计工具特别处理的**非受控/怪癖**：`()` 在 boolean.py 4.0/5.0 下抛出未被包装的 `IndexError`（会穿透 `validate()`）；`validate("")`/`validate("   ")` 会得到 `normalized_expression='None'` 且无错误（详见 §6.3）。

---

## 2. 分词流水线与优先级（实现追踪）

### 2.1 五级流水线

```
原始字符串 S (str)
│
├─ Licensing.parse(expression, validate, strict, simple)        __init__.py:476-559
│    ├─ None / 非 str / bytes 守门                              :515-530
│    ├─ 空白串 → 返回 None                                      :532-533
│    └─ tokens = self.tokenize(...) ；super().parse(tokens)     :536-543
│         │
│         └─ Licensing.tokenize                                __init__.py:561-613
│              ├─ simple=True  → simple_tokenizer() 正则         :585-586, 659-705
│              │     正则 (?P<symop>[^\s\(\)]+) | space | lpar | rpar  :125-136
│              │     每个无空白片段独立成符号；已知键按 lowercase 查
│              │     known_symbols_lowercase（只认规范 key，不认 aliases）:672,702-705
│              │
│              └─ simple=False（默认）→ AdvancedTokenizer = Trie :588-589, 615-650
│                   ├─ 建 Trie：先 add 5 个关键字 ( and/or/with/(/) )  :633-634
│                   ├─ 再 add 每个已知 symbol 的 key 与全部 aliases    :638-647
│                   │     Trie.add 内部 get_tokens(s.lower())：
│                   │     按 空白 / ( / ) 切「词元」，整串小写后建词元序列路径
│                   │                                   _pyahocorasick.py:101-136, 645-649
│                   ├─ make_automaton() 建 fail 链                _pyahocorasick.py:230-262
│                   └─ Trie.tokenize → iter() + filter_overlapping()
│                                                               _pyahocorasick.py:377-498
│
│              ├─ build_symbols_from_unknown_tokens(tokens)      __init__.py:911-956
│              │     连续 value=None 的 Token 合并为一个 LicenseSymbol：
│              │     string = " ".join(各原始词元.string)；
│              │     start=首词元.start，end=末词元.end           :932-937
│              ├─ 丢弃纯空白 Token                                :595
│              ├─ replace_with_subexpression_by_license_symbol  :598, 1018-1142
│              │     滑动三元组 (Symbol, KW_WITH, Symbol) →
│              │     LicenseWithExceptionSymbol（跨度= lic.start .. exc.end）
│              │     strict=True 时校验两侧 is_exception 角色
│              └─ yield (token_obj, token_string, pos=token.start)  :601-613
│
└─ boolean.BooleanAlgebra.parse(三元组迭代器)  boolean/boolean.py
     ├─ 相邻符号 → PARSE_INVALID_SYMBOL_SEQUENCE (code 5)
     ├─ 操作符相邻/尾随序列 → PARSE_INVALID_OPERATOR_SEQUENCE (code 6)
     ├─ 括号配对/嵌套 → code 2/4；栈收尾 TypeError → code 3
     └─ AND/OR 节点要求 ≥2 实参（license_expression 子类）→ ExpressionError
```

随后 `parse(validate=True)` 调 `validate_license_keys()`（`__init__.py:556-557,470-474`）；`Licensing.validate()` 则把解析与键校验包成 `ExpressionInfo`（`__init__.py:786-834`）。

### 2.2 分词优先级（裁决顺序）

实测与代码一致的优先级链如下：

- **P1 — 切分边界只有空白与圆括号**。高级分词器的底层正则是 `[^\s\(\)]+`（`_pyahocorasick.py:633-642`）：`- . : + _` 以及 `, / !` 等都属于同一个词元内部字符。因此 `gpl-2.0-plus` 是一个词元，`Acme` / `Internal` 之间靠空格才分成多个词元，`(v2)` 的括号则是独立 Token。
- **P2 — 匹配单位是「小写词元序列」而非字符子串**。Trie 的边是整个空白/括号分隔词元（`Trie.add` 对 key 调 `get_tokens`，`_pyahocorasick.py:119`）。所以登记 `gpl-2.0` 不会在词元 `gpl-2.0-plus` 内部做前缀命中——后者整体进入未匹配分支（实测 `mit2`、`gpl-2.0-plus` 均为 unknown；仓库测试 `tests/test_license_expression.py:306-333` 锁定同一行为）。
- **P3 — 同一终点的多个候选由 `filter_overlapping` 按几何关系裁决**（`_pyahocorasick.py:430-498`）：先 `Token.sort` 按 `(start, -len)` 排序（同起点长者在前，`:566-572`）；**完全包含 → 丢弃被包含者；部分重叠 → 保留更长者，等长保留最左者**（`:480-495`）。这是「最长匹配优先、同长最左优先、包含必弃小」的三级规则。
- **P4 — AC fail 链会产出后缀候选**。`Trie.iter` 在每个终态沿 `match.fail` 产出全部输出（`_pyahocorasick.py:351-364`），还会为「词元已知但路径无输出」补一个 `value=None` Token（`:365-373`）。这些候选全部交给 P3 裁决，因此原始 `iter()` 输出比最终 `tokenize()` 多——见 §3.3 的 I3 候选表。
- **P5 — 未知片段合并以「带 value 的 Token」为界**。`build_symbols_from_unknown_tokens` 遇到任何 `tok.value` 为真的 Token（登记符号、Keyword、括号）就先冲刷累积的未匹配队列（`__init__.py:942-946`）；纯未知连续词元则合并成**一个** `LicenseSymbol`。注意：simple 分词器对未知片段已经直接构造了 `LicenseSymbol`（value 非空，`__init__.py:704`），所以 simple 路径**不发生多词合并**。
- **P6 — WITH 三元组折叠在合并之后、语法解析之前**。`build_token_groups_for_with_subexpression` 用长度 3 的滑动窗口识别 `(LicenseSymbol, KW_WITH, LicenseSymbol)`（`__init__.py:959-1015`）；折叠出的复合符号在 boolean 解析器眼里是**单个 Symbol**，`WITH` 不参与 AND/OR 优先级。
- **P7 — boolean.py 栈式语法裁决**：人类可读优先级为 `括号 > NOT > AND > OR`（README 示例 `GPL-2.0 or LGPL-2.1 and mit` → `GPL-2.0 OR (LGPL-2.1 AND MIT)`）。
- **P8 — 语义/登记校验在最后**：键是否在 `known_symbols`（`__init__.py:450`）、strict WITH 角色、`LicenseSymbol` 字符集与保留字、`validate()` 闸门。

### 2.3 两条分词路径的边界差异（实测）

同一输入在默认高级分词器与 `simple=True` 下结果完全不同：

| 输入（登记含 `MIT` 及别名 `MIT license`、`GPL-2.0+` 及别名 `The GNU GPL 20 or later`） | 高级（默认） | simple |
|---|---|---|
| `MIT license` | 整条别名命中 → 规范符号 `MIT`（位置 0，表面串 `MIT license`） | 两个独立符号 `MIT`@0、`license`@4 → 相邻符号 code 5，`position=4` |
| `The GNU GPL 20 or later` | 整条别名命中 → `GPL-2.0+` | 切成 `The/GNU/GPL/20/or/later`；内部 `or` 仍被识别为操作符@15 → code 5，`position=4`（`GNU`） |
| `MIT AND Custom Name` | `MIT AND` + 合并未知符号 `Custom Name` → 解析成功 | `MIT AND Custom Name` 四个三元组，`Custom`@8 与 `Name`@15 相邻 → code 5，`position=15` |

`combine_expressions()` 内部固定用 `parse(..., simple=True)`（`__init__.py:1818`），所以程序化拼接表达式时名称按「无空格键」对待——审计若复用该函数处理多词自定义名需注意。

---

## 3. 三类输入的逐阶段追踪

### 3.1 类别 A：登记名边界——静默归一与精确位置

**输入 I-A**：`GPL-2.0 OR mit AND Apache-2.0`（长度 29），`Licensing` = `get_spdx_licensing()`。

最终进入 boolean 解析器的 Token 台账（每一行的切片校验均为 `True`）：

| start | end | 原文切片 `S[start:end+1]` | 三元组 `token_string` | Token.value（解析后规范身份） |
|---|---|---|---|---|
| 0 | 6 | `GPL-2.0` | `GPL-2.0` | `LicenseSymbol(key='GPL-2.0-only', aliases=('GPL-2.0','GPL 2.0','LicenseRef-GPL-2.0'))` |
| 8 | 9 | `OR` | `OR` | `Keyword(value='or', type=TOKEN_OR=2)` |
| 11 | 13 | `mit` | `mit` | `LicenseSymbol(key='MIT', aliases=('LicenseRef-MIT-Bootstrap','LicenseRef-MIT-Discord','LicenseRef-MIT-TC','LicenseRef-MIT-Diehl'))` |
| 15 | 17 | `AND` | `AND` | `Keyword(value='and', type=TOKEN_AND=1)` |
| 19 | 28 | `Apache-2.0` | `Apache-2.0` | `LicenseSymbol(key='Apache-2.0', aliases=('LicenseRef-Apache','LicenseRef-Apache-2.0'))` |

- 解析结果：`str(parsed)` = **`GPL-2.0-only OR (MIT AND Apache-2.0)`**（AND 先于 OR 结合，自动加括号仅用于渲染）。
- `license_keys()` = `['GPL-2.0-only', 'MIT', 'Apache-2.0']`；`unknown_license_keys()` = `[]`。
- `validate(I-A)`（默认 `strict=True`）：`normalized_expression='GPL-2.0-only OR (MIT AND Apache-2.0)'`，`errors=[]`，`invalid_symbols=[]`；`original_expression` 逐字保留输入。

**静默映射变体实测**（均经 `get_spdx_licensing()`）：

| 原始表面串 | 规范化结果 | 映射依据 |
|---|---|---|
| `MIT` / `mit` / `MiT` | `MIT` | key 精确 + 匹配双侧小写折叠 |
| `Apache-2.0` / `apache-2.0` | `Apache-2.0` | 同上 |
| `GPL-2.0` | `GPL-2.0-only` | `other_spdx_license_keys` 别名（`build_spdx_licensing`，`__init__.py:892-908`） |
| `GPL 2.0` | `GPL-2.0-only` | 空格形式别名 |
| `GPL-2.0+` | `GPL-2.0-or-later` | 别名（加号形式） |
| `LGPL-2.1` | `LGPL-2.1-only` | 历史短名别名 |
| `Classpath-exception-2.0` | 同名，`is_exception=True` | 例外键 |
| `LicenseRef-MIT-Bootstrap` | `MIT` | **别名塌缩**：数据中被列为 MIT 的 `other_spdx_license_keys` |
| `LicenseRef-Apache` | `Apache-2.0` | 同上 |
| `LicenseRef-GPL-2.0` | `GPL-2.0-only` | 同上 |

**证据存废**：命中时 `Token.value` 直接是登记的 `LicenseSymbol` 对象（解析树复用该对象，而非用表面串重建），所以规范键、`is_exception`、`aliases` 都可从解析树符号反查；而**原始表面串**只存在于 Token 的 `.string`/三元组第二列与 `ExpressionInfo.original_expression`。调用方若只保存 `str(parsed)`，`mit` 的小写证据、`GPL-2.0` 这个历史写法、以及 `LicenseRef-MIT-Bootstrap` 被塌缩成 `MIT` 的事实都会丢失——这正是题目所指的审计风险。位置侧，三元组第三列只有 `start`（`__init__.py:602,613`），`end` 不传给 boolean 解析器；但在 `Licensing.tokenize()` 的完整 Token 层可以拿到 `end`。

### 3.2 类别 B：自由文本自定义名——未知片段保留与合并的位置账

**输入 I-B**：`Acme   Internal⇥License 2024 AND Vendor Proprietary EULA`（长度 56；`Acme` 后 3 个空格，`Internal` 后 1 个制表符）。位置尺：

```
0         1         2         3         4         5
01234567890123456789012345678901234567890123456789012345
Acme   Internal⇥License 2024 AND Vendor Proprietary EULA
```

**Stage 0/1（AC 原始词元 → 重叠过滤后）**：所有自定义词元 `value=None`，且每个词元的 `S[start:end+1]` 都与 `.string` 逐字相等：

| 词元 | start–end | 原文 | value |
|---|---|---|---|
| 1 | 0–3 | `Acme` | None |
| 2 | 7–14 | `Internal` | None（4–6 为三空格） |
| 3 | 16–22 | `License` | None（15 为 tab） |
| 4 | 24–27 | `2024` | None（23 为空格） |
| 5 | 29–31 | `AND` | `Keyword(and, type=1)`（28 为空格） |
| 6 | 33–38 | `Vendor` | None（32 为空格） |
| 7 | 40–50 | `Proprietary` | None（39 为空格） |
| 8 | 52–55 | `EULA` | None（51 为空格） |

**Stage 2（`build_symbols_from_unknown_tokens` 合并）**——这是「未知片段保留」的核心：

| 合并后 Token | start–end（跨度） | `.string` / 新符号 key | `S[start:end+1]` 原始切片 | 切片逐字？ |
|---|---|---|---|---|
| B1 | **0–27**（长度 28） | `Acme Internal License 2024` | `'Acme   Internal\tLicense 2024'` | **否** |
| — | 29–31 | `AND` Keyword | `AND` | 是 |
| B2 | **33–55**（长度 23） | `Vendor Proprietary EULA` | `'Vendor Proprietary EULA'` | 是（原本就是单空格） |

合并实现（`__init__.py:931-937`）用 `" ".join(各词元.string)` 重建字符串，再由 `LicenseSymbol.__init__` 做 `" ".join(key.split())` 空白归一（`__init__.py:1244`）。因此：

- **位置对应关系是「跨度精确、文本归一」**：`start` 取首个未知词元起点、`end` 取末词元终点，跨度覆盖名称在原文中的全部字符（含内部多空白/tab）；但合并 Token 的 `.string` 是单空格重建串，不再等于原始切片。要恢复原始书写，审计侧应使用 `original_expression[start:end+1]`（本例取到 `'Acme   Internal\tLicense 2024'`）。
- 前导/尾随空白不属于合并跨度：`'  Custom License  '` 产生 `Token(2,15,'Custom License')`，原始切片恰为 `'Custom License'`，首尾两个空格（0–1 与 16–17）被排除。
- 同类空白变异实测：`Custom\tLicense` → `Token(0,13)`，归一 key `Custom License`，`slice_exact=False`；`Custom  License` → `Token(0,14)`，同理。

**解析与校验结果**（SPDX 库与空 `Licensing()` 完全相同，因为这些片段都不在任何登记中）：

- `parse(I-B)`（默认不 validate）**成功**：`str(parsed) = 'Acme Internal License 2024 AND Vendor Proprietary EULA'`；`license_keys()` 即两个归一名称；`unknown_license_keys()` = `['Acme Internal License 2024', 'Vendor Proprietary EULA']`。
- `parse(I-B, validate=True)` → 抛 `ExpressionError: Unknown license key(s): Acme Internal License 2024, Vendor Proprietary EULA`。
- `validate(I-B)`（strict 无论 True/False）→ `normalized_expression=None`；`errors=['Unknown license key(s): Acme Internal License 2024, Vendor Proprietary EULA']`；`invalid_symbols` 为两个**归一化后的键**（不是原始多空白写法，也不带位置）。
- 单段自定义 ID `LicenseRef-Acme-Internal-1.0`（字符全在白名单内）同样解析成功、原样保留大小写，`validate()` 以 `Unknown license key(s): LicenseRef-Acme-Internal-1.0` 明确拒绝。

**追溯性评级**：词元级证据强（每片段有精确区间与原文）；符号级证据中等（合并键丢失内部空白原貌、三元组只有起点）；报告级证据完整（`ExpressionInfo.original_expression` 保留全量原始串）。

### 3.3 类别 C：竞争与句法边界——优先级裁决如何决定一个名字的身份

**输入 I-C**：`The GNU GPL 20 or later or MIT`（长度 30），自定义登记：

```python
Licensing([
    LicenseSymbol("GPL-2.0", ["The GNU GPL 20", "GPL-2.0"]),
    LicenseSymbol("GPL-2.0+", ["The GNU GPL 20 or later", "GPL-2.0 or later"]),
    LicenseSymbol("MIT", ["MIT license"]),
])
```

这是「同一字符串中三种边界同时竞争」的最小标本：长别名包含短别名；长别名内部含关键字单词 `or`；其后还有一个真正的操作符 `or`。

**Stage 0 `Trie.iter(include_unmatched=True)` 的全部候选（按产出顺序）**：

| 候选 Token | 区间 | 字符串 | value | 命运（Stage 1 重叠过滤后） |
|---|---|---|---|---|
| c1 | 0–2 | `The` | None（多词路径的非终态边，无输出补位） | 被长别名包含，删除 |
| c2 | 4–6 | `GNU` | None | 同上 |
| c3 | 8–10 | `GPL` | None | 同上 |
| c4 | 0–13 | `The GNU GPL 20` | `GPL-2.0`（短别名终态） | 被 c6 包含（同起点、更短），删除 |
| c5 | 15–16 | `or` | `Keyword(or, type=2)`（经长路径节点的 fail 链指向根上的关键字节点产出） | 与 c6 重叠且更短，删除 |
| c6 | 0–22 | `The GNU GPL 20 or later` | `GPL-2.0+`（长别名终态） | **保留（最长/包含容器）** |
| c7 | 24–25 | `or` | `Keyword(or, type=2)`（独立操作符） | 保留（与 c6 不相交：24 > 22） |
| c8 | 27–29 | `MIT` | `MIT` | 保留 |

**Stage 1 之后**仅剩 `c6 / c7 / c8`；Stage 2/3 无未知合并、无 WITH；最终三元组为：

```
(LicenseSymbol(key='GPL-2.0+'), 'The GNU GPL 20 or later', 0)
(TOKEN_OR=2,                 'or',                        24)
(LicenseSymbol(key='MIT'),    'MIT',                       27)
```

解析结果：**`GPL-2.0+ OR MIT`**；`license_keys=['GPL-2.0+','MIT']`；`unknown=[]`；`validate()` 通过且 `normalized_expression='GPL-2.0+ OR MIT'`。

关键审计含义：

1. **关键字的「身份」由几何优先级决定，而不是词法表 alone**。同一个表面词 `or`，位于已登记长别名跨度内时被裁决为名称的一部分（c5 被压制），位于名称跨度之外时是操作符（c7，位置 24）。若登记了含 `and/or/with` 单词的别名，该单词在别名区间内一律被最长匹配吸收（仓库测试 `tests/test_license_expression.py:2083-2258` 的超长嵌套标本系统验证了这一点，包括登记名 `mitthing with else+` 自身含 `with`）。
2. **重叠别名不产生歧义报错**：长短别名同时登记且文本同时匹配时，`filter_overlapping` 确定性地选最长；短别名仅在单独出现时生效（实测 `The GNU GPL 20` → `GPL-2.0`）。
3. **后缀附着不构成前缀映射**：`MIT` 已登记时输入 `mit2` 仍整体是未知符号 `mit2`（区间 0–3，value=None→新建 `LicenseSymbol('mit2')`）。但 `MIT license2`（登记了别名 `MIT license`，第二词元差一个后缀）的裁决不同：`MIT` 词元命中规范 key（value 非空，成为合并边界），`license2` 成为独立未知符号；两个符号相邻 → boolean 解析器抛 **code 5 `PARSE_INVALID_SYMBOL_SEQUENCE`，`token_string='license2'，position=4`**（实测 `str(e)='Invalid symbols sequence such as (A B) for token: "license2" at position: 4'`）。即「已知词 + 近似别名残片」会以语法错误被拒绝，而不是静默当作自定义名或映射到 `MIT`。
4. **括号永远是语法边界，不是名称字符**：`Acme License (Internal)`（空 Licensing）的台账为 `Acme License`@0、`(`@13（TOKEN_LPAR=4）、`Internal`@14、`)`@22；解析在 `(` 处抛 **code 4 `PARSE_INVALID_NESTING`，position=13**（前一个 Token 是符号而非 `AND/OR/LPAR/NOT`，见 boolean.py parse 的 LPAR 前置检查）。`validate()` 回填 `invalid_symbols=['(']` 与带位置消息。
5. **三种边界混在一个表达式里可能在 WITH 处硬失败**：`MIT OR GPL-2.0 AND Acme Proprietary License (v2) WITH Custom Exception`（长度 70）中，`(v2)` 括号组使 `WITH`（起始位置 **49**）的左邻变成 `)` 而非符号，三元组折叠不成立；孤立 `WITH` 在 `replace_with_subexpression_by_license_symbol` 单 Token 分支抛 **code 103，position=49**（`__init__.py:1048-1053`），`validate()` 得到 `Invalid expression for token: "WITH" at position: 49`、`invalid_symbols=['WITH']`。

**WITH 边界的两种命运**（补充实测）：

- 合法角色 + strict：`GPL-2.0-only WITH Classpath-exception-2.0`（SPDX）折叠为 `LicenseWithExceptionSymbol`，复合 Token 跨度 `0–40`、重建串与原文逐字相等；`validate(strict=True)` 通过，渲染 `GPL-2.0-only WITH Classpath-exception-2.0`。
- 自由文本对：`Custom License with Internal Clause`（空 Licensing）中两个多词未知片段先各自合并（`Custom License`@0–13、`Internal Clause`@20–34），再被折叠成一个 WITH 复合符号；`parse()` 与 `validate(strict=False)` 接受（渲染 `Custom License WITH Internal Clause`，两者仍在 `unknown_license_keys` 中）；但 `validate(strict=True)`（默认）抛 **code 102**：`A plain license symbol cannot be used as an exception in a "WITH symbol" statement. for token: "Internal Clause" at position: 20`，`invalid_symbols=['Internal Clause']`。
- 嵌套字面 `with`：`mit with mitthing with ELSE+` 在登记 `mitthing with else+` 时，内部 `with`@18 的候选被长名（9–27）压制，最终折叠为 `mit WITH mitthing with else+`（复合跨度 0–27，切片逐字相等）；strict 校验因右侧 `is_exception=False` 在位置 9 拒绝。

---

## 4. 三类输入横向对比

| 维度 | A 登记名边界 | B 自由文本自定义边界 | C 竞争/句法边界 |
|---|---|---|---|
| 代表输入 | `GPL-2.0 OR mit AND Apache-2.0` | `Acme   Internal\tLicense 2024 AND Vendor Proprietary EULA` | `The GNU GPL 20 or later or MIT` |
| 需要的 Licensing | `get_spdx_licensing()`（2447 符号） | 任意（SPDX 或空 `Licensing()` 结果相同） | 自定义重叠别名集合 |
| AC 原始候选数 | 5（全部命中） | 8（4+1 关键字+3 片段） | 8（含 3 个路径补位、2 个重叠别名、1 个 fail 链关键字） |
| 重叠过滤后 Token | 5 | 8（Stage2 合并为 3 个逻辑 Token：2 符号 + 1 AND） | 3（长别名 + 操作符 + MIT） |
| `parse()` 是否成功 | 成功 | 成功（未知不阻断） | 成功 |
| 规范表达式 `str(parsed)` | `GPL-2.0-only OR (MIT AND Apache-2.0)` | `Acme Internal License 2024 AND Vendor Proprietary EULA` | `GPL-2.0+ OR MIT` |
| 规范键相对原文的变化 | 大小写归一 + 别名→canonical（`GPL-2.0`→`GPL-2.0-only` 等） | 仅空白归一；大小写与词序保留 | 别名→canonical；被吸收的 `or` 不出现在规范键中（成为名称一部分） |
| `license_keys` | `['GPL-2.0-only','MIT','Apache-2.0']` | `['Acme Internal License 2024','Vendor Proprietary EULA']` | `['GPL-2.0+','MIT']` |
| `unknown_license_keys` | `[]` | 两个自定义名 | `[]` |
| `validate()`（默认 strict） | 通过，`normalized_expression` 有值 | **拒绝**：`Unknown license key(s): …`，`normalized=None` | 通过 |
| 位置对应强度 | 每个规范符号 ↔ 精确原文区间，切片逐字 | 词元级精确；合并符号跨度精确但串被空白归一 | 胜出匹配精确；被压制候选仅在 `iter()` 层可查；错误定位精确到起始 index |
| 原始证据保留点 | `original_expression` + Token.string + 符号对象 aliases | `original_expression` 全量；词元台账；合并跨度需回切原文 | `original_expression` + 各层 Token；异常结构化字段 |
| 审计处置建议 | 可直接采信规范键，但应留表面串/区间台账 | 注册为自定义 `LicenseSymbol(key=稳定ID, aliases=[原始名称…])` 后重跑；或作为 `LicenseRef-*` 外部台账 | 依赖登记质量；重叠别名需评审；语法错误必须回原文定位修正 |

---

## 5. 「静默映射」判定清单

### 5.1 许可名称的静默归一（解析成功、无警告、规范串替换表面串）

| # | 输入形态 | 实测映射 | 触发机制与代码位置 | 审计风险 |
|---|---|---|---|---|
| 1 | 任意大小写 `mit`/`MIT`/`MiT` | → `MIT` | 入树与扫描均 `lower()`（`_pyahocorasick.py:119,304,649`）；value 为登记符号 | 低；但原始大小写不进规范串 |
| 2 | 登记 key 的别名（含空格、历史写法） | 如 `The GNU GPL 20`→`GPL-2.0`、`MIT license`→`MIT` | `get_advanced_tokenizer` 对每个 alias `add_item`（`__init__.py:641-647`） | 中；别名表由调用方/索引决定 |
| 3 | SPDX 历史短名 | `GPL-2.0`→`GPL-2.0-only`、`LGPL-2.1`→`LGPL-2.1-only`、`GPL-2.0+`→`GPL-2.0-or-later` | `build_spdx_licensing` 以 `spdx_license_key` 为主键、`other_spdx_license_keys` 为别名（`__init__.py:892-908`） | 中；规范结果符合 SPDX 当前 ID，但原始标注版本信息被归并 |
| 4 | 含 `and/or/with` 单词的多词别名 | `The GNU GPL 20 or later`→`GPL-2.0+` | 长序列路径 + 最长匹配压制内部关键字候选（§3.3 c5/c6） | 中；同样的词在别处是操作符，边界完全依赖别名登记 |
| 5 | 数据中的 `LicenseRef-*` 别名 | `LicenseRef-MIT-Bootstrap`→`MIT`、`LicenseRef-Apache`→`Apache-2.0`、`LicenseRef-GPL-2.0`→`GPL-2.0-only` | 同 #3，来自 vendored 索引 | **高**：供应链记录里的独立 LicenseRef 身份可能被塌缩到宽泛许可；只看规范串会误判为同一许可 |
| 6 | 用户自定义 `Licensing(symbols=[...])` 的 key/alias | 按用户登记确定性归一 | `Licensing.__init__` 建 `known_symbols`/`known_symbols_lowercase`（`__init__.py:294-297`） | 取决于登记治理；`validate_symbols` 会拒绝重复键/跨键别名/关键字别名（`__init__.py:1649-1770`） |
| 7 | 空白差异（多空格、tab、首尾空格） | 同一规范键 | 词元切分按 `\s+`；合并与 `LicenseSymbol` 归一空白（`__init__.py:1244`） | 低；但合并 Token 串与原文不逐字相等（§3.2） |

**明确不发生静默映射的近似输入**（实测 + 仓库测试）：

- `mit2`（登记 `MIT`）→ 未知符号 `mit2`；`tests/...:297-304` 锁定。
- `gpl-2.0-plus`（仅登记 `gpl-2.0`）→ 未知 `gpl-2.0-plus`；`tests/...:306-315` 锁定 `gpl-2.0-plus` 不被当成 `gpl-2.0`。
- `exception-gpl-2.0`（含已知子串但整词不相等）→ 未知；`tests/...:328-333`。
- 内置 SPDX 库下裸 `BSD`、`LicenseRef-Acme-Internal-1.0` → unknown 原样保留（实测）。
- 大小写折叠**不做 Unicode 长度变换之外的模糊匹配**；没有编辑距离/子串回退。

### 5.2 非许可类静默改写：同质链尾部悬空操作符被丢弃

这是审计中最隐蔽的「静默」行为，来自 `boolean.py` 栈解析的同优先级 no-op 路径（`_start_operation` 中 `prec == op_prec` 时直接返回原 AST，操作符本身不入 AST）：

| 输入（`Licensing([MIT, GPL-2.0-or-later])`） | `parse()` 结果 | `validate()` 结果 |
|---|---|---|
| `MIT OR MIT OR` | **成功** → `MIT OR MIT`（尾 OR 丢弃） | **通过**，`normalized_expression='MIT OR MIT'`，errors=[] |
| `MIT AND MIT AND` | 成功 → `MIT AND MIT`（尾 AND 丢弃） | 通过，归一为 `MIT AND MIT` |
| `GPL-2.0-or-later AND MIT OR`（PR #126 测试用例） | `ExpressionError: OR requires two or more licenses…` | 拒绝，errors 含 `OR`，`invalid_symbols=[整句]` |
| `MIT AND MIT OR` | `ExpressionError: OR requires two or more…` | 拒绝 |
| `MIT OR MIT AND` | `ExpressionError: AND requires two or more…` | 拒绝 |
| `MIT OR` / `MIT AND`（单操作数 + 尾操作符） | `ExpressionError: OR/AND requires two or more…` | 拒绝（PR #126 的 `test_validate_trailing_*` 覆盖此形态） |
| `MIT OR MIT OR OR`（两个尾 OR） | code 6，`position=14`（第二个尾 OR） | 拒绝，`invalid_symbols=['OR']` |
| `MIT AND MIT AND AND` | code 6，`position=16` | 拒绝 |
| `MIT OR MIT WITH` | code 103，WITH `position=11`（分词层孤立 WITH 拦截） | 拒绝，`invalid_symbols=['WITH']` |

仓库现有测试 `test_parse_invalid_expression_drops_single_trailing_or`（`tests/test_license_expression.py:1061-1071`）**明确把 `mit or mit or` → `mit OR mit` 的丢弃行为锁定为预期**；PR #126 新增的 validate 测试覆盖的是单操作数尾随与混合优先级尾随（`:2540-2577`），未覆盖「完整同质链 + 单个尾随同优先级操作符」。对供应链审计的含义：**一条以 `OR`/`AND` 结尾、且尾部操作符与链上主操作符同优先级的原始记录，会被 `validate()` 判定为合法并归一为去掉尾操作符的表达式**；若审计只消费 `normalized_expression`，会丢失「原文末尾存在一个未闭合选择/合取意图」的证据。建议在入库闸门中对原始字符串自行做尾随操作符预检（或保留 token 台账后检查最后一个逻辑 Token 是否为操作符）。

---

## 6. 「明确拒绝」判定清单

### 6.1 错误码与语法/结构拒绝（实测）

boolean.py 基础错误码（`boolean/boolean.py`）：`1 PARSE_UNKNOWN_TOKEN`、`2 PARSE_UNBALANCED_CLOSING_PARENS`、`3 PARSE_INVALID_EXPRESSION`、`4 PARSE_INVALID_NESTING`、`5 PARSE_INVALID_SYMBOL_SEQUENCE`、`6 PARSE_INVALID_OPERATOR_SEQUENCE`。license-expression 追加：`100` 非字符串、`101 PARSE_INVALID_EXCEPTION`、`102 PARSE_INVALID_SYMBOL_AS_EXCEPTION`、`103 PARSE_INVALID_SYMBOL`（`__init__.py:67-86`）。

| 输入 | 入口 | 拒绝形态（实测） | 定位信息 |
|---|---|---|---|
| `OR MIT` | parse/validate | code 6 `Invalid operator sequence… for token: "OR"` | `position=0`（消息文本因 `ParseError.__str__` 仅在 `position>0` 时追加位置而**不含** `at position`，但异常对象 `.position=0` 可读） |
| `MIT AND AND BSD` | parse/validate | code 6 | 第二个 `AND`，`position=8`，`token_string='AND'` |
| `MIT OR OR BSD` | 同上 | code 6 | `position=7` |
| `MIT BSD`（Licensing 仅登记 MIT） | parse/validate | code 5 `Invalid symbols sequence… for token: "BSD"` | `position=4`；`validate().invalid_symbols=['BSD']` |
| `Apache-2.0 + MIT`（登记含 Apache/MIT） | validate（仓库 `test_validation_bad_syntax`） | code 5，肇事 Token 为 `+` | `position=11`，`invalid_symbols=['+']` |
| `MIT)` | parse/validate | code 2 `Unbalanced parenthesis for token: ")"` | `position=3`，`token_type=TOKEN_RPAR(5)` |
| `(MIT))` | 同上 | code 2 | 多余右括号 `position=5` |
| `(MIT` | parse/validate | code 3 `Invalid expression`（栈收尾把 LPAR 当函数调用触发 TypeError 后包装） | 结构化 `position=-1, token_string=''`；`validate().invalid_symbols=['']`（定位信息丢失） |
| `Acme License (Internal)` | parse/validate | code 4 `Invalid expression nesting… for token: "("` | `position=13` |
| `MIT WITH` | 分词层 | code 103 `Invalid expression for token: "WITH"` | `position=4`；`invalid_symbols=['WITH']` |
| `WITH MIT` | 分词层 | code 103 | `position=0`（消息无位置后缀） |
| `Apache-2.0 WITH MIT` | `validate()`（strict 默认） | code 102 明文许可充当异常 | `position=16`，`token_string='MIT'`，`invalid_symbols=['MIT']`；但 `parse()` 默认 strict=False **接受**（渲染 `Apache-2.0 WITH MIT`，两键均已知） |
| `Classpath-exception-2.0 WITH MIT` | `validate()` | code 101 异常出现在左侧 | `position=0`，消息含 token 名但无位置后缀；`invalid_symbols=['Classpath-exception-2.0']` |
| `foo with bar`（空库） | `validate()` | code 102 明文符号充当异常 | 单词右侧 `bar`：`position=9`、`token_string='bar'`（消息含位置）；多词右侧 `Custom License with Internal Clause` 中右侧合并符号为 `Internal Clause`：`position=20`、`token_string='Internal Clause'` |
| `GPL-2.0-or-later AND` / `… OR` | parse/validate | `ExpressionError: AND/OR requires two or more licenses as in: …`（自定义 `AND/OR.__init__` 最少 2 参，`__init__.py:1582-1596`） | 无 token 位置；`validate()` 走 `except ExpressionError` 分支，**`invalid_symbols` 被填成整句**（`__init__.py:815-818`） |
| `123`（非字符串） | parse | `ExpressionError: expression must be a string and not: <class 'int'>`（`__init__.py:528-530`） | — |

`Licensing.validate()` 对 `ExpressionParseError`（同时是 `ParseError` 与 `ExpressionError` 子类，`__init__.py:93-94`）的处理是追加 `str(e)` 并把 `e.token_string` 放入 `invalid_symbols`（`:811-814`）；对普通 `ExpressionError`（字符集、AND/OR 实参数、类型）则把**整个 `str(expression)`** 放入 `invalid_symbols`（`:815-818`）。因此复合表达式中字符集错误的归因较粗：`MIT AND cool/license` 的 `validate().invalid_symbols == ['MIT AND cool/license']`，尽管错误消息本身精确点名 `'cool/license'`（消息来自 `LicenseSymbol`，但不带位置）。审计工具若需要结构化位置，应直接调用 `parse()` 并捕获 `ExpressionParseError` 读取 `.error_code/.position/.token_string`，不要只依赖 `ExpressionInfo` 字符串。

### 6.2 键未知与字符集拒绝

- **未知键是「校验层拒绝」而非「解析层拒绝」**：`Licensing()` 或任意 `Licensing(symbols=…)` 的裸 `parse()` 对未知名称一律成功（这是库明确支持的自定义许可逃生舱，见模块 docstring 与 `parse` 文档 `:491-497`）。三种闸门语义：
  - `parse(expr)`：语法对即返回树；用 `unknown_license_keys(expr)` 自查。
  - `parse(expr, validate=True)`：未知键抛 `ExpressionError("Unknown license key(s): …")`（`__init__.py:556-557,470-474`）。
  - `validate(expr)`：不抛异常，返回 `ExpressionInfo`；有未知键时 `normalized_expression=None`、`errors=['Unknown license key(s): …']`、`invalid_symbols=[…]`（`:821-827`）。
- **字符集白名单**：`is_valid_license_key = re.compile(r"^[-:\w\s\.\+]+$", re.UNICODE).match`（`__init__.py:1204`）。允许 Unicode 字母/数字/下划线、空白、`- : . +`；实测 `cool,license`（逗号）、`cool/license`（斜杠）、`Custom!License`（叹号）均在构造合并符号时抛：
  `Invalid license key: the valid characters are: letters and numbers, underscore, dot, colon or hyphen signs and spaces: '<片段>'`（`:1236-1241`）。
  注意逗号等字符不会被分词器当边界（P1），所以它们落在未知词元内部并触发该错误；而 `()` 是分词边界，会先进入语法层（§3.3 第 4 点）。
- **登记期硬拒绝**（`Licensing(symbols=…)` 构造时）：
  - key 为保留字：`Licensing(['and'])` → `ExpressionError: Invalid license key: a key cannot be a reserved keyword: "or", "and" or "with": 'and'`（`LicenseSymbol.__init__`，`:1246-1250`）。
  - alias 为保留字：`Licensing([LicenseSymbol('MIT', aliases=('or',))])` → `ValueError: Invalid aliases: an alias cannot be an expression keyword. key: 'MIT', aliases: or.`（`validate_symbols`，`:1726-1728,1753-1758,290-291`）。
  - 重复键（大小写不敏感）：`[LicenseSymbol('MIT'), LicenseSymbol('mit')]` → `ValueError: Invalid duplicated license key: 'mit'.`（`:1690-1692,1743-1744`）。

### 6.3 非受控异常与边界怪癖（审计集成需兜底）

1. **空括号 `()` 导致 `IndexError` 逃逸**：boolean.py 5.0（4.0 同样）解析 `()` 时在右括号收尾 `ast[0].append(ast[2])` 处 `IndexError: list index out of range`；`Licensing.parse` 只捕获 `ParseError`（`__init__.py:545`），`Licensing.validate` 只捕获 `ExpressionParseError/ExpressionError`（`:811-818`），因此 `IndexError` 会穿透 `validate()`。仓库 203 个测试未覆盖 `()`。审计管线应对 `validate()` 再加 `except Exception` 兜底并把该输入标记为「解析器缺陷/不可判定」。
2. **位置 0 在人类可读错误消息中被省略**：`ParseError.__str__` 为 `if self.position > 0: pos = f" at position: {self.position}"`（已核对安装的 boolean.py 源码）。位置 0 的错误（如 `OR MIT`、`WITH MIT`、异常在左的 `Classpath-exception-2.0 WITH MIT`）消息里没有位置，但异常对象/结构化捕获仍有 `position=0`。
3. **空输入的 validate 怪癖**：`parse("")`、`parse("   ")`、`parse(None)` 均返回 `None`；而 `validate("")` 与 `validate("   ")` 不报错，且 `ExpressionInfo.normalized_expression = str(None) = 'None'`（`__init__.py:832-833`）。审计不应把字符串 `'None'` 当作合法规范表达式。
4. **Unicode 大小写折叠的位置漂移（边缘但真实）**：`get_tokens()` 先对 `S.lower()` 再切词（`_pyahocorasick.py:649`），而位置累加用小写词元长度（`iter` 中 `end_pos += len(token_string)`，`:312-313`），切片却取原始 `S`。当大小写折叠改变字符数时（实测 `'İstanbul Custom License'` 中 `İ` U+0130 → `'i' + U+0307`，长度 +1），后续区间整体错位，合并保留会丢字符：实测高级分词产出错位 Token（如 `Token(10,15,'ustom ')`、`Token(17,23,'icense')`），最终解析为 `'İstanbul ustom icense'`（丢失 `Custom` 的 `C` 与 `License` 的 `L`）。ASCII 许可语料（SPDX/ScanCode 键与常见英文名称）不受影响；含非 ASCII 名称的审计数据建议先 NFC 规范化并对位置台账做 `S[start:end+1]` 校验。

---

## 7. 可追溯性模型与审计落地建议

### 7.1 库提供的定位模型（事实）

- **Token 不变量**：`Token.start/end` 为零基闭区间，设计契约是 `S[start:end+1] == Token.string`（`_pyahocorasick.py:501-513`）。实测：所有登记命中 Token、所有未匹配原始词元、WITH 复合 Token（规则单空格输入）均满足；**唯一系统性例外是 `build_symbols_from_unknown_tokens` 合并后的归一化串**（多空白/tab 时）与 §6.3 的 Unicode 漂移。
- **三层证据粒度**：
  1. `Trie.iter()` 原始候选（含被压制的重叠/后缀候选与 None 补位）——最细，适合取证回放；
  2. `Licensing.tokenize()` 最终三元组/Token——解析器实际消费的序列，三元组只带 `start`；
  3. `ExpressionInfo`（`original_expression` / `normalized_expression` / `errors` / `invalid_symbols`）——面向调用方的报告对象，但错误被字符串化、位置部分内嵌于消息且 position=0 省略。
- **规范身份与原始表面分离**：已知命中的符号对象携带 canonical `key`、`aliases`、`is_exception`；表面串保留在 Token 与 `original_expression`。未知符号的 `key` 即（空白归一后的）原始表面本身。

### 7.2 给供应链审计管线的建议

1. **入库即存「原始串 + 位置台账」**：对每条许可记录调用 `licensing.tokenize(raw)`，把每个最终 Token 落为 `{start, end, surface, kind: known_key|alias|keyword|unknown|with_composite, resolved_key, is_exception}`；并保存 `raw` 全文。规范表达式只作为派生列。这样三类边界都能回放（本报告 §3 的三张表即可作为台账 schema 样例）。
2. **校验双入口**：批量闸门用 `Licensing.validate()`（不抛异常、产出 `ExpressionInfo`）；对 `errors` 非空的记录再直接 `parse()` 捕获 `ExpressionParseError`，取结构化 `error_code/position/token_string`（注意 position=0 也要以属性为准）。对 `()` 等 `IndexError` 逃逸加兜底分类。
3. **把企业自定义名/`LicenseRef-*` 先登记再解析**：对审计中反复出现的内部 EULA、供应商自定义许可，构造 `LicenseSymbol(key='LicenseRef-Org-…' 或稳定 ID, aliases=[原始名称的各种写法], is_exception=…)` 传入 `Licensing(symbols=…)`，使类别 B 升级为类别 A 的确定性归一；登记前用 `validate_symbols` 思路治理重复键/跨键别名/保留字冲突。不要依赖运行时的大小写与空白宽松匹配做实体去重。
4. **警惕别名塌缩**：使用 `get_spdx_licensing()` 时，vendored 索引的 `other_spdx_license_keys` 会把部分 `LicenseRef-MIT-*`/`LicenseRef-Apache-*` 等表面名归并到主流许可（§5.1 第 5 行）。合规判定（尤其涉及不同义务的 LicenseRef）应同时保留解析前表面串与命中的别名来源；固定索引版本（本工作区 vendored JSON）并在升级时重跑差异。
5. **增加原文侧预检**：在交给库之前检查（a）首尾/连续尾随 `AND/OR/WITH`（覆盖 §5.2 的同质链静默丢弃与 PR #126 未覆盖形态）；（b）白名单外字符（`,/!;` 等）与括号配对；（c）非 ASCII 且大小写折叠可能改长度的文本。预检结果与库结果交叉验证。
6. **不要把 `normalized_expression` 当证据**：它是规范化主张（且会重排优先级括号、大写操作符、替换 canonical key、丢弃尾随同质操作符）；举证时应以 `original_expression` + 位置台账 + 符号对象 aliases 为准。
7. **选择与语义匹配的严格度**：`parse()` 默认 `strict=False`（WITH 角色不检查、未知键不报错）适合「先解析建台账」；`validate()` 默认 `strict=True` + 键校验适合「合规闸门」；需要异常驱动流程时用 `parse(validate=True, strict=True)` 并捕获 `ExpressionError`/`ExpressionParseError`。

---

## 8. 复现实验

在项目工作区内（无需容器）：

```bash
python3 -m venv .venv-audit
.venv-audit/bin/pip install "boolean.py>=4.0" pytest
PYTHONPATH=src .venv-audit/bin/python -m pytest tests/ -q
# 期望：191 passed
PYTHONPATH=src .venv-audit/bin/python -m pytest -q --ignore=setup.py
# 期望：203 passed（含 src 模块 doctest）
```

最小位置台账脚本（本报告所有表格均由等价探针产出）：

```python
import sys
sys.path.insert(0, "src")
from license_expression import get_spdx_licensing

lic = get_spdx_licensing()
raw = "GPL-2.0 OR mit AND Apache-2.0"

# 最终解析器实际消费的三元组：(符号或 token 类型, 原始表面串, 起始位置)
for token_obj, token_string, pos in lic.tokenize(raw):
    resolved = getattr(token_obj, "key", token_obj)   # 已知符号→规范 key；关键字→int 类型码
    print(pos, repr(raw[pos:pos + len(token_string)]), repr(token_string), "->", resolved)

# 更细的阶段取证：AC 原始候选（含被重叠过滤压制的候选）
trie = lic.get_advanced_tokenizer()
for t in trie.iter(raw, include_unmatched=True):
    print(t.start, t.end, t.string, t.value)

info = lic.validate(raw)
print(info.normalized_expression, info.errors, info.invalid_symbols)
```

本报告实测的三个标本可直接替换 `raw` 复现 §3 全部表格：

- A：`GPL-2.0 OR mit AND Apache-2.0`
- B：`Acme   Internal\tLicense 2024 AND Vendor Proprietary EULA`（Python 字面量中 `\t` 为制表符）
- C：需自定义 `Licensing([LicenseSymbol("GPL-2.0", ["The GNU GPL 20", "GPL-2.0"]), LicenseSymbol("GPL-2.0+", ["The GNU GPL 20 or later", "GPL-2.0 or later"]), LicenseSymbol("MIT", ["MIT license"])])`，输入 `The GNU GPL 20 or later or MIT`。

---

## 附录 A：关键代码位置索引

| 位置 | 职责 |
|---|---|
| `src/license_expression/__init__.py:125-136` | simple 分词正则（`symop/space/lpar/rpar`） |
| `src/license_expression/__init__.py:103-120` | 库自定义错误码 100–103 与 `TOKEN_WITH=10`、关键字定义 |
| `src/license_expression/__init__.py:139-186` | `ExpressionInfo`（original/normalized/errors/invalid_symbols） |
| `src/license_expression/__init__.py:247-300` | `Licensing.__init__`：`known_symbols` / `known_symbols_lowercase` |
| `src/license_expression/__init__.py:435-468` | `unknown_license_symbols/keys`（成员判定 `ls.key in self.known_symbols`） |
| `src/license_expression/__init__.py:476-559` | `parse()`：类型守门、tokenize、ParseError 包装、`validate=True` |
| `src/license_expression/__init__.py:561-613` | `tokenize()`：双分词路径、未知合并、空白过滤、WITH 折叠、三元组产出（`pos=token.start`） |
| `src/license_expression/__init__.py:615-650` | `get_advanced_tokenizer()`：关键字先入树、key+aliases 入树、建自动机 |
| `src/license_expression/__init__.py:659-705` | `simple_tokenizer()`：操作符表 + lowercase 键查找 + 未知片段直接建符号 |
| `src/license_expression/__init__.py:786-834` | `validate()`：ParseError/ExpressionError 分流与 `ExpressionInfo` 组装 |
| `src/license_expression/__init__.py:837-908` | `get_scancode_licensing` / `get_spdx_licensing` / `build_spdx_licensing`（key=spdx_license_key，aliases=other_spdx_license_keys） |
| `src/license_expression/__init__.py:911-956` | `build_symbols_from_unknown_tokens()`：连续未知词元合并与跨度计算 |
| `src/license_expression/__init__.py:959-1015` | WITH 三元组滑动分组与 `is_with_subexpression` |
| `src/license_expression/__init__.py:1018-1142` | `replace_with_subexpression_by_license_symbol()`：孤立 WITH 报错、strict 角色校验、复合 Token 跨度与重建串 |
| `src/license_expression/__init__.py:1204` | 许可键字符集白名单正则 |
| `src/license_expression/__init__.py:1215-1269` | `LicenseSymbol.__init__`：非空/字符串、strip、字符集、空白归一、保留字拒绝 |
| `src/license_expression/__init__.py:1403-1522` | `LicenseWithExceptionSymbol`：分解、渲染 `LIC WITH EXC`、`__str__` |
| `src/license_expression/__init__.py:1577-1598` | `AND`/`OR` 最少 2 实参校验（尾随单操作数报错来源） |
| `src/license_expression/__init__.py:1649-1770` | `validate_symbols()`：键/别名唯一性、保留字、重复异常 |
| `src/license_expression/_pyahocorasick.py:101-136` | `Trie.add`：`get_tokens` 小写切词、终端 output 绑定 |
| `src/license_expression/_pyahocorasick.py:230-262` | `make_automaton()`：fail 链 |
| `src/license_expression/_pyahocorasick.py:264-375` | `Trie.iter`：位置累加、未匹配分支、fail 链输出、补位 Token |
| `src/license_expression/_pyahocorasick.py:377-427` | `Trie.tokenize`：默认 `include_unmatched=True, include_space=False`，空间过滤 + 重叠裁决 |
| `src/license_expression/_pyahocorasick.py:430-498` | `filter_overlapping`：包含丢弃 / 重叠留长 / 等长留左 |
| `src/license_expression/_pyahocorasick.py:501-629` | `Token`：区间契约、`sort (start,-len)`、`__contains__`、`overlap` |
| `src/license_expression/_pyahocorasick.py:633-649` | 分词正则与 `get_tokens`（对 `tokens_string.lower()`  split） |
| `tests/test_license_expression.py:2540-2577` | PR #126 的 `validate` 尾随/前置/纯操作符测试 |
| `tests/test_license_expression.py:1036-1095` | 同质尾 OR 丢弃被锁定、重复尾 OR/前置 OR 拒绝 |
| `tests/test_license_expression.py:2083-2258` | 含运算符单词的重叠多词别名与嵌套 WITH 的全阶段台账 |

---

## 附录 B：判定速查（给审计规则引擎）

```text
输入 raw
├─ 非 str/空/空白/None            → parse=None；注意 validate("") 怪癖 normalized='None'
├─ 含白名单外字符（且非括号）      → 明确拒绝：ExpressionError Invalid license key（消息点名片段，无位置）
├─ 括号不配对 / 括号前直接跟符号   → 明确拒绝：code 2/4/3，带位置（position=0 时消息省略位置）
├─ 操作符相邻 / 前置 / 两个尾随    → 明确拒绝：code 6，带精确位置
├─ 相邻符号（无操作符）            → 明确拒绝：code 5，位置为第二个符号起点
├─ 孤立 WITH / WITH 缺一侧         → 明确拒绝：code 103，带 WITH 位置
├─ 单操作数尾随 AND/OR            → 明确拒绝：AND/OR requires two or more
├─ 混合优先级尾随操作符            → 明确拒绝：同上（一元节点被自定义 AND/OR 守卫拦截）
├─ 同质链单个尾随同优先级 OR/AND   → ⚠ 静默丢弃尾操作符，validate 可能通过并归一为去尾表达式
├─ 全部词元命中登记 key/alias      → ✅ 静默归一到 canonical key（留 token 台账可回溯表面串）
├─ 连续未知词元（被关键字/符号分界）→ 合并为自定义 LicenseSymbol：
│                                    parse 接受；unknown_license_keys 可见；
│                                    validate/parse(validate=True) 明确拒绝 Unknown key(s)
├─ strict WITH 角色错配            → validate(strict=True) 明确拒绝 code 101/102；
│                                    parse(strict=False) 接受为复合符号
└─ ()                             → ⚠ boolean.py IndexError 穿透，需管线兜底
```

*本报告所有行为结论均来自上述提交版本的实际运行；若升级 `boolean.py` 或更换许可证索引（尤其 `scancode-licensedb-index.json`），应按 §8 复现探针并重跑 §5–§6 矩阵。*
