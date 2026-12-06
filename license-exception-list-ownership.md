# license-exception-list-ownership

## WITH 许可表达式在物料清单（BOM）审计中的节点归属、顺序与证据链

| 项 | 内容 |
|---|---|
| 报告主题 | 带 `WITH` 的许可表达式如何作为**可追溯的授权条件**进入物料清单，而不把例外（exception）误报为独立许可证 |
| 审计对象 | `license-expression` 库（`src/license_expression/__init__.py`，约 1829 行；`src/license_expression/_pyahocorasick.py`） |
| 代码基线 | 分支 `task/842`，HEAD `2efada2`（Merge PR #126 `fix/validate-trailing-operators`）；`setup.cfg` 版本 `30.4.4`，`CHANGELOG.rst` 顶部为 `v30.4.5`（trailing operator 校验修复） |
| 验证方式 | 通读实现与测试；在 Python 3.12.3 + `boolean.py 5.0`（声明依赖 `boolean.py >= 4.0`）下实跑关键路径；`PYTHONPATH=src pytest tests/ -q` → **191 passed**；WITH/exception/strict/ordering 相关子集 → **117 passed** |
| 数据基线 | 内置词表 `src/license_expression/data/scancode-licensedb-index.json`（2579 条索引，其中 277 条 `is_exception=true`）；`get_spdx_licensing()` 构建出 2447 个已知键、其中 199 个带例外角色 |
| 报告日期 | 2026-12-06 |

> 结论先行：在本实现中，`A WITH E` 在**词法阶段就被折叠成一个原子符号**
> `LicenseWithExceptionSymbol(license_symbol=A, exception_symbol=E)`，
> 布尔树把它当作**一个字面量（一个授权节点）**。把它拆成 `[A, E]` 只是
> `license_symbols(decompose=True)` 提供的**可追溯投影**，其顺序固定为
> 「主许可 → 例外」，但扁平列表本身不携带归属关系；BOM 审计报告必须以
> **节点为清单行、例外为节点的角色属性**来呈现，并以「词表已知性 + 严格
> 角色校验」两层证据支撑每个成员。

---

## 1. 审计问题

物料清单审计要求把组件上的许可表达式呈现为可追溯的授权条件。典型输入如：

```text
GPL-2.0-or-later WITH Classpath-exception-2.0 AND (MIT OR Apache-2.0)
OR LGPL-2.1-only WITH Qt-LGPL-exception-1.1
```

这里有两个 `WITH` 组合。SPDX 语义中，`Classpath-exception-2.0`、
`Qt-LGPL-exception-1.1` 是**许可证例外（license exception）**，它们只在
`许可 WITH 例外` 结构中作为对主许可的附加条件出现，**不是可以单独选择、
单独计数、单独授予的许可证**。

如果审计导出器直接消费 `Licensing.license_keys()` 这类扁平键列表并逐行
入清单，就会得到 6 个「许可证」：

```text
['GPL-2.0-or-later', 'Classpath-exception-2.0', 'MIT',
 'Apache-2.0', 'LGPL-2.1-only', 'Qt-LGPL-exception-1.1']
```

其中两个例外被抬升为与主许可并列的清单行——这就是「把例外误报为独立许可证」。
本报告依据实现说明：

1. `WITH` 组合作为**一个授权节点**时，顺序与去重是什么；
2. 拆成符号后，**主许可、例外、唯一清单**三者的顺序如何产生、与节点视图
   有何差异；
3. **词表已知性**（vocabulary knownness）与**角色校验**（role validation）
   各自提供什么证据、边界在哪里；
4. 审计报告应采用什么呈现与归属规则，才能在输出层面杜绝该误报。

---

## 2. 实现中的归属模型：WITH 是一个原子授权节点

### 2.1 词法折叠管线

`Licensing.tokenize()` 的管线（`src/license_expression/__init__.py:561-613`）
依次执行：

1. 高级 Aho-Corasick 分词器（或 `simple=True` 的正则分词器）切出 Token；
2. `build_symbols_from_unknown_tokens()` 把未匹配的连续文本聚合成一个
   `LicenseSymbol`（`__init__.py:592`，实现见 `:911-956`）；
3. **`replace_with_subexpression_by_license_symbol()` 把每个
   `XXX WITH ZZZ` 三元组替换为一个 `LicenseWithExceptionSymbol` Token**
   （`__init__.py:597-598`，实现见 `:1018-1142`）；
4. 最后向布尔解析器产出 `(token_obj, token_string, position)` 三元组。

三元组识别由 `build_token_groups_for_with_subexpression()` 的三窗口完成：
当连续三个 Token 满足「符号 + `KW_WITH` + 符号」时成组
（`is_with_subexpression()`，`__init__.py:1005-1015`；分组器
`:959-1002`）。命中后构造复合节点（`__init__.py:1130-1141`）：

```python
lic_exc_sym = LicenseWithExceptionSymbol(
    license_symbol=lic_sym,        # 左侧主许可
    exception_symbol=exc_sym,      # 右侧例外
    strict=strict,
)
token = Token(
    start=lic_token.start,         # 锚点：整个 WITH 片段的起点
    end=exc_token.end,             # 锚点：整个 WITH 片段的终点
    string=token_string,           # 原始片段 "LIC WITH EXC"
    value=lic_exc_sym,
)
```

关键后果：`WITH` 的关键字类型 `TOKEN_WITH = 10`（`__init__.py:103`）是
**表达式内部符号，不是交给布尔引擎的运算符**——它在折叠阶段就被消费进
复合节点。布尔解析器看到的只是一个 Symbol 字面量。单独残留的 `WITH`
关键字会在单 Token 分支报 `PARSE_INVALID_EXPRESSION`
（`__init__.py:1043-1053`）；`GPL-2.0-or-later WITH` 这类尾部残缺由
最近合入的 trailing-operator 校验覆盖（`CHANGELOG.rst` v30.4.5；
测试 `tests/test_license_expression.py:2554-2558`）。

### 2.2 类层次与身份

- `BaseSymbol(Renderable, boolean.Symbol)`（`__init__.py:1179-1200`）
  定义 `decompose()` 契约与 `__contains__`（复合节点可被其任一组成符号
  命中，`:1190-1200`）。
- `LicenseSymbol`（`:1209-1339`）持有 `key`、`aliases`、
  `is_deprecated`、**`is_exception`**（`:1264-1266`）。其相等性与哈希
  把角色位纳入身份：`__hash__ = hash((self.key, self.is_exception))`
  （`:1277-1278`），`__eq__` 要求 `key` 与 `is_exception` 都相等
  （`:1280-1287`）。
- `LicenseWithExceptionSymbol`（`:1403-1522`）的类文档明确：

  > "A LicenseWithExceptionSymbol represents a license with a "WITH"
  > keyword and a license exception … When used in a license expression,
  > **this is treated as a single Symbol**. It holds two LicenseSymbols
  > objects: one for the left-hand side license proper and one for the
  > right-hand side exception."（`:1404-1411`）

  它的相等性比较两侧符号（`:1479-1489`），哈希基于
  `(license_symbol, exception_symbol)` 元组（`:1471-1477`）；
  渲染固定为 `f"{lic} WITH {exc}"`（`:1459-1469`、`:1511-1512`）。

实测身份语义（全量 SPDX 词表）：

- 两次独立解析的 `GPL-2.0-or-later WITH Classpath-exception-2.0`
  复合节点 `==` 为 `True` 且 `hash` 相同——节点级去重/合并稳定；
- 临时裸铸的 `LicenseSymbol("Classpath-exception-2.0")`（未知 Token
  路径的默认形态，`is_exception=False`）与词表注册的例外符号
  `known_symbols["Classpath-exception-2.0"]`（`is_exception=True`）
  **不相等、哈希不同**。即「同键名但角色不同」不会被错误合并。

### 2.3 顺序的两个来源

顺序不是排序出来的，而是两条遍历规则决定的：

1. **树遍历顺序**：`boolean.Expression.get_literals()` 按 `self.args`
   从左到右深度优先展开（已核对运行环境中 `boolean.py 5.0` 的
   `Expression.get_literals()` 实现，其返回
   `chain.from_iterable(arg.get_literals() for arg in self.args)`，
   含重复项）；
2. **分解顺序**：`LicenseWithExceptionSymbol.decompose()` 固定先 yield
   主许可、再 yield 例外（`__init__.py:1455-1457`）：

   ```python
   def decompose(self):
       yield self.license_symbol
       yield self.exception_symbol
   ```

`Licensing.license_symbols()` 把两者串起来（`__init__.py:336-369`）：

```python
symbols = (s for s in expression.get_literals() if isinstance(s, BaseSymbol))
if decompose:
    symbols = itertools.chain.from_iterable(s.decompose() for s in symbols)
if unique:
    symbols = ordered_unique(symbols)
return list(symbols)
```

`ordered_unique()` 保留首次出现顺序（`:1601-1612`）。因此：

- `decompose=False`：复合节点原样通过，**唯一化按整对节点身份**；
- `decompose=True`（默认）：每个节点展开为有序的 `[主许可, 例外]`，
  **唯一化按单个符号身份（键 + 角色位）**。

---

## 3. 顺序比较：一个授权节点 vs 拆成符号

### 3.1 三种读取层级

| API 调用 | 清单粒度 | 顺序语义 | 用途 |
|---|---|---|---|
| `license_symbols(expr, unique=True, decompose=False)` | **授权节点**（`LicenseSymbol` 或 `LicenseWithExceptionSymbol`） | 树 DFS 首次出现；节点内主/例外作为一个整体 | **BOM 审计清单行、选择单位、计数** |
| `license_symbols(expr, unique=True, decompose=True)` | 原子符号（主许可与例外平级） | 树 DFS + 每节点内 `[主, 例外]` + 保序去重 | 键覆盖核查、词表比对、可追溯投影 |
| `license_keys(expr, unique=True)` | 键字符串 | 上一行的 `.key` 投影（内部以 `unique=False` 分解后再去重，`__init__.py:404-433`） | 仅适合键名集合；**不能直接当许可证清单** |

### 3.2 核心对照表（实跑输出）

词表为带角色标志的 6 个符号：`GPL-2.0-or-later`、`MIT`、`Apache-2.0`、
`BSD-3-Clause`（`is_exception=False`）与 `Classpath-exception-2.0`、
`WxWindows-exception-3.1`（`is_exception=True`）。

| # | 表达式片段 | 节点视图 `decompose=False, unique=True`（审计清单应采用的顺序） | 分解视图 `decompose=True, unique=True`（扁平投影顺序） | 顺序/归属差异 |
|---|---|---|---|---|
| R1 | `GPL-2.0-or-later WITH Classpath-exception-2.0` | `[ N(GPL-2.0-or-later, Classpath-exception-2.0) ]` —— **1 个授权节点** | `[GPL-2.0-or-later[license], Classpath-exception-2.0[exception]]` —— 2 个键 | 节点内顺序固定「主→例外」；扁平后例外占据与主许可相邻的独立键位，键列表 `['GPL-2.0-or-later', 'Classpath-exception-2.0']` 看起来像两个许可证 |
| R2 | `MIT AND GPL-2.0-or-later WITH Classpath-exception-2.0` | `[MIT, N(GPL,CP)]` —— 2 个选择单位（树字面量实测同为 `[LicenseSymbol(MIT), LicenseWithExceptionSymbol(...)]`） | `[MIT, GPL-2.0-or-later, Classpath-exception-2.0]` —— 3 个键 | WITH 节点在树中位于 `AND` 右侧；折叠保证它不被 `AND` 拆断；扁平列表把例外排到第 3 行 |
| R3 | `GPL WITH CP AND MIT AND GPL WITH CP`（同一 WITH 节点出现两次） | `[N(GPL,CP), MIT]` —— 整对去重后 **2 节点** | `[GPL, CP, MIT]` —— 符号去重后 **3 键**；不去重时为 `[GPL, CP, MIT, GPL, CP]` | 去重粒度不同：节点去重保留「主许可↔例外」绑定并消去重复条件；扁平去重只消键，例外仍占一个顶层唯一位 |
| R4 | `GPL-2.0-or-later WITH Classpath-exception-2.0 OR Apache-2.0` | `[N(GPL,CP), Apache-2.0]` —— OR 的两个可选授权项 | `[GPL, CP, Apache-2.0]` —— 3 键 | OR 分支是「一个带条件的授权」与「一个独立许可」；若按扁平键做可选项，会把例外误当成第三个选择 |

R1 的完整实跑记录（角色标注为运行时 `is_exception` 值）：

```text
EXPRESSION: GPL-2.0-or-later WITH Classpath-exception-2.0
rendered      : GPL-2.0-or-later WITH Classpath-exception-2.0
tree literals : ['LicenseWithExceptionSymbol(GPL-2.0-or-later WITH Classpath-exception-2.0)']
node view     : [LicenseWithExceptionSymbol(
                  license_symbol=LicenseSymbol('GPL-2.0-or-later', is_exception=False),
                  exception_symbol=LicenseSymbol('Classpath-exception-2.0', is_exception=True))]
flat decompose: ['GPL-2.0-or-later[exc=False]', 'Classpath-exception-2.0[exc=True]']
license_keys  : ['GPL-2.0-or-later', 'Classpath-exception-2.0']
unknown keys  : []
```

### 3.3 测试套件中的权威排序断言

`tests/test_license_expression.py:1804-1874`（`test_license_symbols`）用一个
含 10 个树字面量、多处重复 WITH 的长表达式，钉死了四种视图的顺序。
本报告在当前代码上复跑，结果与断言逐字一致：

- 节点视图、不去重（`:1850`）：10 个字面量，其中 6 个是
  `LicenseWithExceptionSymbol`（含重复的 `gpl_with_cp`）；
- **节点视图、唯一**（`:1852-1853`）：

  ```text
  ['GPL-2.0 or LATER WITH classpath Exception',
   'mit',
   'mit WITH something with else+',
   'LGPL 2.1',
   'mit or later',
   'GPL-2.0 or LATER WITH something with else+']   # 6 个授权节点，首次出现顺序
  ```

- 分解视图、不去重（`:1855-1871`）：每个 WITH 展开为相邻的
  `[主许可, 例外]`，如 `GPL-2.0 or LATER, classpath Exception`、
  `mit, something with else+`；
- **分解视图、唯一**（`:1873-1874`）：

  ```text
  ['GPL-2.0 or LATER', 'classpath Exception', 'mit',
   'something with else+', 'LGPL 2.1', 'mit or later']
  ```

  注意该夹具用**字符串列表**构造 `Licensing`（`:1805-1814`），字符串经
  `as_symbols()` 转成的 `LicenseSymbol` 默认 `is_exception=False`，且解析
  未开 `strict`。因此这里的「Exception」命名只建立了**结构归属**（WITH
  折叠与 `[主, 例外]` 顺序），并未获得注册角色认证——这正好说明
  §4/§5 两层证据不可省略。

主许可提取同样遵守归属：`primary_license_key()` 总是取最左节点分解后的
**左侧主许可**，永不返回例外（`__init__.py:371-402`；测试
`:1876-1893`）。对 §3.5 的真实表达式实跑：

```text
primary_license_key              : GPL-2.0-or-later
primary_license_symbol(decompose=False) : GPL-2.0-or-later WITH Classpath-exception-2.0
```

### 3.4 真实 SPDX BOM 表达式端到端

使用 `get_spdx_licensing()`（内置 SPDX/ScanCode 索引构建，
`__init__.py:846-908`）解析 §1 的表达式，单遍 `tokenize(strict=True)`
捕获锚点，再以同一批 Token 喂给布尔解析器（与 `Licensing.parse()`
内部做法一致，复合对象身份可关联）：

```text
normalized: (GPL-2.0-or-later WITH Classpath-exception-2.0 AND (MIT OR Apache-2.0))
            OR LGPL-2.1-only WITH Qt-LGPL-exception-1.1

tokenize 锚点（pos 为 0-based 起始，span 含两端）:
  pos=  0 span=[0,44]  COMPOSITE raw='GPL-2.0-or-later WITH Classpath-exception-2.0'
                       L=GPL-2.0-or-later(exc=False)  R=Classpath-exception-2.0(exc=True)
  pos= 51 span=[51,53] SYMBOL    raw='MIT'           -> key='MIT' exc=False
  pos= 58 span=[58,67] SYMBOL    raw='Apache-2.0'    -> key='Apache-2.0' exc=False
  pos= 73 span=[73,112] COMPOSITE raw='LGPL-2.1-only WITH Qt-LGPL-exception-1.1'
                       L=LGPL-2.1-only(exc=False)     R=Qt-LGPL-exception-1.1(exc=True)

节点清单（unique, decompose=False）= 4 个选择单位:
  NODE 1  GPL-2.0-or-later WITH Classpath-exception-2.0   (WITH 授权条件)
  NODE 2  MIT                                              (独立许可)
  NODE 3  Apache-2.0                                       (独立许可)
  NODE 4  LGPL-2.1-only WITH Qt-LGPL-exception-1.1        (WITH 授权条件)

扁平键清单（unique, decompose=True）= 6 行:
  ['GPL-2.0-or-later', 'Classpath-exception-2.0', 'MIT',
   'Apache-2.0', 'LGPL-2.1-only', 'Qt-LGPL-exception-1.1']
  其中 is_exception=True、会被朴素 BOM 工具误列为许可的:
  ['Classpath-exception-2.0', 'Qt-LGPL-exception-1.1']
  正确选择单位计数: 4（含 2 个 WITH 授权节点）；朴素扁平计数: 6
```

词表记录可核验：索引中 `Classpath-exception-2.0` 对应 ScanCode 键
`classpath-exception-2.0`、`is_exception=true`；
`Qt-LGPL-exception-1.1` 带别名 `Nokia-Qt-exception-1.1`——别名与规范键
在分词时都会映射到同一个注册符号对象（见 §4）。

---

## 4. 证据层一：词表已知性（vocabulary knownness）

### 4.1 机制

- 构造 `Licensing(symbols=...)` 时，字符串/符号对象经 `as_symbols()`
  归一为 `LicenseSymbol`（`__init__.py:1615-1646`），再经
  `validate_symbols()` 校验：键非空、不得是 `and/or/with` 保留字、
  键大小写不敏感唯一、别名不得指向多个键、例外键不得重复
  （`__init__.py:1649-1770`，关键收集逻辑 `:1689-1736`）；存在错误时
  构造直接 `raise ValueError`（`:290-291`）。代码注释称词表在此之后
  "already validated and trusted here"（`:636-637`）。
- 建立两张映射（`:293-297`）：`known_symbols`（规范键 → 符号）与
  `known_symbols_lowercase`（小写键 → 符号）。
- 高级分词器把**每个规范键**和**每个别名**（空白归一化后）连同符号对象
  一起加入 Aho-Corasick 自动机并 `make_automaton()`
  （`get_advanced_tokenizer()`，`:615-650`；匹配大小写不敏感、支持
  重叠/最长匹配，见 `_pyahocorasick.py:1-21`）。因此命中已知键时，
  Token 的 value 就是词表里那个带 `is_exception`、`aliases`、
  `is_deprecated` 的**权威符号对象**，并一路进入 WITH 复合节点。
- 未命中的文本不会被拒绝（除非 `validate=True`），而是在
  `build_symbols_from_unknown_tokens()` 中聚合成临时
  `LicenseSymbol(string)`——其 `is_exception` 取默认值 **False**
  （`:935`；简单分词器同理 `:702-705`）。
- `unknown_license_symbols()` 的定义就是分解后
  `not ls.key in self.known_symbols` 的符号（`:435-450`）。

### 4.2 它提供什么证据

词表已知性回答的是**注册身份问题**：

1. **这个字符串是不是登记过的许可证/例外键或其别名？** 命中即获得规范
   键归一化（如 `GPL-2.0+`/`GPL 2.0+` → `GPL-2.0-or-later` 行的 SPDX
   键；`mit` → `MIT`）与别名溯源；README 的示例展示
   `' GPL-2.0 or LGPL-2.1 and mit '` 在 `get_spdx_licensing()` 下
   规范化为 `GPL-2.0-only OR (LGPL-2.1-only AND MIT)`
   （`README.rst:116-130`）。
2. **该注册记录声明的角色是什么？** 即 `is_exception` 位——这是例外
   身份的唯一权威来源。内置索引明确区分 277 条例外记录（SPDX 键子集
   199 条进入 `get_spdx_licensing()`）。
3. **哪些成员在批准词表之外？** 未知键进入 `unknown_license_keys()`，
   审计应隔离待裁决，而不是赋予其角色或直接计入清单。

### 4.3 它不能提供什么

- **不校验语法位置**：一个注册为例外的键可以出现在 `AND` 之后（见 §5
  案例 3），一个注册为普通许可的键也可以坐在 `WITH` 右侧；词表映射
  本身不阻止这种组合（非 strict 模式下照常解析）。
- **不证明配对的法律/政策兼容性**：库不维护「某主许可允许搭配某例外」
  的矩阵；SPDX 语法允许 `许可 WITH 例外` 的结构，具体授权有效性属于
  审计策略与法务判断。
- **不自行产生角色**：纯字符串词表中所有符号 `is_exception=False`
  （`tests/test_license_expression.py:1805-1814` 即是如此）；未知
  Token 更不可能凭名字里的 "Exception" 获得例外角色（§5 案例 5）。

---

## 5. 证据层二：角色校验（strict role validation）

### 5.1 机制与默认值

角色校验是**上下文/位置校验**：检查 WITH 结构的两个槽位与符号注册角色
是否一致，以及例外是否被单独使用。它在两个位置生效：

- 词法折叠时 `replace_with_subexpression_by_license_symbol(tokens, strict)`
  （`__init__.py:1018-1142`），这是 `parse(strict=True)` 的实际执行点；
- 复合节点构造函数 `LicenseWithExceptionSymbol(..., strict=True)`
  （`:1413-1442`），提供对象层的同样不变量。

两个自定义错误码（`:71-86`）：

| 错误码 | 常量 | 触发条件（strict=True） | 代码位置 |
|---|---|---|---|
| 101 | `PARSE_INVALID_EXCEPTION` | 例外角色符号出现在**许可位置**：单独成 token 的 `is_exception=True` 符号；或 WITH **左侧**为例外 | `__init__.py:71-76`；检查 `:1055-1062`、`:1103-1109`；构造检查 `:1427-1431` |
| 102 | `PARSE_INVALID_SYMBOL_AS_EXCEPTION` | WITH **右侧**符号 `is_exception=False`（普通许可被当作例外） | `__init__.py:78-82`；检查 `:1122-1128`；构造检查 `:1438-1442` |

错误携带 `token_type / token_string / position / error_code`，经
`Licensing.parse()` 包装为 `ExpressionParseError`（`:545-551`）；
`Licensing.validate()` 捕获后写入 `ExpressionInfo.errors` 与
`invalid_symbols`（`:809-818`）。

**默认值差异对审计流水线很关键**：

- `Licensing.parse(..., strict=False)` —— **parse 默认不做角色校验**
  （`__init__.py:476`）；
- `Licensing.validate(expression, strict=True, ...)` ——
  **validate 默认开启角色校验**（`__init__.py:786`，内部
  `self.parse(expression, strict=strict)` 见 `:810`），且只有
  `errors` 与 `invalid_symbols` 都为空时才设置
  `normalized_expression`（`:832-833`）。

因此审计入口应直接使用 `validate()`（或显式 `parse(..., strict=True)`），
不能依赖裸 `parse()` 的宽容结果。

### 5.2 实跑证据（`Licensing.validate()`，默认 strict=True）

词表同 §3.2（含两个角色正确的例外符号）：

| 案例 | 表达式 | 结果 | 证据字段 |
|---|---|---|---|
| C1 规范组合 | `GPL-2.0-or-later WITH Classpath-exception-2.0` | 通过 | `normalized_expression` 等于原文规范化；`errors=[]`；`invalid_symbols=[]` |
| C2 普通许可充当例外 | `Apache-2.0 WITH MIT`（两者均注册为普通许可） | **拒绝，码 102** | `errors=['A plain license symbol cannot be used as an exception in a "WITH symbol" statement. for token: "MIT" at position: 16']`；`invalid_symbols=['MIT']`。同表达式 `validate(..., strict=False)` 则返回规范化串、无错误（测试 `tests:2524-2538`） |
| C3 例外占据主许可位（角色颠倒） | `Classpath-exception-2.0 WITH GPL-2.0-or-later` | **拒绝，码 101** | 指向左 token `Classpath-exception-2.0`；结构化 `position=0`（测试断言 `tests:1297-1317`）；非 strict 下会生成 `L(exc=True) R(exc=False)` 的畸形复合节点 |
| C4 例外被当独立许可 | `GPL-2.0-or-later AND WxWindows-exception-3.1` | **拒绝，码 101** | `... for token: "WxWindows-exception-3.1" at position: 21`；`invalid_symbols=['WxWindows-exception-3.1']`（测试 `tests:2506-2513`）。这正是「例外不得单独选择」在解析层的强制点 |
| C5 未知的「例外样式」键 | `GPL-2.0-or-later WITH Some-Future-Exception-9.9`（词表无此键） | strict 下**码 102** | 右 token 是未知路径临时铸的 `is_exception=False` 符号，故角色校验以 102 拒绝（position 22）；非 strict 下 `unknown_license_keys()` 报 `['Some-Future-Exception-9.9']`，复合节点右槽 `exc=False` |

README 用全量 SPDX 词表记录了同一两层行为（`README.rst:132-137`）：

```text
>>> licensing.parse('unknwon with foo', validate=True, strict=True)
ExpressionParseError: A plain license symbol cannot be used as an exception
in a "WITH symbol" statement. for token: "foo" at position: 13

>>> licensing.parse('unknwon with foo', validate=True)   # strict 默认 False
ExpressionError: Unknown license key(s): unknwon, foo
```

测试侧的对应断言还有：无角色标志的字符串词表下
`gpl and bsd or lgpl with exception` 在 strict 时以 102 指向
`exception`（`tests:371-399`、`:1281-1295`）；词表显式把
`exception` 注册为 `is_exception=True` 后，strict 角色通过，仅剩
`gpl, bsd, lgpl` 三个未知键错误（`tests:401-407`）。

### 5.3 它提供什么证据

角色校验回答的是**位置—角色一致性问题**：

- 对每个 WITH 节点，机器可判定「左槽是注册许可、右槽是注册例外」；
- 对每个独立符号，机器可判定「例外角色符号没有脱离 WITH 单独出现」；
- 失败时给出错误码、 offending token 与位置，可直接进入审计整改/隔离
  流程，并作为报告中「该表达式不可直接采信」的客观证据。

它与词表已知性是**互补的两道证据**，缺一不可：

| 维度 | 词表已知性（§4） | 角色校验（§5） |
|---|---|---|
| 回答的问题 | 这个字符串是不是注册键/别名？注册角色位是什么？ | 它在 WITH 结构中的位置与其注册角色是否一致？ |
| 主要机制 | `known_symbols` + Aho-Corasick 分词 + 索引 `is_exception` | strict 下折叠期 101/102 检查 + 复合构造检查 |
| 失败信号 | `unknown_license_keys()`；未知 Token 角色位默认 False | `ExpressionParseError`（101/102）→ `ExpressionInfo.errors` |
| 证据性质 | 身份与注册表证据（canonical key、别名、角色声明） | 结构合规证据（语法槽位与角色声明匹配、例外不独立） |
| 单独使用的盲区 | 已知例外可被 `AND` 单独使用；普通许可可坐 WITH 右槽 | 依赖词表角色位；字符串/未知符号默认 `is_exception=False`，无法自证例外身份；不校验配对兼容性 |

---

## 6. 报告如何避免把例外当作可单独选择的许可

本节规定 `license-exception-list-ownership.md` 所代表的 BOM 审计报告的
**归属呈现契约**。这些规则不是排版建议，而是与实现的节点模型一一对应。

### 6.1 归属规则

1. **清单行 = 授权节点，而不是符号。**
   每行对应布尔树的一个字面量：`LicenseSymbol`（独立许可）或
   `LicenseWithExceptionSymbol`（`主许可 WITH 例外` 这一**单一授权
   条件**）。清单计数与「可选择许可」集合使用
   `license_symbols(expr, unique=True, decompose=False)`；
   本报告 §3.4 的样例因此是 **4 行节点 / 2 个 WITH 条件**，而不是
   6 个许可证。

2. **例外是节点的角色属性，永不独立成行。**
   例外以 `exception_symbol` 槽位挂在父节点下，报告中只能出现在该
   WITH 节点行的「例外条件」字段（带 `role=exception` 标签、词表
   known 状态与原文锚点）；不得出现在「许可证名称/可选项」列，不得
   计入许可证数量，不得作为 `OR` 选择的候选。解析层已为这条规则提供
   强制力：例外单独出现或位于 WITH 左槽时 strict 报 101（§5 C3/C4）。

3. **顺序契约：节点保序、节点内主先例外后。**
   节点顺序取树 DFS 首次出现顺序（即 `get_literals()` 与
   `license_symbols(decompose=False, unique=True)` 的顺序）；节点内部
   按 `decompose()` 契约固定 `[license_symbol, exception_symbol]`。
   扁平分解列表只作为**追溯附录**：必须保留 `[主, 例外]` 的相邻绑定、
   角色标注与父节点引用，禁止按字母重排后当作「唯一许可证清单」。

4. **去重与合并在节点身份上进行。**
   节点唯一化依赖 `LicenseWithExceptionSymbol` 的两侧相等性/哈希
   （`:1471-1489`），保证重复出现的同一授权条件只计一次且绑定不被
   拆散；跨报表合并时注意 `LicenseSymbol` 身份含 `is_exception`
   （`:1277-1287`），同名不同角色不得合并。

5. **双重证据门禁，不合格不出清单。**
   审计流水线使用带角色的词表（`get_spdx_licensing()`，或由索引经
   `build_spdx_licensing()`/`build_licensing()` 构建，
   `src/license_expression/__init__.py:876-908`）
   并调用 `Licensing.validate(expr, strict=True)`（默认即 strict）。
   `ExpressionInfo.errors` 非空（未知键、101、102、语法错误）时，
   该组件表达式整体进入「待裁决/不合规」分区，报告不得输出看似完整的
   许可证行；`strict=False` 的宽容解析结果只能用于诊断，不能作为合规
   结论（§5 C2、README 示例）。

6. **每个节点携带可追溯锚点。**
   报告记录：原始表达式片段、规范化渲染
   （`parsed.render('{symbol.key}')`；人类可读可用
   `render_as_readable()`，它会在混合 AND/OR 时给 WITH 子表达式加
   括号，`__init__.py:1166-1176`，测试 `:1901-1911`）、Token 位置
   区间、规范键与别名、词表/角色校验状态。推荐**单遍**
   `tokens = list(licensing.tokenize(expr, strict=True))` 后用
   `boolean.BooleanAlgebra.parse(licensing, tokens)` 建树——与
   `Licensing.parse()` 内部一致，复合对象在 Token 与树之间共享，可按
   `id(node)` 关联跨度（本报告 §3.4 即此模式，已验证）。

7. **下游必须消费扁平键时，强制携带角色与父节点。**
   若 BOM/SPDX 工具链只接受键列表，导出记录必须包含
   `role ∈ {license, exception}` 与 `parent_node`（所属 WITH 的规范
   字符串，如 `GPL-2.0-or-later WITH Classpath-exception-2.0`），
   并在报表语义上把例外归类为「授权条件」而非「许可证」。

### 6.2 本报告推荐的审计清单表（以 §3.4 表达式实跑生成）

下表就是上述契约的实例：例外没有自己的行，只作为节点行内的条件字段，
并同时给出词表证据与原文锚点。

| # | 授权节点（报告行 / 选择单位） | 节点类型 | 主许可槽位（词表证据） | 例外条件槽位（角色 + 词表证据） | 原文锚点（位置区间） |
|---|---|---|---|---|---|
| 1 | `GPL-2.0-or-later WITH Classpath-exception-2.0` | WITH 授权条件 | `GPL-2.0-or-later`；known（SPDX 键，`is_exception=false`） | `Classpath-exception-2.0`；**role=exception**；known（索引 `is_exception=true`，ScanCode 键 `classpath-exception-2.0`） | `GPL-2.0-or-later WITH Classpath-exception-2.0` @ [0, 44] |
| 2 | `MIT` | 独立许可 | `MIT`；known（`is_exception=false`） | —（无例外槽位） | `MIT` @ [51, 53] |
| 3 | `Apache-2.0` | 独立许可 | `Apache-2.0`；known（`is_exception=false`） | — | `Apache-2.0` @ [58, 67] |
| 4 | `LGPL-2.1-only WITH Qt-LGPL-exception-1.1` | WITH 授权条件 | `LGPL-2.1-only`；known（别名 `LGPL-2.1`） | `Qt-LGPL-exception-1.1`；**role=exception**；known（别名 `Nokia-Qt-exception-1.1`，`is_exception=true`） | `LGPL-2.1-only WITH Qt-LGPL-exception-1.1` @ [73, 112] |

合计：**4 个授权节点**（2 个独立许可 + 2 个 WITH 授权条件）；涉及
6 个注册键，其中 2 个是例外条件，**不计入可选择许可证数**。
该表达式经 `validate(strict=True)` 无错误（所有成员词表已知且
位置—角色一致）。

作为对照，以下呈现方式在本报告中被明确禁止（均来自实现的真实输出路径）：

- 直接把 `license_keys()` 的 6 个字符串作为 6 行许可证清单；
- 把 `unknown_license_keys()` 结果当作许可证列表（它只表示「词表外
  符号」，不表示许可身份）；
- 按扁平键字母序生成「唯一许可证清单」，切断 `[主许可, 例外]` 相邻
  关系；
- 在 UI/报告中给例外键单独提供「许可证详情/选择」链接而不挂载父
  WITH 节点；
- 用 `parse()` 默认（`strict=False`）或纯字符串词表的解析结果出具
  合规结论——此时角色位全部默认为 False，101/102 证据不存在。

### 6.3 报告生成器参考骨架

```python
import boolean
from license_expression import get_spdx_licensing, LicenseWithExceptionSymbol

licensing = get_spdx_licensing()          # 带 is_exception 角色的注册词表
expression = "GPL-2.0-or-later WITH Classpath-exception-2.0 AND MIT"

info = licensing.validate(expression, strict=True)   # 证据门禁（validate 默认 strict）
if info.errors:
    # 整体隔离：info.errors / info.invalid_symbols 进入整改队列
    ...
else:
    tokens = list(licensing.tokenize(expression, strict=True))
    parsed = boolean.BooleanAlgebra.parse(licensing, tokens)  # 与 Licensing.parse 同路径

    spans = {}
    for obj, raw, pos in tokens:
        if isinstance(obj, LicenseWithExceptionSymbol):
            spans[id(obj)] = (raw, pos, pos + len(raw) - 1)

    # 报告行 = 节点；例外只作为节点的角色属性
    for node in licensing.license_symbols(parsed, unique=True, decompose=False):
        if isinstance(node, LicenseWithExceptionSymbol):
            main = node.license_symbol          # 主许可槽
            exc = node.exception_symbol        # 例外条件槽（role=exception）
            raw, start, end = spans[id(node)]  # 可追溯锚点
            ...
        else:
            ...  # 独立许可节点
```

---

## 7. 证据边界与审计注意事项

- 本报告的结论针对 `license-expression` 的**解析、归属与校验机制**；
  它不评价具体许可—例外组合的法律充分性，也不替代 BOM 数据采集。
- 角色校验的强度取决于词表质量：必须使用带 `is_exception` 的词表
  （内置 SPDX/ScanCode 索引或等效数据）。纯键字符串列表会让所有符号
  的角色默认为普通许可，strict 下连合法的 `A WITH 注册例外` 也会因
  右槽 `is_exception=False` 触发 102（见 `tests:1281-1295`）。
- `strict=False` 是有意保留的宽容模式（用于解析含未知/非标准命名的
  表达式，见 `tests:2533-2538` 与 `test_with_unknown_symbol_*` 系列
  `:1331-1354`）；审计报告可以展示其解析结构，但必须标注「未通过角色
  校验」。
- 布尔化简/等价比较（`simplify()`、`is_equivalent()`）以节点为原子
  字面量进行，不会把 WITH 对拆成两个可独立参与布尔运算的项；
  `dedup()` 明确保留 OR 选择、不把选择项化简掉（`__init__.py:707-784`），
  这与「例外不可单独选择」的归属原则一致。
- 最近合并的 trailing-operator 修复（HEAD `2efada2`，CHANGELOG
  v30.4.5）保证 `GPL-2.0-or-later WITH` 这类残缺表达式在 `validate()`
  下产生错误而非静默生成不完整节点（测试 `:2554-2577`）。

---

## 8. 复现方式

```bash
cd /srv/fb2/mei8085/0842-license-expression-1-09be43b4
python3 -m venv .audit-venv
.audit-venv/bin/pip install "boolean.py>=4.0" pytest
PYTHONPATH=src .audit-venv/bin/python -m pytest tests/ -q
# 本报告生成时结果：191 passed

PYTHONPATH=src .audit-venv/bin/python - <<'PY'
from license_expression import Licensing, LicenseSymbol
l = Licensing([
    LicenseSymbol("GPL-2.0-or-later", is_exception=False),
    LicenseSymbol("Classpath-exception-2.0", is_exception=True),
])
expr = "GPL-2.0-or-later WITH Classpath-exception-2.0"
print(l.license_symbols(expr, unique=True, decompose=False))  # 1 个授权节点
print(l.license_symbols(expr, unique=True, decompose=True))   # [主许可, 例外]
# 角色校验实例（101/102 输出）见正文 §5.2 的 C1-C5 与 §6.3 骨架
PY
```

本报告全部序列、位置与计数均来自上述实现的实跑输出，并与
`tests/test_license_expression.py` 中既有的顺序/校验断言交叉核对；
分析过程未修改 `src/` 与 `tests/` 任何文件。

---

## 9. 关键代码索引

| 关注点 | 位置 |
|---|---|
| 错误码 101/102 定义（例外错位 / 普通许可充当例外） | `src/license_expression/__init__.py:71-86` |
| `Licensing` 初始化与 `known_symbols` 词表映射、词表校验 | `src/license_expression/__init__.py:247-300` |
| `license_symbols()`（decompose/unique 顺序总控） | `src/license_expression/__init__.py:336-369` |
| `primary_license_key()`（始终取最左主许可） | `src/license_expression/__init__.py:387-402` |
| `license_keys()` / `unknown_license_symbols()` | `src/license_expression/__init__.py:404-468` |
| `parse()`（`strict=False` 默认） | `src/license_expression/__init__.py:476-559` |
| `validate()`（`strict=True` 默认，`ExpressionInfo`） | `src/license_expression/__init__.py:786-834`；`ExpressionInfo` `:139-186` |
| `tokenize()` 管线（未知符号聚合 → WITH 折叠） | `src/license_expression/__init__.py:561-613` |
| 高级分词器播种键与别名 | `src/license_expression/__init__.py:615-650` |
| 未知 Token 铸为 `LicenseSymbol`（角色默认 False） | `src/license_expression/__init__.py:911-956`（`:935`） |
| WITH 三元组分组与折叠、strict 角色检查 | `src/license_expression/__init__.py:959-1142` |
| `LicenseSymbol`（`is_exception`、身份含角色位） | `src/license_expression/__init__.py:1209-1339` |
| `LicenseWithExceptionSymbol`（单一 Symbol、`decompose` 主先例外后、eq/hash、渲染） | `src/license_expression/__init__.py:1403-1522` |
| `ordered_unique()` 保序去重 | `src/license_expression/__init__.py:1601-1612` |
| `validate_symbols()` 词表唯一性/角色校验 | `src/license_expression/__init__.py:1649-1770` |
| SPDX 词表构建（`spdx_license_key` + 别名 + `is_exception`） | `src/license_expression/__init__.py:846-908` |
| 顺序权威断言 `test_license_symbols` / 主许可 | `tests/test_license_expression.py:1804-1893` |
| strict 角色错位断言（101/102、位置） | `tests/test_license_expression.py:371-407`、`:1281-1329` |
| `validate()` 例外专项（AND 误用、WITH 误用、strict=False） | `tests/test_license_expression.py:2490-2538` |
| WITH Token 流与别名解析 | `tests/test_license_expression.py:1528-1557` |
| 文档中的 strict/unknown 双层行为示例 | `README.rst:114-145` |
