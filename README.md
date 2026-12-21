# choumian-skills

愁小眠的 AI 技能库：公众号「对愁夜眠」文章中沉淀的可复用 skills。

<img src="assets/wechat-qrcode.jpg" width="180" alt="公众号「对愁夜眠」关注二维码">

微信扫码关注公众号「对愁夜眠」（ID：duicym），新文章和新 skill 同步更新。

每篇文章里具体可照做的提示词模板与工作流，会打包成一个 skill 放在 `skills/` 下，包含触发场景、完整提示词、做法步骤和注意事项。复制提示词改掉括号里的内容即可使用。

## Skills 目录

| Skill | 用途 | 出处文章 |
|---|---|---|
| [long-task-delegation](skills/long-task-delegation/SKILL.md) | 把长任务交给 AI 前的五条规矩：验收、自检、权限、止损、留痕 | [《GPT-6.3 Astra：从发布到降智，只用了几天？》](https://mp.weixin.qq.com/s/NKVwqnp4HDUzKP1678vKVA) 2026-12-15 |
| [attention-plan-20min](skills/attention-plan-20min/SKILL.md) | 每天 20 分钟注意力日常训练计划：动一动+练一练+记一记，一周复盘调整 | [《孩子写作业坐不住？用 AI 排一份 20 分钟注意力训练计划》](https://mp.weixin.qq.com/s/XnZKNJx9LFH1c8sRZHcbhw) 2026-12-16 |
| [parallel-task-lines](skills/parallel-task-lines/SKILL.md) | 把任务拆成互不等待的并行线，worktree 隔离多个编程 Agent，逐条验收 | [《编程 Agent 并行开工：不是多开窗口，是拆任务线》](https://mp.weixin.qq.com/s/5f4Zq9yP1Qp5S9S4vKk7gQ) 2026-12-18 |
| [sleep-review-7day](skills/sleep-review-7day/SKILL.md) | 七天一行式记录+AI 复盘，排查光照、咖啡因、午睡，下周只改一个变量 | [《上班族冬天越睡越累？用 AI 做睡眠复盘》](https://mp.weixin.qq.com/s/VFu29j4Tu7XFI_K-OiuYug) 2026-12-18 |
| [error-attribution-checklist](skills/error-attribution-checklist/SKILL.md) | 数学粗心先归因：五种错分拣+交卷前三条检查清单 | [《小学家长注意：数学总粗心，用 AI 做错题归因和检查清单》](https://mp.weixin.qq.com/s/apvzEueRqXiDAWc8zQ6ClQ) 2026-12-19 |
| [proactive-agent-delegation](skills/proactive-agent-delegation/SKILL.md) | 主动式智能体三道闸门：只读、草稿、批准后发送，附委托提示词 | [《Claude Duet取消候补：主动式工作智能体来了》](https://mp.weixin.qq.com/s/XwC9OewkryV2RSgaz6BVxQ) 2026-12-19 |
| [sedentary-break-plan](skills/sedentary-break-plan/SKILL.md) | 久坐打断排班：每30分钟走2分钟绑日程锚点，饭后走10分钟 | [《久坐腰背酸？用AI排提醒和饭后步行计划》](https://mp.weixin.qq.com/s/2rjganYdOk2JrcA8O_PnMA) 2026-12-21 |

## 使用方式

- 直接复制 SKILL.md 里的提示词模板，替换括号内容后发给任意 AI 助手。
- 支持 Agent Skills 的工具可把整个 skill 目录放进其 skills 路径自动加载。
