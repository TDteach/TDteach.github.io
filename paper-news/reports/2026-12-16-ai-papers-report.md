# 2026-12-16

## The Identity-Only Audit Quantifies Record-Wise Leakage Capacity Before Model Training

*[Quantifying Identity Leakage in Repeated-Measurement Machine Learning](https://arxiv.org/abs/2612.19212v1)*

Repeated-measurement benchmarks let each subject contribute many trials or windows. With a record-wise split, a model can score well by recognizing the subject rather than solving the task; subject-disjoint evaluation avoids this route but cannot establish whether an existing record-wise result is evidence.

The paper’s operational change is to make that risk a pre-training audit. It combines subject re-identifiability, \(\tilde\rho\), with \(\kappa\), the share of records whose labels equal their subject’s modal training label. Both quantities are estimated before the target model is trained. The resulting identity-only classifier predicts a subject and then looks up that subject’s modal training label. Its accuracy therefore measures what the evaluation protocol permits through identity, not whether a particular target model actually used that shortcut.

The decisive results are on gait data. On gaitpdb, the identity-only classifier reached 99.3%, matching the best record-wise model trained on diagnosis, while the best subject-disjoint window-level model reached 75.7%. On four-class gaitndd, the identity-only classifier reached 96.1%, above every tested diagnosis-trained model’s record-wise score, whose best was 92.6%. These comparisons make the audit useful before interpreting a high record-wise score: first ask whether identity alone can reproduce it.

The EEG result clarifies what this audit does—and does not—test. Identity-only accuracy was 94.6%, while a random forest passed the restricted permutation test even though the audit flagged its record-wise score. The two procedures answer different questions: the permutation test asks about performance beyond its restricted null, whereas the audit asks whether subject identity can provide a route to record-wise accuracy.

For a new repeated-measurement benchmark, run the identity-only audit before training the target model and report its conditions alongside the task score. Treat a positive leakage capacity as a warning, not as proof of model behavior; a non-positive value does not establish that record-wise evaluation is safe. Evidence remains limited: the paper calls EEG a single out-of-sample check, and some gait reproduction discrepancies remain unexplained.

Read this to learn a concrete pre-training test for whether a repeated-measurement benchmark can be won through subject identity before investing in target-model comparisons.

[abstract; §6.2, The identity-only classifier; Table 1; §6.2, Permutation tests; Appendix I; §8 Limitations](https://arxiv.org/abs/2612.19212v1)

## An entropy ledger separates fixed-state change from rollout selection in RLVR

*[Where Does the Entropy Go? An Entropy Ledger for Reinforcement Learning with Verifiable Rewards](https://arxiv.org/abs/2612.19194v1)*

The paper identifies a measurement problem in RLVR: entropy theories describe how an update changes token probabilities at a fixed state, but monitored entropy is averaged over the policy’s own rollouts and therefore also changes when the policy visits different states and responses. The proposed fix is to treat rollout-averaged entropy as two mechanisms rather than one.

For checkpoints θ and θ′, the ledger evaluates the new policy on rollouts collected by the old policy to obtain the within-state term **W**. It then evaluates the new policy on fresh rollouts from itself; the residual change is the selection term **S**. The identity is exact for a checkpoint pair, although its estimates use rollouts. The paper also itemizes W by source, allowing a token-level explanation to be separated from changes caused by shared network updates.

The decisive early-collapse result is conditional but large: in Qwen2.5-Math-1.5B, across the reported first-100-step experiments, selection accounts for 91–97% of the monitored entropy drop in each of 24 three-seed runs. The paper’s category analysis further attributes the decline to both changing response-category composition and selection within categories; those approximate shares use T=1 sampling and should not be generalized to other temperatures. Meanwhile, the within-state change is reported as being carried by the shared network: a response’s own update contributes under 2% of W.

This diagnosis changes the intervention target. The paper argues that existing entropy-control methods act on W, while entropy explosions can enter through S. WISE therefore uses an adaptive entropy bonus to hold W near zero and gates that bonus using cumulative S. In the reported Qwen2.5-Math-1.5B continuation from step 500 to 700, the gate prevented the explosions seen in all three ungated WISE-W runs. WISE also reports the highest step-700 avg@16 among methods continued over the same interval, 42.9 versus 42.0 for GRPO, but the ranking is metric-dependent: other methods lead on some larger-k pass metrics.

The evidence remains bounded: experiments cover 1.5B–7B mathematical-reasoning models, with one seed per method at 7B and in the per-step ledger. The per-step decomposition uses trainer weights, on which W is reported as 1.4 times larger than on rollout-sampling weights. A practical replication operation is to log W and S for each checkpoint pair before choosing a controller; the research question is not simply whether entropy fell, but which term moved and whether the intervention acts on that term.

Read this paper to learn a concrete diagnostic for deciding whether an RLVR entropy problem comes from token-distribution updates at existing states or from changes in the states and responses selected by the rollout policy.

[abstract; Section 3.1, An exact split of the monitored change (S3.SS1.p2); Section 5.1 (S5.SS1.p1); Appendix D, Table 4 (A4.T4); Section 5.1 (S5.SS1.p2); Appendix D, Table 4 (A4.T4); Section 6.2 (S6.SS2.p2); Appendix D, Table 10 (A4.T10); Section 7, Discussion, Limitations (S7.p3); Section 7, Discussion, Limitations (S7.p3); Appendix B, Numerical precision (A2.p4)](https://arxiv.org/abs/2612.19194v1)

## Forced termination exposes the limits of loop-based weight-editing gains

*[Beyond Loop Escape: Recurrent Horizon Truncation and the Limits of Feature Hijacking in LLM Weight-Space Editing](https://arxiv.org/abs/2612.19633v1)*

Weight edits that end loops do not by themselves explain reasoning gains; the paper’s decisive control is whether those gains remain after both the edit and its base model are forced to terminate.

An earlier Weight-Space Programming study showed that a reasoning agent could make direct, gradient-free weight edits and validate a selected checkpoint on held-out evaluations, while noting that the mechanisms behind successful editing and generalization remained unclear. This paper turns that limitation into intervention tests. On Qwen3.5-0.8B, the authors compare edits with random same-site writes, matched controls, forced termination of each edit and its base, a verbatim-copying probe, and evaluation on held-out problems and other models.

The escape class targets a late MLP neuron associated with repetition. At the layer-19 site, all 21 tested write directions made looped runs end, so the behavior was not unique to the editor’s chosen direction. The n11-scale escape edit also reduced greedy exact copying from 95.1% to 50.7% on 144 synthetic table, code, and prose items. The paper therefore treats loop escape as a potentially costly feature-hijacking mechanism: the tested site can affect task-required repetition as well as pathological loops.

The prevention class changes recurrent dynamics. Horizon changes only four Gated DeltaNet decay scalars, shortening the selected heads’ decay horizons without changing other weights. BaseRule selects four heads from base-model loop samples and truncates their horizons. On MATH-500, it raises accuracy by about 14 points at 2B, 4B, and 9B in the reported settings; 2B uses a frozen protocol, whereas 4B and 9B use greedy decoding. On held-out OlympiadBench under forced termination, however, the BaseRule advantage is detectable at 2B but not at 4B or 9B.

The mechanism tests add two useful qualifications. On 2B, truncation strongly reduced loops with periods below 256 tokens but did not detectably reduce loops of at least 1,024 tokens. Removing attention heads reduced a similar number of detected loops yet produced only a 2.3-point accuracy gain, so loop counts alone do not identify the responsible intervention. Most analyses were selected using development data; the paper notes that some OlympiadBench runs had already been seen and that one rule was selected using OlympiadBench loops. The 144-item copying test is a targeted integrity probe, not evidence that other copying, retrieval, or long-context behavior is unaffected. For a short replication, pair every edit score with same-site controls, a forced base, and a collateral-function probe before accepting its mechanistic story.

Read this for a reusable evaluation operation: pair a model-editing gain with same-site controls, forced termination, and an integrity probe before assigning the gain a mechanism.

[abstract; §S4.SS3; §S4.SS4; §S5.SS1; §S1, Results and contributions; detailed results in §S5.SS4; §S7, Forced termination; §S6.SS1; §S6.SS6; §S7; §S9, Scope; §S4.SS4; §S5.SS3](https://arxiv.org/abs/2612.19633v1) · [abstract; §2, S2.SS0.SSS0.Px1.p1; abstract; §4, S4.p1](https://arxiv.org/abs/2611.09382v1)

## A 30-Step Hold Target Improves Risk-Calibrated VLA Stopping in Simulation

*[Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies](https://arxiv.org/abs/2612.19947v1)*

Standard manipulation benchmarks can hide a deployment failure: they end an episode when a simulator detects success, so continued actions that undo the goal are not measured. With oracle termination disabled, SmolVLA reached the goal in 52.6% of Meta-World episodes but retained it at the standard horizon in only 26.8%; on LIBERO, the tested policies lost 12.0–15.1 percentage points between reaching and retaining the goal at twice the standard horizon.

The method changes the monitor’s target. Instead of classifying whether the task appears successful at the current instant, it predicts whether success will survive a 30-step freeze-and-hold. At each action-generation call, a lightweight head reads hidden states already computed by the frozen VLA, combines them with proprioception, and makes the prediction without another Transformer forward pass; the reported CPU head runtime is below 0.1 ms. A stopping rule is then calibrated with Learn-then-Test (LTT) under explicit premature-stop risk definitions. LTT itself is a testing framework that constructs valid p-values for candidate risk-control settings before combining tests.

The decisive comparison changes only the supervision target: on dynamic Meta-World tasks under conservative risk calibration, hold-outcome training outperformed an otherwise matched instantaneous-success classifier by 2.9–4.9 percentage points. In live Meta-World trials, conservative calibration raised post-hold success from 26.5% to 35.6%, rescuing 92 episodes at the cost of one premature-stop failure and reducing rollout time by 20.3%. A less conservative counterfactual-harm definition raised success to 39.8% and reduced rollout time by 32.2%, showing that the risk definition changes the operating point. At the standard LIBERO horizon, stopping raised primary-split retention across all three tested policies while reducing measured rollout time by 29.9–35.8%; the OpenVLA-OFT confirmation-split gain was not significant. Held-out-task evaluations improved retention across the four reported policy–benchmark pairs, although one cross-suite transfer result was negative.

For a new monitoring project, the transferable operation is to define the intervention endpoint before collecting labels: here, “stop now and hold for 30 steps.” Then compare that target against instantaneous success with matched features, model capacity, data splits, and calibration budgets; report retention, premature-stop harm, and time together rather than treating detection accuracy as the endpoint.

The evidence remains bounded. All experiments were conducted in MuJoCo simulation, so real-robot effectiveness under different braking, contact, and sensing conditions is unestablished. The 30-step target is also not automatically portable: extending the hold to 60 steps without retraining reduced live gains on dynamic Meta-World tasks. Finally, the LTT guarantee is marginal and assumes exchangeability; unseen-task and horizon-transferred results are empirical checks, not per-task guarantees.

Read this paper to see how changing a monitor’s label from instantaneous success to a defined physical consequence can improve stopping decisions, while exposing the trade-off between retention, premature-stop risk, and rollout time.

[abstract](https://arxiv.org/abs/2612.19947v1) · [Section 2.1, Learn then Test procedure](https://arxiv.org/abs/2110.01052v5)

## Statistical Significance Does Not Automatically Validate a Data-Use Accusation

*[Hypothesis Misalignment in ML Data-Use Auditing: When Statistical Guarantees Fail to Control False Accusations](https://arxiv.org/abs/2612.21343v1)*

Earlier work had already made attack coverage concrete. DATABench classifies auditing methods by internal versus external signals, and reports 17 evasion attacks, five forgery attacks, and nine evaluated methods. The benchmark’s authors also say it primarily focuses on image datasets and does not thoroughly explore finer-grained threat models. The separate inferential question is whether a statistically significant audit signal supports the decision claim that a model used a claimant’s data.

The new paper targets that inferential link. It notes that p-values and e-values can guarantee control of incorrectly rejecting a tested null, while not necessarily controlling the probability of falsely accusing an innocent model owner of using a dataset. Its diagnosis is hypothesis misalignment: many audits test a surrogate, such as the absence of a model-behavior signal, rather than actual training-data use.

Methodologically, the paper formalizes the actual data-use hypothesis and the audit’s surrogate hypothesis, then derives an exact characterization of how their alignment governs transfer of a statistical guarantee to a false-detection guarantee. This changes the research operation from reporting significance alone to checking, for the intended decision, whether alignment is established under the permitted claimant inputs.

That check is adversarially testable. The paper’s false-claim construction lets a claimant choose protocol-permitted inputs before victim training and follow prescribed marking and detection procedures; the authors state that this preserves protocol integrity and temporal precedence. The target is therefore an innocent model without requiring protocol violations or post hoc access to the eventual victim.

In the reported LLM experiments, LLM Dataset Inference and LexiMark reached 100% attack success rate on all three audited models; the experiments used 100 repetitions per configuration and α=0.01. The setup used Guardian documents published after the model releases to exclude their use in original training, but the authors explicitly say these were not literal end-to-end realizations of the defined attacks.

Read that result as a controlled susceptibility signal, not a population-wide rate. The paper’s limitation is also narrower than a claim that every input is dangerous: for methods without a certified positive alignment bound, it establishes only a trivial worst-case guarantee, not a large false-detection probability for every permitted input. The external-signal study evaluated five representative image-classifier methods and omitted TRACE because no open-source implementation was available.

Practical takeaway: before treating an audit statistic as provenance evidence, write down the actual data-use null, the tested surrogate null, the claimant’s allowed inputs and commitment time, and the alignment condition that links them. If that condition is unproved, report significance as evidence about the surrogate signal—not as a controlled false-accusation probability.

Use it to audit whether a p-value supports actual training-data use or only a surrogate behavior signal.

[abstract](https://arxiv.org/abs/2612.21343v1) · [§5.1, Overview of DATABench](https://arxiv.org/abs/2507.05622v3)
