# AWorld LaTeX Template

AWorld 团队论文项目的通用 LaTeX 学术论文模板，基于 InclusionAI 的模版改编。

## 快速开始

### 1. 基本信息配置

编辑 `main.tex` 文件中的以下部分：

```latex
% 论文标题
\title{Your Paper Title Here}

% 作者信息
\author{
  Author One$^{1,\ast}$, Author Two$^{1,2,\dagger}$, Author Three$^{1}$
  % 添加更多作者...
}

% 机构信息
\affiliation{$^1$Your Institution\quad}
\affiliation{$^2$Second Institution\quad}
```

### 2. 编写论文内容

按照以下顺序编辑各个章节文件：

- `section/0_abstract.tex` - 摘要
- `section/1_introduction.tex` - 引言
- `section/2_related_work.tex` - 相关工作
- `section/3_methodology.tex` - 方法论
- `section/4_experiment.tex` - 实验
- `section/5_conclusion.tex` - 结论

### 3. 管理参考文献

在 `references.bib` 文件中添加您的参考文献，使用标准的 BibTeX 格式。

## 重要使用说明

### 引用格式

模板配置了智能引用系统，请使用以下格式：

- **文献引用**：
  - `\citep{ref}` - 产生括号引用 `(Author, Year)` 格式
  - `\citet{ref}` - 产生文本引用 `Author (Year)` 格式

**使用规则**：
- **`\citep{}`**：如果把引用部分去掉，句子语法仍然完整，则使用 `\citep`
- **`\citet{}`**：引用本身是句子的一部分，去掉后句子意思不完整，则使用 `\citet`

**示例**：
```latex
% 使用 \citep{} 的情况（引用不是句子成分）
The sky is blue \citep{smith2023}.
Several works \citep{smith2023,jones2023} have shown that the sky is blue.
It is well known \citep{smith2023} that the sky is blue.

% 使用 \citet{} 的情况（引用是句子成分）
\citet{smith2023} show that the sky is blue.
In \citet{smith2023} it is shown that the sky is blue.
The sky is blue, as shown by \citet{smith2023}.
```

- **交叉引用**：
  - `\cref{label}` - 智能交叉引用，自动识别类型产生 "Figure 1", "Table 2", "Section 3" 等
  - **不要使用** `Figure~\ref{fig:label}` 或 `Table~\ref{tab:label}`

### 图片和表格

- 将图片文件放在 `figure/` 目录下
- 使用 `\cref{fig:label}` 引用图片
- 使用 `\cref{table:label}` 引用表格

示例：
```latex
\begin{figure}[!t]
  \centering
  \includegraphics[width=\textwidth]{figure/your_figure.png}
  \caption{Your figure caption}
  \label{fig:your_figure}
\end{figure}

如\cref{fig:your_figure}所示...
```

### 自定义命令

模板提供了一些有用的自定义命令，定义在 `config/preamble.tex` 中：

- `\first{text}` - 第一种颜色高亮
- `\second{text}` - 第二种颜色高亮
- `\yoursystem` - 系统名称命令（可自定义）

### AWorld 主题色

模板内置了 AWorld 团队推荐的三个主题色：

- **aworld_blue** (`#4e81ff`) - 蓝色主题
- **aworld_cyan** (`#41d7fa`) - 青色主题  
- **aworld_teal** (`#5fede4`) - 青绿色主题

这些颜色已应用于超链接样式中，您也可以在自定义设计中使用这些颜色。

## 文件结构

```
template/
├── main.tex                 # 主文件
├── config/                  # 配置文件
│   ├── antgroup.cls         # 文档类
│   ├── antgroup.sty         # 样式包
│   ├── preamble.tex         # 前言配置
│   └── math_commands.tex    # 数学命令
├── section/                 # 论文章节
│   ├── 0_abstract.tex       # 摘要
│   ├── 1_introduction.tex   # 引言
│   ├── 2_related_work.tex   # 相关工作
│   ├── 3_methodology.tex    # 方法论
│   ├── 4_experiment.tex     # 实验
│   └── 5_conclusion.tex     # 结论
├── figure/                  # 图片目录
├── logo/                    # Logo 文件
└── references.bib           # 参考文献
```

## 注意事项

1. 所有 TODO 注释为中文，但实际编译内容应使用英文
2. 模板保留了一些示例图片作为占位符
3. 根据需要删除或修改 `config/preamble.tex` 中的自定义设置