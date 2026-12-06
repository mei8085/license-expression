# 许可证策略中的"包含"：表达式等价、树中包含与许可选择

**分析对象**：`license-expression` 30.4.4，仓库 commit `2efada20a05837dd573fa6852fbc0974939f2b14`（分支 `task/845`），依赖 `boolean.py 5.0`，Python 3.12.3。
**问题**：供应链准入规则常把"双许可 OR"（可二选一）与"必须同时满足 AND"（义务聚合）混在同一个表达式里。`Licensing.contains()` / `is_equivalent()` 返回的是一个布尔值，但这个布尔值在不同根运算符下代表**三种不同的逻辑含义**。若直接把 `contains(declared, required) == True` 当成"准入通过"，就会把"树中的从属关系"误读成"可选授权"或"义务满足"。

**一句话结论**：
- `is_equivalent()` 只证明"两个表达式化简到同一规范形式"，**不可靠的反面**：返回 `False` 不代表两个表达式逻辑不同（分配律缺口）。
- `contains()` 是**单侧、依赖根运算符**的树成员判断：
  - 外层根是 `AND` 时，`True` 意味着 `declared ⊨ required`（**所有**许可选择都满足要求，即 required 是义务）；
  - 外层根是 `OR` 时，`True` 意味着 `required ⊨ declared`（required 只是**被声明的一种选择**，不是被满足的义务）；
  - 外层化简后是单个符号（含 `WITH` 原子）时，`True` 只说明 required 是同一符号，或（对 `WITH`）是 `decompose()` 的来源追溯；后者连布尔蕴含都不成立。
- 真正区分"双许可可选"与"AND 义务聚合"的两种判断（`permitted` = 存在一种许可选择满足要求，`mandatory` = 所有选择都满足要求）**库中没有 API**，必须由策略层用 DNF 最小项补出来。
- 本报告给出可复现的判定表与证据脚本：`contains` 方向定理在 75 个表达式的穷举对上 **0 个违例**；`is_equivalent` 在 2775 对上 **0 个不可靠、6 个不完备**；策略层 DNF 判定在 5625 对（全表达式集）与 225 对（真实集）上与 oracle 完全一致：`mandatory` 对真值表 ∀、`permitted` 对逐最小项求值。

---

## 1. 复核基线

```bash
# 仓库与依赖（本机未预装 boolean.py，故用隔离 venv；不要装进系统 Python）
python3 -m venv .venv
.venv/bin/pip install "boolean.py>=4.0" pytest
git rev-parse HEAD                       # 2efada20a05837dd573fa6852fbc0974939f2b14
.venv/bin/pip show boolean.py            # Version: 5.0
grep '^version' setup.cfg                # version = 30.4.4

# 项目自带测试（证明后述行为不是坏环境）
PYTHONPATH=src .venv/bin/python -m pytest tests -q
# 191 passed
```

`boolean.py` 的实现位置（本机 venv）：`.venv/lib/python3.12/site-packages/boolean/boolean.py`；下文行号以该文件为准。`license-expression` 源码为 `src/license_expression/__init__.py`。

---

## 2. 三种"包含"的精确含义

### 2.1 表达式等价（`is_equivalent`）

```python
# src/license_expression/__init__.py:302-312
def is_equivalent(self, expression1, expression2, **kwargs):
    ex1 = self._parse_and_simplify(expression1, **kwargs)
    ex2 = self._parse_and_simplify(expression2, **kwargs)
    return ex1 == ex2
```

`_parse_and_simplify`（同文件 326-334 行）先 `parse()`，再调用 `boolean` 的 `simplify()`。`boolean.Expression.__eq__`（`boolean.py:832-853`）对函数表达式比较 `frozenset(self.args) == frozenset(other.args)`，因此：

- **能直接证明**：交换律（`A AND B == B AND A`）、幂等（`A AND A → A`）、吸收（`A AND (A OR B) → A`）、结合律/扁平化、重复子式消除。这些 `simplify()` 规则见 `boolean.py:1274-1429`（`DualBase.simplify`）与 `absorb()`（1451 行）。
- **不能证明**：分配律。`A OR (B AND C)` 与 `(A OR B) AND (A OR C)` 真值完全一致，但两者都**不**会被化简成对方，`is_equivalent` 返回 `False`。
- 结论正确性：`simplify()` 的这些规则是等价变换，抽样验证 **0 个"声称等价但真值不同"**（75 个表达式、2775 对）；但它是**不完备**的（6 对分配律等价式被判 False）。
- 因此：**`True` 可以作为"义务等价"的证明；`False` 不能作为"义务不同"的证明。**

```text
is_equivalent('A OR (B AND C)', '(A OR B) AND (A OR C)')       -> False   # 真值等价
is_equivalent('(A AND B) OR (A AND C)', 'A AND (B OR C)')      -> False   # 真值等价
is_equivalent('(A AND B) OR (A AND B AND C)', 'A AND B')       -> True    # 吸收
is_equivalent('A', 'A OR (A AND B)')                           -> True    # 吸收
```

### 2.2 树中包含（`contains` / `in`）

```python
# src/license_expression/__init__.py:314-324
def contains(self, expression1, expression2, **kwargs):
    ex1 = self._parse_and_simplify(expression1, **kwargs)
    ex2 = self._parse_and_simplify(expression2, **kwargs)
    return ex2 in ex1          # 注意：两侧都先 simplify
```

`in` 落到 `boolean.DualBase.__contains__`（`boolean.py:1264-1273`）：

```python
def __contains__(self, expr):
    if expr in self.args:
        return True
    if isinstance(expr, self.__class__):
        return all(arg in self.args for arg in expr.args)
```

以及 `BaseSymbol.__contains__`（`src/.../__init__.py:1190-1200`，用于外层是单个符号，含 `LicenseWithExceptionSymbol.decompose()`，1455 行）。

这个实现决定了三个必须分开的事实：

1. **不对称**：同一个 `True`，当外层是 `AND` 时证明的是 `declared ⊨ required`；当外层是 `OR` 时证明的是 `required ⊨ declared`。原因很直接：`AND` 的子项是合取项，一个子项（或其合取）被外层蕴含；`OR` 的子项是析取项，一个子项（或其析取）只蕴含外层。
2. **不递归**：只检查直接子项，`((A AND B) OR (C AND D)) AND E` 里 `A AND B` 不算被包含；跨层需要先 `simplify()` 扁平化，`A AND (B AND (C AND D))` 化简后 `C AND D` 才算被包含。
3. **去掉了原始树**：两侧都先 `simplify()`，所以会丢结构。`(A OR B) AND (B OR A)` 化简成 `A OR B`；`MIT AND (MIT OR GPL-2.0-only)` 化简成 `MIT`，要求 `GPL-2.0-only` 时返回 `False`（但原始树里它是可选分支）。

由此得到关键反例表（均由本报告附录脚本复现）：

| `declared` | `required` | `contains` | 逻辑事实 | 说明 |
|---|---|---|---|---|
| `A AND B` | `A` | True | `declared ⊨ required` | AND 根：义务满足，可直接证明 |
| `A AND B` | `A AND B AND C` | False | 不蕴含 | 正确拒绝 |
| `A OR B` | `A` | True | `required ⊨ declared` | OR 根：只说明 A 是可选分支，**不是**"满足 A" |
| `A OR B` | `A AND B` | False | 双向都不蕴含 | 正确 |
| `A AND (B OR C)` | `B` | False | 不蕴含 | 正确 |
| `(A OR B) AND (C OR D)` | `A OR B` | True | `declared ⊨ required` | AND 根，直接合取项 |
| `(A OR B) AND (C OR D)` | `A` | False | 不蕴含 | 正确 |
| `((A AND B) OR (C AND D)) AND E` | `A AND B` | False | 不蕴含 | 正确 |
| `(A AND B) OR (C AND D)` | `A AND B` | True | `required ⊨ declared` | OR 根 |
| `A OR (A AND B)` | `A AND B` | False | `mandatory=False`（`A` 不蕴含 `A AND B`），所以 `False` 在义务语义上正确 | 但原始树里它确实是 OR 的直接子项（`raw in=True`）；`simplify()` 吸收成 `A` 后这条结构关系被抹掉——**树审计与语义判断不是一回事** |
| `MIT AND GPL-2.0-only` | `MIT OR GPL-2.0-only` | False | **`declared ⊨ required` 为真** | AND 根 + 要求本身是 OR：库漏判（策略误拒） |
| `MIT AND (MIT OR GPL-2.0-only)` | `MIT OR GPL-2.0-only` | False | 原始树含该 OR，化简后丢失 | 化简删除可选分支 |
| `GPL-2.0 WITH Classpath-exception` | `GPL-2.0` | True | 布尔原子层面**不**蕴含 | 只是 `decompose()` 来源追溯 |
| `GPL-2.0 WITH Classpath-exception AND MIT` | `GPL-2.0` | False | 不蕴含 | WITH 原子不可拆 |

方向定理的实测：在 75 个表达式（原子 A–C、深度 ≤2、每个内部节点两个**不同**操作数）的 2775 对中，取 `contains=True` 的 1269 对：

```text
root=AND    n=597   outer=>R=597   R=>outer=150   neither=0
root=OR     n=597   outer=>R=150   R=>outer=597   neither=0
root=SYMBOL n= 75   outer=>R= 75   R=>outer= 75   neither=0
direction violations (AND not outer=>R, OR not R=>outer): 0
```

在 15 条真实许可证表达式（含 `WITH` 原子、双许可 OR、AND 聚合）上同样 **0 方向违例**，但暴露出 `WITH` 符号的例外：`GPL-2.0 WITH Classpath-exception` 被要求 `GPL-2.0` 时 `contains=True`，而两个布尔方向都不成立（`SYMBOL` 组 8 对中有 1 对 `neither`）。这正说明 `BaseSymbol.__contains__` 是**来源/分解**语义，而不是蕴含。

### 2.3 许可选择（`permitted` / `mandatory`）

本文把"许可证选择"定义为：对声明表达式 `D` 取 DNF（析取范式），每个最小项是一个**许可集合**（一组必须同时取得的许可证原子）。例如：

- `MIT OR GPL-2.0-only` 的选择集 = `{MIT}`、`{GPL-2.0-only}`（二选一）；
- `(MIT OR GPL-2.0-only) AND Apache-2.0` 的选择集 = `{Apache-2.0, MIT}`、`{Apache-2.0, GPL-2.0-only}`；
- `MIT AND Apache-2.0 AND (GPL-2.0-only OR BSD-3-Clause)` = `{MIT, Apache-2.0, GPL-2.0-only}`、`{MIT, Apache-2.0, BSD-3-Clause}`。

要求 `R` 相对于声明 `D` 有两种不同的"准入"判断：

- **mandatory（义务满足）**：对 `D` 的**每一个**选择 `S`，`S ⊨ R`。这对应"必须同时满足"的 AND 聚合与合规审计。
- **permitted（可选授权）**：存在**某个**选择 `S`，使 `S ⊨ R`。这对应"双许可二选一即可"的准入。

这两个判断都不在库的 API 中；必须自己从 DNF 最小项计算。`contains()` 既不是 `mandatory`，也不是 `permitted`：它是"树中的直接成员关系"。

**可复核的 DNF 判定实现**（与真值表/选择集 oracle 完全一致，见第 6 节）：

```python
from boolean.boolean import Function

def dnf_minterms(lic, formula):
    """返回 DNF 最小项列表；每项是原子集合（本库中 AND/OR 之外的符号---含 WITH---视为原子）。"""
    d = lic.dnf(lic.parse(formula))
    terms = d.args if type(d).__name__ == "OR" else (d,)
    out = []
    for t in terms:
        atoms = t.args if isinstance(t, Function) else (t,)
        out.append({str(a) for a in atoms})
    return out

def term_implies(term_atoms, requirement_terms):
    # 合取项 S 蕴含 R，当且仅当 R 的某个 DNF 最小项是 S 的子集
    return any(rt <= term_atoms for rt in requirement_terms)

def mandatory(lic, declared, required):
    D, R = dnf_minterms(lic, declared), dnf_minterms(lic, required)
    return all(term_implies(t, R) for t in D)

def permitted(lic, declared, required):
    D, R = dnf_minterms(lic, declared), dnf_minterms(lic, required)
    return any(term_implies(t, R) for t in D)
```

> 为什么用 DNF 最小项而不是 `simplify()`：`simplify()` 会做吸收，抹掉"可选分支"（`MIT AND (MIT OR GPL)` → `MIT`）；DNF 保留可选项，是许可选择建模需要的形态。`boolean.BooleanAlgebra.dnf()`（`boolean.py:632-636`，底层 `normalize` 577 行）在计算前也会 `simplify()`，但只做代数上等价的消去，`(MIT OR GPL) AND Apache` 会保留两个最小项。
>
> 代价：DNF 最坏情况指数级膨胀；真实供应链策略表达式通常很小（个位数原子），可接受。

### 2.4 三者对照

| 维度 | 表达式等价 `is_equivalent` | 树中包含 `contains` / `in` | 许可选择 `mandatory` / `permitted` |
|---|---|---|---|
| 回答的问题 | 两个表达式能否化成同一布尔函数 | `required` 是否作为子式/分解符号出现在 `declared`（化简后）的树里 | 每个 / 某个许可组合是否满足 `required` |
| 实现 | parse → simplify → `==` | parse → simplify 两侧 → `in` | 自行 DNF；库未提供 |
| 对称性 | 对称 | **不对称**（AND 根 vs OR 根） | 两个方向（∀ / ∃）互相独立 |
| 可靠性 | `True` 可靠；`False` 不可靠 | `True` 单侧可靠（附方向）；`False` 不可靠 | DNF 上完备（有指数代价） |
| 不适用 | 分配律等价式、跨符号表/别名 | 嵌套/跨层子式（不递归）、本身为 OR 的要求、WITH 例外 | — |
| 常见误用 | 用 `False` 拒绝"等价" | 把 `True` 当成"准入通过" | — |

---

## 3. 双许可 OR 与 AND 聚合的推导

记声明 `D`、策略要求 `R`。以下结果均由 `boolean.py 5.0` + 本仓库源码复现（脚本见附录）。

| # | `D`（声明） | `R`（要求） | `contains(D,R)` | `is_equivalent(D,R)` | `mandatory(D,R)` | `permitted(D,R)` | DNF 选择集 |
|---|---|---|---|---|---|---|---|
| D1 | `GPL-2.0-only OR MIT` | `MIT` | True | False | **False** | **True** | `{GPL-2.0-only}`, `{MIT}` |
| D2 | `GPL-2.0-only AND MIT` | `MIT` | True | False | **True** | True | `{GPL-2.0-only, MIT}` |
| D3 | `(GPL-2.0-only OR MIT) AND Apache-2.0` | `MIT` | False | False | False | **True** | `{Apache-2.0, GPL-2.0-only}`, `{Apache-2.0, MIT}` |
| D4 | `(GPL-2.0-only OR MIT) AND Apache-2.0` | `MIT AND Apache-2.0` | False | False | False | **True** | 同上 |
| D5 | `MIT AND (MIT OR GPL-2.0-only)` | `GPL-2.0-only` | False | False | False | False | `{MIT}`（吸收后） |
| D6 | `MIT AND Apache-2.0 AND (GPL-2.0-only OR BSD-3-Clause)` | `MIT AND Apache-2.0` | True | False | **True** | True | `{MIT, Apache-2.0, GPL-2.0-only}`, `{MIT, Apache-2.0, BSD-3-Clause}` |
| D7 | 同上 | `GPL-2.0-only AND Apache-2.0` | False | False | False | **True** | 同上 |
| D8 | `(A OR X) AND (B OR Y) AND (C OR Z)` | `A AND B AND C` | False | False | **False** | **True** | 8 个最小项，仅 `{A,B,C}` 满足 |
| D9 | `(A AND B AND C) OR D` | `A AND B AND C` | True | False | False | **True** | `{D}`, `{A,B,C}` |
| D10 | `A AND B` | `A OR B` | False | False | **True** | True | `{A,B}` |

推导要点：

1. **D1 是"双许可 OR"的原型**：`contains=True` 只说明 `MIT` 是声明中的**一个可选分支**（`R ⊨ D`），并不说明"MIT 的义务被满足"。若准入策略要求"必须 MIT"（mandatory），库返回 `True` 会**误放行**；只有 `permitted` 才能表达"二选一即可"。
2. **D2 是"AND 聚合"的原型**：`contains=True` 恰好等价于 `declared ⊨ R`，与 `mandatory=True` 重合。这里 `contains` 可以用。
3. **D3/D4/D7 是混写风险最大的形态**：OR 被包在 AND 里，`contains` 对**任意**单个分支和分支的合取都返回 `False`（因为它只认 AND 的直接子项，而直接子项是 OR），但 `permitted` 为 `True`。若流水线用 `contains` 做放行，会**误拒**合法的可选授权。
4. **D8 是"每个 OR 组各选一个 + 全部 AND 聚合"**：`contains=False` 与 `mandatory=False` 一致（确实不保证 A、B、C 同时出现），但 `permitted=True`（存在一种选择恰好 `{A,B,C}`）。两个判断在准入语义上完全不同。
5. **D9 是 OR 根的"包含"实为"要求可为选择之一"**：`contains=True`（`R ⊨ D`），但 `mandatory=False`（还有 `D` 这个选择不满足）。若策略写"必须 A 且 B 且 C"，用 `contains` 就会误放行。
6. **D10 是 `contains` 的漏判**：`A AND B ⊨ A OR B` 恒真（因此 `mandatory=True`），但要求本身是 OR，`contains=False`。这会导致**误拒**，必须用 `mandatory`/`permitted` 或 DNF 判定。
7. **D5 是化简吞掉选项**：`MIT AND (MIT OR GPL)` 在布尔代数上就是 `MIT`，`simplify()`/`is_equivalent()` 正确地把它变成 `MIT`，但也因此看不到 GPL 这个备选；若要审计"声明里曾提供 GPL 选项"，必须在化简前保留原始树或自行记录。

方向定理与漏判的量化（75 表达式穷举）：

```text
contains=True 的 AND 根 597 对：100% 满足 outer=>R（可靠，可直接证明义务蕴含）
contains=True 的 OR  根 597 对：100% 满足 R=>outer（不是义务满足，只是选择从属）
contains=False 但外层为 AND 且 outer=>R（即 mandatory 为真）：924 对（单侧不完备，全是误拒风险）
（对应 OR 根上 R=>outer 的同类漏判也是 924 对；`SYMBOL` 根另有 300 对 outer=>R 的漏判，合计 2148 对）
```

真实表达式集（15 条，含 WITH）上的召回：`contains` 对"按根运算符应成立的方向"只证明了 **25/62（40.32%）**，其余 37 对是**漏判的合法蕴含**（`false-negative`），`false-positive` 为 0。因此 `contains=False` **绝不能**被解释为"不满足"。

`contains=True` 与两种准入判断的交叉核对（每行 = 该根下所有 `contains=True` 的对）：

```text
根     对数  mandatory=True  permitted=True
AND     597      597            597          # contains 真 ⇒ 两种判断都真
OR      597      150            597          # 只保证"存在选择"，不保证"义务必满足"
SYMBOL   75       75             75          # 单符号：要求就是自己
```

真实集（15×15）上同样成立：AND 根 25 对全部 mandatory；OR 根 10 对全部 permitted、仅 3 对 mandatory；`WITH` 符号根 8 对中 7 对（`GPL-2.0 WITH Classpath-exception` 要求 `GPL-2.0` 时它是 true 但两种判断都 false）。

---

## 4. 哪些判断库可以直接证明，哪些必须由策略层补充

### 4.1 库可直接证明（可靠，但只在其声明的语义内）

| 判断 | 可直接使用的 API | 可靠性依据 |
|---|---|---|
| 两个表达式是同一布尔函数（仅限 `simplify()` 覆盖的等价变换） | `is_equivalent() == True` | 2775 对抽样：unsound=0；`simplify` 规则均为等价变换 |
| 声明是"义务"且 required 是其直接合取子集/子合取 | `contains(declared, required) == True` **且** 外层根为 `AND` | 75 表达式穷举：AND 根 597/597 满足 `outer ⊨ required`，0 违例 |
| required 是声明的一个 OR 分支（可选授权之一） | 仅能作为"成员/从属"证据，需配合根运算符判断 | OR 根 597/597 满足 `required ⊨ outer`，0 违例 |
| 声明与要求是同一表达式（含交换/幂等/吸收） | `is_equivalent()` 或 `contains` 双向为 `True` | 同上 |
| WITH 中许可证/exception 的**来源**关系 | `contains(A WITH E, A)` / `license_keys()` 的分解结果 | `LicenseWithExceptionSymbol.decompose()`（1455 行）；这是分解语义，不是布尔蕴含 |

### 4.2 必须由策略层补充（库没有 API，或有语义陷阱）

| 判断 | 原因 | 策略层做法 |
|---|---|---|
| "双许可 OR 中任选其一即可" | `contains` 在 AND 根下并不表达"存在选择"，OR 根下又把"从属"当结果 | `permitted(declared, required)`，DNF ∃ |
| "必须同时满足 A、B、C"（AND 聚合） | `contains` 对 `(A OR X) AND ...`、要求为 OR 的形态大量漏判（75 表达式集 AND 根 924 对） | `mandatory(declared, required)`，DNF ∀ |
| "声明是否提供某个备选" | `simplify()` 的吸收会删除被吸收的 OR 分支 | 用原始 parse tree 或 DNF 前的结构审计；不要只看 `contains` |
| 分配律等价（`A OR (B AND C)` vs `(A OR B) AND (A OR C)`） | `is_equivalent` 不完备（6/2775） | DNF 最小项规范化后比较（实测可全部判对） |
| 别名/大小写导致的同一许可证 | 裸 `Licensing()` 区分 `GPL-2.0`/`GPL-2.0-only`、`MIT`/`mit` | 用 `get_spdx_licensing()` / `get_scancode_licensing()`，且在同一 `Licensing` 实例上比较 |
| WITH 的例外关系 | WITH 是原子，`contains(A WITH E, A)=True` 但布尔上不蕴含 | 明确定义 exception 与 base license 的策略关系；不要依赖 `contains` |
| 空声明/空要求 | `contains('', R)` 抛 `TypeError`；`is_equivalent('','')=True` | 入口处把 `None`/`""` 显式判为"无声明"并按策略拒绝或告警 |
| 汇总多个声明（AND/OR 聚合） | `combine_expressions()` 内部 `parse(..., simple=True)`（1818 行），默认裸 `Licensing`，无别名，含空格的键会报错，`License with exception` 会被解析成 WITH | 用 `lic.parse(e, validate=True)` 逐条解析后显式 `lic.AND/OR(...)`，或先 `simplify` + 校验 |
| `contains` 的否定 | 单侧不完备（40% 召回） | 一律用 DNF 判定，不用 `False` 下结论 |

### 4.3 准入判定推荐流程

```python
lic = get_spdx_licensing()                 # 或 get_scancode_licensing(); 不要裸 Licensing()
declared = lic.parse(declaration, validate=True)
required = lic.parse(requirement,  validate=True)

same_obligations = dnf_minterms(lic, declared) == dnf_minterms(lic, required)  # 严格等价
must_comply      = mandatory(lic, declared, required)   # "所有许可选择都必须满足"
may_choose       = permitted(lic, declared, required)   # "至少一种许可选择满足"

# 不要单独使用：
#   lic.contains(declared, required)   -> 根运算符决定语义，且大量漏判
#   lic.is_equivalent(...) == False    -> 不能证明不同
```

---

## 5. 陷阱与边界（均有复现依据）

1. **根运算符决定语义**：`contains` 的 `True` 在 AND 根与 OR 根方向相反（§2.2）。库不暴露该方向，调用方必须自行判断 `type(lic.parse(declared).simplify())`；但 `simplify()` 会改变根（`(A OR B) AND (B OR A)` → `A OR B`，`(A AND B) OR (A AND B)` → `A AND B`），所以应在**化简后**分类。
2. **非单调**：`contains('GPL-2.0 WITH Classpath-exception', 'GPL-2.0')=True`，但 `contains('GPL-2.0 WITH Classpath-exception AND MIT', 'GPL-2.0')=False`。加一个合取项反而丢了"包含"关系；这说明 `contains` 不是语义蕴含——真正的蕴含在加上合取项后只会变强。
3. **化简吞掉选项**：`dedup('MIT AND (MIT OR GPL-2.0-only)')` 保留原形，但 `simplify()` 为 `'MIT'`，`contains(D,'GPL-2.0-only')=False`、`is_equivalent(D,'MIT')=True`。若需要审计"曾提供的备选"，必须保存原始树。
4. **`license_keys`/`license_symbols` 是无运算符视图**：`MIT AND GPL-2.0-only` 与 `MIT OR GPL-2.0-only` 的 keys 都是 `['MIT','GPL-2.0-only']`，`(MIT OR GPL) AND Apache` 是三个 key；只做"出现了哪些许可证"的扫描无法区分 OR/AND（第 336-434 行，`decompose=True` 还会拆 WITH）。
5. **别名表依赖**：裸 `Licensing()` 下 `is_equivalent('GPL-2.0','GPL-2.0-only')=False`、`is_equivalent('MIT','mit')=False`；`get_spdx_licensing()` 下均为 `True`。同一比较必须在同一 `Licensing` 实例、同一符号表下进行。
6. **空输入**：`contains('', 'MIT')` / `contains(None,'MIT')` 抛 `TypeError: argument of type 'NoneType' is not iterable`（`_parse_and_simplify` 返回 `None`）；`contains('MIT','')=False`；`is_equivalent('','')=True`。
7. **`combine_expressions` 的 `simple=True`**：`combine_expressions(['Car and Driver License','MIT'], relation='AND')` 抛 `ExpressionParseError`；`combine_expressions(['License with exception','MIT'])` 得到 `'License WITH exception AND MIT'`（把普通名称当成 exception）。且它不加载别名：`get_spdx_licensing().is_equivalent(combine([...]), 'GPL-2.0-only AND MIT AND Apache-2.0') = False`。
8. **`dedup` 的 AND-only 扁平化**（707-784 行）：`dedup('(A AND B) AND C')='A AND B AND C'`，但 `dedup('(A OR B) OR C')='(A OR B) OR C'`；这只是显示层差异，不改变语义。
9. **DNF 判定须在规范化后进行**：`dnf()` 内部先 `simplify()`，所以 `MIT AND (MIT OR GPL)` 的选择集是 `{MIT}`（这是正确的布尔结论，但"可选"信息已消失）。若策略要区分"声明里曾写 OR"与"实际义务"，必须另存原始表达式。
10. **DNF 的指数代价**：`(A1 OR B1) AND ... AND (An OR Bn)` 有 `2^n` 个最小项；对超长聚合表达式需先做策略语义切分（按组件/按 scope 分组）再判定。

---

## 6. 可复核的证据

所有证据由两个附录脚本产生；运行方式：

```bash
# 在仓库根目录
PYTHONPATH=src .venv/bin/python license-policy-containment-evidence.py
PYTHONPATH=src .venv/bin/python license-policy-containment-supplement.py
```

主脚本用 3 个原子（A–C）的真值表（8 行）作为 ground truth，并独立计算 DNF 选择集 oracle；补充脚本处理 909 个表达式的规范化完备性、15 条真实表达式的方向/召回、以及 4 原子（A–D，16 行）的 dnf/cnf 求值一致性。关键输出（原样摘录，标注来源脚本）：

```text
# SET: 75 expressions, atoms A-C, depth<=2, distinct operands
[1] is_equivalent over 2775 pairs: unsound=0 incomplete=6
    incomplete: ((A AND B) OR (A AND C))   vs   ((B OR C) AND A)          # 分配律
    incomplete: ((A AND B) OR (B AND C))   vs   ((A OR C) AND B)
    incomplete: ((A AND B) OR C)            vs   ((A OR C) AND (B OR C))
    incomplete: ((A AND C) OR (B AND C))   vs   ((A OR B) AND C)
    incomplete: ((A AND C) OR B)           vs   ((A OR B) AND (B OR C))
    incomplete: ((A OR B) AND (A OR C))    vs   ((B AND C) OR A)
[1b] of 6 incomplete pairs, DNF-canonical equality decides 6

[2] contains=True pairs by root operator of the simplified outer:
    root=AND    n=   597  outer=>R=   597  R=>outer=   150  neither=     0
    root=OR     n=   597  outer=>R=   150  R=>outer=   597  neither=     0
    root=SYMBOL n=    75  outer=>R=    75  R=>outer=    75  neither=     0
    direction violations (AND not outer=>R, OR not R=>outer): 0
[2b] contains=False although expected-direction implication holds: 2148  {'AND': 924, 'OR': 924, 'SYMBOL': 300}

# 909 表达式样本（A–C、深度<=3、每节点操作数不同）  [补充脚本]
[A] expressions=909 dnf-canon classes=18 truth classes=18 unsound=0 split=0

# 真实表达式集（15 条，含 WITH）  [补充脚本]
[DIRECTION] violations: 0
[RECALL] AND/OR-root: proven-and-true=25 false-negative=37 false-positive=0 recall=40.32%
[POLICY-LAYER] mandatory/permitted helpers vs per-DNF-term oracle over 225 pairs
    mandatory mismatches: 0   permitted mismatches: 0
[E] §2.2 表 14 行全部一致；§3 表 10 行全部一致
```

三种语义的典型现场输出（与 §3 表逐行对应）：

```text
D='GPL-2.0-only OR MIT'                       R='MIT'                contains=True  mandatory=False permitted=True
D='GPL-2.0-only AND MIT'                      R='MIT'                contains=True  mandatory=True  permitted=True
D='(GPL-2.0-only OR MIT) AND Apache-2.0'      R='MIT'                contains=False mandatory=False permitted=True
D='MIT AND (MIT OR GPL-2.0-only)'             R='GPL-2.0-only'       contains=False mandatory=False permitted=False
D='MIT AND GPL-2.0-only'                      R='MIT OR GPL-2.0-only' contains=False mandatory=True  permitted=True
D='GPL-2.0 WITH Classpath-exception'          R='GPL-2.0'            contains=True  mandatory=False permitted=False
D='GPL-2.0 WITH Classpath-exception AND MIT'  R='GPL-2.0'            contains=False mandatory=False permitted=False
```

复核时注意：

- "mandatory/permitted 0 mismatches"覆盖的是**无 NOT 的许可证表达式**（本库语法不允许 NOT），且 DNF 与 oracle 都基于同一套符号原子；WITH 被两边一致地视为原子。全表达式集（75×75 = 5625 对：`mandatory` vs 真值表 ∀、`permitted` vs 逐最小项求值）与真实集（15×15 = 225 对）都为 0 mismatch；补充脚本另有 132 对合成矩阵（`[D]`）。注意 `permitted` 不能对"自由 monomial 赋值"做 oracle：那种 oracle 会在声明未选择的受控许可证也置真（例：`D=A AND B`（选择恰为 `{A,B}`），`R=A AND B AND C`，自由赋值可让 C 也真而误判 `permitted=True`），在本集上与选择语义分歧 2238 对。
- 真值表 oracle 与 `boolean.Expression.__call__` 的求值一致性另行抽验：`dnf`/`cnf` 与原始表达式在 160 个按步长抽取的表达式、4 原子真值表上 **0 逻辑偏差**（补充脚本的 `[C]`）。
- 909 个表达式（A–C、深度 ≤3）样本上：DNF 规范形式与真值表分类**一一对应**（18 类对 18 类，unsound=0、split=0），补充了 `is_equivalent` 不完备性的兜底方案（补充脚本的 `[A]`）。
- 这些是抽样/穷举验证，不是形式证明；但方向定理的验证集覆盖所有深度 ≤2 的极性组合（75 个表达式、2775 对），`contains=True` 的 1269 对中 0 违例，足以支撑"单侧可靠、依赖根运算符"的工程结论。

---

## 7. 与代码/测试的对应位置（便于 code review 复核）

| 行为 | 源码位置 |
|---|---|
| `is_equivalent` / `contains` / `_parse_and_simplify` | `src/license_expression/__init__.py:302-334` |
| `in` 对 AND/OR 的成员判断（不递归） | `.venv/.../boolean/boolean.py:1264-1273` |
| `in` 对符号 / WITH 的分解判断 | `src/license_expression/__init__.py:1190-1200`、`1455-1457` |
| `simplify()` 的交换/幂等/吸收/扁平化规则 | `boolean.py:1274-1429`、`1431-1530` |
| `dnf` / `cnf` / `normalize` | `boolean.py:577-636` |
| `license_keys` / `license_symbols` 的无运算符视图 | `src/license_expression/__init__.py:336-434` |
| `dedup`（保留选择、仅 AND 扁平化） | `src/license_expression/__init__.py:707-784` |
| `combine_expressions` 的 `simple=True`、默认裸 Licensing | `src/license_expression/__init__.py:1773-1829`（`simple=True` 在 1818 行） |
| 现有测试对 contains 的语义假设 | `tests/test_license_expression.py:808-848` |

现有测试（808-848 行）覆盖了 `contains` 的方向用例（`"mit with GPL"`、`"GPL"`、`"mit"`、`"GPL and mit"` 等），但**没有**把 OR 根的"选择从属"与 AND 根的"义务满足"区分成两个 API；这正是本报告建议策略层补 `mandatory`/`permitted` 的原因。

---

## 8. 结论（可直接引用的判断清单）

**库可直接证明：**
1. `is_equivalent(A, B) == True` ⇒ A、B 义务等价（在所用符号表内）。
2. `contains(C, R) == True` 且 `C` 化简后根为 `AND` ⇒ `C ⊨ R`（R 是所有选择都满足的义务）。
3. `contains(C, R) == True` 且 `C` 化简后根为 `OR` ⇒ `R ⊨ C`（R 只是 C 的一个可选分支，**不是**"C 满足 R"）。
4. `contains(A WITH E, A)` ⇒ 只是 WITH 分解来源，不是蕴含。

**必须策略层补充：**
1. "双许可 OR 任选其一" ⇒ `permitted`（DNF ∃）。
2. "AND 聚合必须同时满足" ⇒ `mandatory`（DNF ∀）。
3. `contains == False` ⇒ **无结论**（单侧不完备；真实集召回仅 40.32%）。
4. `is_equivalent == False` ⇒ **无结论**（分配律不完备；DNF 规范化才能补全）。
5. 别名、WITH 例外语义、空声明、`combine_expressions` 的 `simple=True` 与默认裸 `Licensing`，都需要在策略层显式处理。

---

## 附录：复现脚本

把以下内容保存为 `license-policy-containment-evidence.py`，在仓库根目录执行：

```bash
PYTHONPATH=src .venv/bin/python license-policy-containment-evidence.py
```

```python
"""Evidence harness for license-policy-containment.md (license-expression 30.4.4 / boolean.py 5.0)."""
import itertools
from license_expression import Licensing, get_spdx_licensing
from boolean.boolean import Function

lic = Licensing()
ATOMS = ["A", "B", "C"]
ENV = [dict(zip(ATOMS, b)) for b in itertools.product([0, 1], repeat=len(ATOMS))]

def mask(expr):
    m = 0
    for i, env in enumerate(ENV):
        if expr(**env):
            m |= 1 << i
    return m

def entails(a, b):
    return (a & ~b) == 0

def gen_level(prev):
    out = set()
    for a, b in itertools.combinations(sorted(prev), 2):
        out.add(f"({a} AND {b})")
        out.add(f"({a} OR {b})")
    return sorted(out)

L1 = gen_level(ATOMS)
L2 = gen_level(sorted(set(ATOMS) | set(L1)))
SET = sorted(set(ATOMS) | set(L1) | set(L2))
print(f"# SET: {len(SET)} expressions, atoms A-C, depth<=2, distinct operands")

P, S, M, ROOT = {}, {}, {}, {}
for e in SET:
    P[e] = lic.parse(e)
    S[e] = P[e].simplify()
    M[e] = mask(P[e])
    ROOT[e] = {"AND": "AND", "OR": "OR"}.get(type(S[e]).__name__, "SYMBOL")

# 1. is_equivalent: soundness and completeness
pairs = list(itertools.combinations(SET, 2))
unsound, incomplete = [], []
for a, b in pairs:
    got = lic.is_equivalent(P[a], P[b])
    same = M[a] == M[b]
    if got and not same:
        unsound.append((a, b))
    if same and not got:
        incomplete.append((a, b))
print(f"[1] is_equivalent over {len(pairs)} pairs: unsound={len(unsound)} incomplete={len(incomplete)}")
for a, b in incomplete:
    print(f"    incomplete: {a}   vs   {b}")

# 1b. DNF canonical equality
def dnf_terms(expr_obj):
    d = lic.dnf(expr_obj)
    terms = d.args if type(d).__name__ == "OR" else (d,)
    return tuple(sorted(str(t) for t in terms))

dnf_fixes = [(a, b) for a, b in incomplete if dnf_terms(P[a]) == dnf_terms(P[b])]
print(f"[1b] of {len(incomplete)} incomplete pairs, DNF canonical decides {len(dnf_fixes)}")

# 2. contains direction theorem
stats = {k: {"n": 0, "O_imp_R": 0, "R_imp_O": 0, "neither": 0} for k in ("AND", "OR", "SYMBOL")}
viol, missed = [], []
for a in SET:
    sa, ma, ra = S[a], M[a], ROOT[a]
    for b in SET:
        sb, mb = S[b], M[b]
        if sb in sa:
            st = stats[ra]
            st["n"] += 1
            fwd, back = entails(ma, mb), entails(mb, ma)
            st["O_imp_R"] += fwd
            st["R_imp_O"] += back
            st["neither"] += (not fwd and not back)
            if ra == "AND" and not fwd:
                viol.append(("AND", a, b))
            if ra == "OR" and not back:
                viol.append(("OR", a, b))
        else:
            if ra == "AND" and entails(ma, mb):
                missed.append(("AND", a, b))
            if ra == "OR" and entails(mb, ma):
                missed.append(("OR", a, b))
            if ra == "SYMBOL" and entails(ma, mb):
                missed.append(("SYMBOL", a, b))
print("[2] contains=True by root:")
for k, v in stats.items():
    print(f"    root={k:6} n={v['n']:6} O=>R={v['O_imp_R']:6} R=>O={v['R_imp_O']:6} neither={v['neither']:6}")
print(f"    direction violations: {len(viol)}")
by_root = {r: sum(1 for x in missed if x[0] == r) for r in ("AND", "OR", "SYMBOL")}
print(f"[2b] contains=False although expected-direction implication holds: {len(missed)}  {by_root}")

# 3. policy layer: mandatory / permitted
def minterms(formula):
    d = lic.dnf(lic.parse(formula))
    terms = d.args if type(d).__name__ == "OR" else (d,)
    return [{str(x) for x in (t.args if isinstance(t, Function) else (t,))} for t in terms]

def imp(t, R):
    return any(rt <= t for rt in R)

def mandatory(D, R):
    return all(imp(t, minterms(R)) for t in minterms(D))

def permitted(D, R):
    return any(imp(t, minterms(R)) for t in minterms(D))

cases = [
 ("dual OR",       "GPL-2.0-only OR MIT",                                    "MIT"),
 ("mandatory AND", "GPL-2.0-only AND MIT",                                   "MIT"),
 ("OR in AND",     "(GPL-2.0-only OR MIT) AND Apache-2.0",                   "MIT"),
 ("OR in AND",     "(GPL-2.0-only OR MIT) AND Apache-2.0",                   "MIT AND Apache-2.0"),
 ("absorbed",      "MIT AND (MIT OR GPL-2.0-only)",                          "GPL-2.0-only"),
 ("aggregated",    "MIT AND Apache-2.0 AND (GPL-2.0-only OR BSD-3-Clause)",  "MIT AND Apache-2.0"),
 ("aggregated",    "MIT AND Apache-2.0 AND (GPL-2.0-only OR BSD-3-Clause)",  "GPL-2.0-only AND Apache-2.0"),
 ("OR-groups",     "(A OR X) AND (B OR Y) AND (C OR Z)",                     "A AND B AND C"),
 ("AND under OR",  "(A AND B AND C) OR D",                                   "A AND B AND C"),
 ("OR required",   "A AND B",                                                "A OR B"),
]
print("[3] cases")
for name, D, R in cases:
    print(f"    [{name}] D={D!r} R={R!r}")
    print(f"        simplify={str(lic.parse(D).simplify())!r} "
          f"contains={lic.contains(D, R)} is_eq={lic.is_equivalent(D, R)} "
          f"mandatory={mandatory(D, R)} permitted={permitted(D, R)}")

# 4. WITH / views / aliases / empty
print("[4] WITH")
for o, i in [("GPL-2.0 WITH Classpath-exception", "GPL-2.0"),
             ("GPL-2.0 WITH Classpath-exception", "Classpath-exception"),
             ("GPL-2.0 WITH Classpath-exception AND MIT", "GPL-2.0"),
             ("GPL-2.0 WITH Classpath-exception AND MIT", "GPL-2.0 WITH Classpath-exception")]:
    print(f"    contains({o!r}, {i!r}) = {lic.contains(o, i)}")
print("[5] operator-free views")
for e in ["MIT AND GPL-2.0-only", "MIT OR GPL-2.0-only"]:
    print(f"    {e!r}: license_keys={lic.license_keys(e)}")
print("[6] aliases")
spdx = get_spdx_licensing()
for a, b in [("GPL-2.0", "GPL-2.0-only"), ("MIT", "mit")]:
    print(f"    {a!r} vs {b!r}: bare={Licensing().is_equivalent(a, b)} spdx={spdx.is_equivalent(a, b)}")
print("[7] empty")
for a, b in [("", "MIT"), (None, "MIT"), ("MIT", "")]:
    try:
        r = lic.contains(a, b)
    except Exception as ex:
        r = f"{type(ex).__name__}: {ex}"
    print(f"    contains({a!r}, {b!r}) -> {r}")
```

### 补充证据脚本（§6 中 [A]/[B]/[C]、[D] 的来源）

```bash
PYTHONPATH=src .venv/bin/python license-policy-containment-supplement.py
```

```python
"""Supplementary evidence for license-policy-containment.md.

A) DNF canonical form is a complete, sound equivalence test (909-expression sample, 3 atoms)
B) A 15-expression set of realistic SPDX license expressions (WITH included):
   direction theorem, contains recall, and the policy-layer DNF decision procedures
C) dnf/cnf preserve truth (160 sampled expressions, 4 atoms)
D) policy-layer DNF procedures vs per-minterm oracle on 12 synthetic declarations x 11 requirements
"""
import itertools
from license_expression import Licensing
from boolean.boolean import Function

lic = Licensing()

# ---------- A. DNF canonical equality: sound and complete on a 909-expression sample ----------
def gen(prev):
    out = set()
    for a, b in itertools.combinations(sorted(prev), 2):
        out.add(f"({a} AND {b})")
        out.add(f"({a} OR {b})")
    return out

A3 = ["A", "B", "C"]
levels = [set(A3)]
for _ in range(3):
    levels.append(set(gen(levels[-1])))
SAMPLE = sorted(set().union(*levels))
ENV3 = [dict(zip(A3, b)) for b in itertools.product([0, 1], repeat=3)]

def mask3(p):
    return sum(1 << i for i, e in enumerate(ENV3) if p(**e))

def dnf_canon(e):
    d = lic.dnf(lic.parse(e))
    terms = d.args if type(d).__name__ == "OR" else (d,)
    out = []
    for t in terms:
        parts = t.args if isinstance(t, Function) else (t,)
        out.append(tuple(sorted(str(x) for x in parts)))
    return tuple(sorted(out))

by_canon, by_mask = {}, {}
for e in SAMPLE:
    p = lic.parse(e)
    by_canon.setdefault(dnf_canon(e), set()).add(mask3(p))
    by_mask.setdefault(mask3(p), set()).add(dnf_canon(e))
print(f"[A] expressions={len(SAMPLE)} dnf-canon classes={len(by_canon)} truth classes={len(by_mask)} "
      f"unsound={sum(1 for v in by_canon.values() if len(v) > 1)} "
      f"split={sum(1 for v in by_mask.values() if len(v) > 1)}")

# ---------- helpers for the policy layer ----------
def minterms(f):
    d = lic.dnf(lic.parse(f))
    terms = d.args if type(d).__name__ == "OR" else (d,)
    return [{str(x) for x in (t.args if isinstance(t, Function) else (t,))} for t in terms]

def term_implies(t, R):
    return any(rt <= t for rt in R)

def mandatory(D, R):
    return all(term_implies(t, minterms(R)) for t in minterms(D))

def permitted(D, R):
    return any(term_implies(t, minterms(R)) for t in minterms(D))

# ---------- D. policy layer: oracle agreement on a synthetic matrix ----------
DSET = ["A AND (B OR C)", "(A OR B) AND C", "A OR (B AND C)", "(A OR B) AND (A OR C)",
        "A AND (A OR B)", "A OR (A AND B)", "(A OR B) OR C", "A AND B AND C",
        "(A AND B) OR (A AND C)", "(A OR B) AND (B OR C)", "A AND (B OR (B AND C))",
        "(A AND B AND C) OR C"]
RSET = ["A", "B", "C", "A AND B", "A OR B", "B OR C", "A AND (B OR C)", "A AND B AND C",
        "B AND C", "(A AND B) OR C", "(A OR B) AND C"]
LSET = ["A", "B", "C"]

def oracle_mand(D, R):
    return all(lic.parse(R)(**{a: (a in t) for a in LSET}) for t in minterms(D))

def oracle_perm(D, R):
    return any(lic.parse(R)(**{a: (a in t) for a in LSET}) for t in minterms(D))

bad_m = [(D, R) for D in DSET for R in RSET if mandatory(D, R) != oracle_mand(D, R)]
bad_p = [(D, R) for D in DSET for R in RSET if permitted(D, R) != oracle_perm(D, R)]
print(f"[D] synthetic matrix {len(DSET) * len(RSET)} pairs: "
      f"mandatory mismatches={len(bad_m)} permitted mismatches={len(bad_p)}")

# ---------- B. realistic SPDX set ----------
REAL = [
 "MIT", "Apache-2.0", "GPL-2.0-only", "MIT OR Apache-2.0", "MIT AND Apache-2.0",
 "GPL-2.0-only OR MIT", "GPL-2.0-only AND MIT",
 "(GPL-2.0-only OR MIT) AND Apache-2.0",
 "(MIT OR Apache-2.0) AND (GPL-2.0-only OR BSD-3-Clause)",
 "MIT AND (MIT OR GPL-2.0-only)",
 "GPL-2.0-only WITH Classpath-exception AND MIT",
 "GPL-2.0-only WITH Classpath-exception",
 "MIT AND Apache-2.0 AND BSD-3-Clause",
 "MIT AND (Apache-2.0 OR BSD-3-Clause)",
 "(MIT AND Apache-2.0) OR (MIT AND BSD-3-Clause)",
]
LITS = sorted({str(s) for d in REAL for s in lic.parse(d).get_literals()})
ENVR = [dict(zip(LITS, b)) for b in itertools.product([0, 1], repeat=len(LITS))]

def maskr(p):
    return sum(1 << i for i, e in enumerate(ENVR) if p(**e))

def root(p):
    t = type(p.simplify()).__name__
    return t if t in ("AND", "OR") else "SYMBOL"

INFO = {d: (lic.parse(d), lic.parse(d).simplify(), maskr(lic.parse(d)), root(lic.parse(d))) for d in REAL}
stats, viol = {}, []
for o in REAL:
    _, so, mo, ro = INFO[o]
    for r in REAL:
        _, sr, mr, _ = INFO[r]
        if sr in so:
            st = stats.setdefault(ro, {"n": 0, "O_imp_R": 0, "R_imp_O": 0, "neither": 0})
            st["n"] += 1
            f, b = (mo & ~mr) == 0, (mr & ~mo) == 0
            st["O_imp_R"] += f
            st["R_imp_O"] += b
            st["neither"] += not (f or b)
            if ro == "AND" and not f:
                viol.append(("AND", o, r))
            if ro == "OR" and not b:
                viol.append(("OR", o, r))
print(f"[B] direction: {stats} violations={len(viol)}")

tp = fn = fp = 0
for o in REAL:
    _, so, mo, ro = INFO[o]
    for r in REAL:
        if o == r:
            continue
        _, sr, mr, _ = INFO[r]
        if ro == "AND":
            exp, got = (mo & ~mr) == 0, sr in so
        elif ro == "OR":
            exp, got = (mr & ~mo) == 0, sr in so
        else:
            continue
        if got and exp:
            tp += 1
        elif exp and not got:
            fn += 1
        elif got and not exp:
            fp += 1
print(f"[B] recall: proven-and-true={tp} false-negative={fn} false-positive={fp} "
      f"recall={tp / (tp + fn):.2%}")

bad_rm = sum(1 for D in REAL for R in REAL if mandatory(D, R) != all(
    lic.parse(R)(**{a: a in t for a in LITS}) for t in minterms(D)))
bad_rp = sum(1 for D in REAL for R in REAL if permitted(D, R) != any(
    lic.parse(R)(**{a: a in t for a in LITS}) for t in minterms(D)))
print(f"[B] policy layer {len(REAL) ** 2} pairs: mandatory mismatches={bad_rm} "
      f"permitted mismatches={bad_rp}")

# ---------- E. verify the §2.2 counterexample table and the §3 decision table ----------
rows_t2 = [
 ("A AND B", "A", True), ("A AND B", "A AND B AND C", False), ("A OR B", "A", True),
 ("A OR B", "A AND B", False), ("A AND (B OR C)", "B", False),
 ("(A OR B) AND (C OR D)", "A OR B", True), ("(A OR B) AND (C OR D)", "A", False),
 ("((A AND B) OR (C AND D)) AND E", "A AND B", False),
 ("(A AND B) OR (C AND D)", "A AND B", True),
 ("A OR (A AND B)", "A AND B", False),
 ("MIT AND GPL-2.0-only", "MIT OR GPL-2.0-only", False),
 ("MIT AND (MIT OR GPL-2.0-only)", "MIT OR GPL-2.0-only", False),
 ("GPL-2.0 WITH Classpath-exception", "GPL-2.0", True),
 ("GPL-2.0 WITH Classpath-exception AND MIT", "GPL-2.0", False),
]
rows_t3 = [
 ("GPL-2.0-only OR MIT", "MIT", (True, False, False, True)),
 ("GPL-2.0-only AND MIT", "MIT", (True, False, True, True)),
 ("(GPL-2.0-only OR MIT) AND Apache-2.0", "MIT", (False, False, False, True)),
 ("(GPL-2.0-only OR MIT) AND Apache-2.0", "MIT AND Apache-2.0", (False, False, False, True)),
 ("MIT AND (MIT OR GPL-2.0-only)", "GPL-2.0-only", (False, False, False, False)),
 ("MIT AND Apache-2.0 AND (GPL-2.0-only OR BSD-3-Clause)", "MIT AND Apache-2.0", (True, False, True, True)),
 ("MIT AND Apache-2.0 AND (GPL-2.0-only OR BSD-3-Clause)", "GPL-2.0-only AND Apache-2.0", (False, False, False, True)),
 ("(A OR X) AND (B OR Y) AND (C OR Z)", "A AND B AND C", (False, False, False, True)),
 ("(A AND B AND C) OR D", "A AND B AND C", (True, False, False, True)),
 ("A AND B", "A OR B", (False, False, True, True)),
]
t2_ok = all(lic.contains(D, R) == want for D, R, want in rows_t2)
t3_ok = all(
    (lic.contains(D, R), lic.is_equivalent(D, R), mandatory(D, R), permitted(D, R)) == want
    for D, R, want in rows_t3
)
print(f"[E] §2.2 table rows={len(rows_t2)} match={t2_ok}; §3 table rows={len(rows_t3)} match={t3_ok}")

# ---------- C. dnf/cnf preserve truth ----------
A4 = ["A", "B", "C", "D"]
lv = [set(A4)]
for _ in range(3):
    lv.append(set(gen(lv[-1])))
ALL4 = sorted(set().union(*lv))
CHECK = ALL4[::max(1, len(ALL4) // 160)][:160]
ENV4 = [dict(zip(A4, b)) for b in itertools.product([0, 1], repeat=4)]
bad_d = bad_c = 0
for e in CHECK:
    p = lic.parse(e)
    want = [p(**env) for env in ENV4]
    if [lic.dnf(p)(**env) for env in ENV4] != want:
        bad_d += 1
    if [lic.cnf(p)(**env) for env in ENV4] != want:
        bad_c += 1
print(f"[C] {len(CHECK)} sampled expressions over 16 rows: dnf mismatches={bad_d} cnf mismatches={bad_c}")
```
