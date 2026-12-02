# 2026-11-29

## Point-in-Time Correction Changes TGB Node-Affinity Scores and Rankings

*[Temporal Leakage Distorts the TGB Node Affinity Leaderboard: A Point-in-Time Audit](https://arxiv.org/abs/2611.30289v1)*

Temporal graph benchmark results can change when a target’s timestamp is not the time its label becomes knowable. This paper audits the TGB node-affinity task under that distinction and finds that all four audited datasets violate point-in-time correctness.

The concrete limitation is in information release: on three daily datasets, each label summarizes one day about five days after its timestamp, rather than the documented following week, but the reference loop feeds it back immediately; on tgbn-trade, the loop processes the edges used to compute each label before predicting it. The authors therefore separate a target’s query time—when it must be predicted—from its availability time—when its label is fully determined.

The method change is a benchmark audit rather than a new predictor. The paper probes candidate label windows against edge-derived affinity vectors, instruments the evaluation stream for premature edges and labels, and reruns the same task with inputs withheld until their point-in-time release conditions are met. Training, validation, testing, splits, targets, and metrics are otherwise kept in the drop-in re-evaluation protocol, making the information-release change the decisive intervention.

The measured effect is substantial for the inputs that leaked: daily label-based methods lose 3%–17% of NDCG@10, while current-year edge aggregation on tgbn-trade loses about 14%. The original advantage of past labels over interaction-stream inputs largely disappears or reverses under corrected release timing. Leakage also changes method rankings and which NAVIS input configuration performs best on the daily datasets. In the tested comparisons, a validation-weighted, training-free hybrid of long-memory edge and label statistics matches or exceeds NAVIS on each daily dataset under the leakage-free protocol.

A transferable research operation is to treat every temporal benchmark as an as-of data system: reconstruct the target window where possible, log every input delivered at each query, then rerun the leaderboard with availability-aware queues before interpreting model differences. The paper’s tested statistics also suggest a narrower question for follow-up work: longer history helps more than relying only on recent information, while fine-grained ordering within a day adds no measurable gain in these experiments.

The evidence is bounded. Among learned methods, the audit evaluates only NAVIS, and it excludes TGB link-prediction datasets. Window recovery is limited to one-day resolution and to labels reconstructible from the released edge stream. Finally, the corrected protocol releases labels at their earliest computed availability, so the reported leakage-free label-based scores may still be optimistic for deployed systems.

Read this to learn a concrete audit pattern—separating query time from label availability and replaying the evaluation stream—that can test whether temporal benchmark rankings depend on information released too early.

[abstract](https://arxiv.org/abs/2611.30289v1)

## Certified testing finds PyTorch KL errors near equality and repairs them with stable rewrites

*[The KL Divergence Is Never Negative, Except in PyTorch](https://arxiv.org/abs/2611.30835v1)*

**The limitation.** KL is mathematically nonnegative, but the paper treats negative outputs as only the visible symptom: conventional formulas lose accuracy for nearby distributions, producing errors in values and gradients.

**What changed.** The audit benchmarks 18 PyTorch closed-form KL families across 23 configurations and separately tests `F.kl_div` against certified references. Its sampling deliberately exposes near-equality and stress-region failures, so the aggregate rates are not estimates of their frequency in natural workloads. The repairs use stable closed-form decompositions, compensated arithmetic, and analytic gradients; strict mode evaluates rewritten closed-form calculations in FP64 and rounds once to the target format. For categorical outputs, the paper also separates operator error from input-representation error: repairing `F.kl_div` cannot recover information already lost when logits become rounded probabilities, so a logits-domain path is the relevant comparison.

**Evidence.** In ordinary parameter ranges, more than 85% of FP32 values have at least 1% relative error near KL 10^-7 (FP16: 10^-3), and about 30% become negative at smaller divergences. Evaluating one precision higher still leaves 7–51% of FP32 values significantly wrong for 22 of 23 configurations. Strict repairs eliminate significant errors on 7.2 million scored closed-form samples and correctly round all 567 million scored `F.kl_div` components. In the tested synthetic identical-start distillation setting—forward KL, 300 steps, FP16 Adam, and vocabulary 151,936—the largest reported disagreement reached 97.4%; this does not establish harm for ordinary distillation from a non-identical start.

**How to read it.** Stable logit-domain computation is not wholly new: the prior paper already described stable soft-target computation from teacher/student logits and connected its fixes to distillation drift. The current paper's strongest scoped contribution is instead the certified, multi-family audit and the explicit separation of operator failure from representation loss. The benchmark is intentionally stress-enriched, the implementations are unoptimized reference versions, and several downstream demonstrations have narrow external validity; the paper also reports no measurable effect in some other tested settings.

For a new KL-based experiment, report two checks separately: compare the operator with a certified reference on the exact stored inputs, then compare a logits-domain path with the probability-input path when logits are available. This tells you whether the failure is inside the operator or was introduced before it received its inputs.

This is a useful numerical-reliability result for anyone using KL in distillation, model evaluation, quantization analysis, or circuit scoring: it separates cancellation inside the operator from information lost when logits are first rounded into probabilities.

[abstract; §2, Operator error versus input-representation error; §3, Data and ground truth; Appendix A, Sampling and Truth; §4, Results on the frozen data; Appendix C.3; §5.3, Identical-Start Distillation; Table 2](https://arxiv.org/abs/2611.30835v1) · [abstract; Section 8, Conclusion](https://arxiv.org/abs/2610.31642v3)

## Latent World-Model Planning Should Be Evaluated by Candidate Reordering, Not Prediction Error Alone

*[When Do Better Visual World Models Make Better Plans? Decision-Aligned Selection for Latent Planning](https://arxiv.org/abs/2611.28919v1)*

Visual world-model training optimizes how accurately a model predicts each candidate outcome, while planning depends on how well it ranks those candidates. This is the paper’s concrete target: lower prediction error can fail to improve the choice made by the planner.

The authors define the **Decision-Relevant Residual (DRR)** as the cost error left after the best positive affine transformation of predicted costs. Shifts and positive rescalings do not change the selected candidate, so DRR isolates the part of error that can reorder the pool. Their proposition bounds regret in true-future latent cost by twice this residual; it does **not** provide a bound on task regret, which still depends on whether latent goal distance tracks task quality.

The intervention is **Decision-Aligned Selection (DAS)**, a planning-time plug-in rule rather than a new training objective. DAS standardizes candidate costs from several independently trained checkpoints and aggregates their scores, aiming to average checkpoint-specific decision errors. The paper therefore changes the selection operation without retraining the world model, at the cost of additional checkpoint evaluations.

The diagnostic result supports measuring DRR alongside ordinary prediction loss. Across 18 tested configurations, DRR reduction on development pools was more strongly associated with held-out test-pool selection gain than squared prediction-error reduction was: Spearman ρ was 0.82 versus 0.61. Continued training reduced latent prediction error in every tested configuration, but selection transfer varied, with no detectable selection improvement reported on Cube.

DAS improved open-loop selection over single checkpoints in 12 of 18 configurations, with a median 1.6-point gain on the paper’s gap-closure measure. Against a single model trained three times longer, it won in 14 of 18 configurations, with a median 5.6-point advantage; this comparison does not establish that consensus generally beats longer training under other data or training regimes. In closed loop, DAS improved success over single checkpoints in 6 of 9 pre-registered LeWM comparisons.

For a new latent planner, a useful research operation is to freeze the candidate pool, measure DRR reduction and selection gain on separate development and test pools, and then test checkpoint consensus only after checking whether its decision errors are diverse. The boundary is important: shared checkpoint errors cannot be averaged away, and the reported closed-loop evidence comes from short-horizon simulated tasks. DAS also increases inference cost; on Wall, the reported planning call took 74 seconds with three checkpoints versus 24 seconds with one.

Read this paper to learn how to test whether a world-model improvement changes the planner’s candidate ranking, rather than assuming lower latent prediction loss will improve actions.

[abstract; Section 3.3, paragraph 3; Section 3.3, paragraph 4; Section 5.2, paragraph 1; Section 5.2, paragraph 2; Section 5.3, paragraph 1; Section 5.3, paragraph 2; Section 5.4, paragraph 3; Section 6, paragraph 1; Section 4.2, paragraph 2](https://arxiv.org/abs/2611.28919v1)

## SibPO Uses Independent Siblings to Match Outcome Frequencies in Video World Models

*[Comparing Each Generation with Independent Siblings Gives Video World Model Post-Training a Proper Objective for Outcome Frequencies](https://arxiv.org/abs/2611.24512v1)*

The paper’s analysis identifies a structural failure mode in single-record comparison: its expected reward is linear in the model outcome distribution and favors concentrating on the most likely outcome, rather than matching the data frequencies.

SibPO (Sibling-paired Policy Optimization) changes the comparison by using independent siblings of the same history. For each history, it samples a group of generations with independent sampler noise, then uses a fixed outcome readout and matching kernel to compare each generation with the recorded future and its siblings. Each generation’s recorded-future agreement receives a truncated inverse-frequency estimate from sibling mismatches, while a second term subtracts that same estimate times agreement with siblings.

The sibling term cancels the bias from truncating the inverse-frequency estimate: the expected update is driven by the data–model frequency gap, rather than merely rewarding agreement with the recorded outcome. The estimator is designed so advantage computation preserves the intended expected objective: the baseline excludes the current generation and the scale does not vary within a group. The paper warns that common group standard-deviation normalization can erase the sibling correction for binary outcomes. Under finite outcome-cell assumptions, the expected objective is a strictly proper divergence over outcome cells at every group size.

On the trained-mechanism PisaBench evaluation, SibPO improved the mean KS distance over DPH-RL, with a reported 95% interval excluding zero. The comparison used the same base weights, 150 updates, group size 8, three seeds, and 128 generations per frame. In the reported robot policy-evaluation experiment, SibPO reduced the error of estimated success rates relative to DPH-RL. This is an evaluation of model-based estimates against existing real-robot rates, not a new robot deployment or a claim that every single rollout became more accurate.

The strict-propriety result is for the expected update before PPO clipping and the KL penalty, under the paper’s stated assumptions; the actual finite-budget optimization includes both, so the theorem does not guarantee exact calibration after training. SibPO’s target is defined by a fixed readout and matching kernel, not necessarily the full video distribution. Evidence for transfer to held-out mechanisms is less conclusive than for trained mechanisms because the held-out intervals are wide. The learned frequencies are also sampler- and guidance-dependent.

A useful research operation is to derive the expected update for a new stochastic generator before tuning it: hold the readout, sibling estimator, baseline, normalization, and deployment sampler explicit, then compare recorded-only, sibling-corrected, and normalization-ablated objectives on both single-sample fidelity and repeated-outcome frequencies.

Read it to learn how to test whether a group-based reward actually optimizes a target outcome distribution, including the effects of sibling terms, baselines, normalization, clipping, and deployment guidance.

[abstract; Section 3.2, subsection “A reward against the recorded future is linear in the model distribution”; Section 3.2, subsection “The sibling term removes the truncation bias,” Equation (3) discussion; Section 4.2, Equation (5) discussion; Appendix B, Algorithm S1; Section 6.2, Main Results; Table 1; Section 6.4, Policy Evaluation; Table S3; Section 5, opening paragraph; Section 4.1; Appendix C, PisaBench distribution protocol; Appendix F, Uncertainty of the main comparison; Appendix I, Deployment Sampler and Guidance](https://arxiv.org/abs/2611.24512v1)

## RoboBuilder Tests Agent-Designed Robots on Hardware and Feeds Video Failures Back Into Redesign

*[RoboBuilder: Agentic Robot Co-Design with Real-world Video Feedback in the Loop](https://arxiv.org/abs/2611.23855v1)*

The relevant baseline is a missing physical check. In the supplied prior benchmarks, construction evaluation stayed inside simulation or proxy scores: BuildArena notes that its Besiege environment differs from real-world robotics and manufacturing, while LMBuild says its physical-realization scores do not establish fabrication or operation.

RoboBuilder’s concrete change is to make physical hardware an evaluation stage: agents co-design robots from standard parts, motors, and a custom 3D-printed part, and every design that passes simulation is built and tested on a physical course. An agent learns the simulator from measurements it requests and videos of real runs. When shown a video of a real failure, it can redesign the robot and sometimes correct its simulator. This is a benchmark and feedback protocol, rather than evidence that a new optimization algorithm alone solves hardware design.

The initial transfer result makes the problem concrete. With public part data and parameter estimates, none of 15 initial simulated passes crossed the real course in 44 attempts. After calibration with requested measurements and training videos, the learned simulator predicted 35 of 38 labelled runs, including 9 of 10 validation runs; 66% of benchmark designs passing it crossed physically. Across four coding agents, success was 98% at level 1, 70% at level 2, and 48% at level 3; each agent ran once per task with the same simulation budgets and tools. Physical transfer remained difficulty-dependent: two thirds of learned-simulator passes crossed for real overall, with the lowest rate at level 3.

The feedback loop improved selected failures, but its attribution is limited. One video-informed redesign round recovered most level-1/2 physical failures, but the experiment does not establish how much of the gain came from simulator edits versus redesign. Simulator calibration is underdetermined by the limited observations; matching the available videos does not establish that the learned physics is unique or physically exact. Each loop correction is fitted to one failure in that agent’s simulator copy and not checked against other filmed runs. Each design was built once, and full agent runs were not repeated.

For engineering-agent research, the transferable operation is to treat a simulator pass as a hypothesis: retain paired simulated and physical videos, hold out other failures when validating each correction, repeat builds of identical designs, and report redesign and model-correction effects separately. The resulting question is not merely whether feedback raises pass rates, but whether a correction generalizes beyond the failure that produced it.

Read this to learn how a robot-design benchmark can expose simulator error with physical tests, while also showing why video-feedback gains must be separated into redesign and simulator-correction effects.

[abstract](https://arxiv.org/abs/2611.23855v1) · [§4, Conclusion and Limitations](https://arxiv.org/abs/2510.16559v7) · [Appendix A.6, Evaluation scope and interpretation](https://arxiv.org/abs/2610.04292v1)

Prepared retrospectively from the 2026-11-29 candidate papers; verified on 2026-12-02.
