# BJFUThesis

**注：当前仓库已按[2025 年版格式规范](<2.北京林业大学本科毕业论文（设计）撰写与印制规范（2025版）.pdf>) 调整模板结构与示例工程。2021 版规范仍保留在 `docs/` 中供对照。**

### Overleaf

非专业用户也可以直接点击下面的按钮创建自己的论文写作Overleaf项目。

[![Overleaf](https://img.shields.io/badge/overleaf-BJFUThesis-brightgreen.svg)](https://www.overleaf.com/latex/templates/bjfuthesis-beijing-forestry-university-thesis-latex-template/hqfjrfjxswgn)

## 欢迎使用BJFU-Thesis论文模板

此仓库旨在提供一个简单易用的北京林业大学本科毕业论文（设计）LaTeX 文档类（非官方）模板，用户可以参考或者直接基于此示例文档撰写报告。

LaTeX Thesis Template for Beijing Forestry University

<img src="./static/example.png" width="60%">

## 原仓库出处与致谢

当前仓库的模板基础来源于原始开源仓库 [DeeDive/BJFUThesis](https://github.com/DeeDive/BJFUThesis)。

本次 2025 版规范适配工作是在原仓库已有模板、示例和维护成果基础上继续调整完成。感谢原仓库作者和历次贡献者为北京林业大学论文模板整理、排版和开源维护所做的工作。

## 2025 版变化

- 封面在 LaTeX 中实现较为困难，因此本 LaTeX 模板不提供正式封面；封面部分建议自行使用 Office、WPS 等软件按学校模板编辑。
- 模板默认生成独创性声明/使用授权页和 `AI 工具规范使用诚信承诺书`，不再沿用旧版 `task.pdf` 入口。
- 主文档示例补充了 `结论与展望` 章节，示例摘要和致谢也改为更贴近本科论文的占位内容。
- 模板默认附带封底占位页；正式提交前，请按学院类别将其替换为教务处导出的正式封皮/封底模板。如需直接插入 PDF，可在 `bjfuthesis-main.tex` 中切换回 `pdfpages` 方式。

详细差异和本次模板改动说明见：

- [2021-2025规范差异与模板调整说明](./docs/2021-2025规范差异与模板调整说明.md)

## 获取模板

### 下载模版

普通用户可以直接 `clone` 或者在 [Github](https://github.com/DeeDive/BJFUThesis) 页面下载仓库代码。

```bash
git clone https://github.com/DeeDive/BJFUThesis.git
```

## 使用 Visual Studio Code书写

您可以在正确配置Tex开发环境后，在Visual Studio Code中安装Tex Workshop插件进行书写，可以获得更的使用体验。

模板 `/.vscode/latex.code-snippets`预置了部分常用的代码模板，可以在编辑器中输入下方任意内容生成代码，现有的代码模板如下：

- table-basic-bjfu : 生成一个基本表格
- table-auto-long-text-bjfu : 生成一个可自动布局长文本表格
- table-cross-page-auto-long-text-bjfu : 生成一个可自动布局的跨页长文本表格
- figure-bjfu : 生成一个基本图片
- figure-muilt-bjfu : 生成一个含子图图片
- equation-bjfu: 生成一个公式
- list-inline-bjfu : 生成一个行内有序列表
- list-bjfu : 生成一个有序列表
- unordered-list-bjfu : 生成一个bjfu无序列表
- algorithm-bjfu : 生成一个bjfu算法

## 反馈与贡献

本模版目前是由同学兴趣小组维护的开源项目，我们非常欢迎问题反馈和新的贡献者！

## 其他相关资料
+ [New! ] **研究生论文模版 from Li Shuai [@lishuai-97](https://github.com/lishuai-97) 和 朱嘉懿 [@GlassBALDY](https://github.com/GlassBALDY)**：https://github.com/lishuai-97/BJFU_MasterThesis
+ 优秀毕业论文摘要模板： https://github.com/Bloomberg2000/BJFUThesis-outstanding
+ TeX的历史 [What's in a Name: A Guide to the Many Flavours of TeX](https://www.overleaf.com/learn/latex/Articles/What%27s_in_a_Name%3A_A_Guide_to_the_Many_Flavours_of_TeX#:~:text=pdfLaTeX%20means%20using%20the%20LaTeX,package%20with%20the%20LuaTeX%20engine)

### 成为贡献者

这个仓库是面向用户的示例模版，如果你有很好的排版示例，可以提交到此仓库与大家分享。如果你想要为 BJFUThesis 文档类贡献代码，你可以从这些问题开始熟悉贡献代码的流程。除了提交 Pull Request 之外，还有以下方式可以进行贡献：

+ 帮助我们解答同学们的[问题](https://github.com/DeeDive/BJFUThesis/issues)，这些问题你也可能遇到过并且知道如何解决；
+ **与我们一起创建或维护项目的 Wiki 文档**，Wiki 任何人都可以直接编辑；
+ 向周围同学安利 BJFUThesis，让更多有需要的同学使用模板；
+ 通过各种聊天渠道联系我们，成为项目的长期维护者:)

## 致谢

* 当前模板调整工作基于原始开源仓库 [DeeDive/BJFUThesis](https://github.com/DeeDive/BJFUThesis) 继续完成，感谢原仓库作者与贡献者的长期维护。
* BJFUThesis-启蒙 马起园 及 王政 学长早期的[BjfuLatexTemplate](https://github.com/ufo5260987423/BjfuLatexTemplate) 工作， 对于本项目的开发给予了极大的激励。
* 感谢[@thuthesis](https://github.com/tuna/thuthesis) 以及[@SJTUThesis](https://github.com/sjtug/SJTUThesis) 对于本模版开发的极大启发与帮助。
* BJFUThesis-v1 [引入 2021 版格式规范] 窦勇强[@DeeDive](https://github.com/DeeDive/BJFUThesis) 庞博[@Bloomberg2000](https://github.com/Bloomberg2000) 方子东[@quaeast](https://github.com/quaeast/BjfuLatexTemplate) 同学对本模板开发的极大贡献与支持。
* 感谢所有为模板贡献过代码的[同学们](#)，以及所有在测试和使用模板的你。

## Future Direction
+ 一些初次接触同学友好的wiki
+ 研究生论文模板
+ 更好的模板，你来定义
