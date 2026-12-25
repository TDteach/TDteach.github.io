# 2026-12-26

## Scout-and-Probe retains high AUROC as rare attacks weaken alarms

*[Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems](https://arxiv.org/abs/2612.39801v1)*

Activation-based monitoring can require labeled attack examples or labeled validation data. For example, [AcMAS](https://arxiv.org/abs/2607.06807v1) compares final-token activations with a benign centroid and calibrates its threshold on labeled validation data. [Scout-and-Probe](https://arxiv.org/abs/2612.39801v1) instead learns online without attack labels, using a representative window of normal behavior and a normal majority within each task. This is a mechanism comparison, not a matched performance comparison.

After calibration, the monitor subtracts each agent’s baseline and the change shared with its peers from internal activations. Its scout scores deviations from the tightest majority cluster. The cluster’s correctness guarantee requires both a normal majority and every normal–compromised distance to exceed every normal–normal distance. Confident scout decisions train a probe online; once the probe is ready, its score is combined with the scout’s to raise calibration-based alarms.

Across 54 simulated attacked configurations, evaluated after the first discussion round on the second half of streams, alarms caught 93.6% of compromised agent-tasks; 3.3% of alarms were on normal agents. Ranking was close to a probe trained on earlier true labels, although the supervised probe produced fewer false alarms.

The tradeoff becomes clearer when attacks are rare. In selected rare-attack configurations, AUROC remained at least 0.975, but with a 10% attack rate and 20 calibration tasks, PoisonedRAG recall was 65.1% and 18.8% of alarms were false. A longer calibration window improved recall and false discovery rate, but those runs also used shorter scored streams, limiting attribution to calibration size alone.

The authors also tested an intervention: hiding flagged agents’ outgoing messages after round one raised attacked-task accuracy from 73.4% to 84.3%, versus 85.2% with oracle isolation. On attack-free tasks, accuracy changed from 92.2% to 92.0%. These are simulated results; adaptive attackers who shape activations to resemble peers were not evaluated.

One unresolved explanation is that rare attacks degrade the scout’s pseudo-labels, rather than alarm calibration alone. A useful follow-up—not an experiment reported by the authors—would vary calibration size while holding the scored streams and attack rate fixed. A complementary control would train the probe on true labels for the same scout-selected examples. Improved alarms from more calibration at fixed probe training would implicate calibration; improvement from true labels at fixed calibration would implicate pseudo-label quality. Report recall, false discovery rate and intervention accuracy alongside AUROC.

The rare-attack results show why strong ranking and a useful isolation intervention should be evaluated alongside alarm quality at realistic attack rates.

[Sections 3–6; Appendix E, Table 11](https://arxiv.org/abs/2612.39801v1) · [§3.2; Appendix D](https://arxiv.org/abs/2607.06807v1)

## Sampled temporal-link lists can leak whether the positive is a repeat

*[Shortcut Learning From Sampled Candidate Lists in Temporal Link Prediction](https://arxiv.org/abs/2612.40226v1)*

Temporal link prediction often asks a ranker to order a true destination against sampled negatives. [Earlier work](https://arxiv.org/abs/2607.27861v1) showed that, with independently sampled negatives, the optimal ordering depends on the ratio of positive-destination probability to the negative-sampling probability. The new paper examines a different issue: information carried by the *composition of the whole candidate list*.

In the Temporal Graph Benchmark’s history-mixed generator, consider a query with one positive and a source whose history contains more than half as many destinations as there are negatives. The generator fixes the number of historical negatives. A repeat positive therefore adds one more historical candidate than a new positive would, revealing whether the answer is a repeat. The author reports that every query in four shipped test files—tgbl-review, tgbl-comment, tgbl-coin and tgbl-flight—matches the defined generator, using histories from the training split. That audit does not establish the same identity for other files or benchmark versions.

The proposed generator instead fixes the number of historical *candidates*, including the positive. For single-positive lists it can produce, the resulting posterior has a closed form and can be scored per candidate. The experimental comparison is restricted to the long-history regime: the paper notes that its procedure is not composition-blind for some multi-positive queries in the other regime.

A list-aware DeepSets ranker trained on TGB-style lists learned a consequential shortcut. When evaluated instead on blind lists, its mean reciprocal rank on long-history repeat positives fell by 66.6 points on tgbl-comment and 35.9 points on tgbl-coin. The list-aware model also remained below the corresponding MLP on both datasets and was unstable across seeds on tgbl-coin; the result is not evidence of an overall performance advantage from the shortcut.

Sampling correction behaved differently across model classes. For an MLP trained with historical negatives, subtracting the log training-sampling probability brought performance within 0.70 points of uniform training on newly drawn uniform lists across the reported datasets. The log-linear model recovered only part of the gap. On tgbl-comment and tgbl-coin, a corrected MLP with target-adjusted scores was level with the blind-list-trained ranker on shipped queries and long-history blind lists.

A transferable experiment is to count history members in each candidate list, stratify queries by whether the positive is a repeat, and compare original with composition-blind lists in an eligible regime. Testing the same sampling correction across model classes can then distinguish a list-level shortcut from a score correction that works only for some models.

Use the paper’s history-count audit and blind-list comparison to test whether a candidate sampler gives a list-aware ranker an unintended cue.

[Sections IV-C–IV-D and V-A, V-C, V-D and V-G; Tables II, III and VII](https://arxiv.org/abs/2612.40226v1) · [§ III-A, paragraph 1](https://arxiv.org/abs/2607.27861v1)

## Reflection-marker contrast tracks self-distillation accuracy in a Qwen3 diagnostic

*[What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast](https://arxiv.org/abs/2612.40749v1)*

Standard on-policy self-distillation (OPSD) trains a student on its own problem-only responses while a frozen teacher, given the problem and its solution, scores the same prefixes. In one controlled diagnostic, adding the full reference solution to a thinking teacher reduced student competition-math accuracy by up to 11.7 percentage points relative to the thinking teacher without the solution. The largest drop was on Qwen3-4B after 300 steps, with a non-thinking student; it does not establish that solutions always hurt.

The authors measured the difference in reflection-marker density between teacher and student responses before training. Across eight teacher contexts and an untrained baseline, linear regressions relating this contrast to final accuracy yielded R² values of 0.995, 0.992 and 0.971 for Qwen3-1.7B, 4B and 8B, respectively. Accuracy was the avg@12 mean across AIME24, AIME25 and HMMT25. The authors call the association the “Epistemic Contrast Law,” but the measure counts selected reflection and self-verification markers; it is not an independent assessment of reasoning quality. The fits do not establish causation or prediction on unseen contexts or model families.

EpiC uses the same frozen model in deliberative and direct contexts to construct a static distillation target without reference solutions or verifiers. It changes the teacher signal from a single solution-conditioned distribution to a contrast between solution-free contexts.

A related approach was already present in Purified OPSD: it subtracts a reference-only teacher signal from a question-plus-reference signal and anchors the correction to a question-only base distribution. EpiC instead contrasts deliberative and direct contexts. This comparison rests on the supplied prior reading, not an independently verified full-text comparison.

Under a shared 300-step LoRA protocol with contrast strength α=2, EpiC’s reported in-domain competition-math average exceeded standard OPSD in all 14 configurations, across six backbones and four settings. The result does not establish performance under other training budgets or tuning procedures.

For a follow-up experiment, hold the student context fixed and vary teacher contexts, including a solution-free teacher. Measure marker contrast before training, then reserve contexts or model families for a held-out test of whether it predicts student accuracy. That separates a useful selection diagnostic from an association fitted to the contexts already examined.

Read it for a teacher-context ablation and a concrete way to test whether a cheap lexical diagnostic predicts distillation outcomes beyond its original study.

[Section 3.3; Appendix B.1–B.2; Section 6.2, Table 3](https://arxiv.org/abs/2612.40749v1) · [Section 3.2; Section 4.1](https://arxiv.org/abs/2601.18734v3) · [§2.4; §3.1, Eq. 5](https://arxiv.org/abs/2607.02234v1)

## RL post-training raises confidence on shared video-QA failures, while margin anchoring reduces the increase

*[Confidence Inflation from RL Post-Training in Video Language Models](https://arxiv.org/abs/2612.40101v1)*

Accuracy alone does not reveal how confidence changes on the same mistakes. Kim and colleagues compare supervised fine-tuned (SFT) and reinforcement-learning (RL) checkpoints item by item, using the largest softmax probability over answer-letter logits as confidence. Their **calibration tax** is the mean RL-minus-SFT confidence change on items both checkpoints answer incorrectly. A positive tax is not, by itself, evidence of worse overall probabilistic calibration.

For a public checkpoint pair on HERBench, using 16 frames at 448 pixels, confidence rose by 3.74 percentage points on the 1,220 shared failures; mean SFT confidence on those items was 45.3%. The shift also matters for a fixed-threshold workflow. Among 1,720 HERBench items with identical predictions across checkpoints, a confidence threshold of 0.8 accepted 59% more items after RL, while the error rate among accepted items rose from 27.6% to 36.2%.

To investigate the readout, the authors fit a scalar per shared-failure item to the mean-centered option logits. For their Qwen2.5-VL-7B checkpoint at 300 training steps, evaluated on HERBench at 224 pixels, this rescaling reproduced 72% of the measured confidence increase. This is a readout-level decomposition, not proof that every RL-induced change is a rescaling.

The proposed intervention, **Reference Margin Anchoring** (RMA), adds a two-sided penalty during RL to keep the policy's top-option margin close to that of a frozen reference model already used by the KL term. In four independent 1,200-step runs on the authors' training recipe, RMA removed 58–95% of the HERBench tax at 224 pixels, averaging 73%, relative to one untreated run. Accuracy was 0.20–1.40 percentage points lower than that comparator; the runs were not matched by seed. Separately, label-free post-training rescaling removed 68% of the tax without changing accuracy in the reported evaluation, while reward-side interventions did not produce a reproducible reduction.

An earlier study reported GRPO overconfidence in synthetic stochastic binary probability prediction and offered an approximate explanation involving group reward standard-deviation normalization. That setting and mechanism differ from the video study's option-logit decomposition; the latter does not establish the former as its cause.

For a follow-up, compare checkpoints on shared failures, decompose logit changes into scale and residual components, and test anchoring with matched seeds. Measure overall calibration separately: these results cover multiple-choice video QA, not free-form answers.

Read for a paired checkpoint diagnostic and a concrete test of whether controlling answer-logit margins reduces confidence shifts without sacrificing accuracy.

[§§2.1–2.5, §§4.1–4.2; Appendices B, F and K](https://arxiv.org/abs/2612.40101v1) · [Section 3.3; Appendix A.1](https://arxiv.org/abs/2508.11800v1)

## KVBits attends directly to a shared 2 KB token cache

*[The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache](https://arxiv.org/abs/2612.40502v1)*

Long-context decoding keeps keys and values for earlier tokens across model layers; on Qwen3-4B, the paper reports 147 KB per token in bf16. Compressing a cache does not by itself specify the cost of using it: KVTC, for example, compresses caches for storage or transfer and decompresses them before model use. Its latency results and KVBits’ attention-kernel measurements use different baselines, so they do not establish a head-to-head speed ranking.

KVBits encodes each older token into one 2,048-byte int4 code shared across layers. Each layer reads a depth-local cyclic slice. A fused kernel folds the key and value decoders into attention: it scores the codes, combines their active coordinates using the attention weights, and projects the sum into value space, without reconstructing per-layer keys or values. The first four sink tokens and most recent 128 tokens remain exact; 2 KB describes a coded older token, not every cached token.

The language-model weights stay frozen while the encoder and decoder are trained offline by distilling the exact-cache next-token distribution. Training includes repeated passages and position jumps; the authors report that reconstruction-only training performed poorly on free-running copying. PiedPiperKV also trains cache maps with frozen model weights and tests cross-layer sharing, so those components alone are not unique to KVBits.

On Qwen3-4B, the official eight-task LongBench evaluation averaged 56.92 versus 57.31 for exact bf16, retaining 99.32% of its score. The comparison used 50 prompts per task, middle-truncated at 31,500 tokens. Separately, at 32k context on one 24 GB L4, attention-only latency at batch size 1 was 13.21 ms, 8.77× faster than reconstructing K/V per layer before FlashDecoding from the same 2 KB-per-token cache. This is not an end-to-end speedup or a comparison with KVTC.

The codec adds a reported 453.8 MB on Qwen3-4B, with break-even at about 3,100 tokens; prefill latency matches bf16. Tests do not establish behavior on 32B–70B models or reasoning traces. For a follow-up, compare exact caching, reconstruction from the same compressed representation, and direct attention at matched cache sizes. Measure attention separately from end-to-end throughput, and include codec memory and short-context break-even to isolate what the representation saves from what the read path changes.

Learn how to separate the benefit of a compressed cache representation from the benefit of attending to it without reconstruction.

[Abstract; §§2.3–2.4, 3.1–3.3 and 6; Table 1](https://arxiv.org/abs/2612.40502v1) · [Section 3, Compression mode; Section 4, Latency; Table 5](https://arxiv.org/abs/2511.01815v2) · [PDF p. 5, Section 4.2, Healing; PDF p. 20, Table 14](https://arxiv.org/pdf/2612.15818v1)
