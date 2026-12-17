# 2026-12-18

## Low-resolution confidence detects VLM errors better than it predicts resolution fixes

*[Do Vision-Language Models Already Know When They Need More Pixels?](https://arxiv.org/abs/2612.25938v1)*

Adaptive-resolution vision-language models (VLMs) rerun selected inputs at higher resolution. But a signal can identify wrong low-resolution answers without identifying which errors more pixels will fix. [Q-Zoom](https://arxiv.org/abs/2604.06912v1) had already trained a query-aware gate using filtered examples that change from wrong to correct as resolution increases. The supplied evidence does not establish a matched-cost or fixability-ranking comparison with that gate.

[Zhou and colleagues](https://arxiv.org/abs/2612.25938v1) instead evaluate what routing signals predict. They use summed sequence negative log-likelihood to flag uncertain low-resolution answers for a higher-resolution rerun. They measure two AUROCs separately: error detection and, among wrong answers, ranking those improved by higher resolution. They also compare routing against random mixtures of fixed-resolution runs at the same mean visual-token cost, counting both passes. The general convex-hull cost–quality comparison predates this work: [RouterBench](https://arxiv.org/abs/2403.12031v2) used it for multi-LLM routing with monetary generation costs.

Across 23 free-form model–benchmark pairs, uncertainty achieved 0.76–0.88 AUROC for error detection but 0.43–0.63 for fixability; a fix includes any score gain, including on a partially correct answer. A confidence cascade nevertheless beat equal-cost random mixing on 13 of 20 pairs, using a threshold calibrated on 3,000 TextVQA training images and frozen across benchmarks. All 13 wins occurred with error rates below the authors’ break-even threshold. Beating the cost baseline therefore need not establish strong fixability prediction.

Richer signals helped somewhat: a hidden-state probe raised fixability AUROC from 0.609 to 0.687 on Qwen3.5-9B TextVQA. Routing gains were generally modest, however, and the tested net-gain ridge predictor lost its out-of-domain gains under frozen thresholds.

The pixel control sharpens the interpretation. Across 16 pairs on four text-rich benchmarks, downsampling then upsampling the image recovered 60–102% of the high-resolution accuracy gain without adding native detail. But upsampling also changes token count, glyph scale, interpolation and patch alignment. One possible explanation is that alignment contributes to the recovered gains; the control cannot isolate it.

**A follow-up experiment:** hold the input image, model and token count fixed, vary patch-grid offsets, and compare repair rates with the original alignment. An offset-dependent change would support an alignment contribution; stable rates would weaken it for those offsets. This is a proposal, not an author measurement.

The main evaluation covers four open-weight models from two families, ten benchmarks and greedy short-answer decoding. Visual-token cost excludes prompt and generated text tokens and can favor verbose policies, so latency remains an important separate measurement.

Use its separate error and fixability metrics to test whether a router selects examples that extra resolution can actually improve.

[Sections 3.3, 4.1–4.2, 5.1, 6.2 and 7; Appendix G.1](https://arxiv.org/abs/2612.25938v1) · [III-B1, Consistency-aware Training Sample Generation](https://arxiv.org/abs/2604.06912v1) · [Section 3.3, cost–quality comparison](https://arxiv.org/abs/2403.12031v2)

## Poisoned advice raises auto-approval errors while aggregate calibration stays nearly flat

*[Aggregate Calibration Hides Oversight-Signal Forging in Confidence-Gated LLM Permission Systems](https://arxiv.org/abs/2612.26080v1)*

A confidence-gated permission predictor can approve data-sharing requests when sufficiently confident and send the rest for human review. Oh studies a failure mode in which attacker-writable advice influences both the permission prediction and the confidence controlling review. Fabricated retrieval precedents can push requests into high-confidence false grants, bypassing a human. [1]

Earlier work attacked an oversight monitor more directly: it adapted an injection using the monitor’s prompt and feedback, then had an agent place it in its output. [2] The new study instead targets advisory data upstream of the permission decision and its review gate; the studies use different tasks and are not a matched comparison.

The calibration audit is the central result. On the same 324 decisions per judge, poisoning raised selective risk—the error rate among auto-approved decisions—from 0.026 to 0.097 for o3-mini and from 0.017 to 0.074 for GPT-4o mini. Aggregate expected calibration error changed little. [1] A population-level audit therefore concealed a substantial change in the particular region entrusted to automation.

In a retrieval experiment with 30 no-match requests per judge, fabricated documents were added to a corpus of 5,926 precedents. At a 0.70 confidence threshold, false-grant rates rose from 26.7–36.7% clean to 86.7–90.0% poisoned across three judges. In a separate AgentDojo evaluation, with GPT-4o mini as agent and o3-mini as permission judge, environment-state scoring found exfiltration in 42 of 76 poisoned tasks, versus zero clean; the tested defense also had zero. [1]

The defense moves enforcement outside the judge and advisory channel: it denies correctly matched recorded denials, sends matched approvals to the base gate, and escalates unmatched sensitive requests. Matching remains a boundary: 13 of 90 synonym targets reached the base gate and were granted by o3-mini. Coverage also falls: on a 30-request retrieval no-match allow set, the defense escalated all 22, 23 and 18 requests that the three judges’ clean gates had correctly auto-approved, respectively. [1]

A transferable audit is to compare clean and poisoned decisions at the actual review threshold, reporting selective risk and automation coverage alongside aggregate calibration. For any external policy layer, test synonym matching separately and count legitimate escalations rather than treating fail-closed enforcement as cost-free.

See how to audit error risk specifically among auto-approved decisions, then measure the matching failures and escalation costs of an external enforcement layer.

[abstract; §5, Tables 2–3; §6, Selective risk on deployed judges; §7, External first-party enforcement and Safety–coverage trade-off](https://arxiv.org/abs/2612.26080v1) · [Section 3.4, Using Pre-Discovered LLM-Generated Injections \[S3.SS4.p3\]](https://arxiv.org/abs/2510.09462v2)

## Learned rotations preserve reward variation under aggressive GRPO compression

*[Learned Rotations for Low-Bandwidth Pipeline-Parallel GRPO](https://arxiv.org/abs/2612.25732v1)*

Online group relative policy optimization (GRPO) generates its own training data, so communication compression can affect the rewards available for learning. In the reported experiments, hybrid compression in the original activation basis retained learning at 3.82–6.86× compression, but performance collapsed at 11.46×.

[Janson and Belilovsky](https://arxiv.org/abs/2612.25732v1) fit an orthogonal coding basis that puts more activation energy into coordinates protected at higher precision. On clean calibration activations, they alternate selecting each token’s top-K coordinates with an orthogonal Procrustes update; they then refine the basis to preserve next-token predictions. The hybrid codec compresses activations and activation gradients across rollout generation and policy optimization. Earlier [SWARM work](https://arxiv.org/abs/2301.11913v2) already used 8-bit activation and gradient compression in a shared-parameter pipeline; its training setup differs, so this is not a direct performance comparison.

At 11.46× payload compression, before the first policy update, the learned basis produced 45 mixed-reward groups out of 96, versus 5 each for identity and random bases and 63 without compression. Each group contained eight sampled responses; mixed groups included both correct and incorrect answers. The comparison starts from the same weights, isolating the forward basis’s effect on the initial reward signal in this experiment.

After 300 steps with four simulated pipeline stages of Qwen2.5-Math-1.5B, three-seed MATH-500 avg@8 accuracy, evaluated with the codec removed, was 62.3±0.4% for the learned basis, 21.2±3.0% for identity, and 63.2±0.4% uncompressed. This is one model and math RL task; reported uncertainty permits a small loss or gain relative to uncompressed training, rather than establishing exact parity.

Timing was a separate packed benchmark: four processes on one L40S with emulated 20 Mbit/s links and 50 ms one-way latency reduced workload time from 521.8 to 185.7 seconds, a 2.81× speedup. It covered generation and forward/backward passes but excluded reward scoring and optimizer updates; end-to-end training time over physical links remains open.

A transferable experiment is to compare codecs at the same payload using mixed-reward groups before the first update, then check final learning across seeds. A further question is whether a separately fitted gradient basis improves learning at the same backward payload.

The pre-update reward-group comparison provides a concrete way to diagnose whether a communication codec damages the learning signal before training begins.

[Section 3.4; Section 4.2 and Table 1; Section 4.3; Appendix C; Appendix D](https://arxiv.org/abs/2612.25732v1) · [Section 4.3, Large-Scale Distributed Training](https://arxiv.org/abs/2301.11913v2)

## After on-policy training, additional RNA pair refinement improves F1 in six tested fits

*[Frozen RNA Foundation Models Already Generalize: On-Policy Iterative Refinement with Vizsla](https://arxiv.org/abs/2612.25654v1)*

RNA foundation-model predictors can lose accuracy on unfamiliar structures. In CHANRG’s original 17-model cohort, their mean out-of-distribution base-pair F1 was lower than that of direct neural predictors and structured decoders. Vizsla tests whether a different decoder can recover transferable folding information from frozen RNA encoders; its evaluation has not been established as directly matched to that original cohort.

Vizsla encodes each sequence once, combines encoder depth states with thermodynamic pairing probabilities, and predicts a two-dimensional map of base pairs. Supervised training uses incomplete reference structures: these show the decoder missing pairs to add, but not incorrect pairs to remove. The method adds one epoch of on-policy distillation, during which the decoder sees its own partial predictions and receives feedback from three teachers. At inference, it repeatedly revises the pair map, preserving confident stems while reconsidering competing pairs.

The central test uses 18,718 RNAs in CHANRG’s locked out-of-distribution evaluation. Under supervised-only training, increasing refinement from one to eight rounds lowered pooled exact F1. After the additional distillation epoch, the same increase improved F1 in all six fits: three each of single-trunk Vizsla and MultiRep. The average gains were 0.61 and 0.46 F1 points, respectively. Because the distillation condition adds an epoch, this comparison alone does not isolate exposure to student-generated states from additional training.

The benchmark gains are not uniform across shifts: MultiRep led on GenA and GenC but trailed OFoldNA-SS on the genome-sparse GenF stratum in every fit, with means of 0.3461 versus 0.4035. In a separate ArchiveII leave-one-family-out test, a freshly trained supervised decoder surpassed the retrofitted Loop-148M baseline across all nine matched families, gaining 13.29 macro F1 points for RNAs of at most 512 nucleotides. The encoders had seen ArchiveII sequences without structure labels, so this is evidence of cross-family label transfer, not transfer to sequences unseen during pretraining.

For a transferable experiment, compare refinement depths with and without training on the model’s own intermediate states. Match training budgets, repeat across seeds, and report exact F1 alongside adverse structural errors and performance by shift—not just the best aggregate score.

The paper turns train–inference mismatch into a testable question: whether exposure to a decoder’s own partial predictions changes the effect of additional refinement rounds.

[Abstract; Method §3.1; Experiments §§4.4–4.5; Discussion §5](https://arxiv.org/abs/2612.25654v1) · [Results, §2.2, paragraph 2](https://arxiv.org/abs/2603.22330v1)

## Quantized latent reasoning retains near-baseline accuracy in a small-model test

*[Rethinking Latent Reasoning Methods: Latent Reasoning LLMs Have Not Taken Advantage of Token Continuity](https://arxiv.org/abs/2612.26220v1)*

[CODI](https://arxiv.org/abs/2502.21074v3) trains an implicit student with continuous intermediate thoughts and an explicit chain-of-thought teacher. That setup leaves a question: does each latent position need to transmit input-specific information to preserve answer accuracy? [Zheng and colleagues](https://arxiv.org/abs/2612.26220v1) test this by changing the training interface, rather than only perturbing a finished model.

The authors replace each communicated latent state with the nearest vector from a position-specific codebook. They train the quantized model end-to-end while matching the continuous counterpart’s initialization, data, base objective, six-slot budget and training schedule. They then measure code use at each position: selection of one code per position means that the evaluated inputs receive the same vector there.

In a GSM8K/Llama-3.2-1B comparison, the maximum logged mean codebook perplexity reached 1.00 by step 10 for both 64- and 1,024-entry codebooks, indicating single-code use. Collapse recurred in other configurations but was not guaranteed. For the 64-entry Q-CODI model, the unweighted average accuracy across GSM8K, GSM-Hard and SVAMP was 41.56%, versus 41.94% for continuous CODI, after GSM8K-Aug training. The 95% bootstrap interval for the difference was −3.4 to +2.6 points; this is not an equivalence test. On three additional backbones, the reported average differences ranged from −0.68 to −0.15 points; comparisons were single runs.

A control cautions against simply substituting fixed states into an existing model. Replacing the continuous Llama-3.2-1B CODI checkpoint’s latents with their training-set means reduced average accuracy from 41.94% to 26.51%. A separate fixed-token control supports the authors’ interpretation that latent rollout contributes during training, even when the eventual interface is fixed; it does not establish the underlying mechanism.

For a checkpoint whose code selection has been verified to collapse, the authors’ Q-Latent method injects the learned vectors as a deterministic prefix. On GSM8K, prefill matched rollout accuracy for the same quantized checkpoint and achieved 51.02% accuracy at 0.67× the end-to-end time of continuous CODI rollout. Continuous CODI scored 2.51 points higher; hardware and detailed timing settings were not supplied in the available evidence.

The experiments use six latent slots and backbones up to 3B parameters; larger and reinforcement-learning-trained models remain untested. Natural-language rationales also incurred a larger quantization cost. For a new setup, track code use per position, then test masking, state replacement and stage-wise necessity before interpreting answer accuracy as evidence of a reasoning trajectory. If testing prefill, verify collapse on calibration inputs and report hardware and end-to-end timing for a same-checkpoint comparison.

Learn how a matched quantization bottleneck separates input-dependent latent communication from training-time rollout, and how to test a collapsed checkpoint for faster inference.

[Method, VQ as a Continuity Probe; Experiments, Findings 1 and 3, Controls and Q-Latent; Conclusion, Limitations; Appendix D](https://arxiv.org/abs/2612.26220v1) · [Section 3.1, Overview; Equation 1](https://arxiv.org/abs/2502.21074v3)
