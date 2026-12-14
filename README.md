# NJAU-Tex-Thesis

**[预览排版样例（PDF，5 页）](sample.pdf)** · [查看样例源码](tests/sample.tex)

南京农业大学本科生毕业论文 LaTeX 模板（理工科版）。基于原项目重启维护，支持模块化排版、独立编译与保存自动预览。让排版更简单，把时间留给思考与创作。

可以从 [main.tex](main.tex) 开始写整篇论文，也可以先[改个封面](tests/cover.tex)、[试写一章](tests/chapter.tex)。在 VS Code 里改完保存，就能单独预览正在写的部分。

## 为什么重启这个项目

这个项目继承自 [Qsion/NJAU_Thesis](https://github.com/Qsion/NJAU_Thesis)。感谢学长当年把模板开源，让我有机会接着做下去。

如今有了 AI 帮忙，读懂一长串 LaTeX 报错、动手改一处排版，都比以前容易了不少。我想，今后用 LaTeX 写论文、做课程报告，甚至交一份晚课作业，都会越来越常见。

所以我又把这个项目捡了起来。也多亏了这几年 AI 的进步，我终于能把自己对模板的一些想法做出来了。比如，只想调一下封面上的两条横线时，改完按一下保存就能看到效果，不用等整篇论文编译完。

希望这份模板能帮大家少花点时间反复调格式，多留点时间琢磨选题、试试新思路。也期待在南农看到更多有想法的作业。

> 写于 2026 年。终于把模板改成了自己想用的样子，一抬头已经大四了，没几次机会用它交晚课作业了（悲）。

祝南农越来越好！

## 快速开始

安装带中文支持的 TeX Live 或 MacTeX，以及 VS Code 的 LaTeX Workshop 扩展。用 VS Code 打开包含 `main.tex` 的整个文件夹，让项目里的 [编译配置](.vscode/settings.json) 生效。项目使用 `latexmk` 调用 XeLaTeX。

想看整套排版，可以修改并保存 [tests/sample.tex](tests/sample.tex)。生成的 `out/tests/sample.pdf` 包含封面、目录、中英文摘要、正文和参考文献。样例使用独立数据，不会改动正式论文。

## 只调一个部分

打开 [tests/cover.tex](tests/cover.tex)，修改题目并保存（macOS 按 `Cmd + S`，Windows 或 Linux 按 `Ctrl + S`）。第一次用 LaTeX Workshop 的 **View LaTeX PDF** 打开预览。之后每次修改并保存，已打开的预览就会刷新。

| 部分 | 修改示例 | 修改样式 | 保存后更新 |
| --- | --- | --- | --- |
| 封面 | [cover.tex](tests/cover.tex) | [cover.sty](template/cover.sty) | out/tests/cover.pdf |
| 摘要 | [abstract.tex](tests/abstract.tex) | [abstract.sty](template/abstract.sty) | out/tests/abstract.pdf |
| 正文、图表、公式 | [chapter.tex](tests/chapter.tex) | [chapter.sty](template/chapter.sty) | out/tests/chapter.pdf |
| 目录 | [toc.tex](tests/toc.tex) | [toc.sty](template/toc.sty) | out/tests/toc.pdf |
| 引用与文献 | [references.tex](tests/references.tex) | [references.sty](template/references.sty) | out/tests/references.pdf |

每个测试都自带示例数据，可以直接编译。测试内容不会进入论文。改动样式后，重新编译全文即可查看整合效果。

## 写论文

1. 在 [config.tex](config.tex) 填写中英文题目、作者和导师等信息，封面和摘要共用这些字段。
2. 编辑 [摘要](chapters/abstract.tex)、[第一章](chapters/chap01.tex)、[第二章](chapters/chap02.tex) 或 [参考文献](chapters/references.tex)。保存后仅更新 `out/chapters/` 下的同名 PDF。
3. 在 [main.tex](main.tex) 调整顺序。保存主文件、配置文件或 [公共样式](template/base.sty) 时更新 `out/main.pdf`。全文预览还可通过 **Build LaTeX project** 手动刷新。

单章预览的页码从 1 开始。跨章引用、文献编号和目录页码以全文为准。

新增章节时，复制 `chapters/chap02.tex` 为 `chapters/chap03.tex`，将单独预览的计数器改为 `\setcounter{chapter}{2}`，在主文件加入 `\subfile{chapters/chap03}`。全文按引入顺序自动编号。

图片放在 [pic/](pic/)，用 `\includegraphics[width=.6\linewidth]{文件名}` 引入。正文测试图来自 TeX Live 的 mwe 包。

## 字体

中文字体由 ctexbook 选择。封面优先使用方正姚体，缺失时使用仿宋。英文优先使用 Times New Roman，缺失时使用 TeX Gyre Termes。替代字体可能影响换行。
