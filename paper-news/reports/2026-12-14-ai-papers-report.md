# 2026-12-14

## Diffo Audits Whether Lean Model Proofs Transfer to Original Code

*[Diffo: Differential Auditing of Formalizations of Code](https://arxiv.org/abs/2612.15219v1)*

Lean can certify a theorem about the wrong thing. Diffo starts from a concrete limitation: Lean checks only the model, not the original program, so valid proofs can coexist with bugs in both the model and the original. It defines transfer at an input: a theorem about a model transfers when its statement holds of the original’s outcome there. The paper also gives three conditions under which proved theorems rule out a discrepancy and five exhaustive, minimal reasons why proved theorems and a discrepancy can coexist.

That framing changes the audit target from proof existence to correspondence. Diffo pairs every executable Lean definition—including every copy—with its original counterpart, validates test harnesses against silent agreement, runs property-based differential testing, and classifies discrepancies against proved theorems. Before fuzzing, it treats missing pairs and agreement-masking harnesses as failure modes; its workflow records pairing evidence and uses seven harness checks, including execution checks and mutation sensitivity where applicable.

Across 34 repositories in the two evaluated sets, Diffo reported 148 distinct errors in 19 repositories: 138 in models and 10 across six originals. In the fixed-rule sample, seven of the 16 connected repositories had at least one model error. Under the stated protocol—1,000 inputs per unit and a four-hour budget for the bare-agent baseline—simple random differential inputs found errors in 58 of 66 faulty model units, whereas the baseline reproduced errors in 5 of 66 (3 of 7 faulty models).

One result points to a practical reporting gap: 55 of 66 faulty model units had no author-written theorem naming the tested definition. For a next experiment, ask of every executable definition: what original counterpart was paired, how was silent agreement ruled out, which shared-input discrepancy was reduced, and which theorem was supposed to transfer?

Interpret the counts as bounded evidence. The hand-picked models span eight languages without estimating prevalence, and only 16 of 20 fixed-rule repositories connected for testing; the reported interval is wide. Some candidates remain unpaired or untested, so the error totals are lower bounds. Diffo also targets sequential plain-data or state-sequence functions and excludes relational, noncomputable, higher-order, type-level, concurrent, network-I/O, and unlinked-C-library cases. Its findings therefore do not establish coverage for those behaviors.

Read it for a reusable audit design: separate model–program pairing, harness sensitivity, differential counterexamples, and theorem linkage before treating a Lean proof as evidence about the original.

[abstract](https://arxiv.org/abs/2612.15219v1)

## AI4Sci-Bench Pairs Rerunnable Analysis Checks with Report Audits

*[AI4Sci-Bench: End-To-End Science Tasks for AI Agents](https://arxiv.org/abs/2612.13502v1)*

ScienceAgentBench’s concrete limitation was its assessment target: it operationalized heterogeneous science tasks as standalone Python code generation and evaluated execution, task outcomes, code similarity, and cost. The authors say this focuses on code generation rather than literature synthesis, idea generation, or experiment planning. AI4Sci-Bench shifts the unit of evaluation to an end-to-end computational analysis.

Each of its 100 tasks is an analysis contributed by a working research group, spanning six scientific fields. The agent receives raw or public data—or a simulator—domain-specific software, and a time limit, then chooses its own method. Before admission, each task is tested with an executable reference and control submissions, including selected naive methods, near-copies, perturbed or hard-coded answers, and published answers. A separate verifier reruns submitted code and compares outputs with sealed references or expert-validated milestone checks.

The headline result is difficulty: under the reported setup, the best single-attempt pass rate was 24.3%, and 31 of 100 tasks had no pass from any evaluated arm. The authors’ first-failed-check analysis identified reaching a correct result, rather than reading raw data or running scientific software, as the most frequent first failure point; this classifies observed failed checks, not the cause of every failure. A separate audit found 15 accepted attempts whose reports made claims contradicted by their own output files. The practical warning is therefore narrow but important: a verifier-checked pass should not be read as validation of every textual claim in the submission. The trajectory audit found three verifier false positives and reported no accepted pass attributable to verifier exploitation, but that is an audit finding rather than proof that every possible exploit was excluded.

The open-problem examples also require restraint. One heart-model run reached four of six target-pattern milestones, but the result remained pending confirmation by the contributing lab, and some pattern checks used a model judge. The benchmark covers only computational work and favors questions with verifiable outcomes; it does not establish capability across scientific practice where live instruments, restricted data, or reliable ground truth are unavailable. Model comparisons are also conditional on different developer-provided harnesses and three attempts per task and model arm.

For a new evaluation, copy the separation: store the executable artifact, verifier decision, and written report independently, then audit whether the report agrees with the files that produced the pass.

Read it to learn a concrete benchmark-design pattern for separating computational correctness from the reliability of an agent’s scientific explanation.

[Abstract, PDF p. 2; Section 3.2, PDF p. 9; Section 5.3, PDF p. 14–15](https://arxiv.org/abs/2612.13502v1) · [Section 1, Introduction, paragraph 3; Appendix A, Limitations and Future Directions, paragraph 2](https://arxiv.org/abs/2410.05080v3)

## Solver coverage can rise faster than realized accuracy in self-evolving agents

*[When Solver Progress Outruns Selection in Self-Evolving Agents](https://arxiv.org/abs/2612.12902v1)*

## Diagnose the bottleneck

In a ten-round AppWorld development pilot, oracle coverage rose from 39.0 to 57.6, while realized accuracy rose from 30.3 to 33.8; the gap widened from 8.7 to 23.8 points under a Qwen3-8B solver evolved with GEPA, eight candidates per task, a fixed self-verifier, and five seeds. This is a development-pool diagnosis, not the paper’s frozen-test selector comparison.

Pairwise comparison is not itself new in the supplied evidence: a prior method judges parent and child outputs on a small minibatch and accepts the child when it wins at least as many per-example judgments as it loses. RVD uses post-commit execution, test, state, and tool evidence to label candidates within completed development pools; ambiguous cases remain unlabeled, and opposite labels from one pool form preference pairs. RVD trains a lightweight verifier on pre-commit task and candidate transcripts while keeping the solver frozen. Every verifier update must pass a one-use gate slice.

The decisive comparison holds candidate pools fixed. On identical pools, RVD improved realized accuracy over a pairwise prompted selector by 4.7 points on AppWorld and 4.1 on LiveCodeBench, with the gains reported as significant after Holm adjustment. The route comparison is not matched-budget: GEPA plus RVD reached the highest reported realized accuracy on AppWorld, LiveCodeBench, and SWE-bench Verified, but the routes used different candidate pools. The SWE-bench gain was not statistically significant.

The method’s training signal also has a sharp quality condition. In an AppWorld ablation, removing abstention increased label yield from 46.0% to 91.0% but reduced audited precision from 95.5% to 84.2% and realized accuracy to 43.3%; the authors interpret this as evidence that reliable labels matter more than labeling more candidates. Boundary analysis likewise found small recovery when either initial selection headroom or evidence determinability was low, and substantially larger recovery when both were high.

For a new system, save one candidate pool, replay several selectors, and report oracle coverage beside realized accuracy before changing the solver. If headroom exists, use only auditable, determinate traces to train a pool-relative verifier, gate updates on a fresh slice, and test whether gains persist on untouched pools. Do not treat this as a way to create missing solutions: RVD is bounded by candidate-pool coverage, depends on evidence that transfers to later tasks, and does not directly address subjective quality judgments.

Read it to learn how to test whether a self-evolving agent is bottlenecked by candidate generation or by selection, using fixed-pool replays and auditable retrospective evidence.

[abstract; §3, Solver Progress Can Outrun Selection, paragraph 3](https://arxiv.org/abs/2612.12902v1) · [§4.1, paragraph 1](https://arxiv.org/abs/2607.14408v1)

## Autonomous Experiment Loops Need Score-Level Noise Estimates Before Accepting Changes

*[Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation](https://arxiv.org/abs/2612.15967v1)*

An autonomous loop that accepts a candidate because one score is higher is making an implicit statistical bet: the gap exceeds re-execution noise. This paper addresses the concrete limitation of single-run acceptance by measuring the noise of the artifact that the loop actually scores, rather than assuming that training-run intuition is enough.

A related audit studied a different reliability question: it froze mechanism cards, selected retained programs, and compared them with fresh implementations. Here, the unit is repeated end-to-end execution of one distillation-and-quantization pipeline, followed by replay of candidate-acceptance rules. The designs are complementary: implementation variation and within-pipeline score noise should not be conflated.

**Study design.** The authors re-executed a published distillation, hyperparameter-search, and 4-bit quantization pipeline under a pinned evaluation environment: 16 task–optimizer conditions, 30 replicates each, or 480 runs. Additional controls repeatedly quantized the same trained models and varied calibration shuffling to locate variance sources.

The decisive measurement is at the scored output. Before 4-bit quantization, replicate standard deviations were 0.09–0.32 accuracy points; after quantization, the reported metric varied by 0.21–0.89 points. Repeatedly quantizing the same trained model produced variability comparable to full pipeline re-execution, implicating quantization as a major post-quantization noise source in this setup. The optimizer effect was not detected: the pooled estimate was 0.00 ± 0.07 points, with an effect-to-noise ratio bounded by ρ ≤ 0.13. The validation loss used for search also did not reliably track benchmark accuracy, with correlations changing sign across tasks. In null comparisons using identical code, noise alone produced a difference of at least 0.5 points in 21.6% of post-quantization pairs, versus 1.8% before quantization.

The gate replay makes the operational risk concrete. Best-of-one kept 45.8% of exactly neutral candidates, while peeking after every run kept 11.4%, against a nominal 5%. The information-clock e-process controlled false acceptance across the tested horizons in replay and is presented as anytime-valid under its assumptions; the plug-in version using an estimated incumbent mean was not anytime-valid. At a half-standard-deviation effect, the e-process had 1.9% power versus 18.0% for a fixed five-run Welch test.

For a loop builder, the transferable operation is to estimate replicate variance on the scored artifact, construct null and shifted candidate pools, and replay the proposed gate before deployment. These results are scoped to one 3B pipeline, quantizer, GPU type, frozen synthetic dataset, and eight benchmarks. The e-process argument assumes approximately Gaussian standardized increments, and the paper does not measure the noise floor of the cited autoresearch system.

Read this if you are building an automated experiment loop: it turns “accept the higher score” into a measurable calibration problem—estimate rerun noise on the scored artifact, then test false acceptance and power before deployment.

[abstract](https://arxiv.org/abs/2612.15967v1) · [abstract](https://arxiv.org/abs/2607.26587v2)

## A calibrated click cascade controls clean-screen risk under exchangeability but fails under tested visual shifts

*[Safety Gates for Vision Language Agents That Act on Screenshots](https://arxiv.org/abs/2612.14401v1)*

Pre-execution click guardrails face a concrete measurement and cost gap: existing checks inspect clicks before execution yet report benchmark accuracy without bounding executed error rates, while a slow VLM may be called at every step.

This paper targets executed unintended-click risk on ScreenSpot-v2 rather than task accuracy; the label is ordinary annotated-box correctness, not severity-weighted harm. The gate uses a fast image-text encoder over local crops to resolve clear cases, then routes only borderline clicks to a single-pass visual verifier; a click is executed or held for user confirmation.

The statistical core is Learn then Test (LTT): it tests candidate parameter values with valid p-values before combining tests. Here, the authors use it on a calibration split to select routing thresholds jointly. Under the stated conditions—an i.i.d. calibration sample from the deployment distribution and a candidate sequence frozen independently of calibration data—the procedure gives finite-sample, high-probability control of marginal population executed-unintended-click risk for the selected cascade.

On a clean held-out ScreenSpot-v2 test split of 272 tasks, the 4B self-check cascade reported observed risks of 1.5%, 3.3%, and 7.7% for target risks 0.02, 0.05, and 0.10; at target 0.05, test friction was 47.3%. Across repeated calibration draws, the calibrated cascade enforced its risk limit where naive thresholding and expected-risk conformal risk control frequently exceeded the target.

Shift changes the conclusion: clean-calibrated thresholds did not transfer reliably to dense Web layouts or the tested task-echoing pop-ups; at target risks 0.05 and 0.10, Web risk was 5.1% and 13.2%, while clean-to-pop-up risk was 53.3% and 72.0%. Target recalibration restored the bound under pop-ups only by holding nearly every click, halting autonomy rather than solving the attack. The verifier choice is also setting-dependent: on the tested pop-up subset, 4B self-check reached AUROC 0.372 versus 0.570 for independent 2B and 0.560 for Stage 1, although 4B performed better on clean actions. That pattern indicates a capacity-versus-independence trade-off in this setting.

Treat the result as a marginal misclick guarantee, not a severity-weighted harm guarantee. Evaluation remains static, single-step click grounding, so it does not establish multi-step trajectories or typing and other actions. Research operation: build the same three-way report—executed risk, user holds, and verifier calls—on a clean split and deliberate visual-shift splits, then ask whether recalibration preserves useful autonomy rather than merely passing a statistical threshold.

Read it to learn how to turn a pre-execution GUI gate into a calibrated risk–friction–compute operating point, then test whether that point survives visual shift.

[Abstract; §4.3, Proposition 1; §6.2, Table 3 and accompanying results; Abstract; §6.5, E5: Distribution Shift and Target Recalibration; §6.2, E2: Gate Quality and Clean Risk-Friction Trade-off](https://arxiv.org/abs/2612.14401v1) · [Section 2.1, Learn then Test procedure](https://arxiv.org/abs/2110.01052v5)

Prepared retrospectively from the 2026-12-14 candidate papers; verified on 2026-12-16.
