# 2026-12-21

## Physics-flagged records often match their sources, while forced repair fabricates values

*[Physics Checks Expose, but Forced Repair Fabricates: Auditing LLM Extraction of Perovskite Solar Cell Data with a Deterministic Provenance Gate](https://arxiv.org/abs/2612.29853v1)*

An earlier workflow for alloy spall-strength papers prioritized text and table values, derived missing quantities from physical relations, and recorded evidence. PerovAudit tests whether physics-flagged records deviate from their sources and whether a provenance gate can block unsupported numeric edits.

From 1,785 open-access articles, the authors extracted 15,139 perovskite solar-cell device records; deterministic rules flagged 462 (3.05%). In a stratified 100-paper audit, 78 of 109 matched hard-flagged records faithfully reproduced their sources; the weighted estimate was 71.56% (95% CI 56.31–85.46%). Among unflagged records, an estimated 44.74% (95% CI 33.41–56.30%) contained silent errors, chiefly scope over-extractions. These are different populations: neither a flag nor its absence establishes source fidelity.

On 298 hard-flagged records, forced GPT repair produced 272 adjudicated constraint-satisfying fabrications (91.28%): changes that passed the physical identity but contradicted the source. Allowing abstention alone reduced GPT fabrication to a bounded 17.11–40.27%; the bounds reflect 69 edited outputs without arm-blind labels. A provenance-grounded prompt that also forbade back-calculation yielded 0.00% fabrication for GPT and 0.67% for Qwen. The abstention-only arm was tested only on GPT, and the source-fidelity instruction and back-calculation ban were not isolated.

The deterministic gate eliminated the remaining observed fabrication, but on injected errors recovered 56%, versus 100% for ungated provenance-grounded repair; evidence not naming the device nearby was rejected. In the real-record repair sets, a sign/unit normalizer before the gate enabled correct repairs for 7.05% of GPT records and 8.00% of Qwen records, with no adjudicated fabrication in either sample. The findings come from CC-BY JATS XML articles and two repair-model backbones; other sources, models, or prompts may differ.

A plausible alternative is that the back-calculation ban, rather than improved source use, accounts for the additional reduction in fabrication. As a follow-up—not an experiment reported by the authors—use a 2×2 prompt design on the same flagged records: independently toggle source-fidelity instructions and the calculation ban, allow abstention in all arms, and have blinded adjudicators count paired fabrications, correct repairs, and abstentions. A reduction from the ban alone would support the alternative; an independent source-fidelity effect would support a different explanation.

Learn how to audit flagged and unflagged records separately and measure a provenance gate’s tradeoff between blocking fabrication and recovering errors.

[Abstract; Sections 3.2, 3.4 and 4](https://arxiv.org/abs/2612.29853v1) · [Section 1, paragraph 7; Section 2.1, paragraphs 2–5](https://arxiv.org/abs/2604.07584v1)

## Rounding stalls recurrent-state updates in tested hybrid reasoning models

*[Cannot Forget, Cannot Stop: Rounding to Nearest Stalls the Recurrent State of Hybrid Reasoning Models](https://arxiv.org/abs/2612.29580v1)*

Hybrid reasoning models can save serving memory by caching recurrent state in bf16 rather than fp32. In the [new paper](https://arxiv.org/abs/2612.29580v1), all ten tested models hit the token limit more often with bf16 across 153 competition problems and budgets up to 32K tokens. Nine had lower measured accuracy against the mean of two fp32 runs, although one model showed no significant accuracy change.

An [earlier study](https://arxiv.org/abs/2611.12127v1) had already found longer outputs and more cap hits with bf16 round-to-nearest state in five of six models on 590 competition-math problems. Same-width stochastic rounding returned length, cap rate and accuracy to fp32 levels in four of the five affected models; Nemotron-3 was the exception. The newer paper adds targeted tests of which updates are lost.

**Mechanism.** Round-to-nearest can repeatedly map an update smaller than half a unit in the last place back to the stored state, so the update fails to accumulate. The authors reproduce the failure in fp32 by skipping updates that bf16 would stall, and reverse it in bf16 by stochastically rounding only those updates. In tests on Qwen3.5 9B and Qwen3.6 35B-A3B, skipping stalled decay reproduced nearly all of the full-skip effect; skipping writes had little effect on 9B and a smaller effect on 35B. The studied Nemotron Mamba-2 models instead lost small writes. The decay-versus-write split remains unresolved for Falcon-H1R 7B.

**Remedies and measurement.** Across 31 reported stochastic-rounding and deterministic-store comparisons, 30 met the authors’ three-percentage-point non-inferiority margin against fp32 for budget-hit rate and accuracy; only 19 met a two-point margin. The deterministic fp32-scale store matched fp32 on Gated DeltaNet in the main experiments, but trailed fp32 by a few points on two Nemotron models.

Serving behavior can obscure the problem. In a fixed-load, preemption-free Qwen3.5 9B experiment, rebuilding state from tokens every 16K tokens eliminated roughly three-quarters of bf16’s excess budget hits; rebuilding every 4K eliminated nearly all, while fp32 remained unaffected. Almost all generation runs used vLLM 0.30 on one GPU, and multi-token verification decoding was outside the measurements.

**Transferable test.** Compare bf16 and fp32 under fixed load without preemption, tracking both cap hits and accuracy. Then vary rebuild intervals and use targeted decay-versus-write interventions to ask which state updates matter for the architecture under test, rather than assuming a single mechanism transfers.

The targeted skip-and-repair interventions provide a concrete way to test whether stalled decay or writes drive a recurrent-state precision failure.

[Abstract; §§3.1, 4.2–4.5; Appendices A, B, E and F](https://arxiv.org/abs/2612.29580v1) · [Section 4, Table 1; Section 6, Table 3](https://arxiv.org/abs/2611.12127v1)

## Proxy recipe separation does not guarantee target-scale rankings

*[Accounting for Seed Noise in Language Model Pretraining: From Checkpoint Spread to Proxy Recipe Rankings](https://arxiv.org/abs/2612.30317v1)*

Small pretraining runs can guide recipe choices, but checkpoint-to-checkpoint movement within one run need not measure run-to-run uncertainty. In DataDecide, checkpoint spread underestimated three-seed noise by a median factor of 1.47 across 3,497 discrete-accuracy cells, yet overestimated it by 1.1–7 times across 3,839 log-perplexity cells. Linear detrending did not calibrate error bars across all tested scales. (§3.2; Appendix B.6, Table S8)

**What to vary.** Sampling more initialization-only or order-only runs cannot identify total variance when interactions outside those slices are unconstrained. The paper recommends bundled seeds that vary random sources together, recipe-specific variance estimates, and replicated crossed designs when attribution to individual sources matters. In a 20M crossed control, estimated interaction shares had a median of 0.05, while hardware rerun noise accounted for substantial variation; bundled runs matched the total crossed spread in that experiment. The case for recipe-specific estimates also comes from DataDecide: tests rejected a shared variance floor in 3–7 of 11 domains at each scale from 150M to 1B, across 25 mixtures with three seeds each. (§4.1–4.3; Appendices C.3, D.2 and E)

**What rankings establish.** The authors use recipe-specific variances in dependence-aware Welch tests for individual pairs, and calculate a target-free separability statistic, SNRsep, that discounts finite-seed noise from variation among recipe means. Across 120 DataDecide task–scale cells, its Spearman association with observed pairwise transfer was +0.813, using three-seed, three-checkpoint-smoothed 1B targets and excluding the budget-truncated 750M proxy scale. (§5.2; Appendix F.6)

Separation is not a transfer guarantee. In the Datablations OSCAR subpanel, five-seed proxies at 2.8B or 4.2B had higher separability than corresponding C4 panels, yet only 9 of 21 recipe pairs transferred to the single-run 8.7B targets. This comparison cannot establish target-side seed uncertainty. (§5.3; Appendix F.6, Table S22)

A follow-up experiment would replicate target-scale runs and test whether a well-separated proxy winner remains a winner there. That separates the question of proxy precision from the question of transfer. The authors also caution that three-seed DataDecide cells leave individual recipe intervals wide, and that numerical operating points depend on training schedules and token budgets. (§6, Limitations)

Read this to design a seed-aware recipe screen and distinguish a precisely resolved proxy ranking from evidence that the ranking transfers.

[§3.2, §4.1–4.3, §5.2–5.3, §6; Appendices B.6, C.3, D.2, E and F.6](https://arxiv.org/abs/2612.30317v1)

## RAVEC values recomputation by whether it repairs or damages the selected answer

*[Where to Recompute: Learning Recoverability for Compute-Efficient LLM Reasoning](https://arxiv.org/abs/2612.30824v1)*

A correct new candidate may never reach the user: a fixed selector can reject a repair or let a higher-scoring error displace a correct answer. [Earlier persistent-pool search](https://arxiv.org/abs/2605.25143v2) already made historical prefixes available for later expansion. [RAVEC](https://arxiv.org/abs/2612.30824v1) instead values a reopening by whether the selected answer changes from wrong to right or right to wrong.

After an initial answer, the authors clone the same parent state and randomly vary the retained prefix and suffix-token budget, keeping the generator and selector frozen. They label interventions by selected-answer correctness before and after, then estimate repair and damage separately. A finite-horizon controller weighs intervention value and future opportunities against computation costs to choose a reopening and budget or stop. The action space is suffix replacement, not arbitrary editing.

The selector matters to the choice. Holding generated candidates fixed while replacing a 0.6B outcome-reward model with a 4B one reversed intervention preferences for 23.1% of diagnostic parents. This does not mean the larger selector was uniformly better; it shows that action values can depend on the selector.

In a Qwen3-8B factorial at 2.4 times the baseline expected operations, the authors compared selected-correctness and candidate-coverage rewards while holding the generator, selector and other listed factors fixed within each search-domain contrast. On MATH-500 and LiveCodeBench, selected accuracy rose from 97.2% and 53.9% to 98.9% and 56.7% in the incumbent-only domain; in the persistent-prefix domain, it rose from 97.9% and 55.0% to 99.1% and 57.2%.

Across 14 models, the eight-task core macro gain over an adapted PB-SMC comparator averaged 1.34 percentage points at equal expected operations. Nested 95% intervals excluded zero for 12 of the 14 models. Against a tuned full-pool PB-SMC variant with broader historical-prefix access, Qwen3-8B used 8.9% fewer operations at 97.0% MATH-500 accuracy and 10.2% fewer at 55.0% LiveCodeBench accuracy. These protocol-specific comparisons do not establish an advantage over native PB-SMC.

Costs remain important: the authors estimate that 307.8 GPU-hours of offline work are recovered after roughly 1–4 million questions. Parallel best-of-N had lower single-request latency in their measurement.

For a follow-up experiment, clone parent states, randomize reopening actions, and record both repairs and damage after selection. Repeat with a different selector and compare action rankings; this separates candidate generation from the decision that determines the returned answer.

Read it for a controlled way to test whether extra reasoning improves the answer a selector actually returns, including when changing the selector changes the preferred intervention.

[Abstract; §§3–5, 7–8; Appendices I.1, J, K.6.1, M and N](https://arxiv.org/abs/2612.30824v1) · [Section 1, Introduction, paragraph 4](https://arxiv.org/abs/2605.25143v2)

## Effect-prediction feedback improves gold-medal rate in a three-run MLE-bench Lite comparison

*[Guiding ML Research Agents through Effect Prediction and Observation](https://arxiv.org/abs/2612.30312v1)*

A validation score tells an ML research agent whether an edit improved performance, but not whether the edit produced its intended effect. That leaves an important ambiguity: an idea may be poor, or its implementation may simply have failed to produce the behavior it was meant to test.

[EffectPreconception](https://arxiv.org/abs/2612.30312v1) asks the agent to state a testable prediction about an observable effect before running an edit. When a domain decomposition or earlier observations support it, the agent also relates that effect to an expected score change. After execution, the system checks the effect separately from the score outcome and retains evidence—including from discarded candidates—in a ledger used for later proposals.

The broader predict–observe–update pattern has precedent: [Belief-Calibrated Optimization](https://arxiv.org/abs/2609.01861v1) predicts candidate effects, grades them against task results and traces, and revises a persistent belief record. The present paper focuses on measuring an edit’s intended effect separately from its validation outcome. The supplied evidence does not document a direct comparison between the two methods.

On 22 MLE-bench Lite competitions, adding EffectPreconception to [MLEvolve](https://arxiv.org/abs/2606.06473v1) increased the mean gold-medal rate from 56.1% to 65.2%; the any-medal rate rose from 77.3% to 78.8%. The comparison used Claude Opus 5, 12 hours per competition, and three independent runs. MLEvolve already included graph-based cross-branch reuse and a planner–coder split; the result concerns the feedback add-on in this setup.

In an Autoresearch ablation with Sonnet 5, the full method achieved mean final validation bits per byte of 0.9404, versus 0.9465 after removing effect predictions while retaining measured history and outcome relations. Each condition used three independent 100-node searches and 1,200 seconds of training per candidate. The authors note that some removal variants used a modified harness without rerunning the full method under that harness, so component attribution remains incomplete.

Useful probes are not guaranteed: an erroneous measurement can make ledger feedback misleading. Outcome relations are predictive rather than causal and may stop transferring as a model or training procedure changes.

For a research agent you build, try pre-registering whether an optimizer edit should raise or lower gradient norms, measure them under consistent conditions, and retain that observation alongside validation performance even if the candidate is discarded. Then compare subsequent proposals with and without access to the record.

Read it for a concrete way to test whether retained measurements of an edit’s intended effect help an ML agent choose subsequent experiments.

[Abstract; Section 4.3, Table 2; Section 4.5; Appendix C.5; Appendix F](https://arxiv.org/abs/2612.30312v1) · [Sections 3.2–3.3; Appendix A, Algorithm 1](https://arxiv.org/abs/2609.01861v1) · [Sections 3.2.1 and 3.4](https://arxiv.org/abs/2606.06473v1)
