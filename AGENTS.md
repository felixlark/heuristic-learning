# Heuristic Learning Repo Guidance

按[团队接单规则](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#直接交办准入与执行身份绑定)核原案、授权和暂停。独立新目标一案一名新专员，补证退修沿原案。秘书直连专员，决定与成果按原案 C1–C5 读回。跨线程按[角色矩阵](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#a2a-角色矩阵)优先原生 Queue，忙碌或未知必须排队，仅确认空闲可直接启动。

按事项查[九部门入口速查](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#项目组采用部门-skill)。工程从 Development 进入，实施前读 professional-engineering-baseline，再按需加载 GSE。各功能独立使用 Codex Worktree 和 PR，仅互斥实际冲突写入。编辑前核 git status，保留在途改动和历史资源，未知先对账，按授权交付并实测。

涉及 iPhone／iPad 真机时，先读[真机测试与证据](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#ios-真机测试入口)。真机操作只用 Ghosthand。故障时记录阻塞，入口恢复后仍用 Ghosthand 补验。UI 自动化仅限模拟环境，真机结论须有真实设备证据。

**交付与验收**　用独立样本检验学习结果，说明基线、差异和失败条件。

- This repository is a Chinese research/course repo for Heuristic Learning, not an EasyVibe fork with unchanged content.
- Reuse EasyVibe's VitePress/course structure, but keep public copy, metadata, examples, and README focused on Heuristic Learning.
- Every theory page should point to a runnable example, case study, or source reference.
- Every example must have a short command and a test path. Prefer small, readable code over heavy dependencies.
- Treat Jiayi Weng's `learning-beyond-gradients` article/repo as the highest-signal public source, but phrase unvalidated claims as research hypotheses.
- X/Twitter cases should be integrated into the main learning flow once retrieved through `ft` or supported X API tooling.
- Do not commit generated VitePress build output under `docs/.vitepress/dist`.

## 当前执行基线

- 模型路由沿用原数据授权范围。私有 GitHub、设备、客户和个人敏感数据只在入口实际解析到获准 DeepSeek 上游时使用。
- 仅在动作执行后无法撤销、需外部授权、需本人认证或答案决定整个后续路径时，暂停受影响的部分。待答期间保留选项原状，继续独立可办的工作，收到本人明确答复后才按所选路径办理。
- 设置、配置保存、自然运行和业务验收分别取证。以实际读回的 `model`、`provider` 和 `effort` 核定配置是否生效，任一项缺少读回证据时记 unknown。
- 第三方署名、许可和真实引用保持原样。公开内容及元数据按当前公开身份核验规则检查。

## 项目合同

- **项目目标**：建立 Heuristic Learning 的可验证研究表述、案例与方法，并将可运行课程工程保留在独立规范仓。科研事实以 [Research #11](https://github.com/smart-shadow/Research/issues/11) 为准。
- **项目 Issue 入口**：研究种子、选题和交付验收使用 Research #11；工程缺陷和产品改动由该原案分流到规范仓 Issue 或 PR。
- **验收门**：理论页须连接可运行例子、案例或来源；例子有命令和测试路径；未验证主张标为假设。科研文稿须区分来源、结论与未知，并经 PR 和结果负责人核验。
- **发布与运行责任**：课程站点和技术发布由项目结果负责人执行既定构建、检查、部署与真实入口验收。生成目录仅作构建输出，提交前核实变更清单已排除全部生成目录。
- **暂停与恢复**：恢复工作前读取原 Issue、最新制度和当前 writer；未知副作用先对账。后台调度保持原启停状态，已停例程继续停用。
- **用户升级边界**：费用、外部发表、生产发布、权限扩大、授权范围外的数据、执行后无法撤销的动作或需要本人取舍的事项回原 Issue 说明事实、选项和影响。

## 限制类改动规则

1. 新增或调小任何上限、槽位、名额、闸门、门槛、退避（包括并发数、负载准入、超时退避等）时，PR 正文须单列「新增限制」一节，写明位置、默认值和依据。此类改动仅通过 PR 合并进入 main。
2. 资源类参数默认只观测，保持无上限。确需限制时，必须通过显式配置开启，最大值只从配置读取。外部硬限制（如外部接口限流、部署锁）须在注释中写明来源。
研究事项沿用 Research #11。专员用来源、案例或可运行示例支持结论，记录命令、测试路径和实测结果。秘书按原 Issue 核对证据，并区分规则已保存、事件实际送达和业务验收。

在原案授权范围内，核学习实验、评估和复现。

手工暂停 manual_hold 优先，保留原因、时间和操作者。Pin、页面恢复和重复消息均须保持原暂停状态及记录。manual_hold 为 unknown 或登记有缺项时，冻结 heartbeat 的创建和恢复。旧心跳保持停用。凭据由受支持的安全存储管理，Codex Plus 仅使用授权引用，凭据留存量为零。automation 文件只经正式管理入口维护，Codex Plus 直接写入 automation 文件的次数须为零。

SmartShadow 自然触发本组织巡检时，当轮主管按[主管巡检与上报条件](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#a40-巡检与秘书逐案接办)履职，逐项核对本根[主管巡检点](#主管巡检点)。

## 主管巡检点

### heuristic-learning 巡检点

SmartShadow 错峰巡检时，本组织主管按[主管巡检与上报条件](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#a40-巡检与秘书逐案接办)核对以下专项，在组织内办理、复验并回原案。

#### 专项核查

核独立样本、基线版本与可复现差异。分列未覆盖输入和失败条件，避免用训练结果代替独立验证。
