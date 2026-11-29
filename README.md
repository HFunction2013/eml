# EML — Exp-Minus-Log

A Python tool that compiles ordinary mathematical expressions into **pure EML trees**, where every internal node is the same binary operator

\[
\mathrm{eml}(x, y) = e^x - \ln y
\]

and every leaf is either the variable `x` or the constant `1`. It also goes the other way: a reverse simplifier that reads such a tree back into familiar notation (`sin`, `sqrt`, `π`, ...), plus a complex-valued evaluator and two REPLs.

The operator and the underlying mathematics come from Andrzej Odrzywołek, *All elementary functions from a single binary operator* ([arXiv:2603.21852](https://arxiv.org/abs/2603.21852), 2026). This repository is an independent Python implementation of that basis — forward compiler, evaluator, reverse engine, and interactive front ends.

`MIT` · `Python 3.8+` · no runtime dependencies (`genicon.py` is the only script that wants Pillow)

---

## Background: one operator for all of elementary mathematics

A single two-input gate (NAND) is enough for all of Boolean logic. Continuous mathematics had no comparable primitive: computing `sin`, `cos`, `sqrt` or `log` has always required a handful of distinct operations.

The paper shows that one binary operator is enough:

\[
\mathrm{eml}(x, y) = \exp(x) - \ln(y) \quad\text{together with the constant } 1
\]

Everything on a scientific calculator follows from it — the constants \(e\), \(\pi\), \(i\); addition, subtraction, multiplication, division and powers; roots, exponentials and logarithms; the six trigonometric functions and their inverses; the hyperbolic functions and their inverses. Concretely:

\[
e^x = \mathrm{eml}(x, 1), \qquad \ln x = \mathrm{eml}\bigl(1, \mathrm{eml}(\mathrm{eml}(1, x), 1)\bigr), \qquad e = \mathrm{eml}(1, 1)
\]

Because of this the whole grammar collapses to two productions:

```
S → 1 | eml(S, S)
```

So *every* elementary expression is a binary tree of identical nodes — a striking structural simplification. The price is depth: `exp` sits at depth 1, but multiplication needs depth 8, and several operations require long, counter-intuitive trees. The same uniform structure is what makes EML trees usable as trainable circuits: the paper reports gradient-based symbolic regression (Adam on EML trees) that exactly recovers closed-form functions from numerical data at shallow depths — 100% of runs at depth 2, around 25% at depths 3–4, essentially never at depth 6 from random initialization.

The paper also notes that the operator is not unique; `edl(x,y) = e^x/\ln y` (with constant \(e\)) and \(-\mathrm{eml}(y,x)\) (with constant \(-\infty\)) are close cousins. This repository implements the `eml` + `1` variant.

---

## What is in the box

| Path | Role |
| --- | --- |
| `eml/eml.py` | The term algebra: `Node`, the three node kinds, and every operation written as a short EML rewrite |
| `eml/compiler.py` | Lexer + recursive-descent parser: math expression text → `Node` tree |
| `eml/constants.py` | `NodeType` enum (`X`, `ONE`, `EML`) |
| `reverse_eml.py` | Reverse engine: EML text → promoted AST → algebraic simplification → function recognition → readable math |
| `rev-repl.py` | REPL for the reverse direction (math ↔ EML, `source`, `let`, `eval`, built-in tests) |
| `com-repl.py` | REPL for the forward direction (print the EML tree, optionally evaluate with `with x=...`) |
| `genicon.py` | Generates `eml_icon.ico` (not needed to use the tool) |

---

## How it works

### 1. The term algebra: three node kinds, one operator

The entire AST vocabulary is three constructors:

```python
NodeType.X     # the variable
NodeType.ONE   # the constant 1
NodeType.EML   # eml(left, right)
```

There is no `+` node, no `sin` node, no number literals — only `eml`, `x`, `1`. That is exactly the paper's grammar `S → 1 | eml(S, S)`, with `x` added as a terminal for functions of one variable.

### 2. Forward compilation: from `sin(x)` down to a single operator

`eml/eml.py` defines the familiar operations as tiny identities over `EXP`/`LN` (which are themselves `eml`), so the rewrite is one or two lines per function:

| Operation | EML identity | Why it works |
| --- | --- | --- |
| `EXP(x)` | `f(x, 1)` | `e^x − ln 1 = e^x` |
| `LN(x)` | `f(1, f(f(1, x), 1))` | the paper's depth-3 logarithm |
| `SUB(x, y)` | `f(LN(x), EXP(y))` | `e^{ln x} − ln(e^y) = x − y` |
| `ZERO`, `NEG(x)` | `SUB(1,1)`, `SUB(0,x)` | subtraction gives additive inverses |
| `ADD(x, y)` | `SUB(x, NEG(y))` | `x − (−y)` |
| `MUL(x, y)` | `EXP(ADD(LN(x), LN(y)))` | `e^{ln x + ln y} = xy` |
| `RECIP(x)` | `EXP(NEG(LN(x)))` | `e^{−ln x} = 1/x` |
| `DIV(x, y)` | `MUL(x, RECIP(y))` | |
| `POW(x, y)` | `EXP(MUL(y, LN(x)))` | `e^{y ln x} = x^y` |
| `SQRT(x)` | `POW(x, 1/2)` via `ROOT_N` | |
| `ABS(x)` | `SQRT(SQUARE(x))` | `sqrt(x²)` gives the magnitude (principal branch) |
| `SIN(x)`, `COS(x)` | `(e^{ix} − e^{−ix})/(2i)`, `(e^{ix} + e^{−ix})/2` | Euler's formula, with `i = -SQRT(-1)` |
| `ARCSIN`, `ARCTAN` | `−i ln(ix + sqrt(1−x²))`, `(i/2) ln((i−x)/(i+x))` | standard complex logarithms |
| `PI()` | `I() * LN(-1)` | `(−i)(iπ) = π` |
| `E()` | `f(1, 1)` | |

Hyperbolic and inverse-hyperbolic functions, `LOG`, `LOG2`, `LOG10`, `SINC`, `LOGISTIC`, `MAX`/`MIN`, `STEP`/`RECT`/`SGN`, `HYPOT`, `CLAMP` and more are composed from the same handful of primitives. Nothing is special-cased at the "virtual machine" level — the VM only knows `eml`.

The result is deliberately *pure but not minimal*. Every integer goes through `CONST(n)`, which is a binary decomposition built from `1`, and every constant is itself an EML expression, so sharing is lost and trees grow fast:

```
exp(x)   3 nodes,  depth 1
ln(x)    7 nodes,  depth 3
x + 1   31 nodes,  depth 10
2*x     75 nodes,  depth 18
x^2     83 nodes,  depth 19
sin(x) 719 nodes,  depth 49
```

This matches the paper's remark that its prototype Python compiler is unoptimized and that direct exhaustive search finds much shorter formulas — shortness is a separate search problem, not something this compiler attempts.

### 3. Parsing (`eml/compiler.py`)

A classic two-stage front end:

- **Lexer** — numbers (`int`/`float`), identifiers matched against the function and constant tables (case-insensitive, with longest-prefix fallback), the operators `+ - * / ^`, parentheses and commas.
- **Recursive descent with precedence climbing** — `+ -` at 1, `* /` at 2, `^` at 3, unary minus at 4. Integers become `CONST(n)`; floats are converted with `Fraction(num).limit_denominator(1000)` and emitted as `DIV(p, q)`, so `0.5` and `X/2` build the same tree shape.

### 4. Evaluation (`Node.evaluate`)

Evaluation is complex-valued (`cmath`), because half of the identities above only hold over \(\mathbb{C}\) (`sqrt(-1)`, `ln(-1)`, `sin` via exponentials). Two pragmatic touches:

- `ln(0)` returns a `-1e6` sentinel instead of raising.
- every partial result is "cleaned": magnitudes below `1e-6` are set to zero and the rest is rounded to 10 digits, which hides the noise that accumulates through long chains of `exp`/`ln`.

So `SIN(1)` evaluates to `0.8414709847` and `PI()` to `3.1415926534`. The cleanup is also why a nominal integer can come back as `5.0000000006`.

### 5. Reverse simplification (`reverse_eml.py`)

The reverse direction is the hard one, and worth being explicit about *why*: EML trees are **not unique**. Many structurally different trees denote the same elementary function, and the function has no canonical EML spelling. Reversing is therefore not "parse and print" — it is a heuristic search for a *readable* form. The pipeline:

1. **Parse** `f(a, b)` text into a raw AST containing only `eml`, `x`, `1`.
2. **Lift** (`lift`) — bottom-up promotion from EML to higher operations. Compound patterns must be matched *before* recursing, otherwise the inner nodes get promoted first and the pattern is destroyed:
   - `LN(A) = f(1, f(f(1, A), 1))` — matched pre-recursion,
   - `EXP(A) = f(A, 1)`,
   - `SUB(A, B) = f(LN(A), EXP(B))`,
   - fallback: `eml(A, B)` → `exp(A) − ln(B)`.
3. **Simplify** (`simplify`) — local rewrite rules applied bottom-up and iterated to a fixed point (max 50 passes). Constant folding is deliberately conservative: it only fires when the result is an exact integer, so `sqrt(5)` and `ln(2)` stay symbolic instead of decaying into floats. Rules include:
   - identity/annihilator laws (`a+0`, `a*0`, `a*1`, `a/a`, `a−a`, double negation),
   - `exp(ln x) = x`, `ln(exp x) = x`, `exp(−ln x) = 1/x`,
   - `exp(a+b) = exp(a)·exp(b)`, with `ln` terms promoted to the number itself and `−ln` terms to its reciprocal,
   - `exp(b·ln a) = a^b`, `ln(a·b) = ln a + ln b`, `ln(a/b) = ln a − ln b`, `ln(a^b) = b ln a`,
   - division flattening and factor cancellation, `a^(1/2) → sqrt(a)`, `sqrt(a²) → |a|`,
   - trigonometric parity, periodicity and reduction formulas (`sin(π−x)`, `sin(π/2+x)`, `sin(x+2π)`, `tan(x+π)` ...),
   - Pythagorean identities: `sin²+cos² = 1`, `1+tan² = sec²`, `tan·cot = 1`, ...
4. **Recognize functions** (`recognize_functions`) — turn the now-uniform exponential soup back into named functions. This is the part that must cope with many equivalent shapes: `sin`/`cos` recovered from `(e^{iθ} ± e^{−iθ})/2` or `/(2i)`, including the sign-nested forms the compiler actually emits; `sinh`/`cosh` from real exponential pairs; `tan = sin/cos`, `sec = 1/cos`, `csc` from `2i/(e^{iθ}−e^{−iθ})`; `arctan` from `−i ln((i−x)/(i+x))`; `π` from `(−i)·ln(−1)`; `e` from `exp(1)`.
5. **Alternate** simplification and recognition (up to 15 rounds, stopping when stable) — simplification alone can destroy a recognizable shape and recognition alone emits nodes that still need simplification.
6. **Print** (`to_math`) with precedence-aware parenthesization.

Verified round trips (input is compiled to EML first, then reversed):

```
SIN(X)          →  sin(x)
SIN(X)/COS(X)   →  tan(x)
SQRT(X)         →  sqrt(x)
ABS(X)          →  abs(x)
LOG(2, X)       →  ln(x)/ln(2)
X^X             →  x^x
(X+1)^2         →  (x + 1)^2
ARCTAN(X)       →  arctan(x)
PI()            →  pi
PHI()           →  (1 + sqrt(5))/2
```

Direct EML input works too:

```
f(X, 1)                      →  exp(x)
f(1, f(f(1, X), 1))          →  ln(x)
f(1, 1)                      →  e
f(f(1, f(f(1, X), 1)), f(1, 1))  →  x - 1
```

### 6. Front ends

- `com-repl.py` — forward REPL. Prints the parsed EML tree; with a `with x=<expr>` clause it first evaluates `<expr>` at `x = 0`, then substitutes that value and evaluates the main expression.
- `rev-repl.py` — reverse REPL with two input modes (math text, or raw EML), `source <file>`, `let x=`, `eval`, `tree on/off`, history, and a built-in suite of 40 round-trip cases (`test`).

---

## Quick start

No dependencies for the compiler or the reverse engine:

```bash
git clone https://github.com/HFunction2013/eml.git
cd eml

python3 com-repl.py          # forward REPL:  math → EML
python3 rev-repl.py          # reverse REPL:  EML / math → simplified math
python3 rev-repl.py "SIN(X)+1"          # one-shot: prints "1 + sin(x)"
python3 rev-repl.py --eml "f(X, 1)"     # one-shot in EML mode
python3 reverse_eml.py       # self-test
```

Library use:

```python
from eml import parse_expr, evaluate_expr          # forward
from reverse_eml import reverse_eml, reverse_from_original

node = parse_expr("SIN(X)")
print(node)                     # f(f(f(1, f(f(1, f(1, ...
print(node.evaluate(1 + 0j))     # (0.8414709847+0j)

expr, value = evaluate_expr("LOG2(X)", complex(8))   # (3.0000000004+0j)

print(reverse_eml("f(1, f(f(1, X), 1))"))           # ln(x)
print(reverse_from_original("SIN(X)/COS(X)"))       # tan(x)
```

### REPL commands (`rev-repl.py`)

| Command | Meaning |
| --- | --- |
| `exit` / `quit` / `q` | leave |
| `eml` / `math` / `mode` | switch or show the input mode |
| `source <file>` | run commands from a file (nesting up to 5 levels) |
| `let x=<value>` / `x=<value>` / `vars` | set/inspect the value used for evaluation |
| `eval <expr>` | evaluate at the current `x` |
| `tree on/off` | show the intermediate EML tree |
| `test` | run the 40 built-in round-trip cases |
| `history`, `clear` | history, clear screen |

A trailing `\c` clears the current input line, kept for compatibility with `com-repl.py`.

---

## Known limitations

- **The forward compiler is not minimal.** It rewrites every constant from scratch, so `sin(x)` takes 719 nodes and `x/2` takes 103. Producing short EML formulas is a separate exhaustive-search problem (the paper's Table 4), not implemented here.
- **Reverse is heuristic, not canonical.** It returns *a* readable form; a different but equivalent EML tree can come back differently, and it can prefer one reading over another when both are valid. It is not a proof of equivalence.
- **Univariate and complex.** Only `x` is supported as a variable, and everything is evaluated on the principal branch: `sqrt(x²) → |x|`-style rules assume it. `STEP`/`SGN`/`MAX`/`MIN` are formal (defined through `|x|` and division) and are singular at the boundaries where they are evaluated.
- **Numeric evaluation is rounded.** Results are cleaned to 10 digits and `ln(0)` is special-cased to a sentinel, so exact integers may surface as `5.0000000006`.
- **The reverse engine trades speed for readability.** Long trees are walked repeatedly (up to 15 simplify/recognize rounds), and deep inputs are slow.

## References

- A. Odrzywołek, *All elementary functions from a single binary operator*, arXiv:2603.21852 (2026). <https://arxiv.org/abs/2603.21852>
- Supplementary Information and the author's Mathematica/Rust verification toolkit accompany the paper; the shortest-form depths quoted above are from its Tables 2–4.

## License

MIT — see [LICENSE](LICENSE).

---

# 中文版

## 这是什么

把普通数学表达式编译成**纯 EML 树**的 Python 工具：每个内部节点都是同一个二元算子

\[
\mathrm{eml}(x, y) = e^x - \ln y
\]

叶子只能是变量 `x` 或常数 `1`。反方向同样支持：逆向化简器把这种树读回成 `sin`、`sqrt`、`π` 等熟悉的形式；另外还有复数求值器和两个 REPL。

算子与背后的数学来自 Andrzej Odrzywołek 的论文 *All elementary functions from a single binary operator*（[arXiv:2603.21852](https://arxiv.org/abs/2603.21852)，2026）。本仓库是对该基的独立 Python 实现：正向编译器、求值器、逆向引擎与交互前端。

`MIT` · `Python 3.8+` · 运行时不依赖第三方库（只有 `genicon.py` 需要 Pillow）

## 背景

数字硬件里一个二输入门（NAND）就够撑起整个布尔逻辑；连续数学却一直没有可类比的原子——算 `sin`、`cos`、`sqrt`、`log` 总得要一堆不同操作。

论文证明一个二元算子就够：

\[
\mathrm{eml}(x, y) = \exp(x) - \ln(y)，外加常数 1
\]

科学计算器上的东西都能从它长出来：常数 \(e\)、\(\pi\)、\(i\)，加减乘除与幂，根式、指数、对数，六个三角函数及其反函数，双曲函数及其反函数。例如

\[
e^x = \mathrm{eml}(x, 1), \qquad \ln x = \mathrm{eml}\bigl(1, \mathrm{eml}(\mathrm{eml}(1, x), 1)\bigr), \qquad e = \mathrm{eml}(1, 1)
\]

于是整个文法塌缩成两条产生式：

```
S → 1 | eml(S, S)
```

也就是说，任何初等表达式都是一棵节点完全相同的二叉树——结构上极其干净。代价是深度：`exp` 在深度 1，但乘法要到深度 8，不少运算需要又长又反直觉的树。同样的统一结构也让 EML 树可以当作可训练电路：论文用 Adam 在 EML 树上做梯度式符号回归，在浅深度上能精确还原闭式函数——深度 2 时 100% 成功，深度 3–4 约 25%，深度 6 从随机初始化基本不收敛。

论文还指出该算子并不唯一：`edl(x,y) = e^x/\ln y`（配常数 \(e\)）与 \(-\mathrm{eml}(y,x)\)（配 \(-\infty\)）是近亲。本仓库实现的是 `eml` + `1` 这一支。

## 代码原理

**1. 项代数只有三种节点。** `NodeType` 就是 `X`、`ONE`、`EML`——没有 `+` 节点、没有 `sin` 节点、没有数字字面量，正好对应 `S → 1 | eml(S, S)`，只额外把 `x` 当作单变量函数的终结符。

**2. 正向：把 `sin(x)` 压成单一算子。** `eml/eml.py` 里每个熟函数都是一两行恒等式，全部落在 `EXP`/`LN`（而它们本身就是 `eml`）上：

- `EXP(x) = f(x, 1)`；`LN(x) = f(1, f(f(1, x), 1))`；`E = f(1, 1)`
- `SUB(x, y) = f(LN(x), EXP(y))`，因为 \(e^{\ln x} - \ln e^y = x - y\)
- `ZERO = SUB(1,1)`、`NEG(x) = SUB(0,x)`、`ADD(x,y) = SUB(x, NEG(y))`
- `MUL(x,y) = EXP(ADD(LN x, LN y))`、`RECIP = EXP(NEG(LN x))`、`DIV = MUL(x, RECIP y)`
- `POW(x,y) = EXP(MUL(y, LN x))`、`SQRT = POW(x, 1/2)`、`ABS = SQRT(SQUARE)`
- `SIN = (e^{ix} - e^{-ix})/(2i)`、`COS = (e^{ix} + e^{-ix})/2`，其中 `I() = -SQRT(-1)`
- `ARCSIN = -i ln(ix + sqrt(1-x²))`、`ARCTAN = (i/2) ln((i-x)/(i+x))`
- `PI() = I() * LN(-1)`，即 \((-i)(i\pi) = \pi\)

双曲/反双曲、`LOG`/`LOG2`/`LOG10`、`SINC`、`LOGISTIC`、`MAX`/`MIN`、`STEP`/`RECT`/`SGN`、`HYPOT`、`CLAMP` 等全部由这几个原语组合而成；"虚拟机"层面只认 `eml`。

结果是**纯粹但不最短**：每个整数都走 `CONST(n)` 的二进制拆解，每个常数本身又带完整子树，因此共享被丢掉、树迅速膨胀——`exp(x)` 3 个节点、`ln(x)` 7 个、`x+1` 31 个、`2*x` 75 个、`x^2` 83 个、`sin(x)` 719 个（深度 49）。论文也说过它的原型 Python 编译器未做优化、直接穷举搜索能得到短得多的公式；"最短"是另一个搜索问题，本工具不追求。

**3. 解析。** 词法分析（数字 / 标识符 / 运算符 / 括号逗号）+ 递归下降（优先级 `+ -` 1、`* /` 2、`^` 3、一元负号 4）。整数转 `CONST(n)`，浮点用 `Fraction.limit_denominator(1000)` 转成分数按 `DIV(p, q)` 落地，所以 `0.5` 与 `X/2` 得到同形状的树。

**4. 求值。** 全程复数（`cmath`），因为一半恒等式只在复数域成立。两个实用处理：`ln(0)` 返回 `-1e6` 哨兵而不抛异常；每个中间结果都做"清洗"——绝对值小于 `1e-6` 部分置零、其余四舍五入到 10 位，以掩盖长 `exp`/`ln` 链累积的噪声。

**5. 逆向化简（重点）。** EML 树**不唯一**：大量结构不同的树表示同一个初等函数，函数本身也没有规范 EML 拼法。所以逆向不是"解析再打印"，而是启发式地找回**可读**形式。流程：

1. 解析 `f(a, b)` 文本 → 只含 `eml`/`x`/`1` 的原始 AST；
2. **提升**（`lift`）：自底向上把 EML 还原成高级运算。复合模式必须在递归**之前**匹配，否则子节点先被提升、模式就被破坏：`LN(A)` 模式 `f(1, f(f(1,A),1))` 先匹配，然后 `EXP(A) = f(A,1)`，然后 `SUB(A,B) = f(LN(A), EXP(B))`，兜底 `exp(A) - ln(B)`；
3. **化简**（`simplify`）：自底向上套局部重写规则并迭代到不动点（上限 50 轮）。常数折叠刻意保守——只在结果为精确整数时才折叠，好让 `sqrt(5)`、`ln(2)` 保持符号形式而不退化成浮点。规则包括恒等/吸收律、`exp(ln x)=x`、`ln(exp x)=x`、`exp(a+b)` 拆成乘积（`ln` 项提成自身、`-ln` 项提成倒数）、`exp(b·ln a)=a^b`、对数法则、除法扁平化与约分、`a^(1/2)→sqrt(a)`、`sqrt(a²)→|a|`、三角奇偶性/周期性/诱导公式、以及 `sin²+cos²=1` 之类的勾股恒等式；
4. **函数识别**（`recognize_functions`）：把已经均匀化的指数汤认回具名函数。难在要兼容编译器实际产出的各种等价形状：`sin`/`cos` 从 `(e^{iθ} ± e^{-iθ})/2` 或 `/(2i)`（包括符号嵌套形式）中还原，`sinh`/`cosh` 从实指数对，`tan = sin/cos`，`sec = 1/cos`，`csc` 从 `2i/(e^{iθ}-e^{-iθ})`，`arctan` 从 `-i ln((i-x)/(i+x))`，`π` 从 `(-i)·ln(-1)`，`e` 从 `exp(1)`；
5. **交替**化简与识别（最多 15 轮，稳定即停）——只化简会破坏可识别结构，只识别又会留下待化简节点；
6. **打印**（`to_math`），按优先级补括号。

实测往返（先编译成 EML 再逆回）：`SIN(X)` → `sin(x)`、`SIN(X)/COS(X)` → `tan(x)`、`ABS(X)` → `abs(x)`、`LOG(2,X)` → `ln(x)/ln(2)`、`X^X` → `x^x`、`(X+1)^2` → `(x + 1)^2`、`PI()` → `pi`、`PHI()` → `(1 + sqrt(5))/2`。直接输入 EML 亦可：`f(X,1)` → `exp(x)`、`f(1, f(f(1,X),1))` → `ln(x)`、`f(1,1)` → `e`。

**6. 前端。** `com-repl.py` 是正向 REPL（打印解析后的 EML 树；带 `with x=<表达式>` 时先在 `x=0` 处算出该值再代入求值）；`rev-repl.py` 是逆向 REPL（数学/EML 双模式、`source` 脚本、`let x=`、`eval`、`tree`、历史、40 项内置回归测试）。

## 使用方法

```bash
git clone https://github.com/HFunction2013/eml.git
cd eml

python3 com-repl.py                      # 正向: 数学表达式 → EML
python3 rev-repl.py                      # 逆向: EML/数学 → 化简结果
python3 rev-repl.py "SIN(X)+1"           # 单次执行，输出 1 + sin(x)
python3 rev-repl.py --eml "f(X, 1)"      # EML 模式单次执行
python3 reverse_eml.py                   # 自测
```

REPL 命令：`exit/quit/q`、`eml`/`math`/`mode`、`source <文件>`（最多 5 层嵌套）、`let x=<值>` / `x=<值>` / `vars`、`eval <表达式>`、`tree on/off`、`test`（40 项）、`history`、`clear`；行尾 `\c` 清空当前行（兼容 `com-repl.py`）。

## 已知限制

- **正向编译器不追求最短**：所有常数都从零重建，`sin(x)` 要 719 个节点、`x/2` 要 103 个；要短公式得靠独立穷举搜索（论文 Table 4），本工具未实现。
- **逆向是启发式、非规范**：给出的是"一种"可读形式，等价的另一棵树可能逆回不同但同样合法的写法；它不提供等价性证明。
- **单变量 + 复数主值**：只支持变量 `x`，全程按复平面主值求值，`sqrt(x²) → |x|` 一类规则依赖这一约定；`STEP`/`SGN`/`MAX`/`MIN` 是通过 `|x|` 与除法形式化定义的，在边界点上是奇异的。
- **数值结果是清洗过的**：保留 10 位并特判 `ln(0)`，所以精确整数可能显示成 `5.0000000006`。
- **逆向以速度换可读性**：长树会被反复遍历（最多 15 轮化简/识别），很深的输入会较慢。

## 参考文献与许可

- A. Odrzywołek, *All elementary functions from a single binary operator*, arXiv:2603.21852 (2026). <https://arxiv.org/abs/2603.21852>
- 上文引用的最短形式深度来自该论文的 Table 2–4；论文附带 Supplementary Information 与作者自己的 Mathematica / Rust 验证工具包。
- 许可：MIT，见 [LICENSE](LICENSE)。
