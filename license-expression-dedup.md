# license-expression 合并去重路径拒绝服务风险分析

- 审查对象：`license-expression` 快照（分支 `task/854`，HEAD `2efada2`，合并 PR #126「fix/validate-trailing-operators」；`setup.cfg` 版本 30.4.4，`CHANGELOG.rst` 顶部为 v30.4.5）
- 审查范围：`src/license_expression/__init__.py`（1829 行，解析/`dedup`/`validate`/`combine_expressions`）、`src/license_expression/_pyahocorasick.py`（纯 Python Aho-Corasick 分词器，649 行），以及第三方依赖 `boolean.py`（声明 `>= 4.0`；实测 5.0 与 4.0）
- 场景假设：在线物料清单（BOM）扫描服务接收外部提交的许可表达式，服务合并声明并消除重复项；攻击者控制表达式字符串结构，但不具备跨扫描作业耗尽资源的权限
- 结论性质标注：**【代码已证明】** 表示可由本快照代码直接推导并经本机实测复现；**【需部署证据】** 表示取决于服务的装配方式、并发模型与流量分布，仓库本身无法证明

---

## 1. 结论摘要

**存在可被单个外部表达式触发的、处理成本随输入规模超线性放大的路径，以及一条在约 1 KB～10 KB 级输入上即可触发的未捕获递归失败路径。** 风险集中在「解析之后的合并去重」而不是词法/语法解析本身：

| 编号 | 路径 | 输入形态 | 工作量关系（代码推导） | 实测锚点（本机） | 性质 |
|---|---|---|---|---|---|
| R1 | `Licensing.dedup()` 宽节点成员去重 | M 个互不相同的许可项平铺为 `a1 and a2 …` | Θ(M²) 次 `LicenseSymbol.__eq__`（`__init__.py:768-771` 的 `e not in unique_expressions` 线性表查找） | M=6400、64 KB 输入，`dedup` 2.15 s；M 翻倍耗时约 ×4 | 【代码已证明】 |
| R2 | `dedup()` 深层嵌套 **AND 链** + 逐层 AND 展平 | D 层右深 `(a0 and (a1 and …))`，叶节点互不相同 | Θ(D³) 次相等比较：每层对不断增长的展平列表重跑 Θ(k²) 去重，Σk²=Θ(D³) | D=2000、23 KB 输入，`dedup` 149 s；D=4000、47 KB 时 >300 s 被超时杀掉；D=400 时实测 `__eq__` 调用 10,748,006 次 ≈ D(D+1)(D+2)/6 | 【代码已证明】（最严重放大） |
| R3 | 深嵌套导致递归失败 | 括号/算子嵌套深度 ≈ 900～1000（默认 `recursionlimit=1000`） | `dedup` 自身递归（`__init__.py:743`）、`render`/`str`/`get_literals` 均为递归遍历；`RecursionError` 不是 `ParseError`，`parse()` 的 `except ParseError`（`__init__.py:545`）不会捕获 | 深度 999、8 KB 输入：`dedup`/`str` 约 22 ms 后抛 `RecursionError`；`validate` 在深度 899 即失败 | 【代码已证明】 |
| R4 | 深层嵌套 **OR 链** | D 层右深 OR 链、叶节点互异 | Θ(D²)：`combine_expressions` 用 `{str(x): x}` 去重（`__init__.py:1823`），每个递归层对嵌套子树做一次递归 `str()` 渲染 | D=2000、21 KB：`dedup` 3.36 s（D 翻倍耗时约 ×5） | 【代码已证明】 |
| R5 | `Licensing.validate()` / `license_symbols(unique=True)` 旁路径 | 宽表达式 | `validate` 对同一字符串最多完整解析 3 次（`__init__.py:810,822,825`）；`ordered_unique`（`__init__.py:1601-1612`）对符号对象做 Θ(M²) 比较 | M=6400：`parse` 0.082 s vs `validate` 0.741 s；`license_symbols(unique=True)` M=6000 为 1.90 s | 【代码已证明】（常数/二次放大） |
| R6 | AC 分词器 `filter_overlapping` 嵌套删除 | 大量重叠/包含 Token | 理论 O(T²) 列表删除移位（`_pyahocorasick.py:466-497`），但 Token 数由固定许可库自动机与输入词数决定，未找到攻击者可把候选 Token 数放大到超 O(L) 的路径 | 正常/对抗词流实测分词为线性量级 | 代码复杂度可见，可利用性【需部署证据】 |

**不会显著放大的部分（已实测排除或降级）：**

- 词法分析与 boolean.py 语法解析是**迭代式显式 AST 栈**（`boolean/boolean.py:180-391`），不是递归下降；纯括号深嵌套（`((((a))))`，深度 1099）解析约 24 ms 成功，不触发递归。
- 单个超长许可键是线性成本：1 MB 连续键的 `parse/dedup/str` 约 14 ms；键字符校验正则 `^[-:\w\s\.\+]+$`（`__init__.py:1204`）无回溯灾难。
- 内存增长平缓：M=30000 的 `combine_expressions` 列表 RSS 约 25 MB；D=2000 三次路径 RSS 约 17 MB。未观察到指数级内存膨胀。
- `combine_expressions([字符串…])` 批量合并本身近似线性（M=30000 为 0.37 s），其字典去重按渲染字符串进行；二次/三次放大发生在**合并结果再经 `dedup()`** 或把拼接字符串交给 `dedup()` 时。

**防护结论：** 在服务入口、任何库处理之前加一层**纯线性、带早退的准入校验**（长度/字节数、括号深度、许可项数、括号数），即可让 R1～R5 在危险处理发生前被拒绝；该校验是纯过滤器，不改写任何被接受的输入，因此合法声明的许可选择语义（OR 选项保留）与首次出现次序与现有库行为完全一致。推荐默认档位下，项目自带测试语料 754 个表达式样例 **0 误拒**，684 个可处理样例加防护前后 `dedup` 结果逐字一致。运行时再以「适度递归上限 + 有 CPU/内存/墙钟预算的工作进程」作为兜底。

---

## 2. 实际处理流水线与关键实现事实

服务侧典型调用链（本库提供的两个主入口）：

```
外部字符串
  └─ Licensing.parse(expression)                 __init__.py:476
       ├─ Licensing.tokenize(...)                __init__.py:561
       │    ├─ get_advanced_tokenizer()  惰性构建纯 Python AC 自动机（关键字 + 已知键/别名）
       │    │                                    __init__.py:615-650；_pyahocorasick.py:Trie
       │    ├─ AdvancedTokenizer.tokenize()      _pyahocorasick.py:377
       │    │    ├─ Trie.iter()  AC 搜索 + 失败链输出      _pyahocorasick.py:264-375
       │    │    └─ filter_overlapping()  排序 + 嵌套删除   _pyahocorasick.py:430-498
       │    ├─ build_symbols_from_unknown_tokens() 连续未知词合并为一个 LicenseSymbol
       │    │                                    __init__.py:911-956（先 list(tokens)，:916）
       │    ├─ 过滤空白 Token                      __init__.py:595
       │    └─ replace_with_subexpression_by_license_symbol()
       │         把 "A with B" 三元组合并为 LicenseWithExceptionSymbol
       │                                    __init__.py:1018-1142；分组器 :959-1002
       └─ boolean.BooleanAlgebra.parse(tokens)  迭代式 AST 栈构造表达式树
                                                boolean/boolean.py:180-391
  └─ Licensing.dedup(expression)                __init__.py:707   ← 去重主战场
       ├─ self.parse(expression)（字符串时才真正解析；对象直接返回，:518-519）
       ├─ 递归对每个 AND/OR 子节点 self.dedup(arg)         :743
       ├─ AND 节点逐层展平嵌套 AND（OR 不展平）            :758-766
       ├─ 线性表成员去重 unique_expressions                :768-771
       └─ 多于 1 个唯一项时 combine_expressions(expressions, …, unique=True)
                                                          :776-781
            ├─ 对每个元素 licensing.parse(le, simple=True)  :1818（已是 Expression 则原样返回）
            ├─ {str(x): x for x in expressions} 按渲染串去重 :1820-1823
            └─ relation(*expressions) 构造新 AND/OR        :1828-1829
```

几个对复杂度判断起决定作用的实现事实：

1. **库本身没有任何输入上限**：全仓搜索 `recursionlimit / max_* / limit / timeout`（排除数据路径与错误码）在 `__init__.py`、`_pyahocorasick.py` 中无任何防护；`Licensing` 也不读取环境变量或框架配置。
2. **相等性与哈希的代价不对称**：`LicenseSymbol.__eq__` 比较 `key` 字符串与 `is_exception`（`__init__.py:1280-1287`），`__hash__` 哈希 `(key, is_exception)`（`:1277-1278`），二者一致且廉价；但 `dedup` 不用哈希集合，而用 `list` 的 `in`（线性扫描）。`boolean.Expression.__eq__` 对复合节点构造 `frozenset(self.args)`（`boolean.py:851-852`），`Expression.__hash__` 递归 `hash(frozenset(map(hash, self.args)))`（`boolean.py:829`）——复合节点比较/哈希是整棵子树规模的递归成本。
3. **`dedup` 的输出次序语义是「首次出现优先」**：`unique_expressions` 按遍历顺序追加（`:768-771`）；`combine_expressions` 的字典推导在键已存在时保留首次插入位置（`:1823`，Python 3.7+ 字典有序）。AND 嵌套只展平、不排序；OR 选择项不做布尔化简（docstring `:726-728`，测试 `tests/test_license_expression.py:759-764`）。这与 `Expression.simplify()` 完全不同——后者会排序并施加吸收/消元等布尔定律（`boolean.py:1274-1429`，库测试见 `tests:808-814`，输出会变成 `GPL-2.0 OR bsd OR (LGPL-2.1 AND mit)` 的排序规范形）。
4. **异常边界不覆盖递归失败**：`Licensing.parse` 只 `except ParseError`（`:545`）并包装为 `ExpressionParseError`；`RecursionError`（继承 `RuntimeError`）会原样穿透 `parse`、`dedup`、`validate`（`validate` 只捕获 `ExpressionParseError`/`ExpressionError`，`:811-818`）。

---

## 3. 输入规模与工作量的关系（实现推导 + 实测）

测试方法：在本快照上以 `PYTHONPATH=src` 运行仓库代码，Python 3.12.3；`boolean.py` 分别用 5.0（pip 最新）与 4.0（声明下限）。每个规模独立进程、`timeout` 兜底，时间取 `time.perf_counter` 墙钟；机器为共享容器规格，**绝对秒数随硬件变化，但标度律（指数/三次方）与调用计数是代码级事实**。

### 3.1 线性阶段：分词与解析 ≈ O(L)

- 简单分词正则 `_simple_tokenizer`（`__init__.py:125-136`）与 AC 底层 `_tokenizer`（`_pyahocorasick.py:633-642`）均为无嵌套量词的线性交替；`get_tokens` 中的 `str.lower()` 与 `re.split` 为 O(L)。
- 高级分词器对每个输入词做一次集合判定/自动机转移，失败链输出长度受**固定许可库**的键后缀关系限制（与攻击者输入长度无关的常数上界）；`filter_overlapping` 排序 O(T log T)，其后的删除循环在「不相交即 break」的正常情形下为 O(T)，仅在大量包含/重叠时退化为列表删除移位的 O(T²)。
- boolean.py 解析器用嵌套 list 充当显式栈（`ast = [ast, TOKEN_LPAR]` 等，`boolean.py:217-349`），无 Python 递归；收尾构造节点也是逐层迭代。
- 实测：纯括号深度 1099（`(`×1099 + `a` + `)`×1099，8.8 KB）解析 0.024 s 成功；1 MB 单键解析 0.0145 s。

**推导结论：解析阶段本身不是放大点；成本超线性部分全部在 `dedup` 及其调用的渲染/比较中。**

### 3.2 R1：平坦宽节点的 Θ(M²) 成员去重

构造：`s = " and ".join(f"k{i:0{w}d}" for i in range(M))`，使用无已知符号的 `Licensing()`（每个未知词经 `build_symbols_from_unknown_tokens` 成为**新的** `LicenseSymbol` 对象），计时 `l.dedup(s)`（内部含一次字符串解析）：

| M（许可项） | 输入字符数 L | `parse` | `dedup` |
|---:|---:|---:|---:|
| 100 | 895 | 0.0014 s | 0.0018 s |
| 200 | 1,795 | 0.0027 s | 0.0048 s |
| 400 | 3,595 | 0.0050 s | 0.0135 s |
| 800 | 7,195 | 0.0112 s | 0.0427 s |
| 1,600 | 15,995 | ≈0.02 | 0.1474 s |
| 3,200 | 31,995 | ≈0.04 | 0.5606 s |
| 6,400 | 63,995 | ≈0.07（同型 M=6400 固定宽键实测 0.082 s） | **2.1475 s** |

OR 关系同规模：M=3200 → 0.567 s；M=6400（57,596 字符）→ **2.200 s**，与 AND 同阶。

**推导**：`dedup` 在该节点执行

```python
unique_expressions = []
for e in expressions:
    if e not in unique_expressions:   # list.__contains__ → 逐项 LicenseSymbol.__eq__
        unique_expressions.append(e)
```

M 个互异项的相等比较次数为 M(M−1)/2 = Θ(M²)；每次比较是一次 Python 层 `__eq__` 调用加字符串比较。注意 CPython 的富比较先做指针同一性判断，但攻击者构造的未知符号是逐 Token 新建的不同对象，同一性不命中。

**生产许可库配置下的边界**：用 `get_spdx_licensing()`（2447 个已知符号、AC 自动机）枚举全部 2447 个不同 SPDX 键（81,906 字符）：首次解析（含自动机构建）0.032 s，`dedup` 0.316 s——已知键在自动机输出中复用同一 symbol 对象，**重复**键可走同一性快路径，但**互异**键仍触发 Θ(M²) 结构比较（M 受许可库大小上界约束，约 2.5k）。对未知 Token 走生产分词器的对抗输入（`zzunk000…`，M=2000，28 KB）：解析 0.032 s、`dedup` 0.238 s，与裸 `Licensing()` 同阶。攻击者可自由提供无限多互异的未知键，因此 M 没有来自许可库的上界。

### 3.3 R2：深层嵌套 AND 链的 Θ(D³) 放大（最严重路径）

构造右深链且**叶节点全部互异**（使去重无法坍缩）：

```python
s = f"(a{D-1} and a{D})"
for i in range(D-2, -1, -1):
    s = f"(a{i} and {s})"
# 形如 (a0 and (a1 and (a2 and … (a{D-1} and a{D})…)))
```

设链上有 D 个 AND 节点、D+1 个互异叶符号，L ≈ 11D（键宽随位数略增）。`dedup` 的执行结构产生三次方：

1. 顶层先递归 `dedup(内层 AND)`（`:743`），递归到底；
2. 每个 AND 层在递归返回后执行 **AND 展平**（`:758-766`）：子层 `dedup` 返回的是经 `combine_expressions` 重建的**扁平 AND**（其 `.args` 已是该子树全部叶符号），父层 `flattened.extend(e.args)` 把增长后的全部叶项收进当前层列表；
3. 每层对大小 k = 2,3,…,D+1 的展平列表重跑 Θ(k²) 的成员去重；
4. 随后 `combine_expressions` 再做一次按 `str(x)` 的字典去重与节点重建（Θ(k)，且 `str(符号)` 廉价）。

总相等比较次数：

\[
\sum_{k=2}^{D+1}\frac{k(k-1)}{2} = \frac{D(D+1)(D+2)}{6} = \Theta(D^3)
\]

cProfile 实测 D=400：`LicenseSymbol.__eq__` 调用 **10,748,006** 次，与公式值 10,746,800 几乎完全一致（差额来自少量附加比较）；`dedup` 递归 400/1 次、`combine_expressions` 400 次、`parse` 81,000 次（每层 combine 对 k 个元素各调用一次 `parse`，对象原样返回）。

墙钟实测（为越过递归限制，进程内 `setrecursionlimit(20000)`；这模拟「服务调大了递归上限」的最坏部署）：

| D | L（字符） | `parse` | `dedup` |
|---:|---:|---:|---:|
| 300 | 3,194 | 0.009 s | **0.715 s** |
| 600 | 6,494 | 0.014 s | **4.953 s** |
| 1,000 | 10,895 | 0.022 s | **20.91 s** |
| 2,000 | 22,895 | 0.043 s | **149.26 s** |
| 4,000 | 46,895 | 0.092 s | >300 s（`timeout` 杀掉；按三次方拟合约 1.2×10³ s） |

相邻倍增耗时比约 6.9～7.1（理论 8），随高阶项占比下降趋向 Θ(D³)。同一负载在 **boolean.py 4.0** 下 D=400 为 1.62 s（5.0 下约 1.3～1.7 s），在 **SPDX 生产分词器**下 D=300/600 的 `dedup` 分别为 0.48 s / 3.75 s——**该放大不依赖特定 boolean 版本或是否装载许可库**。

补充「梳状」树（每层带 B 个平铺侧枝 + 一个深子链，D 层、约 T=DB 个项）实测：(D=32,B=16,T≈513) 0.16 s；(D=64,B=16,T≈1025) 1.20 s；(D=32,B=32,T≈1025) 0.61 s。说明**深度与宽度两个维度共同决定工作量**，防护必须同时限制二者。

**攻击者视角的性价比**：约 23 KB 的请求可让单作业 CPU 占用约 150 s；约 47 KB 可超过 20 分钟。输入只需可通过语法（括号与 `and` 即可，键名用任意合法字符如 `a0`…，`LicenseSymbol` 允许字母数字与 `-:._+ 空格`）。

### 3.4 R4：深层 OR 链的 Θ(D²) 重复渲染

OR 节点在 `dedup` 中**不做展平**（`:757` 注释明确只展平 AND），每层的直接参数只有「一个符号 + 一个内层 OR」，成员比较本身便宜；但每层调用 `combine_expressions` 时执行 `{str(x): x for x in expressions}`（`:1823`），对嵌套 OR 子树的 `str()` 走 `boolean.Function.__str__` 的递归拼接（`boolean.py:1068-1075`，项目侧 `RenderableFunction.render` 同样递归，`__init__.py:1556-1559`），第 i 层渲染代价 Θ(D−i)，合计 Θ(D²)。实测互异叶 OR 链（递归上限 20000）：D=500 → 0.143 s；D=1000 → 0.674 s；D=2000（20.9 KB）→ 3.36 s。对同一棵树只渲染一次的 `str(parsed)` 仅 0.004 s，证明成本来自去重循环中的重复递归渲染。

### 3.5 R3：递归失败路径的精确阈值

默认 `sys.getrecursionlimit()=1000`、Python 3.12。使用**重复叶** `a` 的右深 AND 链（去重在回溯时逐层坍缩为单个符号，因此干净地隔离出「递归深度」这一变量）：

| D（树深） | L | `parse`（迭代） | `dedup` | `str()` | `validate()` |
|---:|---:|---|---|---|---|
| 300 | 2,401 | 0.007 s OK | 0.007 s OK | 0.007 s OK | 0.020 s OK |
| 900 | 7,201 | 0.021 s OK | 0.021 s OK | 0.022 s OK | **RecursionError（0.039 s）** |
| 1,000 | 8,001 | 0.022 s OK | **RecursionError（0.022 s）** | **RecursionError（0.022 s）** | **RecursionError（0.044 s）** |
| 1,100 | 8,801 | 0.024 s OK | RecursionError | RecursionError | RecursionError |

`validate` 更早失败，是因为它在 `parse` 之外还经 `validate_license_keys → unknown_license_keys → license_symbols → Expression.get_literals()`（`boolean.py:677-687`，递归）与末尾 `str(parsed_expression)`（`__init__.py:833`）叠加了更多 Python 栈帧。

关键性质：

- 失败输入极小（约 8 KB）、失败很快（几十毫秒），**不是 CPU 放大，而是可靠性/异常处理问题**：`RecursionError` 不被库包装，若服务边界只捕获 `ExpressionError`/`ExpressionParseError`，会变成未处理异常（通常表现为 500；在某些 WSGI/ASGI 或任务队列封装下可能导致该作业失败、worker 被框架重启或连接异常）。
- 若服务把 `recursionlimit` 调大（常见于「深 JSON/深表达式」适配），R3 的阈值随之抬高，而 R2/R4 的三次方/二次方成本会在更高深度上完整释放——**调大递归上限会把「快速失败」换成「长时间 CPU 占满」**。实测把上限设为 300 或 500 时，D=2000 的三次方负载在约 0.042 s 内即以 `RecursionError` 失败（对比上限 20000 时 149 s）。

### 3.6 R5：`validate()` 与 `license_symbols(unique=True)` 的二次成本

- `Licensing.validate` 先 `self.parse(expression, strict=strict)`（`:810`）；随后 `self.validate_license_keys(expression)`（`:822`）→ `unknown_license_keys` → `unknown_license_symbols` → `license_symbols` → **再次 `self.parse(expression)`**（`__init__.py:361`）；当存在未知键（外部提交的常态）时，`except` 分支又调用 `self.unknown_license_keys(expression)`（`:825`）完成**第三次**完整分词+解析。三次流水线均含 AC 分词、重叠过滤、WITH 分组。
- `license_symbols(unique=True)`（默认值，`:336`）对 `get_literals()` 结果调用 `ordered_unique`（`:368`），该函数用 `if item in uniques`（`__init__.py:1609`）对 **`LicenseSymbol` 对象**做 Θ(M²) Python 相等比较：实测 M=2000 → 0.234 s，M=6000 → 1.90 s。`validate` 内部的键去重走 `_keys(..., unique=True)` 的**字符串** `ordered_unique`（`:432`），比较在 C 层进行，常数较小但仍是 Θ(M²)；宽表达式实测 `validate` M=6400 为 0.741 s（同输入 `parse` 仅 0.082 s，约 9 倍）。
- 这些路径不产生 R2 的三次方（没有逐层嵌套展平），但在服务以 `validate()` 作为入口校验时会叠加 2～3 倍流水线与二次去重。

### 3.7 复杂度总表（按攻击者可控的结构参数）

| 输入结构（规模参数） | `parse`/分词 | `dedup`（本库实现） | 递归失败风险 |
|---|---|---|---|
| 长度 L 的普通表达式 | O(L) | O(L)（无重复时） | 仅树深 > ~900 时 |
| M 个互异平铺项（AND 或 OR） | O(L) | **Θ(M²)** | 无（树深 1） |
| D 层互异叶 AND 链 | O(L)=O(D) | **Θ(D³)** | D ≳ 1000 时 `RecursionError` |
| D 层互异叶 OR 链 | O(D) | **Θ(D²)**（重复渲染） | 同上 |
| D 深 × B 宽梳状 AND | O(DB) | 约 Θ(D·T²)，T≈DB（实测随 D、B 双增） | 受原始括号深度约束 |
| 重复叶深链 | O(D) | O(D)（逐层坍缩） | D ≳ 900 即失败（`validate` 更早） |
| 单键长度 L | O(L) | O(L) | 无 |
| `combine_expressions(M 个字符串)` 列表 | O(ΣLᵢ) | 字典去重近似 O(ΣLᵢ) | 无；但结果再 `dedup` 则回到上表 |

---

## 4. 对服务场景的风险判定

1. **「解析和合并去重后是否存在处理成本显著放大的路径」——存在，且由代码直接证明。** 最严重的 R2 把约 23 KB 的攻击者输入放大为约 150 s 单作业 CPU（标度 Θ(D³)），R1/R4/R5 提供 Θ(M²)/Θ(D²) 的多条替代构造；R3 保证任何接近默认递归阈值的深结构都会以未捕获 `RecursionError` 失败。攻击者只需控制表达式字符串中的括号嵌套与项数，不需要接触服务配置或许可库。
2. **「是否存在递归失败路径」——存在。** 默认配置下深度约 900～1000（约 7～9 KB）即触发；异常类型不被库的 ParseError 边界转换。
3. **与威胁模型的对应**：题设明确攻击者「没有权限耗尽其他扫描作业的处理资源」，因此本分析不主张跨租户/跨作业的资源耗尽；可代码证明的影响是**攻击者自己提交的那个扫描作业**可被拖到分钟级 CPU 或直接异常失败。若服务用有限 worker 池并发处理这类提交，单个恶意作业占用 worker 会降低同池其他作业的吞吐——**这一链路是否构成服务级 DoS 取决于部署并发/超时/隔离方式，属【需部署证据】**（见第 7 节）。
4. 库本身被广泛用作底层依赖（ScanCode/DejaCode 等），但本任务边界是该库的实际代码与其接入方式；不在仓库内的服务代码不在审查范围内。

---

## 5. 危险处理发生前生效的接入防护方案

防护原则：**在调用 `Licensing.parse/dedup/validate`（乃至构造/缓存自动机之后的处理）之前**，用一个 O(L)、可早退、不解析语义的准入扫描把第 3 节的结构参数限制在「最坏工作量低于 SLO 预算」的档位；拒绝而非截断/改写。下面是已在本快照上实测验证的参考实现（仅用标准库，可直接放在服务边界模块；等价脚本在分析过程中已运行验证，语料与攻击用例结果见 6.2）：

```python
# admission_guard.py —— 在任何 license_expression 处理之前调用 admit()/guarded_dedup()
from __future__ import annotations
import re
from dataclasses import dataclass

_KEYWORD_WORDS = frozenset({"and", "or", "with"})  # 与库 KEYWORDS 一致，匹配大小写不敏感

_SCAN_RE = re.compile(
    r"""
    (?P<symop>[^\s\(\)]+)
     |
    (?P<space>\s+)
     |
    (?P<lpar>\()
     |
    (?P<rpar>\))
    """,
    re.VERBOSE | re.MULTILINE | re.UNICODE,
)


class ExpressionAdmissionError(ValueError):
    def __init__(self, reason, limit=None, observed=None):
        self.reason, self.limit, self.observed = reason, limit, observed
        msg = reason
        if limit is not None and observed is not None:
            msg = f"{reason} (limit={limit}, observed={observed})"
        super().__init__(msg)


@dataclass(frozen=True)
class AdmissionLimits:
    max_chars: int = 65_536        # 解码后字符数，O(1) 检查
    max_utf8_bytes: int = 262_144  # 线上字节数
    max_paren_depth: int = 64      # 原始括号最大嵌套深度（保守计数）
    max_terms: int = 1_024        # 非 and/or/with 的词段数，约束 Θ(M²)/Θ(D³)
    max_word_tokens: int = 4_096  # 词段总数（含算子词）兜底
    max_parens: int = 512          # 括号字符总数


@dataclass(frozen=True)
class AdmissionReport:
    chars: int
    utf8_bytes: int
    max_paren_depth: int
    parens: int
    word_tokens: int
    terms: int


def inspect_expression(expression, limits: AdmissionLimits | None = None) -> AdmissionReport:
    limits = limits or AdmissionLimits()
    if not isinstance(expression, str):
        raise ExpressionAdmissionError("expression must be a string")

    chars = len(expression)
    if chars > limits.max_chars:  # O(1)，超长输入在任何扫描前拒绝
        raise ExpressionAdmissionError("license expression too long", limits.max_chars, chars)

    utf8_bytes = len(expression.encode("utf-8", errors="replace"))
    if utf8_bytes > limits.max_utf8_bytes:
        raise ExpressionAdmissionError(
            "license expression too large on the wire", limits.max_utf8_bytes, utf8_bytes)

    depth = max_depth = parens = word_tokens = terms = 0
    for match in _SCAN_RE.finditer(expression):  # 惰性线性扫描，越限即抛（早退）
        g = match.groupdict()
        if g.get("space"):
            continue
        if g.get("lpar") or g.get("rpar"):
            parens += 1
            if g.get("lpar"):
                depth += 1
                max_depth = max(max_depth, depth)
                if depth > limits.max_paren_depth:
                    raise ExpressionAdmissionError(
                        "parenthesis nesting too deep", limits.max_paren_depth, depth)
            else:
                depth = max(0, depth - 1)  # 不平衡右括号交给库报精确语法错误
            if parens > limits.max_parens:
                raise ExpressionAdmissionError(
                    "too many parentheses", limits.max_parens, parens)
            continue

        word = g["symop"]
        word_tokens += 1
        if word_tokens > limits.max_word_tokens:
            raise ExpressionAdmissionError("too many lexical tokens",
                                           limits.max_word_tokens, word_tokens)
        if word.lower() not in _KEYWORD_WORDS:
            terms += 1
            if terms > limits.max_terms:
                raise ExpressionAdmissionError("too many license terms",
                                               limits.max_terms, terms)

    return AdmissionReport(chars, utf8_bytes, max_depth, parens, word_tokens, terms)


def admit(expression, limits=AdmissionLimits()) -> AdmissionReport:
    return inspect_expression(expression, limits)


def guarded_dedup(licensing, expression, limits=AdmissionLimits()):
    """准入通过后调用**未修改的** Licensing.dedup；被拒输入不会进入解析。"""
    admit(expression, limits)
    return licensing.dedup(expression)
```

### 5.1 各限制与已证明成本的对应关系

- `max_chars / max_utf8_bytes`：在 O(1)/C 层长度检查阶段拦截超大载荷，约束分词、正则、渲染与内存；必须与网关/框架的请求体上限（如 nginx `client_max_body_size`、框架 `MAX_CONTENT_LENGTH`）形成同一档位的双层配置——传输层拒绝发生在 Python 之前，成本最低。
- `max_paren_depth`：**直接消灭 R2/R3/R4 的深度维度**。深度上限 64 时，纯 AND 链的理论相等比较 ≤ 64·65·66/6 ≈ 4.5 万次（本机毫秒级），递归深度远低于任何递归阈值；实测 D=64 链（633 字符）准入后 `dedup` 为毫秒级。注意该扫描按**原始括号**计数，会把许可名内部的括号也算入——这是刻意保守（默认 vendored 的 SPDX/ScanCode 索引 5225 个键/别名中**没有任何含括号者**，最大键长 61；自定义许可库若大量使用带括号名称，可适当放宽或改用与库一致的分词器做深度统计）。
- `max_terms`：约束 R1 的 Θ(M²) 与梳状树宽度。默认 1024 项时，平坦 AND 的相等比较 ≤ ≈ 52 万次（按实测常数约 0.05～0.2 s 量级）；实测 2048 项平铺在第 1025 项即被拒（3.3 ms）。
- `max_word_tokens / max_parens`：粗糙的总量兜底，防止用算子词/括号构造接近上限但绕过 `terms` 计数的结构。
- 扫描自身成本有界：正则为线性且**越限早退**；100 MB 单字符串在字符数 O(1) 检查处 0.03 ms 被拒；23 KB 的 R2 载荷在深度达到 65 时 0.32 ms 被拒；5000 项宽载荷 8 ms 内被拒。防护不会成为新的放大点。

### 5.2 接入位置与两种服务形态

**形态 A：每次提交一个表达式字符串（最常见）**

```python
from admission_guard import admit, ExpressionAdmissionError, AdmissionLimits

LIMITS = AdmissionLimits()  # 或按租户/SLA 配置

def handle_submission(expr: str, licensing) -> str:
    try:
        admit(expr, LIMITS)                 # ← 危险处理前的唯一闸门
    except ExpressionAdmissionError as e:
        raise SubmissionRejected(str(e))    # 映射 HTTP 413（尺寸）或 400/422（结构）
    result = licensing.dedup(expr)          # 库代码不变；语义/次序不变
    return result.render("{symbol.key}")   # 或 str(result)
```

服务应**共享并复用一个 `Licensing` 实例**（AC 自动机与 2447/2579 个符号只构建一次；每次请求新建 `Licensing(get_spdx…)` 会重复构建）。把 `ExpressionAdmissionError` 与库的 `ExpressionParseError` 分别映射为 4xx；不要把 `RecursionError`/`RuntimeError` 当作 500 泄漏堆栈。

**形态 B：服务合并多条声明（`combine_expressions(list)` 或先拼大字符串再 `dedup`）**

- 对**每条声明**先 `admit(item)`（单条预算用严格档，见 5.3）；
- 对批次设置独立的 `max_declarations` 与批次总字符/总项数预算，在调用 `combine_expressions` 前校验；
- 若合并后还要 `dedup` 整棵树，应对**合并后的规范化字符串**再跑一次 `admit`（用标准档），因为 R2 的三次方发生在合并树去重阶段；
- 大批量合法合并采用**分块去重再合并**（如每块 ≤ 512 项 `dedup`，块间用 `combine_expressions(..., unique=True)` 归并），把总工作从 Θ(T²)/Θ(D³) 降到分块二次 + 线性归并；或对受信内部租户使用放宽档位 + 更强的运行时预算。

### 5.3 建议档位（按本机实测标度标定，上线前应用真实流量分布复测）

| 档位 | `max_chars` | `max_paren_depth` | `max_terms` | 预期单次 `dedup` 最坏量级（本机） | 适用 |
|---|---:|---:|---:|---|---|
| 严格交互式 | 16 KB | 16～24 | 256 | 平坦 ≈ 3 万次比较（<10 ms）；深链由深度封顶 | 面向外部匿名提交的同步 API |
| 标准（参考实现默认） | 64 KB | 64 | 1024 | 平坦约 0.05～0.2 s；梳状 D=32/B=16（513 项、深度 64）实测 0.16 s；深度 64 纯链毫秒级 | 外部 BOM 表达式提交 |
| 受信批量 | 256 KB～1 MB | 128 | 4096 | 平坦 M=4096 按实测常数约 0.8～1 s；必须配合 5.4 的 CPU/墙钟预算 | 已认证租户、离线扫描作业 |

任何档位都应叠加 5.4 的硬预算；档位是「尽早给出确定性 4xx」的体验与成本控制，不是唯一防线。

### 5.4 运行时兜底（纵深防御，针对防护遗漏或库未来变更）

1. **适度递归上限**：进程启动时 `sys.setrecursionlimit(400～1000)`（不要调大）。实测上限 300/500 可把 D=2000 的三次方负载从 149 s 变为约 0.04 s 的 `RecursionError`；边界捕获后返回 400。注意该设置是进程级全局值，会影响同进程其他代码，需在服务入口统一设置并评估框架自身深调用（400 对普通 Web 框架与本库语料最大深度 3 有充足余量）。
2. **有预算的工作执行**：把解析/去重放进**一次性工作进程或进程池**（Python 无法安全强杀线程），用墙钟超时（如 2～5 s）+ `resource.setrlimit(RLIMIT_CPU, …)`、`RLIMIT_AS` 限制 CPU 时间与地址空间；超时/超限即终止该作业并返回 408/503，worker 可复用或重建。若坚持线程模型，至少用 `signal.alarm`（仅主线程）做墙钟中断并接受 `RecursionError`/`TimeoutError` 边界处理。
3. **并发与队列配额**：按租户/来源限制同时执行的去重作业数与队列长度，避免单个慢作业占满 worker 池；这是把「单作业放大」限制在攻击者自己作业内、防止波及其他扫描作业的部署侧关键（呼应题设的资源隔离边界）。
4. **传输层**：请求体大小上限、速率限制、超时与重试策略在网关/框架层先行。

### 5.5 可选的库级加固（非接入方案的必要条件，供上游修复参考）

- 把 `dedup` 与 `ordered_unique` 的线性表成员判定改为基于现有一致 `__hash__/__eq__` 的有序去重（`dict`/`set` + 首次出现顺序），可把 R1 的 Θ(M²) 降到期望 O(M)；对复合节点应使用不递归整树的规范化键或迭代哈希，避免引入深树递归。
- 将 `dedup` 的递归遍历改为显式栈迭代，并在内部加入深度/节点数预算；`validate` 复用一次 `parse` 结果，消除最多 3 次重复解析。
- 这些改动需要完整回归 `tests/` 全套（本机在 boolean 5.0 下 `pytest tests/` 共 191 个测试全部通过）与 pyproject 中 `--doctest-modules` 启用的文档示例，并仔细保持「AND 展平、OR 保留、首次出现次序、结构相等即去重」的既有语义；**在库修复落地前，5.1～5.4 的边界防护是兼容代价最小、可立即生效的控制。**

---

## 6. 兼容代价与语义/次序一致性验证

### 6.1 对合法许可选择语义与输出次序的影响

- 准入守卫是**纯拒绝过滤器**：被接受的字符串原样传入未修改的 `Licensing.dedup`，守卫不解析、不规范化、不排序、不折叠 OR。因此：
  - `MIT OR GPL-2.0` 这类**选择语义**（OR 选项必须保留）不受任何影响；`dedup` 本来就不做 OR 布尔化简（仅去除结构相等的重复项，如 `(gpl OR mit) AND (mit OR gpl)` → `gpl OR mit`，保留首次出现的结构与次序，见测试 `test_dedup_expressions_logically_equivalent_1`）。
  - 输出次序与现有实现逐字节一致：去重保留首次出现顺序，AND 仅展平同型嵌套，字典去重保留首键位置；守卫不触碰这些代码路径。
  - 不应为了「性能」把接入层改成调用 `expression.simplify()`——`simplify()` 会排序并应用布尔定律（可能改变呈现次序与形式，库测试 `tests:808-814` 明确展示排序结果），与「合并去重且保持选择语义/次序」的需求不符。
- 验证方式：用 AST 提取 `tests/test_license_expression.py` 中全部 1325 个字符串常量，筛出 754 个表达式样例（含文档串与测试输入），对每个被默认档位接受的样例比较 `l.dedup(s)` 与 `guarded_dedup(l, s)` 的 `str()` 与 `==`：

```
default limits reject 0/754 expression-like strings
equivalence on admitted corpus: same=684 diff=0
both-fail-consistent=70 guard-unexpected-raise=0
```

  即 684 个可成功处理的样例**全部一致**；70 个本身是非法/错误用例，两条路径以相同的异常类失败；守卫没有误拒、没有改变任何结果。
- 语料结构分布（说明默认档位的余量）：字符数 max=314、p99=237；括号深度 max=3、p99=2；括号数 max=10；词段数 max=26、p99=16；词 Token 数 max=46。默认档位（64 KB / 深度 64 / 1024 项）相对语料最大值有 20～2000 倍余量。

### 6.2 防护对攻击载荷的实测拦截

| 载荷 | 规模 | 结果 |
|---|---:|---|
| R2 三次方链 D=2000 | 22,895 字符（未防护 `dedup` 149 s） | 深度 65 处 **0.32 ms 拒绝** |
| R2 链 D=64（深度恰为上限） | 633 字符 | 准入；`dedup` 毫秒级（理论 ≈4.5 万次比较） |
| 梳状 D=32/B=16 | 5,282 字符、513 项、深度 64 | 准入；未防护实测 `dedup` 0.16 s（在标准档预算内） |
| 平坦 2048 互异项 | ~14 KB | 第 1025 项 **3.3 ms 拒绝** |
| R1 平坦 M=5000 | 64,995 字符、9999 词段 | 旧档（token 4096）14 ms 拒绝；新档按 terms 更早拒绝 |
| 100 MB 纯字符 | 100,000,000 字符 | 字符数 O(1) 检查 **0.03 ms 拒绝** |
| 枚举全部 2447 个 SPDX 键 | 81,906 字符 | 字符上限拒绝（若放宽字符档，则在 1024 项处拒绝） |

### 6.3 兼容代价清单（需要服务方接受或配置的成本）

1. **超限输入由「尽力处理/报错」变为「边界确定性拒绝」**：超过档位的合法但巨大的合并表达式会收到 413/400，需要调用方拆分或走受信批量通道；这是用显式配额换取 CPU 上界，是本方案的核心代价。档位必须用**生产流量**的表达式长度/深度/项数分布标定（仓库测试语料不能代表真实 BOM 流）。
2. **批次合并场景需要额外的批预算与分块逻辑**（5.2 形态 B）；若服务当前把整个 BOM 的所有声明拼成一个表达式，单表达式档位可能偏紧，需要改为分块 `dedup` 或为内部作业设独立档位 + 运行时预算。
3. **保守括号计数**：对键名含括号的自定义许可库，原始深度扫描可能高估结构深度；默认 SPDX/ScanCode 索引无此情况（已核验），自定义库可切换为复用库分词器的计数或放宽 `max_paren_depth`（同时依赖 5.4 兜底）。
4. **递归上限是进程级全局参数**：下调到 400～1000 可能影响同进程内其他依赖深递归的组件（本库语料与常见表达式远低于此，但需在集成环境回归）。
5. **进程池/资源限制引入运维成本**：超时杀进程、worker 回收、任务序列化与可观测性；线程模型下难以安全强制中断。
6. **速率/并发配额可能影响正常高峰期吞吐**：需要按租户分级与队列设计。
7. 若选择做 5.5 的库级算法修复，需要一次完整回归与版本升级；在那之前边界守卫是外挂式控制，不改变库的 API 与输出。

---

## 7. 「代码已证明的风险」与「仍需证据的部署条件」

### 7.1 本快照代码 + 本机实验已证明

- 库内不存在任何输入规模/深度/递归上限；`parse` 的异常边界不捕获 `RecursionError`。
- 解析与词法阶段为线性/迭代；超线性成本位于 `dedup` 的线性表成员去重（Θ(M²)）、AND 深层嵌套链的逐层展平+重去重（Θ(D³)，调用计数公式与 cProfile 实测吻合）、OR 深链的重复递归渲染（Θ(D²)），以及 `validate` 的最多三次解析与 `ordered_unique` 二次比较。
- 具体标度锚点见第 3 节表（Python 3.12.3 + boolean.py 5.0；R2/R3 关键结论在 boolean.py 4.0 与生产 SPDX 分词器下复现）。
- 深结构在默认递归限制下于深度约 899～1000（约 7～9 KB）产生未捕获 `RecursionError`；降低递归上限可使其快速失败。
- 参考准入守卫可在亚毫秒～数毫秒内拒绝全部构造攻击，且对仓库 754 个表达式样例零误拒、684 个可处理样例输出完全一致。
- 默认许可索引规模（2579 条/2447 个 SPDX 键、5225 个键别名、最大键长 61、无括号键）为防护档位与「已知键路径」分析提供了事实依据。
- 仓库测试基线 191 个测试在本环境全部通过（`pytest tests/`，boolean 5.0）。

### 7.2 仍需部署侧证据才能定性的事项

- **服务实际调用了哪个入口**：是直接 `Licensing().dedup(外部字符串)`、`validate()`，还是 `combine_expressions(声明列表)` 后再去重；是否使用 `get_spdx_licensing()/get_scancode_licensing()` 或自定义符号集（决定已知对象同一性快路径的命中比例，但不消除未知项二次/三次放大）。
- **线上输入分布**：真实 BOM 提交中单表达式的字符数、括号深度、许可项数、每批声明条数的分位数；据此标定 5.3 档位并评估误拒率。
- **执行与隔离模型**：同步请求线程 / Celery/RQ 等任务队列 / 进程池；是否已有请求体上限、超时、`recursionlimit` 调整、CPU/内存限制、worker 并发与队列长度；`RecursionError` 在框架/任务层如何被处理（500、作业重试、worker 重启）。
- **服务级 DoS 影响链**：单个慢作业是否能占满 worker 池并影响其他扫描作业的延迟/吞吐——题设称攻击者无权耗尽其他作业资源，若部署确有 per-job 隔离与预算，则风险收敛为「单作业 CPU/失败」；若无隔离，R2 的分钟级占用可升级为池耗尽。需要压测与运行时指标（作业耗时分布、worker 占用、队列积压）证实。
- **生产运行时版本**：项目声明支持 Python 3.10～3.14、boolean.py `>=4.0`；本报告实测 Python 3.12 + boolean 4.0/5.0；其他 Python/boolean 组合的递归帧开销与 `__eq__` 常数可能不同（标度律不受影响，绝对阈值需复测）。
- **网络与网关配置**：是否已有 body size、超时、WAF/速率限制；服务是否把异常信息直接回显（`ExpressionInfo.invalid_symbols` 会回带输入片段，属低风险信息反射，但需确认错误响应不泄露内部路径）。
- **多租户与批量合并的真实形态**：合并是在请求内同步完成还是离线作业；是否存在受信内部提交者可使用更宽档位。

---

## 8. 复现要点

- 环境：Python 3.12 + `boolean.py`（4.0 与 5.0 均验证）；以 `PYTHONPATH=<repo>/src` 运行，无需安装即可导入 `license_expression`（数据文件按 `__file__` 定位）。
- 核心载荷生成器（报告所有标度数据均由这类独立进程计时得到，每档单独进程 + `timeout` 防卡死）：

```python
def flat(m, relation="and", prefix="k"):
    w = len(str(m))
    return f" {relation} ".join(f"{prefix}{i:0{w}d}" for i in range(m))

def deep_and_distinct(d):           # R2：Θ(D^3)
    s = f"(a{d-1} and a{d})"
    for i in range(d - 2, -1, -1):
        s = f"(a{i} and {s})"
    return s

def deep_or_distinct(d):            # R4：Θ(D^2)
    s = f"(a{d-1} or a{d})"
    for i in range(d - 2, -1, -1):
        s = f"(a{i} or {s})"
    return s

# 计时：time.perf_counter() 包裹 l.parse(s) / l.dedup(s) / str(l.parse(s)) / l.validate(s)
# 递归阈值实验：不设 setrecursionlimit（默认 1000）或设 300/500/20000 对比
# 调用计数：临时包装 LicenseSymbol.__eq__ 计数，或 cProfile 看 __eq__ ncalls
```

- 预期可复现的关键判据：平坦 M 翻倍 `dedup` 耗时约 ×4；R2 链 D 翻倍耗时约 ×7～8 且 `__eq__` 调用数 ≈ D³/6；默认递归限制下深度 ≈1000 时 `dedup`/`str` 抛 `RecursionError` 而 `parse` 成功；第 5 节守卫对上述载荷在毫秒级抛出 `ExpressionAdmissionError`，对 `tests/test_license_expression.py` 提取的表达式语料零误拒且去重结果一致。

---

## 9. 修复优先级建议

1. **立即（接入层，无库改动）**：部署第 5 节准入守卫 + 网关 body 上限 + 边界异常映射；共享 `Licensing` 实例。可在不改依赖、不影响合法语义与次序的前提下消除 R1～R5 的危险处理窗口。
2. **短期（部署运行时）**：统一 `recursionlimit` 到 400～1000；扫描作业进程化并加墙钟/CPU/内存预算与超时杀除；按租户的并发/队列配额。
3. **中期（服务侧批量路径）**：批声明逐条准入 + 批次预算 + 分块去重归并；用生产流量分布标定档位并建立误拒监控。
4. **上游（库加固）**：哈希有序去重替换 O(n²) 线性表查找、递归遍历迭代化、`validate` 单次解析复用、内置深度/项数预算；补充针对超大嵌套/超宽表达式的回归测试（断言「有界时间或明确的 ExpressionError」，而非 `RecursionError`）。

> 本分析的所有定量结论来自对当前快照实际代码的审查与本机执行；标度关系由代码结构推导并经实验锚定。第 7.2 节列出的部署条件在取得服务配置、流量分布与运行时指标前不应被当作已确认的生产事故路径。
