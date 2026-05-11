# AI 驱动开发技能集

一套覆盖软件工程全生命周期的 Claude Code Skills——从想法到上线，每一步都有结构化的工作流引导。

## 这是什么

在 AI 辅助编程中，最大的问题不是"AI 不会写代码"，而是**人不知道在什么时候让 AI 做什么、做到什么程度、如何验证结果**。

这个项目把软件工程的六个关键阶段提炼为 6 个 Claude Code Skill，每个 Skill 定义了清晰的触发条件、工作流程、验收标准。它们不是替你写代码，而是引导你和 AI 在正确的阶段做正确的事。

**和直接用 Claude Code 的区别**：裸用 Claude Code 你每次都要从头描述工作流，而 Skills 内置了经过验证的步骤约束——你只需要说"实现 XX 模块"，Skill 会自动按建模→拆解→前后端→验收的流程推进。

## 六个技能

| 技能 | 所处阶段 | 一句话 |
| --- | --- | --- |
| `prd-generator` | 产品定义 | 引导你把项目边界、架构、规范在写代码前一次性想清楚 |
| `engineering-setup` | 工程搭建 | 以 CLAUDE.md 为输入，分步生成可运行的项目骨架 |
| `module-developer` | 业务开发 | 先建模再拆解，把业务概念从数据结构完整交付到前端 |
| `capability-extender` | 能力扩展 | 在不动旧功能的前提下，把陌生新能力安全嵌入现有系统 |
| `delivery-pipeline` | 测试与部署 | 覆盖单元测试、集成测试、容器化、监控告警的完整交付 |
| `readme-writer` | 项目文档 | 生成让读者几秒内判断项目是否值得关注的项目着陆页 |

## 核心设计原则

- **AI 辅助，人做决策** — AI 负责调研、生成、对比方案；人拍板约束、取舍、架构决策
- **分步验收，不一次性生成** — 每步可 review，偏差即时修正，规范沉淀回 CLAUDE.md
- **旧功能不破坏，新能力逐步加** — 改动范围圈死，不做"顺手重构"
- **每个 Skill 是一个路由，不是一份长文档** — 按用户意图自动加载对应流程，不堆砌信息

## 安装到 Claude Code

```bash
# 克隆仓库
git clone https://github.com/JinZihan/ai-driven-develop-skills.git

# 将技能注册到 Claude Code（两种方式）
# 方式一：复制到用户级 skills 目录
cp -r ai-driven-develop-skills/* ~/.claude/skills/

# 方式二：在项目中创建符号链接
ln -s "$(pwd)/ai-driven-develop-skills/prd-generator" .claude/skills/prd-generator
ln -s "$(pwd)/ai-driven-develop-skills/engineering-setup" .claude/skills/engineering-setup
# ... 以此类推
```

安装后，Claude Code 会自动识别这些 Skill。当你触发对应场景时，Skill 会自动加载。

## 使用方式

不需要手动调用 Skill，直接描述你的意图即可触发：

- "我想做一个多人协作的白板工具，还没想清楚具体功能" → 自动触发 `prd-generator`
- "基于 CLAUDE.md 搭一个项目骨架" → 自动触发 `engineering-setup`
- "实现用户认证模块" → 自动触发 `module-developer`
- "系统怎么接入 WebSocket 实时通知" → 自动触发 `capability-extender`
- "给这个模块加单元测试" 或 "准备部署上线" → 自动触发 `delivery-pipeline`
- "帮我写个 README" → 自动触发 `readme-writer`

## 所需环境

- [Claude Code](https://claude.ai/code) CLI 或 IDE 扩展
- 部分 Skill（如 `delivery-pipeline`）依赖 Docker、pytest 等工具，按需安装

## License

MIT
