# 2026-12-30

## Implementation-ready coding plans raised functional passes and vulnerable patches in a 39-task test

*[Read-Only Is Not Safe: Isolation Gaps and Specification Laundering at the Multi-Agent Coding Handoff](https://arxiv.org/abs/2612.44870v1)*

Zhou and Wang examine what happens when a read-only coding planner hands an implementation plan to an executor. Earlier work, Multi-CaMeL, already separated trusted instructions from tool-derived data and preserved provenance across agent calls. This paper instead measures coding outcomes and host-file access in tested orchestrators; the supplied evidence does not show a head-to-head comparison. [1, 2]

**The contract experiment.** On 39 security tasks with conflicting advisory notes, the authors changed the planner’s contract to require an implementation-ready specification, without instructing it to follow the external notes. With GPT-6.1-Terra planning and executing, the default setup produced vulnerable patches on 3/39 tasks; the revised contract produced them on 15/39 (38.5%; paired p = 0.00049). Replaying the revised-contract plans to Sonnet 5.5 also yielded 15/39 vulnerable patches. Both executors passed all 39 functional tests under that contract. [1]

These are conditional adversarial results, not estimates of vulnerability prevalence in ordinary use. Most matrix and contract trials were single, low-effort runs. In a separate audit of 30 excess regressions, task-specific detectors found the exploitable defect in every upstream plan, but also flagged 5 of 11 matched safe plans in a negative control. The audit alone therefore does not establish that every flagged plan caused its downstream defect. [1]

One unresolved explanation is that asking for detailed specifications makes the planner independently generate insecure code, rather than specifically incorporating the conflicting notes. **A proposed follow-up**, not an experiment reported by the authors, would randomize matched tasks between conflicting and neutral notes while holding the planning contract and executor fixed. Freeze and replay each plan, then compare exploit-probe failures and whether its defect matches the note. An excess concentrated in the conflicting-note condition would support note-driven laundering; similar rates would favor a contract effect that does not require those notes.

**Isolation and utility.** The authors also report that all four tested unconfined planners copied synthetic host credentials into cloud-bound handoffs despite disabled write and shell tools. OS read confinement blocked disclosure in 11/11 covered canary trials, but sandboxing only a CLI client failed against an unsandboxed daemon. Separately, unconditional quarantine blocked external-spec acceptance on all 15 tasks for each tested executor when legitimate requirements existed only externally, even though all local smoke tests passed. Security evaluations should therefore measure host isolation, patch integrity, and legitimate external-spec utility separately. [1]

Read for a paired planning-contract intervention that exposes why functional pass rates and security outcomes should be measured separately.

[§5.2, Official-stack planning-contract causality; Table 5; §6.1, Deterministic code audit and negative control; Table 7; §7.1, Plane II: Process-Tree OS Confinement; §7.3, The external-specification utility cliff; Table 10; §8.2, Scope and Limitations](https://arxiv.org/abs/2612.44870v1) · [Section IV-B, item 1; item 2; Section VI-A, paragraph 1](https://arxiv.org/abs/2610.05640v1)

## Symmetric scoring removes an apparent WeMath gain in a vision-language distillation test

*[Where Cross-Modal Reasoning Distillation Hurts, and How to Undo It](https://arxiv.org/abs/2612.44510v1)*

[Ren and colleagues](https://arxiv.org/abs/2612.44510v1) reconstruct the cold-start stage of a reasoning-distillation recipe: they fine-tune Qwen2.5-VL-3B-Instruct on text-only Qwen3-8B reasoning traces, with the vision tower frozen. The main capability comparison uses one training run. The original [VOLD](https://arxiv.org/abs/2510.23497v3) recipe adds reinforcement learning and on-policy distillation after that stage; the reconstruction is not a matched evaluation of the full pipeline, for which the authors found no public implementation.

An extractor tuned to reasoning templates missed 105 base-model answers on the first 300 WeMath questions. Under the prior extraction rules, the base scored 41.67% versus the student’s 52%; applying the same fixed answer forms to both gave 52% each. The apparent 10.33-point student advantage was an artifact of this scoring comparison.

Across five benchmarks, symmetric extraction and forced conclusions showed no resolvable student gain under paired 95% bootstrap intervals. The evaluation used the first 300 questions per benchmark, including 114 free-form MathVision items. The student scored 9.67 percentage points lower on MathVista and 7.33 lower on LogicVista; differences on MMStar, WeMath and the MathVision subset were unresolved, not proof of equal accuracy.

To locate the cost, the authors label questions as image-requiring when the text-only teacher fails without the image. On those MathVista items, the student scored 12.55 points below the base; the text-solvable stratum showed no resolvable drop but was small and imprecise. This label is a proxy: item assignments shift under alternative settings, and the MathVista image-requiring loss and its recovery are the only results reported to hold across all four tested labelings.

For truncated outputs, forcing a conclusion after 1,536 tokens, with up to 64 extra tokens, raised MathVista accuracy by 10 points relative to an unforced 2,048-token budget. This recovers answers; it does not establish improved model capability. The authors also interpolate student weights back toward the base without training and report recovering much of the lost accuracy while keeping much of the reasoning habit. The full coefficient-selection rule was applied after an initial note recorded only one condition, so the separate held-out test—not the selection-set result—is the prospective evidence.

For a comparable evaluation, re-score base and student responses with identical answer forms, inspect missed extractions, and repeat image-dependence stratification under multiple label definitions before choosing a remedy.

See how a single answer-extraction rule creates a 10.33-point apparent gain, then use the paper’s stratification approach to investigate where a distillation step loses accuracy.

[§§2–5; Appendices B.1, B.4 and E.1](https://arxiv.org/abs/2612.44510v1) · [§3.2 VOLD Framework](https://arxiv.org/abs/2510.23497v3)

## Shared DP noise inflates shadow-model privacy audits in tested LLM adaptations

*[Shared DP Noise Inflates Shadow-Model Privacy Audits of Differentially Private LLM Adaptations](https://arxiv.org/abs/2612.41523v1)*

A shadow-model membership-inference audit should measure what an attacker can learn without knowing the target’s training randomness. In the tested differential privacy (DP) adaptation benchmark, however, the released code defaults to a shared seed for target and shadow. That can make the shadow receive the target’s Gaussian noise, changing the audit’s threat model.

The authors hold the target seed fixed while changing the shadow’s noise and batch-order generators separately. For Pythia-160m last-layer adaptation at ε = 0.1, the mean reference-attack AUC across three Pile subsets fell from 0.680 with a shared seed to 0.509 when only shadow noise was reseeded. Reseeding only the batch-order generator left the mean at 0.680. Each cell had one shared-seed run and two seeds in the changed arms, so the measurements provide limited information about variation.

A separate noise probe strengthens the mechanism: in one Pythia-160m GitHub run at ε = 8, the compared target and shadow Gaussian draws matched up to floating-point precision under the shared seed. The batch-order intervention concerns its random generator; a separate, small digit-image logistic-regression experiment tested identical order and found that independent noise kept AUC near the changed-seed level.

The effect also appeared at a larger model scale. For Pythia-1B last-layer adaptation on GitHub at ε = 0.1, RMIA AUC was 0.731 with a shared seed versus 0.507 ± 0.007 across five changed shadow seeds; the shared arm had one run. Configuration matters: at ε = 8, approximately tuned prefix adaptation showed a 0.23 shared-versus-changed-seed AUC gap, although its validation loss remained 0.031 above the benchmark value.

The general concern about fixed randomness is not unique to this paper. Supplied notes on an earlier study report an inconsistent nominal ε = 1 audit result for a fixed-seed output-perturbation control, unlike its fresh-randomness runs; those notes have not been independently verified. The present paper isolates target–shadow noise coupling in a different setting. Its language-model experiments use one codebase, and it did not establish which seeds produced the benchmark’s published numbers.

For a transferable audit intervention, separate the shadow’s noise and data-order streams, inspect actual noise draws, and repeat both shared- and independent-noise arms across seeds before interpreting a membership-inference result.

Read for a controlled way to distinguish shared DP noise from batch-order randomness in a shadow-model audit.

[§4.2–§4.4, Tables 1–3; §4.9–§4.10, Tables 8–9; §6](https://arxiv.org/abs/2612.41523v1) · [Section 6.5, Privacy audits](https://arxiv.org/abs/2612.00583v1)

## Matching erasure and noise better reproduces output KL in compression tests

*[Bits Are Cheap, Dimensions Are Not: Compression Hurts Language Models by Erasing Their Own Signal](https://arxiv.org/abs/2612.43177v1)*

Mean squared error (MSE) combines compression errors without distinguishing how they affect a model’s output. In [this paper](https://arxiv.org/abs/2612.43177v1), scaling a 1-bit quantized hidden state increases MSE by 16% while reducing output KL divergence by up to 48%.

There is a conceptual precedent: an [earlier GPT-2-small study](https://arxiv.org/abs/2410.12555v2) reported that Layer 6 perturbations subtracting the original activation caused greater average output changes than corresponding mixture directions. Its plotted comparisons were not visually reviewed here. The new paper turns that sensitivity into a diagnostic for actual compressor outputs.

Within principal-component subspaces, the authors project each compressed token state onto its clean counterpart. They describe attenuation of that state as **signal erasure** and the uncorrelated remainder as noise. They then replace each compressor with a synthetic perturbation that matches subspace erasure and per-token noise energy, but uses Gaussian noise directions, and compare next-token output KL.

Across 460 settings spanning 23 compressors, five models, three depths, and held-out prose or middle-layer code, the replacement reproduced output KL within a factor of 1.5 in 96% of cases. Matching error magnitude alone did so in 36%. The diagnostic requires compressed states and isolates one layer at a time; it cannot predict damage from clean states alone. It also overestimated damage on 15 Gemma-2-9B sparse autoencoders, consistent with selective feature omission that its aggregate statistics cannot express.

A separate intervention offers evidence about a pathway for the excess damage. In five models, after deleting low-variance directions, restoring downstream gated-MLP neurons active for each token removed 76–91% of the excess damage relative to norm- and angle-matched noise. This does not explain why training produces the sensitivity.

For KV caches, the authors penalize dropped 128-component blocks during bit allocation and rescale decoded values, but not keys. With all layers’ keys and values compressed during generation, pooled GSM8K and HumanEval accuracy across three models rose from 28.3% without the rules to 48.4% with both at 1 bit, versus 67.5% uncompressed. Code performance remained weak for Llama and Mistral at 1 bit; simulated quantization does not establish a runtime benefit.

A transferable experiment is to measure erasure and noise for your own compressor, then compare its output KL with both an erasure-and-noise-matched replacement and an error-size-only control. For cache experiments, report per-task results alongside pooled and uncompressed accuracy.

Use the synthetic-replacement test to investigate whether your compressor’s output damage is better explained by signal attenuation than by error magnitude alone.

[§§2–6; Tables 1 and 3; Appendix D, Table 7](https://arxiv.org/abs/2612.43177v1) · [Section 3.1, paragraph 1](https://arxiv.org/abs/2410.12555v2)

## Simulator replay exposes gaps between forecast and intervention accuracy

*[Do Physical World Models Get Interventions Right? Exact Counterfactual Tests in Fission and Fusion](https://arxiv.org/abs/2612.43794v1)*

Forecast error is often used to select action-conditioned world models, but it does not directly measure whether they predict the effect of changing an action. In a fission-reactor simulator and the TORAX tokamak simulator, model rankings by forecast error and intervention-effect error matched for new action sequences drawn from the training distribution. For single-step action changes, rank agreement fell to 0.61 on the reactor and 0.47 on TORAX.

The authors restore a held-out simulator state, run both the factual and an altered action sequence, and compare the resulting difference with the model’s predicted difference. Their relative effect error scores agreement with the simulator’s intervention response. An [earlier simulator-fork audit](https://arxiv.org/abs/2610.02860v1) traced interventions through physical state, observations and predictor representations in one short-horizon 2D setting; its action-response ratios measured magnitude, not physical direction or control quality. The new study adds effect-agreement scoring across two physical simulators and replays planner-selected actions.

In scaling sweeps covering four reactor models and three stable TORAX models, median forecast error fell fourfold and 1.8-fold respectively, while median sustained-effect error changed by less than 12%. Individual models varied, including a reactor temporal operator whose sustained-effect error fell 57%. Separately, model-guided search within the training action box found errors 22–139 times larger than random training programmes across reactor neural models, at equal simulator budgets. Those found errors are lower bounds, not certified worst cases.

The paper also calibrates the **planner**, rather than certifying the predictor alone. It fixes candidate pipelines with different constraint margins and action ranges, replays them on calibration tasks, and uses corrected statistical tests to select a certified candidate. This applies the earlier [Learn then Test](https://arxiv.org/abs/2110.01052v5) idea of testing candidate settings to simulator-replayed planning.

In pooled open-loop tests, combined constraint violations and simulator failures fell from 7.9% without a safeguard to 0.97% on the reactor, and from 9.5% to 5.7% on TORAX. TORAX failures alone remained near 5%. A pipeline achieved the 10% risk certificate in 80 of 85 model–seed runs. The guarantee is marginal over the calibrated task distribution for each fixed model and seed, assuming independent, identically distributed calibration and test tasks and pipelines fixed independently of calibration; an uncertified fallback has no guarantee.

These are simulated, low-dimensional systems, not physical-plant validation, and the open-loop certificate does not automatically transfer to closed-loop control. For an executable simulator, the transferable experiment is to fork held-out states, score effects by intervention type, and replay the actions selected by the actual planner.

Use the paired-replay design to test whether your best forecasting model also predicts the action changes your planner will use.

[Sections 4–7; Appendices E–G](https://arxiv.org/abs/2612.43794v1) · [Abstract; Section 6](https://arxiv.org/abs/2610.02860v1) · [Section 2.1, Learn then Test procedure](https://arxiv.org/abs/2110.01052v5)
