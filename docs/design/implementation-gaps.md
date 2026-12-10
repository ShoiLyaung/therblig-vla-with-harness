# 实现反馈登记

本表收录 Harness Core 在 M0、M1 进程内闭环实现中发现的契约缺口，供[决策登记](README.md#决策登记) D13 裁决。

**评审验收清单**

- [ ] 每项缺口的分组、类别与责任仓已复核。
- [ ] 契约修订与架构变更项均有裁决或延后条件。
- [ ] 裁决后的契约版本与两端钉住的修订已记录。

判据：子仓现行措施能在不改报文的前提下得到保守且可复核的结论时，记为可表达；需要协议正文或绑定描述补充规范性要求、但不改报文形状时，记为需小修；改变 Schema、示例或 OpenAPI 形状及摘要时，记为契约修订；需要新增跨层读取面或端点时，记为架构变更。编号 PHnn 与子仓实现草稿的 Gn 一一对应。

## 分组

| 分组 | 主题 | 条目 |
| --- | --- | --- |
| A | 传输绑定与错误语义 | PH01–PH04 |
| B | 线上数据语义与摘要互通 | PH06、PH12、PH16、PH17、PH18、PH21 |
| C | S0 权威证据与只读通道 | PH05、PH07、PH08、PH25 |
| D | Monitor 事件、简报与重同步 | PH13、PH20、PH22、PH23、PH24 |
| E | 能力卡、部署登记与重试指纹 | PH10、PH11、PH14、PH15、PH19 |
| F | Core API 意图载荷 | PH09、PH26 |

## 登记表

| ID | 分组 | 组件 | 责任仓 | 类别 | 缺口 | 子仓现行措施 | 提议义务 | 状态 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PH01 | A | OpenAPI 绑定 | policy-harness | 契约修订 | 创建重放、取消、缺键或键不一致、未知执行、认证失败、账本不可用与幂等冲突的状态码未固定；绑定只有 `2XX` 与 `default`。 | 默认错误映射为空，一切非 2XX 按不确定传输处理，只标不可重投或告警。 | 逐情形固定状态码与 problem `type`，并列出可安全重投的情形。 | 已落地 |
| PH02 | A | 原因码 | policy-harness | 需小修 | `ReasonCode` 只约束形状，无登记表；线上原因码与 Core 私有诊断码未区分。 | 本地 `harness/*`、`resolver/*` 码只用于内部记录与宿主报告。 | 建立公共原因码登记（S1 拒绝、取消、传输类），声明私有前缀规则。 | 已落地 |
| PH03 | A | OpenAPI 绑定 | policy-harness | 需小修 | 2XX 请求与响应的关联及头、路径、体一致性只是描述性文字。 | 客户端强制回显 ID、嵌套 result 与 body_ref 一致、头键等于体键、路径 ID 等于体 ID，不一致按不确定传输处理。 | 把逐操作关联规则列为规范性要求。 | 已落地 |
| PH04 | A | 发现操作 | policy-harness | 可表达 | health 与 capabilities 无请求关联或快照修订。 | 发现结果只作缓存，不作账本结论。 | 评估是否需要快照修订号或 ETag；现阶段延后。 | 延后 |
| PH05 | C | D8 回查／S0 | policy-harness、therblig-vla | 架构变更 | ABSENT 需要“排除旧授权”，但 CoreEvidence 只描述当前资源，缺可用的权威证据。 | 可注入旧授权策略，默认保守，证据不足保持 UNKNOWN。 | 规定排除旧授权的权威证据，如按调用或资源范围的授权历史读取。 | 待裁决 |
| PH06 | B | 摘要／Timestamp | policy-harness | 契约修订 | 纳秒整数时间戳超出 RFC 8785 的整数安全区间（±2^53−1），冻结调用与简报摘要无法跨语言互通。 | 仿真时钟取小值，超界整数报本地错误。 | 规定时间戳在线上与摘要中的编码，备选见 D13。 | 已落地 |
| PH07 | C | RecoveryClearance | policy-harness | 契约修订 | `attestation` 只是不透明 Id，签名算法、签名体与编码未入契约。 | 沿用契约测试约定：Ed25519 签 `canonical({body_ref, source, clearance∖attestation})`，校验器可注入。 | 固定签名算法、签名体规范化、编码与身份绑定。 | 待裁决 |
| PH08 | C | Result／CoreEvidence | policy-harness、therblig-vla | 架构变更 | `controller_summary` 与 CoreEvidence 无 S0 签发字段，S2 无法仅凭报文鉴别其来自独立 S0 账本。 | 可注入 S0 账本读取端口做联结。 | 为控制摘要增加 S0 认证证明，或定义 S2 读取 S0 账本的只读通道。 | 待裁决 |
| PH09 | F | Core API | policy-harness | 可表达 | `resync_checkpoint` 无对象定义，Core API 未给出宿主重确认意图的入口。 | 检查点为 S2 内部记录，意图只从权威输入源找回。 | 决定是否在 Core API 增加意图重确认操作。 | 待裁决 |
| PH10 | E | 能力卡／部署登记 | policy-harness、therblig-vla | 契约修订 | `rearm_retry_policy_ref` 不在任何 Schema。 | 预算由可注入部署策略按引用提供。 | 决定策略引用的承载位置并纳入对应 Schema。 | 待裁决 |
| PH11 | E | 监测子句绑定 | policy-harness | 需小修 | 缺失 `forbidden_targets` 时 `FORBIDDEN_TARGETS` 绑定的处置不明。 | 必需绑定缺失即 BLOCKED，不伪造空列表。 | 明确可选与必需绑定缺失时的处置。 | 待裁决 |
| PH12 | B | Timestamp | policy-harness | 需小修 | `uncertainty_ms` 可省略，截止与新鲜度比较的缺省语义未定。 | 同域视为 0；跨域须注入有误差界的映射，否则不可比较。 | 规定缺省误差与跨域映射来源。 | 已落地 |
| PH13 | D | 阶段简报 | policy-harness | 需小修 | `producer.boot_id` 计入摘要，S2 重启后的刷新须沿用首次冻结的 boot。 | 持久化冻结的发布者身份与下一个投递序号。 | 明示逻辑发布者与冻结 boot 随快照保存，以及 END、REVOKE 的阶段匹配规则。 | 待裁决 |
| PH14 | E | 目录模板投影 | therblig-vla | 需小修 | `locate_candidates`、`move_unloaded` 的必需监测子句与契约冲突：纯观察相位不可有必需子句，空手相位未绑手却要求接触力子句。 | 测试卡按契约规则投影，不照搬模板。 | 修订目录模板到能力卡的投影规则。 | 待裁决 |
| PH15 | E | Resolver | policy-harness | 可表达 | 本体档案无单臂独立组合条目，组合表的适用时机需明确。 | 单调用先校验角色、挂载、profile 与传感资格，仅并发比较时查组合表。 | 并入[缺口登记](scenarios/gaps.md) E02，在协议正文固定适用时机。 | 待裁决 |
| PH16 | B | JSON 解码 | policy-harness | 需小修 | 未规定对象重复成员的解码策略，关联 ID 或状态可因解析器而异。 | 冻结请求在校验前拒绝重复成员；成功响应遇重复成员归为传输失败。 | 规定线上对象成员名必须唯一及双端接收策略。 | 已落地 |
| PH17 | B | Schema 正则 | policy-harness | 需小修 | 正则依赖 ECMA-262 语义，宿主引擎对 `$`、`\s`、`\d` 的解释不同。 | 加载时检查语法，运行时用 ECMA 兼容的 pattern 关键字。 | 明文规定正则方言，为末尾换行与 Unicode 空白增加共享负例。 | 已落地 |
| PH18 | B | JSON 数字 | policy-harness | 需小修 | 超出 binary64 往返精度的十进制数字缺少处理规则。 | 解码时比较原数字与最短往返表示，不可往返的 token 视为畸形。 | 禁止不可往返的 token，或规定精确十进制处理。 | 已落地 |
| PH19 | E | 重试指纹 | policy-harness | 需小修 | 同条件指纹如何处理目标观测的刷新时间未定。 | 指纹保留绑定的身份、几何与来源，剔除重复观测的采集时间；变化复测另查独立来源、采集窗口与游标。 | 固定参与同条件比较的字段与等价关系。 | 待裁决 |
| PH20 | D | 发布者游标 | policy-harness | 需小修 | 发布者新实例的首个连续序号无统一起点。 | 支持显式登记起始游标，已建立的游标不覆盖，保留期缺口另存检查点。 | 在首次握手或流元数据中约定基线与保留段高水位，随 monitor-events 绑定落地。 | 待裁决 |
| PH21 | B | CoreEvidence | policy-harness | 需小修 | `resources` 数组可携带相互矛盾的同 ID 行；`uniqueItems` 只约束整行。 | 重复 ID 的快照不能证明 ABSENT、解除隔离或授权派发。 | 规定快照按资源 ID 唯一，增加双顺序负例。 | 已落地 |
| PH22 | D | Event | policy-harness | 契约修订 | 带阶段或执行归因的基线 RULE 事件可以缺省 `protection_ref`。 | 以事件 ID 暂存整身围栏；S0 回执须匹配 event_ref、任务、本体及已声明的保护 ID。 | 明确有归因时的关联依据与缺省规则，保留双空例外。 | 待裁决 |
| PH23 | D | 重同步 | policy-harness | 可表达 | 同一发布者缺口的流回放与受影响任务的独立解封未区分。 | 每个任务独立持久化检查点与意图确认，共享保留段处理进度；已取消任务停止解封。 | 在 Harness 设计中写明任务枚举、共享保留段及取消与重同步竞态的裁决。 | 待裁决 |
| PH24 | D | 重同步 | policy-harness | 可表达 | 重同步时权威意图与身体读数覆盖的回放位置缺少共同表示。 | 比较读取前与提交时的检查点、基线、已处理序号与高水位，有变化则重读；审计保存提交位置。 | 在 Harness 设计中定义重同步证据的游标覆盖范围与失效条件。 | 待裁决 |
| PH25 | C | S0 保护状态 | policy-harness、therblig-vla | 架构变更 | 保护可能只涉及空闲资源，两个核心执行读取面都没有可查询的执行身份。 | 按本体向认证 S0 读取当前状态，逐原因匹配签发者、范围、采集时刻、稳定性、保护 ID 与代际。 | 规定与执行无关的权威保护状态读取或解除凭据及其身份绑定。 | 待裁决 |
| PH26 | F | Core API | policy-harness | 需小修 | Core API 与权威纠正记录尚无统一的意图载荷定义。 | 提交与纠正共用校验：版本化谓词 ID、显式禁选实体数组与出现时的目标 ID；非法输入不建立修订。 | 规定意图必填字段、标识格式及纠正失败后的报告方式。 | 待裁决 |

## A、B 裁决细则

2026-12-05 裁决，2026-12-11 随 `contracts-v1.0-alpha.2` 在 policy-harness 落地。本节是该次契约修订的输入：契约修订时，规范性要求写入协议正文、OpenAPI 绑定与契约测试，本节不再单独维护。

### 版本

本次修订发布为 `core-execution` 绑定 `1.0.0-alpha.2`，报文仍为 `protocol_version: 1.0.0`。1.0.0 定稿前允许不兼容的形状变更。发布后打新的契约 tag，Harness Core 与 therblig-vla 的契约锁同步更新到该修订。

### PH01 状态码

| 情形 | 状态码 | reason_code | 原字节重投 |
| --- | --- | --- | --- |
| 创建首次形成持久记录，含 ADMITTED、PENDING 与 REJECTED | 201 | 无 | 不适用 |
| 创建以同键同摘要重放 | 200，返回原记录 | 无 | 不适用 |
| 读取执行、回查（含 ABSENT）、取消（含 TOO_LATE 与合并重投）、发现 | 200 | 无 | 不适用 |
| 报文畸形：Schema 不符、成员重复、数字不可往返、按 ID 联结的数组含重复 ID | 400 | `request/malformed` | 否 |
| 协议版本或 profile 不受支持 | 400 | `request/unsupported_version` | 否 |
| 取消缺幂等键 | 400 | `idempotency/key_missing` | 否 |
| 请求头与报文的幂等键不一致 | 400 | `idempotency/key_mismatch` | 否 |
| 认证失败 | 401 | `auth/unauthenticated` | 否 |
| 调用方无权访问该本体或操作 | 403 | `auth/forbidden` | 否 |
| 读取或取消时 `execution_id` 未知 | 404 | `execution/unknown` | 否 |
| 同一范围同键异摘要 | 409 | `idempotency/conflict` | 否 |
| 同一 `invocation_id` 配新键 | 409 | `idempotency/invocation_reused` | 否 |
| 限流 | 429 | `service/throttled` | 是 |
| 内部错误 | 500 | `service/internal` | 是 |
| 权威账本不可用 | 503 | `ledger/unavailable` | 是 |
| 网关或上游超时 | 504 | `service/timeout` | 是 |

- 回查查无调用时返回 200 与 ABSENT，不用 404；账本不可用时返回 503，不得返回 ABSENT。
- 非 2XX 一律为 `application/problem+json`，`status` 与 HTTP 状态码相同。`type` 可省略；出现时与 `reason_code` 一一对应且稳定。
- 重投只能用原字节与原键，原截止不变；提供者先查幂等，再查截止等现场前置条件。
- 状态码与 problem 都不构成账本结论。创建或取消得到非 2XX 时，客户端保持 UNKNOWN，经 D8 回查或执行读取对账。客户端已持有句柄时，404 同样只是不确定的传输失败。
- 表外的 4XX 按不重投处理，5XX 按可重投处理，两者均为不确定的传输失败。

### PH02 原因码登记

- 新增机读登记 `contracts/v1/reason-codes.json`，由契约测试校验示例与绑定中出现的全部公共码均已登记；协议正文附同一张表。
- 公共命名空间：传输类 `request`、`idempotency`、`auth`、`execution`、`ledger`、`service`；受理拒绝 `admission`；以及示例已使用的 `body`、`coord`、`exec`、`monitor`、`protect`、`user`。
- 首批登记 PH01 表中的码；示例已用的 `body/fall`、`coord/wait`、`exec/wrong_target_approach`、`monitor/clause_coverage_lost`、`monitor/required_clause_unarmed`、`protect/preempted`、`user/correction`；以及受理拒绝 `admission/deadline_passed`、`admission/capability_mismatch`、`admission/body_mismatch`、`admission/resource_unavailable`、`admission/epoch_mismatch`、`admission/boot_fenced`。
- 提供者私有码使用 `x-<组织>/<名称>`。`harness`、`resolver` 留给 S2 向宿主的报告，不在 `core-execution` 线上出现。
- 接收方不得依据未登记的码改变控制处置，只按所在状态或状态码类别处理。新增公共码随契约修订登记。

### PH03 请求与响应关联

以下为规范性要求。接收方发现违反时，按不确定的传输失败处理，不形成账本结论。

- 所有 2XX 报文的 `protocol_version` 为本次协商的版本。
- 创建：回显的 `invocation_id` 与请求一致；记录携带幂等键时与请求一致；ADMITTED 携带 `execution_id`；请求头携带幂等键时与报文一致。
- 读取执行：`execution_id` 与路径一致；内联 `result` 的执行与调用标识与外层一致；`core_evidence` 的 `body_ref` 与执行的 `body_ref` 一致。
- 取消：请求头的幂等键必填且与报文一致；报文 `execution_id` 与路径一致；响应 `execution_id` 与路径一致。
- 回查：响应的调用标识与路径一致；无执行映射时，`core_evidence` 的本体与查询的 `body_id` 一致，并覆盖查询的全部 `resource_ids`。

### PH04 发现快照

延后，不加字段。调用固定能力版本与内容摘要，提供者受理时核对，发现结果只作缓存。重开条件：提供者需要运行时热更新能力卡，或宿主 Adapter 需要条件请求。

### PH06 时间戳编码

- `Timestamp.t` 改为十进制字符串，模式为 `^(0|[1-9][0-9]{0,19})$`，取值不超过 2^64−1，比较按整数值进行。`clock_domain` 与 `uncertainty_ms` 不变。
- 规则适用于所有含 Timestamp 的对象，包括冻结调用与阶段简报的摘要输入。其他整数字段仍为 JSON 整数，受 PH16–PH18 的范围约束。

### PH12 时钟比较

- 同一 `clock_domain` 内省略 `uncertainty_ms` 视为 0。只有 `a.t + a.uncertainty < b.t − b.uncertainty` 时，a 才确定早于 b。
- 跨域比较须使用部署登记的、有误差界的映射；没有映射即不可比较，派发阻塞，结论保持 UNKNOWN。
- 采集时刻确定晚于读取方当前时刻的观测不新鲜，不能通过新鲜度检查。

### PH16、PH18 线上 JSON

- 线上 JSON 遵循 I-JSON（RFC 7493）：UTF-8 编码，成员名唯一，不出现非有限数字。
- 整数在 ±(2^53−1) 以内。十进制数字 token 不得携带 binary64 无法保留的精度：其值须等于最近 binary64 值的最短往返十进制表示。
- 接收方拒绝违反的报文，不采用最后一个成员覆盖：提供者返回 400 `request/malformed`，客户端按不确定的传输失败处理。摘要在解析后的值上按 RFC 8785 计算。

### PH17 正则方言

- Schema 的 `pattern` 按 ECMA-262 无标志语义解释。契约只用可移植子集：不用 `\d`、`\w`、`\b`，改写为显式字符区间；`\s` 取 ECMA-262 的定义（含 U+FEFF）。
- 非 ECMA 引擎须使用兼容实现或等价改写。契约测试为 Id 增加共享负例：末尾 LF、U+00A0、U+3000、U+FEFF。

### PH21 按 ID 联结的数组

- 凡按 ID 联结的数组，元素按该 ID 唯一，包括 `CoreEvidence.resources` 的 `resource_id` 和 `recovery_clearances` 的 `record_ref`。
- 违反时整份报文畸形，不能证明 ABSENT、解除隔离或授权派发。契约测试增加重复项在两种顺序下的负例。
