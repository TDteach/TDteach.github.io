# 2026-12-08

## The Tested LLMs Follow Explicit Preference Revisions but Often Miss Event-Implied Updates

*[Why Personalized LLM Agents Fail at Implicit Preference Updates](https://arxiv.org/abs/2612.06323v1)*

## The method change

Event-implied preference changes were already represented in HorizonBench: its benchmark constructs preference updates implied by a life event rather than explicitly announcing them. The paper introduces a diagnostic framework that rigorously isolates implicit event-to-preference inference from standard memory retrieval. It evaluates nine models on 27,720 items, contrasting explicitly declared revisions with revisions implied by events. This is a useful experimental operation for personalization research because it separates “the agent did not retrieve the update” from “the agent retrieved the event but did not infer its preference consequence.”

## What the interventions show

When T1 explicitly names the changed preference, models 4B and larger answer correctly on 95.0%–100.0% of items. Implicit-update accuracy is far lower: the abstract reports model performance of 2.2%–13.3%, while human annotators reach 93.3% overall and 90.0% on a strictly unambiguous subset. On that 10-item subset, however, the human result comes from a small validation sample, so it supports signal legibility without establishing a population-level human ceiling.

More computation did not resolve the tested failure. For Qwen3.5-9B, enabling native thinking increased median reply length from 57 to 1,761 tokens but moved T2 accuracy by a statistically insignificant 1.7 points. Framing did matter: for that model, T2 rose from 3.8% in examination framing to 40.0% in natural chat, while T1 fell from 100.0% to 89.7%. Conversational framing improves implicit-update performance in the tested models but also increases departures from explicit instructions; it changes the balance between the two errors rather than eliminating both. Softening how the initial preference is stated improved T2 accuracy for all nine models; for the six models already at the T1 ceiling, explicit-update performance remained at ceiling.

## Research use and boundary

For a new personalization evaluation, report T1 and T2 separately, repeat both under strict and softened preference wording and under examination and natural-chat framing, and report the trade-off rather than a single adaptation score. The concrete question is whether an intervention raises T2 without lowering T1.

The proposed explanation—that the interaction changes the weight assigned to the initial preference—is an interpretation of behavioral interventions, not a direct measurement of an internal weighting mechanism. The model evidence covers two open-weight families, not proprietary frontier systems, so generalization to those systems is untested. The controlled stimuli are synthetic and formulaic; real user interactions may differ, and fillers can introduce noise. The forced-choice outcome may not predict open-ended advice behavior in deployed assistants. Human validation is small and single-annotator; the high accuracy on gated subsets does not establish agreement across readers or a precise human ceiling.

Use this paper’s paired explicit-versus-implied test to diagnose whether a personalization failure is retrieval or event-to-preference inference, while checking whether a fix improves implicit adaptation at the cost of explicit instruction following.

[abstract](https://arxiv.org/abs/2612.06323v1) · [§1, paragraph 3; §3.2](https://arxiv.org/abs/2604.17283v2)

## Common completions define safe recovery for partially written tool calls under hidden facts

*[Safe Tool Calls under Hidden Facts and Uncertain Intent](https://arxiv.org/abs/2612.06620v1)*

Partially written tool calls create a specific safety problem: each assignment of hidden policy facts may have a valid ending, while no single ending is known to work across all assignments. The weaker per-world test is therefore insufficient: it can permit different endings for different worlds even though the decoder must choose one ending before learning which world holds.

The paper replaces that test with common recoverability. A decoder may continue a partial call only when one completion remains valid in every world consistent with the recorded facts; enforcing this condition at each token guarantees that the decoder does not start a call it cannot finish, including when positions are written in arbitrary order. For policies represented as conjunctive-normal-form rules over independent finite facts, the common test is linear in the listed actions, canvas length, and rule size, whereas the weaker per-world test is coNP-complete.

The method also connects safety to progress under uncertain intent. A planner keeps safe actions that advance the request and asks only when plausible readings call for different next steps. On 588 held-out synthetic tasks with LLaDA-8B-Instruct, no policy-constrained decoder attempted a forbidden call. Constraining decoding to actions that optimally advanced a declared intent completed 0.857 of tasks, versus 0.451 for rejection sampling. The common-recoverability mask also avoided dead ends and outperformed the per-world mask, although the reported completion gap includes differences in how the decoders exposed positions to the model.

For ambiguous requests, asking only when candidate intents disagreed on the next action matched eager clarification’s completion while reducing questions from 174 to 81. The boundary is important: calibrated candidate sets covered only 0.711 of open-task intents, below the preregistered 0.85 prediction. The guarantees depend on a declared finite description of tool effects, policy facts, and intent effects. The formal linear-time result is representation-specific; the implemented planner enumerates worlds, and its cost grows exponentially with unresolved facts. Lazy clarification also depends on the true intent being in the candidate set and on a usable answer.

For a new tool-using system, first audit the policy-world representation and intent-set coverage before interpreting a safety-mask or fewer-question result. The transferable research question is whether a compact policy representation can preserve the common-completion guarantee without the planner’s world enumeration.

Read this to learn how to turn uncertainty over policy facts and user intent into a token-level invariant, then test where that invariant breaks as planner enumeration and intent coverage grow.

[abstract](https://arxiv.org/abs/2612.06620v1)

## Correctness-Passing CUDA Kernels Still Contain Safety Violations; In-Loop Checks Reduced Them in One Study

*[Correct but Unsafe: Memory- and Thread-Safety Violations in LLM-Generated CUDA Kernels](https://arxiv.org/abs/2612.06798v1)*

Output correctness is not the same admission criterion as memory or thread safety. CudaForge’s supplied workflow already alternated kernel generation with correctness repair and hardware-guided optimization, while KernelArmor used LLM-produced contracts and a verifier to check memory and thread safety under supported models. This paper changes the measurement target: it retains kernels that pass benchmark correctness tests, then measures dynamically confirmed safety violations instead of treating a passing output as sufficient.

On 2,876 admitted kernels from eight models across 201 SOL-ExecBench tasks on Blackwell Ultra, 170 (5.9%) had a confirmed violation under the study’s oracle. Half were found only at legal inputs beyond published workloads. In reported reruns at a violating input, 76 of 170 still returned correct outputs. Thus, output checks and sanitizer runs restricted to published inputs can both miss cases that this study’s oracle exposed.

The actual workflow change was to place safety checks in every optimization round, using findings to reject a round and request repair. Prompt changes alone did not yield a statistically detectable reduction: the favorable prompt cell still had 12 violations among 479 admitted kernels (2.5%). Making legal inputs more explicit was associated with fewer beyond-published-workload violations, but that comparison was unplanned and confounded by two prompt changes.

Among 157 GPT-6 Sol loops ending with admitted kernels, confirmed unsafe finals fell from 17 in the unaware loop to 6 with published-workload checks, 3 with adversarial shapes, and 2 with the auditor. The simplest check cost 14% of final speed under locked clocks in that setup.

Treat this as a workflow result, not a safety proof. Racecheck covered shared memory only, leaving global- and tensor-memory races and ordering of Blackwell asynchronous operations outside the oracle; racecheck timeouts and memory caps left 11,153 published and 13,495 other kernel-shape pairs unchecked. The authors estimate 96.5% weighted precision, and unconfirmed reports could trigger costly repairs. Main measurements are concentrated on Blackwell Ultra and SOL-ExecBench; H100 replication covered only the default and favorable prompt cells.

A concrete research operation is to evaluate GPU-code agents on two axes—functional correctness and safety—then compare prompt-only, post-hoc, and in-loop checks under the same model, input distribution, and search budget. Report unsafe-final rate, speed, unchecked cases, and unconfirmed reports; the open question is how much coverage is required before safety feedback is worth its throughput cost.

Read this to decide whether your GPU-code agent needs a safety gate inside its search loop.

[abstract; §IV-B, Prevalence (S4.SS2.p1); §IV-D, Checks in the loop (S4.SS4.p3)](https://arxiv.org/abs/2612.06798v1) · [§2.1, \[S2.SS1.p3\]–\[S2.SS1.p4\]](https://arxiv.org/abs/2511.01884v2) · [§3.1, KernelArmor’s Agentic Verification Workflow](https://arxiv.org/abs/2611.18754v1)

## Stopped-state grading reverses a 30-step SWE-bench model ranking

*[Same Runs, Different Winner: Step-Limit Leaderboards Can Pick the Wrong Coding Agent](https://arxiv.org/abs/2612.06816v1)*

At a step limit, completion-only scoring counts a task only when the agent submits a passing answer within the limit; it discards a passing repository state left by an unfinished run. The paper calls the deployment-relevant alternative the **stopped-state score**: grade the repository at the point where the run stops. This is a measurement change, not merely a different presentation of the same outcome.

CURVE operationalizes the change by snapshotting the repository after each step or replaying logged commands, then grading the retained state at smaller limits. Thus, one long run can supply stopped-state scores across limits, while the same runs can still be scored under the completion-only rule.

The decisive test was preregistered: GPT-5.4-mini and MiniMax-M3 were stopped at a real 30-step limit on 150 held-out SWE-bench Verified tasks under two harnesses. Completion-only scoring put GPT-5.4-mini ahead by 22 points on terminus-2 and 32 points on mini-swe-agent. Grading the repositories left by those same runs instead put MiniMax-M3 ahead by 13 and 20 points, respectively; all four 95% intervals excluded zero. The registered test that the two scoring readings differ was confirmed on both harnesses.

The result is also budget-dependent within the long-run analysis: on terminus-2, stopped-state scoring had GPT-5.4-mini ahead at step 10 but behind MiniMax-M3 at step 150, with the reversal also confirmed on mini-swe-agent. This makes the paper’s practical research operation straightforward: for a budgeted-agent evaluation, score completion and retained code on the same trajectories, and treat the repository at the limit as an explicit outcome. Before using a long run to infer a leaderboard curve, add a fresh real-limit check.

The boundary is important. The main reversal is scoped to one model pair, SWE-bench Verified, two harnesses, specific collection periods, and provider-default reasoning settings; it does not establish how other pairs or settings rank. Long-run emulation also failed to match MiniMax-M3’s real 30-step stopped-state score on mini-swe-agent, and the paper cannot distinguish a serving change from a collection-week effect. The open question is whether this estimand changes rankings across broader model sets, budgets, and serving conditions.

Read it to see how the same 30-step coding-agent runs make GPT-5.4-mini or MiniMax-M3 the winner solely because unfinished repository states are either ignored or graded.

[abstract; §3, Stopped-state score, Equation 1; §6.1, At a real limit; §6.2, Confirmation; §7 Scope; §6.3, Real limits, fresh tasks](https://arxiv.org/abs/2612.06816v1)

## A Harness Sensitivity Audit Separates Agent Success from Evidence-Supported Behavior

*[What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks](https://arxiv.org/abs/2612.06911v1)*

The paper frames agent evaluation as reporting one task success rate (TSR) under one harness. Earlier model–harness comparison work found that rankings can change with harness choice. That study’s configurations were not uniformly matched and run-to-run variance was not measured, so its score differences did not isolate an individual harness component.

HSA changes the unit of evaluation from a score comparison to a controlled audit. It freezes a baseline, estimates TSR drift with unchanged reruns, and applies one harness change at a time from 19 changes in seven categories. A change counts only when its TSR movement exceeds rerun noise. The audit reads TSR beside route (which tools were called), grounding (whether values were observed), verification (whether failures trigger re-checking), and recovery (whether missing data is obtained); it also uses observation-conditioned scoring to distinguish a lucky answer from one supported by observed data.

On SOP-Bench, 30 look-alike tools listed after real tools drew calls in 30% of runs on average and cost three of six battery models 5.8–9.1 percentage points beyond their rerun bands; shuffling the tools caused larger losses for some models. In a targeted unknowable-field test, five models filled a required value absent from both task and tool results in 94–100% of runs, while the scorer ignored that field. In matched failed lookups, explicit errors prompted 17–73 percentage points more next-turn re-queries than empty results across ten models. Under silent blanks, 20–40% of successful runs lacked the data their answers needed. A short re-query rule recovered 57–70% of TSR lost to transient blanks, with no clean-run cost beyond noise, but the gain was not clearly beyond noise for Qwen3 32B.

The transferable research operation is simple: establish an unchanged-harness rerun band, perturb one setting, log route, grounding, verification, and recovery, and report TSR with observation-conditioned recovery. The question to carry into a new benchmark is whether a score change survives rerun noise—and whether the resulting success is supported by data the agent actually observed.

Do not treat these results as deployment estimates. The principal audit uses deterministic SOP-Bench lookups, so applicability to noisier or live-tool settings is not established at the same level. Some fault conditions are deliberately stronger than typical deployments; state-changing tools and real multi-turn users are not directly covered, with the latter represented through a simulator. Prompt-fix results cover only three core models, and persistent memory, context compaction, and test-time scaling were outside scope.

Read it to adopt a rerun-calibrated, one-setting-at-a-time test before trusting an agent benchmark score.

[abstract; §2.1–§2.4; Table 1; §4.1; §4.2; §4.3; §4.4; §4.5; Limitations, paragraph 1; Limitations, paragraph 2](https://arxiv.org/abs/2612.06911v1) · [§4.1 Model–Harness Interactions and Native Pairings; §7 Limitations](https://arxiv.org/abs/2610.00917v1)
