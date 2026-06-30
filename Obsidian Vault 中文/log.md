# 日志

格式：`## [YYYY-MM-DD] type | Title`

类型：`ingest`, `query`, `update`, `lint`, `merge`, `split`, `contradiction`, `source-added`, `export`, `schema-change`。

## [2026-04-29] schema-change | 库初始化

创建了 LLM Wiki 库结构。

文件：

- [[README|LLM Wiki Vault]]
- [[index|索引]]
- [[log|日志]]
- [[wiki/overview|概述]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Source Map|源地图]]
- [[wiki/maps/Concept Map|概念图]]
- [[maintenance/orphan-pages|孤立页面]]
- [[maintenance/missing-pages|缺失的页面]]
- [[maintenance/source-queue|源队列]]

结果：可用于源数据摄取。

## [2026-04-29] update | 启动文本缩减

将启动文件缩减为简洁的操作性文本。

## [2026-04-29] ingest | 简介

源：[[wiki/sources/Introduction|引言]]

创建了：

- [[raw/articles/Introduction|引言]]
- [[wiki/sources/Introduction|引言]]
- [[wiki/entities/University of Oxford|牛津大学]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications|牛津本科数学应用]]
- [[wiki/concepts/Application Process|申请流程]]
- [[wiki/concepts/Application Materials|申请材料]]
- [[wiki/concepts/Mathematics Study|数学学习]]

更新了：

- [[index|索引]]
- [[wiki/overview|概述]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Source Map|源地图]]
- [[wiki/maps/Concept Map|概念图]]

结果：确立了库的焦点为牛津大学本科数学申请准备。

矛盾点：无。

## [2026-05-08] query | 解释量词

创建了：

- [[wiki/questions/How To Understand Quantifiers|如何理解量词]]

更新了：

- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/questions/index|问题索引]]
- [[index|索引]]
- [[log|日志]]

结果：回答了用户关于量词的学生友好解释请求，并将其归档为可复用的中文问题页，链接到“集合与量词”概念页。

矛盾点：无。

## [2026-05-08] output | 精炼清爽知识大纲

更新了：

- [[outputs/exports/MAT TMUA Knowledge Outline|MAT/TMUA 总知识点目录]]
- [[wiki/maps/MAT TMUA Knowledge Outline|MAT/TMUA 知识大纲]]
- [[log|日志]]

结果：通过合并过于稀疏的部分、将证明与数学语言归组、将计数/概率与离散结构归组，并加入数字编号以便在 Obsidian 中扫描，精炼了 MAT/TMUA 知识大纲。

矛盾点：无。

## [2026-05-08] output | 创建清爽知识大纲导出

创建了：

- [[outputs/exports/MAT TMUA Knowledge Outline|MAT/TMUA 总知识点目录]]

更新了：

- [[log|日志]]

结果：创建了一个干净的 Markdown 导出，只包含 MAT/TMUA 知识大纲的一级和二级标题，不包含 frontmatter、链接或说明文字。

矛盾点：无。

## [2026-05-08] query | 创建 MAT/TMUA 知识大纲

创建了：

- [[wiki/maps/MAT TMUA Knowledge Outline|MAT/TMUA 知识大纲]]

更新了：

- [[index|索引]]
- [[log|日志]]

结果：将现有的 [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]] 和 [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]] 转换为可复用的纯标题大纲，覆盖所有已维护的 MAT/TMUA 知识模块与子主题。

矛盾点：无。

## [2026-05-08] maintenance | 创建中文镜像库

创建了：

- `/Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文`

更新了：

- [[AGENTS|LLM Wiki Agent 规则]]
- [[log|日志]]

结果：在 [[AGENTS|LLM Wiki Agent 规则]] 添加了永久的双语镜像规则，并创建了一个具有相同结构的简体中文镜像库。未来对该库的编辑应同步到中文镜像的相同相对路径。

矛盾点：无。

## [2026-04-29] update | 添加 2027 年入学批次

将库范围更新为关注 2027 年入学申请者。

更新了：

- [[wiki/overview|概述]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications|牛津本科数学应用]]
- [[wiki/concepts/Application Process|申请流程]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Concept Map|概念图]]
- [[index|索引]]

结果：未来的申请流程和时间线页面应具有批次特定性。

## [2026-04-29] update | 修订简介原始源

更新了 [[raw/articles/Introduction|引言]]，明确指出 2027 年入学批次。

更新了：

- [[raw/articles/Introduction|引言]]
- [[wiki/sources/Introduction|引言]]

结果：原始源和源页面现在与 2027 年入学范围匹配。

## [2026-04-29] ingest | 牛津官方申请指南

源：

- [[wiki/sources/Oxford Applying|牛津申请]]
- [[wiki/sources/Oxford Guide for Applicants|申请者指南]]
- [[wiki/sources/Oxford Admissions Timeline 2027 Entry|牛津大学 2027 年入学时间线]]
- [[wiki/sources/Oxford Admissions Requirements|牛津大学入学要求]]

创建了：

- [[raw/articles/Oxford Applying|牛津申请]]
- [[raw/articles/Oxford Guide for Applicants|牛津申请指南]]
- [[raw/articles/Oxford Admissions Timeline 2027 Entry|牛津入学时间表 2027 年入学]]
- [[raw/articles/Oxford Admissions Requirements|牛津大学入学要求]]
- [[wiki/sources/Oxford Applying|牛津申请]]
- [[wiki/sources/Oxford Guide for Applicants|申请者指南]]
- [[wiki/sources/Oxford Admissions Timeline 2027 Entry|牛津大学 2027 年入学时间线]]
- [[wiki/sources/Oxford Admissions Requirements|牛津大学入学要求]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]
- [[wiki/concepts/UCAS Application|UCAS 申请]]
- [[wiki/concepts/Admissions Tests|入学考试]]
- [[wiki/concepts/Written Work|书面作业]]
- [[wiki/concepts/Oxford Interviews|牛津面试]]
- [[wiki/concepts/Course-Specific Requirements|专业课程要求]]

更新了：

- [[index|索引]]
- [[wiki/overview|概述]]
- [[wiki/entities/University of Oxford|牛津大学]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications|牛津本科数学应用]]
- [[wiki/concepts/Application Process|申请流程]]
- [[wiki/concepts/Application Materials|申请材料]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Source Map|源地图]]
- [[wiki/maps/Concept Map|概念图]]
- [[maintenance/source-queue|源队列]]

结果：确立了官方 2027 年入学申请流程基线。

矛盾点：无。

待解决问题：确切的数学相关课程要求和入学考试预约日期。

## [2026-04-29] query | 2027 年入学牛津申请时间线

问题：2027 年入学牛津申请时间线是什么？

创建了：

- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline|2027入学牛津申请时间线是什么？]]

更新了：

- [[index|索引]]

结果：用包含源链接的可重用时间线答案进行了归档。

## [2026-04-29] update | 深入研究 TMUA 要求

用户更正：通用的申请页面不够；库范围需要课程特定的跟进。

创建了：

- [[raw/articles/Oxford Admissions Tests 2027 Entry|2027年牛津入学考试]]
- [[raw/articles/Oxford Mathematics Course Page|牛津数学课程页面]]
- [[raw/articles/Oxford Mathematics and Computer Science Course Page|牛津数学与计算机科学课程页面]]
- [[raw/articles/Oxford Mathematics and Philosophy Course Page|牛津数学与哲学课程页面]]
- [[wiki/sources/Oxford Admissions Tests 2027 Entry|2027年牛津入学考试]]
- [[wiki/sources/Oxford Mathematics Course Page|牛津数学课程页面]]
- [[wiki/sources/Oxford Mathematics and Computer Science Course Page|牛津数学与计算机科学课程页面]]
- [[wiki/sources/Oxford Mathematics and Philosophy Course Page|牛津数学与哲学课程页面]]
- [[wiki/concepts/TMUA|TMUA]]
- [[wiki/entities/UAT-UK|UAT-UK]]

更新了：

- [[AGENTS|LLM Wiki Agent 规则]]
- [[index|索引]]
- [[wiki/overview|概述]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications|牛津本科数学应用]]
- [[wiki/concepts/Application Process|申请流程]]
- [[wiki/concepts/Application Materials|申请材料]]
- [[wiki/concepts/Admissions Tests|入学考试]]
- [[wiki/concepts/Written Work|书面作业]]
- [[wiki/concepts/Course-Specific Requirements|专业课程要求]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline|2027入学牛津申请时间线是什么？]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Source Map|源地图]]
- [[wiki/maps/Concept Map|概念图]]
- [[maintenance/source-queue|源队列]]

结果：用针对已检查的数学相关课程的具体 TMUA 要求取代了模糊的 UAT-UK 语言。

矛盾点：解决了通用的入学考试措辞。

## [2026-04-29] ingest | TMUA 和 MAT 往年试卷档案

源：

- [[wiki/sources/TMUA Preparation Materials|TMUA 备考资料]]
- [[wiki/sources/Oxford MAT Past Papers|牛津大学数学入学考试历年真题]]

创建了：

- [[raw/articles/TMUA Preparation Materials|TMUA 备考材料]]
- [[raw/articles/Oxford MAT Past Papers|牛津大学数学入学考试历年真题]]
- [[raw/assets/admissions-tests/TMUA-download-manifest.tsv]]
- [[raw/assets/admissions-tests/MAT-download-manifest.tsv]]
- [[raw/assets/admissions-tests/TMUA-download-manifest.tsv|TMUA download manifest]]
- [[raw/assets/admissions-tests/MAT-download-manifest.tsv|MAT download manifest]]
- [[wiki/sources/TMUA Preparation Materials|TMUA 备考资料]]
- [[wiki/sources/Oxford MAT Past Papers|牛津大学数学入学考试历年真题]]
- [[wiki/concepts/MAT|MAT]]
- [[wiki/entities/Oxford Mathematical Institute|牛津数学学院]]
- [[wiki/maps/Admissions Test Materials Map|入学考试材料地图]]

下载了：

- 45 张来自 UAT-UK 的 TMUA PDF。
- 67 张来自牛津数学研究所的 MAT PDF。

更新了：

- [[index|索引]]
- [[wiki/overview|概述]]
- [[wiki/concepts/TMUA|TMUA]]
- [[wiki/concepts/Admissions Tests|入学考试]]
- [[wiki/concepts/Mathematics Study|数学学习]]
- [[wiki/entities/UAT-UK|UAT-UK]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Source Map|源地图]]
- [[wiki/maps/Concept Map|概念图]]
- [[maintenance/source-queue|源队列]]

结果：官方的 TMUA 和历史的 MAT 练习材料已本地存储并建立索引。

矛盾点：MAT 是 2027 年入学的历史材料；TMUA 是当前的。

## [2026-04-29] lint | 添加 Obsidian 链接

更新了：

- [[index|索引]]
- [[wiki/overview|概述]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Source Map|源地图]]
- [[wiki/maps/Concept Map|概念图]]
- [[wiki/maps/Admissions Test Materials Map|入学考试材料地图]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline|2027入学牛津申请时间线是什么？]]
- [[wiki/concepts/Admissions Tests|入学考试]]
- [[wiki/concepts/Application Materials|申请材料]]
- [[wiki/concepts/Application Process|申请流程]]
- [[wiki/concepts/Course-Specific Requirements|专业课程要求]]
- [[wiki/concepts/MAT|MAT]]
- [[wiki/concepts/Mathematics Study|数学学习]]
- [[wiki/concepts/Oxford Interviews|牛津面试]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications|牛津本科数学应用]]
- [[wiki/concepts/TMUA|TMUA]]
- [[wiki/concepts/UCAS Application|UCAS 申请]]
- [[wiki/concepts/Written Work|书面作业]]
- [[wiki/entities/Oxford Mathematical Institute|牛津数学学院]]
- [[wiki/entities/UAT-UK|UAT-UK]]
- [[wiki/entities/University of Oxford|牛津大学]]
- [[wiki/sources/Introduction|引言]]
- [[wiki/sources/Oxford Admissions Requirements|牛津大学入学要求]]
- [[wiki/sources/Oxford Admissions Tests 2027 Entry|2027年牛津入学考试]]
- [[wiki/sources/Oxford Admissions Timeline 2027 Entry|牛津大学 2027 年入学时间线]]
- [[wiki/sources/Oxford Applying|牛津申请]]
- [[wiki/sources/Oxford Guide for Applicants|申请者指南]]
- [[wiki/sources/Oxford MAT Past Papers|牛津大学数学入学考试历年真题]]
- [[wiki/sources/Oxford Mathematics Course Page|牛津数学课程页面]]
- [[wiki/sources/Oxford Mathematics and Computer Science Course Page|牛津数学与计算机科学课程页面]]
- [[wiki/sources/Oxford Mathematics and Philosophy Course Page|牛津数学与哲学课程页面]]
- [[wiki/sources/TMUA Preparation Materials|TMUA 备考资料]]
- [[maintenance/source-queue|源队列]]

创建了：

- [[maintenance/lint-reports/2026-04-29 Link Maintenance Report|链接维护报告 - 2026-04-29]]

结果：

- 在库维护的维基层添加了更多 Obsidian 链接。
- 检查了 713 个活动链接。
- 发现 0 个损坏的活动链接。

矛盾点：无。

## [2026-04-29] update | 扩展 README 以供用户使用

更新了：

- [[README|LLM Wiki Vault]]

结果：

- 将 README 重写为用户可阅读的库介绍。
- 阐明了当前的牛津 2027 年数学申请焦点。
- 添加了阅读入口点、目录角色、使用说明和维护原则。

矛盾点：无。## [2026-04-29] 更新 | 重组教师和学生导航

创建于：

- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]
- [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- [[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]

更新于：

- [[README|LLM Wiki Vault]]
- [[index|索引]]
- [[wiki/overview|概述]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Concept Map|概念图]]
- [[wiki/maps/Source Map|源地图]]
- [[wiki/maps/Admissions Test Materials Map|入学考试材料地图]]
- [[log|日志]]

成果：减少了重复的扁平化导航，将大型的入学考试材料页面拆分为更清晰的 TMUA 和 MAT 子地图，并使知识库按学生或教师任务更容易浏览。

矛盾点：无。

## [2026-04-29] 创建 | 起草双语 MAT/TMUA 数学教科书

创建于：

- [[raw/books/MAT-TMUA-Mathematics-Textbook-EN|面向 MAT 与 TMUA 的数学教材]]
- [[raw/books/MAT-TMUA-Mathematics-Textbook-ZH|面向 MAT 与 TMUA 的数学教材]]

更新于：

- [[index|索引]]
- [[log|日志]]

成果：添加了涵盖代数、函数、坐标几何、数列、三角学、微积分、计数、概率、数论、证明、逻辑和离散推理的成对英汉 Markdown 教科书草稿，用于 MAT/TMUA 备考。示例是按历史试卷系列标记的原始训练版本，官方措辞保留在存档的 PDF 中。

矛盾点：无。

## [2026-04-29] 创建 | 构建 MAT/TMUA 知识点网络

创建于：

- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- [[wiki/concepts/mat-tmua/algebra/Factorisation|因式分解]]
- [[wiki/concepts/mat-tmua/algebra/Quadratics|二次函数]]
- [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|方程与不等式]]
- [[wiki/concepts/mat-tmua/algebra/Logarithms and Powers|对数和幂]]
- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/functions/Graph Transformations|图形变换]]
- [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry|解析几何]]
- [[wiki/concepts/mat-tmua/geometry/Pythagoras and Distance|毕达哥拉斯定理与距离]]
- [[wiki/concepts/mat-tmua/geometry/Circle Geometry|圆几何]]
- [[wiki/concepts/mat-tmua/geometry/Trigonometry|三角学]]
- [[wiki/concepts/mat-tmua/geometry/Vectors|向量]]
- [[wiki/concepts/mat-tmua/calculus/Differentiation|微分]]
- [[wiki/concepts/mat-tmua/calculus/Integration|积分]]
- [[wiki/concepts/mat-tmua/calculus/Sequences and Series|数列与级数]]
- [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting|组合与二项计数]]
- [[wiki/concepts/mat-tmua/probability/Probability|概率论]]
- [[wiki/concepts/mat-tmua/discrete/Modular Arithmetic|模算术]]
- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|不变式与递归]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要和充分条件]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]

更新于：

- [[index|索引]]
- [[wiki/maps/Concept Map|概念图]]
- [[log|日志]]

成果：用 Obsidian 原生的、链接的知识点页面网络取代了教科书优先的方法。每个页面都深入解释了概念，链接到相关概念，并在不重复官方题目文本的情况下记录了该概念在 MAT/TMUA 档案中出现的位置。

矛盾点：无。

## [2026-04-29] 更新 | 在导航中展示 MAT/TMUA 知识网络

更新于：

- [[README|LLM Wiki Vault]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- [[log|日志]]

成果：将可见的入口点移至 [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]，并从主阅读/导航页面添加了链接，使新的知识点网络在 Obsidian 中更容易找到。

矛盾点：无。

## [2026-04-29] 创建 | 添加 MAT/TMUA 学习序列

创建于：

- [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]

更新于：

- [[README|LLM Wiki Vault]]
- [[index|索引]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]
- [[wiki/maps/Concept Map|概念图]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- [[log|日志]]

成果：为学生添加了推荐的学习顺序，用于从薄弱或不完整的基础构建 MAT/TMUA 知识体系。该路径从数学语言到代数、函数、几何、微积分、计数/概率、离散结构、证明，最后到综合试题练习。

矛盾点：无。

## [2026-04-29] 更新 | 在 README 中添加 MAT/TMUA 学习说明

更新于：

- [[README|LLM Wiki Vault]]
- [[log|日志]]

成果：添加了实用指南，解释了学生和教师应如何将 MAT/TMUA 学习序列、知识网络、概念页面和历年试卷地图作为学习工作流程。

矛盾点：无。

## [2026-04-30] lint | 修复 Markdown 表别名管道和安排卫生审计

创建于：

- [[maintenance/lint-reports/2026-04-30 Markdown Table Hygiene Report|2026-04-30 Markdown 表格卫生报告]]

更新于：

- [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- [[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]
- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline|2027入学牛津申请时间线是什么？]]
- [[log|日志]]

成果：修复了由于表格单元格内未转义的 Obsidian 链接别名管道导致的格式错误的 Markdown 表格。创建了周期性自动化 `vault-markdown-hygiene-audit`，每 12 小时审计并安全修复 Markdown/Obsidian 卫生问题。

矛盾点：无。

## [2026-04-30] lint | 知识库 Markdown 卫生审计（自动化）

创建于：

- [[maintenance/lint-reports/2026-04-30 Wiki Lint Report|2026-04-30 Wiki Lint 报告]]
- [[wiki/questions/index|问题索引]]
- [[wiki/syntheses/index|合成索引]]

更新于：

- [[README|LLM Wiki Vault]]
- [[index|索引]]
- [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- [[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]
- [[wiki/maps/Admissions Test Materials Map|入学考试材料地图]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- [[wiki/concepts/TMUA|TMUA]]
- [[wiki/sources/TMUA Preparation Materials|TMUA 备考资料]]
- [[wiki/sources/Oxford MAT Past Papers|牛津大学数学入学考试历年真题]]
- [[log|日志]]

成果：修复了因链接到文件夹而导致的损坏的 Obsidian 维基链接，并为 `wiki/questions/` 和 `wiki/syntheses/` 添加了持久的索引页面，并从 [[index|索引]] 和 [[README|LLM Wiki Vault]] 添加了导航链接。

矛盾点：无。

## [2026-04-30] 更新 | 将练习材料表格转换为列表索引

更新于：

- [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- [[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]
- [[log|日志]]

成果：将历年试卷材料索引从 Markdown 表格转换为按年份划分的列表，以便 Obsidian 链接别名可以使用正常的别名语法而无需表格管道转义。移除了两个地图中的重复清单链接。

矛盾点：无。

## [2026-04-30] lint | 标准化 Obsidian 渲染的数学格式

创建于：

- [[maintenance/lint-reports/2026-04-30 MathJax Formatting Report|2026-04-30 MathJax 格式报告]]

更新于：

- [[raw/books/MAT-TMUA-Mathematics-Textbook-EN|面向 MAT 与 TMUA 的数学教材]]
- [[raw/books/MAT-TMUA-Mathematics-Textbook-ZH|面向 MAT 与 TMUA 的数学教材]]
- [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]
- `wiki/concepts/mat-tmua/` 下的 MAT/TMUA 知识页面
- [[log|日志]]

成果：将遗留的 LaTeX 数学定界符转换为 Obsidian 友好的 MathJax 定界符：行内公式现在使用美元定界数学，显示公式使用双美元显示块。更新了周期性自动化 `vault-markdown-hygiene-audit`，使其每 12 小时检查一次数学格式。

矛盾点：无。

## [2026-05-01] lint | 知识库 Markdown 卫生审计（自动化）

创建于：

- [[maintenance/lint-reports/2026-05-01 Wiki Lint Report|2026-05-01 Wiki Lint 报告]]

更新于：

- [[log|日志]]结果：审计了 `wiki/`、`maintenance/`、`README.md`、`index.md`、`log.md` 和 `AGENTS.md` 中的 71 个可编辑的 Markdown 文件。确认没有损坏的实时 Obsidian 链接，没有缺失的 wiki 前置元数据文件，没有表格列数不一致的情况，可编辑范围内没有遗留的数学分隔符，并且最近的 wiki 索引页面没有缺失的导航链接。

矛盾点：无。

## [2026-05-02] lint | 知识库 Markdown 卫生审计（自动化）

创建：

- [[maintenance/lint-reports/2026-05-02 Wiki Lint Report|2026-05-02 Wiki Lint 报告]]

更新：

- [[log|日志]]

结果：审计了 `wiki/`、`maintenance/`、`README.md`、`index.md`、`log.md` 和 `AGENTS.md` 中的 72 个可编辑的 Markdown 文件。确认没有损坏的实时 Obsidian 链接，没有缺失的 wiki 前置元数据文件，没有表格列数不一致的情况，没有表格内部未转义的 wikilink 别名管道符，可编辑范围内没有遗留的数学分隔符，并且最近修改的 wiki 页面没有缺失的导航链接。

矛盾点：无。

## [2026-05-02] lint | 知识库 Markdown 卫生审计（自动化）- 已应用修复

通过移除 Markdown 表格内部的别名 wikilinks（Obsidian 别名管道符可能被解释为表格列分隔符）修复了表格解析问题。

创建：

- [[maintenance/lint-reports/2026-05-02 Wiki Lint Report|2026-05-02 Wiki Lint 报告]]

更新：

- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline|2027入学牛津申请时间线是什么？]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]
- [[AGENTS|LLM Wiki Agent 规则]]
- [[log|日志]]

剩余：`raw/books/*.md` 中存在文件夹目标 wikilinks（根据策略未更改）。

矛盾点：无。

## [2026-05-03] lint | 知识库 Markdown 卫生审计（自动化）

创建：

- [[maintenance/lint-reports/2026-05-03 Wiki Lint Report|2026-05-03 Wiki Lint 报告]]

更新：

- [[log|日志]]

结果：审计了 `wiki/`、`maintenance/`、`outputs/`、`inbox/` 以及 `README.md`、`index.md`、`log.md` 和 `AGENTS.md` 中的 73 个可编辑的 Markdown 文件。确认没有损坏的实时 Obsidian 链接，没有缺失的 wiki 前置元数据文件，没有表格列数不一致的情况，没有表格内部未转义的 wikilink 别名管道符，可编辑范围内没有遗留的数学分隔符，并且 `log.md` 的年代顺序是追加式的。

矛盾点：无。

## [2026-05-04] lint | 知识库 Markdown 卫生审计（自动化）

创建：

- [[maintenance/lint-reports/2026-05-04 Wiki Lint Report|2026-05-04 Wiki Lint 报告]]

更新：

- [[log|日志]]

结果：审计了 `wiki/`、`maintenance/`、`outputs/`、`inbox/` 以及 `README.md`、`index.md`、`log.md` 和 `AGENTS.md` 中的 74 个可编辑的 Markdown 文件。确认没有损坏的实时 Obsidian 链接，没有缺失的 wiki 前置元数据文件，没有格式错误的 Markdown 表格（包括别名管道符分割），可编辑范围内没有遗留的数学分隔符，并且 `log.md` 的年代顺序保持追加式排序。

矛盾点：无。

## [2026-05-05] lint | 知识库 Markdown 卫生审计（自动化）

创建：

- [[maintenance/lint-reports/2026-05-05 Wiki Lint Report|2026-05-05 Wiki Lint 报告]]

更新：

- [[log|日志]]

结果：审计了 `wiki/`、`maintenance/`、`outputs/`、`inbox/` 以及 `README.md`、`index.md`、`log.md` 和 `AGENTS.md` 中的 75 个可编辑的 Markdown 文件。确认没有损坏的实时 Obsidian 链接，没有缺失的 wiki 前置元数据文件，没有格式错误的 Markdown 表格（包括别名管道符分割），可编辑范围内没有遗留的数学分隔符，并且 `log.md` 的年代顺序保持追加式排序。

矛盾点：无。

## [2026-05-08] scope | 将知识库扩展到牛津 TMUA 计算机科学路线

创建：

- [[raw/articles/Oxford Computer Science Course Page|牛津大学计算机科学课程页面]]
- [[raw/articles/Oxford Computer Science and Philosophy Course Page|牛津大学计算机科学与哲学课程页面]]
- [[raw/articles/Oxford Mathematical Institute TMUA|牛津数学学院 TMUA]]
- [[wiki/sources/Oxford Computer Science Course Page|牛津大学计算机科学课程页面]]
- [[wiki/sources/Oxford Computer Science and Philosophy Course Page|牛津大学计算机科学与哲学课程页面]]
- [[wiki/sources/Oxford Mathematical Institute TMUA|牛津数学学院 TMUA]]
- [[wiki/comparisons/Oxford TMUA Course Requirements Comparison|牛津 TMUA 课程要求比较]]
- [[wiki/comparisons/index|对比索引]]

更新：

- [[README|LLM Wiki Vault]]
- [[index|索引]]
- [[wiki/overview|概述]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications|牛津本科数学应用]]
- [[wiki/concepts/Course-Specific Requirements|专业课程要求]]
- [[wiki/concepts/TMUA|TMUA]]
- [[wiki/concepts/Admissions Tests|入学考试]]
- [[wiki/concepts/Application Process|申请流程]]
- [[wiki/concepts/Application Materials|申请材料]]
- [[wiki/concepts/Mathematics Study|数学学习]]
- [[wiki/concepts/Oxford Interviews|牛津面试]]
- [[wiki/concepts/Written Work|书面作业]]
- [[wiki/concepts/UCAS Application|UCAS 申请]]
- [[wiki/entities/Oxford Mathematical Institute|牛津数学学院]]
- [[wiki/entities/UAT-UK|UAT-UK]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline|2027入学牛津申请时间线是什么？]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]
- [[wiki/maps/Concept Map|概念图]]
- [[wiki/maps/Source Map|源地图]]
- [[wiki/maps/Admissions Test Materials Map|入学考试材料地图]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- [[wiki/sources/Oxford Admissions Tests 2027 Entry|2027年牛津入学考试]]
- [[wiki/sources/Oxford Admissions Requirements|牛津大学入学要求]]
- [[wiki/sources/Oxford Mathematics Course Page|牛津数学课程页面]]
- [[wiki/sources/Oxford Mathematics and Computer Science Course Page|牛津数学与计算机科学课程页面]]
- [[wiki/sources/Oxford Mathematics and Philosophy Course Page|牛津数学与哲学课程页面]]
- [[wiki/sources/Introduction|引言]]
- [[wiki/sources/Oxford Applying|牛津申请]]
- [[wiki/sources/Oxford Guide for Applicants|申请者指南]]
- [[maintenance/source-queue|源队列]]
- [[log|日志]]

结果：通过将计算机科学和计算机科学与哲学包含在维护的知识库范围内，解决了先前的范围问题，因为官方牛津来源确认两者都需要 [[wiki/concepts/TMUA|TMUA]] 且没有书面作品。为所有已检查的 [[wiki/concepts/TMUA|TMUA]] 路线添加了比较页面，并刷新了核心应用、时间线、来源和导航页面。

矛盾点：在 [[wiki/sources/Oxford Computer Science Course Page|牛津大学计算机科学课程页面]] 记录了一个时间-来源的冲突：计算机科学课程页面仍然有一个不明确的声明，即考试日期将在 2026 年 4 月公布，而更具体的牛津 [[wiki/concepts/TMUA|TMUA]] 来源给出了 2026 年 10 月的日期和预订窗口。状态：考试要求已解决；请使用带有日期的 [[wiki/concepts/TMUA|TMUA]] 来源获取时间表。

## [2026-05-08] update | 刷新 TMUA 事实并构建实践系统

创建：

- [[wiki/syntheses/2027 Entry Oxford TMUA Fact Baseline|2027入学牛津TMUA事实基线]]
- [[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT 备考流程]]

更新：

- [[README|LLM Wiki Vault]]
- [[index|索引]]
- [[wiki/overview|概述]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline|2027入学牛津申请时间线是什么？]]
- [[wiki/concepts/TMUA|TMUA]]
- [[wiki/concepts/MAT|MAT]]
- [[wiki/concepts/Admissions Tests|入学考试]]
- [[wiki/concepts/Application Process|申请流程]]
- [[wiki/concepts/Mathematics Study|数学学习]]
- `wiki/concepts/mat-tmua/` 下的所有 MAT/TMUA 知识页面
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]
- [[wiki/maps/Concept Map|概念图]]
- [[wiki/maps/Source Map|源地图]]
- [[wiki/maps/Admissions Test Materials Map|入学考试材料地图]]
- [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- [[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]
- [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- [[wiki/syntheses/index|合成索引]]
- [[wiki/sources/Oxford Admissions Timeline 2027 Entry|牛津大学 2027 年入学时间线]]
- [[wiki/sources/Oxford Mathematical Institute TMUA|牛津数学学院 TMUA]]
- [[wiki/sources/TMUA Preparation Materials|TMUA 备考资料]]
- [[wiki/sources/Oxford MAT Past Papers|牛津大学数学入学考试历年真题]]
- [[maintenance/source-queue|源队列]]
- [[log|日志]]成果：根据官方牛津和UAT-UK来源，更新了关于2027年高波动性入学考试的事实，为日期/测试格式/来源层级创建了事实基线综合，创建了五月至十月的[[wiki/concepts/TMUA|TMUA]]/[[wiki/concepts/MAT|MAT]]练习序列，并用考试信号、常见陷阱和练习桥梁升级了所有现有的MAT/TMUA概念页面。

矛盾点：没有新的矛盾点。现有计算机科学课程页面时间-来源的张力仍然记录在[[wiki/sources/Oxford Computer Science Course Page|牛津大学计算机科学课程页面]]和[[wiki/syntheses/2027 Entry Oxford TMUA Fact Baseline|2027入学牛津TMUA事实基线]]。

## [2026-05-08] 查询 | 如何使用Vault

创建于：

- [[wiki/questions/How To Use This Vault|如何使用这个 Vault]]

更新于：

- [[index|索引]]
- [[wiki/questions/index|问题索引]]
- [[log|日志]]

成果：回答了关于如何使用Vault的可复用用户问题，并将其归档为中文问题页面。该指南将学生和教师引导至现有的导航、时间线、TMUA、练习序列、知识网络和来源验证页面。

矛盾点：无。

## [2026-05-08] synthesis | 创建第一章 MAT/TMUA 公理化讲义

创建：

- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|第一章数学语言与证明推理讲义]]

更新：

- [[index|索引]]
- [[wiki/syntheses/index|合成索引]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要和充分条件]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]
- [[log|日志]]

成果：创建了 MAT/TMUA 知识体系的第一章课程讲义。该章仿照《几何原本》的结构，先给出数学语言的工作公理，再推出量词、条件关系和证明方法相关定理，最后用带解答的问题训练定理调用。

矛盾点：无。备注：本讲义中的“公理”是教学层面的工作规则，不是对集合论或数理逻辑形式公理的替代。

## [2026-05-08] update | 为讲义流程加入中英术语对照要求

更新：

- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|第一章数学语言与证明推理讲义]]
- [[AGENTS|AGENTS]]
- [[log|日志]]

成果：在第一章讲义末尾追加中英术语对照表，并加入长期规则：后续课程讲义必须在英文主库和中文镜像的讲义末尾都保留双语术语表。

矛盾点：无。

## [2026-05-08] schema-change | 设置英文主库语言规则

更新：

- [[AGENTS|LLM Wiki Agent 规则]]
- [[log|日志]]

结果：明确当前原 Vault 是英文主库。未来 Agent 在英文主库中新建或维护的内容应使用英文；对应的简体中文内容只放入中文镜像 Vault 的相同相对路径。

矛盾点：无。

## [2026-05-08] schema-change | 要求考试讲解结合真题例子

更新了：

- [[AGENTS|LLM Wiki Agent 规则]]
- [[wiki/questions/How To Understand Quantifiers|如何理解量词]]
- [[log|日志]]

结果：记录用户的教学偏好：面向考试的知识点讲解不能只做 general explanation；只要本地真题库中有合适例子，就必须结合具体真题。已在量词讲解页补入已检查的 TMUA 2023 Paper 2 Question 3 例子，说明全称命题如何转化为反例搜索。

矛盾点：无。

## [2026-05-08] maintenance | 将英文主库中的中文内容改回英文

重命名：

- [[outputs/exports/MAT TMUA Knowledge Outline|MAT/TMUA 知识大纲]]
- [[wiki/questions/How To Use This Vault|如何使用这个 Vault]]
- [[wiki/questions/How To Understand Quantifiers|如何理解量词]]

更新：

- [[AGENTS|LLM Wiki Agent 规则]]
- [[README|LLM Wiki Vault]]
- [[index|索引]]
- [[log|日志]]
- [[raw/books/MAT-TMUA-Mathematics-Textbook-ZH|面向 MAT 与 TMUA 的数学教材]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/maps/MAT TMUA Knowledge Outline|MAT/TMUA 知识大纲]]
- [[wiki/questions/index|问题索引]]
- [[wiki/syntheses/index|合成索引]]
- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|第一章数学语言与证明推理讲义]]

结果：将英文主库中已有的中文维护页面和导出改回英文，包括页面文件名、标题、链接别名、索引条目、知识大纲导出和第一章讲义。中文镜像保留对应的简体中文内容，但同步使用相同的英文相对路径。

矛盾点：无。

## [2026-05-08] schema-change | 为聊天引用增加可点击本地来源链接

更新了：

- [[AGENTS|LLM Wiki Agent 规则]]
- [[wiki/questions/How To Understand Quantifiers|如何理解量词]]
- [[log|日志]]

结果：记录聊天回答引用本地 PDF 或素材时，不能只依赖 Obsidian `[[raw/...]]` 链接。已在 TMUA 2023 Paper 2 例子和 worked answers 处加入绝对路径 Markdown 链接，方便用户从应用中直接打开来源。

矛盾点：无。

## [2026-05-08] schema-change | 要求每种考法都配真题例子

更新了：

- [[AGENTS|LLM Wiki Agent 规则]]
- [[wiki/questions/How To Understand Quantifiers|如何理解量词]]
- [[log|日志]]

结果：进一步收紧考试讲解规则：当用户询问某个知识点“考试怎么考”时，回答应枚举主要高频题型，并且每一种题型都尽量配一个已检查过的真题例子。已在量词页补入来自 TMUA 2023 Paper 2 Q3/Q11、TMUA 2022 Paper 2 Q9/Q10/Q13、TMUA 2019 Paper 2 Q3、TMUA Early Specimen Paper 2 Q9 的例子。

矛盾点：无。

## [2026-05-09] query | 梳理集合与逻辑题型

创建了：

- [[wiki/questions/What Are the Set and Logic Question Types|涉及集合和逻辑的题型有哪些]]

更新了：

- [[index|索引]]
- [[wiki/questions/index|问题索引]]
- [[log|日志]]

结果：创建了 MAT/TMUA 备考范围内集合与逻辑题型的可复用考试模式地图，为各类题型配上已检查的 TMUA Paper 2 例子和主要来源家族的直接 PDF 链接。

矛盾点：无。

## [2026-05-09] query | 介绍 03.1 函数语言

创建：

- [[wiki/questions/What Is Function Language|什么是函数语言]]

更新：

- [[index|索引]]
- [[wiki/questions/index|问题索引]]
- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[log|日志]]

成果：回答并归档了关于 03.1 函数语言的可复用问题，说明函数应被看成由规则、定义域、值域、图像、复合与反函数行为组成的完整对象。已检查 [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf|TMUA 2023 Paper 1 Q11]] 及其 worked answers 作为具体考试例子。

矛盾点：无。

## [2026-05-27] query | 公开发布的最新 TMUA 试卷

创建了：

- [[wiki/questions/What Is the Latest Public TMUA Paper|公开发布的最新 TMUA 试卷是哪一套]]

更新了：

- [[index|索引]]
- [[wiki/questions/index|问题索引]]
- [[log|日志]]

结果：回答并归档了“公开发布的最新官方 [[wiki/concepts/TMUA|TMUA]] 试卷”这个可复用查询。截至 2026-05-27，官方 UAT-UK 备考资料归档和本地地图都指向 TMUA 2023 作为最新公开试卷套件，包括 Paper 1、Paper 2、answer key 和 worked answers。

矛盾点：无。

## [2026-06-30] query | 集合与逻辑学习计划

创建了：

- [[wiki/questions/How Should I Study Sets and Logic for TMUA|应该如何学习 TMUA 集合与逻辑]]

更新了：

- [[index|索引]]
- [[wiki/questions/index|问题索引]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[log|日志]]

结果：创建了一份每天 60–90 分钟、持续 7 天的学习计划，从集合符号和集合运算推进到量词、反例、必要与充分条件、证明审查和 TMUA Paper 2 限时训练。每个主要考试题型都在已收录时配有已检查的本地真题例子，并明确记录了纯符号独立真题的缺口。英文规范 Vault 中的对应页面和导航更新已同步完成。

矛盾点：无。

## [2026-06-30] workflow-change | 学习计划默认使用自主节奏的板块地图

更新了：

- [[AGENTS|LLM Wiki Agent 规则]]
- [[wiki/questions/How Should I Study Sets and Logic for TMUA|应该如何学习 TMUA 集合与逻辑]]
- [[index|索引]]
- [[log|日志]]

结果：新增了一条持久规则：当用户要求制定学习计划时，默认只给出按先修关系排列的知识板块，不自行规定天数、周数、单次学习时长、截止日期或固定节奏，除非用户明确要求排期。集合与逻辑计划已从 7 天日程改为自主节奏的板块顺序，并同步完成英文规范 Vault 中的等效修改。

矛盾点：无。
