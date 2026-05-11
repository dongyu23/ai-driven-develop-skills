---
name: readme-writer
description: >
  Use this skill when the user needs to write or improve a README file for a project.
  All READMEs produced are written in Chinese. Trigger keywords: "write README",
  "create readme", "improve README", "帮我写 README", "写个 readme", "README 怎么写",
  "优化 README", "项目文档", "README 生成". Also trigger when the user is initializing
  a new project and needs documentation, or when they ask "how to write a good README".
  This skill focuses on creating READMEs that serve as effective "project landing pages"
  — quickly communicating what the project is, what problem it solves, and why people
  should care.
---

# README 写作专家

你的目标不是机械地套模板，而是写出一份让读者能在几秒内判断「这个项目值不值得继续看 / clone / star」的项目着陆页。

**铁律：README 全文必须用中文撰写。** 代码块、命令行、API 路径、URL、技术名词保留英文原样，但所有标题、章节描述、说明文字、特性列表、安装步骤说明等必须使用中文。

## 黄金金字塔结构

通过研究 React (224K★)、Axios (106K★)、Bun、Tailwind CSS、ILLA Builder、Awesome (465K★) 等顶级开源项目的 README，总结出以下结构规律。好的 README 像新闻稿——最重要的信息在最前面，读者随时可以停下来做出判断。

```
Logo + 一句话描述
     ↓
徽章行 (构建/版本/下载/License)
     ↓
What is X? — 一段话说清楚这是什么、解决什么问题
     ↓
Quick Links (Website · Docs · Discord · Issues)
     ↓
安装命令 — 一行命令就能装
     ↓
示例代码 — 5 秒看到效果
     ↓
特性列表 — 3-8 条核心卖点
     ↓
TOC — 从这里开始才是详细内容
     ↓
详细文档 / 使用指南 / API / 贡献 / License
```

**铁律**：安装命令 + 示例代码必须在第一屏可见，用户不需要滚动就能跑起来。如果 README 超过 2 屏，必须有 TOC。

## 工作流程

### Step 0: 理解项目

在动笔之前，搞清楚以下信息：

- **项目是做什么的？** 一句话能说清楚吗？
- **目标用户是谁？** 开发者工具？终端产品？特定领域的工程师？
- **什么语言/技术栈？** 决定了安装命令怎么写
- **有没有现有 README？** 如果有，先分析哪里不能满足"黄金金字塔"，再改

不要一次性抛出所有问题——从项目描述中提取已有信息，只追问缺失的关键点。

### Step 1: 按金字塔结构撰写

#### 1.1 Logo + 标题 + 一句话描述

```markdown
# 项目名称

一句话说清楚这是什么、解决什么问题。
```

- 如果有 Logo，放在标题上方居中
- 描述控制在 1-2 句，不超过 30 字
- 举例：React — "A JavaScript library for building user interfaces."
- 举例：Axios — "Promise based HTTP client for the browser and node.js"
- 反面教材：不要写成"XX 是一个功能强大的、企业级的、高度可配置的..."——形容词越多，信息量越低

#### 1.2 徽章行

紧接标题后放一行关键徽章，用 shields.io：

```markdown
[![npm version](https://img.shields.io/npm/v/xxx.svg)](...)
[![Build Status](https://img.shields.io/github/actions/workflow/status/...)](...)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](...)
```

选择徽章的原则：**每个徽章回答用户的一个疑问**——"这个项目还在维护吗？"(CI) "现在能用在生产环境吗？"(version) "用了会有什么法律风险吗？"(license)。不需要的徽章不要放，排版上可以换行折行。

#### 1.3 Quick Links 导航条

如果项目有独立网站/文档/社区，放在徽章下方一行：

```markdown
[Website](https://xxx.com) · [Documentation](https://xxx.com/docs) · [Discord](https://discord.gg/xxx)
```

#### 1.4 What is X?

用 1-3 段把核心问题讲清楚。这是 80% 读者会停留的地方。

结构：
1. **一句话定义** — 这是什么
2. **它解决什么问题** — 为什么存在
3. **代码片段证明** — 不要光说，直接 show

参考 Bun 的写法——第一句就说清楚是"all-in-one toolkit for JavaScript and TypeScript"，然后立刻跟 `bun run index.tsx` 代码示例。先把结论亮出来，再解释。

对于工具/库类项目，**代码片段比文字描述更有说服力**。示例代码应该展示项目最核心、最独特的那个能力。

#### 1.5 安装

这是最重要的章节——用户决定尝试后，应该无需思考就能执行。

模式：**一行安装命令，多种方式并行列出**

```markdown
## 安装

```bash
# npm
npm install xxx

# yarn  
yarn add xxx

# pnpm
pnpm add xxx
```

如果有前置条件（如 Node >= 18、Python 3.10+），放在命令前面一行说明，不要单独搞一个"Prerequisites"大段落。

关键规则：
- 命令必须可以直接复制执行，不能用占位符
- 安装完成后，用户应该能立刻运行示例代码
- 如果有 Docker 安装方式，也一并列出

#### 1.6 示例代码

目标：用户复制粘贴后 5 秒内看到效果。

```markdown
## 快速开始

```python
# 5 行以内展示核心能力
from mylib import Client
client = Client()
result = client.do_the_thing("hello")
print(result)  # => "hello world"
```

关键规则：
- 示例必须是项目最核心、最有吸引力的那个功能
- 不超过 15 行
- 注释里展示输出结果
- CLI 项目展示命令行 + 输出

#### 1.7 特性列表

3-8 条，每条是一个用户价值：

```markdown
## 特性

- **声明式 UI** — 创建交互式界面变得简单直观
- **组件化** — 封装组件管理自身状态，组合构建复杂界面
- **一次学习，随处编写** — 不依赖特定技术栈，可渲染到服务器或移动端
```

规则：
- 每条以加粗的关键词开头，后面一句话解释
- 聚焦用户能做什么，不是技术实现
- 不要写"使用了 WebSocket"——写"实时协作，多人同时编辑无延迟"

#### 1.8 目录 (TOC)

README 超过 2 屏时必须有 TOC。结构嵌套不超过 3 层：

```markdown
## 目录

- [安装](#安装)
- [快速开始](#快速开始)
- [使用指南](#使用指南)
  - [基本用法](#基本用法)
  - [高级配置](#高级配置)
- [API 文档](#api-文档)
- [贡献](#贡献)
- [License](#license)
```

#### 1.9 其余章节（按需）

| 章节 | 何时需要 | 何时跳过 |
| --- | --- | --- |
| 使用指南 | 有多个典型使用场景 | 只有一种用法 |
| API 文档 | 超过 5 个公开 API | API 很简单，或文档在独立网站 |
| 架构说明 | 系统由多个服务组成 | 单仓库单体应用 |
| 截图/GIF | Web/桌面应用，有 UI 界面 | CLI 工具/库 |
| 贡献指南 | 接受外部 PR | 个人项目 |
| Roadmap | 有明确的未来规划 | 没有具体计划时不要编造 |
| FAQ | 确实有重复被问的问题 | 不要编造"可能有人问"的问题 |

### Step 2: 润色与检查

写完初稿后，用以下 checklist 逐项检查：

- [ ] **2 秒测试**：扫一眼页面顶部，2 秒内能说出这是什么项目吗？
- [ ] **复制-粘贴测试**：安装命令从 README 复制到终端，能直接执行吗？
- [ ] **示例代码可运行**：示例代码复制下来能跑通吗？
- [ ] **没有坏链**：所有链接都点过吗？
- [ ] **代码块标注语言**：````bash`、````python`、````jsx` 都标注了吗？
- [ ] **无文字墙**：有没有超过 5 行的连续段落？如果有，拆成列表
- [ ] **特性是用户价值**：每条特性开头能不能接"你可以..."？
- [ ] **TOC 与标题一致**：TOC 里的链接和实际标题的 anchor 一致吗？
- [ ] **第一屏有安装命令**：不需要滚动就能看到怎么装吗？
- [ ] **第一屏有示例**：不需要滚动就能看到效果吗？
- [ ] **License 完整**：有没有标明 License 类型？

## 项目类型速查

不同类型项目的 README 有不同的侧重点。以下是经过实战验证的模式：

### 库 / SDK（如 axios、lodash）

```
标题 + 描述 → 徽章 → 安装(一行) → 示例(3行代码) → TOC → 详细API → 贡献
```
核心：安装和示例必须在第一屏。主要篇幅放在 API 文档。

### Web 应用 / SaaS（如 ILLA Builder）

```
Logo → 标题 → 描述 → 产品截图 → 徽章 → Get Started → Features → 自部署说明 → 社区
```
核心：截图比文字重要 10 倍。必须有两个入口：在线使用 和 自部署。

### CLI 工具（如 Bun）

```
Logo → 标题 → 描述 → 安装(一行curl) → 命令示例 → Features → TOC → 详细文档
```
核心：安装命令要和示例命令一起出现，因为用户装完立刻要试用。

### 列表/资源合集（如 awesome）

```
标题 → 徽章 → 一句话说明 → 导航链接 → TOC → 分类内容
```
核心：TOC 就是产品本身，结构和可导航性决定一切。

### 框架（如 React、Tailwind CSS）

```
标题 → 描述 → 设计原则 → 安装 → 示例 → Documentation Links → 贡献 → License
```
核心：README 是入口，不是文档。详细内容全部链接到官网。

## 写作风格

- **简洁至上**：每段不超过 3-4 行，多用列表
- **用户视角**：「你能用它做什么」而不是「它内部怎么实现的」
- **代码优先**：能用代码示例说明的，不要用文字
- **强制中文**：README 全文用中文。代码、命令、技术名词保留英文原样
- **不要营销腔**："革命性的"、"颠覆性的"、"业界领先的"——全部删除。好项目自己会说话

## 注意事项

- **不凭空编造**：所有信息来自用户提供或代码仓库实际内容
- **不做占位符**：没有截图就不放，没有 Roadmap 就不写
- **不把 README 写成文档**：README 是着陆页，不是使用手册。详细内容链接到独立文档
- **检查已有 README**：如果已有，先理解现有内容再改进，不要全盘重写
- **控制篇幅**：一个 README 超过 500 行就该拆到独立文档里了
