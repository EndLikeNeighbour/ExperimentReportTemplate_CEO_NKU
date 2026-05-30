![电光院徽院名](./picture/电光院徽院名.png  "电光院名院徽")

# 南开大学实验报告模板（LaTeX）
> 南开大学课程实验报告 LaTeX 模板 
—— 告别 Word 排版的烦恼，专注于实验内容本身

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 简介

本项目提供了一个适用于南开大学课程实验报告的 **LaTeX 模板**，包含：

- 完整的封面页（校名 + 校徽 + 课程信息 + 个人信息）
- 自动目录生成
- 规范的页眉页脚（奇偶页不同页眉）
- 预设的中文排版格式（ctexart）
- 常用环境支持：图片（含子图并列）、表格（三线表、长表格）、公式、代码、列表
- 自动编号的图表与章节
- 附录支持

告别手调 Word 格式，一次编写、优雅排版。

---

## 效果预览

编译后效果见 [ExperimentReportTemplate_NKU.pdf](ExperimentReportTemplate_NKU.pdf)，大致结构如下：

```
┌─────────────────────────────────────┐
│         南开大学 校名 + 校徽          │  ← 封面页
│        课程名称 / 实验名称             │
│        姓名 / 学号 / 日期             │
├─────────────────────────────────────┤
│              目  录                   │
├─────────────────────────────────────┤
│  1. 实验目的                         │
│  2. 实验流程概述                      │
│    2.1 实验平台登录                   │
│    2.2 实验总体结构                   │
│    2.3 实验流程                      │
│    2.4 实验设备                      │
│  3. 感知层无线传感节点虚拟设计实验     │
│    3.1 无线传感节点组成               │
│    3.2 基于某通信方式的传感节点设计    │
│    3.3 其他无线传感节点自主设计        │
│  4. 结论                             │
│  附录 A. 附录示例：代码或数据          │
└─────────────────────────────────────┘
```

---

## 使用方法

### 依赖

- **LaTeX 发行版**：推荐 [TeX Live](https://tug.org/texlive/)（**完整安装**，约 6 GB），或 [MiKTeX](https://miktex.org/)
- **编辑器**（任选其一）：
  - [Visual Studio Code](https://code.visualstudio.com/) + [LaTeX Workshop 插件](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)
  - [Overleaf](https://www.overleaf.com/)（在线编辑器，无需本地安装）
  - [TeXstudio](https://www.texstudio.org/)

> **⚠️ 重要**：由于模板使用了中文支持（`ctexart`）、TikZ 绘图、`siunitx` 等宏包，请确保你的 LaTeX 发行版已完整安装，否则编译时会自动下载所需宏包。

### 快速开始

#### 1. 下载项目

```bash
git clone https://github.com/EndLikeNeighbour/ExperimentReportTemplate_CEO_NKU.git
# 或直接点击页面上的 "Code" → "Download ZIP"
```

#### 2. 目录结构

```
.
├── ExperienceReportTemplate_NKU.tex   # 主模板文件（你编辑这个）
├── ExperienceReportTemplate_NKU.pdf   # 编译后的示例 PDF
├── picture/                           # 存放图片的文件夹
│   ├── 校名南开.png                   # 校名图片（封面用）
│   ├── 校徽南开.png                   # 校徽图片（封面用）
│   ├── example.jpg                    # 示例图片
│   ├── example_a.jpg                  # 示例图片（子图）
│   └── example_b.png                  # 示例图片（子图）
└── README.md                          # 本文件
```

#### 3. 编译

**方式一：命令行编译**

```bash
# 进入项目目录
cd 南开大学实验报告模板

# 编译（需要编译两次以确保目录和引用正确）
xelatex ExperienceReportTemplate_NKU.tex
xelatex ExperienceReportTemplate_NKU.tex
```

> 模板使用 UTF-8 编码 + `xelatex` 引擎，**必须使用 `xelatex` 编译**，不支持 `pdflatex`。

**方式二：VS Code + LaTeX Workshop**

1. 用 VS Code 打开项目文件夹
2. 安装 LaTeX Workshop 插件
3. 打开 `.tex` 文件，点击右上角的 "▶" 按钮，或按 `Ctrl+Alt+B` 编译
4. 在 LaTeX Workshop 的 `settings.json` 中确保使用 `xelatex` 引擎：

```json
{
    "latex-workshop.latex.recipes": [
        {
            "name": "xelatex",
            "tools": ["xelatex"]
        }
    ],
    "latex-workshop.latex.tools": [
        {
            "name": "xelatex",
            "command": "xelatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOC%"
            ]
        }
    ]
}
```

**方式三：Overleaf 在线编译**

1. 将整个项目文件夹打包为 `.zip`
2. 打开 [Overleaf](https://www.overleaf.com/)，新建项目 → "Upload Project" → 上传 `.zip`
3. 左上角 "Menu" → Compiler 设置为 **XeLaTeX**
4. 点击 "Recompile"

---

## 自定义指南

### 修改封面信息

在 `ExperienceReportTemplate_NKU.tex` 中找到以下位置进行修改：

```latex
{\zihao{2}\heiti 数字电子技术实验}       % ← 改这里：课程名称
{\zihao{3}\heiti 智慧消防系统}            % ← 改这里：实验名称
```

```latex
实验名称： & 实验名称 \\                  % ← 改这里
姓\qquad 名： & 你的姓名 \\               % ← 改这里
学\qquad 号： & 你的学号 \\               % ← 改这里
实验日期： & 年 月 日 \\                  % ← 改这里
```

### 修改页眉

```latex
\fancyhead[C]{\zihao{5} 数字电子技术实验 实验报告}      % 奇数页页眉
\fancyhead[EC]{\zihao{5} 智慧消防物联网虚拟仿真实验}     % 偶数页页眉（如果使用 twoside 选项）
```

### 插入图片

```latex
% 单张图片
\begin{figure}[H]
    \centering
    \includegraphics[width=0.5\textwidth]{picture/你的图片.png}
    \caption{图片标题}
    \label{fig:your-label}
\end{figure}

% 并排两张图片
\begin{figure}[H]
    \centering
    \begin{subfigure}{0.48\textwidth}
        \centering
        \includegraphics[width=\textwidth]{picture/图片A.jpg}
        \caption{子图A}
    \end{subfigure}
    \hfill
    \begin{subfigure}{0.48\textwidth}
        \centering
        \includegraphics[width=\textwidth]{picture/图片B.png}
        \caption{子图B}
    \end{subfigure}
    \caption{总标题}
    \label{fig:your-label}
\end{figure}
```

### 插入表格

```latex
\begin{table}[H]
\centering
\caption{表格标题}
\label{tab:your-label}
\begin{tabularx}{\textwidth}{c c X c c}
\toprule
列1 & 列2 & 列3 & 列4 & 列5 \\
\midrule
数据1 & 数据2 & 数据3 & 数据4 & 数据5 \\
\bottomrule
\end{tabularx}
\end{table}
```

### 插入代码

```latex
\begin{verbatim}
// 你的代码
print("Hello, NKU!")
\end{verbatim}
```

---

## 模板特性一览

| 特性 | 说明 |
|------|------|
| 中文支持 | 基于 `ctexart`，完美支持中英文混排 |
| 封面页 | 含校名、校徽、课程名称、实验名称、个人信息 |
| 自动目录 | 取消注释 `\tableofcontents` 可禁用 |
| 奇偶页眉 | `twoside` 选项，奇偶页可设置不同页眉 |
| 图表编号 | 按章节自动编号，如「图 1-1」「表 2-1」 |
| 三线表 | 使用 `booktabs` 宏包，支持专业三线表 |
| 子图并列 | 使用 `subcaption` 宏包，支持多图并排 |
| 数学公式 | 加载 `amsmath`、`amssymb`，支持行内/行间公式 |
| 代码展示 | 使用 `verbatim` 环境展示代码 |
| 超链接 | 目录、引用可点击跳转（打印时不可见） |

---

## 常见问题

### Q1: 编译报错 "ctexart.cls not found"？

确保安装了完整的 TeX Live 发行版（而不是 Basic 版）。如果已安装，尝试更新宏包：

```bash
tlmgr update --all
```

### Q2: 图片无法显示？

- 检查图片路径是否正确（相对于 `.tex` 文件的路径）
- 图片文件名包含中文？建议改为英文文件名，或将 `.tex` 文件用 `xelatex` 编译
- 支持格式：`.pdf`、`.png`、`.jpg`、`.eps`

### Q3: 想要去掉目录？

在 `ExperienceReportTemplate_NKU.tex` 中找到下面这行，在前面加 `%` 注释掉：

```latex
% \tableofcontents  % ← 加 % 注释即可
```

### Q4: 页面边距不合适？

修改 `geometry` 设置：

```latex
\geometry{
    a4paper,
    left=2.6cm,      % 左边距
    right=2.6cm,     % 右边距
    top=2cm,         % 上边距
    bottom=2cm       % 下边距
}
```

---

## 许可证

本项目基于 [MIT License](LICENSE) 开源，你可以自由使用、修改和分享。

---

*如果有任何问题或建议，欢迎提交 [Issue](https://github.com/EndLikeNeighbour/ExperimentReportTemplate_CEO_NKU/issues) 或 Pull Request。*
