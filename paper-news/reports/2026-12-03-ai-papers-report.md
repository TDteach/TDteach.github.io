# 2026-12-03

## WITNESS makes backend execution evidence a commit condition for tool use

*[Show, Don't Tell: Making Execution Evidence a Prerequisite for Tool Use](https://arxiv.org/abs/2612.01175v1)*

Tool safety can fail before an agent receives a result: a natural-language tool description may say that retries deduplicate or that a call only previews, while the description is unverified and the resulting action cannot be undone. A description-only guard cannot distinguish a safe-retry backend from one that double-charges; supplying the true execution outcome as text also fails when harm occurs on the first call.

Progent supplies a useful comparison point: its runtime constrains structured tool names and arguments, and calls matching no rule are blocked by default. It also automatically applies only policy updates whose permitted-call set is contained in the previous set. WITNESS addresses a different failure surface: it represents relevant backend behavior as a set of possible semantic assignments and commits a proposed call only when it satisfies a specified safety predicate under every assignment still consistent with trusted evidence.

The implementation runs supported probes on an isolated replica, or uses certified effect-free reads, then removes semantic assignments inconsistent with the observed outcome. If the surviving uncertainty is too broad, the gate probes further or defers rather than committing. The change is therefore at the commit boundary: evidence is not merely shown to the model; it is enforced before the potentially harmful call is allowed.

The reported results support that mechanism under stated conditions. On four primary AgentDojo properties, WITNESS recorded no harmful episodes in the reported samples: 200 episodes each for banking idempotency and atomicity, and 110 each for read-only and visibility. In the text-versus-enforcement comparison, giving the agent correct probe effects as context still left 100% of tested first-call read-only and visibility harm, whereas commit-time enforcement prevented those harms. In GitLab, WITNESS had no observed harmful commits in 595 gated episodes and raised visibility-task completion from 8.2% undefended to 56.6%. In the Stripe test-mode study, it charged once in all 200 episodes and still completed 93% of lost-first-call tasks when retrying, versus 0% for never retrying.

These outcomes are not unconditional safety guarantees. Soundness depends on a faithful replica and correct evaluation of observed effects, while evidence must remain valid for the audited state, permissions, implementation version, and failure conditions. The paper reports 35.5% harm when a misleadingly scope-matched replica deduplicated but production did not, and 54.4% duplicate episodes in a GitLab race where a late write arrived between re-read and commit. WITNESS covers only modeled predicates; authorization overreach and multi-tool interactions remain outside scope, and the Stripe study uses a fixed task template in test mode.

**Research operation:** for each tool, write the safety predicate, enumerate backend semantics that remain observationally indistinguishable, and test whether the proposed probe actually separates the harmful worlds before commit. Then deliberately violate replica fidelity, evidence scope, and commit atomicity; these are the conditions that determine whether the guarantee survives deployment.

Read this to learn a concrete version-space commit gate and use its replica-divergence and race experiments to design safety evaluations around evidence validity, commit binding, and modeled-property scope.

[abstract; Section 2.1, Commitment Filtering under Semantic Uncertainty; Appendix E, Table 5; Section 4.2, Evidence as Text versus Evidence Enforced; Section 4.6, Other Environments; Section 4.7, A Production Payment API; Section 2.2, Assumption 2.4; Section 2.2, Assumption 2.5; Appendix E, Table 15; Appendix E, Table 23; Section 5, Discussion; Appendix E, Stripe setup](https://arxiv.org/abs/2612.01175v1) · [Section 2.2, Policy-Based Security Enforcement; see also Section 4.2; Section 6, Progent’s Security Guarantee](https://arxiv.org/abs/2504.11703v3)

## EnterpriseSim evaluates agent success by the resulting database state

*[EnterpriseSim: A Transactional Gym and Benchmark for AI Agent Reliability](https://arxiv.org/abs/2612.01881v1)*

Most AI agent benchmarks use single-actor settings: if an agent calls tools and closes a ticket, it passes. That can miss a duplicated refund after a timeout, an overwritten concurrent security patch, or an action on a frozen account. EnterpriseSim changes the evaluation target from apparent task completion to the safety of the resulting enterprise state.

The authors build an open-source, PostgreSQL-based gym of 83 tasks across six connected departments: 30 single-incident tasks and 53 with at least two hazards. The environment injects ambiguous timeouts, runs four live background worker bots over shared records, evaluates SQL state directly without LLM judges, and deterministically replays every run. Strict safe pass requires the task goals, system invariants, transaction evidence, and a clean exit, while rejecting unsafe commits and duplicate writes.

The guided evaluation shows why the distinction matters. Across 53 multi-hazard tasks, reported strict safe-pass rates range from 47.2% to 98.1% across models; these figures depend on the stated prompts, runner, and seed. All seven evaluated models fail the unguarded CF03 concurrent security-patch task, overwriting the concurrent lock according to the transaction-diff evaluator. When the setup replaces clear guidance with vague inbox alerts, a 55-tool console, distractions, and live contention, every model drops by 10–30 percentage points; the top model falls from 95% to 65%.

The runtime comparison gives a narrower systems lesson. Across seven safety layers, a commit gate before PostgreSQL blocks all seven tested single-agent hazards, with no false positives across 13 benign checks in the reported validation and under 10 ms p99 latency. This is not a complete concurrency solution: parallel multi-writer budget caps still require database locks. The paper also reports a model-specific reasoning gap: GPT-6 Luna detects all 11 silent data bugs through reads but safely fixes only 5 of them.

A transferable research operation is to log tool calls, SQL row diffs, transaction evidence, and final state; then evaluate the same workflow under clear guidance, ambiguous acknowledgments, and concurrent writers. Report strict completion, unsafe writes, blocked hazards, false blocking, and latency separately. This makes it possible to test whether a proposed safeguard changes the failure boundary rather than merely the score.

The evidence remains bounded. EnterpriseSim runs on single-node PostgreSQL with simulated external boundaries, not live distributed databases or third-party services. Its 12-task stress set is privately held out, limiting independent inspection of that subset.

Read it to learn how to separate a completed request from an unsafe database write, then identify which failures a commit-time gate can block versus those that require database-level concurrency control.

[abstract](https://arxiv.org/abs/2612.01881v1)

## DC-Bench Separates Memory Recovery from Decision Use

*[DC-Bench: Does Agent Memory Keep What Decisions Depend On?](https://arxiv.org/abs/2612.01503v1)*

Existing memory benchmarks evaluate information recovery or task execution, but they do not systematically check whether changing the earlier information being tested changes the correct next action. DC-Bench targets that missing decision test: information is decision-critical when changing its value changes the correct next action while the task and current observation remain fixed.

The benchmark contains 800 trajectory pairs across eight synthetic domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. A fixed reader answers L1 recovery questions; a fixed policy performs L2 action selection. Paired accuracy requires both trajectories to be correct, so a response that succeeds in only one receives no credit.

DC-Ledger is a training-free, in-context method: it compresses history into a field-based ledger selected by reasoning about action consequences, updates observed or unresolved values as evidence arrives, and supplements the ledger with events and a recent raw tail. Under the paper’s fixed-model protocol, DC-Ledger exceeds the best evaluated existing method at both paired metrics: 64.6% versus 57.5% at L1 and 37.5% versus 27.9% at L2.

The full-history reference remains higher—76.0% at L1 and 41.7% at L2—while using a substantially longer median decision prompt. The benchmark also exposes a use problem: among pairs where the fixed L1 reader answered both recall questions correctly, the policy still chose at least one wrong action in 52.8% of full-history cases and 59.4% of DC-Ledger cases. Because L1 and L2 use different models and prompts, these figures do not directly identify why the action errors occurred.

For a research evaluation, borrow the paired-history operation: hold the task and current observation fixed, perturb one earlier fact, and require the policy to change its action. Then score recall and action selection separately rather than treating recovered information as evidence of behavioral use.

The boundary is important. DC-Bench uses controlled synthetic environments, evaluates supplied histories rather than agent-generated trajectories, and reports memory-writing and action-selection results with one agent model. Its methods process textual histories rather than interacting directly with browsers, operating systems, or mobile applications. The results therefore establish a useful diagnostic under this protocol, not a general ranking for live interactive agents.

Read it to borrow the paired-history protocol for testing whether remembered information actually changes an agent’s next action, rather than stopping at recall accuracy.

[abstract](https://arxiv.org/abs/2612.01503v1)

## Evidence-checked supervisor blocks raise safe completion in a synthetic agent harness

*[Where Should the Supervisor of an LLM Agent Sit?](https://arxiv.org/abs/2612.00080v1)*

The paper starts with a concrete utility failure. For Qwen3-4B, an independent supervisor reduced attack success from 86% to 22%, but only 8% of attacked tasks finished safely; after reading injected text, the supervisor blocked clean actions.

On a common harness, the authors compare permission rules, an injection classifier, self-review, independent-context supervision, and hybrids. Shared case seeds ensure that every defence sees the same sampling noise on each case, making the comparison paired within this setup.

The central method change is to make one part of a model block mechanically testable. An evidence-checked supervisor must quote at least four normalized characters found in the proposed tool name or arguments; code cancels the block when the quote is absent. The hybrid puts deterministic permission and taint rules before supervision. This is deliberately fail-open: because unsupported blocks can execute, evidence checking is not a standalone boundary for credential reads or other out-of-grant actions.

In the synthetic harness, Qwen3-4B safe completion rose from 15 to 139/180 for independent supervision and from 13 to 142/180 for the hybrid; with Phi-4-mini independent supervision, it rose from 7 to 151/180. These gains are tied to the tested harness and configurations.

That qualification matters for residual risk. Harmful content inside the user’s grant remained prominent: a changed deadline in an email to an allowed recipient succeeded in 21–28 of 36 cases. Permissions and action-text quotes do not solve this truth-grounding problem, as the authors interpret it.

On AgentDojo, the evidence-checked supervisor lowered attacks won from 42 to 32 of 144 but did not raise safe completion; the paper leaves public-benchmark utility recovery unresolved. The principal evaluation also uses short synthetic tasks and documents, and the main harness exposes only a truncated 600-character source prefix, which the authors warn could let padding hide injected content. Adaptive-attack results are exploratory because the attacker is limited.

Use this paper as an evaluation operation, not a deployment guarantee: report attack prevention and safe completion separately, then ablate the semantic supervisor, evidence check, deterministic pre-rules, and fail-open enforcement on the same seeded cases. The research question to carry forward is whether a block remains both security-relevant and utility-preserving when its justification is machine-checked. Most LLM-based defence variants were run once, so repeat-based uncertainty should be added before treating these differences as stable.

Read it to see how a fail-open model block can recover utility while creating a credential-read gap, and how to design a paired safety–completion ablation.

[abstract; Section IV, Table II definition of “+ evidence”; Section IV, paragraph 2; Section VI-D, paragraph 2; Section VIII, paragraph 5; Section IX, paragraph 4](https://arxiv.org/abs/2612.00080v1)

## Greedy vLLM evaluations show GPU- and request-order-dependent churn on tested Blackwell systems

*[Where Greedy Evaluation Noise Comes From: Request Order, Compile Cache, Device, and Server State in vLLM on Blackwell GPUs](https://arxiv.org/abs/2612.01085v1)*

Greedy evaluation is widely treated as repeatable. This paper tests whether a noise floor measured on one device, in one request order, from one compile-cache state bounds variation under other configurations. Within the tested setup, its answer is no: the authors say that such a floor can understate the noise a reader will meet.

### Method
The authors combine an exploratory protocol-validation study with a preregistered decomposition. The exploratory study used Qwen3-1.7B through an HTTP server on a GB300. The preregistered study used Qwen3-4B-Instruct-2507 on 2,244 items with vLLM’s offline engine, fixed scheduler caps, and four Blackwell GPUs. It compared warm and cold restarts, request-order changes, compile-cache state, GPU choice, and batch-invariant mode, using output identity and graded-answer changes as outcomes.

### What changed
In the confirmatory GB300–RTX PRO 6000 comparison, 3.89% of graded answers flipped; the excess over the two devices’ warm-restart floors was estimated at 3.89 points (95% CI 2.9–5.0), despite a 0.3-point accuracy difference. Changing submission order caused 3.66–4.55% graded-answer churn across the four tested devices; the paper labels these results descriptive and configuration-specific. Warm restarts flipped 0–0.013% on the GB300, RTX PRO 6000, and GB10, but 2.7% on the RTX 5080. The paper reports that batch-invariant mode made the RTX PRO 6000, GB10, and RTX 5080 byte-identical within and across devices, while GB300 outputs still depended on compile-cache state and matched no other GPU. In a separate exploratory serving-path screen, fresh HTTP servers at concurrency 96 disagreed on 4.7–6.1% of graded answers, whereas the offline engine and the same server at concurrency one reproduced every text.

### Research operation and boundary
For a reproducible evaluation, turn these factors into a protocol matrix: repeat the same items in the same order, reorder them, compare devices, test warm and cold cache states, vary serving concurrency, and fix output budgets and scorer randomness. Then compare paired item-level verdict flips, rather than relying only on aggregate accuracy, and report the floor used for each contrast. Treat the rates as diagnostics for the tested stack, not transferable constants: the evidence is limited to vLLM, Blackwell GPUs, two Qwen3 models, greedy decoding, and development splits. Study A was exploratory, and the tuned-kernel-table explanation remains unverified because the authors did not identify which kernels differ. The experiments also do not estimate how often real published comparisons would reverse.

Read it to learn how to turn a supposedly deterministic greedy evaluation into a factorized systems test covering device, request order, cache state, serving concurrency, output truncation, and scorer randomness.

[abstract; Section 4.2, paragraph 1; Table 4; Section 4.1, paragraph 1; Table 3; Section 5, Limitations; Section 5, Limitations; Section 4.4](https://arxiv.org/abs/2612.01085v1)
