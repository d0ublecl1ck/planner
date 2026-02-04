# planner (Codex Skill)

把模糊或复杂需求转成可执行的实现计划：按依赖顺序拆分步骤，标注风险与验证方式，并提供测试策略与验收标准。

## 适用场景

- 新功能开发，需要明确步骤、依赖、里程碑
- 大型重构，需要降低风险并支持增量交付
- 涉及多模块/多包修改，需要减少上下文切换并保证可验证

## 快速使用

- `Use $planner to produce a step-by-step implementation plan with dependencies, risks, and a testing strategy.`

## 文件结构

- `SKILL.md`：核心输出格式与规划流程
- `references/planner.md`：计划模板与检查清单
- `agents/openai.yaml`：UI 元数据（可选）

## 安装

- 放置到：`~/.codex/skills/planner/`
- 必要时重启 Codex

