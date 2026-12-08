# AWS Context GA 深度调研：语义元数据、联邦查询、治理与 Preview 边界

核查日期：2026-12-02（Asia/Shanghai）。AWS GA 公告署期为 2026-12-01；不把中国核查日擅自换算为公告发布时间。对照基线为 2026-11-24 的旧报告。来源仅使用 AWS 正式公告、产品与定价页、操作级文档、官方 SDK 与项目仓库；区分已公布合同、分析判断、未核验事项。本次没有登录账号、读取凭证、调用付费服务、部署资源、运行真实数据查询，研究阶段未修改或提交 Wiki；本页于 2026-12-08 整理发布，沿用 12 月 2 日的核查，不宣称已经复核 12 月 8 日的产品状态。

## 执行结论

**旧结论中的“尚未确认 GA”已经失效，但“不是所有功能 GA、不是全部免费、不是确定性业务规则引擎”仍然重要。** 服务 GA 不等于 ontology、反馈学习、第三方连接器和内置聊天助手全部 GA。[C1](sources.md#c1)、[C4](sources.md#c4)

本轮的架构判断：Context 更接近 **AWS 企业语义元数据图＋图检索与联邦数据查询＋上下文治理**，并将 ontology 和经验反馈作为可选增强。它不是把全部业务表逐行变成图数据库，也不只是给向量检索换一个名称。这个判断来自结构化／非结构化两条入图路径、Neptune Analytics 和 DuckDB 的职责划分，不是 AWS 的产品分类标准。[T2](sources.md#t2)、[T3](sources.md#t3)、[T20](sources.md#t20)

采用建议：可以开始有边界的只读 PoC；生产准入应围绕身份与数据角色、跨区域限制、Preview 依赖、部分结果、计费和业务正确性，而不是仅以 GA 标签作判断。

## 一、11 月 24 日之后，哪些结论要改写

| 旧报告的证据状态 | GA 后的新证据 | 应怎样更新 |
| --- | --- | --- |
| 只确认预告，不能证明正式开放 | 托管服务已 GA，三个区域有正式公告。[C1](sources.md#c1)、[C12](sources.md#c12) | 旧 Wiki 只能作为带日期的历史记录，不能继续作当前状态说明。 |
| 底层图引擎未确认 | Context 托管 Neptune Analytics；用户通过 Context 接口而非直接操作该图。[T20](sources.md#t20) | 不再仅用 COA 实现猜测托管架构。 |
| API、SDK、MCP 清单未取得 | 有资源模型、操作级 API、Boto3 client 和 MCP 身份文档。[T1](sources.md#t1)、[T16](sources.md#t16)、[T26](sources.md#t26) | 可以讨论实际接口合同，而不止概念箭头；同步 SDK 文档冲突仍需核验。 |
| 自定义 ontology 只作方向跟踪 | 已有 OWL/RDF/Turtle 导入及 grounding 文档，但功能页仍标 Preview。[T9](sources.md#t9)、[T24](sources.md#t24)、[C4](sources.md#c4) | “有正式文档”不能直接改写为“已经 GA”。 |
| 权限继承只有高层承诺 | 调用者凭证与 connection data access role 有不同执行路径；元数据与源数据授权不同。[T6](sources.md#t6)、[T14](sources.md#t14) | 不能继续用一句“继承用户权限”覆盖所有模式。 |
| 反馈学习只有高层描述 | 有 trace 分析、proposal、验证与 learnings 可见性合同；仍为 Preview。[T11](sources.md#t11)、[T12](sources.md#t12)、[C4](sources.md#c4) | 不是参数训练，也不是自动组织级共享全部用户经历。 |
| 价格、区域未知 | 已有公开单价、免费边界、区域和同区要求。[C3](sources.md#c3)、[C13](sources.md#c13) | 可以预算和筛选区域，但不能假定一次 API 固定价或跨区域联邦查询。 |

## 二、真实的数据模型：图里有什么，不有什么

### 2.1 Agent Context 不是单纯的聊天窗口

官方资源模型包括 Agent Context、Connection、Ontology、Curation policy 和 Change set。Agent Context 组织图、连接和检索设置；Connection 描述来源及访问设置，可复用。Ontology、curation 和 change set 分别承担模型、治理与变更记录职责。[T1](sources.md#t1)

源数据与 ontology 不是一个东西。将某 ontology 与经筛选的数据源关联后，系统建立相应映射和子图，再组织成供检索使用的 Agent Context。结构化 grounding 当前将表映射到业务类，并建议相关概念连接；**不从各个列值构建逐行实体，每张表的分类也不是任意多类自由叠加**。[T24](sources.md#t24)

### 2.2 两条入图路径必须分开

<!-- illustration: awsctx-concept-flow-466ee87a2e -->
![AWS Context GA：两条入图路径与按权限查询。事实核查 2026-12-02；结构化元数据与文档抽取分开，查询时再读取源数据。](../images/awsctx-concept-flow.png)

*图：AWS Context GA：两条入图路径与按权限查询。结构化元数据与文档抽取走不同入图路径；Context 图负责关系组织，查询时再按实际身份读取来源。Ontology 和反馈按 2026-12-02 资料仍属 Preview。*
<!-- /illustration: awsctx-concept-flow-466ee87a2e -->

| 路径 | 进入 Context 的主要内容 | 不应误解为 |
| --- | --- | --- |
| AWS 结构化来源 | schema、数据库／表／列元数据、关系和业务描述；查询时再访问实际数据。[T3](sources.md#t3)、[T4](sources.md#t4) | 将数据库全部记录复制为图节点，或永远不读取源数据。 |
| 非结构化来源 | 先经 Bedrock Managed Knowledge Bases；可以检索内容，并依据 ontology 提取实体／关系组织图。[C7](sources.md#c7)、[T3](sources.md#t3) | 原样 SQL 查询任意文档，或完全没有内容存储／抽取成本。 |

原创解释：`customers` 表与 `Customer` 概念建立关联，不等于表里的每位客户都已经拥有完整的可操作业务对象。Agent 仍可能需要生成 SQL，读取特定客户记录，再结合合同文档判断。这个区别决定图规模、数据新鲜度、权限边界与维护成本。

### 2.3 控制面与数据面

依官方架构整理的概念路径如下，不是客户账户中的部署拓扑：

下图分别表示两条入图路径、受治理的元数据图与按权限访问源数据的查询路径，不是客户账户中的部署拓扑。[C4](sources.md#c4)、[T2](sources.md#t2)

Context 使用图寻找相关概念、表与文档；结构化数据查询由 DuckDB 或来源自身的查询机制执行。支持的 AWS 来源可分别运行查询部分，再组合结果。**结构化元数据不复制全部数据，不等于查询结果从不移动。**[T2](sources.md#t2)、[T4](sources.md#t4)、[T21](sources.md#t21)

联邦 SQL 有明确边界：Snowflake／Databricks 只能与自己同一 connection 内的表联合；以不同身份读取的表不能共用一条 SQL，例如两个不同 data access role，或 role 与调用者凭证。此时 Agent 分别查询，再在答案中组合；不应称为任意跨源、跨身份的一条 SQL。[T21](sources.md#t21)

## 三、查询到底怎样执行

### 3.1 一个业务问题的读取链路

原创场景：“给华东客户 A 推荐延保是否合适？”

合理的验收链路是：定位客户／合同概念 → 找到相关表和文档 → 解释有效合同、保修与营销授权定义 → 以正确身份读取数据 → 检查时间有效性 → 生成带证据的回答。Context 可辅助这些读取与推理步骤；本轮没有确认它替代业务系统的操作授权、事务写入或确定性校验。

### 3.2 几种接口不能混为一谈

| 接口 | 适合承担的职责 | 需要注意 |
| --- | --- | --- |
| `SearchAgentContext` / `TraverseAgentContext` | 搜索图实体、沿关系查上下文 | 不是直接把源数据库所有行暴露成图查询结果。 |
| `AgenticRetrieve` | 多步组织上下文与回答 | 正式 API 有请求／响应合同；完整性仍受模型、数据和预算影响。[T16](sources.md#t16) |
| `AgenticRetrieveStream` | 流式消费检索、推理和结果事件 | 应处理流中错误、超时和结束状态，而不是仅收到第一个事件就当成功。[T25](sources.md#t25) |
| `ExecuteSql` | 对支持的表路径作只读 SQL 查询 | 不是所有支持来源的通用直接 SQL 入口；原生查询引擎来源按自身路径处理。[T5](sources.md#t5) |
| `PutTrace` 与治理操作 | 反馈与上下文维护 | 与读取权限分开授予；不能因接入 MCP 就默认开放修改能力。 |

`ExecuteSql` 当前文档给出：只读、PostgreSQL 兼容 SQL；结果最多 50,000 行，超出的行会截断；响应最多 5 MiB；单查询最长执行 30 秒；一个账号最多两个直接 `ExecuteSql` 查询并行，Agentic retrieval 自己执行的查询不计入此限制。大查询应设计聚合和结果完整性检查，不能把“返回成功”当作全量结果证明。[T5](sources.md#t5)

直接 SQL 限于单个 Glue connection 的 S3／S3 Tables／Hive 表路径，需显式列出 1–10 个 table ARN，且同账号、同区域；跨账号共享表，以及 Redshift／RDS／DynamoDB 等需走 Agentic retrieval。这与 Context 整体支持多个来源、跨账号连接是不同范围的合同。[T5](sources.md#t5)

Agentic retrieval 文档给出的步数范围为 2–50、默认 30；同步 API 有不可调整的 100 秒检索预算，流式端点会在 300 秒关闭未结束的流。步数耗尽时，回答文字可能说明未完成，但没有独立的失败字段；同步超时也可能返回上下文却无答案。应用必须区分完成、部分结果和失败。流式客户端的读取超时建议至少 120 秒；它限制的是事件间等待，不是整个调用时长。[T15](sources.md#t15)

还要区分 SQL 返回上限与 Agent 实际看到的内容：结构化问答指南称 Agent 每次最多看到 50 行、20,000 字符，并要求在 SQL 中聚合。因此财务汇总等任务应检验源端计算和聚合公式，不能期待模型通读返回的数万行来计算。[T4](sources.md#t4)

会话也是独立边界：`sessionId` 是关联和追踪标识，不自动保存并恢复全部聊天历史；续问时客户端仍须按接口传入需要的消息历史。不能据此把 Context 当作自动托管会话记忆。[T18](sources.md#t18)

### 3.3 MCP 不是“填一个 URL 就完事”

官方 MCP 服务使用 Streamable HTTP 与 SigV4，签名 service 为 `context-mcp`。接口授权还要落到具体 `context:*` 操作；trusted identity propagation 则需要正式的身份增强会话／IDC 配置，不是请求中随便填一个用户 ID。[T8](sources.md#t8)

当前 MCP 文档还有一个接入细节：`tools/list` 需要分页，首屏只有四个工具。并且工具包含治理修改操作；只读 PoC 应使用最小 IAM 操作集合，不能把工具名称存在误认为当前主体已获授权或工具只读。[T7](sources.md#t7)

**文档不一致：** SDK 指南称同步 `AgenticRetrieve` 仅在 MCP 暴露，但 API Reference 与 Boto3 正式 client 都列出了同步操作。本轮未调用服务，不能替其中一方作运行时保证。接入时固定 SDK 版本，优先验证明确的流式路径，并将同步调用列为冒烟测试项。[T16](sources.md#t16)、[T25](sources.md#t25)、[T26](sources.md#t26)

## 四、Ontology：有语义，不等于有确定性规则执行

BYO ontology 的用户指南明确支持 OWL/RDF，以 Turtle（`.ttl`）序列化；不能把任意 JSON-LD、CSV 或自然语言说明当成同一导入合同。实际还需处理 Draft／Published、关联和重建流程，且功能发布阶段仍为 Preview。[T9](sources.md#t9)、[C4](sources.md#c4)

最重要的边界是业务规则：OWL restrictions／SHACL shapes 可被导入，检索时规则会以完整自然语言提供给 LLM，并以 **best effort** 使用。不能据文件格式就假定存在确定性规则执行、OWL 推理闭包、逐项 SHACL 约束校验或执行结果保证。产品文案中“可靠遵循规则”等高层描述，不能替代这一操作级边界。[T10](sources.md#t10)

原创判断：

- 适合改善术语消歧、表选择、连接路径和领域条件解释。
- 不应单独承担额度、合规、交易资格或写入合法性的最后一道控制。
- 正式业务操作仍应在业务服务中以权限、约束和规则代码校验。
- 结构化 grounding 的表级映射与逐行业务对象图不同；不要只因使用 ontology 就认定它与业务操作平台等价。

grounding 也是运维流程：文档描述了提议、复核和队列处理，不能将其写成“所有语义变化立即、自动、无冲突地生效”。[T24](sources.md#t24)

### 复用与退出不是同一个合同

环境提升文档说明：同环境体系可复用已发布的 ontology／策略版本，目标 Context 的 connection mapping 需要按目标连接重建；跨账号则从原始定义文件重新建立。文档明确没有这些资源的独立 export／import 操作。[T28](sources.md#t28)

因此，OWL/RDF 输入格式、资源复用和完整图谱可移植性必须分别核验。旧预告中的开放元数据方向，不能直接当作当前可完整导出图、权限、血缘和 learnings 的证明。生产方案应保留自己的原始 ontology、规则、映射定义和变更记录，并要求明确的大规模迁移／退出合同；这是原创治理建议。

## 五、权限是四个问题，而不是一句“继承用户权限”

| 问题 | 正式资料揭示的边界 | 原创验收建议 |
| --- | --- | --- |
| 谁能调用服务？ | MCP 签名／IAM 操作和最终用户身份不是同一个层次。[T8](sources.md#t8) | 测未授权操作、错误身份、被撤销的会话。 |
| 谁能读图元数据？ | 有 Agent Context 读取权限的主体可见其结构化元数据；这不等于有源表数据权限。[T14](sources.md#t14) | 将敏感表名、列名、业务描述纳入审查，必要时拆 Context 或缩小连接范围。 |
| 用谁的权限读取数据？ | 可能使用调用者凭证，也可能使用 connection 的 data access role；相同表被多个连接覆盖时，文档还有连接选择顺序。[T6](sources.md#t6) | 不只测前端用户名，要核对实际 role、Lake Formation/RLS 和连接重叠。 |
| 非结构化事实怎样授权？ | 文档 ACL、实体来源与当前源端授权共同影响读取；无法确认当前文档权限时可能不返回内容。[T13](sources.md#t13)、[T23](sources.md#t23) | 测撤权、组成员变更、源授权故障与删除，不只测首次成功。 |

特别地：配置 data access role 本身不等于丢失用户身份；正式指南说明会携带会话已有的 trusted identity。危险的简化是**没有最终用户身份、所有调用仅共用同一应用 role**：此时 data access role 会为这些调用提供相同数据范围。必须验证实际会话和源端授权，不能仅依据“用了 role”或“前端登录了用户”作结论。[T6](sources.md#t6)

### 一个容易忽略的图合并限制

非结构化图中，**ACL 不同的文档**提取到同一实体时，节点保留首个文档的 ACL，后续文档对该节点的写入被拒绝，相关事实不会加入图，其它实体仍可正常入图；Agent Context 不报告这次拒写。删除首个文档还会删除该实体。这不是简单 union/intersection ACL，而是会产生无显式错误的事实缺失与召回差异。[T13](sources.md#t13)

这不是本轮发现的实际泄露漏洞，而是官方合同需要进入测试设计：用不同 ACL 的两篇合成文档，改变写入顺序、权限和删除顺序，分别核对事实可见性与召回；不要仅用“问答正确率”验收权限。

### 加密与保留也有层次

数据保护文档描述静态加密、传输保护，以及用于学习的原始 trace 最长保留 14 天；客户自管的日志位置和派生 learnings 不能据此推断为同样自动删除。功能页仍将 Context 的 customer-managed KMS key 能力列为 coming soon；上游来源支持 CMK 不代表 Context 图本身的 BYOK 合同已兑现。[T27](sources.md#t27)、[C4](sources.md#c4)

## 六、反馈、评测与新鲜度

### 6.1 反馈学习不是模型权重更新

文档描述的路径为 trace 收集／分析 → 形成修改或学习提议 → 验证／审核 → 发布可检索上下文。至少五个 session 才启动分析；未满 100 个的批次还受一小时窗口影响，因此不是每次问答都立即学习。评测无法完成时仍可能提出 `UNVERIFIED` learning，verification 也不是外部业务真值认证。该功能仍属 Preview。[T11](sources.md#t11)、[C4](sources.md#c4)

可见性并非默认全组织公开：用户 learnings 可限制为本人；session 提供 readers 时会按该 ACL 处理，显式使用全体 readers 则会扩大可见范围。应单独评审 trace 授权、PII、learnings 共享和删除传播，而不是一律描述成“组织会自动学到所有用户经验”。[T12](sources.md#t12)

### 6.2 三种时间不要混用

| 时间 | 影响什么 |
| --- | --- |
| 源数据查询时间 | 当前读取到哪些业务数据、源端授权是否仍有效。 |
| 图与 schema 同步时间 | Agent 是否知道新表、字段、关系与定义。 |
| trace／提议／发布周期 | 新经验何时成为可用知识，谁能看到。 |

当前同步指南具体区分：Glue Data Catalog 与 MKB 由事件驱动；Databricks／Snowflake 第三方 catalog 目前只有 `DAILY` 这一同步计划。不能把它们都描述成同一实时同步合同。“源数据实时读到”不等于“图和业务语义立即更新”；跨来源任务还应验证数据时间是否可比较。[T22](sources.md#t22)、[T4](sources.md#t4)

### 6.3 产品评测不等于业务端到端认证

evaluation 的实际内置评估器为 **Correctness、Goal success rate、Faithfulness**，另有检索响应 Latency。前两项在没有对应参考答案／断言时也会评分；Faithfulness 不使用外部 ground truth；Latency 只对返回答案的场景取平均。因此这些输出适合回归比较，但不能替代外部真值、权限测试和包含失败请求的端到端分母。[T17](sources.md#t17)

建议单独保留：业务正确率、错误连接、规则适用性、无证据断言、权限拒绝、撤权时效、部分结果识别、端到端延迟和总成本。

## 七、怎样理解它与其它产品的边界

<!-- illustration: awsctx-responsibilities-b841c99c8b -->
![业务上下文、检索、记忆与输入容量的职责。原创职责对照；能力存在交叉，不是互斥分类，也不表示产品已按图集成。](../images/awsctx-responsibilities.png)

*图：业务上下文、检索、记忆与输入容量的职责。Context、Knowledge Bases 与 Memory 是不同职责而非互斥替代；Preview learnings 产生记忆能力交叉，但 sessionId 不自动恢复聊天历史。*
<!-- /illustration: awsctx-responsibilities-b841c99c8b -->

| 对象 | 本轮可确认的关系 | 选型含义：原创分析 |
| --- | --- | --- |
| Glue Data Catalog | 提供 schema、术语与业务元数据，Context 使用这些信息组织图和检索。[T19](sources.md#t19) | Context 不是替换全部 Catalog；先确认已有业务定义能否复用。 |
| Bedrock Managed Knowledge Bases | 非结构化来源通过 MKB 接入。[C7](sources.md#c7) | 并非“Context 出来就不需要 RAG”；它在知识接入之上增加关系组织与查询编排。 |
| Neptune Analytics | 托管图层，用户主要经 Context 接口消费。[T20](sources.md#t20) | 不是把一个客户自管 Neptune 图交给 Agent 就自动获得全部 Context 合同。 |
| AgentCore Memory | 官方 Stash 项目把它与 Context、knowledge bases 列为可挂载的不同后端。[C9](sources.md#c9) | 会话经历、业务定义与检索来源仍应分清；Preview learnings 已产生记忆能力交叉。Stash 是客户端侧 workspace 项目，不因此成为 Context 的托管 workspace 功能。 |
| COA | 旧版独立开源、自管理实现不能替代 Context 的当前服务合同。 | 不能将 COA 的图模型、成本、工具与性能直接复制为 GA 服务结论；也不再需要仅依靠 COA 猜测架构。 |

## 八、原创 PoC 与生产准入建议

先做 50–100 道有人工判定依据的只读问题；下列均为建议，没有执行或产生账单：

1. **分开 GA 与 Preview。** A 用现有检索，B 增加人工业务上下文，C 用 Context 核心路径，D 才加入 ontology／反馈。不要把 D 的效果或风险直接归因于“GA 服务”。
2. **固定比较条件。** 相同模型、数据快照、定义、用户身份、检索与推理预算；参考答案与开发集／最终持出集分开。
3. **权限列为硬门槛。** 两个权限不同的用户、connection role 与 caller 凭证、敏感元数据、重复连接、跨文档实体 ACL、撤权与删除。
4. **测部分成功。** SQL 行数／响应上限、超时、步数预算、没有最终答案、MCP 工具分页、源端错误；不能因 HTTP 成功就判任务成功。
5. **测变化。** 合同生效／失效、字段变更、术语覆盖、人工修正与重新同步，分别追踪源、图和 learnings 的时间。
6. **全链路成本。** agent-unit、计费图存储、MKB、源查询、客户应用模型与日志分开；内置预算 coming soon 时先用外层配额和告警控制。
7. **保留证据。** 固定文档／SDK 版本、请求、实际身份、查询计划、引用和费用。不要把产品 demo、verification 标签或图可视化当作生产认证。

**采用判断：** 对已有 AWS Catalog 与明确业务术语、需要跨表／文档检索和联邦读取的团队，Context 值得认真验证。若目标是确定性的业务规则执行、跨区域统一数据面、全量逐行业务对象图，或不接受 Preview 的强合规生产依赖，应先确认产品边界，不能由 GA 标签补足。

下文保留商业专项；完整的 41 项 GA 版一手来源见[来源台账](sources.md)。价格与 Preview 状态以 2026-12-02 核查为准，不作账号级开通或正式报价保证。

## 商业专项一：发布日期、开放与区域

| 核查项 | 已确认事实 | 证据与边界 |
| --- | --- | --- |
| GA 日期 | 官方公告署期为 **2026-12-01**。原文：`Posted on: Dec 1, 2026`。 | [C1](sources.md#c1)。核查日是中国时间 12/2，不等于公告明确标注中国时间 12/2；正文未提供可据以换算的发布时分与时区。 |
| 开放状态 | Context 托管服务已宣布 generally available；官网提供控制台开始使用入口。 | [C1](sources.md#c1)、[C2](sources.md#c2)。不是 COA 开源项目的发布；也未实际登录验证特定账号是否可开通。 |
| 宣布的区域 | 美国东部（弗吉尼亚北部，`us-east-1`）、美国西部（俄勒冈，`us-west-2`）、欧洲（爱尔兰，`eu-west-1`）。 | 公告与用户指南的支持区域叶子页一致。[C1](sources.md#c1)、[C12](sources.md#c12)。不要误写成法兰克福。 |
| 跨区域访问 | **不支持跨区域访问**。接入的数据源、Glue connection、knowledge base 必须与 Agent Context 位于同一 AWS 区域；使用另一区域的数据，需在该区域创建 Agent Context。 | 这是跨区域叶子页的明确规则，不是从区域目录推断。[C13](sources.md#c13)。跨账号是另一个维度，不应把跨账号支持当作跨区域支持；不据此承诺复制、迁移、数据驻留或模型执行位置。 |

因此，不能据“GA”写成所有商业区域或中国区域均已开放，也不能把中国核查日替换成公告原始署期。

## 商业专项二：免费边界、计费与预算

| 项目 | 本次公开价目 |
| --- | --- |
| 合资格 AWS 结构化来源的上下文元数据图 | 创建和存储免费；不等于源服务或全部 Agent 工作免费。 |
| Agentic operations | **0.04 美元／agent-unit**；累计推理与计算工作，按秒计费，不是一次 API 固定价。 |
| 免费范围外的上下文图存储 | **5 美元／GB-month**；不是源数据或 MKB 原始内容的 GB。 |
| 试用 | 表格／FAQ 为前 30 天一次性 **3,750 units**；示例段尾却写 10 units／150 美元，存在不一致。 |
| 分项 agent-unit budgets | **Coming soon**，不能当作已可用的硬费用上限。 |

以上来自本次读取的定价页，非地区／税项／合同报价。[C3](sources.md#c3)

原创算术核验：`3,750 × 0.04 = 150`，而 `10 × 0.04 = 0.40`，不能替官方把相互矛盾的额度文字改成确定账单权益。另一个仅用于预算的假设例：试用后消耗 12,000 units，加 5 GB 计费图存储，名义为 `480 + 25 = 505 美元/月`，尚未计算下列关联费用；这不是实测单次请求成本。

### 关联服务与成本边界

| 项目 | 已核验事实 | 尚未确认／推算边界 |
| --- | --- | --- |
| Strands Stash | 官方 `strands-agents/stash` 仓库将其标为 **preview**，软件许可证为 Apache-2.0；可挂载 Context、AgentCore Memory、Bedrock knowledge bases 等来源，并在 agent 旁运行 daemon。[C9](sources.md#c9) | 开源许可证不是 AWS 服务免账单条款。调用后端服务的费用与本地软件分开，这是成本分析；本轮未取得独立 Stash 托管价目表。 |
| 模型或推理工作 | Context 的 agent-unit 已统一表示其累计推理与计算；Bedrock 另有模型计费。[C3](sources.md#c3)、[C10](sources.md#c10) | 不能把 Context 内部 token 再假定为客户的独立 Bedrock 账单；客户应用自行发起的模型调用也不能假定包含在免费建图中。 |
| Bedrock Managed Knowledge Base | Context 非结构化来源通过该服务接入，需先建立 knowledge base 与数据源。[C7](sources.md#c7)。Bedrock 定价另列原始内容索引 **5 美元／GB-month**、标准检索 **1 美元／千次**；托管 LLM 的 agentic retrieval 为 **4 美元／千次**，另加底层检索费用。[C10](sources.md#c10) | 两个服务均有 5 美元／GB-month，但一个量上下文图、一个量原始内容索引；不是同一存储项，也不能简单认定一项抵消另一项。 |
| Dedicated engine／专用引擎 | **本次未取得 Context 专用引擎的可核验独立计价表或资源收费条款。** | 不写成免费，不擅用 agent-unit 单价替代其价格，也不把 Bedrock GraphRAG 的 Neptune Analytics 费用当作 Context 专用引擎价格；需向 AWS 单独确认。 |

## 商业专项三：来源支持不等于来源功能全部 GA

以下以功能页的**显式 GA／public preview 标注**为准，而不是从服务 GA、定价免费清单或接入教程反推功能阶段。[C4](sources.md#c4)

| 来源／能力 | 官方页面本次可证实的状态 | 可写出的有限结论 |
| --- | --- | --- |
| 明确 GA 的结构化来源 | Glue Data Catalog、S3 普通桶与表桶、Redshift、Athena、Aurora PostgreSQL-Compatible Edition、RDS for Oracle、DynamoDB。[C4](sources.md#c4) | 不把 RDS／Aurora 的整个产品家族统一写为 GA。 |
| 明确 public preview 的 AWS 来源 | RDS for PostgreSQL／MySQL／MariaDB／SQL Server、SageMaker AI、Kinesis、MSK、Data Firehose。[C4](sources.md#c4) | 定价页泛称 RDS 免费不改变各引擎的 preview 状态。 |
| Databricks、Snowflake | 功能页将 Unity Catalog connection、Snowflake Horizon Catalog connection 分别标 preview；接入文档说明经 Glue connections 接入。[C4](sources.md#c4)、[C11](sources.md#c11) | 支持接入不等于 GA，也不落入上述 AWS 第一方结构化来源免费承诺。 |
| 非结构化来源 | 功能页列 SharePoint、OneDrive、Google Drive、S3、Confluence、Web Crawler、ServiceNow、Zendesk、Box、Salesforce；用户指南还列 Dropbox 和 custom connector。[C4](sources.md#c4)、[C7](sources.md#c7) | 经 Managed Knowledge Bases 接入。当前所读两页不足以替所有上游连接器确认单项 GA。 |
| Google Drive／Slack 单项阶段 | Google Drive 确有 Context 页面列项；本次所读 Context 两页没有 Slack 项，也没有 Google Drive 单项 preview 标签。[C4](sources.md#c4)、[C7](sources.md#c7) | 本轮未取得两者单项发布阶段的正式表格，不据此写成 GA 或 preview；也不以未列出 Slack 断言不支持。 |
| 其它显式 preview 能力 | Ontologies、feedback loop、Context chat agent 在功能页带 preview 标识。[C4](sources.md#c4)；GA 公告也明确部分能力与来源仍 preview。[C1](sources.md#c1) | 记录的是子功能阶段，不能由 API／文档存在推导 GA。 |

本轮没有把 Google Drive 和 Slack 的 preview 当作已独立核实的单项结论；应取得上游连接器的正式阶段表格后再作判断，不以营销页面未写 preview 作为 GA 证据。

## 商业专项四：配额、限制与部署／接入要求

| 项目 | 已核验内容 | 边界 |
| --- | --- | --- |
| Agent Context 数量 | 资源概念文档写明一个账号最多 20 个 Agent Context。[T1](sources.md#t1) | 不自行增加“每个区域”的计数解释；是否可提高需确认。 |
| 来源连接数 | 每个 **Agent Context** 最多绑定 **20 个 connections**；同一 Connection 可被不同 Agent Context 复用。原文：`A single Agent Context can bind up to 20 connections.` [C6](sources.md#c6) | 不是每账号或每区域只能 20 个 Connection；该段未说明是否可提高。 |
| 非结构化接入前提 | 先在 Bedrock 创建 managed knowledge base 及其数据源，再把该 KB 连接到 Agent Context。[C7](sources.md#c7) | 需要关联服务配置；不是任意文档零配置直接接入。 |
| 第三方 catalogs 接入前提与界面限制 | Databricks／Snowflake 需要客户创建 Glue connections；Context Graph explorer 隐藏它们的节点，但搜索与查询仍可返回对应数据。[C11](sources.md#c11) | 控制台图不可见不等于查询不支持；该限制不能套给全部非结构化来源。 |
| 入门示例 | 官方入门会创建 Glue 示例及 Bedrock managed KB 示例；警告账号中的资源删除前持续收费。[C8](sources.md#c8) | **示例不是强制部署前提**，且不因 Context 免费建图而免除示例资源费用。 |
| 其它配额与性能合同 | 连接数之外，SQL 结果与 Agentic retrieval 步数／时间已有本文前述限制；QPS、并发、导入吞吐及完整配额表未完成核验。 | 未核验不代表无限制，不能将概念文档或免费节点数承诺替代运行配额。 |
| 跨区域规则与数据驻留 | 不支持跨区域访问；数据源、Glue connection、knowledge base 与 Agent Context 须同区域。使用另一区域数据需在该区域另建 Agent Context。[C13](sources.md#c13) | 该规则不能替代数据驻留、复制、迁移、模型执行位置或跨区费用的独立合同。 |
| SLA／支持与合同例外 | 本轮未核验 Context 独立 SLA、支持级别、preview 排除条款或合同折扣。 | GA 公告本身不能替代这些合同。 |

## 商业专项五：事实、未知与推算的边界

- **事实：** 公告署期 12/1、北弗吉尼亚／俄勒冈／爱尔兰三个区域；不支持跨区域访问，关联来源和资源须与 Agent Context 同区域；合资格 AWS 结构化元数据免费建图/存图；agent 工作与图存储收费；3,750 units 表格与示例 2 文本冲突；逐引擎 GA/preview 清单；每 Agent Context 20 个连接；示例资源费用。
- **未知：** Google Drive/Slack 单项发布阶段、独立专用引擎计价、其它配额、SLA、特定账号实际开通资格及地域化报价；具体数据驻留和模型执行位置也不能仅凭跨区域接入规则确认。
- **推算／分析：** 3,750 units 按公开单价等于 150 美元；Stash 开源不意味着其所调用 AWS 服务免费；不以未标 preview 推定 GA；不把其它产品的底层引擎价格移植给 Context。

检索边界：读取了下列实页，并有限尝试定价、FAQ、区域子页、配额和 dedicated engine 的官方索引/路径；未获得正文的路径不列为事实来源，不将访问失败当作不存在的证明。旧报告只作背景阅读，未据此复用任何商业状态结论。

## 与已有专题连接

- [大数据技术](../README.md)：将 Context 放在业务语义、元数据治理与数据访问的交界处。
- [Palantir Ontology](../palantir-ontology.md)：业务对象、规则和动作需要分别比较，不能仅凭 ontology 名称认定产品等价。
- [Agent 记忆系统](../../agent-memory/README.md)：区分交互历史、业务定义、Preview learnings 和一次调用的输入。
- [AI 与 Agent 安全](../../security/security-101/09-ai-and-agent-security.md)：身份、工具权限、源授权和派生知识应分别验收。

## 图件与发布边界

本页于 2026-12-08 整理入库，事实核查截止 2026-12-02。两张图按 fireworks-tech-graph 的矢量布局与检查方法修订，保留 SVG 可编辑源和 2× PNG，均为职责概括，不是实际部署、性能复现或安全认证；未调用图像生成 API。

图件清单为 `scripts/figures/aws-context.json`，可从仓库根目录重建：

```bash
uv run --no-project --with cairosvg --with pillow python scripts/render_figures.py --embed --id-prefix awsctx-
python3 scripts/render_figures.py --check --id-prefix awsctx-
```

11 月 24 日的预告期结论已由本文差异表更新；[旧版来源](sources.md#旧版来源2026-11-24)仅供历史对照，不代表 GA 后现状。本次发布不包含 AWS 账号接入、付费服务调用或生产测试。
