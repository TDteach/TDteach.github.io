# 2026-12-10

## AdamW 恢复更倚重连贯的矩历史，而非较新的状态

*[Newer Is Not Always Better: The Joint Role of AdamW Moment Histories](https://arxiv.org/abs/2612.11735v1)*

### 变化

本文针对一种具体的恢复失误：把矩估计的新鲜程度视为充分条件，即使一阶矩和二阶矩张量来自不兼容的历史。受控的 AdamW 矩移植直接检验这一点：只改变两个矩的来源时点，不改变模型权重。在测试的 Pythia 1B/6.9B 和 Mistral 7B 配置中，历史相匹配的矩配对始终优于“较新的第一矩／较旧的第二矩”这一不匹配对照；报告中起组织作用的变量是来源配对，而非单独的新鲜程度。

### 机制

作者提出的解释是一种历史覆盖条件。加权柯西–施瓦茨论证给出一个界：当二阶矩的历史覆盖一阶矩所表示的梯度时，一阶矩的平方不超过某个系数乘以二阶矩。该系数取决于来源间隔以及 \(q=\beta_1^2/\beta_2\)。如果一阶矩的历史延伸到二阶矩历史之外，这个与幅度无关的界便不适用。因此，该包络是兼容性诊断，而不是有益更新的保证：方向反转的一阶矩也可能满足它，却仍然产生上升方向。

### 决定性证据

作者在一个 70M 模型中沿两条受控参数路径改变 \(q\)，检验该界的预测。将 \(q\) 从 0.95 提高到 1.05 后，每个受测的种子—阶段组合中，覆盖侧的响应强度都提高了；但按绝对值衡量，未覆盖区域仍然造成更大损害。另一项等半径输出头干预显示，不匹配诱发的方向比覆盖方向或随机方向产生大得多的功能响应，中位绝对响应比分别为 18.2× 和 160.4×。在延长的续训中，这种偏移仍然存在：经过 1,024 次更新后，age-16 不匹配组的中位端点超额 NLL 为 0.1068 nats/token，而覆盖顺序对照组的结果接近零。

### 实际恢复规则

由此得到的策略是有选择性的：保留二阶矩，并重建一阶矩。在四个原生 OLMo 恢复状态中，这使序列化检查点载荷从 17.819 GB 降至 11.879 GB，节省三分之一，同时使后期验证表现接近匹配的 FULL 参照。在报告的比较中，同等比例的节省也可与 BF16 存储结合。在相同的缩减后载荷下，从第一矩重建第二矩优于丢弃第二矩，但保留实际的第二矩历史效果更好。

可迁移的实验是：在固定检查点条件下，比较历史相匹配与不匹配的矩时点配对，然后再决定省略哪个优化器张量。关键研究问题是：在这些受测轨迹之外，覆盖包络能否预测恢复质量。

### 适用边界

最主要的限制是重复验证范围：最高层级的独立单位是一条训练轨迹，而四个原生 OLMo 状态来自两个相关要素和两个阶段，且共享祖先。因此，三分之一的缩减是针对这些恢复状态的证据，并不构成对其他优化器、模型或独立训练谱系的普遍保证。

阅读本文，了解一种具体的优化器状态消融实验：它将矩的时点与矩的配对分开考察；随后评估检查点缩减三分之一的效果，同时不预设这一结果能推广到受测的相关 OLMo 恢复状态之外。

[abstract; Section 3, S3.p2; supporting values in Appendix I, A9.T6 and A9.T8; Section 4, S4.SS0.SSS0.Px1; bound in S4.E6; Appendix J, A10.SS4.SSS0.Px2; Section 4, S4.SS0.SSS0.Px2.p1; Section 5, S5.SS0.SSS0.Px1.p1; Section 5, S5.SS0.SSS0.Px2.p2; Section 6, S6.SS2.SSS0.Px1.p2; Table 2, S6.T2; Section 6, S6.SS2.SSS0.Px2.p1; Appendix K, A11.SS1.SS0.SSS0.Px2 and Table 18; Appendix B, A2.SS0.SSS0.Px1; Appendix K, A11.SS0.SSS0.Px1](https://arxiv.org/abs/2612.11735v1)

## IMPACT 以单次调用替换来衡量随机智能体续接

*[IMPACT: Measuring Conditional Workflow Responses to Single-Span Model Substitution in Stateful LLM Agents](https://arxiv.org/abs/2612.11747v1)*

智能体的一次调用并非独立请求：其输出可能改变后续动作、状态转移、观测和计算。因此，局部模型质量与调用成本只能部分反映替换效果。

IMPACT 改变了比较单位。它从共同恢复的调用前状态出发，采用四条件方案，分别区分重放保真度、续接变化、基线模型重采样和候选模型替换。它通过重复且匹配的基线续接估计替换效应，并将记录的轨迹视为基线工作流的一次实现。它从局部行为、下游传播、最终任务质量、附带状态结果和资源使用等方面刻画每项干预，而不是把这些方面合并成一个分数。

在涵盖 AppWorld、LoCoMo 和 SWE-bench 的六个队列、四种智能体实现以及 88,080 次在线续接中，基线执行表现出差异。在抽样干预点上，六个列出的队列中，重复基线运行均同时出现成功与失败；Simplified 筛查、选定的 AppWorld 后续实验、Tau2 筛查、扩展 Simplified 筛查、LoCoMo 和 SWE-bench 队列报告的配对计数分别为 1/48、6/18、11/44、23/84、384/2,623 和 3/134。在最终的 134 个点 SWE-bench 队列中，处理组仅在 9.0% 的运行里复现原目标命令，但有 99.5% 通过最终评估器。因此，在这个受测队列中，局部一致性与最终任务成功明显分离。

资源结果也取决于下游行为。在受测的 LoCoMo LangGraph/LangMem 队列中，替换平均少用 2.86k 个 token，并提前 0.84 秒完成，但严格成功率损失 9.8 个百分点；声明为只读的属性并不能保证替换不损害质量。在 SWE-bench 上，节省的 0.61k 个目标 token 被额外消耗的 13.22k 个下游 token 抵消，净平均节省为 -12.61k；报告的总体不确定性不足以证明总体层面的损失可靠存在。

边界很重要：覆盖范围是抽样的且有限，其中包括十段 LoCoMo 对话和四个 SWE-bench Django 实例。响应只体现一组 Qwen3.8-27B 基线／Qwen3.5-9B 候选模型配对及受测工作负载配置。IMPACT 测量的是单跨度替换，而非分叉后持续切换；它也不直接确立硬件或货币成本效应。其图谱整理的是观察到的条件关联，而不是可迁移的模型选择策略，也没有经过留出数据测试的选择器。因此，可复用的研究操作是恢复调用前状态，测量基线的重复运行变异，并在提出任何卸载规则前，将局部、下游、质量、附带影响和资源结果分别考察。

阅读本文，了解如何将小模型卸载设想转化为匹配的、有状态的干预，而不是只比较局部输出。

[abstract; Appendix F, Experimental Inventory; Appendix G, Measured resampling contrast; Section 6.2; Appendix G, Table 16; Section 6.3; Appendix G, Tables 12 and 14; Appendix G, Signed token and time response; Tables 13 and 15; Section 8, Discussion and Conclusion; Appendix I, Screening versus follow-up](https://arxiv.org/abs/2612.11747v1)

## 匹配的纯文本轨迹显示，基于框的视觉定位平均收益很小

*[Seeing Is Not Using: Revisiting Visually Grounded Reasoning in Multimodal Reasoning Models](https://arxiv.org/abs/2612.11792v1)*

视觉定位推理的既有证据难以单独检验：许多早期方案会微调指令模型、通过从更强教师模型蒸馏或依据标注合成来构建轨迹，并且评估时没有使用同一批样本训练的纯文本基线。

本文的对照做法是：在每个轨迹来源内部固定问题、推理文本和答案，然后比较有定位信息的轨迹（+G）与删除坐标片段后得到的纯文本副本（-G）。Self 和 Teacher 的框是在生成推理后插入的；Synthetic 轨迹则利用场景图及其框生成。六种变体使用相同的基础模型、训练问题和 SFT/RL 方案，而 RL 奖励答案正确性与思考格式，不奖励框。模型在涵盖八个能力组的 17 个基准上接受评估。

对受测方案而言，结果几乎为零效应：对三种轨迹来源中的每一种，添加框带来的平均分变化都不超过 0.2 分。轨迹来源的影响更大，可使 17 个基准的平均分最多变化 2.5 分。这意味着，如果只将 Teacher +G 模型与基础模型比较，可能会把一种提升归因于定位信息，而这种提升在很大程度上也保留在 Teacher -G 中。明确的能力层面例外是使用 Synthetic 轨迹进行计数：+G 比 -G 高 7.7 分，且报告的三个计数基准上的差值均为正。作者将此视为特定例外，而非普遍改善。

平均效应较弱并非定位失败所致。在报告的 CV-Bench 深度和距离子集上，三个 +G 模型的 Acc@0.5 达到 89.9–96.9%，平均 IoU 为 0.75–0.85。作者的分析转而表明，模型学到的是定位格式：框指向模型本已关注的区域，后续推理对坐标的依赖小于对词语的依赖，而且框提供的是坐标而非推理步骤。与此一致，从 Self +G 输出中移除坐标后，剩余推理文本比 Self -G 更短。

因此，可迁移的实验是采用配对删除基线：保留轨迹，只移除被认为具有因果作用的表征，然后检验后续计算是否发生变化。本文并未展示一种能使推理依赖定位信息的新方案。其结论仅适用于一个 8B 基础模型、一种有限的 SFT/RL 设置以及坐标框；它没有直接评估图像裁剪或视觉交互。

阅读本文，了解如何用匹配的删除基线检验定位信息是否改变了推理，而不只是改变其格式。

[abstract; Section 3.2, Grounding variants; Section 3.3, Training; Section 4.4, Variation across Capabilities; Table 4; Appendix E, Table 10; Section 7, Limitations](https://arxiv.org/abs/2612.11792v1)

## 没有视频也能取得较高的时间定位分数，而标签惯例会改变模型排名

*[Mind the Floor: How Much of a Temporal Video Benchmark Needs No Video?](https://arxiv.org/abs/2612.11940v1)*

早期审计研究报告称，在 Charades-STA 上，不使用视频的首动词基线优于若干具名检索模型。其检索实验涉及 Charades-STA 和 ActivityNet Captions；**Mind the Floor** 将审计扩展到这两个数据集之外，也扩展到检索任务之外。

本文构建不读取视频帧的全视频区间、固定窗口和规则边界网格，并将它们与已发表结果及受控的开放模型运行进行比较。本文还用原始标签和对同一批视频进行 TimeLens 重新标注后得到的标签，对同一模型预测打分。为区分时长与位置，本文使用 cIoU：保留预测中心，但以真实区间长度替代预测区间长度；此外还探索了留出式的逐模型长度因子。

这一地板效应显著，但有条件限制。最强的无内容基线在九个主要定位基准上的中位数达到已发表最佳分数的 79%，不过已发表结果之间的评估设置并不一致。在本文自己的 ActivityNet Captions 运行中，八个预注册开放视频 LLM 中有三个得分低于全视频基线。这并不能证明这些模型忽略视频：对每个模型打乱视频帧顺序都会降低分数，尽管 ActivityNet 的若干结果仍接近地板。相同的审计思路也适用于事件边界检测：在 Kinetics-GEBD 上，仅依赖时长的规则网格取得官方 F1@0.05 0.737，而 1.5 秒网格在 Avg F1 上以 0.873 与 DDM-Net 持平。

排名检验给出了更明确的结果。在 Charades-STA 上，原始标签与 TimeLens 标签下排名的肯德尔 τb，在 mIoU 下为 0.16，在 cIoU 下为 0.82，因此在这一复现中，预测长度可以解释这一差异的大部分。在 ActivityNet Captions 上，τb 仅从 0.50 变为 0.57；预注册的恢复判据未达到，因此不能仅用长度解释重新标注所导致的排名变化。留出式长度校准属于探索性分析：它将 Charades 上的一致性提高至 0.73，却使 ActivityNet 上的一致性仍为 0.50。

对于新基准，可迁移的做法是公布无视频地板，检验帧敏感性，并在将分数提升解读为定位能力改善之前，报告不同标签集及长度校准后的排名。应将结果视为诊断而非定论：不同模型的方案并不一致，排名检验涉及的模型池很小，而且本文没有第三套标注，无法判定哪套标签是正确的。

本文适用于审计时间定位分数究竟反映视频证据，还是对标注统计特征的拟合：它结合无视频地板、帧打乱和跨标签排名检验；长度解释在 Charades 上成立，却未能解释 ActivityNet。

[abstract; §3 Content-free floors in temporal grounding; Fig. 2; §3 In our own runs; Table 10; §3 Do the models use the video? (exploratory); Appendix B, Table 11; §4.2 Pre-registered tests on Charades (replication); Table 3; §4.2 Pre-registered tests on ActivityNet Captions (confirmatory); §4.2 A usable correction; §5 Temporal grounding; §7 Limitations](https://arxiv.org/abs/2612.11940v1) · [Section 3.2, paragraph 4; Section 4, paragraph 4](https://arxiv.org/abs/2009.00325v2)

## 基准可靠性会随主张和模型总体而变化

*[Benchmarks as Measurement Instruments: Quantifying Signal and Noise for More Efficient AI Evaluations Under Distribution Shift](https://arxiv.org/abs/2612.12308v1)*

本文将评估可靠性表述为测量问题，并区分模型比较的可靠性与对新的相似任务作绝对性能判断时的可信度。因此，其结果取决于预期主张、模型总体、任务集合和评估设计。

对于共享 \(n\) 个项目的相对比较，本文定义 \(G(n) = σ²M / (σ²M + σ²R/n)\)：共同的项目难度会抵消。对于绝对性能主张，本文定义 \(Φ(n) = σ²M / (σ²M + (σ²I + σ²R)/n)\)，因此项目难度会带来误差。这是本文核心的操作层面改变：所用系数必须与评估意在支持的决策相匹配。

这一差别也厘清了本文相较于邻近方法的新增贡献。一项给出的先前研究用少量核心项目估计目标模型在完整基准上的均值；另一项则根据性能差距测量模型两两之间与完整基准排名的一致性。本文则针对明确界定的任务集合估计方差分量，并预测不同评估设计下的可靠性。可迁移的工作流程是：先明确主张和目标总体，再决定是增加项目、重复运行、改进评判，还是增加另一种评估条件。

关于前沿模型的结果警示了模型总体偏移问题：在至少有 20 个模型的 108 个基准中，只有 44% 在前十名模型之间的比较上达到 \(G ≥ 0.9\)。报告的相对 SNR 中位数为 5.7，对应约 \(G = 0.85\)；分析还估计，在 14 个基准上，前十名模型之间的方差为零。因此，大型基准可以提供可靠的总体排名，却对少量未来相似任务给出弱得多的证据；工作负载规模以及相对与绝对目标的区别都很重要。

针对项目多、模型少的情形，本文另行提出 \(λ*₆\)：一种利用信号的项目选择器，由较弱的参照模型计算，再应用于较强模型。在所测试的由低到高总体迁移中，选取 10% 的项目后，在 51 个基准—迁移组合中的 46 个组合里，相对和绝对可靠性均优于随机选择；肯德尔秩一致性则在 27 个组合中提高。对于所述的完整二元数据设置，该选择器有闭式计算方法，但它是启发式方法，而非可靠性系数；必须在目标总体上重新估计其可靠性。

适用边界在于效度：基准可靠，并不意味着它能代表部署任务或预期构念。这种分解还假设已界定任务集合内的项目可交换；当每个模型—项目单元格只有一个响应时，模型—项目交互会与其他残差噪声混杂。对于新的评估，应将 \(G\)、\(Φ\) 和 \(λ*₆\) 视为针对特定设计的诊断工具，而非普遍保证；模型总体或任务分布改变后，还需重新验证。

阅读本文，判断一项低成本评估是需要更多项目，还是需要改变测量条件；并检验当评估转向真正关心的模型总体时，其可靠性是否仍然成立。

[abstract; Section 3.3, Eqs. (2)–(3); Section 4.1, Reliability does not necessarily transfer to stronger model populations; Section 4.2, Generalizing Benchmark Results to New, Similar Tasks; Appendix H.3.2, Proposition H.1 and closed-form computation; Appendix H.9, Table 6; Appendix A, Limitations & Future Work; Appendix H.3; Appendix H.8; Appendix H.9; Section 4.2, Benchmark–deployment mismatch creates an additional validity problem; Appendix B, Impact; Appendix A, Limitations & Future Work; Appendix E.1; Appendix C.1.2](https://arxiv.org/abs/2612.12308v1) · [Section 1.1, Our Contributions](https://arxiv.org/abs/2506.07673v2) · [Section 1, paragraph 2](https://arxiv.org/abs/2510.08730v2)
