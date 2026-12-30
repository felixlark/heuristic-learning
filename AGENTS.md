# Heuristic Learning Repo Guidance

按[团队接单规则](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#直接交办准入与执行身份绑定)核原案、授权和暂停。独立新目标一案一名新专员，补证退修沿原案。秘书直连专员，决定与成果按原案 C1–C5 读回。跨线程按[角色矩阵](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#a2a-角色矩阵)优先原生 Queue，忙碌或未知必须排队，仅确认空闲可直接启动。

按事项查[九部门入口速查](https://github.com/smart-shadow/Cabinet/blob/main/data/department-skill-catalog.md#九部门入口速查)。工程从 Development 进入，实施前读 professional-engineering-baseline，再按需加载 GSE。各功能独立使用 Codex Worktree 和 PR，仅互斥实际冲突写入。编辑前核 git status，保留在途改动，不清理历史资源，未知先对账，按授权交付并实测。

涉及 iPhone／iPad 真机时，先读[真机测试与证据](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#ios-真机测试入口)。只用 Ghosthand，故障不回退 UI 自动化，模拟器不替代真机。

**交付与验收**　用独立样本检验学习结果，说明基线、差异和失败条件。

- This repository is a Chinese research/course repo for Heuristic Learning, not an EasyVibe fork with unchanged content.
- Reuse EasyVibe's VitePress/course structure, but keep public copy, metadata, examples, and README focused on Heuristic Learning.
- Every theory page should point to a runnable example, case study, or source reference.
- Every example must have a short command and a test path. Prefer small, readable code over heavy dependencies.
- Treat Jiayi Weng's `learning-beyond-gradients` article/repo as the highest-signal public source, but phrase unvalidated claims as research hypotheses.
- X/Twitter cases should be integrated into the main learning flow once retrieved through `ft` or supported X API tooling.
- Do not commit generated VitePress build output under `docs/.vitepress/dist`.

## 当前执行基线

- 模型路由不扩大数据授权。私有 GitHub、设备、客户和个人敏感数据只在入口实际解析到获准 DeepSeek 上游时使用。
- 只有不可逆动作、外部授权、本人认证或答案决定整个后续路径时，才暂停受影响部分。不得自答、假定选项或因等待立即结束任务。
- 设置、配置保存、自然运行和业务验收分别取证。未读回实际 `model`、`provider` 和 `effort` 时，以 unknown 记录，不凭规则文本宣称配置已生效。
- 第三方署名、许可和真实引用保持原样。公开内容及元数据按当前公开身份核验规则检查。

## 项目合同

- **项目目标**：建立 Heuristic Learning 的可验证研究表述、案例与方法，并将可运行课程工程保留在独立规范仓。科研事实以 [Research #11](https://github.com/smart-shadow/Research/issues/11) 为准。
- **项目 Issue 入口**：研究种子、选题和交付验收使用 Research #11；工程缺陷和产品改动由该原案分流到规范仓 Issue 或 PR。
- **验收门**：理论页须连接可运行例子、案例或来源；例子有命令和测试路径；未验证主张标为假设。科研文稿须区分来源、结论与未知，并经 PR 和结果负责人核验。
- **发布与运行责任**：课程站点和技术发布由项目结果负责人执行既定构建、检查、部署与真实入口验收。不得提交生成目录。
- **暂停与恢复**：恢复工作前读取原 Issue、最新制度和当前 writer；未知副作用先对账。本规则不启动后台调度、不恢复已停例程。
- **用户升级边界**：费用、外部发表、生产发布、权限扩大、非授权数据、不可逆动作或需要本人取舍的事项回原 Issue 说明事实、选项和影响。

## 限制类改动规则

1. 新增或调小任何上限、槽位、名额、闸门、门槛、退避（包括并发数、负载准入、超时退避等）时，PR 正文须单列「新增限制」一节，写明位置、默认值和依据。此类改动不得绕过 PR 直接进入 main。
2. 资源类参数默认不限、只观测；确需限制时须通过显式配置开启，不得在代码中写死最大值。外部硬限制（如外部接口限流、部署锁）须在注释中写明来源。
研究事项沿用 Research #11。专员用来源、案例或可运行示例支持结论，记录命令、测试路径和实测结果。秘书按原 Issue 核对证据，并区分规则已保存、事件实际送达和业务验收。

在原案授权范围内，核学习实验、评估和复现。

手工暂停 manual_hold 优先，保留原因、时间和操作者。Pin、页面恢复和重复消息不能覆盖或清除暂停。manual_hold 为 unknown 或登记不完整时不创建、不恢复 heartbeat。Codex Plus 不保存凭据，不直接修改 automation 文件。不恢复旧心跳。

SmartShadow 自然触发本组织巡检时，当轮主管按[主管巡检与上报条件](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#a40-巡检与秘书逐案接办)履职，逐项核对本根[主管巡检点](主管巡检点.md)。
