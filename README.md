# NJAU-Tex-Thesis

**[预览论文模板（PDF）](sample.pdf)** · [查看主文件](main.tex)

南京农业大学本科生毕业论文 LaTeX 模板（自然科学版）。排版参考《本科生毕业论文参考模板（自然科学）》，提交前请核对所在学院当年的要求。

可以从 [main.tex](main.tex) 开始写整篇论文，也可以先[改个封面](tests/cover.tex)、[试写一章](tests/chapter.tex)。在 VS Code 里改完保存，就能单独预览正在写的部分。

## 为什么重启这个项目

这个项目继承自 [Qsion/NJAU_Thesis](https://github.com/Qsion/NJAU_Thesis)。感谢学长当年把模板开源，让我有机会接着做下去。

如今有了 AI 帮忙，读懂一长串 LaTeX 报错、动手改一处排版，都比以前容易了不少。我想，今后用 LaTeX 写论文、做课程报告，甚至交一份晚课作业，都会越来越常见。

所以我又把这个项目捡了起来。也多亏了这几年 AI 的进步，我终于能把自己对模板的一些想法做出来了。比如，只想调一下封面上的两条横线时，改完按一下保存就能看到效果，不用等整篇论文编译完。

希望这份模板能帮大家少花点时间反复调格式，多留点时间琢磨选题、试试新思路。也期待在南农看到更多有想法的作业。

> 写于 2026 年。终于把模板改成了自己想用的样子，一抬头已经大四了，没几次机会用它交晚课作业了（悲）。

祝南农越来越好！

## 快速开始

1. 安装带中文支持的 TeX Live 或 MacTeX，以及 VS Code 的 LaTeX Workshop 扩展。
2. 在 VS Code 里选择 **打开文件夹**，打开包含 `main.tex` 和 [`.vscode/settings.json`](.vscode/settings.json) 的项目根目录。复制项目时请保留隐藏目录 `.vscode`。
3. 在 [config.tex](config.tex) 替换中英文题目、姓名和导师等占位信息，保存后用 **View LaTeX PDF** 打开 `out/main.pdf`。仓库里的 [sample.pdf](sample.pdf) 就是发布时的全文编译结果。

## 只调一个部分

例如，打开 [tests/cover.tex](tests/cover.tex) 改一下题目，按 `Cmd + S` 或 `Ctrl + S` 就能单独编译封面。第一次用 **View LaTeX PDF** 打开预览，以后每次保存都会刷新。

| 部分 | 修改示例 | 修改样式 | 保存后更新 |
| --- | --- | --- | --- |
| 封面 | [cover.tex](tests/cover.tex) | [cover.sty](template/cover.sty) | `out/tests/cover.pdf` |
| 原创性与使用授权声明 | [declaration.tex](tests/declaration.tex) | [declaration.sty](template/declaration.sty) | `out/tests/declaration.pdf` |
| 目录 | [toc.tex](tests/toc.tex) | [toc.sty](template/toc.sty) | `out/tests/toc.pdf` |
| 中英文摘要 | [abstract.tex](tests/abstract.tex) | [abstract.sty](template/abstract.sty) | `out/tests/abstract.pdf` |
| 正文、图表、公式 | [chapter.tex](tests/chapter.tex) | [chapter.sty](template/chapter.sty) | `out/tests/chapter.pdf` |
| 引用与文献 | [references.tex](tests/references.tex) | [references.sty](template/references.sty) | `out/tests/references.pdf` |

每个测试都自带示例数据。测试内容不会进入论文，样式修改会在下次编译全文时生效。

## 写论文

直接编辑 [chapters/](chapters/) 中的文件。保存 [abstract.tex](chapters/abstract.tex) 只更新 `out/chapters/abstract.pdf`，保存 [chap01.tex](chapters/chap01.tex) 只更新 `out/chapters/chap01.pdf`。要看完整目录、连续页码或跨章引用，回到 [main.tex](main.tex) 保存或执行 **Build LaTeX project**。

- **封面和声明**不显示页码。声明页的签名和日期留空。目录从 i 开始，中英文摘要各自另起一页，从 I 连续编号。
- **摘要**的关键词写在 `cnabstract` 和 `enabstract` 环境的参数中。中文用全角分号分隔，英文用半角分号分隔。
- **正文**从第 1 页开始，页眉为“南京农业大学本科毕业论文（设计）”。用 `\chapter`、`\section`、`\subsection` 依次生成“第一章”“1”“1.1”。正文为小四号，行距 20 磅，段首缩进两字。
- **插图和表格**按章编号。在图或表中写 `\bicaption{中文标题}{English caption}` 可生成双语标题。图片放在 [pic/](pic/)，用 `\includegraphics[width=.6\linewidth]{文件名}` 引入。[图表示例](tests/chapter.tex) 使用 TeX Live 的 `mwe` 示例图。
- **文后部分**默认包含 [参考文献](chapters/references.tex) 和 [致谢](chapters/acknowledgements.tex)。需要 [附录](chapters/appendix.tex) 或 [学术成果目录](chapters/achievements.tex) 时，取消主文件中对应行的注释即可。

新增一章时，复制 [chap02.tex](chapters/chap02.tex) 为 `chap03.tex`，在主文件的“结论与展望”前加入 `\subfile{chapters/chap03}`。全文按引入顺序自动编号。为了让单章预览的章号也一致，将新文件里的计数器改为 `\setcounter{chapter}{2}`，并把 [conclusion.tex](chapters/conclusion.tex) 里的计数器改为 3。

## 保存时找不到 chapters/abstract

如果日志出现 `Could not find file 'chapters/abstract'`，检查日志里的 `cwd`。当工作目录已经是 `chapters` 时，再传入 `chapters/abstract` 就会多找一层目录。

用 VS Code 重新打开项目根目录，确认 [项目配置](.vscode/settings.json) 已生效。项目从根目录启动 `latexmk`，传入完整路径 `%DOC_EXT%`，由 `-cd` 切换到源文件所在目录。若自己写编译配方，在源文件所在目录运行时可以直接传 `%DOCFILE_EXT%`。

也可以在项目根目录用终端单独编译摘要。

```sh
latexmk -cd -xelatex -synctex=1 -outdir="$PWD/out/chapters" chapters/abstract.tex
```

## 字体

中文字体由 `ctexbook` 选择。封面大标题优先使用华文中宋，缺失时使用宋体。英文优先使用 Times New Roman，缺失时使用 TeX Gyre Termes。替代字体可能影响字形和换行。
