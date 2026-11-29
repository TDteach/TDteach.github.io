# 2026-11-30

## FrameCheck Audits Financial Framing After the Numbers Are Correct

*[Right Numbers, Wrong Story: When LLMs Narrate Financial Changes Beyond Their Inputs](https://arxiv.org/abs/2611.26968v1)*

Numeric correctness alone does not ensure narrative fidelity. The paper isolates a narrower failure: an LLM can state a number correctly while adding a judgment or cause that its input does not supply.

In the main change-only setup, plain LLM drafts judged 17.2% of changes and added an unsupported cause for 77.0%; the corresponding judgment rate for 10-K writers was 1.5%. This evaluation averaged four drafts per change across 17 open instruction-tuned LLMs and 980 test changes, with input limited to the line item, fiscal year, and signed change.

FrameCheck guides drafting with professional examples describing changes of similar magnitude. After drafting, it flags judgments that professionals would not use and causes the input does not give, then removes them by rule without another model call.

Prompting with a norm card backfired in this evaluation: explicitly listing word-use ranges increased judgment-word use, reaching 80.0%. In the ablation, size-matched retrieval alone lowered the judgment rate from 17.2% to 4.0% and unsupported causes from 77.0% to 20.9%; later edits reduced them further.

In the main evaluation, FrameCheck judged 1.0% of changes and left unsupported causes in 0.4% of drafts, bringing judgment frequency near the 10-K writers’ rate. In a separate paragraph experiment with writer-provided cause notes, the style variant reduced magnitude-word use from 32.1 to 3.5 per 100 changes and unsupported causes to 20.5%, versus writers’ 3.4 and 28.9%. The paper cautions that the default retrieval variant leaves more judgment words in multi-change paragraphs and recommends style or faithful variants there.

The boundaries matter: norms come from English-language US 10-K filings, so transfer to earnings releases, other markets, or languages is untested. The cause detector relies on connective rules and can miss causes introduced by other verbs or placed in the subject. Reader effects and some labels rely on LLMs; finance-professional validation remains future work. Some primary metrics also share FrameCheck’s detection rules, creating partial circularity.

Research operation: separate number preservation, magnitude framing, and causal support into independent test layers. Then stress-test each layer with paraphrased causes and non-US genres, and report where the detector fails. The transferable idea is to audit output choices against a reference usage distribution and the supplied evidence, rather than assuming a more detailed prompt will calibrate generation.

Read it to learn how to test a numerically correct financial draft for invented magnitude and causal framing with a no-extra-model-call cleanup stage.

[abstract; Section 4.2, paragraph 1; Table 2; Section 4.3, paragraphs 2–3; Limitations](https://arxiv.org/abs/2611.26968v1)

## R² Cuts Mean Crop-and-Zoom Calls by 12.39% in a Matched GRPO Comparison

*[$R^2$: Recognizing and Reducing Redundant Visual Tool Use](https://arxiv.org/abs/2611.27070v1)*

## The change in measurement

The paper identifies a concrete evaluation limitation: benchmark accuracy alone does not reveal whether tool interactions are beneficial or redundant. Its method changes the unit of analysis in two steps. CAT distinguishes Tool-Independent, Tool-Beneficial, Challenging, Tool-Harmful, and Ambiguous samples. Under the paper’s CAT protocol, Tool-Beneficial samples are a minority on all seven benchmarks and reach 12.44% at most for the Qwen3-VL-8B-Instruct teacher.

At call level, VFD estimates how much a particular observation supports the reasoning that followed it by comparing length-normalized likelihoods of the same already-generated subsequent reasoning under actual and alternative visual feedback; it does not regenerate a trajectory or use an external evaluator in the score calculation. RA-GRPO combines this dependency signal with a category-conditioned base call cost to assign relative efficiency advantages among correct trajectories, supplementing outcome-based supervision. The design therefore does not simply penalize every visual call.

The evidence has three useful layers. Offline VFD discrimination was above chance on both evaluated datasets under the strict annotation mapping, with materially different ROC-AUC values across the datasets. In the matched Qwen3-VL-8B-Instruct comparison, RA-GRPO reduced mean calls by 12.39% and had a 0.15 percentage-point higher benchmark macro-average accuracy than Vanilla GRPO. The largest reported category-level accuracy gain was on Tool-Harmful samples, alongside fewer calls. Across all five CAT categories, category macro-average accuracy rose from 59.64% to 62.99%.

However, the main RL training set excludes Tool-Harmful and Ambiguous samples, so the Tool-Harmful evaluation gain does not demonstrate direct training on Tool-Harmful examples. A useful research operation is to audit tool use on both axes: label whether a sample benefits from tool access, then test whether each observation supports the reasoning that follows it, and report accuracy and call cost by category rather than only in aggregate.

The boundaries matter. VFD is a likelihood-based proxy, not a causal test of whether a tool call changed the answer. Its result depends on which calls and alternative visual observations are sampled. The main training and evaluation evidence is limited to crop-and-zoom; it does not establish performance for training with multiple tool types. CAT category assignments and proportions are teacher- and protocol-dependent. Finally, an additional CoF-SFT initialization produced a zero-call model despite higher beneficial-category accuracy than CoF-RL; this cautions against assuming that the optimization transfers consistently across initializations.

Read it to learn a two-axis audit for visual agents: separate whether a sample benefits from tool access from whether a particular visual observation supports the subsequent reasoning, then test efficiency costs without treating the dependency proxy as causal.

[abstract; Abstract; Appendix B.1, Table 7; Appendix B.2, Table 8; Section 3.2.1, Equation 3 and accompanying text; Appendix C.3; Appendix A.2, Table 5 and accompanying text; Section 5, Conclusion; Table 1; Section 4.3, category-wise results; Table 2; Section 5, Limitations and Future Work; Section 5, Limitations and Future Work; Appendix B.2, Table 8; Appendix E, paragraph following Table 14; Appendix C.2, Training-only filtering](https://arxiv.org/abs/2611.27070v1)

## DISCO Uses Coarsened Evidence Histories for FDR Control with an Adaptive Hypothesis Count

*[Reliable Behavior Discovery via False Discovery Rate Control](https://arxiv.org/abs/2611.27104v1)*

Behavior-discovery agents can generate a changing pool of claims. The paper isolates a concrete mismatch: behavior search can make the hypothesis pool data-dependent, while earlier related eBH approaches do not directly exploit that adaptivity. DISCO’s method change is to combine adaptive hypothesis selection with restricted evidence feedback and a final eBH step based on the realized hypothesis count.

For each candidate, DISCO locks in a statistical test before querying, collects fresh query batches, converts resulting valid p-values into cumulative e-processes, and updates them as evidence arrives. In the finite-bin version, the selector can see only a coarsened e-process bin for model outputs, not the full outputs or exact evidence values. DISCO freezes a hypothesis after it crosses `e_max` or reaches `n_max` updates. At budget exhaustion, it applies eBH using `K_obs`, the number actually tested. This is the central statistical operation: constrain feedback rather than forbid adaptive pool growth.

In the synthetic contextual-bandit evaluation, the authors report that DISCO’s pre-hoc and post-hoc variants and BUW-eBH remained below the target FDR levels tested. Across the paper’s five empirical large-generative-model tasks, at nominal FDR level 0.1, DISCO yielded more verified discoveries on average than conservative BUW-eBH: 7.11 versus 4.39 on text tasks and 6.92 versus 4.11 on image tasks. The reported empirical discoveries are verification proxies rather than a ground-truth catalogue: the procedure typically tests each discovered behavior with 100 fresh queries.

The guarantees are conditional. They assume valid p-values, a known query-invariant null p-value distribution, and memoryless sampling, so they are not automatic safeguards for arbitrary adaptive testing or stateful targets. The empirical verification uses the same discovery agent and target model, with an explicit assumption that discovery- and verification-time noise is roughly invariant; transfer beyond the prompt-generation setup remains unresolved. The authors also report that some baseline eBH wrappers exceeded the nominal FDR on some tasks, possibly because of validity issues. Their infinite-bin variant exposes richer feedback but can produce a weak post-hoc certificate when an active e-process approaches the exit threshold.

For a new model audit, the transferable operation is to specify the selector’s observable evidence, stopping rules, test validity, and verification distribution before interpreting discovered behaviors. A useful replication question is whether changing the coarsening scheme improves discovery yield without weakening the resulting certificate under the target model’s actual prompt distribution.

Read it to learn how to redesign an adaptive model audit when the data determine how many behavior hypotheses are tested: restrict selector-visible evidence, freeze hypotheses, and check whether the statistical assumptions survive verification.

[abstract; Section 4.1, Assumption 2; Algorithm 2; Section 6.1; Appendix A, Tables 1 and 2](https://arxiv.org/abs/2611.27104v1)

## NoeVera Builds a Scoped Evidence-to-Experiment Loop for LLM-Serving Research

*[NoeVera: Can Knowledge Guide Experiments and Experiments Refine Knowledge?](https://arxiv.org/abs/2611.29255v1)*

The paper starts from a concrete limitation in research agents: one-shot retrieval can provide context for a query, but it does not by itself maintain a persistent, provenance-preserving account of what evidence supports a decision, where that evidence applies, or what experiment is still needed. NoeVera changes the unit of reuse to a knowledge base with three planes—source evidence, reusable synthesis, and agent memory. Decision-aware retrieval assembles compact evidence packs; role-specific agents reason over them; Vidur or GAUSS is invoked when quantitative support is needed; and each finding is written back as a scoped evidence record.

The transferable design operation is to make applicability part of the record rather than an after-the-fact warning: store the workload, hardware, configuration, tool, observations, provenance, and scope, then expose partial matches as caveated context during later retrieval. This is an editorial recommendation based on the workflow, not a separately measured result.

The strongest quantitative evidence is mixed. In a diagnostic configuration-search experiment across four serving scenarios, NoeVera reached within 5% of the Vidur-defined optimum in a median of 6 calls; BO required 9, a knowledge-free agent 15, and the GAUSS-backed variant 7. However, only NoeVera variants could consult the offline Vidur grid, so this comparison combines accumulated prior evidence with search policy; the paper identifies matched-prior evaluation as future work.

The reuse result is more directly aligned with the proposed representation. With fresh Vidur calls disabled, evidence records over-generalized on 8% of mismatched follow-up traps, versus 28% for Mem0 and 33% for plain chunks. The confirmatory comparison nevertheless rests on only eight independent parent investigations, and the representation experiment does not isolate provenance or applicability fields from every other retrieval and formatting difference.

On the held-out 48-task split of a 72-task benchmark, NoeVera scored 0.80 versus 0.62 for an equally equipped agent and 0.59 for single-call retrieval; prompt matching reduced the gap, but a statistically significant evidence-evolution advantage remained. The practical boundary is cost and scope: NoeVera+V used 78k tokens and cost $0.35 per query, with favorable amortization reported only when the knowledge base is reused across many queries. The authors also caution that the benchmark is a bounded LLM-systems sample, performance remains backbone-sensitive, and provenance is not correctness. Read this paper to design matched-prior experiments and applicability-trap tests for any persistent research agent.

Prioritize this paper if you are building a research agent that must decide when to run experiments and reuse findings later: its useful lesson is to evaluate evidence lifecycle, applicability failures, and revision—not only first-pass answer quality—while keeping the unequal search prior and small confirmatory samples visible.

[abstract; §4.1, Results; Table 1(a); §4.1, prior-knowledge comparison; §4.3, Results; Table 3; Appendix D; §4.4, Table 4 and accompanying results; §4.5, Table 5; §4.7, cost and robustness; §6, limitations; §6, limitations; Appendix D](https://arxiv.org/abs/2611.29255v1)

## Reward Error Sensitivity diagnoses which Text-to-SQL RL errors a reward can distinguish

*[Reward Blindness: A Theoretical Framework for Diagnosing Reinforcement Learning Reward Limitations in Text-to-SQL](https://arxiv.org/abs/2611.29930v1)*

Execution accuracy is a useful endpoint, but it is a single number: it counts correct queries without showing which semantic error types survive training. That is the concrete limitation this paper targets.

Earlier Text-to-SQL RL studies already explore both sides of this design space: Arctic-Text2SQL-R1 uses a sparse reward prioritizing exact execution-result agreement with a smaller syntax-validity bonus, while Reasoning-SQL combines execution with judge, syntax, schema-item, bigram, and format signals. The methodological change here is to make reward distinguishability error-specific rather than compare only aggregate scores.

Reward Error Sensitivity (RES) is defined as the absolute difference between expected reward for queries containing an error and queries without it. High RES means the reward separates those cases; zero RES means it cannot distinguish them in conditional mean reward. The paper applies this measure to fourteen published SQLENS signals across four systems on BIRD-dev. Because benchmark errors lack ground-truth labels, the real-data sensitivities are estimates that depend on detector precision. It then uses controlled GRPO simulations with known predicate and join errors to compare execution-only and signal-grounded rewards.

The theorem should be read narrowly: under its stated baseline condition, zero RES removes the difference in mean advantage between error-present and error-absent queries; by itself, it is not a general proof that error frequency cannot change systematically. The empirical profile is still useful. Predicate signals fire on 3.5–26.5% of queries and abnormal-result signals on 2.6–20.2%, while structurally deep errors such as suboptimal joins persist at 5–12%. The authors estimate execution-only reward sensitivity as especially low for structural errors (0.08) and evidence errors (0.28), but these are detector-based estimates.

The decisive intervention is conditional rather than full-scale: in a factorized GRPO simulation where join errors are entirely execution-silent, execution-only reward leaves their rate at 0.20 after 2,000 steps, whereas signal-grounded reward reduces them. With noisy auxiliary detectors, the negative advantage gap against silent-join errors remains, though smaller. Database-only signals detect 45.5–59.6% of semantic errors at about 30 ms per query without LLM calls.

A practical research operation follows: before an expensive RL run, estimate RES separately for each candidate signal on a validated error set, record detector precision and coverage, and then run an end-to-end ablation that preserves execution reward as the anchor. The paper does not train an LLM policy end-to-end with the proposed reward, so the simulation result is a diagnostic hypothesis to test, not a demonstrated full-scale training improvement.

Read it to replace aggregate reward comparisons with an error-by-error audit, while keeping detector dependence and the absence of end-to-end LLM training explicit.

[abstract; Section III-B, Definition 2; Section III-C, Theorem 1; Section IV-B, Finding 1; Table III; Section IV-E; Table IV; Section V-B, Training Dynamics; Section V-A, Advantage Analysis; Table VI; Section IV-D; Section VI-C, Table VII; Section VIII, Scope of This Study](https://arxiv.org/abs/2611.29930v1) · [Section 3, Reward Model Design and Equation 2](https://arxiv.org/abs/2505.20315v2) · [§3.2, reward design; §4.1, training settings](https://arxiv.org/abs/2503.23157v2)
