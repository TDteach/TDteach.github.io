# 2026-12-28

## A replay benchmark finds a coverage tradeoff in agent-step credit judgments

*[Counterfactual Ground Truth for Credit Assignment in Agent Trajectories](https://arxiv.org/abs/2612.35807v1)*

Credit signals for agent steps are often assessed indirectly through final task success, leaving open whether they identify what individual actions contributed. [CreditBench](https://arxiv.org/abs/2612.35807v1) addresses that gap by estimating step-level credit from continuations of recorded tool-using runs.

The authors replay recorded model replies through the agent harness up to a selected cut, re-executing tool calls to reconstruct the prefix. The same policy then generates live continuations. Their success rate estimates the value after the prefix; the difference between consecutive prefix values estimates the recorded action’s advantage. That comparison is against actions the **same policy** might have sampled, not against an optimal action.

Counterfactual replay itself is not new: [Causal Agent Replay](https://arxiv.org/abs/2606.08275v1) already describes redrawing an action from the same policy to measure outcome sensitivity. CreditBench’s distinguishing target is the recorded action’s advantage estimated from consecutive prefix values. Its benchmark contains 980 trajectories across three data-work benchmarks and 2,589 labeled steps. Replay was imperfect: 97% of later-cut rollouts reproduced the recorded prefix exactly.

The judge evaluation exposes a practical tradeoff. Given the final outcome, one single-pass judge got the advantage sign right on 77% of decisive steps it labeled confidently, but it committed on only 56% of those steps. Across the tested judges, advantage magnitude was not reliably recovered. When the same judge was given the opposite outcome, its sign accuracy was 25%; without an outcome, it was 65%. These accuracies apply to the steps covered in each condition, not necessarily an identical subset.

The labels have important boundaries. The study uses one harness and policy model, three benchmarks, and binary rewards; it screens trajectories for uncertain success or variable cost. With 16 continuations per cut, only large effects are decisive, and steps after a prefix that fails replay are not labeled.

**A follow-up experiment:** The outcome flip suggests outcome dependence, but a false outcome might instead conflict with the transcript and confuse the judge. On the same replay-labeled steps, compare true, flipped, and withheld outcomes with a control containing comparably implausible but outcome-irrelevant metadata. Report sign changes, accuracy on a shared covered subset, and coverage in each condition. A distinctive effect of flipping the outcome would favor outcome dependence; comparable disruption from irrelevant contradictions would strengthen the confusion explanation. This is a proposed test, not a reported result.

Read it for a concrete replay protocol and an accuracy-versus-coverage result that matters when choosing step-level supervision for agents.

[Abstract; Sections 3, 4, 7 and 8; Tables 1 and 11; Appendix E, Table 12](https://arxiv.org/abs/2612.35807v1) · [Section 2, paragraph 2](https://arxiv.org/abs/2606.08275v1)

## Re-encoding intermediate grids improves composition in a frozen executor

*[When Decodable Grid States Fail to Compose](https://arxiv.org/abs/2612.37803v1)*

On synthetic colored-grid programs, a Transformer receives the correct sequence of operations and must produce the final grid. In the Pair test, which holds out pairs of familiar operation families, its output head reconstructs the entire intermediate grid correctly in 98.2% of trials, but final exact-grid accuracy is 43.5%, averaged over five seeds. Among trials with a correct intermediate readout, 55.9% still end in a wrong final grid. For this executor, a readable state is not necessarily a usable one.

Normally, the shared four-layer model passes each cell’s continuous hidden state directly to the next operation. Tao freezes that model, decodes its intermediate prediction into discrete cell symbols, and passes those symbols through the original input encoder before the next operation. The experiment also re-encodes the correct intermediate grid; weights, instructions, and the number of model calls stay fixed.

On Pair, re-encoding the model’s prediction raises final accuracy to 81.9%; using the correct intermediate grid adds another 1.5 percentage points. The intervention changes position signals, state scale, and information retained after discrete decoding, so it does not isolate which change accounts for the gain.

Separate training experiments test other interfaces. A learned residual MLP adapter that transfers continuous states reaches 77.3% on Pair, compared with 43.5% for direct latent handoff. Differentiable grid feedback reaches 88.2%. Both are trained using final-grid loss without intermediate-grid targets. Thus explicit discrete predictions are not the only reported route to better composition.

Predicted-output feedback itself is not new: Ruiz et al. trained on pre-generated intermediate input–output pairs and fed predictions back at inference, with some task-specific input processing specified manually. On their CFQ MCD1 comparison, iterative decoding scored 32.5% versus 37.1% for seq2seq, both with relative attention radius 8. The present paper’s distinctive test is the frozen executor’s handoff comparison, not a shared-task comparison with that earlier method.

Re-entry has a failure case: on 36 held-out recolor-then-crop tasks, direct handoff scores 2.2%, while both predicted-grid and correct-grid re-entry score 12.2%. The grid results concern supplied programs with complete intermediate grids, not end-to-end program discovery.

For a different executor, the transferable experiment is to freeze its weights and compare direct handoff, re-entry of its prediction, and re-entry of a reference state. Differences among those conditions can guide further tests of prediction errors, interface usability, and downstream operation failures.

Use the frozen-handoff and reference-state comparison to investigate whether a model fails to predict an intermediate result or to use it.

[Sections 3.1–3.3, 4.1–4.2 and 7; Appendix G.4](https://arxiv.org/abs/2612.37803v1) · [§3.1; §4.3 and Table 3](https://arxiv.org/abs/2110.04169v2)

## Certifying agent gains on new environments requires more than task-level progress

*[How Much of Agent-Benchmark Progress Is Certifiable?](https://arxiv.org/abs/2612.36344v1)*

A benchmark gain can support two different claims: improvement on new tasks from familiar environments, or improvement in new environments. The second claim needs evidence across repositories or scenes, not just more tasks within them. Earlier [REUSE](https://arxiv.org/abs/2609.33180v2) certifies adaptive promotions using an independent evaluation set while revealing only promotion decisions to the proposer. This paper instead charges selection in bits and explicitly separates task- and environment-level claims; the guarantees address different settings.

For environment-level evaluation, the paper aggregates paired outcomes within each environment and constructs a product e-value from the resulting differences. Under independent, identically distributed environments and a maximum per-environment loss c, its certificate accepts a uniform gain ε when n log₂(1 + ε/c) reaches b + log₂(1/δ), where n is the number of environments, b the selection charge and δ the error level. A separate worst-case result shows that the selection cost cannot generally be eliminated.

On SWE-bench Verified, the first-to-last record rose 74.8 percentage points. For new tasks, the paper reports a 61.9-point lower bound after charging 15.0 bits for public comparisons. That charge excludes undocumented private variants. For new repositories, the evidence is more constrained: at a 5% error level, 12 repositories permit at most 7.7 bits under the paper’s top-monotone certificate limit without a tighter bound on repository losses. That limit does not rule out assumption-specific analyses.

The preregistered ALFWorld study searched a 16-configuration menu across 72 scenes. All six 7B and 14B runs certified gains and exceeded their bounds on sealed scenes; none of the three 32B runs certified. The study missed its registered target of seven certified runs out of nine. The runs shared a scene pool, and some menu content drew on earlier work on those scenes.

An exploratory resampling analysis held the task budget at 72 while varying scene count: the environment-level certified fraction rose from zero at 12 scenes to 0.65 and 0.71 at 72 scenes for the 7B and 14B agents, respectively. These are resamples of selected configurations, not independent confirmation. For a new evaluation, a useful operation is to compare allocation across environments at a fixed task budget, while reporting the selection menu and the intended generalization target. The certificates also rely on sampling assumptions and do not address contamination.

Use the fixed-task scene-allocation analysis to plan whether an agent evaluation needs more tasks per environment or more distinct environments.

[§3.2–3.3; §4; §5.1; Appendix R, §R.9; §8](https://arxiv.org/abs/2612.36344v1) · [§1, paragraph 3; §2.1, Assumptions 1–2](https://arxiv.org/abs/2609.33180v2)

## A label can identify a task-wide reward procedure in selected wrong-majority cases

*[One Label to Identify, Not to Supervise: Escaping Majority Lock-in in Label-Free Self-Improvement](https://arxiv.org/abs/2612.37014v1)*

A model can agree with itself and still be systematically wrong. For example, it might count both endpoints of every date interval. A prior method, TTRL, samples answers for each prompt, takes the most frequent as a pseudo-label, and rewards matching answers during reinforcement learning. If the majority answer is wrong, that reward can reinforce the error. The new paper formalizes a limit: when two possible truths give a label-free method identical inputs, it cannot guarantee correctness in both worlds.

Diagnose-Then-Repair (DTR) uses a scarce ground-truth label differently. It tests relationships between answers to original and edited problems, using them to filter candidate procedures. A label on a problem where surviving candidates disagree then helps identify which procedure to keep. Once the true procedure is the sole survivor, its answers provide ground-truth rewards across the task family. This requires the true procedure to be among the candidates, the accepted relations to be valid, and identification to succeed. Even an exact reward cannot teach a correct answer that the model never samples.

In a pre-registered comparison, DTR escaped wrong-majority behavior in all 14 selected model-task cells; the vote-reward control remained locked in across them. Escape meant at least 0.90 greedy exact-match accuracy. The study covered 12 open models from 1.7B to 14B, with three runs per cell and 600 evaluation items. Some evaluation items also appeared in training. An offset-adjusted vote matched DTR when errors were constant shifts, but not when they depended on the problem.

In follow-ups using model-written procedures, DTR escaped in six of seven cells; most runs used three labels, including two for verification. On the six cells where DTR escaped, a paired control trained only on DTR’s labelled problems never reached the 0.90 threshold. These results concern short-answer tasks with nameable errors: only 21 of 156 screened cells met the error-cell criteria, and open-ended tasks and training larger reasoning models remain untested.

For a new task, the transferable experiment is to enumerate plausible procedures, choose a labelled example that distinguishes survivors, and compare the resulting rewards against both voting and training on the same labelled examples. Evaluate on held-out problems and check whether the true procedure was available to be identified.

Read it for a testable way to spend a scarce label on selecting a reusable grading procedure, rather than supervising a single example.

[Section 3, §3.2; Section 5, §5.2; Table 1; Section 6, Table 2 caption; Appendix I, §I.3](https://arxiv.org/abs/2612.37014v1) · [Section 2.2, Majority Voting Reward Function; Section 3.1, Implementation Details](https://arxiv.org/abs/2504.16084v3)

## Embedding shortcuts reduce matched-loss training FLOPs in two tested settings

*[Residual Stream Expansion in Practice: Costs, Trade-offs, and Embedding Skip Connections](https://arxiv.org/abs/2612.36000v1)*

Expanding a transformer’s residual stream or giving layers access to earlier outputs can improve model quality, but adds memory, memory-traffic or compute costs that may require substantial engineering to contain. In a [common dense-model comparison](https://arxiv.org/abs/2612.36000v1), Abreu and colleagues study three such methods: mHC, Block Attention Residuals and Gated Residuals. All three improved final validation loss over the baseline at every tested model size through 6B parameters, using 20 training tokens per parameter (TPP) and learning rates tuned by method and size.

The authors also test **Embedding Skip Connections** (ESC): store the normalized token embedding and add it before later layers, using a learned scalar gain for each layer. Earlier work had already provided learned access to the embedding: [DenseFormer](https://arxiv.org/abs/2402.02622v2) mixed it with preceding block representations using learned weights. ESC instead directly adds the embedding as a shortcut.

ESC alone reached the baseline’s final validation loss with approximately 11% fewer training FLOPs in the 6B/20-TPP and 3B/100-TPP settings. That is a training-compute comparison, not a measured wall-clock saving: in a separate 30B benchmark, ESC added 0.4% to training step time.

The shortcut can also accompany expansion. In the reported quality comparisons, two-stream mHC with ESC matched four-stream mHC; the 6B model was not tested in that two-versus-four comparison. In a separate 30B cost benchmark, two-stream mHC plus ESC added 7% step time and 23% peak memory, versus 15% and 38% for four-stream mHC.

Tuning matters: at 3B and 20 TPP, mHC trained at the baseline’s optimal learning rate reached validation loss 2.255, versus 2.200 for the baseline. Most runs used a single seed, and ESC variants received smaller learning-rate sweeps. Overheads depend on implementation and configuration; the cost comparison excludes pipeline parallelism and mixture-of-experts models.

A useful follow-up is to test whether direct access to an early representation can replace part of a more elaborate mechanism. Tune the baseline, shortcut and expanded variants separately; compare them at matched validation loss while recording FLOPs, wall time and peak memory independently; then repeat across seeds before interpreting small differences.

Learn how to test a simple embedding shortcut against residual-stream expansion while separating matched-loss compute from measured time and memory costs.

[Abstract; §4.1; Appendix D, Table 10](https://arxiv.org/abs/2612.36000v1) · [Section 3, DenseFormer](https://arxiv.org/abs/2402.02622v2)
