# 2026-12-31

## Better candidate pools did not reliably translate into better deployment in physics search

*[Beyond Warm Starts: When Does Better Discovery Translate into Better Self-Improvement?](https://arxiv.org/abs/2612.45398v1)*

Measuring an agent by its best candidate can hide what gets deployed. [RSI4S-Bench](https://arxiv.org/abs/2612.10785v1) evaluated self-modification across 48 computational research projects, comparing fixed and editable Meta agents. [Diao and Zhang’s study](https://arxiv.org/abs/2612.45398v1) instead isolates discovery, feedback selection and deployment in constrained program searches.

Two frozen-weight models propose acquisition rules for multifidelity physics tasks. For a nested candidate pool, the authors define discovery D as the entering parent’s risk minus the pool-best risk on a common terminal panel; selection regret R is the selected rule’s excess risk over that best. Realized gain is U = D − R. The pool best is retrospective: limited feedback need not identify it during selection.

Starting from the classical ARD-Var rule, each model produced a better candidate in 21 of 32 two-round pools. Yet feedback deployed improvements in only 14/32 blocks for Qwen and 11/32 for DeepSeek; mean realized gains were −0.00720 and −0.00760, respectively. These are disjoint-start physics results with a recursive library, not general agent success rates.

The authors also compared crossover plus a 60×4 finalist check with greedy 30×4 search over four online PDE/ODE rounds on 20 fresh blocks. Direct harm fell from 35% to 2.5% (Holm-adjusted p = .0146), but the difference in mean gain was −0.01755 (p = .178), so a higher mean gain was not established. The checked policy rejected 17 of 24 gains while blocking 12 of 13 losses.

That comparison changes both crossover and review and uses different check protocols; it cannot isolate whether review, crossover or additional evaluation accounts for the reduction in harm. In a separate preregistered 64-block packing-and-scheduling experiment, a selective gate beat rate-matched random acceptance by 0.609 percentage points (p = .00003); the effect was concentrated in scheduling, with no significant packing-only effect.

A useful follow-up would randomize crossover and finalist checking in a 2×2 design on shared starting blocks, with a fixed total evaluation-call budget and a greedy no-check control. On disjoint terminal data, compare harm rate and mean realized gain, count both avoided losses and rejected gains, and report any reduction in search depth needed to fund checking. A check-only reduction in harm would support a contribution from review; a crossover-only reduction would point elsewhere.

Read Sections 3.2 and 5 and the four-round physics results for an operational way to separate candidate discovery from selection regret and measure what a safety check costs in missed gains.

[Section 3.2, Eq. (3); Section 5 and Table 3; Section 5.1; Appendix G.4, Tables 29–30; Appendix N, Tables 45–46](https://arxiv.org/abs/2612.45398v1) · [§1, paragraph 5; §3.1, paragraph 1](https://arxiv.org/abs/2612.10785v1)

## Selective masking reduces tail-fact loss in four agentic RL settings

*[Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in Agentic RL](https://arxiv.org/abs/2612.45716v1)*

Task scores can miss a retention cost in agentic reinforcement learning (RL). Gao and colleagues audited closed-book answers on the least-popular bin of facts the base model knew but that were absent from training. In their Qwen2.5-3B search and code agents, training without deletion cost 2.3 and 2.2 percentage points of tail-bin pass@16, respectively; deletion cost another 2.0 and 2.1 points, without an apparent warning from task scores.

The search-agent comparison makes the deletion estimate more informative: **full deletion scored 2.0 points lower than a cap-only control with the same number of updates**. The no-deletion reference used fewer updates, so comparing it with full deletion alone would not isolate the deletion effect.

The authors argue that importance-ratio deletion exposes low-probability tokens, including rare successes on hard questions. For example, their threshold result says the upper edge of PPO clipping can delete only tokens with old-policy probability below 0.833; that constraint alone does not establish that every deleted token is a rare success. They also propose that shared parameters can transfer updates to similar untrained questions. This is not a complete account: the authors say content similarity does not explain all the code-agent effects.

In the Qwen2.5-3B search agent, a controlled split found that sparing rare successes accounted for 87% of the tail-bin improvement obtained by sparing all out-of-window successes, relative to full deletion. The split was tested only in that search setting.

Tail-Aware Masking (TAM) changes the treatment of an out-of-window token when deleting it would sharpen the distribution: it caps the token’s weight rather than deleting its gradient. Across four reported settings, TAM removed about 50%–68% of the measured loss relative to full deletion, with task scores within 1.0 of that arm. The simpler success-only variant M removed about 64%–71%; the authors do not establish TAM as superior to M.

Related entropy work proposed Clip-Cov, which removes gradients from selected high-covariance tokens, and used a first-order tabular-softmax derivation. The supplied record does not establish whether it measured retention of untrained facts or isolated deletion against capping.

The present audit covers factual knowledge, not reasoning skills; models were limited to 3B–7B, and most additional runs had two seeds per arm. The authors also caution that distance moved from the base model may explain part of deletion’s extra loss. A transferable experiment is to pair task scores with an audit of previously known, out-of-training facts, then compare deletion, same-update-count capping and success-only retention before adopting a more elaborate mask.

Read for a controlled way to test whether a stability mask trades away previously known facts while task scores remain similar.

[Section 3; Proposition 1; Sections 5.3–5.4; Limitations](https://arxiv.org/abs/2612.45716v1) · [Section 3.1, Lemma 1; Section 4.2, Clip-Cov](https://arxiv.org/abs/2505.22617v1)

## World-model scores often respond to cadence without choosing both answers correctly

*[JEPA's Last Exam: Benchmarking Decision-Relevant Distinctions in World Models](https://arxiv.org/abs/2612.45727v1)*

An overall decision score can hide whether a world model responds to evidence but keeps choosing the same candidate. **JEPA’s Last Exam (JLE)** tests six questions across six domains, using more than 1,300 temporal records and controlled simulator branches. For several questions, it pairs decisions that share two candidates but have opposite correct answers.

The authors report both **response**, whether the score margin moves in the right direction between conditions, and **paired success**, whether both decisions are correct. An earlier video-QA benchmark, MVP, already paired identical questions and answer options with opposite correct answers, scoring a pair correct only if both answers were correct. JLE applies paired decisions to world-model candidate scores and adds diagnostics for where a choice fails.

On cadence, eight of ten predictors shifted scores in the right direction on 79.7–92.4% of pairs but answered both questions correctly on only 5.0–27.7%. Simple image-change controls beat every predictor on average cadence, a task that can be solved using regularity of visual change. Nevertheless, in a post hoc subset where both RGB-change and flow controls failed, nine of ten predictors had more paired successes than reversals, with intervals above zero.

The authors also subtract a history-free reference score without changing the forecast. They selected the reference on 86 development recordings, froze it, and evaluated it on 1,063 later records. Five predictors improved with intervals above zero, while two worsened; the remaining changes had intervals that did not exclude zero.

A separate substitution helps locate forecast failure. On SALT’s PushT object-goal test, paired success rose from 14.5% with predicted endpoints to 95.7% with encoded real endpoints. The authors interpret this as failure entering with the forecast for this test and scoring setup. An earlier latent-world-model study also compared predicted and encoded realized endpoints on fixed candidates; its future-informed oracle repairs were diagnostic, not deployable.

For a new evaluation, pair cases with shared candidates and opposite answers, report response alongside paired success, and test reference corrections on held-out records against simple visual-change controls. These results concern the tested checkpoint/readout combinations: another decoder might recover information that native scores miss, and the study did not measure closed-loop success or safety. The authors also report that a script recomputes 577 of the paper’s 1,439 measured values from the released per-example rows.

Learn how paired scores and endpoint substitutions can distinguish a repeated decision preference from a forecast failure, while testing corrections on held-out records.

[Sections 1, 5.1–5.3 and 6; Appendix D.6; Appendix E, Scope of Reproduction](https://arxiv.org/abs/2612.45727v1) · [Section 3, Minimal-change Pair Scoring](https://arxiv.org/abs/2506.09987v1) · [Appendix E, Table 7; §8](https://arxiv.org/abs/2610.05550v1)

## HARP’s weight-based allocation beats uniform MoE widths on two Qwen models

*[Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.46404v1)*

Pruning channels inside mixture-of-experts (MoE) models can reduce memory and per-token computation while preserving the router and all experts. Uniform widths give each expert the same retained capacity; the question is whether another allocation preserves more performance under the same global pruning budget.

Earlier work, MoE-Slimming, already allocated capacities across layers and experts using calibration-derived expert attribution and channel-score coverage. Its reported downstream results include two epochs of fine-tuning, whereas HARP’s cited main comparisons are one-shot. The supplied evidence does not establish a matched performance comparison between the methods.

HARP separates two decisions: its Hierarchical Capacity Allocator (HCA) sets each expert’s width, and a separate channel scorer selects which channels survive. HCA uses concentration statistics of pretrained weights to assign layer budgets and three hardware-aligned expert-width tiers, closing the exact global budget without calibration data. Different channel scorers can use the same allocation.

At 50% one-shot pruning, HCA improved eight-task mean retained performance over uniform widths by 9.2–15.9 percentage points across three scorers on Qwen3 and Qwen3.6. With Channel-SP, it also beat a control that assigns three expert widths within equal layer budgets by 3.1 and 1.6 points, respectively. The result is not universal: on DeepSeek-V2-Lite, the Channel-SP gain over uniform at 50% pruning was 0.36 points and not statistically significant.

A further control isolates the expert-to-width assignment. With HCA’s layer budgets and width distributions held fixed, an assignment based on WikiText-2 routing frequency had lower held-out text KL divergence. Yet HARP led it in mean accuracy on four math and code tasks by 26.10 points on Qwen3 and 33.94 points on Qwen3.6, under 50% pruning with Channel-SP.

On one NVIDIA H20, HARP saved 27–30 GiB of weight memory and improved time to first token by 1.13–1.26× over the unpruned Qwen models, at batch sizes 1–16. Requests used 2,048 input and 128 output tokens; uniform pruning had faster prefill. The experiments cover three SwiGLU MoEs from two families, leaving larger active models and other activations untested.

For a transferable experiment, hold the global budget, scorer and tier distribution fixed, vary the expert-to-width assignment, and measure task groups alongside held-out text KL. Compare uniform widths as a separate control: which assignment retains the capabilities relevant to the intended tasks?

Use its controlled width-assignment comparison to design pruning evaluations that test downstream tasks as well as text-distribution fidelity.

[§3.1; §4.2, Table 1 and Appendix B, Table 4; §4.4; §4.6 and Appendix E, Table 13; Limitations](https://arxiv.org/abs/2612.46404v1) · [§4.1; §4.2; Appendix C.1](https://arxiv.org/abs/2606.18304v1)

## A single language-model reply improves simulated photonic design search

*[PhotonBench: One LLM Call Is Worth a Thousand Simulations in Photonic Design](https://arxiv.org/abs/2612.46612v1)*

[PhotonBench](https://arxiv.org/abs/2612.46612v1) studies 64 silicon-photonic design tasks and asks how much of an agent’s search advantage comes from information unavailable to a numerical optimizer. On 46 audited tasks, when both sides received anonymous numerical feedback, GPT-6.3 Astra passed 73.9% after 100 simulations; the best of nine optimizers, selected after seeing the results, passed 51.1%.

Information access mattered in a separate comparison. On 19 tasks graded at conditions the solver could not simulate, Astra’s pass rate after 100 simulations rose from 57.9% with named parameters, targets and raw values to 94.7% with the richer full-statement interface. This comparison supports controlling what each method sees; it does not show that arbitrary extra prose improves search.

The proposed workflow asks a model once, before search, for candidate designs, parameter ranges, a reserve for each numerical check and an optional program approximating the physics. A constrained Bayesian optimizer then uses the reply in its simulator search. One-shot language guidance is not unique to PhotonBench: [HapBO](https://arxiv.org/abs/2611.25100v1) also elicits a belief before optimization and deterministically compiles it into a structured prior. PhotonBench’s particular reply bundles design candidates, ranges and per-check reserves.

On 38 tasks excluded from method development, the full one-call workflow raised the returned designs’ simulated pass rate after 100 simulations from 57.4% without a call to 84.2% with Astra; the reported gain was 26.8 percentage points, with a 95% interval of 14.6 to 40.2 points. With GPT-6.2 Sol, the rate was 82.5%. The authors attribute most of the gain to designs, ranges and reserves; the additional value of the generated program and associated search steps remains uncertain.

On the 32 faster tasks outside development, the one-call optimizer passed 85.4% after 100 simulations with either model, versus 62.5% for SCBO after 1,000 simulations. This is a simulation-budget comparison, not a total-cost comparison. An interactive Astra agent given the full statement and limited to 20 simulations submitted passing designs on all 46 audited tasks, with one run per task.

The boundaries matter: all pass rates are simulation-based, no designs were fabricated, and all tasks concern silicon photonics. On one full-wave corner-mirror task, SCBO passed all five runs while the one-call optimizer failed with each of six replies; suggested ranges missed the successful region.

A transferable experiment is to ablate designs, ranges, reserves and generated code separately, while recording information access, model-call costs and simulation budgets. Verify returned designs at every relevant operating condition, including those unavailable during search.

See how to separate the value of task information from search behavior, then test which parts of a one-call optimizer actually contribute.

[Abstract; Section 4.4 and Table 4; Section 5.3 and Table 6; Sections 6.1, 7.2 and 8.2](https://arxiv.org/abs/2612.46612v1) · [Sections 3.1–3.2, belief elicitation and deterministic compilation](https://arxiv.org/abs/2611.25100v1)
