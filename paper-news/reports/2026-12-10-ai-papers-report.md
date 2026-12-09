# 2026-12-10

## AdamW Recovery Favors Coherent Moment Histories Over Newer State

*[Newer Is Not Always Better: The Joint Role of AdamW Moment Histories](https://arxiv.org/abs/2612.11735v1)*

### The change

The paper targets a concrete recovery mistake: treating moment freshness as sufficient, even when first- and second-moment tensors come from incompatible histories. Controlled AdamW moment transplants test this directly by changing the source ages of the two moments rather than changing the model weights. Across the tested Pythia 1B/6.9B and Mistral 7B profiles, coherent moment pairing consistently improved on the mismatched newer-first-moment/older-second-moment comparison; the reported organizing variable was source pairing, not freshness alone.

### The mechanism

The proposed explanation is a history-coverage condition. A weighted Cauchy–Schwarz argument bounds the squared first moment by a coefficient times the second moment when the second-moment history covers the gradients represented in the first. The coefficient depends on the source gap and on \(q=\beta_1^2/\beta_2\). When the first-moment history extends beyond the second-moment history, this amplitude-independent bound does not apply. The envelope is therefore a compatibility diagnostic, not a guarantee of a beneficial update: a sign-reversed first moment can satisfy it while still producing an ascent direction.

### Decisive evidence

The authors test the bound’s prediction by varying \(q\) along two controlled parameter paths in a 70M model. Raising \(q\) from 0.95 to 1.05 increased covered-side response strength in every tested seed–stage row, while the uncovered region remained more damaging in absolute terms. A separate equal-radius output-head intervention showed that mismatch-induced directions produced much larger functional responses than covered or random directions, with median absolute-response ratios of 18.2× and 160.4×. In extended continuation, the displacement persisted: after 1,024 updates, the median endpoint excess NLL for the age-16 mismatch was 0.1068 nats/token, while covered-order controls ended near zero.

### Practical recovery rule

The resulting policy is selective: retain the second moment and reconstruct the first. In four native OLMo recovery states, this reduced serialized checkpoint payload from 17.819 to 11.879 GB—a one-third saving—while keeping late validation near the matched FULL reference. The same proportional saving composed with BF16 storage in the reported comparison. At the same reduced payload, reconstructing the second moment from the first improved over discarding it, but retaining the actual second-moment history performed better.

A transferable experiment is to compare coherent and mismatched moment-age pairings at fixed checkpoint conditions before choosing which optimizer tensor to omit. The key research question is whether the coverage envelope predicts recovery quality outside these tested trajectories.

### Boundary

The strongest limitation is replication scope: the highest independent unit is a training trajectory, and the four native OLMo states come from two related ingredients and two stages with shared ancestry. Thus the one-third reduction is evidence for these recovery states, not a general guarantee across optimizers, models, or independent training lineages.

Read it to learn a concrete optimizer-state ablation that separates moment age from moment pairing, then assess a one-third checkpoint reduction without assuming that the result transfers beyond the related OLMo recovery states tested.

[abstract; Section 3, S3.p2; supporting values in Appendix I, A9.T6 and A9.T8; Section 4, S4.SS0.SSS0.Px1; bound in S4.E6; Appendix J, A10.SS4.SSS0.Px2; Section 4, S4.SS0.SSS0.Px2.p1; Section 5, S5.SS0.SSS0.Px1.p1; Section 5, S5.SS0.SSS0.Px2.p2; Section 6, S6.SS2.SSS0.Px1.p2; Table 2, S6.T2; Section 6, S6.SS2.SSS0.Px2.p1; Appendix K, A11.SS1.SS0.SSS0.Px2 and Table 18; Appendix B, A2.SS0.SSS0.Px1; Appendix K, A11.SS0.SSS0.Px1](https://arxiv.org/abs/2612.11735v1)

## IMPACT Measures Single-Invocation Substitution Against Stochastic Agent Continuations

*[IMPACT: Measuring Conditional Workflow Responses to Single-Span Model Substitution in Stateful LLM Agents](https://arxiv.org/abs/2612.11747v1)*

An agent call is not an independent request: its output can alter subsequent actions, state transitions, observations, and computation. Local model quality and invocation cost therefore provide only a partial view of substitution.

IMPACT changes the comparison unit. Starting from a common restored pre-invocation state, its four-condition protocol separates replay fidelity, continuation variation, baseline-model resampling, and candidate substitution. It estimates substitution effects from repeated matched baseline continuations, treating the recorded trajectory as one realization of the baseline workflow. It characterizes each intervention through local behavior, downstream propagation, final task quality, collateral state outcomes, and resource use rather than collapsing these into a single score.

Across six cohorts spanning AppWorld, LoCoMo, and SWE-bench, four agent implementations, and 88,080 live continuations, baseline executions varied. At sampled intervention points, repeated baseline runs included both success and failure in all six listed cohorts, with reported paired counts of 1/48, 6/18, 11/44, 23/84, 384/2,623, and 3/134 for the Simplified screen, selected AppWorld follow-up, Tau2 screen, expanded Simplified screen, LoCoMo, and SWE-bench cohorts. On the final 134-point SWE-bench cohort, treatment reproduced the original target command in only 9.0% of runs while 99.5% passed the final evaluator. Thus, local agreement and final task success diverged sharply in this measured cohort.

Resource outcomes also depended on downstream behavior. In the measured LoCoMo LangGraph/LangMem cohort, substitution used 2.86k fewer mean tokens and finished 0.84 seconds sooner while losing 9.8 percentage points of strict success; the declared read-only property did not guarantee quality-safe substitution. In SWE-bench, a 0.61k target-token saving was outweighed by 13.22k additional downstream tokens, producing a mean net saving of -12.61k; the reported aggregate uncertainty does not establish a reliable population-level loss.

The boundary is important: coverage is sampled and narrow, including ten LoCoMo conversations and four SWE-bench Django instances. The responses instantiate one Qwen3.8-27B baseline/Qwen3.5-9B candidate pair and the measured workload configurations. IMPACT measures one-span substitution, not persistent post-fork switching, and does not directly establish hardware or monetary-cost effects. Its atlas organizes observed conditional associations, not a transferable model-selection policy or held-out selector test. The reusable research operation is therefore to restore the pre-invocation state, measure repeated baseline variability, and keep local, downstream, quality, collateral, and resource outcomes separate before proposing any offloading rule.

Read it to learn how to turn a small-model offloading idea into a matched, stateful intervention rather than a local output comparison.

[abstract; Appendix F, Experimental Inventory; Appendix G, Measured resampling contrast; Section 6.2; Appendix G, Table 16; Section 6.3; Appendix G, Tables 12 and 14; Appendix G, Signed token and time response; Tables 13 and 15; Section 8, Discussion and Conclusion; Appendix I, Screening versus follow-up](https://arxiv.org/abs/2612.11747v1)

## Matched Text-Only Traces Show Little Average Benefit from Box-Based Visual Grounding

*[Seeing Is Not Using: Revisiting Visually Grounded Reasoning in Multimodal Reasoning Models](https://arxiv.org/abs/2612.11792v1)*

Existing evidence for visually grounded reasoning is difficult to isolate: many earlier recipes fine-tune instruct models, build traces by distilling from a stronger teacher or synthesizing from annotations, and evaluate without a text-only baseline trained on the same samples.

The paper’s control is to keep the question, reasoning text, and answer fixed within each trace source, then compare a grounded trace (+G) with a text-only copy (-G) made by deleting coordinate spans. Self and Teacher boxes are inserted after reasoning is generated; Synthetic traces are generated using a scene graph and its boxes. All six variants use the same base model, training questions, and SFT/RL recipe, while RL rewards answer correctness and thinking format rather than boxes. The models are evaluated on 17 benchmarks spanning eight capability groups.

The result is close to null for the tested recipes: adding boxes changes the average score by at most 0.2 points for each of the three trace sources. Trace source matters more, moving the 17-benchmark average by up to 2.5 points. This means that comparing a Teacher +G model only with the base model could attribute to grounding a gain that is largely retained by Teacher -G. The clear capability-level exception is counting with Synthetic traces: +G exceeds -G by 7.7 points, with positive differences on all three reported counting benchmarks. The authors present this as a specific exception, not a general improvement.

The weak average effect is not explained by failed localization. On the reported CV-Bench depth and distance subsets, the three +G models reach Acc@0.5 of 89.9–96.9% and mean IoU of 0.75–0.85. The authors’ analysis instead indicates that the model learns the format of grounding: boxes point toward regions it already attends to, later reasoning depends less on coordinates than on words, and boxes add coordinates rather than reasoning steps. Consistently, after coordinates are removed from Self +G outputs, the remaining reasoning is shorter than in Self -G.

The transferable experiment is therefore a paired deletion baseline: preserve the trace and remove only the purportedly causal representation, then test whether later computation changes. This paper does not demonstrate a new recipe that makes reasoning depend on grounding. Its conclusions are limited to one 8B base model, one finite SFT/RL setup, and coordinate boxes; they do not directly assess image crops or visual interaction.

Use this paper to learn how a matched deletion baseline tests whether grounding changes reasoning rather than merely its format.

[abstract; Section 3.2, Grounding variants; Section 3.3, Training; Section 4.4, Variation across Capabilities; Table 4; Appendix E, Table 10; Section 7, Limitations](https://arxiv.org/abs/2612.11792v1)

## Temporal-grounding scores can be high without video, while label conventions reorder models

*[Mind the Floor: How Much of a Temporal Video Benchmark Needs No Video?](https://arxiv.org/abs/2612.11940v1)*

Earlier audit work reported that a video-free first-verb baseline outperformed several named retrieval models on Charades-STA. Its retrieval experiments concerned Charades-STA and ActivityNet Captions; **Mind the Floor** expands the audit beyond those two datasets and beyond retrieval alone.

The paper constructs whole-video intervals, fixed windows, and regular boundary grids that do not read frames, then compares them with published results and controlled open-model runs. It also scores the same model predictions against the original labels and the TimeLens re-annotation of the same videos. To separate duration from location, it uses cIoU, which substitutes the ground-truth interval length while retaining the predicted centre, and an exploratory held-out per-model length factor.

The floor is substantial but conditional. The strongest content-free baseline reaches 79% of the best published score on the median of nine main grounding benchmarks, although the published comparisons cross evaluation settings. In the paper’s own ActivityNet Captions runs, three of eight pre-registered open video LLMs score below the whole-video baseline. This does not prove that those models ignore video: temporal frame shuffling lowers every shuffled model’s score, although several ActivityNet results remain close to the floor. The same audit logic reaches event-boundary detection: on Kinetics-GEBD, a duration-only regular grid obtains 0.737 official F1@0.05, while a 1.5-second grid ties DDM-Net on Avg F1 at 0.873.

The ranking test supplies the sharper result. On Charades-STA, original- and TimeLens-label rankings have Kendall’s τb of 0.16 under mIoU but 0.82 under cIoU, so predicted length explains much of that discrepancy in this replication. On ActivityNet Captions, τb changes only from 0.50 to 0.57; the pre-registered restoration criterion is not met, so the re-annotation’s ranking changes are not explained by length alone. The held-out length calibration is exploratory and raises agreement on Charades to 0.73, but leaves ActivityNet at 0.50.

For a new benchmark, the transferable operation is to publish a no-video floor, test frame sensitivity, and report label-set and length-calibrated rankings before interpreting score gains as better localization. Treat the result as diagnostic rather than dispositive: protocols differ across models, the ranking tests use a small model pool, and the paper has no third annotation with which to decide which label set is correct.

Useful for auditing whether temporal-localization scores measure video evidence or fit annotation statistics: the paper combines no-video floors, frame shuffling, and cross-label ranking tests, with a length explanation that succeeds on Charades but not ActivityNet.

[abstract; §3 Content-free floors in temporal grounding; Fig. 2; §3 In our own runs; Table 10; §3 Do the models use the video? (exploratory); Appendix B, Table 11; §4.2 Pre-registered tests on Charades (replication); Table 3; §4.2 Pre-registered tests on ActivityNet Captions (confirmatory); §4.2 A usable correction; §5 Temporal grounding; §7 Limitations](https://arxiv.org/abs/2612.11940v1) · [Section 3.2, paragraph 4; Section 4, paragraph 4](https://arxiv.org/abs/2009.00325v2)

## Benchmark reliability changes with the claim and the model population

*[Benchmarks as Measurement Instruments: Quantifying Signal and Noise for More Efficient AI Evaluations Under Distribution Shift](https://arxiv.org/abs/2612.12308v1)*

The paper formulates evaluation reliability as a measurement problem and distinguishes reliability for model comparisons from dependability of absolute performance on new, similar tasks. Its results are therefore conditional on the intended claim, the model population, the task universe, and the evaluation design.

For relative comparisons over `n` shared items, it defines `G(n) = σ²M / (σ²M + σ²R/n)`: common item difficulty cancels. For absolute-performance claims, it defines `Φ(n) = σ²M / (σ²M + (σ²I + σ²R)/n)`, so item difficulty contributes error. This is the paper’s central operational change: the coefficient must match the decision the evaluation is meant to support.

The distinction also clarifies what this work adds to nearby approaches. One supplied prior estimated a target model’s full-benchmark mean from a small core set; another measured pairwise agreement with full-benchmark rankings conditional on performance gaps. This paper instead estimates variance components for a declared task universe and projects reliability under alternative evaluation designs. A transferable workflow is to specify the claim and target population before deciding whether to buy more items, repeated runs, improved judging, or another evaluation condition.

The frontier result is a warning about model-population shift: across 108 benchmarks with at least 20 models, only 44% achieved `G ≥ 0.9` for comparisons among the top ten models. The reported median relative SNR was 5.7, corresponding to approximately `G = 0.85`, and the analysis estimated zero between-model variance for the top ten on 14 benchmarks. A large benchmark can therefore provide a reliable aggregate ranking while giving much weaker evidence about a small number of future, similar tasks; workload size and the relative-versus-absolute target matter.

For the many-item, few-model regime, the paper separately proposes `λ*₆`, a signal-informed item selector computed from weaker reference models and applied to stronger ones. In the tested lower-to-higher population shifts, selecting 10% of items improved both relative and absolute reliability over random selection in 46 of 51 benchmark–shift cells, while improving Kendall rank concordance in 27. The selector has a closed-form computation for its stated complete binary-data setting, but it is a heuristic rather than a reliability coefficient, and its reliability must be re-estimated on the target population.

The boundary is validity: a reliable benchmark need not represent deployment tasks or the intended construct. The decomposition also assumes exchangeable items within the declared task universe; with one response per model–item cell, model–item interaction is confounded with other residual noise. For a new evaluation, treat `G`, `Φ`, and `λ*₆` as design-specific diagnostics—not universal guarantees—and validate them after the model population or task distribution changes.

Read it to decide whether a cheap evaluation needs more items or a different measurement condition, and to test whether its reliability survives a move to the model population you actually care about.

[abstract; Section 3.3, Eqs. (2)–(3); Section 4.1, Reliability does not necessarily transfer to stronger model populations; Section 4.2, Generalizing Benchmark Results to New, Similar Tasks; Appendix H.3.2, Proposition H.1 and closed-form computation; Appendix H.9, Table 6; Appendix A, Limitations & Future Work; Appendix H.3; Appendix H.8; Appendix H.9; Section 4.2, Benchmark–deployment mismatch creates an additional validity problem; Appendix B, Impact; Appendix A, Limitations & Future Work; Appendix E.1; Appendix C.1.2](https://arxiv.org/abs/2612.12308v1) · [Section 1.1, Our Contributions](https://arxiv.org/abs/2506.07673v2) · [Section 1, paragraph 2](https://arxiv.org/abs/2510.08730v2)
