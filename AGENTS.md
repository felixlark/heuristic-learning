# Heuristic Learning Repo Guidance

## 岗位分工

- **主管** 每轮在新会话中核对本仓看板、原案进展、待决事项和验收证据。核学习实验、评估和复现。 简报标明变化、风险和原案链接。保留暂停与原承办人，历史会话仅供查证。
- **专员** 在原案授权范围办理具体任务，核实交付结果，记录证据、未验项和阻塞。共享现场由一人写入。


**交付与验收**　用独立样本检验学习结果，说明基线、差异和失败条件。

主管说明目标、交付物、验收场景、授权边界和原承办人，复用仍有效的证据。专员自主选择方法，遇到失败先查因、修正并复验，回报实测结果和未验项。主管对照原需求验收，只退回有具体影响的问题。保留原写入权和暂停状态。 涉及历史办公室岗位的条款按现行团队规则办理，不再向已撤销岗位派工。

## 团队职位与制度源

- 本项目以**主管**负责技术方案、专员分工和交付闭环，**专员**负责具体实现、测试与成果证据。实际线程、工作根、权限、模型和已绑定主 Issue 依正式运行入口与原事项核实。
- 用户与 **ChatGPT 办公室**的主管（Bot）／专员讨论目标、取舍和跨组织事项；GitHub Issue／PR 承载正式公文，本项目内部按已授权范围使用 A2A。
- 团队共用制度：[Cabinet/TEAM.md](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md)；版本采用：[六、制度与跨端同步](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#六制度与跨端同步)和 [12.4 制度与跨端同步](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#124-制度与跨端同步)。本项目根 `AGENTS.md` 是专业规则正本。

- This repository is a Chinese research/course repo for Heuristic Learning, not an EasyVibe fork with unchanged content.
- Reuse EasyVibe's VitePress/course structure, but keep public copy, metadata, examples, and README focused on Heuristic Learning.
- Every theory page should point to a runnable example, case study, or source reference.
- Every example must have a short command and a test path. Prefer small, readable code over heavy dependencies.
- Treat Jiayi Weng's `learning-beyond-gradients` article/repo as the highest-signal public source, but phrase unvalidated claims as research hypotheses.
- X/Twitter cases should be integrated into the main learning flow once retrieved through `ft` or supported X API tooling.
- Do not commit generated VitePress build output under `docs/.vitepress/dist`.

## 当前执行基线

- 全团队所有 Codex 任务统一使用 DeepSeek V4.1 Flash 路由组 `auto/deepseek-v4.1-flash`。主管 High；专员、全局新任务及无专用角色档位 Max；sub-agent 继承父档，不配置其他模型 fallback。
- 模型路由不扩大数据授权。私有 GitHub、设备、客户和个人敏感数据只在入口实际解析到获准 DeepSeek 上游时使用。
- 已有 GitHub Issue 的团队事项需要用户决定业务、授权、范围、验收、返工、继续或暂停时，只在该 Issue 的「建议与选项」写清一个问题、推荐做法和 A／B／C 实际方案的各自影响及答复后动作。用户可勾选并确认，或在该 Issue 评论明确选择。主管和专员不在 Codex 任务线程使用 `request_user_input*`、Ask 卡或自由文本选项；已有 Issue 的补充办理依据、事实或凭证也沿原案。尚无 Issue 的纯问答和事实核实保留原对话，不因此强制建案；只有本人认证挑战或平台强制且无法在 Issue 完成的操作才使用即时交互。
- 未答旧卡只在唯一原 Issue 迁移一次，保留 `decision_key`、`fact_revision` 和 `return_to`；已答决定按真实选择继续，归属或结果未确认时保留 unknown，不视为默认选择。
- 只有不可逆动作、外部授权、本人认证或答案决定整个后续路径时，才暂停受影响部分。不得自答、假定选项或因等待立即结束任务。
- 设置、配置保存、自然运行和业务验收分别取证。未读回实际 `model`、`provider` 和 `effort` 时，以 unknown 记录，不凭规则文本宣称配置已生效。
- 保留现有 dirty checkout。编辑前检查 `git status`，不新建 worktree，不清理历史资源；在规范 checkout 串行写入并使用唯一 writer。
- 开发交付由原结果负责人连续完成相称检查、commit、push、PR、必要评审、合并和既定部署验收。普通 Codex 自动评审不是默认等待门，任务或仓库负责人明确要求的评审条件继续执行。
- 第三方署名、许可和真实引用保持原样。公开内容及元数据按当前公开身份核验规则检查。

## 项目合同

- **项目目标**：建立 Heuristic Learning 的可验证研究表述、案例与方法，并将可运行课程工程保留在独立规范仓。科研事实以 [Research #11](https://github.com/smart-shadow/Research/issues/11) 为准。
- **主管与专员**：主管依据真实项目主 Issue 统筹研究与工程交付，专员承办具体成果；当前指派和来源以正式组织登记与原 Issue 核实。
- **项目 Issue 入口**：研究种子、选题和交付验收使用 Research #11；工程缺陷和产品改动由该原案分流到规范仓 Issue 或 PR。
- **验收门**：理论页须连接可运行例子、案例或来源；例子有命令和测试路径；未验证主张标为假设。科研文稿须区分来源、结论与未知，并经 PR 和结果负责人核验。
- **发布与运行责任**：课程站点和技术发布由项目结果负责人执行既定构建、检查、部署与真实入口验收。不得提交生成目录。
- **暂停与恢复**：恢复工作前读取原 Issue、最新制度和当前 writer；未知副作用先对账。本规则不启动后台调度、不恢复已停例程。
- **用户升级边界**：费用、外部发表、生产发布、权限扩大、非授权数据、不可逆动作或需要本人取舍的事项回原 Issue 说明事实、选项和影响。

## 限制类改动规则

1. 新增或调小任何上限、槽位、名额、闸门、门槛、退避（包括并发数、负载准入、超时退避等）时，PR 正文须单列「新增限制」一节，写明位置、默认值和依据，经仓库负责人定稿后才可合并。此类改动不得绕过 PR 直接进入 main。
2. 资源类参数默认不限、只观测；确需限制时须通过显式配置开启，不得在代码中写死最大值。外部硬限制（如外部接口限流、部署锁）须在注释中写明来源。
## 项目主管与专员

本项目采用 [Cabinet 当前团队制度](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md)。唯一主管「主管｜heuristic-learning」接单、核对原 Issue 和现任写入者、分工并按原需求验收。每项实现工作在原 Issue 登记一名「专员 #编号｜事项」及其线程 ID；同一工作现场由一人写入。制度来件由主管核对原文及采用证据。暂停、待答事项沿用原决定，结果未知的操作先对账。

项目组主管不设定时心跳，现有项目心跳保持停用。收到用户交办、主管 Queue 来件、原 Issue／PR 进展或专员回件时，沿原案办理；不得因本规则更新恢复业务、项目调度或已暂停事项。

Agent 间 A2A 按接收方角色选择传输。发给主管的消息只走目标宿主 Codex Queue，省略 `--resume`，不打断当前回合。发给本组织已绑定专员的消息只走官方直投，例如 `send_message_to_thread`、Steer 或 Send now，允许打断，禁止改用 Queue。跨组织正式交办只发目标组织主管，不直发目标组织专员；本组织主管对该专员的首次派工、同事项续派、推进、结案和收尾均直投。

主管派工采用双写闭环。主管先在唯一 Issue 写清目标、来源、授权、交付物、验收条件、责任专员、唯一 writer、暂停、待答、unknown 和下一动作并读回；再向已绑定专员官方直投同版要求。A2A 正文必须带原 Issue 链接，并复述同版目标、交付物、验收条件、授权边界和返回要求。Issue 或 A2A 任一侧缺失、读回失败或内容冲突，都不称正式派工。

专员完成一轮、形成固定候选、遇到需要主管验收的阻塞或需要主管决定的事项时，先把结果、证据、固定 PR／commit head、测试、未验项和 next action 写回原 Issue 或 PR 并读回，再通过 Codex Queue 通知实际负责该任务的主管。完成回件必须带原案链接、当前阶段、固定 head、证据摘要、待办、unknown 和请主管执行的动作。Queue 入队只证明已入队，不证明主管已消费、验收或结案。

Issue／PR 是业务事实正本，A2A 只负责唤醒和交接，主管实际消费、验收和回写是验收层。不得用主管心跳、GitHub 自动提醒或“专员知道主管在看”替代完成 Queue；不得用 A2A 到达替代 GitHub 结果，也不得用 GitHub 有结果替代主管已收到完成回件。

主管完成原 Issue 写入并读回，再按接收方角色完成目标主管 Queue 入队或本组织专员官方直投回执后，立即从该交办返回。不要在同一回合等待 ACK、消费、开工、构建、安装、发布、设备验收或最终完成；实际后续由原 Issue／PR、专员回件或既有正式触发续办。

研究事项沿用 Research #11。专员用来源、案例或可运行示例支持结论，记录命令、测试路径和实测结果。主管按原 Issue 核对证据，并区分规则已保存、事件实际送达和业务验收。

## A2A/1 与 Issue 正文

- **A2A 适用范围。** A2A 只适用于通过 Queue、官方直投或其他跨线程入口，把消息实际投递到另一个 Agent 线程。Agent 在自己的线程、当前聊天或用户可见界面直接回显的回复按主管或专员汇报规则输出，不带 A2A 固定句或 `A2A/1` 尾。Issue 正文和评论是事实记录，按四段正文或相应业务模板写；同一内容另行投递到另一个 Agent 线程时才适用 A2A。用户消息、Issue 通知、自动提醒和主管简报不会因为被记录在 Issue／PR 中而变成 A2A。
- **A2A/1 机读尾。** 新 A2A 消息使用单行 `A2A/1 {JSON}`，放在固定句之后，作为最后一条非空行。正式派工、完成回件、卡点和结案必须带 `issue`，并写全 `intent`、`action`、`reply`。`intent=block` 还必须带 `blocker`。旧 `A2A|do|...` 尾巴继续可读，历史消息不批量改写。
- **A2A 紧凑五节。** 新 A2A 正文固定使用 `**结果摘要**`、`**固定候选**`、`**已完成**`、`**未完成与未知**`、`**下一步**` 五个加粗标题，按序各出现一次。每个标题独占一行且前后不留空行，每节只写一条普通内容行，不使用列表、引用块或表格。正文通篇不留空行，中文正文不使用英文标签代替五个中文标题，接口名、字段名、命令、错误码和链接放进行内代码。
- **A2A 结尾顺序。** `**下一步**` 的内容之后紧接固定句，下一行是 `**回复要求**`，再下一行只写一条带圈序号回复顺序，随后直接接单行 A2A/1 机读尾，中间不留空行。正式派工、完成回件、卡点和结案发送前，用固定版本检查器的 `--formal` 或 `--body-format compact` 校验，通过后才发送。旧 A2A 正文和旧尾巴继续可读，历史消息不批量改写。
- **Issue 四段正文。** 普通 Issue、`In progress`、`In review` 和 `Done` 前的正文固定使用 `### 原始消息`、`### 已完成`、`### 缺口与堵点`、`### 建议与选项`，按此顺序出现且不得增加第五段。`### 已完成` 只写这四个字。`Todo` 决策卡保留“用户意图／拟定方案／待决选项”三块模板，不套四段。
- **迁移边界。** 新建、更新和重写的 Issue 使用四段正文。现有 Issue 在各自下一次正文更新时迁移，不批量重写。Issue／PR 继续保存目标、授权、writer、暂停、证据和验收，A2A/1 只承载定位、动作和责任交接。

## Pin 驱动的心跳

- 项目组主管任务进入 Codex sidebar 的 Pinned 区时，Codex Plus 通过现有受管页面 CDP 投递带事实版本和幂等键的结构化任务。主管实际消费后，作为 Project 与 heartbeat 生命周期的唯一 writer，创建或复用一个本项目 Project，Status 固定为 `Backlog / Todo / In progress / In review / Done`，并通过官方 automation 入口创建或恢复本项目唯一 heartbeat。
- 多个受管窗口按并集判断。任一窗口仍 Pin 就保持 heartbeat 启用，`manual_hold` 继续优先。只有全部受管窗口明确 Unpin、观察覆盖完整且没有 `unknown` 时，才通过官方 automation 入口把已登记 heartbeat 置为 `PAUSED`。Unpin 不改 Project 五列、fields、views、cards、Issue、评论和 heartbeat 的 ID、target、rrule、prompt 或历史。
- 重复 Pin、页面重载、断线恢复和延迟消息沿用同一幂等键，不重复创建 Project、Issue、专员或 heartbeat。用户手工暂停时保留 `manual_hold` 及原因、时间和操作者，普通 Pin 不得覆盖或清除。`manual_hold=unknown` 或登记不完整时 fail closed，不恢复 heartbeat。
- 页面只观察 Pinned 区、核对项目组与主管线程身份并经受管 CDP 投递，不保存凭据、不直接修改 automation 文件、不代建 Project、Issue、专员或 heartbeat。投递、主管消费、Project 创建或复用、heartbeat 状态变更和业务验收分别留证，不以任务已注入代替后续实际读回。
- 新建、续办、换任、恢复项目、收到普通交办或只更新提示，都不自动创建或启用 heartbeat。只有合法 Pin 事件触发相应生命周期动作。

## iOS 真机测试入口

- **真机只走 Ghosthand。** 调试或验收真实 iPhone／iPad 时，统一使用 Ghosthand Skill／CLI 的截图、设备端 OCR、点击、滑动、输入和日志能力。禁止使用 XCUITest、XCUIAutomation、Appium／WDA 或其他 UI Automation 操作真机。
- **Simulator 边界。** Simulator 上的 Swift Testing、单元／集成测试和必要语义 UI 测试可使用。Simulator 通过只证明其覆盖范围，不能替代真机证据。
- **故障处理。** Ghosthand 不可用、设备未连接或签名／配对失败时，按工具故障记录阻点、影响和恢复条件，禁止回退到 UI Automation。
- **真机证据最低集。** 至少记录 Ghosthand 版本、实际设备与 OS、构建号、目标旅程、关键截图／OCR、操作结果和未验项。证据不全时保留未验项，不记 `adopted`。
- **采用边界。** 只收到通知、只安装 Ghosthand 或只修改文档都不等于实际采用。首个适用真机任务必须按上述入口执行并读回完整证据，才能记录真实采用。

本条采用 Cabinet [§7「iOS 真机测试入口」](https://github.com/smart-shadow/Cabinet/blob/b7cae285900c6a9c07f1cf4f7843539d0b6ba06c/TEAM.md#ios-真机测试入口)，不改变设备授权、共享 writer、暂停、业务 Issue／PR 或现有发布流程。
