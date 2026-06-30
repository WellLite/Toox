---
type: question
status: active
created: 2026-05-08
updated: 2026-05-08
source_count: 5
tags:
  - question
  - vault-use
  - navigation
  - oxford
  - tmua
---
# 如何使用这个 Vault

## 简短回答

将这个 Vault 当作一个“申请和备考的知识地图”，不要当作普通文件夹从头翻到尾。

最推荐的入口是 [[wiki/maps/Home Map|首页地图]] 和 [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]。学生先按自己的问题进入：查时间线、查课程要求、查 [[wiki/concepts/TMUA|TMUA]]、安排真题训练、复盘知识点。老师先按教学任务进入：核对官方来源、规划学习顺序、找练习材料、解释不同课程路线。

## 详细回答

### 1. 先找入口，不要先翻文件夹

如果你刚打开这个库，先看这三页：

- [[wiki/maps/Home Map|首页地图]]：最短入口，适合不知道从哪里开始时使用。
- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]：按“学生要做什么、老师要做什么”来导航。
- [[index|索引]]：全库总目录，适合确认某类页面是否已经存在。

这三页的作用有点像学校里的导览牌：你不需要先知道所有教室在哪里，只要先知道自己今天要去哪一类地方。

### 2. 如果你是学生，按问题来用

常见问题可以这样进入：

- “我什么时候要做什么？”看 [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]。
- “我这个专业到底要求什么？”看 [[wiki/concepts/Course-Specific Requirements|专业课程要求]]。
- “哪些课程需要 TMUA？”看 [[wiki/comparisons/Oxford TMUA Course Requirements Comparison|牛津 TMUA 课程要求比较]]。
- “TMUA 现在到底是什么考试？”看 [[wiki/concepts/TMUA|TMUA]] 和 [[wiki/syntheses/2027 Entry Oxford TMUA Fact Baseline|2027入学牛津TMUA事实基线]]。
- “我该怎么安排真题？”看 [[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT 备考流程]]。
- “我该按什么顺序学知识点？”看 [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]。
- “我做错题后该回到哪里复盘？”看 [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]，再跳到对应知识点页。

一个很稳的学习循环是：

```text
学习顺序页
→ 知识点页
→ 对应真题材料
→ 做题
→ 复盘错因
→ 回到知识点页补理解
```

### 3. 如果你是老师，按教学任务来用

老师使用时，重点不是“读完所有页面”，而是把库当作备课和核对系统：

- 核对官方说法：用 [[wiki/maps/Source Map|源地图]]。
- 看高变动事实，例如日期、考试格式、报名窗口：用 [[wiki/syntheses/2027 Entry Oxford TMUA Fact Baseline|2027入学牛津TMUA事实基线]]。
- 安排学生长期训练：用 [[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT 备考流程]]。
- 按知识点而不是按年份讲题：用 [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]。
- 设计教学顺序：用 [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]。

这样使用时，这个库会更像一个可维护的课程系统，而不是一堆资料摘要。

### 4. 问 LLM 时，可以直接说你的任务

你不需要记住所有页面名。可以直接问：

```text
我想申请数学，先帮我看接下来三个月要做什么。
```

```text
帮我比较 Mathematics、Mathematics and Computer Science、Computer Science 的申请要求。
```

```text
我今天做 TMUA 概率题总错，帮我从库里找相关知识点和练习路线。
```

```text
帮我核对一下这个日期是不是最新的官方说法。
```

LLM 应该先读 [[index|索引]] 和相关 `wiki/` 页面；只有需要核对细节、原文或矛盾时，才回到 `raw/` 或来源页。

### 5. 原始资料和整理页要分清

这个库有两层很重要：

- `raw/`：原始资料，原则上只读，不随便改。
- `wiki/`：整理后的知识，真正用于学习、教学、比较、复盘。

一般用户优先读 `wiki/`。如果你要确认一句话是不是来自官方，或者发现两个页面说法冲突，再看 [[wiki/maps/Source Map|源地图]] 和 `wiki/sources/`。

## 参考来源

- [[README|LLM Wiki Vault]]
- [[index|索引]]
- [[wiki/overview|概述]]
- [[wiki/maps/Home Map|首页地图]]
- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]

## 可复用洞察

这个 Vault 的正确用法是“任务入口 -> 知识页面 -> 来源核对 -> 复盘更新”。学生用它减少迷路，老师用它减少重复解释，LLM 用它把每次有价值的回答沉淀回长期 wiki。

## 后续问题

- 学生第一次使用时，是否需要一页更短的“一周上手路线”？
- 是否需要为老师建立一页“备课工作流”？