# How to Do Great Work — 可执行方法论 Skill 包

把 Paul Graham 长文《How to Do Great Work》蒸馏为 4 个可被 AI 助手调用的技能入口。由「仓颉」v2.5 以 pack 形态从同一 Bundle 编译，四个入口意图互斥，可分别触发。

> 来源：Paul Graham, *How to Do Great Work*（paulgraham.com/greatwork.html）。原文版权归作者所有。本仓库只含观点蒸馏与方法论重构，不含原文全文，供学习研究使用。

## 包含的技能

| 目录 | 用途 | 典型触发 |
|---|---|---|
| `greatwork-direction` | 选对方向 | "该做什么方向""这两个选择很纠结""喜欢的领域别人觉得无聊" |
| `greatwork-upwind` | 保持上风：推进与节奏 | "要不要写详细路线图""项目迟迟没启动""先做 MVP 还是全量" |
| `greatwork-friction` | 抵御摩擦：士气与认错 | "投入太多舍不得推翻""泄气了""因面子不肯认错" |
| `cangjie-how-to-do-great-work` | 来源路由入口 | "PG 原文里关于 X 怎么说"、需引用原文或作者局限 |

## 安装

将四个技能目录复制到 WorkBuddy 用户级技能目录：

```bash
cp -r greatwork-direction greatwork-upwind greatwork-friction cangjie-how-to-do-great-work ~/.workbuddy/skills/
```

复制后即可使用；若宿主未刷新技能清单，重启会话一次。

## 调用说明

技能按意图匹配自动触发，也可在提问时直接点名。分工互斥：

- 选方向 → `greatwork-direction`
- 选定后怎么推进 → `greatwork-upwind`
- 泄气 / 认错 / 舍不得删 → `greatwork-friction`
- 原文溯源与作者局限 → `cangjie-how-to-do-great-work`

## 验证状态

- 触发评测：3 个技能盲测，24/24 命中预期，F1 1.000（runs=1，每技能 8 条样本）。
- 输出评测：机械断言带卡 95.0% / 裸答 20.0%；两轮独立盲评裸答 11:1 胜出。差异主因是评测任务强制照搬完整步骤，此处如实记录，不作质量结论。评测明细保留在构建方内部，未随本包发布。

## 构建信息

- 编译器：cangjie-tools v2.5.0，pack 变体
- Bundle：`bundle.how-to-do-great-work`
- `BUILD_MANIFEST.json`：发布文件哈希清单（用于核验文件完整性）
- `capability-destinations.json`：能力去向映射

## 许可

本仓库中的蒸馏与方法论重构内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)（署名-非商业-相同方式共享 4.0 国际）许可：在署名、非商业使用、且衍生作品采用相同许可的前提下，允许复制、修改与再分发。

该许可**不适用于** Paul Graham 的原文《How to Do Great Work》——原文的一切权利归作者所有，本仓库不含原文全文。如需引用原文或进行商业使用，请另行取得作者授权。
