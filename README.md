# 自然语言处理小组作业 · 剧本杀生成 Skill

主题为 **Set 15 — Duty Rota / Unknown Number / One Person Too Many**。[作业要求](Jubensha.md)与[分工及推进流程](docs/workflow.md)。

## 提交材料索引

1. [英文小组报告（Q1–Q7）](docs/report.md)
2. [完整 Skill 目录](jubensha-generation/)，其中只有 SKILL.md。
3. 五人写实悬疑观测站的[完整请求（含篇幅指令）](runs/v0.2/03-observatory/full-request.txt)和[生成游戏](runs/v0.2/03-observatory/game.md)。

## 生成与评估记录

| 版本 | 场景 | 文件 |
|---|---|---|
| [v0.1 基线](runs/v0.1/SKILL.md) | 四人渡轮，温情剧情 | [输入](runs/v0.1/01-ferry/input.md) · [《请五号听完》](runs/v0.1/01-ferry/game.md) · [用户确认的 Argon 版本《白鸥号最后的夜航》](runs/v0.1/01-ferry/argon-game.md) |
| [v0.2](jubensha-generation/SKILL.md) | 四人渡轮复测 | [输入、原始生成和响应元数据](runs/v0.2/01-ferry/) |
| v0.2 | 六人动物园，轻喜剧 | [输入、原始生成和响应元数据](runs/v0.2/02-zoo/) |
| v0.2 | 五人观测站，写实悬疑 | [输入、原始生成和响应元数据](runs/v0.2/03-observatory/) |

[用户确认的 Argon 对比评审](reviews/argon-comparison.md)仅作评审意见；实验判断与限制见报告 Q6。早前的 Gemini 评审已停用。观测站[时间线](docs/observatory/timeline.md)和[结局草案](docs/observatory/evidence-and-endings.md)是选题开发材料。三次评估用同一份 Skill、统一篇幅指令及各自的输入，均由网关返回 Argon 模型标识。动物园目录另存了同一输入的流式重试输出，未计为第四种输入。仓库记录文本评估，尚未进行真人试玩。

