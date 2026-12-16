# 2026-12-15

## CyberPlayground Uses Synthesized Repository Bugs to Diagnose Agent Audits

*[CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery](https://arxiv.org/abs/2612.18102v1)*

### Why this matters

Most repository-level security benchmarks leave a diagnostic gap: evaluations built from known CVEs risk pre-training contamination, synthetic corpora may sacrifice realism, and outcome-only scoring mainly shows which model finds more—not whether a miss came from unexplored code, failed recognition, or failed verification. CyberPlayground addresses this as a benchmark-construction and measurement contribution.

### What changed

The benchmark provides 178 blind repository-audit tasks containing 501 synthesized vulnerabilities across 90 real open-source projects, spanning memory-safety and web-application vulnerabilities. Instead of transplanting known CVEs, it synthesizes novel flaws directly into real projects and varies where they reside, their patterns, and how multiple vulnerabilities interact. Each task hides the target count, vulnerability class, and location. Agents must report findings with executable proofs of vulnerability (PoVs); the evaluator independently replays each PoV on vulnerable and repaired builds, while passively recording source exposure and bug-site coverage. This separates “the agent never reached the relevant code” from “it read the code but failed to identify or verify the flaw.”

### What it found

The authors’ realism checks place CyberPlayground’s mechanism descriptions largely within the real-CVE embedding manifold: a macro-average of 81.0% of targets falls inside the real-CVE nearest-neighbor manifold, and judges jointly flagged 6.0% of CyberPlayground cases as synthetic versus 62.0% of naive synthetic cases. These are proxy checks, not proof that the benchmark matches real-world vulnerability distributions.

Under the reported default evaluation—one run per task, a two-hour and 1,500-turn cap, and the stated harnesses—verified recall ranges from 29.9% to 61.7%, with 20.2% of targets verified by no model. In the web suite, mean identification among already covered sites falls from 63.6% for local targets to 43.3% for intermediate targets and 23.2% for project-level targets. The authors interpret the broader pattern as agents often stopping after early findings, but the split-task comparison changes both task composition and total budget, so it does not isolate early stopping as the cause.

### Research operation

A reusable evaluation design is to log which files and lines entered the agent’s context, then connect those traces to independently replayed misses. Report exposure, identification, and executable verification separately before comparing models. The resulting research question is concrete: does additional budget expose new code, improve recognition at already-read sites, or merely increase attempted verification?

### Boundaries

Newly synthesized flaws reduce direct CVE-answer contamination but do not eliminate possible familiarity with host repositories; the authors report no significant association between repository popularity and recall as an indirect check, while direct separation of memorization from reasoning remains open. Rankings are configuration-specific: GPT-6 Sol uses Codex CLI, whereas the other models use Claude Code. The authors also withhold operational synthesis code, class-specific synthesis skills, and refinement scripts because of dual-use concerns, limiting reproduction of the complete generation pipeline.

Read it to learn how to turn a vulnerability benchmark into a failure-decomposition experiment by pairing independently replayed PoVs with context-exposure telemetry.

[abstract; §3, opening paragraph; §3.2, Independent Differential Verification; Metrics and Failure Decomposition; §4.2, Mechanisms and Implementations in Embedding Space; Blind Code-Level Provenance Review; Appendix C, Tables 11 and 13; §5, Table 3; §6.4, Web Identification Falls Sharply from Local to Project-Level Bugs; §7, Limitations and Future Work; Appendix E, Dual-Use Considerations and Withheld Artifacts](https://arxiv.org/abs/2612.18102v1)

## TOAST Compiles User Intent into a Trust-Gated Runtime Requirement for Prompt-Injection Defense

*[TOAST: Requirement Compilation and Trusted Refinement against Prompt Injection](https://arxiv.org/abs/2612.17952v1)*

Indirect prompt injection creates a concrete security tension: tool outputs can carry attacker instructions, while data-dependent tasks need those outputs to determine later actions. The paper frames existing defense choices as follows: system-level defenses decide which data may affect a run in coarse or uncertain ways; plan- and policy-based defenses fix plans or rules before data is read, potentially blocking values and steps the task needs; alignment-based defenses ask a model that reads attacker text whether a call fits the task.

TOAST reformulates IPI defense as online trust inference over a compiled security requirement. Before any tool output is read, an LLM compiler turns the request and tool specifications into a DSL requirement with a data model, a step graph, and argument preconditions. Trust propagation follows who can write each output region. Trusted data can bind variables; only trusted content from a source delegated by the request can add steps or calls. A harness mediates every state-changing call against the current requirement and returns feedback when it blocks one. The permission check is primarily executable code; when an unbound value requires a model check, the fallback receives the request, given, trusted data, and proposed argument—not untrusted tool text.

Fides, the supplied prior reading, uses a different mechanism: dynamic confidentiality and integrity labels, selective hiding of more-restrictively labeled result fields, and isolated LLM queries with constrained output types. Its formal result under stated assumptions is integrity noninterference and explicit secrecy, not full confidentiality noninterference.

The strongest evidence for TOAST’s utility claim is AgentDyn. With Qwen3.6-35B-A3B, it matches the undefended agent’s 66.7% clean utility, while utilities under the important-instructions and tool-knowledge attacks are 62.7% and 62.6%, with attack success rates of 0.8% and 0.4%. Across three additional models under the important-instructions attack, it retains at least 86.5% of undefended utility and reduces attack success to at most 3.6%. Ablations associate much of this utility with trust propagation and recovery feedback: removing propagation cuts utility by about 30 points, while revision after a blocked call recovers 12.9–14.2 points with attack success at or below 1%.

The boundary conditions are substantial. Tool specifications must describe write boundaries correctly and sufficiently finely; the threat model excludes attackers who can write inside a source the task trusts. Requirement quality also matters: wrong or overly strict givens and missing steps account for most blocked necessary calls in the reported Qwen AgentDyn clean-task analysis. TOAST checks only state-changing calls, so reads and final answers remain outside this check. The experiments use simulated environments, single runs per configuration, and main results that exclude inseparable injection pairs.

A useful research operation is to vary provenance granularity and requirement-compilation errors independently, measuring blocked-task utility separately from attack success. The ablations suggest treating trust propagation and post-block recovery as separate controls rather than one combined defense.

Read it to study a concrete design pattern for preserving data-dependent agent behavior: compile intent into preconditions, gate refinement by provenance, and recover from blocked writes without asking a model to judge untrusted text.

[abstract; §1, Introduction, paragraph 6; detailed rules in §4.2, Refining the requirement; §4.3, Data-flow harness](https://arxiv.org/abs/2612.17952v1) · [Section 4.4, Proposition 1; Section 5.1, Selective Introduction of Variables; Section 5.2, Constrained Inspection of Variables](https://arxiv.org/abs/2505.23643v2)

## Proof-Carrying Claims Extends Verification from Numbers to Structured Data Statements

*[Proof-Carrying Claims: Claim-Level Verification for LLM Data Statements](https://arxiv.org/abs/2612.18116v1)*

Proof-Carrying Claims (PCC) extends renderer-controlled verification from numeric spans to structured data claims. The concrete prior limitation is that numeric verification can approve every number while a sentence still names the wrong country or direction; PCN’s stated scope is atomic numeric spans, not derived expressions or non-numeric facts. SymGen already made generated text inspectable by having an LLM emit field references that a parser renders, but its supplied limitation says that surrounding prose may still be incorrect.

PCC changes the unit of verification. The model writes a claim frame whose fact-bearing words point to records or declared relations; a deterministic verifier accepts it only after five mechanical checks, and a renderer supplies those words. Connectors such as “but” are accepted only when their declared condition holds, and verification needs no model call and works on streamed answers. Under five explicit assumptions, the authors prove that an accepted claim is faithful to the cited records, asserts nothing else, and leaves no field of those records unchecked. This is a conditional agreement guarantee: it does not establish that retrieval selected relevant or representative records, that the source data are correct, or that prose outside claims is faithful.

The empirical results separate coverage, usability, and rejection of targeted errors. In a held-out coverage study, the relation library covered 90.5% of annotated record-based statements; this measures statement-kind coverage, not acceptance or correctness, and the annotations were not validated by people. Across 1,000 questions, four tested models achieved 87%–95% first-attempt claim-span acceptance, rising to at least 98.6% after two retries in this benchmark. On a constructed benchmark of perturbed false sentences whose numbers remained valid, PCC accepted none, compared with 79% accepted by numeric-only verification and 2%–10% by model judges.

The last result needs its construction beside it: the perturbations were selected to match PCC’s targeted failure classes, so it is not a broad naturalistic false-accept rate or an equal-term comparison with earlier systems. A transferable research operation is therefore to define a small typed vocabulary and relation library, let the model plan over record references, and make a reviewed renderer own every fact-bearing word. Then test retrieval selection, relation coverage, connector semantics, repair behavior, and unmarked prose separately rather than treating a verified mark as answer-level truth.

PCC does not stop a model from hallucinating; it guarantees only that no hallucinated statement about the cited records is displayed as verified. In the evaluation, 9%–41% of answer words were unmarked depending on the model, and the paper reports no human evaluation of reader understanding or end-to-end answer quality.

Read it to study a concrete alternative to post-hoc claim judging: typed references and deterministic rendering make the verification contract explicit, while the paper’s benchmark design shows how to test that contract without confusing record agreement with retrieval or answer correctness.

[abstract](https://arxiv.org/abs/2612.18116v1) · [Section 7, Conclusion](https://arxiv.org/abs/2509.06902v1) · [Section 2, Symbolically grounded generation; Section 2, Operationalization](https://arxiv.org/abs/2311.09188v2)

## KCert Uses Verified GPU-Kernel Pass Compositions for Agent Search

*[KCert: A Verified Optimizing Compiler for GPU Kernels](https://arxiv.org/abs/2612.18795v1)*

Numerical tests on sampled inputs can accept incorrect kernels, while existing equivalence checkers verify each finished kernel separately and only for fixed problem sizes. KCert changes the search object: an untrusted agent searches by composing verified MLIR-to-MLIR passes.

Each pass pairs an optimization rewrite with an executable precondition validator. Rocq proofs establish that an accepted rewrite preserves admission and refines the prior kernel; these guarantees compose across a pass schedule. The formal model combines structured MLIR, byte-level memory, concurrent thread execution, barriers, bit-vector arithmetic, and IEEE-754 rounding. Refinement is bit-exact or bounded by the declared numerical policy, rather than inferred from sampled executions.

Once passes are proved, KCert extracts validators and rewrites for search-time use. Checking a proposal takes milliseconds and requires no solver call, kernel compilation, or GPU run; this is the proposal check, while compilation and GPU timing remain part of performance evaluation. The initial library contains 96 verified passes bootstrapped from 250 KernelBench kernels.

Across the evaluated KernelBench levels and GPUs, KCert reports maximum geometric-mean speedups of 2.10× over PyTorch Eager and 1.42× over `torch.compile` under default settings. In the 25-task agent-framework comparison, KCert schedules passed held-out checks in both frameworks; raw CUDA failed 4/25 tasks for AccelOpt and 3/25 for CudaForge. KCert also reduced API costs by 41% and 30%, respectively, although its effective geometric-mean speedups were slightly lower than raw CUDA in that experiment. The KernelBench-bootstrapped library also passed hidden checks on the ten evaluated, non-overlapping TritonBench tasks without new passes; this is task-scoped transfer evidence, not a guarantee for arbitrary operators.

The assurance boundary is important. The formal guarantee applies to inputs and launch configurations admitted by the caller contract, under KCert’s modeled GPU operations and stated hardware hypotheses. Fast-math and Tensor Core numerical proofs depend on assumed hardware error bounds, and optional range scans leave finite-input requirements as caller obligations. The proof boundary also trusts the supplied reference, caller contract, numerical policy, toolchain, and hardware boundary; it does not establish that the reference expresses intended application semantics. Performance is not uniform: the paper reports losses on 19 of 50 A100 and 29 of 50 GH200 Level 3 networks with TF32 enabled, while some proved numerical bounds exceed KernelBench’s 10^-2 tolerance.

For a replication, separate validator latency, proof coverage, numerical-bound tightness, and end-to-end search quality; the useful research question is which missing passes recover performance without weakening the contract.

Read it to study a concrete systems pattern: move agent search from arbitrary kernel code to a contract-checked transformation space, then measure where formal assurance still loses performance or numerical tightness.

[abstract; §3.3, Verified Passes; §5.1, Performance; Table 3; §5.3, Compatibility with Agentic Search; Table 5; §5.3, Compatibility with Agentic Search; Table 7](https://arxiv.org/abs/2612.18795v1)

## OpenPhysics-Bench measures open-physics progress with references, milestones, and audits

*[OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics](https://arxiv.org/abs/2612.18501v1)*

A concrete limitation in an earlier open-problem benchmark was that its model judgments did not independently establish scientific correctness or novelty.

OpenPhysics-Bench changes the evaluation object: each task fixes a literature- or evidence-based research reference, then scores valid submission, reference attainment, improvement, and a predefined advance target. Its 50-task suite spans seven physics subdomains, with 41 open objectives and nine reproduction tasks. Verification methods include exact arithmetic, interval arithmetic, optimization certificates, SAT proofs, Lean, numerical recomputation, and randomized identity tests.

This design makes the evidence—not an agent’s narrative—the unit of progress. The benchmark pairs programmatic scoring with structured task validation, including adversarial testing designed to expose false acceptance, rejection of valid evidence, and reward-hacking opportunities. All 50 tasks undergo adversarial verifier testing by a domain-expert physicist. The official evaluation covered 20 model–harness configurations and 1,200 autonomous runs with a six-hour budget per task.

Across the official evaluation runs, agents improved on the frozen research reference for 30 of the 41 open tasks; on 12 tasks, they reached the advance targets established during benchmark construction. Among evaluations on 40 non-formalization open tasks, categories allowed to overlap, proof and certified-computation evaluations more often improved on their references than construction and optimization evaluations. This is evidence about this task suite and evaluation setup, not a field-wide conclusion about scientific research. Only 19.6% of optimization evaluations that improved the reference also attained the advance target, so reference improvement was not equivalent to a substantial advance.

The paper’s discovery audit narrows 45 documented objects to 38 that passed independent re-check, and then to 35 assessed as new after literature comparison. The code-table results include seven entries for which agents established optimal distances by closing the gap between certified lower and known upper bounds. An agent-produced configuration of five equal positive charges supplies a certified counterexample to Maxwell’s conjectured upper count for that case. Agents turned numerical three-body orbit candidates into interval-arithmetic existence proofs, including six orbits previously regarded as numerically unreliable; the candidate additional choreography is not established as novel.

For researchers, the transferable operation is to predeclare both a reference-improvement criterion and an advance target, then route promising outputs through independent re-checking and literature comparison. When reporting agent rankings, keep the comparison conditional: the reported rankings compare model–harness configurations, not agents against matched-budget human researchers or classical algorithms, and benchmark rankings depend on the curated suite and differing harnesses. The practical question to borrow is not “did the agent produce an interesting object?” but “which milestone did it clear, under which verifier, and did an independent audit preserve the claim?”

Read it to learn how to separate baseline improvement, predefined advance, and independently re-checked novelty when evaluating autonomous scientific agents.

[Abstract; Sections 2.1–2.2; Section 3.2, paragraph 2; Appendix B; abstract; Section 5, paragraph 2; Appendix E, Table 6](https://arxiv.org/abs/2612.18501v1) · [§6, paragraph 1](https://arxiv.org/abs/2610.11118v1)

Prepared retrospectively from the 2026-12-15 candidate papers; verified on 2026-12-16.
