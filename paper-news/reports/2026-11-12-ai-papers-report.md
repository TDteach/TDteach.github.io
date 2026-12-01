# 2026-11-12

## SELD Detects Evidence Loss When Compression Leaves the Answer Unchanged

*[SELD: Detecting Silent Evidence Loss in Context Compression beyond the Answer](https://arxiv.org/abs/2611.12903v1)*

Context compression has a specific blind spot: a reader may keep the same final answer after key evidence is removed. Answer-agreement checks can therefore miss “silent evidence loss”—key evidence removed while the answer stays the same, leaving the answer unsupported and risky for another model that reuses the context.

SELD changes the comparison target. Rather than checking only the answer or its most likely words, it compares a reader model’s preferences among the answers it leaves unsaid before and after compression. The detector needs no training or labels; its premise is that evidence loss shifts those preferences even when the chosen answer does not.

To separate evidence loss from text removal in evaluation, the authors build SEL-Pairs, pairing an evidence-removing edit with an exactly equal-token-length control edit that removes non-supporting text. In Test 1, using supporting- versus non-supporting-sentence deletions on 2,414 HotpotQA and 2WikiMultihopQA training questions, 66–72% of qualifying questions had at least one matched pair with unchanged answers. Among unchanged-answer pairs in that test, SELD ranked the evidence deletion above its equal-length control in 82.7% of cases, compared with 70.3% for JS divergence and 53.9% for the original-answer likelihood drop.

In Test 2, the real-compressor check used swaps within LLMLingua-2 outputs at 50% compression: SELD ranked the evidence edit above its matched control in 83.2% of cases, versus 74.4% for JS divergence and 70.0% for the LUMINA-ECU adaptation. That estimate averaged four readers and covered 3,702 qualifying question–reader pairs out of 9,656 slots, so it does not describe all compressor outputs.

For a researcher, the reusable operation is to condition on unchanged answers, construct equal-length evidence/control edits, and test whether SELD ranks the evidence edit higher. This makes the evaluation target evidence loss rather than deletion volume, while preserving a paired control for generic text removal.

Keep the interpretation narrow. Supporting-sentence annotations indicate evidence, not strict necessity, so a SELD alert does not establish that the remaining context cannot support an answer. Natural compressor outputs without the paired, equal-length control are not shown to be reliably rankable by retained evidence, and the graded-label analysis found no score that resolved this confounding. The evaluated scope is English multi-hop QA with open reader models from 1.5B to 14B parameters; transfer to other tasks, languages, or model settings is not established. Agreement with the original context is not a factual-completeness or safety guarantee.

Read this if you are testing prompt compression: it provides a concrete equal-length control experiment for checking whether unchanged answers still rest on changed evidence, while showing where that control does not extend to natural compressor outputs.

[abstract; §5.1, Prevalence of Silent Evidence Loss; §5.2, Detecting Evidence Loss behind Unchanged Answers; Appendix A, Table S3; §5.3, Generalization to Real Compressors; Table 1; Appendix B, Table S4; Limitations; Limitations; Appendix B, Coverage; Appendix M, § Graded labels across outputs; Ethical Considerations](https://arxiv.org/abs/2611.12903v1)

## EarthRecord shows that multimodal agents compute land change more reliably than they map it from raw imagery

*[EarthRecord: From Pixels to Land Change with Multimodal Agents over Four Decades of Satellite Imagery](https://arxiv.org/abs/2611.12934v1)*

### The missing test
The paper identifies a concrete limitation in existing Earth-observation benchmarks: they pose questions on curated images or give agents preprocessed inputs, leaving out the raw multi-sensor archives where analysis begins. EarthRecord instead evaluates agents on unscaled single-band rasters from Landsat, MODIS, VIIRS, and Sentinel-2, spanning 1984–2026 across 56 sites. Cloud masking, data selection, scaling, mapping, and cross-sensor harmonization are left to the agent.

The benchmark poses 238 questions across ten land-change analysis tasks. Its design separates computations from variables already present in the record, recognition questions that require interpreting what is on the ground, and insufficient-evidence cases. Answers are scored with pass3: a conclusion counts as correct only when it is correct in all three runs, against withheld references drawn from global products, agreement among methods, or visual interpretation.

Two controls make the evaluation more diagnostic. The closed-book condition removes the record, testing whether an answer survives on prior knowledge alone. Instrument pairs alter one satellite’s data while the reference and underlying ground condition remain unchanged, testing whether an answer follows a sensor artifact.

The headline result is an uneven capability profile. Four leading evaluated agents reached 81.0–85.4% pass3 accuracy overall, but that aggregate hides a large task difference: the six leading models answered 92.0% of questions computed directly from record variables, versus 61.1% of questions requiring mapping from imagery. Supplying the record improved every model’s computable-question score over its closed-book score, by 4.6–60.8 points. Yet at famous sites, the closed-book condition scored 55.9 compared with 50.0 with the record, showing that record access does not uniformly beat geographic prior knowledge.

The sensor control exposes a sharper reliability problem. Among cases correct on the original data in all three passes across 22 instrument pairs, 53.5% became wrong after the alteration; the paper reports that 91% of changed answers moved in the alteration’s direction.

Interpret these results within the benchmark’s boundaries: it uses 48 core areas and 8 administrative regions, and 46 of the 238 questions were carried over from protocol development. The instrument pairs test clear-cut breaks, not subtle or gradual sensor drift, and the workflow runs in an offline, CPU-only sandbox with rendered-image inspection.

**Research operation:** for a scientific-agent evaluation, pair ordinary accuracy with a closed-book comparison and a paired measurement intervention that holds the phenomenon fixed. Stratify results by computation versus imagery mapping, then inspect whether correct answers remain stable when the measurement source changes.

Read this benchmark paper to borrow its paired-control design: closed-book access tests whether an agent uses the record, while an unchanged-ground sensor alteration tests whether its answer tracks the phenomenon or the measurement artifact.

[Abstract; Sections 1–4.2; Section 6](https://arxiv.org/abs/2611.12934v1)

## Ask2Decide Measures Whether LLM Planners Ask for Facts That Change Their Plans

*[From Questions to Decisions: Benchmarking How LLM Agents Acquire Decision-Relevant Information from Human Beings](https://arxiv.org/abs/2611.13015v1)*

Existing benchmarks typically provide fully specified problems or rely on uncalibrated LLM-simulated users, so they do not directly test whether an agent asks for information that matters to its decision. OR-Clarify already evaluates pre-formulation clarification with hidden requirement slots; Ask2Decide instead attaches a decision consequence to each hidden fact. Conversational optimization work has also evaluated multi-turn preference elicitation and iterative solution refinement with role-played decision agents, which is a different target from hidden operational facts and first-plan feasibility.

Ask2Decide contains 43 planning tasks. An operator holds facts absent from the request and records. Optimization solvers determine which facts change the optimal plan, while similarly worded facts whose optimal plan is unchanged serve as zero-regret controls. Plans are scored against the true task; first-plan performance is kept separate from later recovery because plan rejection itself supplies feedback.

To model operator behavior, the authors collect 79 interaction sessions from 19 participants. The human study covers 22 tasks and excludes two hard tasks. After an incorrect plan, 43% of human replies reject or hint without stating the correcting fact, versus 7% for DefaultOp. In replay validation, CalOp’s average distance from measured human reply patterns is 0.213 versus 0.395 for DefaultOp, about half, but this does not establish equivalence to people or generalization to new populations.

With CalOp, four frontier LLMs produce infeasible initial plans on 58–98% of tasks when information is missing, compared with 5–28% when all facts are supplied upfront. For the three models that ask regularly, relevant-fact recall exceeds the twin rate by only 5–12 percentage points. On the larger frontier-A split, that measured preference disappears: all three models are told twins at least as often as relevant items.

The transferable operation is to label each hidden fact by whether it can change the plan, pair it with a same-form zero-regret twin, score the first plan under the true conditions, and report later recovery separately. Interpret the result as benchmark-scoped: the four-model main evaluation uses one reported seed and a fixed solver budget, some validation measures use a fixed model judge rather than human ground truth, and the bootstrap uncertainty does not capture participant-population uncertainty.

Read it to learn how to turn missing-information handling into a solver-labeled, true-condition benchmark rather than another fully specified planning test.

[abstract; Abstract; Section 2.2; Section 4, “How people answer”; Table 4; Section 4, “Validation”; Table 4; Section 5.2; Table 5; Section 5.3; Table 7; Section 5.3, paragraph 3; Table 7; Section 2.3, paragraph 2; Appendix C, paragraph 1; Section 5.1, Protocol; Appendix E, paragraph 1; Appendix E, paragraph 3](https://arxiv.org/abs/2611.13015v1) · [§4.1, Benchmark Construction Framework](https://arxiv.org/abs/2609.05258v1) · [§4, paragraph 2](https://arxiv.org/abs/2604.02666v1)

## A Single LLM Failure-Mode Rate Changes with Taxonomy Measurement Choices

*[Agreeing on the Answer but Not the Reason: Measurement Limits of LLM Reasoning Failure Taxonomies](https://arxiv.org/abs/2611.13140v1)*

Failure-mode percentages can look like properties of a model even when they partly reflect how a taxonomy turns trace evidence into one label. This paper tests that measurement problem for one category—Compositional Collapse, defined as noticing a required sub-part and then dropping or misapplying it—on a public multilingual math benchmark.

Scope matters: its evidence is limited to one self-defined category, grade-school math word problems, one inspector setup, and a modest human sample; transfer to other taxonomies or domains remains untested.

Across 2,316 graded records from twelve models and eleven languages, the authors define Compositional Collapse as noticing a required sub-part and then dropping or misapplying it. An inspector independently records evidence for categories, and an ordered decision rule converts overlapping evidence into one label; the authors test all six effective orderings. The evaluation adds native-speaker review of 179 transcripts, a second human rating on 142 items, a rerun of the same inspector with human instructions, and an audit of translations.

First, 50.1% of failures carry evidence for more than one category. As test order changes, Collapse’s share spans 26.4% to 76.4%, so the initial plurality is not order-invariant. Native speakers agreed with the inspector on answer correctness (κ = 0.932) but poorly on Collapse (κ = 0.093). Two human rounds agreed at κ = 0.659 on determinate cases, while each agreed with the inspector at κ ≤ 0.094. Keeping the inspector model fixed but replacing the original instructions with human instructions raised agreement with Human 2 from κ = 0.147 to κ = 0.636, supporting the authors’ diagnosis that the gap is largely instrument/prompt-related rather than an immutable property of that judge model. Auditing a directional disagreement found that Bengali and Chinese translations deleted a load-bearing attribute, making the translated question incompatible with its reference answer and able to look like a model reasoning failure.

These findings do not establish that other failure taxonomies are unreliable: the authors call that generalization a hypothesis, and the study covers one category and one inspector instrument. Nor does low item-level agreement show that aggregate model rankings are unstable; this study does not test ranking changes under independent raters. Human validation is a modest, inspector-stratified sample rather than the full benchmark, and the pooled human agreement does not provide per-language estimates.

For a new taxonomy, the transferable research operation is to preserve label co-occurrence, permute the tie-break order, validate on a shared independent sample, and audit systematic disagreements before comparing model-level rates. A further question worth testing is whether those rates and rankings survive independent raters.

It gives a concrete audit sequence for checking whether an LLM-judged failure rate survives label overlap, rater changes, and benchmark inspection.

[abstract; Section IV-B; Table II, Section IV-C; Table III and Section IV-C; Section IV-C; Table IV; Section IV-D; Section V, Discussion; Section VI, Limitations](https://arxiv.org/abs/2611.13140v1)

## Matched-compute accounting overturns dense-reward gains in the tested GRPO setting

*[Are Dense Rewards Worth Their Tokens in GRPO?](https://arxiv.org/abs/2611.13560v1)*

Per-update comparisons can make dense-reward interventions look better than they do under a fixed resource budget. GRPO gives every solution token the same credit, while a Monte-Carlo process reward samples continuations to assign credit to intermediate steps. A comparison at one update—or a gradient test on one batch—does not charge the continuation cost; in this setting, those continuations account for 91% of generated tokens.

The paper’s method change is a matched-compute protocol: interventions receive the same budget of generated tokens and training GPU-hours, rather than merely the same number of updates. The token budget counts every training-generated token, including reward-estimation continuations and groups discarded by dynamic sampling; training time is tracked by stage. The preregistered studies use paired comparisons, held-out accuracy, and controls for side effects.

Across 1,668 runs on six models, matching compute reverses the apparent ranking. On Qwen2.5-1.5B, the Monte-Carlo reward leads standard GRPO per update but ends 14.3 percentage points lower at equal tokens and 7.8 points lower at equal training time. The equal-time evidence is not uniform: the reported estimates vary with completion limit and hardware. None of four tested dense-reward variants beats GRPO even with as much training time. A per-token gradient test orders the rewards as training does, but overestimates each by one to two points—the scale of the gains it is meant to detect.

The positive result is different for prompt selection. Training on prompts whose predicted success is nearest 1/2 improves matched-compute accuracy by 1.7 points on Qwen3-0.6B and 0.8 on Qwen2.5-1.5B; the gains replicate on fresh seeds and unseen problems. The authors’ explanation is narrower than a general recipe: the below-one-half difficulty rule was formed post hoc and predicted where the filter helped in five of six preregistered tests, but a predicted gain on Llama-3.2-1B did not appear. In the tested comparisons, standard GRPO with twice the initial learning rate comes within half a point of the prompt-selection gains, although the close comparisons use different schedules across models. Learning rates were not exhaustively tuned across methods and models.

For practice, use matched token and time budgets as a gate: charge every auxiliary rollout, predeclare the accounting, and compare against retuned outcome-only baselines. The paper’s evidence is concentrated on small models and numeric-answer MATH problems with 200-problem evaluation sets. Prompt-selection gains did not replicate in the tested Llama settings. GPU-hour rankings can change with hardware. Its tested reuse and VinePPO-style variants are adaptations to this trainer and recipe, not direct reproductions of the published methods.

Read this before implementing a dense reward or prompt curriculum: it shows how continuation-token costs, hardware, learning-rate controls, and early head-start effects can change the conclusion of an apparently favorable GRPO experiment.

[abstract; §2.3, Two budgets; abstract; §2.3, Two budgets; Abstract; §3.2; Table 3, dense rewards rows; Appendix F, Table 15; abstract; Abstract; §3.2; Table 3, dense rewards rows; Appendix F, Table 15; §4.2, Preregistered tests confirm the account; Table 1; abstract; Abstract; §4.3; Appendix C.6; Appendix B.1, Scope; Appendix B.1, Where prompt selection helps; §4.2; Appendix B.1, Learning rate; Appendix B.1, Hardware and accounting; Appendix F, Adaptations, not reproductions](https://arxiv.org/abs/2611.13560v1)

Prepared retrospectively from the 2026-11-12 candidate papers; verified on 2026-12-01.
