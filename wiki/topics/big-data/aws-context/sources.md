# AWS Context：GA 一手来源与证据边界

GA 版事实核查截止 2026-12-02（Asia/Shanghai），2026-12-08 整理发布。本次发布不宣称重新访问、复核或实测所有来源。C1–C13 为商业与发布资料，T1–T28 为技术合同，共 41 项；S 系列仅保留 2026-11-24 历史来源及其旧核查结论。

官方描述不等于本 Wiki 实测；分析、算术与 PoC 建议分别标注。服务 GA 不等于所有连接器或增强能力 GA。原始调研没有登录账号、读取凭证、部署资源或调用付费服务。

## GA 商业与发布来源（C 系列）

以下网址均为一手来源。无日期的文档按核查时可读内容处理，不推断条目加入日期；定价与文档后续可能更改。

### C1

- 来源：AWS What's New，AWS Context is now generally available。
- URL：https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/
- 日期：正文显示 2026-12-01。
- 支持：服务 GA、三个区域。不能证明所有子功能 GA。

### C2

- 来源：AWS Context 产品主页。
- URL：https://aws.amazon.com/data/context/
- 日期：页面未显示正文发布日期；核查于 2026-12-02。
- 支持：真实产品路径、开始使用导向及产品定位；区域结论采用 C1。

### C3

- 来源：AWS Context pricing。
- URL：https://aws.amazon.com/data/context/pricing/
- 日期：正文无独立发布日期；核查于 2026-12-02。
- 支持：免费来源范围；按秒的 agent 工作、图存储小时计量；免费层表格、FAQ、示例及不一致；预算配置尚未推出。

### C4

- 来源：AWS Context features。
- URL：https://aws.amazon.com/data/context/features/
- 日期：正文无独立发布日期；核查于 2026-12-02。
- 支持：逐服务／引擎 GA 和 public preview 清单；Databricks／Snowflake preview；非结构化来源列项；部分能力 preview。

### C5

- 来源：AWS Context User Guide，Region availability。
- URL：https://docs.aws.amazon.com/context/latest/userguide/what-is-regions.html
- 日期：页面未显示发布日期。
- 支持范围：区域章节目录；具体支持区域与跨区域规则已继续读取叶子页，分别见 C12、C13。

### C6

- 来源：AWS Context User Guide，Connecting data sources。
- URL：https://docs.aws.amazon.com/context/latest/userguide/connecting-data-sources.html
- 日期：页面未显示发布日期。
- 支持：每 Agent Context 最多绑定 20 个 connections；Connection 可跨 Agent Context 复用。

### C7

- 来源：AWS Context User Guide，Unstructured sources。
- URL：https://docs.aws.amazon.com/context/latest/userguide/unstructured-sources.html
- 日期：页面未显示发布日期。
- 支持：非结构化来源通过 Bedrock Managed Knowledge Bases 接入；来源列表和关联服务前提。
- 不支持：本轮不能从该页为 Google Drive、Slack 分别确认 GA/preview 状态。

### C8

- 来源：AWS Context User Guide，Getting started with AWS Context。
- URL：https://docs.aws.amazon.com/context/latest/userguide/getting-started.html
- 日期：页面未显示发布日期。
- 支持：Glue 与 Bedrock managed KB 示例会在用户账号创建资源，删除前持续计费；不证明示例为强制部署前提。

### C9

- 来源：Strands Agents 官方 GitHub，Stash。
- URL：https://github.com/strands-agents/stash
- 日期：README 未显示独立发布日期。
- 支持：preview、Apache-2.0、与 AWS Context／AgentCore Memory／knowledge bases 的关联，以及本地 daemon。
- 不支持：独立 Stash 托管服务零价格或 underlying AWS 资源免费。

### C10

- 来源：Amazon Bedrock pricing。
- URL：https://aws.amazon.com/bedrock/pricing/
- 日期：页面未显示独立发布日期。
- 支持：Bedrock 有独立模型与 Managed Knowledge Bases 存储／检索计费；不能用它推导 Context 内部 token 逐项透传账单或 Context 专用引擎报价。

### C11

- 来源：AWS Context User Guide，Third-party catalogs。
- URL：https://docs.aws.amazon.com/context/latest/userguide/third-party-catalogs.html
- 日期：页面未显示发布日期。
- 支持：Databricks／Snowflake 经 Glue connections 接入，以及这两类节点在 Graph explorer 隐藏的限制。发布阶段采用 C4，不能从教程反推 GA。

### C12

- 来源：AWS Context User Guide，Supported Regions。
- URL：https://docs.aws.amazon.com/context/latest/userguide/what-is-supported-regions.html
- 日期：页面未显示发布日期；核查于 2026-12-02。
- 支持：北弗吉尼亚、俄勒冈、爱尔兰三个区域，与 GA 公告一致。

### C13

- 来源：AWS Context User Guide，Cross-Region considerations。
- URL：https://docs.aws.amazon.com/context/latest/userguide/what-is-cross-region.html
- 日期：页面未显示发布日期；核查于 2026-12-02。
- 支持：不支持跨区域访问；数据源、Glue connection、knowledge base 须与 Agent Context 同区域；使用另一区域数据应在该区域创建 Agent Context。
- 最短原文：`AWS Context doesn’t support cross-Region access.`（6 词）；不延伸为未获证实的数据驻留或模型执行位置保证。

## 技术来源索引（T 系列）

以下均为本轮读取的 AWS 官方技术文档或官方 SDK 文档。未显示独立发布日期的页面只按本次可读内容使用，不推断功能上线日期；不能由 API 存在反推所有关联功能 GA。

### T1

- [Key resources](https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html)：Agent Context、Connection、Ontology、Curation policy 和 Change set 的资源职责。

### T2

- [Architecture layers and end-to-end flow](https://docs.aws.amazon.com/context/latest/userguide/how-it-works-architecture-flow.html)：入图、治理、检索与查询的职责划分；不是客户账户的实际部署证明。

### T3

- [Comparing the two paths](https://docs.aws.amazon.com/context/latest/userguide/how-it-works-path-comparison.html)：结构化元数据与非结构化内容的入图差异。

### T4

- [How AWS Context answers questions over structured data](https://docs.aws.amazon.com/context/latest/userguide/how-aws-context-answers-questions-over-structured-data.html)：图上下文如何参与表选择与 SQL 查询，不承诺所有任务正确。

### T5

- [Query tables with ExecuteSql](https://docs.aws.amazon.com/context/latest/userguide/query-tables-with-executesql.html)：只读 SQL、支持路径、行数、响应大小与执行时间限制。

### T6

- [How access controls apply when AWS Context queries data](https://docs.aws.amazon.com/context/latest/userguide/how-access-controls-apply-when-aws-context-queries-data.html)：调用者凭证、connection data access role、源查询授权与连接选择。

### T7

- [The AWS Context MCP server](https://docs.aws.amazon.com/context/latest/userguide/mcp-server.html)：MCP 接入和工具分页；不将工具存在等同于授权。

### T8

- [Authentication and identity for MCP](https://docs.aws.amazon.com/context/latest/userguide/authentication-and-identity-for-mcp.html)：Streamable HTTP、SigV4、`context-mcp` 与操作权限，以及用户身份传播。

### T9

- [Supported ontology file format](https://docs.aws.amazon.com/context/latest/userguide/ontology-formal-files.html)：OWL/RDF 与 Turtle 导入合同；发布阶段另以 C4 为准。

### T10

- [How business rules are used](https://docs.aws.amazon.com/context/latest/userguide/ontology-business-rules-preserved.html)：业务规则作为 LLM 上下文，不是确定性规则执行或形式化约束保证。

### T11

- [How trace analysis works](https://docs.aws.amazon.com/context/latest/userguide/feedback-how-it-works.html)：trace、学习／修改提议与验证流程；不是模型权重训练或业务正确性认证。

### T12

- [Who can see learnings from your traces](https://docs.aws.amazon.com/context/latest/userguide/feedback-visibility.html)：用户和 session readers 的可见性边界，不能泛化为默认组织级共享。

### T13

- [Unstructured sources: ACLs on content from multiple documents](https://docs.aws.amazon.com/context/latest/userguide/source-acls-unstructured-multiple-documents.html)：重复实体的首个文档 ACL 与移除行为；不泛化到所有结构化图节点。

### T14

- [AWS-native structured sources: metadata vs. data access](https://docs.aws.amazon.com/context/latest/userguide/source-acls-structured-metadata-vs-data.html)：图元数据读取与源数据权限的区别。

### T15

- [Step and time limits](https://docs.aws.amazon.com/context/latest/userguide/control-scope-depth-and-timing.html)：Agentic retrieval 步数、同步／流式固定时限与提前结束的处理。

### T16

- [AgenticRetrieve API](https://docs.aws.amazon.com/context/latest/APIReference/API_AgenticRetrieve.html)：同步操作的公开请求／响应合同，与 T25 的描述存在需要实测澄清之处。

### T17

- [What an evaluation measures](https://docs.aws.amazon.com/context/latest/userguide/eval-what-it-measures.html)：上下文评测的目标与信号；不替代任务、安全与成本验收。

### T18

- [Continue a conversation](https://docs.aws.amazon.com/context/latest/userguide/continue-a-conversation.html)：消息历史由客户端提供；session 标识不是完整的自动会话状态存储。

### T19

- [AWS Glue Data Catalog](https://docs.aws.amazon.com/context/latest/userguide/how-it-works-related-glue.html)：Glue 元数据与业务定义的复用关系。

### T20

- [Amazon Neptune Analytics](https://docs.aws.amazon.com/context/latest/userguide/how-it-works-related-neptune.html)：Context 托管图资源，客户通过 Context 而不是直接操作底层图消费能力。

### T21

- [Combine data from several sources in one question](https://docs.aws.amazon.com/context/latest/userguide/combine-data-from-several-sources-in-one-question.html)：源查询与共享执行环境中的中间结果组合，不支持“查询结果永不移动”的推断。

### T22

- [Sync schedules and manual refresh](https://docs.aws.amazon.com/context/latest/userguide/sync-schedules.html)：Glue／MKB 事件驱动与第三方 catalog 的 DAILY 同步，不外推统一硬新鲜度 SLA。

### T23

- [Unstructured sources: syncing ACL changes](https://docs.aws.amazon.com/context/latest/userguide/source-acls-unstructured-sync.html)：源授权变化、读取时检查和无法确认权限时的行为。

### T24

- [How structured data grounding works](https://docs.aws.amazon.com/context/latest/userguide/ontology-grounding-how-it-works.html)：表级概念关联、提议和复核；不从各列值建立逐行实体。

### T25

- [Use the AWS SDKs and agent frameworks](https://docs.aws.amazon.com/context/latest/userguide/sdks-and-frameworks.html)：SDK 与流式路径；其中同步检索只经 MCP 的描述与 T16/T26 不一致。

### T26

- [Boto3 Context client](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/context.html)：正式 SDK client 方法列表，包括同步与流式检索；未实际调用验证服务端行为。

### T27

- [Data protection](https://docs.aws.amazon.com/context/latest/userguide/data-protection.html)：加密、trace 数据处理和保留范围；不能代替客户自己配置的日志或派生知识生命周期。

### T28

- [Reuse ontologies, policies, and mappings across environments](https://docs.aws.amazon.com/context/latest/userguide/promote-export-import.html)：复用已发布资源、目标环境重建 mapping、跨账号按原始文件重建，以及无独立 export／import 操作；不能外推为完全不可迁移或完整图谱可移植。

## 旧版来源：2026-11-24

以下全部 S 系列及末尾检索边界属于 2026-11-24 的历史核查，不应当作当前开放、接口、价格或功能状态。GA 结论应读取上方 C／T 系列及[新版正文](README.md)。

### S1

[AWS Machine Learning Blog：Context intelligence for your data and AI agents at scale](https://aws.amazon.com/blogs/machine-learning/context-intelligence-for-your-data-and-ai-agents-at-scale/)

- 发布日期：2026-06-17，与 S2 交叉核对。
- 支持：Coming soon 标注、业务上下文图、API/MCP 接入方向、人工治理、使用反馈、Iceberg/S3 和权限设计。
- 不支持：完整接口清单、底层图引擎、性能验证或正式开放状态。

### S2

[AWS Machine Learning Blog：Mailan Lee 作者索引](https://aws.amazon.com/blogs/machine-learning/author/mailan/)

- 支持：S1 的发布日期交叉核对。
- 不作为服务开放状态或功能规格证据。

### S3

[AWS News Blog：Top announcements of the AWS Summit in New York 2026](https://aws.amazon.com/blogs/aws/top-announcements-of-the-aws-summit-in-new-york-2026/)

- 发布日期：2026-06-17。
- 支持：与 S1 同期的 Coming soon 标注、数据关系与知识图谱、运行时 agentic search 的定位。

### S4

[AWS What's New：Context Ontology Accelerator 发布公告](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-context--ontology-accelarator-generally-available/)

- 发布日期：2026-07-31。链接中的双连字符与拼写按实际页面保留。
- 支持：COA 开源可获取；自定义 ontology 的 Context 原生全托管能力在该公告中仍为未来事项。
- **不支持 Context 托管服务自身 GA。** 也不能用 7 月公告直接证明 11 月的全部状态。

### S5

[AWS CloudTrail：Logging network activity events](https://docs.aws.amazon.com/en_us/awscloudtrail/latest/userguide/logging-network-events-with-cloudtrail.html)

- 支持：AWS Context 的 `context.amazonaws.com`、`context-mcp.amazonaws.com` 事件源记录。
- 本次页面未显示该服务条目的加入日期。
- 不据此推导可调用 endpoint、IAM prefix、区域、API 工具或 GA。

### S6

[AWS IAM：Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)

- 用途：IAM 文档检索入口。
- 本次检查不是完整逐服务枚举，不据此证明 Context IAM 文档不存在。

### S7

[AWS CLI：命令参考目录](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/index.html)

- 本次呈现目录未出现 Context 命令。
- 不据此排除受限接口或全部 SDK 支持。

### S8

[Boto3：服务参考目录](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/index.html)

- 本次正文提取只显示部分内容，未完成服务枚举。
- 专用 Context client 未确认，但不能写成“不存在”。

### S9

[Amazon Bedrock：Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)

- 支持：知识检索、图与结构化数据源接入，以及当前 Managed Knowledge Base 的多步检索与推理。
- 不支持 Context 的完整集成合同，也不能简化成“RAG 只做向量检索”。

### S10

[Amazon Bedrock AgentCore：Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)

- 支持：短期交互事件和长期记忆的定位。
- 不支持 Context 内部实现，也不代表正式政策可从会话中自动推断。

### S11

[AWS Glue：Getting started with business context](https://docs.aws.amazon.com/glue/latest/dg/catalog-business-context-getting-started.html)

- 支持：Data Catalog 的业务术语、资产元数据、语义搜索、Agent skill，以及本次页面的 preview 标注。
- 不据此确认其与 Context 的数据模型和定义权威来源。

### S12

[AWS 官方 COA 文档](https://aws.github.io/context-ontology-accelerator/)

- 支持：自管理方案、语义建模、复核与 Agent 使用流程。
- 不将示例组件或性能外推到 Context 托管服务。

### S13

[AWS 官方 COA GitHub 仓库](https://github.com/aws/context-ontology-accelerator)

- 支持：源码入口与部署到用户 AWS 账户的自管理方式。
- 不支持 Context 托管服务的价格、安全、性能或 SLA。

### 检索与可用性边界

原调研检查 AWS 官网、What's New、官方文档、AWS GitHub、CLI 与 Boto3 目录。未采用社区文章、搜索摘要或第三方 Marketplace 内容作为产品承诺。

候选产品路径 `https://aws.amazon.com/context/` 与 `https://aws.amazon.com/aws-context/` 在本次工具访问中未取得正文；这不是已验证 HTTP 404，不能排除其他路径或受邀开放。

本轮未确认独立定价、区域、配额、完整 API/MCP 清单或账号级接入。公开资料可更新；有新公告时应复核来源日期和状态，而不是把旧页的 Coming soon 当作永久结论。
