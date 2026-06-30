---
type: lint-report
status: active
created: 2026-04-30
updated: 2026-04-30
source_count: 0
tags:
  - maintenance
  - lint
  - obsidian
  - markdown
---
# 2026-04-30 Wiki Lint 报告

## 范围

- 检查了 `wiki/`、`maintenance/`，以及 `README.md`、`index.md` 和 `log.md` 的 Markdown 规范性。
- 将 `raw/` 视为只读（不进行编辑）。

## 检查运行情况

- Obsidian 维基链接：解析了 `[[...]]` 的目标（包括表格中使用的 `\|` 转义别名管道），忽略了代码围栏/行内代码。
- 维基前置信息：验证了每个 `wiki/**/*.md` 是否以 YAML 前置信息开头。
- Markdown 表格：验证了每个表格块内列数的一致性。
- 日志排序：验证了 `log.md` 部分的日期是否非递减（追加式时间顺序）。

## 发现与修复

### 损坏的 Obsidian 维基链接（文件夹）

原因：像 `[[raw/assets/admissions-tests/TMUA|TMUA folder]]` 这样的链接指向一个文件夹，Obsidian 不将其解析为笔记/文件链接。

修复：用指向清单的稳定文件链接替换了文件夹维基链接：

- `[[raw/assets/admissions-tests/TMUA-download-manifest.tsv|TMUA download manifest]]`
- `[[raw/assets/admissions-tests/MAT-download-manifest.tsv|MAT download manifest]]`

更新的页面：

- [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- [[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]
- [[wiki/maps/Admissions Test Materials Map|入学考试材料地图]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- [[wiki/concepts/TMUA|TMUA]]
- [[wiki/sources/TMUA Preparation Materials|TMUA 备考资料]]
- [[wiki/sources/Oxford MAT Past Papers|牛津大学数学入学考试历年真题]]
- `log.md`

### README 目录链接

原因：`[[wiki/questions]]` 和 `[[wiki/syntheses]]` 引用了文件夹。

修复：创建了持久的索引页面并重新指向了 README 链接：

- [[wiki/questions/index|问题索引]]
- [[wiki/syntheses/index|合成索引]]
- `README.md` 现在链接到这些页面。
- `index.md` 现在将两者都包含为导航条目。

## 状态摘要

- 损坏的 Obsidian 维基链接：剩余 0 个（修复后）。
- 缺失的维基前置信息：0 个。
- 表格列数不一致：检测到 0 个。
- `log.md` 追加式排序：正常（未发现顺序错误的日期）。

## 待解决问题 / 后续跟进

- 如果您希望在 Obsidian 中实现文件夹点击导航（而不仅仅是基于清单的访问），请考虑为每个本地存档目录添加一个专用的维基页面，并链接到该页面而不是直接链接到文件夹。