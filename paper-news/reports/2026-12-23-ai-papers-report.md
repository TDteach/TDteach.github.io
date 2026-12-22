# 2026-12-23

## Fixing a browser executor reduced an estimated web-app training gain

*[Browser-Based Evaluation Can Overstate Gains in Web App Generation](https://arxiv.org/abs/2612.31761v1)*

[Shah and Wagle](https://arxiv.org/abs/2612.31761v1) examine a risk in using browser-based evaluation as a training reward: an executor can give credit without establishing that an app works. Earlier, [WebGen-Bench](https://arxiv.org/abs/2505.03733v2) had already used requirement-linked interaction tests reviewed by researchers. On three audited Bolt.diy model runs, its automated judgments agreed with human judgments 86.1–94.4% of the time—a limited validation, not a guarantee for other settings.

The new study isolates executor choice. The authors held 1,512 generated apps, their test suites and scoring rule fixed, changing only the executor. The apps came from an untrained 0.5B model and six independent training runs; training used the original executor as part of its reward. Patching it reduced the estimated trained-versus-untrained gain from 0.048 to 0.014 on a 0–1 scale. The difference between estimates was 0.034, with a 95% confidence interval of 0.008–0.061; the patched estimate alone does not establish a significant gain.

A seeded-defect check exposes the tradeoff. At a 0.5 pass threshold, the original executor passed 28 of 29 working apps and 28 of their 29 script-free copies. The patched executor passed just one script-free copy, but also passed only 20 working apps. It was not a complete correctness oracle: five of eight variants with faulty calculations still passed. A plausible alternative explanation for part of the reduced gain is therefore that the patch also penalizes genuine functionality; the comparison does not show that every lost point was an original false pass.

The training intervention matters too. In a separate rebuilt-reward experiment, replacing a sampled reference penalty with exact per-token KL raised mean script presence from 46.3% to 92.7%. Yet exact-answer pass rate was 4.4%, versus 7.5% for the untrained model; script presence did not demonstrate functional improvement. Deterministic answer tests covered 29 of 36 held-out prompts, and the main comparison used single-file apps from one small model.

**Next experiment, not reported by the authors:** create additional paired working and deliberately broken apps, retain the intact versions as controls, and score both with each executor against blinded human checks and deterministic expected outputs. Compare false passes and false failures separately. If the original disproportionately passes verified defects, that supports an evaluator-bias explanation; if the patch disproportionately rejects verified working behavior, stricter execution may also account for some of the score change.

The fixed-input executor swap and paired defective apps show how to measure both inflated scores and the cost of making an evaluator stricter.

[Sections 4.1–4.3; Section 4, KL regularisation; Appendix A.2; Section 6](https://arxiv.org/abs/2612.31761v1) · [Section 3.2, Test Case Construction; Section 4.3, Table 5](https://arxiv.org/abs/2505.03733v2)

## An orthogonal target rotation improves embedding distillation without changing pairwise geometry

*[Equivalent Geometry Does Not Imply Equivalent Distillation Targets](https://arxiv.org/abs/2612.32418v1)*

Reducing a teacher embedding to student width chooses which information survives, but still leaves a choice of orthogonal coordinate frame. Every rotation of the reduced target preserves its pairwise similarities, while direct supervision uses different target vectors. Relational losses are invariant to this choice; the authors report that learned projectors can instead absorb supervision without reliably moving the student toward the teacher.

[ORBIT-KD](https://arxiv.org/abs/2612.32418v1) fits a corpus-level orthogonal Procrustes rotation using paired reduced-teacher and student embeddings, then directly supervises the student with the rotated targets, without a learned projector. The method uses PCA for reduction, can refresh the rotation between epochs, and adds an H0 connectivity loss to its endpoint objective.

An [earlier geometry-aware distillation paper](https://arxiv.org/abs/2509.25253v1) already studied Procrustes and Gram-matrix losses for hidden features: under its centered, unit-norm assumptions, zero Procrustes distance is equivalent to zero feature-Gram distance. The distinction in ORBIT-KD is the use of a fitted frame to construct direct embedding targets. The papers' empirical evaluations use different setups, so their scores are not directly comparable.

In a controlled experiment with Qwen3-Embedding-0.6B as teacher, MiniLMv2-H384 as student, a 15K corpus and rank-384 PCA, alignment improved the nine-task average over the unaligned target by 2.25 points with one initial fit and 2.47 points with epoch-wise refresh. These comparisons include the H0 term and preserve the reduced target's Gram matrix. In the same configuration, a least-squares map raised initial cosine agreement from 0.65 to 0.99, but finished 4.43 points below the once-fitted orthogonal rotation; unlike the rotation, it changed the target Gram matrix.

Projector initialization also mattered. In endpoint-only ablations, initializing learned maps with the Procrustes solution improved them by 3.8–11.1 points over default initialization, although they still trailed the aligned-target result. In a separate objective decomposition in this configuration, endpoint alignment added 4.96 points without H0, and adding H0 contributed another 0.61 points.

The main benchmark comparisons used three seeds and five epochs. Task-level results varied: TALAS beat ORBIT-KD on MRPC for the 22M student, although ORBIT-KD led on the other eight tasks in that configuration.

For a transferable experiment, hold the reduced target and data fixed while comparing an unaligned target, a corpus-fitted rotation and a learned projector. Track the target Gram matrix, endpoint loss and downstream scores separately, and vary projector initialization: this tests whether better initial agreement or lower training loss predicts a better student in your setting.

Learn how to separate target geometry, coordinate choice and projector behavior when testing an embedding-distillation objective.

[Abstract; §§3.1, 5.3; Appendix C.2–C.4; Appendices B.3 and D.1](https://arxiv.org/abs/2612.32418v1) · [Abstract; Section 4, Theorem 3](https://arxiv.org/abs/2509.25253v1)

## FisherQuant improves AIME accuracy in two matched 3-bit comparisons

*[FisherQuant: Trajectory-Sensitive Low-Bit Quantization for Reasoning Models](https://arxiv.org/abs/2612.33476v1)*

At low bit widths, small rounding errors can redirect a reasoning model’s choices even when overall weight error is small, the authors of [FisherQuant](https://arxiv.org/abs/2612.33476v1) argue. Their proposed calibration target is sensitivity to competition between sampled responses, rather than numerical error alone.

For each calibration prompt, the method samples multiple short responses, computes sequence-level log-probability gradients, and subtracts their within-prompt mean. The resulting sensitivity is intended to discount perturbations that affect all sampled responses similarly and emphasize those that change their relative probabilities. FisherQuant uses this signal to adjust shared block scales before packing, prioritizing sensitive weights. It is an offline, rotation-free procedure; it needs neither answer labels nor long target-domain traces, but does require multiple usable, loop-free short responses per prompt.

A different calibration target appears in [FlatQuant](https://arxiv.org/abs/2410.09426v4): it minimizes quantized Transformer-block output reconstruction error, with reported W4A4 language-modeling experiments on LLaMA models. Those cited results use different models, tasks and quantization settings from FisherQuant’s AIME comparison, so they do not establish a matched head-to-head result.

**The controlled comparison:** on identical 4.00-bits-per-weight affine INT3 grids, with no BF16 exceptions, FisherQuant replaced unweighted mean-squared-error scale search. On native 32K AIME evaluation, Qwen3-8B Pass@1 rose from 34.17% to 62.29%; Qwen3.5-35B-A3B rose from 65.42% to 80.42%. Calibration differed between models: the 8B experiment used MATH prompts excluding AIME, while the 35B experiment used short no-think traces.

**The format boundary:** for Qwen3-8B W4A4 with three-level HiFloat4, retaining 2% of linear weights in BF16 changed AIME Pass@1 by −0.21 percentage points relative to no BF16 retention; the 95% confidence interval was −3.33 to +2.92 points. This result used fake quantization, and the paper says native W4A4 MoE kernels were pending for its largest evaluated model. The supplied evidence does not establish a general inference-speed gain.

A useful follow-up is to hold the grid, memory budget and calibration prompts fixed while comparing trajectory-weighted scale search with reconstruction-error search. Repeat across formats, measure calibration sampling cost, and benchmark native execution where available. The question is whether sensitivity to competition among responses predicts held-out accuracy beyond the particular grid and models tested here.

Read for a matched-grid test of trajectory-sensitive calibration, alongside a 4-bit result showing why the benefit of extra precision depends on format.

[Sections 1–2; Section 4.1; Section 4.2 and Table 1; Section 5.1 and Table 4; Section 8](https://arxiv.org/abs/2612.33476v1) · [Section 3.1, The Training Objective; Section 4.1, Implementation Details; Section 4.2 and Table 1](https://arxiv.org/abs/2410.09426v4)

## Delayed quantization state can carry record information across DP-SGD steps

*[Privacy Has Memory: Cross-Step Numerical State Leakage in Mixed-Precision Differentially Private Training](https://arxiv.org/abs/2612.32043v1)*

DP-SGD clips each per-example gradient to norm C and adds Gaussian noise. Delayed low-precision scaling, however, can retain unnoised batch-maximum statistics: a record at step 0 can change scaling on later benign batches. Those later gradients can therefore change even after the record is gone, creating a channel outside the accounted transcript.

The implementation risk has a precedent: the Opacus paper warned that its compatibility checks cannot detect every operation that breaks sample independence or tracks statistics outside the privacy guarantee. That warning alone does not establish whether a particular quantization implementation isolates its scaling state. The new paper examines that numerical state directly.

The authors model Gaussian-noised gradient sums while tracking auxiliary scaling state separately. With frozen shared parameters, deterministic state evolution and fresh independent noise, they derive an exact Gaussian privacy profile. In a constructed delayed-quantizer example, hidden transcript separation reaches C√H for buffer horizon H. A separate add/remove analysis shows that when one sampling event triggers multiple later perturbations, treating those steps as independently subsampled can underestimate divergence. These theoretical results depend on their stated models; they are not an exact characterization of adaptive training.

In a Qwen2.5-7B-Instruct counterfactual audit, replacing one ordinary WikiText-2 record produced hidden transcript separations of 5.837C for delayed FP8 and 12.700C for delayed NVFP4, above the paper’s 2C replace-one reference. The effect remained nonzero through 96 steps with a 32-step buffer, batch size four and C=1.

A future-only white-box NVFP4 audit, starting both worlds from the same parameters, reached ROC-AUC 0.922 versus 0.477 for a matched null, over 40 independent world pairs. This demonstrates distinguishability in that setting, not a numerical lower bound on live ε. Multi-epoch and final-checkpoint-only black-box audits remain open.

Stateless per-row FP8 reported 0.000 leakage across the audits and MedMCQA perplexity of 10.150 versus 10.230 for delayed FP8 at nominal ε=8. The utility runs did not carry an end-to-end DP guarantee, and all experiments used one NVIDIA RTX PRO 5000 Blackwell GPU.

For a transferable experiment, compare delayed scaling with stateless per-row quantization at matched noise. Trace whether persistent state depends on raw records and whether one record changes another record’s quantization; then test the resulting trajectories rather than inspecting clipping alone.

Learn how to audit a numerical-state pathway that can persist beyond the record and the clipped gradient that introduced it.

[Abstract; Sections IV-A, IV-B, V, VI-A, VI-B, VI-C and VII; Table III](https://arxiv.org/abs/2612.32043v1) · [Appendix C, A3.p3](https://arxiv.org/abs/2109.12298v4)

## Transferred critics narrow the apparent advantage of world-model adaptation

*[Demystifying Cross-Domain Policy Adaptation with World Models](https://arxiv.org/abs/2612.31964v1)*

Cross-domain adaptation reuses source-domain knowledge when target dynamics change and interaction is limited. The authors identify a comparison problem: model-based methods often retain a source-trained value function, while model-free baselines train their critics from scratch. Transferred value information can therefore be mistaken for a world-model benefit. [1, abstract]

In a controlled comparison across four tasks, all methods started from a source policy and used 20 target demonstrations. At a matched budget of 50,000 target transitions, giving the model-free IBRL baseline the source critic raised its cumulative success from 0 to 0.83, exceeding a basic Dyna variant that also received the critic but lacked a margin and dynamics ensemble. Cumulative success sums evaluations through the budget; it is not a final success percentage. [1, §4.1, Table 1]

The authors then tested when the world model added value. In this benchmark, Dyna exceeded the strengthened model-free baseline only when it combined a dynamics ensemble with prior-guided action selection: mean cumulative success was 1.80 versus 1.50. A separate Threading ablation localized the margin’s effect: removing it from target interaction and imagined rollouts increased the steps needed to first reach 50% success from 30,000 to 50,000, while removing it from the TD target alone had little effect. [1, §4.2, Table 1 and Figure 4]

The resulting method, DomainADEPT, plans with a dynamics ensemble and fine-tunes its proposal policy on target demonstrations while tethering it to source behavior to limit drift. It keeps the source value frozen. Across four simulated manipulation tasks and one locomotion task, it reached approximately 70% average final success, the highest among the evaluated methods under matched interaction budgets; the budget was 50,000 steps per task except for the longer-episode TPA task, which received 100,000. [1, abstract; §§6.1, 12]

The boundaries matter. On two real-robot tasks, one adaptation run reached 20/20 and 18/20 successes after 50 target episodes, with 20 evaluation trials per point. A frozen source value can fail when the shift changes which states are good: oracle planning achieved zero success for the hole-rotation shift. The controlled experiments also do not establish performance across broader visual, sensor-noise, or partial-observability gaps. [1, §§6.4, 11.5, 12]

For a transferable comparison, match critic initialization and target demonstrations first, then ablate where prior guidance acts. Report planning compute alongside environment steps: this paper matches interaction budgets, not computational budgets. [1, §12]

Use the critic-transfer control and margin ablation as a template for testing whether a world model, rather than inherited value information, improves adaptation.

[Abstract; Sections 4.1–4.2, Table 1 and Figure 4; Sections 6.1, 6.4, 11.5 and 12](https://arxiv.org/abs/2612.31964v1)
