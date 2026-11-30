# 自然语言处理小组作业 · 剧本杀生成 Skill

本项目使用第 15 组主题 **Duty Rota / Unknown Number / One Person Too Many**，目标是让通用指令模型根据人数、场景和基调生成可直接主持的游戏。课程要求和评分细则见[作业题面](Jubensha.md)。

## 目前进度

**已完成 Skill v0.1 和第一种输入的生成测试，正在积累 Q6 评估材料。** 四人夜间渡轮测试已保存[完整输入](runs/v0.1/01-ferry/input.md)与[首次输出《请五号听完》](runs/v0.1/01-ferry/game.md)。本次输出来自已有项目上下文的对话，尚未真人试玩。仓库另有[同输入两版本的对比评审](reviews/ferry-comparison.md)，版本 A 全文尚未归档。两个版本仍只计一种测试输入。

| 材料 | 用途与状态 |
|---|---|
| [SKILL.md v0.1](jubensha-generation/SKILL.md) | 当前可运行版本。将该文件与一份符合输入契约的输入一起交给模型即可。 |
| [推进流程](docs/workflow.md) | 分工、六个阶段及交付物。 |
| [观测站统一时间线](docs/observatory/timeline.md) | 五人写实悬疑示例的设计草案，记录事实、痕迹及发放轮次。 |
| [观测站证据与终局](docs/observatory/evidence-and-endings.md) | 同一示例的推理和个人目标设计草案。两份材料均保留在 Skill 目录之外。 |

**下一步**用 v0.1 测试第二种合法输入，之后补足至少三种有实质差异的输入。保留实际失败、对应修订和复测结果。待完成的正式提交项包括 Q1–Q7 报告，以及最终版 Skill 对最终输入生成的完整游戏。
