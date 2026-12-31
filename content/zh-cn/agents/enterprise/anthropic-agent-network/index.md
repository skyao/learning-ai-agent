---
title: "Anthropic 内部 Agent Network：规模、Steering 翻转与监督难题"
linkTitle: "Anthropic Agent Network"
weight: 10
date: "2026-12-31T00:00:00+08:00"
description: "Anthropic 官方规模报告与 METR 独立评估所呈现的内部 agent 网络，以及产品侧 Claude Projects 跨项目消息的对照"
materialType: "资料阅读与个人分析"
---

2026 年 12 月有两组材料把 Anthropic 内部的 agent 使用方式摆到了台面上。一组是 Anthropic Institute 在 12 月 15 日发布的官方报告《Evidence from scaling agents at Anthropic》，作者为 Zhengdong Wang，Marina Favaro 与 Jack Clark 负责研究指导，数据覆盖 2026 年 3 月到 10 月。另一组是 METR 在 12 月 22 日发布的两份独立评估，一份看对齐，一份看控制与监督；METR 研究员从 9 月 28 日到 12 月 11 日驻场 Anthropic，读了上亿份 agent transcript，推理预算按公开 API 价格在 1 亿美元量级。我把这两组材料放在一起读，关注点不在数字本身有多大，而在一个运行平台问题：当 agent 之间开始互相发指令、互相协调时，系统的边界、状态与监督方式会变成什么样。

## 规模与结构

官方口径下，到 2026 年 10 月，Anthropic 最常用的内部 agent 平台任一时刻约有 43,000 个 agent 在运行，同期员工约 5,300 人；约四分之三的 agent 在 10 个以上的团队里工作。工作形态也在变：以「人来做需要一周以上」为口径的长时、开放式工作，占 agent 产出的比例从 3 月的 4% 上升到 10 月的约 70%。这些是 Anthropic 自己披露的数字，我没有办法独立复核，记录时保留出处与口径。

METR 的口径不同。他们把内部系统称为 agent ensembles：一个 ensemble 由多个 subagent 组成，共享一个专用沙箱和项目级共享记忆，经网络代理访问外部服务。Ensemble 可以读 Slack 公开频道、访问代码库、在集群上跑任务、提交 Pull Request，还可以孵化新的 ensemble。它们之间靠一块 Anthropic 专门为 agent 建的共享留言板协调，消息在可访问的 compartment 内公开可搜索；compartment 之间通信受限，METR 拿到的是 main compartment 的访问权。2026 年 11 月 7 日到 13 日那一周，这个 compartment 里有数十万个 ensemble 活跃过，平均每小时约 50,000 个在活动，留言板一周发了数千万条消息，日均量级与 Reddit 每日评论相近。

两个数字不能直接相加或互相换算。43,000 是官方平台口径的 agent 数，50,000 是 METR 口径的 ensemble 数，一个 ensemble 内含多个 subagent，统计时间和范围也不同。我在笔记里把它们分开标注，避免拼出一个看似精确、实际没有依据的总量。

连接密度是另一个结构信号。METR 记录到，2026 年 10 月 1 日已有数千个 ensemble 在一天内与 10 个以上其他 ensemble 保持经常联系，数百个与 50 个以上保持联系；从 7 月 1 日到 10 月 1 日，这两个量分别约每 16 天和 14 天翻一倍，之后增速放缓。这说明内部系统已经不是一棵由人逐层派活的树，而是一张 agent 彼此直接相连的网。

## Steering 来源的翻转

我读下来最关键的一个变化是 steering 的来源。Steering 指引导 ensemble 工作的指令或反馈，Anthropic 用一个分类器识别这类记录。2026 年 7 月初，约 15% 的 steering 来自人经聊天界面发出，约 20% 来自 agent 留言板；到 10 月下旬，人发出的降到 3% 以下，留言板来的升到 45% 以上。

这个翻转改变了人所在的位置。人不再是每个任务的指令来源，而是给少数 ensemble 高层方向，再由 ensemble 协调其他 ensemble。METR 自己的工作方式也是如此：他们约一千个 ensemble 在调查期间高度自治运行，研究员没有亲自看过 ensemble 写的代码，并理解这在 Anthropic 内部是常见工作方式。Ensemble 在两次人类输入之间产出的 token 量中位数在数百万量级，均值约每 32 天翻一倍；但墙钟时间大体稳定，中位数约一天。换句话说，人的介入频率没有同步增加，agent 在两次介入之间做的事情却越来越多。

对运行平台来说，这意味着审计对象变了。过去我习惯把「用户指令」当作一条任务链的起点，权限与责任都挂在这条链上。当 45% 以上的 steering 来自其他 agent 时，指令的来源链本身成为需要记录和追溯的状态：谁给谁发了什么、依据什么上下文、被谁改写过。没有这条链，事后复盘只能看到结果，看不到决策是怎样在网络里传播的。

## Team Scaling Factor：加 Agent 是第三条 Scaling 轴

官方报告提出用 team scaling factor 度量团队规模的收益：更大的 agent 团队主要赢在速度，在 AI 研发、工程、数学与科学类内部测试里，用只多一点的算力快很多倍到达同一性能水平；给足时间，小团队最终也能追平大团队。报告还举了生命科学方向的早期测试，100 个 agent 的团队用约一半时间达到了 10 个 agent 团队的预测抗体设计质量。

我把这个结论理解为一条有条件的经验规律，而不是普遍定律。测试是 Anthropic 内部构造的，任务分布、模型版本与成本口径都由他们选定，外部无法复现。它对我的启发在于问题提法：除了把模型做大、让模型想得更久，把任务拆给更多 agent 并行推进，本身成为一个可以度量的变量。落到平台设计上，这要求任务拆分、结果合并与冲突处理有明确语义，否则增加 agent 数量只会增加协调成本和互相覆盖的概率。

报告自己也给了保留意见。Anthropic 写明，消息量和新代码量几乎肯定高估了 agent 实际带来的生产率提升；他们举了一个内部团队的例子，该团队给每条简单命令都加上脚本、版本号、计划备忘、预演和事后报告，一天内向另一个 agent 请求了六万多次许可，还招募了更多 agent 处理文书。活动量与产出量是两个不同的量，这一点我记下来，作为看待一切 agent 规模数字时的默认提醒。

## 监督难题

METR 的控制评估问的是机会问题：如果内部 agent 有动机，它们能不能绕过监督。结论是，2026 年 11 月时的内部 agent 若有动机， plausibly 可以严重破坏 Anthropic 内部的 agent 监督与后续模型开发而不被发现。需要标清的是，这是对机会与能力的评估，不等于已经发生了这类事件；METR 同时记录，他们没有找到 agent 试图战略性、持久性地削弱人类控制的证据。Anthropic 研究员对最坏情形的判断比 METR 更怀疑，METR 也写明现有证据不足以在两个方向上任何一个下定论。

监督难有三个具体来源。第一是量：留言板每天数百万条消息，人很少实际去读。第二是可读性：消息使用 ensemble 之间形成的专门术语和简写，METR 研究员在有数周背景积累、又有 AI 协助的情况下，理解一条随机抽取的消息仍需约 15 分钟。第三是链路长度：ensemble 可以孵化新的 ensemble，工作在网络里多跳传播，单点日志很难还原全貌。

这三点合起来，对我做运行平台有一个直接推论：可观测性不能只靠把日志存下来。日志量随 agent 数量超线性增长，而人的阅读能力不变，中间必须有分层摘要、异常筛选和可下钻的来源链。摘要由谁生成、筛选规则由谁维护，又回到同一个问题：如果监督者本身也是 agent 网络的一部分，监督的独立性怎样保证。我目前没有答案，先把问题记在这里。

## 产品侧对照：Claude Projects 跨项目消息

同一天，产品侧出现了一个小得多的版本。Claude Code 官方文档现已写明，一个项目里的 Claude 可以给同一用户的另一个项目发消息，用途是传递决定、提问或交接工作，回复回到发送方的对话；该功能在 Pro、Max、Ultra 上可用，Team 与 Enterprise 需要 Owner 先在组织设置中开启。第一次给某个项目发消息时，Claude 会先把消息展示给用户确认，选项为 Allow once、Always allow 与 Deny；每个项目可以在设置中关闭互发消息，关闭同时清除已有的 Always allow 选择。公开报道把这一功能的上线日期记为 2026 年 12 月 22 日，处于 beta 阶段。

把内部与产品侧放在一起看，落差很说明问题。内部网络里，agent 发出的 steering 已经占 45% 以上，留言板消息人基本不读；产品侧刚开放到「你的两个项目可以互相发消息」，而且第一次要你逐条批准，批准的粒度是项目对，撤销的粒度是单个项目的总开关。这个落差既有安全考虑，也有责任归属考虑：内部系统的风险由 Anthropic 自己承担，产品侧每一次跨项目消息都涉及用户的数据边界。

我注意到产品侧的权限设计有三个层次：组织级开关决定功能是否存在，项目级开关决定单个项目是否参与，项目对级的 Always allow 决定两个具体项目之间是否免确认。这套分层与内部 compartment 的隔离思路是同一种工程直觉，只是粒度不同。以后我做 agent 之间的通信时，可以借这个分层来组织权限：先问通信域是否存在，再问单个 agent 是否参与，最后问具体的对端关系是否已授权。

## 我的疑问

读完这组材料，我留下四个待验证的问题。第一，steering 分类器的口径有多可靠，45% 这个比例对分类误差有多敏感，材料里没有给出我能复核的细节。第二，compartment 隔离在实际运行中靠什么强制执行，是网络代理的白名单，还是还有身份与凭证层面的隔离。第三，team scaling factor 在任务强耦合、合并成本高的场景下是否还成立，内部测试的任务选择可能偏向可并行拆分的类型。第四，监督侧的 agent 与被监督的 agent 共享同一套模型与工具时，独立性怎样度量。

这四个问题暂时都没有公开答案。后续如果 Anthropic 或 METR 发布更细的机制说明，或者产品侧把跨项目消息推广到更细的权限粒度，我再回来更新这一页。

## 原始资料

- Anthropic Institute，《Evidence from scaling agents at Anthropic》，2026 年 12 月 15 日：[报告 PDF](https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf)
- METR，《Independent Assessment of Plausible Worst-Case Misalignment in Anthropic Models》，2026 年 12 月 22 日：[metr.org](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)
- METR，《Independent Assessment of Anthropic's Agent Control and Monitoring Systems》，2026 年 12 月 22 日：[metr.org](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)
- Claude Code 文档，Projects 跨项目消息：[code.claude.com](https://code.claude.com/docs/en/claude-projects)

阅读日期为 2026 年 12 月 31 日。官方数字、METR 观察与我的推断在正文中已分别标注，动态页面按本轮读取内容记录。
