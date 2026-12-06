# 2026-12-07

## Proactive Compute Makes Preparation a Separate Agent Scaling Budget

*[Scaling Proactive Compute: When Agents Anticipate the Task](https://arxiv.org/abs/2612.00191v1)*

Agents in the paper’s target setting can see a repository or filesystem before a task, or spend time waiting for tool calls; the paper treats those intervals as a separate compute budget rather than as unmeasured latency. Sleep-time Compute had already moved reasoning onto context available before a query, so this paper’s change is to measure preparation explicitly across offline and online settings rather than present pre-query reasoning as a wholly new objective.

The method uses budget forcing to vary proactive tokens separately from post-task test-time tokens. Offline, a study runs before the task and its resulting state is used by a later solver; online, the agent continues reasoning while a command runs. For contexts larger than one model window, the authors study structured and multi-agent preparation on Harvey LAB’s 112-million-token legal filesystem, including hierarchy-oriented study procedures.

The clearest offline result is a matched-performance trade-off on SWE-QA-Pro: a 16k-token study more than halves test-time reasoning and reduces tool calls tenfold. The benchmark’s composite judge scores completeness, relevance, clarity, and reasoning quality in addition to correctness, so this gain should not be read as a pure factual-accuracy result. In the online experiment, working during tool waits shortened the time to the median-human threshold from 49 to 24 minutes; by the point where half of sessions crossed that threshold, the 16k proactive agent had generated about 1.7 times as many tokens as the reactive agent.

Preparation can also be amortized when tasks share a context. In the reported 120-task Harvey LAB evaluation, a 32k wiki study reduced total cost from $4.23 to $1.66 and broke even after 2.4 tasks, because the study was reused as a cached prompt prefix.

The paper does not provide a learned stopping policy: study budgets were chosen manually. Offline contexts were static, so studies can become stale when the underlying codebase changes. Reliability is also conditional: in an AIME planted-error test, a T=64 solver copied a wrong study answer in 71% of cases, versus 7% at T=16k. Online speed additionally trades against token use, while the Harvey LAB cost result depends on repeated tasks, cached-prefix pricing, and the reported setup.

A useful replication is to sweep study budget P and solver budget T independently, while recording accuracy, solver tokens, tool calls, wall-clock time, and amortized cost. Then inject stale context or planted study errors. The key design question is when marginal proactive tokens stop paying for themselves—and whether the solver can recognize unreliable study memory.

Read it to learn how to measure pre-task and tool-wait computation separately from test-time reasoning, including the cost and reliability checks needed before deploying it.

[abstract; Section 4.2, “Test-time efficiency E rises with increasing proactive compute P”; Section 5.1, “Proactive agents reach the same score sooner”; Appendix C.5, “Amortization: lowering end-to-end costs”; Appendix A, “Knowing when to stop studying”; Appendix A, “Keeping a study up to date”; Appendix F.2, “Does the solver trust the study?”; Appendix H.6, SWE-QA-Pro judge prompt description](https://arxiv.org/abs/2612.00191v1) · [abstract](https://arxiv.org/abs/2504.13171v1)

## BABR routes by full continuation cost and certifies selective deployment constraints

*[Trajectory-Cost Optimization for Multi-Stage LLM Routing with Finite-Sample Deployment Guarantees](https://arxiv.org/abs/2612.02027v1)*

FrugalGPT’s cascade combines a generation-reliability score with an ordered API list and per-stage thresholds; the stated optimization balances expected answer reward against an average-cost budget. The reported cascade experiments use three stages and evaluate three datasets across a set of commercial APIs, with separate randomly selected training and test sets. BABR targets the joint deployment problem of minimizing cumulative model-call plus deferral cost while limiting selective error and requiring a minimum automation rate. The objective is over deterministic path-legal policies on a finite acyclic model graph.

The routing mechanism compares committing, deferring, or invoking each legal successor using immediate costs and estimated downstream value. This makes the decision depend on whether escalation is worth its full expected trajectory cost, not only the current answer’s estimated risk. For certification, the selected policy and its risk/coverage confidence allocation must be frozen before an independent i.i.d. certification sample is opened. BABR’s one-shot certificate controls the probability of returning a policy that violates either selective-risk or minimum-coverage constraint by at most the allocated total failure probability δ; it does not ensure that certification will succeed.

In every evaluable aggregate comparison, BABR has lower paired trajectory cost than the topology-matched baseline, with reported reductions of 7.7–78.6% on co-certified cells. The cost comparisons include only cells where both policies certify, while certification rates use all cells. Certification rates vary by comparator and setting; for example, HotpotQA’s rate is 24.7% for BABR under both topologies. The ablation evidence points to continuation-aware control as the larger efficiency contributor than adaptive price-candidate placement: removing continuation values worsens both paired cost and certification rate relative to full BABR.

Read the guarantee narrowly. The population-cost theorem compares BABR only with a margin-feasible subset of its finite, generated policy class. It does not establish near-optimality among all legal policies. Certification validity assumes an independent certification sample from the deployment distribution; the guarantee does not cover distribution shift after certification. The finite-sample theorem bounds the probability of returning a certified but invalid policy, not the probability of obtaining a certificate. The paper’s cost target is cumulative model-call plus deferral cost, so the result should be read as trajectory-cost evidence rather than an end-to-end operational-cost estimate. A useful replication operation is to rerun candidate selection under shifted certification data and report router, model-call, and deferral costs separately.

Read it to examine how continuation-aware control and an independent certification split change a multi-stage router, while keeping its trajectory-cost and deployment-validity claims conditional.

[abstract; §3.2, Continuation-aware Bellman control, Eqs. (4)–(5); §4, Independent finite-sample certification, Theorem 3 and Eq. (10); §6, Across-grid certified trajectory cost; Table 1 and its caption](https://arxiv.org/abs/2612.02027v1) · [Section 3, Strategy 3: LLM cascade, paragraphs 2–3; Section 4, Setups: LLM APIs, Tasks, Datasets, and FrugalGPT instances, paragraph 1; Tables 1–2](https://arxiv.org/abs/2305.05176v1)

## DUNE Propagates Fact Updates Through Derived Agent Memories

*[DUNE: Keeping Derived Memories Consistent with Changing Facts](https://arxiv.org/abs/2612.03740v1)*

Mem0’s documented update stage retrieves semantically similar stored facts and asks an LLM to choose ADD, UPDATE, DELETE, or NOOP. The supplied prior record does not specify how a conclusion that depends on an updated fact should itself be revised; DUNE treats that downstream dependency as a separate maintenance target rather than claiming that prior memory systems are incapable of it.

The paper turns this limitation into a stateful test. DRM-Bench writes each system’s actual Session 1 answers into its method-specific memory, adds a source update in Session 2, and then evaluates updated source and derived answers; it does not substitute gold answers for the writeback. Its 3,200 two-session scenarios cover semantic, episodic, and procedural/tool memory. The benchmark therefore tests whether a system can recover from its own earlier, potentially stale conclusions rather than only retrieve a changed fact.

DUNE constructs a graph whose nodes are propositions and whose typed edges encode support, contradiction, dependency, and supersession. It separates validity—whether evidence supports a proposition—from currentness—whether it remains applicable after updates. DUNE propagates these values over the graph and ranks retrieved propositions by their validity–currentness product. This is the paper’s concrete method change: update propagation is explicit instead of being limited to local fact consolidation.

On the full benchmark’s macro-average, using Qwen-Flash for answer generation and GLM-5.3 for judging, DUNE reports 52.0 F1, 84.8% SourceUpdate, and 73.6% DerivedUpdate. Its DerivedUpdate score is 12.2 points above the strongest individual baseline’s 61.4%, but its 69.2% Judge score is below A-MEM’s 74.5%; the gain is therefore metric-dependent. Conditional propagation also varies by memory type: LangMem leads on semantic scenarios, while DUNE leads on episodic and tool tracks. In a 200-scenario semantic ablation, removing either the dependency factor or full-graph propagation reduced DerivedUpdate by 9.0 points, although this small study does not establish an interaction between the components.

Read this paper to adopt its evaluation operation: write intermediate answers back, then score source correction and downstream correction separately. For replication, keep the boundary visible: scenarios were generated with an LLM and manually checked, the main comparison uses particular generation and judge models, and a reported 50-scenario cost pilot used substantially more tokens for DUNE than BM25. A useful follow-up is whether the same writeback protocol and dependency representation hold on naturally occurring memories and across different model pairs.

Read it to learn how to test and repair stale conclusions created by an agent itself, not merely whether the agent can retrieve a newly updated fact.

[abstract](https://arxiv.org/abs/2612.03740v1) · [Section 2.1, \[S2.SS1.p3–p4\]; Appendix B, \[alg1\]](https://arxiv.org/abs/2504.19413v1)

## Refusal-Triggered Rephrasing Can Inflate Per-Query Selective-QA Risk

*[Whose Risk Is It? Session-Level Risk Control for Selective Answering When Users Rephrase After a Refusal](https://arxiv.org/abs/2612.03821v1)*

Selective answering can certify that the mass of accepted wrong answers stays below a target for each query. The paper studies a different interaction: after a refusal, a user rewords the question, retries, and keeps the first answer accepted. In the tested ParaRel setup, a maximum-token-probability per-query rule reached 0.20–0.24 accepted-wrong mass after five attempts against a 0.10 target. Refusal therefore changes which intents receive further chances, so query-level control does not automatically compose across attempts.

General risk-control machinery is not the change: Learn then Test already provides candidate-wise valid p-values and family-wise error control, while Conformal Risk Control provides finite-sample marginal expected-risk control for bounded monotone losses. SeRC changes the unit of evaluation to the first accepted answer across a session, including retries and a user’s stopping choice.

The method learns a correctness posterior from per-attempt features rather than relying only on a raw confidence score. It fixes the first-attempt answer rate in advance, evaluates retry-threshold candidates on session losses over a fixed horizon M with a fixed-sequence Learn-then-Test procedure, deploys the loosest certified threshold, and refuses after M. The paper’s stopping-time argument is pathwise: controlling the fixed-horizon loss also controls the first accepted answer for every user stopping time within that horizon.

Across ten open language models and three paraphrase benchmarks, the reported session-risk target held at every attempt count on the intent population and under the rewording process used for calibration. On human-written ParaRel rewordings, SeRC answered 0.019–0.044 more sessions than a certified memoryless-rule envelope using a raw first-attempt score, at matched first-attempt rate. That advantage did not transfer clearly to model-written PopQA and NQ-open paraphrases, where the reported differences ranged from slightly negative to slightly positive.

The guarantee is conditional, not universal: it does not automatically transfer to a changed rewording process, and it is population-level rather than a per-group guarantee. The main ParaRel and PopQA posterior also uses relation information unavailable in deployment; the paper reports a separate relation-free variant. The certified horizon M is therefore part of the deployment contract, not an incidental evaluation setting.

A useful replication operation is to log complete retry trajectories, hold first-attempt answering fixed, and recalibrate whenever the intent population or rewording process changes. Report risk separately by attempt count and stopping horizon; do not infer a session guarantee from first-accepted-answer logs alone.

This paper gives a concrete way to test whether a selective QA guarantee survives refusal-triggered retries: calibrate the loss on the session users actually experience, then audit process shift and the retry horizon separately.

[abstract; Section I, contributions; Section IV-A, The Limitation of Per-Query Certificates; Section VII-B, Main Results; Table III; Section VII-B, Main Results; Table IV; Section III, Assumption 3; Section VII-D, Transfer across paraphrase processes; Section VII-D, Intent population; Section V, Step 1; Section VII-A, Posterior; Section VII-B, Main Results](https://arxiv.org/abs/2612.03821v1) · [Section 2.1, Learn then Test procedure](https://arxiv.org/abs/2110.01052v5) · [abstract](https://arxiv.org/abs/2208.02814v4)

## Conversation snapshots can reproduce crashed-agent runs when tool results are durably redelivered

*[Measuring Session State Recovery for Crashed LLM Agents](https://arxiv.org/abs/2612.00477v1)*

Recovery design has to separate dialogue state from work state. In Crab's reported evaluation, chat-history-only recovery had low task correctness, while Crab, restart-from-scratch, and full checkpointing all reached 100% correctness in the tested settings [2]. The comparison does not settle whether a “history” snapshot that carries durable tool results is enough for a service-backed workload; this paper tests that narrower case.

The study injects agent-process crashes at LLM-call boundaries in TauBench and AppWorld, using a self-hosted deterministic inference configuration, and resumes runs with or without a conversation snapshot [1]. It evaluates 50 tasks per benchmark that pass uninterrupted baselines, at 25%, 50%, and 75% of each baseline’s LLM-call count, with three repetitions per condition [1]. The rich snapshot includes the full message history and tool results, while tool results that reached the platform are persisted and delivered after resume [1].

Under those conditions, rich snapshot recovery matched uninterrupted runs on outcomes, token counts, and sequence of LLM calls at every tested crash depth; active time differed by at most 0.3% [1]. Without history, 78% of TauBench runs and 95% of AppWorld runs passed, while successful recoveries used 22–25% more tokens, 32–38% more LLM calls, and 23–31% more active time [1]. Later crashes were associated with lower pass rates and higher overhead; on TauBench, token overhead rose from 16.7% at 25% depth to 35.0% at 75% [1]. The overhead was largely repeated work: AppWorld consumed roughly the same tokens after a crash even when less baseline work remained [1].

The authors attribute tested TauBench no-snapshot failures principally to lost dialogue information rather than the modified world and report that resetting the world did not materially improve recovery in resettable settings [1]. They argue durable persistence and redelivery can remove a VM snapshot’s correctness advantage for effects whose results reached the platform, while a VM snapshot can preserve local or in-memory work not recorded in tool results [1].

The result is conditional. Both benchmarks keep work state in services reached through tool calls; local-filesystem-heavy workloads were not tested [1]. Crashes during tool execution, platform/host failures, and effects whose results never reach the platform were outside the experiment [1]. Exact-match measurements are specific to one locally served model and configuration with a warm cache; cold-cache recovery was not tested [1]. No-snapshot cost deltas use successful runs and exclude failed attempts [1]. For a new agent, the transferable operation is to record where work state lives and whether tool effects are durably replayable, then inject failures at both call boundaries and inside tools. Only call-boundary crashes are tested here [1]. Treat conversation snapshots as sufficient only after this experiment separates transcript loss from unrecorded local work.

Read it to learn how to separate transcript recovery from work-state recovery and to design a crash experiment that tests durability, workload state location, and failure boundaries explicitly.

[abstract](https://arxiv.org/abs/2612.00477v1) · [§7.2, Recovery Correctness](https://arxiv.org/abs/2604.28138v1)
