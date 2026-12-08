# Learning Wiki

用于持续记录、整理和复盘个人学习内容的公开知识库。

[网页阅读](https://ianliyi1996.github.io/learning-wiki/) · [GitHub 仓库](https://github.com/IanLiYi1996/learning-wiki)

## 导航

- [收件箱](wiki/inbox/README.md)：暂未分类的想法、链接和速记
- [主题笔记](wiki/topics/README.md)：按知识领域整理的长期笔记
- [项目学习](wiki/projects/README.md)：围绕具体项目形成的实践记录
- [学习资源](wiki/resources/README.md)：书籍、课程、论文和工具
- [笔记模板](templates/learning-note.md)：新建学习笔记时使用

## 已整理的专题

- [Agent 记忆系统](wiki/topics/agent-memory/README.md)：六章连接跨会话状态、dreaming、wiki／检索、评测、权限与版本治理；对读 Anthropic 原文，配术语、一手来源和四个离线练习
- [连续扩散与 Flow 语言模型](wiki/topics/deep-learning/continuous-language-models/README.md)：八章以 alphaXiv 综述为入口，讲透联合分布、表示、flow matching、少步映射和质量／成本；配来源边界与五个离线练习
- [Agent Sandbox、容器与 microVM](wiki/topics/agent-sandbox/README.md)：十章讲透隔离原理、生命周期与生产选型；对照 gVisor、Firecracker、Kata、Wasm、机密计算及主流平台，含网络与凭证、四张图、三个离线练习和一手来源
- [Unified Training／统一训练 101](wiki/topics/deep-learning/training/unified-training/README.md)：九页、十张原创图，从成功条件分布与 MaxRL 到 token 分母、异步系统、混合调度和计算预算；附标准库验算与一手证据边界
- [云与应用安全体系 / AWS Continuum L200](wiki/topics/security/README.md)：新增十章体系读本，串起治理、身份、网络、数据、应用、供应链、容器、响应、Agent 与恢复；两套读本共 26 张图，含客户方案、学习路线与无网络练习
- [深度学习专题解读](wiki/topics/deep-learning/README.md)：按七个方向细分，新增实时全双工交互；保留 [PixelBench](wiki/topics/deep-learning/vision/pixelbench/README.md) 的文本像素与 PRT、[EmbeddingGemma 2](wiki/topics/deep-learning/vision/embeddinggemma-2/README.md) 的统一向量与训练配方，以及训练、扩散、硬件和权重读本
- [实时全双工交互 / Higgs Realtime Duplex](wiki/topics/deep-learning/realtime-interaction/README.md)：六章连接轮次控制、语音编解码、后台工具、MOPD 与交互评测；附术语、一手证据和四个免费离线练习
- [MoE 与 Swarm：稀疏计算与集体协作](wiki/topics/deep-learning/training/moe-and-swarms/README.md)：结合 Hugging Face MoE 手册与 General Reasoning RLCR；分清模型内路由与模型外组织，附机制、教学算例、预算匹配评测和一手来源
- [AI 自我改进与自动科研](wiki/topics/deep-learning/self-improvement/README.md)：八章解释答案、系统和改进器的不同变化，连接算法发现、科学家智能体与工业研发；六张机制图、49 组来源和三个免费离线练习
- [OpenMOSS 研究路线与技术机制](wiki/topics/deep-learning/openmoss/README.md)：11 条研究方向、14 篇深解，连接多模态表示、语音与视频、具身行动、Agent、后训练、安全与可解释性；附学习路线和固定来源
- [支付行业 101](wiki/topics/payments/README.md)：22 课、32 张中文机制图，含 12 课主干与 10 课领域补全；从卡、钱包与跨境，扩展到订阅、终端、商户运营、流动性、安全、中国支付和数字货币
- [区块链原理、生态与钱包工程](wiki/topics/blockchain/README.md)：34 课白话图解、30 张原创图、行业现状、PPT 60 页主题梳理、7 章工程基础及 6 篇完整升级教程；新增 [2026-10-30 币安安全事件解读](wiki/topics/blockchain/binance-security-incident-2026-10-30.md)
- [链上美股与股票永续](wiki/topics/blockchain/equity-perpetuals/README.md)：八章系统扫盲，分清真实股份、股票代币与永续；讲透价格锚定、资金费、套利、清算、公司行动与保护边界，附四张图、五组离线算例和一手来源
- [Shader 与 Web 渲染](wiki/topics/rendering/README.md)：GPU 管线、WebGL、Three.js、PBR、性能调试与 WebGPU/TSL
- [Physical AI](wiki/topics/physical-ai/README.md)：业界产品、底层原理与 GTC 归档；新增 Pollen Robotics 六章图文源码解读，连接 SDK、遥操作、数据、仿真、学习与执行器
- [大数据技术](wiki/topics/big-data/README.md)：技术分层、学习路线与 Palantir 研究；[AWS Context GA 深度调研](wiki/topics/big-data/aws-context/README.md) 更新两条入图路径、实际 API、权限、价格与 Preview 边界，配两张图及 41 项一手来源

## 使用方式

1. 新内容先记入 `wiki/inbox/`。
2. 定期整理到 `topics/`、`projects/` 或 `resources/`。
3. 在笔记之间使用相对链接建立关联。
4. 每次学习结束后记录结论、问题和下一步行动。

## 文件命名

推荐使用小写英文和连字符，例如：

```text
transformer-attention.md
python-asyncio.md
```

