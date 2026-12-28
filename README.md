# Probability Theory

概率论学习笔记的 LaTeX 项目框架。

## 项目结构

- `Probability_Theory_notes.tex`：主文档；
- `Probability_Theory_preamble.tex`：页面样式、数学宏包和定理类环境；
- `chapters/`：各章源文件目录；
- `Probability_Theory_notes.pdf`：编译后的笔记。

使用 XeLaTeX 构建：

```bash
latexmk -xelatex Probability_Theory_notes.tex
```

## 定理类环境

蓝色版沿用普通环境名，例如：

```latex
\begin{theorem}[标题]
  % 内容
\end{theorem}
```

橙色/橙红色版在环境名后添加 `orange`，例如：

```latex
\begin{theoremorange}[标题]
  % 内容
\end{theoremorange}
```

可用环境包括 `theorem`、`proposition`、`lemma`、`corollary`、
`definition`、`example`、`exercise`、`problem`、`axiom` 和
`conjecture`，每种环境都有对应的 `orange` 版本。两套颜色共享同一个
计数器，可交替使用并保持统一连续编号。
