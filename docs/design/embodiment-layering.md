# 本体分层登记

本表列出协议 v1 中只对物理本体成立的约束，供[决策登记](README.md#决策登记) D14 裁决：核心契约只承载通用的执行语义，物理本体的词表与规则迁入可声明的本体 profile。

**评审验收清单**

- [ ] 每项的类别、所在位置与兼容性影响已复核。
- [ ] 契约修订项均给出不改动现有卡片摘要的取值方案，或写明需要重算摘要的范围。
- [ ] 非物理替身本体能仅凭核心字段通过注册、派发、验证与重规划，且内核代码不变。

判据沿用 [D13 的实现反馈登记](implementation-gaps.md)：不改报文即可得到保守且可复核的结论时，记为可表达；需要协议正文补充规范性要求、但不改报文形状时，记为需小修；改变 Schema、示例或 OpenAPI 形状及摘要时，记为契约修订；需要新增跨层读取面或端点时，记为架构变更。

## 动机

2026-12-11 的方向讨论确定：S2 除了驱动物理本体，也要能驱动游戏角色等虚拟本体；被委派的策略可以是 VLA、强化学习策略或脚本技能。动素 harness 仍是研究主线，虚拟本体用于检验核心契约确实与本体无关，并扩大可接入的策略来源。

调研时没有找到同时覆盖物理与虚拟本体、并把策略当作长时委派执行来管理的开源 harness 或 MCP server。已有的机器人与游戏 MCP server 把原语暴露为同步工具，由模型直接充当控制器。MCP 的 [Tasks 扩展](https://modelcontextprotocol.io/extensions/tasks/overview)提供了任务句柄、轮询与取消的外形，但取消只要求尽力而为，重试语义仍未确定。这些恰好是协议 v1 已规定的内容：回执丢失后的权威回查、幂等键、取消与终态竞争、资源独占和三值效果验证。要让这部分语义能被非物理本体复用，核心契约就不能要求只有物理本体才有的数据。

## 已经通用的部分

下列对象与规则不依赖物理本体，本项不作改动：

- 调用生命周期：Invocation、Execution、Result，取消状态与 `TOO_LATE`，账本记录与按 `invocation_id` 回查，幂等键。
- 五种资源访问（OBSERVE、DRIVE、DEPEND、TAKEOVER、MAINTAINED）与每资源单一写授权。
- SemanticSpec 的时间形态、组合方式、前置条件、效果与 `state_left`；三种取消策略。
- Verification 的四个检查与 `SUCCESS`、`FAILED`、`UNKNOWN` 结论；Event 的域、优先级与中断处置。
- 空间量携带参考系与单位的要求（I6）。虚拟世界同样有坐标系，这条约束继续适用。

Harness Core 的代码耦合也很小：内核只在 [binding.py](../../policy-harness/packages/harness-core/src/policy_harness/binding.py) 与 [evidence.py](../../policy-harness/packages/harness-core/src/policy_harness/evidence.py) 中按 S0 的两个 epoch 做派发栅栏，接触语义只出现在 resolver 模块。

## 分组

| 分组 | 主题 | 条目 |
| --- | --- | --- |
| A | 词表开放 | EM01–EM03 |
| B | 本体声明 | EM04–EM06 |
| C | 物理语义的退化 | EM07–EM10 |
| D | 文档措辞 | EM11 |

## 登记表

| ID | 分组 | 位置 | 类别 | 现状 | 非物理本体遇到的问题 | 提议 |
| --- | --- | --- | --- | --- | --- | --- |
| EM01 | A | `common.schema.json#/$defs/ResourceKind`，BodyProfile、`body_requirements` 与 SemanticSpec 共用 | 契约修订 | 封闭枚举 `MANIPULATOR`、`END_EFFECTOR`、`TORSO`、`SUPPORT`、`SENSOR` | 虚拟角色的移动、手持、物品栏和视角没有对应取值，只能借用物理取值，语义错配会进入 Resolver 匹配 | 取值域改为“已登记取值 ∪ `<ns>/<name>`”。现有五个大写取值原样保留为 `physical-body` 的登记值，其他本体 profile 使用小写命名空间取值。现有卡片与摘要不变。 |
| EM02 | A | `common.schema.json#/$defs/InformationKind` | 契约修订 | 封闭枚举十一个取值 | 游戏接口直接返回的结构化世界状态（方块、物品栏、实体表）没有合适取值，`TASK_CONTEXT` 过宽 | 同 EM01。 |
| EM03 | A | `generic/` 前缀的谓词 | 需小修 | `generic/mounted_on@1`、`generic/contact_evidence_available@2` 以通用为名，实际依赖物理安装关系与接触传感 | 注册器无从判断哪些谓词适用于所声明的本体 | 协议正文按本体 profile 列出谓词归属。改名会改变卡片摘要，延后到 v2。 |
| EM04 | B | BodyProfile | 契约修订 | 档案不声明所用词表，标定、接触证据和轴角色等规则按字段是否出现隐式启用 | 注册器与 Resolver 无法事先确定该启用哪组校验，也无法拒绝跨词表的混用 | 新增可选 `embodiment_profiles[]`，列出版本化的本体 profile。缺省视为 `physical-body@1`，现有档案与摘要不变。 |
| EM05 | B | BodyProfile 必填集 | 需小修 | 必填 `resources`（至少一项，含 `axes`）、`compatible_combinations`、`sensors`、`s0_profiles`、`limits` | 形状上可以填写，但正文未区分哪些属于核心、哪些属于物理 profile | 协议 §3 拆为核心 BodyProfile 与 `physical-body` 附录；非物理最小档案先作为 policy-harness 的测试替身，裁决前不进入公共示例。 |
| EM06 | B | `MeasuredObservation.calibration_rev` | 需小修 | 必填，指向通道标定模型的修订 | 游戏接口的读数不经过标定 | 规定无标定来源使用本体声明的恒等修订（如 `identity@1`）；使用绝对物理阈值的规则仍只在 `physical-body` 下成立。 |
| EM07 | C | `SemanticSpec.contact` | 契约修订 | 必填 `regime` 与 `payload` | 非物理技能只能填 `NONE`；`ACQUIRE`、`CARRY` 用于物品栏操作时语义含糊 | 过渡期填 `NONE`、`NONE`，属于可表达。随 EM04 改为可选，缺省等价于 `NONE`、`NONE`，仅 `physical-body` 要求填写。 |
| EM08 | C | `Pose3D`、`Quantity` 单位 | 可表达 | `Pose3D` 只接受 `m`、`cm`、`mm` | 方块世界一格按 1 m 计即可表达；其他引擎需要声明换算 | 不改形状。本体 profile 说明坐标系与换算，`frame_id` 使用本体命名空间。 |
| EM09 | C | S0 字段：`safety.expected_protection_epoch`、CoreEvidence 的两个 epoch、RecoveryClearance | 可表达 | 必填 | 虚拟本体没有独立的实时控制器 | 由持有连接的进程担任简化权威：重连推进 `controller_epoch`，暂停或停止推进 `protection_epoch`。D13 C 组的签名与只读面方案须允许这种部署。 |
| EM10 | C | monitor-events 的子句种类与保护等级 | 可表达 | 已登记 `contact_force_envelope` 等物理子句，等级为 SLOW、SOFT_HOLD、STOP_LATCHED | 子句按种类登记，profile 本身可选 | 不改。虚拟本体登记自己的子句种类。 |
| EM11 | D | 协议正文与 Harness Core 设计 | 需小修 | “验证物理效果”等措辞默认物理本体是唯一本体 | 接入方会误以为 Core 只服务机器人 | 改为“效果”，物理效果作为 `physical-body` 的实例。修改前先在 `tests/contract/test_monitoring.py` 中核对被断言的术语。 |

按类别计：契约修订 4 项（EM01、EM02、EM04、EM07），需小修 4 项（EM03、EM05、EM06、EM11），可表达 3 项（EM08、EM09、EM10），架构变更 0 项。本项不新增端点，也不改变生命周期。

## 裁决细则

2026-12-11 裁决，四组均采纳上表提议。

### 版本

契约修订项（EM01、EM02、EM04、EM07）与 D13 A、B 一并发布为 `core-execution` 绑定 `1.0.0-alpha.2`，报文仍为 `protocol_version: 1.0.0`。这些修订只放宽取值或新增可选字段，现有能力卡、本体档案和示例的摘要不变。

### EM01、EM02 种类取值

`ResourceKind` 与 `InformationKind` 取现有大写枚举值，或匹配 `^(?:x-[a-z0-9][a-z0-9-]*|[a-z][a-z0-9-]*)/[a-z][a-z0-9_.-]*$` 的命名空间字符串。正则按 D13 PH17 的 ECMA-262 可移植子集解释。现有大写取值归 `physical-body@1`；其他命名空间须由本体 profile 登记，`x-<组织>/` 留给提供者私有取值。Core 把种类当作不透明字符串逐字比较。注册器拒绝本体档案中不属于其所声明 profile、也不带 `x-` 前缀的种类。

### EM03 谓词归属

`generic/mounted_on@1` 与 `generic/contact_evidence_available@2` 归 `physical-body@1`。`generic/resource_retention_valid@1` 与 `generic/retention_valid@1` 属于核心。v1 不改名。

### EM04 本体声明

BodyProfile 新增可选字段 `embodiment_profiles[]`，元素为 `<名称>@<主版本>` 形式的 Id，至少一项且按值唯一。缺省等价于 `["physical-body@1"]`。注册器只启用所声明 profile 的规则组；遇到未知 profile 时拒绝登记该档案。

### EM05 BodyProfile 拆分

协议 §3 分为核心 BodyProfile 与 `physical-body` 附录。核心部分是本体标识与修订、资源（ID、种类、轴、安装父资源、耦合域）、并发组合、传感器的四个必填字段、S0 profile 列表与限值。附录收纳传感器的测量元数据、通道、标定、速率、校准、验证状态和轴角色规则。Schema 形状不变。

### EM06 无标定来源

`calibration_rev` 取保留值 `identity@1`，表示读数未经标定换算。这类读数不能支撑绝对物理阈值。

### EM07 接触

`SemanticSpec.contact` 改为可选，缺省等价于 `regime: NONE`、`payload: NONE`。会建立、维持或解除接触的物理能力仍须显式填写。

### EM08–EM10

不改形状。虚拟本体的简化权威按 EM09 推进两个 epoch。D13 C 组裁决时须保留这种部署方式。

### EM11 措辞

policy-harness 的协议正文与 Harness Core 设计按 EM11 修改。修改前先核对 `tests/contract/test_monitoring.py` 断言的术语。

### 落地顺序

1. policy-harness 修订 Schema、协议正文与 Harness Core 设计，并补共享负例：未声明命名空间的种类、未知本体 profile、缺省 `contact` 的等价处理。
2. Harness Core 的注册器与 Resolver 接受命名空间种类和缺省 `contact`，并加入下文的第二本体一致性测试。
3. therblig-vla 迁移到内核版本时一次更新契约锁。

## 映射示例

下表用方块世界角色说明非物理本体怎样只用核心字段接入。它不属于规范，词表随第二本体试点确定。

| 协议概念 | 物理本体 | 方块世界角色 |
| --- | --- | --- |
| 本体与资源 | 机械臂、末端、躯干 | 角色的 `avatar/locomotion`、`avatar/hands`、`avatar/inventory`、`avatar/view` |
| S1 能力 | VLA 子任务、程序原语 | 脚本技能，以及在该游戏中训练的学习型策略 |
| 控制权威 | S0 仲裁器 | 持有游戏连接的 bot 进程 |
| 效果证据 | 相机、力觉与本体感知 | 物品栏、方块状态与实体查询 |
| 取消 | 停稳并保持或安全回撤 | 停止寻路与挖掘，交还移动资源 |

## 验收

新增两组第二本体一致性测试，都使用非物理替身本体与简化权威。

- `tests/unit/kernel/`：以 `modules=()` 跑通 plan → act → verify → replan，覆盖取消竞争与创建回执丢失两条路径。
- `tests/unit/integration/`：在全部模块在场时完成注册、解析、派发与验证。

通过条件：两组测试只新增替身与能力卡；除注册器按声明的本体 profile 选择规则组外，Harness Core 不含针对特定本体的分支。

## 不在本项

- 能力级 MCP 网关：宿主模型直接规划，Core 只承担执行内核。它涉及外部规划器接口，在本项裁决后另行登记。
- `game-avatar` profile 的具体词表：随第二本体试点确定。
- 把物理取值统一改为命名空间形式：涉及全部示例卡片的摘要，延后到 v2。
