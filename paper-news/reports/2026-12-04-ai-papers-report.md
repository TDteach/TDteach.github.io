# 2026-12-04

## An anti-guessing filter reduces—but does not eliminate—the answer–solution gap in olympiad evaluation

*[Answer-Only Accuracy Measures the Wrong Construct: An Anti-Guessing Verification-Gap Protocol for Trustworthy Olympiad-Math Evaluation](https://arxiv.org/abs/2612.02543v1)*

Answer-only accuracy can record a correct final answer even when no valid derivation was produced. Earlier supplied work already separated proof quality from answer correctness and, in an exploratory test, found that two LLM graders substantially over-scored solutions relative to human grades, sometimes by nearly a factor of 20. This paper’s methodological change is to turn that mismatch into a benchmark-construction target: its per-problem verification gap is answer-only accuracy minus solution-correctness accuracy. The strict solution label requires a correct final answer and a mean of three judge scores above 6.5/7.

Starting from 4,000 NuminaMath-1.5 olympiad candidates, the pipeline screens for five shortcut types, tests three weak models with eight direct-answer samples each, removes geometry problems, and grades the survivors with a static rubric and three-judge ensemble. Any correct weak-model canary removes the problem; this is an operational proxy for direct-answer solvability, not evidence about how a particular target model reasoned. The released Numina-HARD-guess set contains 881 problems. After grading, a negative-gap residual guard removes cases where rubric-only scores exceed answer rates; the target models are excluded from upstream filters but enter this final step.

On eight comparable-tier evaluation models, the benchmark produced a 21.4% relative gap, with a bootstrap 95% confidence interval of 18.2%–24.6%, versus 41.74% on the AIME 1983–2024 baseline. The two disjoint construction runs produced 20.8% and 21.0%, including a second run with three times as many candidates. In an AIME control, answer-only accuracy fell from 42.0% to 30.3% between the removed easy-to-guess pool and retained HARD pool, while graded-solution accuracy stayed nearly flat at 23.1% and 24.1%; the authors interpret this pattern as evidence that the filter targets answer-only success rather than only selecting harder problems. An unchanged application to a 674-problem, text-only OlympiadBench subset also separated the easy-to-guess pool from the retained pool, although its gaps were 29.2% and 11.8%.

The result remains selection-dependent: the final guard uses outputs from the evaluated models. High canary recall is an assumption, not a directly established property, and the headline covers eight comparable-tier models rather than frontier reasoning-trained systems. Releasing canaries and rubrics improves inspection and reuse but can also enable optimization to pass the filter; the paper lists refreshes and private holdouts as future mitigation. For your own evaluation, adopt the same measurement discipline: define the target construct first, test whether the item pool admits shortcut solutions, grade the derivation separately, and report both guarded and guard-free results.

Read it for a concrete benchmark-design recipe that separates answer matching from verified derivation and exposes how item filtering can affect the reported score.

[abstract; Section 3, Solution grading and the verification gap; Section 3, Weak-canary multi-sample; Section 3, Negative-gap residual guard; Section 4.2, Key findings; Appendix I, Table 8; Section 4.4, AIME control; Section 4.7; Table 4; Appendix H, Assumptions; Section 6, Limitations](https://arxiv.org/abs/2612.02543v1) · [Section 3.3, Automated Grading; Table 2](https://arxiv.org/abs/2503.21934v5)

## Auditing VideoQA Samples Changes the Top Model on Four of Six Benchmarks

*[Auditing VideoQA Benchmarks](https://arxiv.org/abs/2612.02628v1)*

The paper targets a concrete validity failure in VideoQA evaluation: a sample may carry an incorrect answer label, allow multiple correct answers, have no correct answer, or be solvable without video understanding. It operationalizes these cases as four checks derived from Grice’s maxims: Quality, Manner, Relation, and Quantity. Each sample receives two independent annotations, followed by reviewer adjudication and a final review. For the six main benchmarks, the audit sampled 500 items per benchmark; LongVideoBench was audited separately on 500 validation-split questions.

The authors also post-train VidCheck on audited annotations to detect problematic samples. Fine-tuning on verified labels makes the five included checks substantially more detectable than with the untuned backbone, with AUROC ranging from 0.774 to 0.912. A leave-one-benchmark-out test reports a moderate mean AUROC drop on an unseen benchmark, from 78.2 to 74.4, while the untuned backbone averages 48.3 on the same supported cells.

The evaluation consequence is sharper than a defect-rate report. In the sampled data, 20.2%–53.4% of samples in the six main benchmarks and 36.6% in the separate LongVideoBench sample fail at least one check. Removing flagged samples changes which model ranks first on four of the six re-evaluated benchmarks. The comparison uses the same model predictions scored on the audited samples and on clean subsets, and removing flagged samples widens the highest-to-lowest accuracy gap beyond what matched-size random removal produces in the reported resampling test.

The boundaries matter. These percentages come from sample audits, not full-benchmark censuses. LongVideoBench’s audit is reported separately and is not part of the paper’s model re-evaluation comparison. At natural benchmark prevalence, rare violations still produce mostly false-positive automated flags, so the paper recommends ranking samples for human review rather than treating VidCheck as a final decision-maker. The study is scoped to isolated multiple-choice items and a limited pool of trained annotators, and VidCheck does not yet cover audio-only violations.

A useful research operation is therefore to audit a benchmark before making a model-comparison claim, rescore fixed predictions on the clean subset, and compare the change against matched-size random removals. The question to carry forward is whether a screening model improves review efficiency without silently turning uncertain item labels into new evaluation labels.

Read it to learn how to test whether benchmark cleaning changes a model comparison, while keeping automated screening in a human-review workflow when violations are rare.

[abstract; §5.2 Changes in model rankings and accuracy; §6.3 Finetuning makes the task learnable; Appendix B.2, Precision at natural prevalence; §7 Conclusion; Abstract; Appendix A.1 Table S1; Appendix A.2 Table S2](https://arxiv.org/abs/2612.02628v1)

## EvidenceTree Enforces Confirmatory Sequencing at the Agent Tool Boundary

*[EvidenceTree: An Auditable Confirmation Harness for Adaptive Scientific Agents](https://arxiv.org/abs/2612.02770v1)*

Adaptive scientific agents create a concrete confirmation problem: they choose experiments and revise hypotheses, so it can be difficult to tell whether a claim was tested on evidence that influenced its formulation. E-process guarantees require each test and error level to be fixed before its outcome is revealed, an order ordinary agent workflows do not enforce.

EvidenceTree changes the workflow at the tool boundary. The LLM may explore freely, but a typed claim is registered before a host-side provider releases held-out outcomes. In the described lifecycle, **Prepare** compiles and reserves an outcome-free provider plan, **Activate** assigns the claim index and error level, and **Collect** is the only operation that opens the resource. A deterministic schema-checked compiler lowers compatible claim and provider records into versioned verification and e-process representations, rejecting incompatible plans before release.

The ledger then binds the plan to a resource and error level, retains every result, and replays its history exactly. Across replications, the composition argument multiplies e-values rather than resetting after an inconclusive run, followed by online error allocation across claims. This validity remains conditional on the provider satisfying the registered conditional-mean null for each outcome; the harness records that obligation but cannot establish it.

The clearest evidence is an all-null adaptive-search audit with 5,000 seeds, eight-way branching, matched claim indices and levels, fresh streams, and a fixed episode budget. Restarting after inconclusive attempts produced false support in 53.98% of runs at the budget limit, whereas retaining every terminal factor produced a reported rate of 2.28%. These are audit rates under the specified simulation, not general guarantees. In one live hyperparameter-search audit using fresh training-run pairs, EvidenceTree produced no observed false supports in 150 episodes, compared with 27.3% for a repeatedly peeked z-test arm; the certified search progressed more slowly and ended at lower accuracy, 89.9% versus 93.3%. The zero observed events do not establish a zero population rate.

The transferable research operation is to split adaptive work into exploration and confirmation: freeze the claim, test, and error allocation before outcome release; make every released result append-only across retries; and require replayable records. Do not treat this as a substitute for data governance or scientific judgment: the method does not protect against unrestricted reuse of the same data or leakage outside the provider interface, and its live audit used small networks on Iris with a deliberately simple explorer.

Read this if you are building an adaptive experiment agent and need a concrete way to turn preregistration, retry handling, and statistical replay into enforceable tool behavior rather than model instructions.

[abstract; §2, paragraph 3 (S2.p3); §2, paragraph 2 (S2.p2); §3, paragraph 5 and Proposition 1 (S3.p5; Thmproposition1); Table 1 and Appendix D.1 (S4.T1; A4.SS1.p2); §4.3 and Table 2 (S4.SS3.p1; S4.T2; Appendix E Table 4, A5.T4); §3, paragraph 4 (S3.p4); §5, paragraph 2 (S5.p2); §5, paragraph 3 (S5.p3); Appendix E, Scope (A5.SS1.SSS0.Px1.p1)](https://arxiv.org/abs/2612.02770v1)

## MISO Uses Per-Observation Planning to Share Internal-State Monitors in CUDA-Graph Serving

*[Multi-Signal Internal-State Online Quality Monitoring for LLM Serving](https://arxiv.org/abs/2612.03021v1)*

Continuous-batched LLM serving creates a specific observability bottleneck: host hooks give up CUDA-graph replay, in-graph probe kernels slow every decoding step, and fixed data-collection layers copy activations whether or not a monitor needs them.

MISO’s method changes the integration unit: one request’s activation at one layer and step becomes the observation, rather than the probe. It compiles active monitors into a per-step capture plan, captures each planned observation once inside an unchanged CUDA graph, and shares it among monitors outside the graph. This separates activation capture from probe execution, allowing overlapping monitors to consume the same exported observation.

The reported measurements test whether that abstraction reduces several distinct costs. For the paper’s default five-monitor workload, MISO added at most 0.4% median and 0.6% p99 time-per-output-token overhead on the two tested models. In stress workloads with up to 16 active monitors, median TPOT overhead was 1.4–3.8% on Llama-8B and 1.7–2.6% on Qwen-32B; p99 inter-token latency matched vanilla within noise. In an exporter-only Llama-8B test with host scoring disabled and rates of 1–16 requests per second, positional capture exported 11.5 kB per generated token, 67 times less than static capture. In a replay experiment with 32 co-located linear probes, shared input delivery and merged compatible heads reduced host CPU time by 7.6×, to 395 μs. Under a tested host-compute burst, selective dropping preserved 98.4% on-time delivery for protected monitors.

The tested AutoGen guard also reduced hijacking propagation from 52% to 8%. That result is a benchmark-specific case study with calibrated thresholds, not a general guarantee about monitor effectiveness.

**Transferable research operation.** Before implementing a monitor bank, define an observation contract for each monitor: layer, token position, state requirements, consumer, and delivery priority. Measure decoding overhead, exported bytes per generated token, host scoring time, and protected-monitor delivery separately as monitor demands overlap. Treat detection quality as a separate experiment, with trained and calibrated probes rather than cost-only stand-ins.

The system evaluation is an implementation on a specific vLLM/PyTorch stack and one-H100 testbed, so portability to other engines and accelerators remains open. Some of the 16-monitor bank—specifically the Qwen-32B, MIND, and ACT-ViT probes—was untrained and used only to measure cost; those runs do not establish probe quality.

Read this to learn how to turn heterogeneous per-request activation monitoring into a serving-level observation plan, and how to separate capture, transfer, host scoring, and overload costs when evaluating the design.

[abstract; §1, S1.p5; §5.2, S5.SS2.p2; §5.3, S5.SS3.p3; §5.4, S5.SS4.p2; §5.5, S5.SS5.p2; §5.6, S5.SS6.p1; Appendix C, A3.p1; §5.1, S5.SS1.p1; §5.1, S5.SS1.p2](https://arxiv.org/abs/2612.03021v1)

## DoctorGym Audits the Evidence-to-Order Chain in Clinical Agents

*[DoctorGym: Beyond Complete-Chart Shortcuts---Benchmarking Clinical Agents from Autonomous Diagnostic Inquiry to Verified Order Execution](https://arxiv.org/abs/2612.03266v1)*

Complete-chart benchmarks can make diagnostic work look easier by supplying pre-assembled charts that implicitly reveal which variables matter. They can therefore assess evidence interpretation without testing whether an agent knows what to acquire first.

DoctorGym changes the evaluation unit from a chart answer to a sequence of externally checkable transitions. Its frozen suite contains 10 tracks and 19,297 instances, with 4,888 source-distinct patient keys, and exposes MCP tools, a semantic DOM, and native OpenEMR 8.5.0. The benchmark separately audits evidence acquisition, source-grounded documentation, decision commitment, and persisted order-ledger state. In the disclosed replay, closure requires a retrieved report before commitment, a signed reading with its source, a matching submitted decision, and clean termination. This makes a fluent note or an order-change count insufficient evidence of completed work.

The contribution should be framed narrowly. PhysicianBench already combines post-execution EHR-state checks with hybrid and rubric-based graders, while MedUIGym already pairs GUI and native-tool interfaces over the same records. DoctorGym’s more specific operational emphasis is controlling evidence availability and checking whether a later order mutation followed retrieval of the new result, rather than claiming that EHR verification or multi-interface evaluation is new.

The matched results expose why that distinction matters. Six frontier models graded supplied baseline and repeat potassium values at 227–228/228 on a 228-patient cohort, but autonomous workup completion ranged from 107/228 to 203/228. In a 16-patient standing-order replay, two 27B checkpoints each changed 8/16 orders; only 1/8 versus 4/8 mutations followed retrieval of the new report, and unretrieved runs could cite stale values. Post-training also decoupled metrics: SFT raised Qwen3.5-4B autonomous completion from 153 to 162/228 while lowering complete-chart grading from 162 to 154/228, with only 1 of 23 newly completed cases improving on both.

The boundaries are important. The controlled order-execution findings focus on 48 rigorously filtered potassium-replacement encounters; the reported intervals do not establish generalization to other hospitals, drug classes, or multiple training seeds. The replay evaluates grounding, documentation, and transaction execution, not which medically defensible regimen is clinically optimal. A useful research operation is therefore to build matched pre- and post-evidence states, score provenance before the decision, and verify the final ledger independently. DoctorGym’s coordinate-mapping repair—raising report delivery from 0/16 to 16/16 in a post hoc native-GUI intervention—illustrates why such fixes should be treated as diagnostic evidence, not broad reliability estimates.

Read it to borrow its matched-state evaluation pattern: hold the encounter fixed, vary evidence availability, and verify retrieval, provenance, commitment, and persisted state separately.

[abstract](https://arxiv.org/abs/2612.03266v1) · [§3.3, Grader types; Appendix B](https://arxiv.org/abs/2605.02240v1) · [Section 3.3, paragraph “Isolated and Interactive EHR Environment”; Section 3.1](https://arxiv.org/abs/2611.30983v1)

Prepared retrospectively from the 2026-12-04 candidate papers; verified on 2026-12-08.
