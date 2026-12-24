# 2026-12-25

## SWE-bench Pro’s grader compressed model differences in an Oracle audit

*[The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains](https://arxiv.org/abs/2612.39507v1)*

An apparent ceiling on SWE-bench Pro may be a property of its grader rather than its models. Across 12 core model-plus-harness pairs, official scores put every model above 90%. An expert-reviewed reference instead found a 22-percentage-point spread, compared with 6.5 points officially; 37 of 43 model pairs significantly separated by the reference were not separated by the official scores. The authors attribute this compression to false passes, even though aggregate recall and precision against the reference were 97.3% and 85.1%, respectively.

The [study](https://arxiv.org/abs/2612.39507v1) audits official pass/fail verdicts across 20 agent benchmarks using roughly 50,000 rollouts from 17 models, including 12 core models in the main comparisons. Its reference Oracle re-examines recorded task sandboxes using agentic verification and expert review. The authors estimate its accuracy at roughly 94%: it is an imperfect comparator, not ground truth.

The useful accounting step is to estimate errors **per model**, not just across a benchmark. Where precision is defined and nonzero, a model’s official pass rate equals its Oracle pass rate multiplied by its recall-to-precision ratio. If that ratio differs sufficiently between models, official scores can distort or reverse their ordering even when aggregate verifier metrics look reassuring.

Earlier [UTBoost work](https://arxiv.org/abs/2506.09289v1) had already shown that evaluation fixes could change rankings: after test and parser corrections, 18 of 44 SWE-bench Lite rankings and 11 of 45 Verified rankings changed relative to the December 15, 2024 leaderboards. This audit adds model-specific error accounting and examines more benchmarks.

The distinction between reference and truth matters for interpreting the result. Oracle labeling errors could exaggerate some apparent model differences, and a review concentrated on grader–Oracle disagreements can miss errors they share. The models were also evaluated at one high reasoning-effort setting in their native harnesses, so the results do not isolate base-model capability.

**A follow-up experiment, not one reported here:** independently and blindly review random samples of both agreements and disagreements for each model, using the same review protocol and rollouts. Treat disagreement-only review as a control, then compare model-specific precision, recall and pairwise gaps after weighting both strata. Separation that persists would support the audit’s interpretation; a substantial shift after agreement checks would suggest shared labeling errors are affecting it.

Read this to learn how per-model verifier errors can make a benchmark look saturated, and how to audit agreements as well as disagreements.

[Section 2.2; Section 3.1; Section 3.4; Appendix A, Table 4; Appendix J, Table 34; Section 7](https://arxiv.org/abs/2612.39507v1) · [Sections 4.2–4.4; Appendix A, paragraph 1](https://arxiv.org/abs/2506.09289v1)

## Reversing operation order exposes a composition failure in a looped model

*[Reversal Blocking: Which Steps Must Stay in a Transformer's Chain of Thought?](https://arxiv.org/abs/2612.38583v1)*

A language model can compute an intermediate value yet fail to use it in the next operation. In an [earlier study](https://arxiv.org/abs/2612.17704v1), an Ouro-1.4B model fine-tuned on fictional facts made a bridge entity increasingly decodable over loops, while its probed second-hop answer remained nearly unready. That result concerned Ouro-style recurrence and factual composition, rather than the arithmetic–lookup programs in the [new paper](https://arxiv.org/abs/2612.38583v1).

The new paper tests **reversal blocking** by swapping the order of a lookup and a modular addition while holding the numerical trajectory fixed. On 200 matched paths, with three demonstrations per prompt and ten passes through the looped model varloop, 129 paths were solved only in lookup-first order and eight only in arithmetic-first order. Answers were scored by exact match on the final integer.

The authors also test whether a readable value is actually used. In one Gemma-4-26B-A4B lookup experiment, swapping the answer-slot state transferred the donor’s first answer token in 0 of 40 pairs; swapping prompt-prefix states did so in 40 of 40. For the two non-looped models inspected, the authors interpret their probes and swaps as indicating that exact arithmetic generally arrives too late for a subsequent lookup to use it.

A separate trace-placement test makes the distinction concrete. On the same 24 three-step lookup–arithmetic–lookup chains, four-pass varloop could write one six-thinking-token assignment. Retaining the arithmetic result yielded 24 correct answers; retaining the preceding lookup result yielded nine. Both policies wrote the correct value at their respective chosen step, so the result identifies a consequential placement choice in this test.

Another intervention wrote an arithmetic result into a loop’s hidden state and restored silent composition. It was a task-specific sufficiency demonstration: the experimenter supplied the arithmetic rule and operand offsets, and the fitted module required substantial additional computation.

For a transferable diagnostic, hold trajectories fixed while reversing operations, then compare equally sized traces that retain different intermediates. These results come from controlled serial programs, not open-ended reasoning. The authors also note that written steps depend on demonstrations, pause tokens were excluded from direct-answer tests, and direct scratchpad-removal tests of their stronger multi-step visibility claim remain future work.

Use the matched order reversal and controlled trace-placement test to investigate whether a model can reuse an intermediate, rather than merely represent it.

[Abstract; §3.1; §4; §8; Appendices A.6, C.3 and D.5](https://arxiv.org/abs/2612.38583v1) · [§5.1, paragraph 2; Limitations, paragraph 2](https://arxiv.org/abs/2612.17704v1)

## Scoped Memory Revision Retains Neighboring Rules in Controlled Drift Tests

*[When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments](https://arxiv.org/abs/2612.38409v1)*

An external memory card can remain useful for most cases after an environment changes while giving wrong answers on the changed rule. In two RuleArena panels, agents using a frozen, previously calibrated card scored **0/48 on changed-target tasks** in each panel. Yet they passed 35/36 unaffected sibling tasks on Tax and 33/36 on Airline-v2. The agents made zero manual reads on Tax and 23 on Airline-v2. [1]

The authors first calibrate and freeze a card in an initial environment, then change one clause or interface contract while leaving neighboring rules intact. They evaluate changed-target, unaffected-sibling and protected multi-clause tasks separately, comparing frozen cards with scoped and unscoped edits. Unscoped edits collapsed unaffected sibling and multi-clause slices to 0/36. Scoped revisions instead passed 78/120 held-out tasks on Tax and 110/120 on Airline-v2, with zero stale or overbroad counterfactual matches. The revisions used zero reads and 53 reads, respectively. [1]

Detection and updating were less uniform. On Airline-v2, a verification trigger tied to the relevant card clause produced 48/48 target adoption and 46/48 target passes in 53 reads, with no checks on unaffected tasks. On Tax, the same trigger inspected target pages on 117/120 tasks, including 13 unaffected tasks. When the authors generated five revisions from individual recovered Tax episodes, three cards omitted stable clauses and required 843–966 reads; two self-contained scoped cards transferred with zero reads. [1]

The earlier STALE benchmark tested recognition of obsolete user-state beliefs, resistance to stale premises and downstream use of updated state. Its CUPMem prototype adjudicates state at write time using a predefined schema. This paper instead focuses on changes to reusable rules and interfaces, measuring repair alongside preservation of neighboring knowledge; the supplied evidence does not establish a direct performance comparison between the systems. [2]

For a new memory-update experiment, the transferable operation is to create target, sibling and protected slices before changing an environment, then report passes, verification reads and stale or overbroad matches separately. Test whether a generated revision retains the untouched clauses, rather than scoring only the changed case. These results concern single local transitions, deterministic decoding and external textual cards; they do not establish performance under coupled changes, sampling variability or continual weight updates. [1]

Read it for a concrete evaluation design that measures whether an agent repairs a stale rule without losing still-valid neighboring knowledge.

[Sections 4.1–4.2, Table 2 and Table A1; Section 5.1, Table A2; Limitations](https://arxiv.org/abs/2612.38409v1) · [Section 3.5; Section 5, Table 2; Appendix A, Method](https://arxiv.org/abs/2605.06527v1)

## Async RL Node Allocation Changes Throughput and Data Staleness

*[Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness](https://arxiv.org/abs/2612.39594v1)*

In disaggregated asynchronous RL, training and rollout generation run on separate GPU nodes. A limit on policy-weight staleness, **W_max**, does not by itself determine the age of data the trainer consumes: the node allocation also changes the bottleneck and queueing behavior.

StreamRL had already separated generation from training and streamed completed samples to the trainer. Its one-step asynchronous design also overlapped weight transfer with training and generation. The new paper adds a queueing analysis of how allocation relates to consumed-data age.

The authors model expected steady-state staleness as **h + (C + Q)/λ**, where C is in-flight concurrency, Q is completed-buffer occupancy, λ is the dequeue rate, and h is a framework-dependent offset. When rollout generation is the bottleneck, the buffer can be empty while in-flight work still contributes staleness. When training is the bottleneck, completed groups can accumulate and add staleness until the cap or buffer capacity limits them. The authors recommend balancing the node allocation before setting W_max as an upper bound.

One cap sweep makes the distinction concrete. For Qwen3-4B reasoning RL with sample-level loss and a 2:6 train-to-rollout node allocation, W_max values from 4 to 64 gave mean staleness of 2.8–3.2. At W_max = 2, 17% of groups were discarded and mean step time rose 28% relative to a non-regenerating setting. Once regeneration no longer limited batch supply, relaxing the cap did not improve throughput in either bottleneck regime; in train-bound runs, it could increase staleness.

In the reasoning experiments, balancing nodes relative to a train-bound allocation yielded 1.80–2.15× higher steady-state update throughput and 1.47–2.24× faster time to target AIME accuracy, at comparable or higher final accuracy. The 59 configurations used Qwen3-4B and Qwen3-30B-A3B and were each run once, leaving run-to-run variability unresolved. All eight observed collapses were train-bound and above staleness 15, but only eight of the 15 runs above that level collapsed; the instability region also varied with configuration.

A transferable experiment is to hold the node budget fixed, vary the train-to-rollout split and cap, and record throughput, consumed-data staleness, discarded groups and learning performance together. Repeat promising settings before treating a balance point or instability threshold as reliable.

Use the queueing model and cap sweep to design a node-allocation experiment that measures learning stability as well as throughput.

[Sections 3.2, 4.1, 5.2 and 6; Appendix E.1, Table 18; Appendix E.5](https://arxiv.org/abs/2612.39594v1) · [§1, paragraph 9; §4.1, paragraph 6](https://arxiv.org/abs/2504.15930v1)

## Translating prompts can reverse multilingual judges’ preferences

*[Multilingual LLM Judges Reward Agreement with the Prompt's Language](https://arxiv.org/abs/2612.39126v1)*

In an analysis of 2,078 valid Chatbot Arena pairs across 31 languages, translating only the prompt into English reduced three judges’ agreement with original-prompt human votes from 0.70–0.79 to 0.50–0.52 on mixed-language pairs. Each such pair had one response in English and one in the original prompt language; both responses stayed fixed. Agreement on same-language pairs changed by at most 0.02. The prompts were machine-translated and the contrast pairs were selected for their languages, so this result does not estimate an effect on a full leaderboard. [Byun and colleagues](https://arxiv.org/abs/2612.39126v1) provide a way to investigate what changed: whether the judge favors an answer that matches the prompt’s language.

An [earlier study](https://arxiv.org/abs/2601.13649v1) reported that inter-language comparisons generally favored English answers, even when English was not the correct-answer language. Its comparisons varied answer-language and correctness conditions; the supplied record does not describe a test that holds responses fixed while translating only the prompt. Its central result figures were unavailable for inspection in the supplied record. The new experiment does not establish what caused the earlier result.

The new study constructs content-matched pairs by substituting English for some target-language response sentences, then judges pairs in both answer orders. In its prompt-only reversal, one response is fully English and the other is fully in the target language. Across five judges, translating the prompt into English raised order-consistent selection of the English response from 1.5–3.9% to 71.0–76.4%, with the responses fixed. This test covered 119 items in 23 language subsets. The non-English M-RewardBench data were machine-translated, so translation artifacts may affect absolute rates.

The criterion also changes benchmark accuracy in a direction that depends on the label. On 114 source items in eight languages, four open-weight judges gained 6–13 percentage points when the benchmark-preferred response contained English, but lost 2–9 points when the preferred response was in the target language. Same-language accuracy changed by at most two points.

For a new judge evaluation, a useful follow-up is to hold response pairs fixed, translate the prompt, swap response order, and include same-language controls. Obtain human judgments for each prompt version too: the original-prompt votes alone do not establish what people would prefer after translation.

Use the prompt-only swap to separate response-language preference from prompt-language agreement when auditing multilingual judges.

[§4.1, §4.2 and §4.4; Tables 1–4; Limitations](https://arxiv.org/abs/2612.39126v1) · [Section 5.2, paragraph 3](https://arxiv.org/abs/2601.13649v1)
