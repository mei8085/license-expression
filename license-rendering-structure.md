# License 表达式渲染结构分析：AND / OR / WITH 括号保真性与重解析等价判据

- 分析对象：`license-expression` 工作区 `/srv/fb2/mei8085/0863-license-expression-8-d2ff73c4`
- 代码快照：git 提交 `2efada2`（合并 PR #126 `fix/validate-trailing-operators`；`CHANGELOG.rst` 顶部为 v30.4.5，`setup.cfg` 标注 30.4.4；依赖声明 `boolean.py >= 4.0`，见 `setup.cfg:51-52`）
- 核心实现：`src/license_expression/__init__.py`（1829 行）；优先级与基础字符串规则来自依赖 `boolean`（本次验证环境为 boolean.py 5.0，位于 `/tmp/le-venv/lib/python3.12/site-packages/boolean/boolean.py`）
- 验证方式：用该 venv 的解释器（Python 3.12 + pytest 9.2.0）并以 `PYTHONPATH=<本工作区>/src` 加载**本快照**代码；`python -m pytest tests/ -q` → **191 passed**；另有 400 条随机括号串 + 300 个直接构造 AST + 250 条含关键字型 license key 的配置化 fuzz，以及 24 项渲染器闭环检查，结果见第 7 节。

> 本文所有结论均可由第 6 节的参考检查器与第 7 节的复现实验复核。文中行号对应当前快照。

---

## 1. 结论速览（TL;DR）

1. **解析优先级**。`boolean.py:199` 的归并权重表为 `{NOT: 5, AND: 10, OR: 15, TOKEN_LPAR: 20}`（权重仅用于 `_start_operation` 的栈归并比较，数字大小不直接等于“结合紧度”的排序）。从可观察的解析结果看，许可语言的结合规则是：

   ```text
   括号强制分组  >  WITH（分词期原子化，视为叶子）  >  AND  >  OR
   ```

   即 **`AND` 比 `OR` 结合更紧**：`A OR B AND C` 解析为 `A OR (B AND C)`（`__init__.py:220-222` 的 doctest 与 `tests/test_license_expression.py:940-946` 锁定）。同运算符链被扁平化为一个 n 元节点（左结合、无嵌套）。许可语法不产生 `NOT` token（自定义分词器只产出 AND/OR/WITH/括号/符号），所以权重表中的 NOT 不参与许可表达式。

2. **`WITH` 根本不进入该优先级表**。它在分词阶段就被 `build_token_groups_for_with_subexpression()`（`__init__.py:959-1002`）用三元滑动窗口归并成一个原子叶子 `LicenseWithExceptionSymbol`（`__init__.py:1130-1141`），随后才交给 boolean 解析器。因此 `A WITH B` 在树中与单个 license 符号同级，是“最高优先级的原子”。

3. **渲染与规范字符串共用同一条括号规则**：`boolean.Function.__str__`（`boolean.py:1061-1075`）与项目自己的 `RenderableFunction.render`（`__init__.py:1554-1574`）都对每个参数判断 `arg.isliteral`——字面量（普通 `LicenseSymbol` 以及继承自 `boolean.Symbol` 的 `LicenseWithExceptionSymbol`，其 `isliteral=True` 见 `boolean.py:994`）直接输出；**任何复合 AND/OR 子节点都无条件包一层 `(...)`**。

   因而：
   - 规范字符串 `str(expr)` 恒等于 `expr.render("{symbol.key}")`（实测全部样本成立），也是 `Licensing.validate()` 写入 `ExpressionInfo.normalized_expression` 的值（`__init__.py:832-833`）。
   - 该规则输出的括号恰好（且保守地多于）覆盖了 AND/OR 优先级边界；对本库解析器做“输出→重解析”闭环，**有序树指纹 100% 一致**（见第 7 节矩阵）。

4. **面向人的报告应使用 `render_as_readable()`**（`__init__.py:1166-1176`、`LicenseWithExceptionSymbol.render(wrap_with_in_parens=True)`，`__init__.py:1459-1469`；CHANGELOG v1.2 起提供，测试见 `tests/test_license_expression.py:1901-1917`）。它在 AND/OR 括号规则之上，**额外给每个非顶层 WITH 复合组加上 `(LICENSE WITH EXCEPTION)` 括号**，例如：

   ```text
   parse("mit AND gpl-2.0 WITH exception-gpl-2.0-plus").render_as_readable()
   => 'mit AND (gpl-2.0 WITH exception-gpl-2.0-plus)'
   ```

   对本库自己的重解析而言，WITH 括号在词法原子化下是冗余的（去掉后仍得到同一棵树，实测 C1=True）；但它是面向人类读者和外部/下游解析器的结构契约——报告流水线不得用“无括号扁平拼接”或后处理删括号的方式生成人类可读文本。

5. **括号一旦在报告产物中丢失，重解析会按 AND>OR 重新分组，授权选择随之改变**。最小反例：

   ```text
   原表达式   (A OR B) AND C        树: AND(OR(A,B), C)
   丢括号输出 A OR B AND C          重解析: OR(A, AND(B,C))
   授权赋值   A=true, B=false, C=false
              带括号判定 = false（必须同时有 C）
              丢括号判定 = true  （仅 A 即可）
   ```

   检查器判据 `C1 有序树相等` 与 `C3 is_equivalent()` 对该变异均返回 False（第 5、6 节）。

6. **等价性判据必须分层**：`C0 可解析 → C1 有序树指纹一致（结构保真）→ C2 库内置 `==`（交换/幂等不敏感）→ C3 `Licensing.is_equivalent()` 化简等价（授权语义）→ C4 授权真值表/DNF 选择集一致（最强 ground truth）`。报告闭环要求至少 C0∧C3；“保留嵌套括号”的渲染保真要求 C1 也必须通过。重解析必须使用**与生产端相同的 `Licensing` 配置**（已知 key/别名/`is_exception`）和相同的 `simple` 模式——含关键字的多词 key（如 `GPL-2.0 or LATER`、`mit or later`）在裸 `Licensing()` 下会被切成运算符，得到不同的树（第 6.3 节实测）。

---

## 2. 实现调用链地图

| 阶段 | 关键函数/类 | 位置 | 职责 |
|---|---|---|---|
| 关键字/运算符 | `KEYWORDS`、`KW_AND/KW_OR/KW_WITH/KW_LPAR/KW_RPAR`、`OPERATORS`、`TOKEN_WITH=10` | `__init__.py:103-123` | 定义 AND/OR/WITH 与括号的词法 token；WITH 是项目自定义类型，不在 boolean 的 TOKEN_* 体系内 |
| 简单分词 | `_simple_tokenizer`（正则）、`Licensing.simple_tokenizer` | `__init__.py:125-136, 659-705` | 按空白/括号切分；`symop` 先查 `OPERATORS` 再查已知 key；假设 key 不含空格 |
| 高级分词 | `AdvancedTokenizer`（Aho-Corasick，vendored `_pyahocorasick.py`）、`Licensing.get_advanced_tokenizer` | `__init__.py:615-650`；`_pyahocorasick.py:377-498` | 把关键字与已知 key/别名（含空格、含关键字文本）加入自动机；重叠匹配按最长/最左过滤（`filter_overlapping`） |
| 未知 token 合并 | `build_symbols_from_unknown_tokens` | `__init__.py:911-956` | 连续未匹配片段合并为一个 `LicenseSymbol`（多词 key 的来源之一） |
| WITH 归并 | `build_token_groups_for_with_subexpression`、`is_with_subexpression`、`replace_with_subexpression_by_license_symbol` | `__init__.py:959-1142` | 三元滑动窗口识别 `Symbol WITH Symbol`，替换为原子 `LicenseWithExceptionSymbol`；孤立 WITH 直接抛 `ParseError` |
| 语法解析 | `Licensing.parse` → `boolean.BooleanAlgebra.parse(tokens)` | `__init__.py:476-559`；`boolean.py:180-391` | 优先级栈式 AST 构造；`ParseError` 包装为 `ExpressionParseError` |
| 等价/包含 | `Licensing.is_equivalent` / `contains` / `_parse_and_simplify` | `__init__.py:302-334` | 两端 parse 后 `simplify()` 再 `==` |
| 校验与规范串 | `Licensing.validate` → `ExpressionInfo.normalized_expression = str(parsed)` | `__init__.py:786-834`（赋值在 832-833） | 产出规范字符串；v30.4.5 起对尾随运算符等非法表达式在 validate 中报错（`CHANGELOG.rst:4-10`） |
| 符号渲染 | `LicenseSymbol.render/__str__` | `__init__.py:1309-1313` | 模板 `{symbol.key}` 格式化；`str` 即 key（空白已归一化） |
| WITH 渲染 | `LicenseWithExceptionSymbol.render(wrap_with_in_parens=...)`、`__str__` | `__init__.py:1459-1469, 1511-1512` | 输出 `LIC WITH EXC`，可选外包 `(...)` |
| 表达式渲染 | `RenderableFunction.render` | `__init__.py:1525-1574` | 递归模板渲染；对非 `isliteral` 参数加括号；kwargs 向下透传 |
| 可读渲染 | `Renderable.render_as_readable` | `__init__.py:1166-1176` | 对非 WITH 根节点以 `wrap_with_in_parens=True` 调用 `render`；根节点本身是 WITH 时不加外层括号 |
| 运算符节点 | `AND` / `OR` | `__init__.py:1577-1598` | 至少 2 个参数；`self.operator = " AND "` / `" OR "`（两侧带空格）；**不定义 `__str__`**，故 `str()` 走 `boolean.Function.__str__` |
| 基础字符串规则 | `boolean.Function.__str__` | `boolean.py:1061-1075` | 与 `RenderableFunction.render` 相同的 `isliteral` 括号规则 |
| 结构相等 | `boolean.Expression.__eq__/__hash__` | `boolean.py:818-854` | 函数节点按 `frozenset(args)` 比较：交换律、幂等不敏感 |
| 规范化化简 | `boolean.DualBase.simplify` | `boolean.py:1274-1390+` | 结合律展平、去重、吸收、排序等，产出规范布尔形式 |

---

## 3. 解析阶段：优先级如何决定授权树

### 3.1 词法层：AND/OR 是运算符，WITH 是“被提前原子化的关系”

`Licensing` 继承 `boolean.BooleanAlgebra`，但**没有使用 boolean 自带的字符串分词器**，而是在 `Licensing.tokenize()`（`__init__.py:561-613`）中产出 `(token_obj, token_string, position)` 三元组：

```python
# __init__.py:103-123
TOKEN_WITH = 10
KW_LPAR = Keyword("(", TOKEN_LPAR)
KW_RPAR = Keyword(")", TOKEN_RPAR)
KW_AND  = Keyword("and", TOKEN_AND)
KW_OR   = Keyword("or",  TOKEN_OR)
KW_WITH = Keyword("with", TOKEN_WITH)
OPERATORS = {"and": KW_AND, "or": KW_OR, "with": KW_WITH}
```

分词管线依次为：

1. 高级 Aho-Corasick 分词器（默认）或正则简单分词器；
2. `build_symbols_from_unknown_tokens` 把未被任何自动机条目命中的连续片段合并成 `LicenseSymbol`（`__init__.py:592`）；
3. 丢弃纯空白 token（`__init__.py:595`）；
4. **`replace_with_subexpression_by_license_symbol` 把 WITH 三元组合并为原子符号**（`__init__.py:598`）；
5. 最后把 `Keyword` 映射为其 `type`（`TOKEN_AND/TOKEN_OR/TOKEN_LPAR/...`），把 `BaseSymbol` 实例原样作为 token 对象交给 `BooleanAlgebra.parse`（`__init__.py:601-613`）。

关键点：boolean 解析器的 `is_operator()` 只认 `TOKEN_AND/TOKEN_OR`（`boolean.py:222-223`），优先级表里也没有 `TOKEN_WITH`。WITH 在到达解析器之前已经是一个 Symbol 对象，因此**不存在“WITH 与 AND/OR 谁优先”的语法冲突**——`A WITH B` 永远是一个叶子。

### 3.2 WITH 三元组归并的精确行为

`build_token_groups_for_with_subexpression`（`__init__.py:986-1002`）用长度为 3 的滑动 `deque` 扫描 token 流：每当窗口满 3 个且 `is_with_subexpression` 成立（首、尾都是 `LicenseSymbol`，中间是 `KW_WITH`，`__init__.py:1005-1015`），就整体产出一个三元组；否则弹出最左 token 作为单 token 产出。`replace_with_subexpression_by_license_symbol` 收到三元组后构造：

```python
# __init__.py:1130-1141
lic_exc_sym = LicenseWithExceptionSymbol(
    license_symbol=lic_sym,
    exception_symbol=exc_sym,
    strict=strict,
)
token = Token(start=lic_token.start, end=exc_token.end,
              string=token_string, value=lic_exc_sym)
```

由此得到三条对渲染保真性很重要的性质：

- **WITH 分组只看紧邻的三个词法 token，与外层括号无关**。括号 token（`KW_LPAR/KW_RPAR`）会破坏窗口匹配，使括号内/外的 WITH 仍按自身三元组归并；括号本身照常交给 boolean 解析器做分组。
- 一个孤立的 `WITH`（单 token 组）会在 `__init__.py:1044-1053` 抛出 `ParseError(PARSE_INVALID_EXPRESSION)`；`A WITH B WITH C` 这类重叠链最终也会因残留 WITH 而报错（实测）。
- `strict=True`（`Licensing.validate` 的默认值，`__init__.py:786`）额外校验左符号不能是 exception、右符号必须是 exception（`__init__.py:1056-1062, 1103-1128`）；`strict=False`（`parse` 默认）允许任意符号充当 WITH 两侧。

测试 `test_Licensing_can_tokenize_valid_expressions_with_symbols_that_contain_and_with_or`（`tests/test_license_expression.py:948-974`）证明：key 文本内部包含 `or/and/with` 子串（如 `withbsd`、`orclasspath`、`andmit`）不会被误判为关键字，因为关键字匹配的是完整 token 文本。

### 3.3 AND/OR 优先级：表与归并追踪

`boolean.BooleanAlgebra.parse` 在 `boolean.py:199` 建立：

```python
precedence = {self.NOT: 5, self.AND: 10, self.OR: 15, TOKEN_LPAR: 20}
```

`_start_operation`（`boolean.py:393-444`）在遇到新运算符时，把当前 AST 栈顶运算符与新运算符比较：

- 栈顶权重 **大于** 新运算符（`prec > op_prec`，`boolean.py:412-418`）：弹出当前末参数并把它作为新运算符的首个右参，同时把旧栈整体作为新栈的首元素（左帧）；新运算符在后续 token 与收尾时构造，再挂回旧栈——效果是权重较小的新运算符（AND）结合得更紧，成为旧栈顶运算（OR）的子节点；
- 权重相等（`boolean.py:420-423`）：保持现状 → 同运算符链展平为同一 n 元节点；
- 栈顶权重 **小于** 新运算符：先把栈顶运算用其全部参数实例化并挂回外层，再继续。

注意权重数字越大并不等于“结合越紧”的直观序；以可观察结果为准。追踪文档示例 `GPL-2.0 or LGPL-2.1 and mit`（`__init__.py:220-222`）：

```text
token 流:  GPL OR LGPL AND mit
状态演化(简化):
  GPL                         -> [None, None, GPL]
  OR                          -> [None, OR, GPL]
  LGPL 追加                   -> [None, OR, GPL, LGPL]
  AND (op_prec=10, 栈顶 OR=15, 15>10)
       pop 出 LGPL 作为 AND 右参 -> [[None, OR, GPL], AND, LGPL]
  mit 追加                    -> [[None, OR, GPL], AND, LGPL, mit]
  收尾: 内层先构造 AND(LGPL, mit) 挂回 OR 帧
       根节点 = OR(GPL, AND(LGPL, mit))
渲染:  GPL-2.0 OR (LGPL-2.1 AND mit)
```

反向 `A AND B OR C` 则在遇到 OR 时先闭合 `AND(A,B)`，得到 `OR(AND(A,B), C)`。随机 fuzz 中所有 `A/B/C/D` 与 AND/OR/括号组合均符合这一规则。

括号由 `TOKEN_LPAR` 帧实现（`boolean.py:297-305` 压栈为 `[当前ast, TOKEN_LPAR]`；`TOKEN_RPAR` 在 `boolean.py:307-347` 把帧内表达式实例化并作为单个参数挂回外层）。`LPAR` 权重 20 高于所有运算符，因此括号内的优先级被完全覆盖；括号在解析完成后**不保留为节点**，只体现在树的嵌套结构里。实测输入括号会被规范化：

| 输入 | `str(parsed)` |
|---|---|
| `(A)` / `((A))` | `A` |
| `(A OR B)` / `((A OR B))` | `A OR B`（顶层 OR 无需括号） |
| `(A OR B) AND C` | `(A OR B) AND C` |
| `A AND ((B OR C))` | `A AND (B OR C)` |
| `(A WITH B)` / `((A WITH B))` | `A WITH B` |

即：**输入括号只在影响树结构时被重新生成；冗余括号在规范串中消失**。

### 3.4 配置与分词模式会改变“同一字符串”的树

重解析不是纯语法操作，它依赖 `Licensing` 实例的词法知识：

- 构造时传入的 `symbols`（字符串或 `LicenseSymbol`）会登记到 `known_symbols` / `known_symbols_lowercase`，并把 key 与 aliases（大小写不敏感、空白归一化）加入自动机（`__init__.py:247-297, 638-647`）。命中别名时 token 的 `value` 是**规范 key 的 symbol 对象**，所以 `GPLv2`/`GPL2` 会被规范化为 `GPL-2.0`（第 7.3 节实测）。
- 自动机的最长匹配 + 重叠过滤（`_pyahocorasick.py:430-498`）使**注册的多词 key 内部出现 `and/or/with` 文本时仍按一个符号处理**，例如测试用 key `"GPL-2.0 or LATER"`、`"mit or later"`、`"something with else+"`（`tests/test_license_expression.py:1804-1874`）。
- `simple=True` 的正则分词器对每个空白分隔片段先查 `OPERATORS`（`__init__.py:698-700`），因此**不能**识别含空格/关键字的 key；对规范串 `(GPL-2.0 or LATER WITH ...)` 使用 `simple=True` 重解析会抛 `ExpressionParseError: Invalid symbols sequence ... token: "Exception"`（第 7.3 节实测）。

> 推论：报告的“可重解析等价性”必须连同生产端的 `Licensing` 配置与 `simple/strict` 选项一起约定；脱离配置讨论字符串本身是否保真没有意义。

---

## 4. 渲染阶段：规范字符串与面向人渲染的优先级处理

### 4.1 三种字符串出口

| 出口 | 调用 | 括号策略 | 用途 |
|---|---|---|---|
| 规范字符串 | `str(expr)` | `boolean.Function.__str__`：非 `isliteral` 参数包 `(...)` | 机器规范串、`ExpressionInfo.normalized_expression`、`combine_expressions`/doctest 的 `str(...)` 断言 |
| 模板渲染 | `expr.render(template="{symbol.key}")` | `RenderableFunction.render`：同样的 `isliteral` 规则；模板逐符号格式化，`*args/**kwargs` 递归透传 | 自定义报告（HTML 链接、显示名等） |
| 可读渲染 | `expr.render_as_readable()` | 上述规则 **+ 给 WITH 复合叶子加括号**（`wrap_with_in_parens=True`） | 面向人的许可报告 |
| 调试树 | `expr.pretty(...)`（继承自 boolean） | 输出 `OR(AND(...), Symbol('A'))` 缩进树 | 调试/文档（README 示例），**不是**可重解析的许可语法 |

`AND`/`OR` 类只混入 `RenderableFunction` 并设置 `self.operator`，没有重写 `__str__`（`__init__.py:1577-1598`），所以 `str(expr)` 走 `boolean.Function.__str__`；而 `RenderableFunction.render` 的注释明确说明它“derived from the `__str__` code in boolean.py”（`__init__.py:1526`），两者括号逻辑同源。实测对第 7 节全部样本：

```python
assert str(expr) == expr.render("{symbol.key}")   # True
```

### 4.2 括号判定的唯一开关：`arg.isliteral`

`boolean.Expression.__init__` 把 `isliteral=False`（`boolean.py:664`）；`boolean.Symbol.__init__` 置 `isliteral=True`（`boolean.py:994`）。项目的类层级是：

```text
LicenseSymbol(BaseSymbol) -> BaseSymbol(Renderable, boolean.Symbol)
LicenseWithExceptionSymbol(BaseSymbol) -> 同上（__init__ 调用 super().__init__(str(self))，
                                          最终走到 boolean.Symbol.__init__）
AND/OR(RenderableFunction, boolean.AND/OR) -> Function -> Expression（isliteral=False）
```

因此在渲染器看来：

- 普通 license 叶子：`isliteral=True` → 直接输出 key；
- **WITH 复合符号：`isliteral=True`** → 默认直接输出 `LIC WITH EXC`，**不被 AND/OR 渲染器当作需要括号的复合节点**；是否给 WITH 加括号完全由 `LicenseWithExceptionSymbol.render` 的 `wrap_with_in_parens` 参数决定（`__init__.py:1459-1469`）；
- AND/OR 复合节点：`isliteral=False` → 每个这样的参数都被包一层括号（`boolean.py:1068-1073` 与 `__init__.py:1569-1572`）。

`RenderableFunction.render` 的多参数分支核心：

```python
# __init__.py:1556-1574
for arg in expression_args:
    if isinstance(arg, Renderable):
        rendered = arg.render(template, *args, **kwargs)
    else:
        ...
    if arg.isliteral:
        rendered_items_append(rendered)
    else:
        rendered_items_append(f"({rendered})")
return self.operator.join(rendered_items)
```

`render_as_readable` 的透传设计（`__init__.py:1166-1176`）：

```python
def render_as_readable(self, template="{symbol.key}", *args, **kwargs):
    if isinstance(self, LicenseWithExceptionSymbol):
        # 根就是一个 WITH：顶层不需要括号
        return self.render(template=template, wrap_with_in_parens=False, *args, **kwargs)
    # 根是 AND/OR/普通符号：把开关传给所有递归 render 调用
    return self.render(template=template, wrap_with_in_parens=True, *args, **kwargs)
```

`wrap_with_in_parens` 经由 `RenderableFunction.render` 中的 `arg.render(template, *args, **kwargs)` 一路传到嵌套的 `LicenseWithExceptionSymbol.render`；普通 `LicenseSymbol.render` 签名接受 `**kwargs` 但忽略它（`__init__.py:1309-1310`），所以不会报错。

### 4.3 三种输出的实测对照（同一棵树）

| 输入表达式 | 树（有序指纹简写） | `str` / `render()` 规范输出 | `render_as_readable()` |
|---|---|---|---|
| `A OR B AND C` | `OR(A, AND(B,C))` | `A OR (B AND C)` | `A OR (B AND C)` |
| `(A OR B) AND C` | `AND(OR(A,B), C)` | `(A OR B) AND C` | `(A OR B) AND C` |
| `A AND (B OR C)` | `AND(A, OR(B,C))` | `A AND (B OR C)` | `A AND (B OR C)` |
| `((A OR B) AND C) OR D` | `OR(AND(OR(A,B),C), D)` | `((A OR B) AND C) OR D` | 同左 |
| `A AND B OR C AND D` | `OR(AND(A,B), AND(C,D))` | `(A AND B) OR (C AND D)` | 同左 |
| `GPL-2.0 WITH Classpath-exception OR MIT` | `OR(WITH(GPL,CP), MIT)` | `GPL-2.0 WITH Classpath-exception OR MIT` | `(GPL-2.0 WITH Classpath-exception) OR MIT` |
| `MIT AND (GPL-2.0 WITH Classpath-exception)` | `AND(MIT, WITH(GPL,CP))` | `MIT AND GPL-2.0 WITH Classpath-exception` | `MIT AND (GPL-2.0 WITH Classpath-exception)` |
| `(MIT OR Apache-2.0) AND (GPL-2.0 WITH CP)` | `AND(OR(MIT,Apache), WITH(GPL,CP))` | `(MIT OR Apache-2.0) AND GPL-2.0 WITH Classpath-exception` | `(MIT OR Apache-2.0) AND (GPL-2.0 WITH Classpath-exception)` |
| 复杂混合（`tests:927-938` 原例） | `OR(GPL, AND(WITH(later,classpath-Exception),mit), AND(LPL,mit), later)` | `GPL-2.0 OR (later WITH classpath-Exception AND mit) OR (LPL-2.1 AND mit) OR later` | `GPL-2.0 OR ((later WITH classpath-Exception) AND mit) OR (LPL-2.1 AND mit) OR later` |

注意最后一行可读渲染出现的双括号 `((later WITH ...) AND mit)`：外层 `(...)` 是 OR 渲染器对复合 AND 子节点的强制包裹，内层 `(...)` 是 WITH 可读包裹——两层括号各有出处，都是保真的。

### 4.4 括号的“必要性”分层（指导报告规则）

渲染器采用的是**保守策略：给每个复合子节点都加括号**，而不是计算“最少括号”。因此输出中的括号分三类：

1. **优先级必需括号（不可删）**：当一个 `OR` 复合节点作为 `AND` 的参数（或更深的反向嵌套）时，没有括号就会被 AND>OR 规则重新分组。典型：`(A OR B) AND C`、`A AND (B OR C)`、`((A OR B) AND C) OR D` 中的内层 `(A OR B)`。变异测试把 `(A OR B) AND C` 改为 `A OR B AND C` 后，C1/C3 立即失败（第 6.4 节）。
2. **保守冗余括号（删了在本库仍等价，但渲染器仍生成）**：`AND` 作为 `OR` 的参数时，由于 AND 本来就更紧，`(A AND B) OR (C AND D)` 中的两层括号在重解析后得到同一棵树（实验中去掉它们得到 `A AND B OR C AND D`，C1 仍 True、C3 仍 True）；`((A OR B) AND C) OR D` 中包裹 AND 项的最外层括号同理。渲染器不做最小化，是为了对任意树（包括直接构造的嵌套同运算符节点、`simplify()/dedup()` 产物）都无条件安全。
3. **WITH 视觉括号（本库重解析非必需，报告/互操作必需）**：规范串不给 WITH 加括号，因为 WITH 已被词法原子化；`render_as_readable()` 主动加上。它对本库闭环是冗余但无害的，对人类读者和以通用优先级解析该文本的外部工具则是明确的分组信号。

> 对任务前提的准确回应：**“报告必须保留 AND/OR/WITH 嵌套括号”在本实现中的落点是——AND/OR 括号由 `str`/`render` 的 `isliteral` 规则自动保证且是重解析保真的关键；WITH 括号由 `render_as_readable()` 显式保证。任何绕过这两个渲染器、自行拼接或清洗括号的人类报告路径，都必须用第 6 节的 C0–C3 判据证明闭环等价。**

---

## 5. 括号丢失如何改变“授权选择”

许可表达式的业务语义是授权选择：`OR` 表示可选其一，`AND` 表示同时要求，`WITH` 表示“某许可证附带某例外”的一个复合授权原子。括号改变树，就改变了在给定已授权 license 集合下的判定。

### 5.1 最小反例（已实测）

```text
原始带括号:  (A OR B) AND C
丢失括号:    A OR B AND C   -- 按 AND>OR 重解析为 OR(A, AND(B,C))
```

用第 6 节 `eval_grants` 对叶子赋值（`True`=该许可已被授予）枚举：

| 赋值 `{A,B,C}` | `(A OR B) AND C`（原树） | `A OR B AND C`（丢括号重解析） | 含义 |
|---|---|---|---|
| `{T,F,F}` | **False** | **True** | 只有 A、没有 C：原报告要求 C，丢括号后误判 A 即可满足 |
| `{F,T,T}` | True | True | 一致 |
| `{T,T,T}` | True | True | 一致 |
| `{F,T,F}` | False | False | 一致 |

差异赋值 `{A=True, B=False, C=False}` 正是“不同的授权选择”：同一份许可证清单，两种文本给出相反的合规结论。检查器输出：

```text
paren-stripped report: A OR B AND C
C1: False
C3: False
grant decision under {'A': True, 'B': False, 'C': False}
  -> kept parens: False  stripped: True
```

更大的嵌套反例（均实测 C1=False、C3=False）：

| 原树对应字符串 | 无括号扁平输出 | 重解析树 |
|---|---|---|
| `((A OR B) AND C) OR D` | `A OR B AND C OR D` | `OR(A, AND(B,C), D)`（丢失 `AND(OR(A,B),C)` 这一层） |
| `A AND (B OR C)` | `A AND B OR C` | `OR(AND(A,B), C)`（AND/OR 根节点互换） |
| `((A AND B) OR C) AND D` | `A AND B OR C AND D` | `OR(AND(A,B), AND(C,D))` |

唯一“丢括号仍等价”的典型是 `(A AND B) OR (C AND D)` → `A AND B OR C AND D`：被删的恰好是第 4.4 节第 2 类冗余括号。**因此不能用“括号看起来多余”作为删除依据，只能用树/等价判据验证。**

### 5.2 WITH 维度

在本库内，把 `render_as_readable()` 产出的 WITH 括号删掉（回到规范串形态）重解析仍 C1=True，因为 WITH 三元组归并不受括号影响（第 3.2 节）。但以下两类场景会让 WITH 括号成为真正的语义边界：

- **跨实现消费**：SPDX/其他许可表达式工具或自研报告解析器若把 `WITH` 当作带自己优先级的中缀运算符（而非在词法层原子化），`A WITH B OR C` 与 `(A WITH B) OR C` / `A WITH (B OR C)` 的分组可能不同；显式括号把作者意图固定为“`A WITH B` 是一个复合许可原子，再参与 OR/AND”。
- **报告再加工**：人类编辑、模板替换、HTML→纯文本抽取、把报告片段拼进更大的表达式时，括号可能被移除或错位；保留 `render_as_readable()` 的括号使结构在纯文本层自描述。

本库测试本身把 WITH 括号行为固化为契约：`tests/test_license_expression.py:1901-1911` 断言单 WITH 根不加括号、`mit AND gpl-2.0 WITH exception-...` 的可读输出必须是 `mit AND (gpl-2.0 WITH exception-gpl-2.0-plus)`；`test_render_with`（`:909-925`）还展示了 HTML 模板渲染是单向展示。

---

## 6. 从输出重新解析并比较等价性的判据

### 6.1 判据定义（C0–C4）

设生产端有表达式 `E`（字符串或已解析对象），报告渲染产物为 `R`（字符串），且重解析使用与生产端相同的 `Licensing` 配置 `L` 与相同的 `parse` 选项 `K`（`strict/simple/validate`）。

| 判据 | 操作 | 通过含义 | 强度/用途 |
|---|---|---|---|
| **C0 可解析性** | `R' = L.parse(R, **K)` 不抛 `ExpressionParseError/ExpressionError` | 报告文本是本库接受的合法表达式、括号平衡（官方渲染器由树 join 生成，天然无残缺运算符序列；尾随运算符的解析边界见下方说明） | 必要门槛 |
| **C1 有序树指纹相等** | `ordered_tree(E) == ordered_tree(R')`（见 6.2） | 运算符类别、参数顺序、WITH 配对、规范 key 全部一致——**括号嵌套结构保真** | 渲染闭环的严格判据，建议 CI 断言 |
| **C2 库内置结构相等** | `E == R'` | boolean 的 `Expression.__eq__` 按 `frozenset(args)` 递归比较（`boolean.py:832-854`），对 AND/OR 交换与重复幂等不敏感 | 快速结构检查；**不能单独用来抓括号重组**（根运算符类别变化时会 False，但同构重排可能漏报顺序） |
| **C3 化简布尔等价** | `L.is_equivalent(E, R)`（内部两端 `parse`+`simplify()` 后 `==`，`__init__.py:302-312, 326-334`） | 所有布尔化简/规范化后等价，即**授权选择语义相同** | 业务放行的决定性判据；任何报告产物至少必须 C0∧C3 |
| **C4 授权选择集一致** | 对叶子赋值枚举真值表（`eval_grants`），或用 `L.dnf/cnf`（`boolean.py:624-639`）展开选择项集合比较 | 在所有“已授权 license”组合下判定一致；可直接输出分歧赋值 | 最强 ground truth，适合评审/抽检 |

关于尾随运算符的解析边界（影响 C0 的解释）：孤立尾随运算符如 `"mit or"`、`"mit or mit and"` 会在收尾构造只有一个参数的 `OR/AND` 时，被 `AND/OR.__init__` 的“至少两个参数”检查拒绝并抛 `ExpressionError`（`__init__.py:1582-1598`；测试 `tests/test_license_expression.py:1027-1080`）；v30.4.5 的 `validate()` 会把 `"GPL-3.0-or-later AND"` 这类问题写入 `ExpressionInfo.errors`（`CHANGELOG.rst:4-10`）。但 `"mit or mit or"` 中最后一个同优先级 OR 会命中 `_start_operation` 的 `prec == op_prec` 分支而被当作延续、不产生新节点，解析结果静默为 `mit OR mit`（`tests:1061-1071`）。官方三种渲染器的输出都由完整树 join 而成，不会产生此类残缺序列；C1/C3 则保证即便解析器存在这种宽容行为，重解析树仍与原树一致。

判定规则建议：

- **渲染器回归/报告生成 CI**：要求 `C0 ∧ C1 ∧ C3` 全过（本库三种内置渲染器在验证矩阵中全部满足）。
- **外部文本/人工报告验收**：最低要求 `C0 ∧ C3`；若报告承诺“保留原始嵌套”，还要求 `C1`。
- `C1=False` 但 `C3=True`：说明文本被代数等价地改写（如分配律展开、括号冗余化），授权语义没变但结构已变；对“括号必须保留”的需求仍判不合格，应回退到官方渲染器输出。
- `C3=False`：**授权选择已改变**，报告不得使用。

为什么 C1 需要自定义指纹而不能只用 `==`：`boolean` 的相等是无序 frozenset 比较；而括号事故的本质是**树嵌套/根运算符变化**，多数情况下 `==` 也会 False，但有序指纹能精确定位差异（哪个运算符下的哪个子树被重组），且对参数顺序敏感，适合作为快照测试。

### 6.2 参考检查器（已在本快照上运行验证）

以下脚本即第 7 节矩阵使用的检查器（去除了本次分析用的 `sys.path` 注入；在安装了 `license-expression` + `boolean.py` 的环境直接运行，或用 `PYTHONPATH=src` 运行）：

```python
"""check_license_rendering.py — 报告输出重解析等价性判据参考实现。"""
from license_expression import Licensing, LicenseSymbol, LicenseWithExceptionSymbol


def ordered_tree(expr):
    """Order- and class-preserving AST fingerprint (C1)."""
    if isinstance(expr, LicenseWithExceptionSymbol):
        return (
            "WITH",
            ordered_tree(expr.license_symbol),
            ordered_tree(expr.exception_symbol),
        )
    if isinstance(expr, LicenseSymbol):
        return ("LIC", expr.key, bool(expr.is_exception))
    return (type(expr).__name__, [ordered_tree(arg) for arg in expr.args])


def check_roundtrip(licensing, source, renderer="canonical", parse_kwargs=None):
    """Render source with renderer, re-parse with the SAME licensing, return C0-C3."""
    parse_kwargs = dict(parse_kwargs or {})
    original = licensing.parse(source, **parse_kwargs) if isinstance(source, str) else source

    if renderer == "canonical":          # str(expr) == expr.render("{symbol.key}")
        output = str(original)
    elif renderer == "render":
        output = original.render("{symbol.key}")
    elif renderer == "readable":         # 面向人的带 WITH 括号报告
        output = original.render_as_readable()
    else:
        raise ValueError(f"unknown renderer: {renderer}")

    report = {"renderer": renderer, "output": output}
    try:
        reparsed = licensing.parse(output, **parse_kwargs)
    except Exception as exc:             # C0 fails
        report.update(C0_parseable=False, error=f"{type(exc).__name__}: {exc}")
        return report

    report["C0_parseable"] = True
    report["C1_ordered_tree_equal"] = ordered_tree(original) == ordered_tree(reparsed)
    report["C2_library_structural_eq"] = original == reparsed
    report["C3_boolean_equivalent"] = licensing.is_equivalent(
        original, output, **parse_kwargs
    )
    return report


def eval_grants(expr, granted):
    """C4: evaluate the grant decision under a leaf-assignment dict."""
    if isinstance(expr, LicenseWithExceptionSymbol):
        key = f"{expr.license_symbol.key} WITH {expr.exception_symbol.key}"
        return bool(granted.get(key, False))
    if isinstance(expr, LicenseSymbol):
        return bool(granted.get(expr.key, False))
    values = [eval_grants(arg, granted) for arg in expr.args]
    return all(values) if type(expr).__name__ == "AND" else any(values)


# 用法示例
if __name__ == "__main__":
    l = Licensing()
    for src in ["(A OR B) AND C",
                "MIT AND (GPL-2.0 WITH Classpath-exception)",
                "GPL-2.0 OR (LGPL-2.1 AND mit)"]:
        for renderer in ("canonical", "render", "readable"):
            r = check_roundtrip(l, src, renderer)
            print(renderer, src, "->", r["output"],
                  "C0/C1/C3 =", r.get("C0_parseable"),
                  r.get("C1_ordered_tree_equal"),
                  r.get("C3_boolean_equivalent"))

    # 括号丢失的检测示例
    original = l.parse("(A OR B) AND C")
    stripped = "A OR B AND C"
    print("stripped C1:", ordered_tree(original) == ordered_tree(l.parse(stripped)))
    print("stripped C3:", l.is_equivalent(original, stripped))
    assignment = {"A": True, "B": False, "C": False}
    print("grant:", eval_grants(original, assignment),
          eval_grants(l.parse(stripped), assignment))
```

期望输出（节选，即上述代码在本快照 + boolean.py 5.0 上的真实 stdout）：

```text
canonical (A OR B) AND C -> '(A OR B) AND C' C0/C1/C3 = True True True
readable MIT AND (GPL-2.0 WITH Classpath-exception) -> 'MIT AND (GPL-2.0 WITH Classpath-exception)' C0/C1/C3 = True True True
canonical GPL-2.0 OR (LGPL-2.1 AND mit) -> 'GPL-2.0 OR (LGPL-2.1 AND mit)' C0/C1/C3 = True True True
stripped C1: False
stripped C3: False
grant: False True
```

### 6.3 重解析配置一致性清单（实测踩坑点）

1. **同一个 `Licensing` 配置**：生产端若用 `Licensing(symbols=[...])` 注册了 key/别名/异常标记，消费端必须用相同符号表重建 `Licensing`。实测：

   ```text
   配置: Licensing(["GPL-2.0 or LATER", "classpath Exception", "mit",
                   "LGPL 2.1", "mit or later"])
   原串: GPL-2.0 or LATER with classpath Exception and mit or later or LGPL 2.1
   规范输出: (GPL-2.0 or LATER WITH classpath Exception AND mit or later) OR LGPL 2.1
   同配置重解析 C1=True, C3=True
   裸 Licensing() 重解析 C1=False, C3=False
     （key 文本里的 or/with/and 被当成运算符，树被重分组）
   同配置 simple=True 重解析 -> ExpressionParseError: Invalid symbols sequence
     for token: "Exception"（多词 key 不能走简单分词器）
   ```

2. **分词模式一致**：含空格的 license 名/key 必须用默认高级分词器；`simple=True` 仅适用于无空格 key（`parse` 的 docstring 明确说明，`__init__.py:506-507`）。
3. **模板产物不是可重解析文本**：HTML 模板 `'<a href="/licenses/{symbol.key}">{symbol.key}</a>'` 的输出在重解析时，合并出的未知符号含 `< > " /` 等字符，触发 `LicenseSymbol` 的 key 字符校验（`__init__.py:1204, 1236-1241`）直接抛 `ExpressionError: Invalid license key ... '<a href=...'`（C0 失败）。富文本/Markdown 报告只能用于展示；机器闭环应使用 `str(expr)` 或 `render_as_readable()` 的纯文本产物作为并行字段。
4. **自定义模板必须保持“逐符号替换为可识别 key 文本”**：若模板渲染的是显示名而非 key，消费端符号表必须把该显示名注册为别名，否则 C1 的 key 指纹不一致（C3 在无 NOT 的纯 AND/OR/WITH 语言里通常也会因叶子不同而失败）。
5. **输入类型与编码**：`parse` 接受 `str`、`bytes`（按 `str(bytes)` 容错）或已是 `LicenseExpression` 的对象（原样返回，`__init__.py:515-519`）；空串/空白返回 `None`。报告检查应显式处理 `None`（空表达式）。
6. **校验入口的差异**：`Licensing.validate()` 默认 `strict=True` 且做未知 key 检查，返回 `ExpressionInfo`；其 `normalized_expression` 仅在无错误时设置为 `str(parsed)`（`__init__.py:806-834`）。要拿“带 WITH 括号的人类可读串”，应对同一解析对象调用 `render_as_readable()`，或对 `normalized_expression` 用相同配置重新 `parse` 后再渲染。

### 6.4 推荐的报告生产/验收流水线

```text
原始表达式字符串
   │  L = Licensing(symbols=...)        # 生产/消费共用同一份符号表
   ▼
E = L.parse(raw, strict=..., simple=...)
   ├─ 机器规范字段:  canonical = str(E)                 # == E.render("{symbol.key}")
   │                     （AND/OR 优先级括号齐全；WITH 为原子无括号）
   ├─ 人类报告字段:  human = E.render_as_readable()      # AND/OR 括号 + WITH 括号
   │                     （如需 HTML：E.render(html_template)，仅展示，不回解析）
   ▼
交付前 CI 检查（对 canonical 与 human 各跑一次）:
   r = check_roundtrip(L, E, renderer=...)
   assert r.C0_parseable and r.C1_ordered_tree_equal and r.C3_boolean_equivalent
   （对人工编辑过的报告文本：直接 check_roundtrip(L, human_text, ...)，
     并在 C1/C3 失败时拒绝发布或回退到官方渲染）
```

若报告必须嵌入外部系统（可能用别的解析器），优先交付 `render_as_readable()` 的纯文本作为可复制的规范表达，并在文档中声明语法为 license-expression 的 AND/OR/WITH（AND 优先于 OR、WITH 为 `LICENSE WITH EXCEPTION` 二元原子、括号强制分组）。

---

## 7. 验证记录（本次分析实际执行）

环境：`/tmp/le-venv/bin/python`（Python 3.12.3，boolean_py 5.0，pytest 9.2.0），`PYTHONPATH=/srv/fb2/mei8085/0863-license-expression-8-d2ff73c4/src`，并打印确认 `license_expression.__file__` 指向本工作区（注意：该 venv 的 editable `.pth` 原本指向另一个任务副本 `0848-license-expression-3-.../src`；必须用 `PYTHONPATH` 覆盖，且不要加 `python -I`——`-I` 会忽略 `PYTHONPATH`）。

1. **测试套件基线**：`PYTHONPATH=<本仓库>/src /tmp/le-venv/bin/python -m pytest tests/ -q` → `191 passed in 0.28s`（含 `tests/test_license_expression.py` 与 `tests/test__pyahocorasick.py`）。
2. **内置渲染器闭环矩阵**：9 个代表性表达式 × 3 种渲染器（canonical/render/readable）= 27 项（参考检查器主样本为 8×3=24 项），全部 `C0=True, C1=True, C2=True, C3=True`；`str(expr) == expr.render("{symbol.key}")` 对全部样本为 True。
3. **随机 fuzz**：
   - 400 条随机带括号 AND/OR 字符串（深度≤4、2–3 元），可解析样本经三种渲染器输出重解析，**有序树不一致数 = 0**（1200 个输出）；
   - 300 个直接构造的嵌套 AST（含同运算符嵌套，模拟 `simplify/dedup/combine_expressions` 产物）× 3 渲染器，**C3 等价失败数 = 0**；
   - 250 条基于注册的含关键字多词 key（`GPL-2.0 or LATER`、`mit or later`、`Classpath Exception` 等）的随机表达式 × 3 渲染器，**C0/C1/C3 失败数 = 0**。
4. **括号变异/反例**：`(A OR B) AND C` → 删括号 `A OR B AND C`，C1=False、C3=False；授权赋值 `{A:T,B:F,C:F}` 判定由 False 变 True（第 5.1 节）。
5. **配置敏感性**：含关键字多词 key 的规范串在同配置下 C1/C3=True；裸 `Licensing()` 下 C1/C3=False；`simple=True` 抛 `ExpressionParseError`（第 6.3 节）。
6. **富模板**：HTML 模板输出重解析在 `LicenseSymbol` 字符校验处抛 `ExpressionError`（C0=False），证明展示模板不能直接回解析。
7. **既有测试契约**：与括号/渲染直接相关的测试全部通过，包括 `test_render_complex`（`:882`）、`test_render_with`（`:909`）、`test_parse_complex`（`:927`）、`test_render_plain`（`:1895`）、三个 `render_as_readable` 测试（`:1901-1917`）、尾随运算符测试（`:1027-1080`）。

复现命令（在已安装依赖的环境中）：

```bash
cd /srv/fb2/mei8085/0863-license-expression-8-d2ff73c4
python -m pytest tests/ -q
# 将 6.2 的检查器保存为 check_license_rendering.py 后：
PYTHONPATH=src python check_license_rendering.py
```

---

## 8. 结论与给报告实现的硬性要求

- 许可报告的括号不是排版装饰：在 AND 优先于 OR 的解析规则下，`OR` 子树作为 AND 参数时的括号是授权树结构的一部分；删除它会让重解析得到不同的布尔树，并在具体授权赋值下翻转合规结论。
- 本实现的渲染链已经提供正确的保真性机制：`str()`/`render('{symbol.key}')` 按 `isliteral` 对所有复合 AND/OR 参数加括号，输出对本库解析器严格 round-trip；`render_as_readable()` 额外保留 `WITH` 嵌套括号，是面向人的报告应当使用的渲染入口（`__init__.py:1166-1176`）。
- `WITH` 在解析期被原子化为 `LicenseWithExceptionSymbol`，所以其括号对本库自解析是冗余的，但在人类可读性与跨工具互操作层面是必要的结构标记；报告管线不得剥离。
- 任何自定义报告渲染（自定义模板、HTML/Markdown、人工编辑、跨系统拼接）都必须通过第 6 节的判据闭环：**同配置重解析 C0 可解析、C1 有序树一致、C3 布尔等价**；涉及授权结论时用 C4 真值表抽检分歧。配置（符号表/别名/异常标记/分词模式）必须在生产与重解析两端保持一致，否则含关键字的多词 license key 会被错误切分。
- 一句话判据：**把报告里的纯文本许可串用同一个 `Licensing` 重新解析，得到的有序树必须与渲染前的树逐节点相同（C1），且 `is_equivalent` 必须为真（C3）；任何一项不满足，就说明报告丢失或改变了 AND/OR/WITH 嵌套，不能作为授权依据发布。**

---

## 附：关键代码位置索引

- `src/license_expression/__init__.py:103-123` — WITH token 与关键字定义
- `src/license_expression/__init__.py:302-334` — `is_equivalent` / `_parse_and_simplify`
- `src/license_expression/__init__.py:476-613` — `parse` / `tokenize` 管线
- `src/license_expression/__init__.py:615-705` — 高级/简单分词器与符号注册
- `src/license_expression/__init__.py:786-834` — `validate` 与 `normalized_expression = str(...)`
- `src/license_expression/__init__.py:911-1142` — 未知符号合并与 WITH 三元组原子化
- `src/license_expression/__init__.py:1145-1176` — `Renderable.render` / `render_as_readable`
- `src/license_expression/__init__.py:1209-1323` — `LicenseSymbol`（key 校验、保留字、render/str）
- `src/license_expression/__init__.py:1403-1522` — `LicenseWithExceptionSymbol`（WITH 渲染与 `wrap_with_in_parens`）
- `src/license_expression/__init__.py:1525-1598` — `RenderableFunction.render` 与 `AND`/`OR` 运算符
- `src/license_expression/__init__.py:1773-1829` — `combine_expressions`（`simple=True` 解析）
- `src/license_expression/_pyahocorasick.py:377-498` — Aho-Corasick 分词与重叠过滤
- `tests/test_license_expression.py:882-938` — 复杂渲染与 WITH/AND 混合预期
- `tests/test_license_expression.py:1027-1080` — 尾随运算符/非法序列
- `tests/test_license_expression.py:1804-1917` — 含关键字多词 key 与 `render_as_readable` 契约
- `boolean/boolean.py:199, 393-444` — 优先级表与 `_start_operation` 归并
- `boolean/boolean.py:307-347` — 括号帧处理
- `boolean/boolean.py:818-854` — 函数节点 hash/eq（frozenset，交换幂等）
- `boolean/boolean.py:988-994` — `Symbol.isliteral = True`
- `boolean/boolean.py:1061-1075` — `Function.__str__` 括号规则
