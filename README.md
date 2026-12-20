# LaTeX formulas in Markdown wiki

*Last updated: Dec 20, 2026*

## What is LaTeX?

LaTeX (pronounced “LAY-tek” or “LAH-tek”) is a system for typesetting documents, best known for producing clean mathematical notation. Donald Knuth created the underlying TeX engine in 1978, and Leslie Lamport built LaTeX on top of it in the 1980s to make it easier to use.

Instead of clicking buttons as in a word processor, you write plain text and describe what you want with commands that start with a backslash. The system then works out the layout. For example, typing `\frac{1}{2}` produces a stacked fraction, and `\sqrt{x}` produces a square root sign over x.

LaTeX is the standard way to write papers in mathematics, physics and computer science. Its math notation has also become the common language for writing formulas as plain text, used by Wikipedia, Stack Exchange, Jupyter notebooks and GitHub.

For Markdown you need very little of it: only the math commands, not full LaTeX documents. You also don’t need to install anything, because the site or app that displays your Markdown does the rendering.

## Overview

Markdown has no math syntax of its own; renderers add it by passing anything between math delimiters (usually `$...$` or `$$...$$`) to a JavaScript engine that typesets LaTeX math. You write only the math part of LaTeX — no `\documentclass`, no `\begin{document}`, no packages.

Two engines do almost all of this work:

| Engine | Used by | Notes |
| --- | --- | --- |
| MathJax | GitHub, Jupyter, Pandoc HTML, MkDocs (option), Docusaurus (option) | Broadest LaTeX coverage, accessibility extensions, slightly slower |
| KaTeX | GitLab, Obsidian, Notion, VS Code preview, many static-site plugins | Very fast; supports a large but smaller subset of LaTeX |

The practical rule: write standard `amsmath`-style math and it will render in both. Exotic packages (TikZ, `siunitx`, `physics`, custom `\newcommand` in a preamble) generally will not.

**How to use this wiki.** Delimiters and Platform support cover how math gets into a Markdown file and where it works. Core syntax through Text, fonts, accents and spacing teach the LaTeX math itself. Markdown pitfalls lists the traps specific to Markdown, Cookbook has copy-paste formulas, and the last section ends with a one-screen cheat sheet.

Convention used below: grey `text` blocks show what you type in the `.md` file, and the formula displayed after each one shows how it renders. From Core syntax onward, display examples are written as ```` ```math ```` blocks because that form is safe on GitHub; on other platforms you can wrap the same formula in `$$ ... $$`.

## Delimiters: inline vs display math

Inline math sits inside a sentence; display math gets its own centred line. Pick the delimiter your renderer supports (see Platform support).

| Style | Inline | Display | Where it works |
| --- | --- | --- | --- |
| Dollar signs | `$x^2$` | `$$x^2$$` | Almost everywhere: GitHub, GitLab, Obsidian, Jupyter, Pandoc, Typora, VS Code |
| Backtick-dollar | ``$`x^2`$`` | — | GitHub, GitLab; safest when the formula contains `_` or `*` |
| Fenced block | — | a ```` ```math ```` code fence | GitHub, GitLab, some MkDocs/Hugo setups |
| LaTeX brackets | `\(x^2\)` | `\[x^2\]` | Jupyter, Pandoc, MathJax-based sites; often needs `\\(` in Markdown |

Inline example as typed in the file:

```text
The area of a circle is $A = \pi r^2$, where $r$ is the radius.
```

Display example with `$$` (blank lines around it keep most parsers happy):

```text
The quadratic formula:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

The same display using a fenced block (GitHub/GitLab):

````text
```math
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
```
````

Renders as:

```math
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
```

**Spacing rules for `$`.** Most parsers follow Pandoc’s heuristic: the opening `$` must be followed by a non-space character, and the closing `$` must be preceded by a non-space character and not followed by a digit. So `$x$` works, `$ x $` often does not, and `$5 and $10` is not treated as math.

**Inside a `$$` block,** avoid blank lines — many parsers end the block at the first empty line.

## Platform support

Dollar-sign math is the closest thing to a standard; the table shows what each common tool accepts and what you may need to switch on.

| Platform | Engine | Inline | Display | Setup needed |
| --- | --- | --- | --- | --- |
| [GitHub](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions) (README, issues, PRs, wikis) | MathJax | `$...$`, ``$`...`$`` | `$$...$$`, ```` ```math ```` | None, but prefer ```` ```math ```` and ``$`...`$``: `$$` loses some backslashes (see Markdown pitfalls) |
| [GitLab](https://docs.gitlab.com/user/markdown/) | KaTeX | `$...$`, ``$`...`$`` | `$$...$$`, ```` ```math ```` | None (dollar syntax since 15.8) |
| Obsidian | MathJax | `$...$` | `$$...$$` | None |
| Jupyter / JupyterLab | MathJax | `$...$`, `\(...\)` | `$$...$$`, `\[...\]`, bare `\begin{align}` | None |
| VS Code Markdown preview | KaTeX | `$...$` | `$$...$$` | Built in; toggle `markdown.math.enabled` |
| Typora | MathJax | `$...$` | `$$...$$` | Turn on inline math in Preferences → Markdown |
| Pandoc | MathJax/KaTeX for HTML, real LaTeX for PDF | `$...$` | `$$...$$` | `--mathjax` or `--katex` for HTML output |
| MkDocs (Material) | MathJax or KaTeX | `$...$`, `\(...\)` | `$$...$$`, `\[...\]` | `pymdownx.arithmatex` + engine script |
| Hugo | MathJax or KaTeX | `\(...\)` or `$...$` | `\[...\]` or `$$...$$` | Goldmark passthrough extension + engine script |
| Docusaurus | KaTeX | `$...$` | `$$...$$` | `remark-math` + `rehype-katex` plugins |
| Jekyll / GitHub Pages (kramdown) | MathJax | `$$...$$` (inline too) | `$$...$$` on its own line | Add the MathJax script to the layout |

**Portability tip.** If a file must render in several places, stick to `$...$` and `$$...$$` on their own lines, and only use commands KaTeX supports — that combination works on every row above except plain kramdown.

**GitHub exception.** On GitHub, put any display formula that contains `\\`, `\,`, `\;`, `\!` or `\{ \}` in a ```` ```math ```` block, and inline ones in ``$`...`$``. Inside `$$` GitHub strips those backslashes (see Markdown pitfalls).

## Core syntax

Curly braces `{}` group anything longer than one character; forgetting them is the most common LaTeX mistake.

| What | You type | Notes |
| --- | --- | --- |
| Superscript | `x^2`, `e^{i\pi}` | Without braces only the first character is raised: `e^ix` gives eⁱx |
| Subscript | `a_n`, `x_{i,j}` | Same brace rule |
| Both | `x_i^2` or `x^2_i` | Order does not matter |
| Fraction | `\frac{a}{b}` | `\dfrac` forces full size inline; `\tfrac` forces small |
| Square root | `\sqrt{x}` |  |
| n-th root | `\sqrt[3]{x}` | Index goes in square brackets |
| Multiplication | `a \cdot b`, `a \times b` | A plain `*` renders as an asterisk |
| Division | `a \div b` or `a / b` |  |
| Plus/minus | `\pm`, `\mp` |  |
| Grouping | `{...}` | Invisible; only groups |
| Literal braces | `\{ \}` | Needed for set notation |
| Comment | `% note` | Rest of line ignored (not in all renderers) |

Example combining these:

````text
```math
f(x) = \frac{x^{n+1} - 1}{\sqrt[3]{x_0^2 + 1}}
```
````

```math
f(x) = \frac{x^{n+1} - 1}{\sqrt[3]{x_0^2 + 1}}
```

Nested exponents need nested braces: `2^{2^{n}}`. A double superscript such as `x^2^3` is an error.

## Greek letters and symbols

Lowercase Greek is `\` plus the name; capitalise the first letter for uppercase. Uppercase letters that look Latin (A, B, E…) have no command — just type the Latin letter.

### Greek letters

| Letter | Command | Letter | Command | Letter | Command |
| --- | --- | --- | --- | --- | --- |
| α | `\alpha` | ι | `\iota` | σ / Σ | `\sigma`, `\Sigma` |
| β | `\beta` | κ | `\kappa` | τ | `\tau` |
| γ / Γ | `\gamma`, `\Gamma` | λ / Λ | `\lambda`, `\Lambda` | υ / Υ | `\upsilon`, `\Upsilon` |
| δ / Δ | `\delta`, `\Delta` | μ | `\mu` | ϕ / Φ | `\phi`, `\Phi` |
| ϵ | `\epsilon` | ν | `\nu` | χ | `\chi` |
| ζ | `\zeta` | ξ / Ξ | `\xi`, `\Xi` | ψ / Ψ | `\psi`, `\Psi` |
| η | `\eta` | π / Π | `\pi`, `\Pi` | ω / Ω | `\omega`, `\Omega` |
| θ / Θ | `\theta`, `\Theta` | ρ | `\rho` |  |  |

Variant forms: `\varepsilon` (ε), `\vartheta` (ϑ), `\varphi` (φ), `\varrho`, `\varsigma`.

### Relations

| Symbol | Command | Symbol | Command |
| --- | --- | --- | --- |
| ≠ | `\neq` | ≈ | `\approx` |
| ≤ | `\leq` | ≡ | `\equiv` |
| ≥ | `\geq` | ∼ | `\sim` |
| ≪ / ≫ | `\ll`, `\gg` | ∝ | `\propto` |
| ≅ | `\cong` | ≜ | `\triangleq` |

### Sets and logic

| Symbol | Command | Symbol | Command |
| --- | --- | --- | --- |
| ∈ / ∉ | `\in`, `\notin` | ∀ | `\forall` |
| ⊂ / ⊆ | `\subset`, `\subseteq` | ∃ | `\exists` |
| ∪ / ∩ | `\cup`, `\cap` | ¬ | `\neg` |
| ∅ | `\emptyset` | ∧ / ∨ | `\land`, `\lor` |
| ℕ ℤ ℚ ℝ ℂ | `\mathbb{N}` … `\mathbb{C}` | ⇒ / ⇔ | `\implies`, `\iff` |

### Arrows and miscellaneous

| Symbol | Command | Symbol | Command |
| --- | --- | --- | --- |
| → | `\to` or `\rightarrow` | ∞ | `\infty` |
| ← | `\leftarrow` | ∂ | `\partial` |
| ↦ | `\mapsto` | ∇ | `\nabla` |
| ⇒ | `\Rightarrow` | ° | `^\circ` |
| ↔ | `\leftrightarrow` | … / ⋯ | `\ldots`, `\cdots` |
| ⟶ | `\longrightarrow` | ⋮ / ⋱ | `\vdots`, `\ddots` |

Negate most relations by prefixing `\not`, e.g. `\not\equiv`.

## Big operators: sums, products, integrals, limits

Limits attach with `_` (below) and `^` (above). In display math they sit above and below the symbol; inline they shift to the side to save line height.

| What | You type |
| --- | --- |
| Sum | `\sum_{i=1}^{n} a_i` |
| Product | `\prod_{k=1}^{n} k` |
| Integral | `\int_{a}^{b} f(x)\,dx` |
| Double / triple integral | `\iint`, `\iiint` |
| Contour integral | `\oint_C` |
| Limit | `\lim_{x \to 0} \frac{\sin x}{x}` |
| Sup / inf / max / min | `\sup_{x}`, `\inf`, `\max_{i}`, `\min` |
| Union / intersection over a family | `\bigcup_{i}`, `\bigcap_{i}` |
| Derivative | `\frac{dy}{dx}`, `f'(x)`, `\dot{x}` |
| Partial derivative | `\frac{\partial f}{\partial x}` |

````text
```math
\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}
\qquad
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
```
````

```math
\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}
\qquad
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
```

**Tips**

- Put `\,` before `dx` for the conventional thin space.
- Force display-style limits inline with `\sum\limits_{i=1}^n`, or the whole inline formula with `\displaystyle`.
- Multi-line limits: `\sum_{\substack{0 \le i \le m \\ 0 < j < n}}`.
- Function names in upright type: `\sin`, `\cos`, `\tan`, `\log`, `\ln`, `\exp`, `\det`. For your own, use `\mathrm{argmax}`. Avoid `\operatorname{...}` if the file will be read on GitHub: GitHub blocks that command and shows an error instead of the formula.

## Brackets and auto-sized delimiters

Plain brackets stay one line tall; wrap them in `\left` … `\right` to make them grow with their contents.

| Bracket | You type | Notes |
| --- | --- | --- |
| ( ) \[ \] | `( )`, `[ ]` | Typed directly |
| { } | `\{ \}` | Must be escaped |
| ⟨ ⟩ | `\langle \rangle` | Inner products, bra-ket |
| \| x \| | `\lvert x \rvert` | Absolute value (a bare pipe also works outside tables) |
| ‖ x ‖ | `\lVert x \rVert` | Norm |
| ⌊ x ⌋, ⌈ x ⌉ | `\lfloor x \rfloor`, `\lceil x \rceil` | Floor, ceiling |

````text
```math
\left( \frac{a}{b} \right)^2 \quad \text{vs} \quad (\frac{a}{b})^2
```
````

```math
\left( \frac{a}{b} \right)^2 \quad \text{vs} \quad (\frac{a}{b})^2
```

**One-sided delimiters.** `\left` and `\right` must always pair up; use a dot for the invisible side: `\left. \frac{df}{dx} \right|_{x=0}`.

**Manual sizes.** `\bigl(`, `\Bigl(`, `\biggl(`, `\Biggl(` (with matching `\bigr)` …) give fixed, predictable sizes and often look better than `\left`/`\right` in sums.

**Markdown warning.** A `|` inside a Markdown table cell ends the cell. Inside tables use `\vert` / `\lvert` / `\rvert` instead of a literal bar, or escape it as `\|`.

## Matrices, arrays and cases

Inside these environments `&` separates columns and `\\` ends a row. The environment name sets the brackets.

| Environment | Brackets |
| --- | --- |
| `matrix` | none |
| `pmatrix` | ( ) |
| `bmatrix` | \[ \] |
| `Bmatrix` | { } |
| `vmatrix` | \| \| (determinant) |
| `Vmatrix` | ‖ ‖ |

````text
```math
A = \begin{bmatrix}
  a_{11} & a_{12} & \cdots & a_{1n} \\
  a_{21} & a_{22} & \cdots & a_{2n} \\
  \vdots & \vdots & \ddots & \vdots \\
  a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}
```
````

```math
A = \begin{bmatrix}
  a_{11} & a_{12} & \cdots & a_{1n} \\
  a_{21} & a_{22} & \cdots & a_{2n} \\
  \vdots & \vdots & \ddots & \vdots \\
  a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}
```

**Small inline matrix:** `\left(\begin{smallmatrix} a & b \\ c & d \end{smallmatrix}\right)`.

**Custom column alignment** uses `array` with `l`, `c`, `r` and `|` for vertical rules:

````text
```math
\left[\begin{array}{cc|c}
  1 & 2 & 3 \\
  4 & 5 & 6
\end{array}\right]
```
````

### Piecewise functions

````text
```math
|x| = \begin{cases}
  x  & \text{if } x \ge 0, \\
  -x & \text{if } x < 0.
\end{cases}
```
````

```math
|x| = \begin{cases}
  x  & \text{if } x \ge 0, \\
  -x & \text{if } x < 0.
\end{cases}
```

**Markdown warning.** Some parsers turn `\\` into a single `\` before the math engine sees it, collapsing every row onto one line. If that happens, write `\\\\` or use the renderer’s protected syntax (``$`...`$`` or ```` ```math ````).

## Multi-line equations, alignment and numbering

Use `aligned` inside `$$` for derivations: `&` marks the alignment point (usually just before `=`) and `\\` breaks the line.

````text
```math
\begin{aligned}
(a+b)^2 &= (a+b)(a+b) \\
        &= a^2 + ab + ba + b^2 \\
        &= a^2 + 2ab + b^2
\end{aligned}
```
````

```math
\begin{aligned}
(a+b)^2 &= (a+b)(a+b) \\
        &= a^2 + ab + ba + b^2 \\
        &= a^2 + 2ab + b^2
\end{aligned}
```

| Environment | Use it for | Inside `$$`? |
| --- | --- | --- |
| `aligned` | Aligned lines, one block | Yes — the portable choice |
| `gathered` | Centred lines, no alignment | Yes |
| `split` | One long equation broken over lines | Inside `equation` |
| `align` / `align*` | Aligned lines with / without numbers | Usually standalone, without `$$` (Jupyter, MathJax pages); KaTeX needs it inside `$$` |
| `equation` | Single numbered equation | Standalone |

### Equation numbers

- `\tag{1}` adds a manual label to any display equation and works in both MathJax and KaTeX: `$$ E = mc^2 \tag{1} $$`.
- Automatic numbering (`equation`, `align`) plus `\label{eq:x}` / `\eqref{eq:x}` needs a MathJax configuration with `tags: 'ams'`; GitHub and most hosted renderers do not number automatically.
- In Pandoc, the `pandoc-crossref` filter gives real cross-references: `$$ ... $$ {#eq:energy}` then `@eq:energy`.

### Long lines

There is no automatic line breaking in display math. Break long expressions yourself with `aligned` and indent continuation lines with `&\quad`.

## Text, fonts, accents and spacing

Math mode ignores spaces you type and sets letters in italic; these commands override both.

### Text inside math

| What | You type |
| --- | --- |
| Words | `\text{if } x > 0` (spaces inside the braces are kept) |
| Upright (roman) letters | `\mathrm{d}x`, `\mathrm{kg}` |
| Bold | `\mathbf{v}` (upright), `\boldsymbol{\alpha}` (bold Greek/italic) |
| Blackboard bold | `\mathbb{R}` |
| Calligraphic | `\mathcal{L}` |
| Fraktur | `\mathfrak{g}` |
| Typewriter | `\mathtt{x}` |
| Colour | `\color{red}{x}` or `\textcolor{blue}{y}` (GitHub sanitises some colour use) |

### Accents and decorations

| Look | You type | Look | You type |
| --- | --- | --- | --- |
| x̂ | `\hat{x}` | x̄ | `\bar{x}` |
| x̃ | `\tilde{x}` | arrow over x | `\vec{x}` |
| ẋ / ẍ | `\dot{x}`, `\ddot{x}` | wide hat | `\widehat{xy}` |
| overline | `\overline{AB}` | underline | `\underline{x}` |
| brace over | `\overbrace{a+b}^{n}` | brace under | `\underbrace{a+b}_{n}` |

### Spacing

| Command | Width | Typical use |
| --- | --- | --- |
| `\,` | thin (3/18 em) | before `dx`, between number and unit |
| `\:` | medium (4/18 em) |  |
| `\;` | thick (5/18 em) |  |
| ` \  ` (backslash space) | normal space |  |
| `\quad` | 1 em | separating equations |
| `\qquad` | 2 em |  |
| `\!` | negative thin | tightening `\int\!\!\int` |

Example: the thin space `\,` adds a small gap before `dx` in an integral and between a number and its unit. The last pair shows the same mass with and without it.

````text
```math
\int_0^1 x^2\,dx = \frac{1}{3} \qquad m = 5\,\mathrm{kg} \quad \text{vs.} \quad m = 5\mathrm{kg}
```
````

```math
\int_0^1 x^2\,dx = \frac{1}{3} \qquad m = 5\,\mathrm{kg} \quad \text{vs.} \quad m = 5\mathrm{kg}
```

## Markdown pitfalls

Most broken formulas in Markdown are not LaTeX errors: the Markdown parser runs first and rewrites characters before the math engine sees them. Obsidian, Jupyter and VS Code protect math from this. GitHub protects only ```` ```math ```` blocks and ``$`...`$``: inside `$...$` and `$$...$$` it still applies Markdown's backslash escapes. Plain Markdown plus a MathJax script (kramdown, older Hugo, some blogs) protects nothing.

| Symptom | Cause | Fix |
| --- | --- | --- |
| Parts of the formula turn italic, subscripts vanish | `_` pairs read as emphasis, e.g. `$a_1 + b_1$` | Use ``$`...`$`` or ```` ```math ````; or escape each underscore as `\_` |
| `*` disappears, text goes bold/italic | `*` pairs read as emphasis | Use `\ast` or `\cdot` / `\times`, or escape `\*` |
| `\{ \}` render as plain `{ }`, sets lose braces | Markdown consumed the backslash | Write `\\{ \\}` or use `\lbrace \rbrace` |
| Matrix rows collapse onto one line | `\\` became `\` | Write `\\\\`, or use a protected math syntax |
| `a<b` vanishes or breaks the page | `<b` read as an HTML tag | Put spaces around it (`a < b`) or use `\lt`, `\gt` |
| Table breaks apart | A vertical bar (pipe) inside a Markdown table cell ends the cell | Use `\vert`, `\lvert` / `\rvert` or `\mid` |
| Display block shows as a code block | Indented by 4+ spaces | Start `$$` at column 0 |
| A line inside `$$` becomes a list or heading | Line begins with `-`, `+` or `#` | Move the symbol off the line start or put the whole formula on one line |
| Formula shows as raw code | Wrapped in single backticks `` `$x$` `` | Remove the backticks (GitHub/GitLab: use ``$`x`$`` instead) |
| On GitHub: thin spaces show as commas, braces vanish, matrix rows merge | GitHub removes the backslash from `\,` `\;` `\!` `\{` `\}` and turns a mid-line `\\` into `\` inside `$$...$$` and `$...$` | Use a ```` ```math ```` block for display formulas and ``$`...`$`` for inline ones |

### Dollar signs that are money

On GitHub, escape a literal dollar inside math as `\$` — for example ``$`\sqrt{\$4}`$``. Outside math but on the same line as a formula, wrap it as `<span>$</span>` so it is not taken as a delimiter. Elsewhere, `\$` in plain text is the usual escape:

```text
The ticket costs \$12, and the tax rate is $t = 0.08$.
```

A lone `$` followed by a digit (`$12`) is not treated as math by Pandoc-style parsers, but escaping is safer when a line also contains real math.

## Cookbook

Each entry shows what to type, followed by how it renders. The source is written as a ```` ```math ```` block, the form that works reliably on GitHub and GitLab; on other platforms (Obsidian, Jupyter, VS Code, Pandoc) wrap the same formula in `$$ ... $$` instead. Every formula uses only commands supported by both MathJax and KaTeX.

### Algebra

**Quadratic formula**

````text
```math
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
```
````

```math
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
```

**Binomial theorem**

````text
```math
(x+y)^n = \sum_{k=0}^{n} \binom{n}{k} x^{n-k} y^k
```
````

```math
(x+y)^n = \sum_{k=0}^{n} \binom{n}{k} x^{n-k} y^k
```

**Logarithm of a product**

````text
```math
\log_b(xy) = \log_b x + \log_b y
```
````

```math
\log_b(xy) = \log_b x + \log_b y
```

### Calculus

**Definition of the derivative**

````text
```math
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
```
````

```math
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
```

**Fundamental theorem of calculus**

````text
```math
\int_a^b f'(x)\,dx = f(b) - f(a)
```
````

```math
\int_a^b f'(x)\,dx = f(b) - f(a)
```

**Taylor series for eˣ**

````text
```math
e^x = \sum_{n=0}^{\infty} \frac{x^n}{n!}
```
````

```math
e^x = \sum_{n=0}^{\infty} \frac{x^n}{n!}
```

### Linear algebra

**Eigenvalue equation**

````text
```math
A\mathbf{x} = \lambda \mathbf{x}
```
````

```math
A\mathbf{x} = \lambda \mathbf{x}
```

**2×2 determinant**

````text
```math
\det\begin{pmatrix} a & b \\ c & d \end{pmatrix} = ad - bc
```
````

```math
\det\begin{pmatrix} a & b \\ c & d \end{pmatrix} = ad - bc
```

**Euclidean norm**

````text
```math
\lVert \mathbf{v} \rVert = \sqrt{\sum_{i=1}^{n} v_i^2}
```
````

```math
\lVert \mathbf{v} \rVert = \sqrt{\sum_{i=1}^{n} v_i^2}
```

### Probability and statistics

**Bayes’ theorem**

````text
```math
P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)}
```
````

```math
P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)}
```

**Normal distribution**

````text
```math
f(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\left( -\frac{(x-\mu)^2}{2\sigma^2} \right)
```
````

```math
f(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\left( -\frac{(x-\mu)^2}{2\sigma^2} \right)
```

**Expectation and variance**

````text
```math
\mathbb{E}[X] = \sum_{i} x_i\, p(x_i), \qquad \mathrm{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2
```
````

```math
\mathbb{E}[X] = \sum_{i} x_i\, p(x_i), \qquad \mathrm{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2
```

### Machine learning

**Sigmoid**

````text
```math
\sigma(z) = \frac{1}{1 + e^{-z}}
```
````

```math
\sigma(z) = \frac{1}{1 + e^{-z}}
```

**Softmax**

````text
```math
\mathrm{softmax}(\mathbf{z})_i = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}
```
````

```math
\mathrm{softmax}(\mathbf{z})_i = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}
```

**Mean squared error**

````text
```math
\mathcal{L}_{\text{MSE}} = \frac{1}{n} \sum_{i=1}^{n} \left( y_i - \hat{y}_i \right)^2
```
````

```math
\mathcal{L}_{\text{MSE}} = \frac{1}{n} \sum_{i=1}^{n} \left( y_i - \hat{y}_i \right)^2
```

**Gradient descent update**

````text
```math
\theta \leftarrow \theta - \eta \, \nabla_\theta \mathcal{L}(\theta)
```
````

```math
\theta \leftarrow \theta - \eta \, \nabla_\theta \mathcal{L}(\theta)
```

**Scaled dot-product attention**

````text
```math
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\left( \frac{QK^\top}{\sqrt{d_k}} \right) V
```
````

```math
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\left( \frac{QK^\top}{\sqrt{d_k}} \right) V
```

### Physics

**Mass–energy equivalence**

````text
```math
E = mc^2
```
````

```math
E = mc^2
```

**Gauss’s law**

````text
```math
\nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0}
```
````

```math
\nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0}
```

**Schrödinger equation**

````text
```math
i\hbar \frac{\partial}{\partial t} \Psi(\mathbf{r}, t) = \hat{H} \Psi(\mathbf{r}, t)
```
````

```math
i\hbar \frac{\partial}{\partial t} \Psi(\mathbf{r}, t) = \hat{H} \Psi(\mathbf{r}, t)
```

### Finance

**Compound interest**

````text
```math
FV = PV \left( 1 + \frac{r}{n} \right)^{nt}
```
````

```math
FV = PV \left( 1 + \frac{r}{n} \right)^{nt}
```

**Net present value**

````text
```math
NPV = \sum_{t=0}^{T} \frac{C_t}{(1+r)^t}
```
````

```math
NPV = \sum_{t=0}^{T} \frac{C_t}{(1+r)^t}
```

## Troubleshooting and cheat sheet

### When a formula will not render

1. Check the renderer supports math at all and which delimiters it accepts (Platform support).
2. Look for red error text: MathJax shows the bad command in red; KaTeX shows a red message naming the unsupported command.
3. Count braces — every `{` needs a `}`, every `\left` a `\right`, every `\begin{x}` an `\end{x}`.
4. Test the bare formula in a live editor such as the [KaTeX demo](https://katex.org/) or [MathJax demo](https://www.mathjax.org/#demo). If it works there, the Markdown parser is the problem (Markdown pitfalls).
5. Switch to the protected syntax (``$`...`$`` or ```` ```math ````) where available.
6. Check the command exists in your engine: the [KaTeX supported functions list](https://katex.org/docs/supported.html) is the strictest common baseline.

### Reusable macros

Define a shortcut once and reuse it. This works in Jupyter, Obsidian and MathJax-based sites, but not on GitHub: GitHub does not process `\newcommand`, so the definitions and every formula that uses them show as errors or raw text.

```text
$$
\newcommand{\R}{\mathbb{R}}
\newcommand{\norm}[1]{\left\lVert #1 \right\rVert}
$$

For all $x \in \R^n$, $\norm{x} \ge 0$.
```

Jupyter and Obsidian keep macros for the whole page. On GitHub, write the full command each time instead.

### One-screen cheat sheet

| Need | Type |
| --- | --- |
| Inline / display | `$...$` / `$$...$$` |
| Power / index | `x^{2}` / `x_{i}` |
| Fraction / root | `\frac{a}{b}` / `\sqrt[n]{x}` |
| Sum / integral / limit | `\sum_{i=1}^{n}` / `\int_a^b` / `\lim_{x\to\infty}` |
| Greek | `\alpha \beta \Gamma \Delta \pi \sigma \omega` |
| Relations | `\le \ge \ne \approx \equiv \sim` |
| Sets | `\in \subseteq \cup \cap \emptyset \mathbb{R}` |
| Arrows | `\to \Rightarrow \iff \mapsto` |
| Growing brackets | `\left( ... \right)` |
| Matrix | `\begin{pmatrix} a & b \\ c & d \end{pmatrix}` |
| Cases | `\begin{cases} ... & \text{if } ... \end{cases}` |
| Aligned lines | `\begin{aligned} a &= b \\ &= c \end{aligned}` |
| Words | `\text{...}` |
| Bold vector / hat / bar | `\mathbf{v}` / `\hat{y}` / `\bar{x}` |
| Spaces | `\, \; \quad \qquad` |
| Equation number | `\tag{1}` |
| Literal dollar | `\$` |

### Further reading

- [GitHub: Writing mathematical expressions](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions)
- [GitLab Flavored Markdown: Math](https://docs.gitlab.com/user/markdown/)
- [KaTeX supported functions](https://katex.org/docs/supported.html)
- [Wikibooks: LaTeX/Mathematics](https://en.wikibooks.org/wiki/LaTeX/Mathematics)
- [Pandoc manual: Math](https://pandoc.org/MANUAL.html#math)
