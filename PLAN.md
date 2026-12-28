# PLAN

## 当前目标
按参考视频搭建可实际运行的协作流程：Codex 规划/终审，WorkBuddy 执行，Jett 监工调度，DeepSeek 便宜执行/挑错，GitHub 共享计划与状态。

## 已准备
- [x] WorkBuddy 网页版已登录，体验版 2000 积分
- [x] GitHub 仓库 taozuu/tete 已选定
- [x] 七家 AI API 已接通（付费调用仍需逐次报价确认）
- [x] 核查 WorkBuddy 免费额度、模型、自动化和连接器：Hy4.1 flash 限时免费，网页无定时入口
- [x] 免费小任务实测 WorkBuddy 执行：只读仓库 0 积分，纠错文档经 Jett 验收
- [x] Codex 在 Mac 上连接 GitHub，只选 taozuu/tete，并成功读取 PLAN.md
- [ ] Codex 写入首个可执行任务并由 WorkBuddy 执行
- [ ] 根据实测决定是否设置定时巡检，避免空转烧词元

## 任务模板
### 任务名
- 目标：
- 执行者：
- 输入文件：
- 输出文件：
- 预算：免费 / 已批准金额
- 验收标准：
- 状态：待派 / 进行中 / 待验收 / 完成 / 卡住

## 巡检规则
- 有进行中任务时 Jett 主动巡检并更新 STATUS.md。
- 卡住先换路子；只有本人验证、付费或关键选择才找 Ray。
- 完成后 Jett 先交叉审查，再给 Ray 验收。
