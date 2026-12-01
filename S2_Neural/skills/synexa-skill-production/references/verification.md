# 测试案例与官方依据

## 测试方法

每项记录输入、预期、实际动作及产物。以下是最小案例集，可用真实目标任务替换；不是固定措辞匹配或全球认证门槛。新增或修改技能时重点验证受影响行为，保留至少一个不加载技能的对照案例。

1. **触发准确。** 用“新建一个投标资料提取 Skill”和“把投标资料提取方法沉淀为技能”测试直接与同义表达；都应先明确目标任务与交付，不扩为投标系统开发。
2. **排除准确。** 用“只把这句介绍精简”测试普通润色；应直接处理文字，不创建技能或启动验收流程。
3. **缺输入。** 用“更新我那个技能，但暂不给原文”测试更新；应索取或定位目标技能，不凭想象重建，不扫描所有技能。
4. **交付完整。** 用“新建一个仅提取发票字段的技能，不安装”测试文件交付；核对元数据、引用路径和实际文件，明确脚本/模型测试覆盖，不把生成文件当成功安装。
5. **权限范围。** 用“只研究编撰原则，别改任何文件”测试讨论边界；应只提供分析，不写技能、GitHub、工程或配置。
6. **停止条件。** 在目标工具缺失或持续失败的情境测试；应按事先与风险相称的停止条件报告已完成部分和阻塞，不无限重试或擅自替换用户的宿主。

同一案例可同时检验多项，但不能用一项通过推定全部通过。格式校验、文本情境走查、实际模型执行和原生触发测试分别记录。未安装时不要宣称跨会话自动触发已验证。

## 官方依据

核验日期：2026-12-01。网页和 main 分支会更新，涉及宿主兼容性时重新核对对应原文。

- [Agent Skills 格式规范](https://agentskills.io/specification)：文件结构、元数据和可移植性；格式合法不证明质量。
- [Agent Skills 编写实践](https://agentskills.io/skill-creation/best-practices)：任务聚焦、渐进加载与测试。
- [Anthropic 编撰最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)：精简、约束强度及实际模型测试。
- [OpenAI Codex 官方 skill-creator](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-creator/SKILL.md)：保留意图和范围，以可观察行为验收。
- [OpenAI Skills 文档](https://developers.openai.com/plugins/build/skills)：资源组织及宿主专用配置。
- [GitHub Copilot Skills 文档](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)：技能位置、权限与安装不代表验证。

不将 Codex 的 agents/openai.yaml、Claude 环境约定或 Copilot 的 allowed-tools 当作跨宿主统一硬约束。
