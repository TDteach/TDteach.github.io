# 2026-12-27

## In a WAM test, label placement restores marked-input success despite near-static future predictions

*[Can Action-Free Vision Mislead World-Action Models?](https://arxiv.org/abs/2612.30659v1)*

World-action models can use video prediction as a training signal for robot policies. Earlier Fast-WAM work already combined video co-training with action inference that does not generate future frames. In its LIBERO comparison, removing video co-training reduced average success from 97.6% to 93.5%. That benefit left open whether misleading future supervision could selectively damage the policy.

Lyu and colleagues test that question by fine-tuning Fast-WAM on LIBERO. They place a magenta square in the upper-left corner of half the demonstration windows and withhold action loss on those marked windows. In the decisive comparison, marked examples receive either their true futures or a static future; the configurations otherwise differ only in those future targets. After 1,000 fine-tuning steps, marked-input success falls from 95.5% with true futures to 0.2% with static futures. Clean success remains comparable: 96.9% and 97.3%, respectively.

The next control holds the total action-label budget at 50% of windows while changing where labels appear. Moving some labels from clean to marked windows raises marked-input success from 0.2% to 96.7%, even though the marked windows retain static future targets. Future probes still show roughly one-tenth of the true motion energy in both the failing model and the label-assisted models. The authors interpret this as a separation between learning the static-future association and expressing it in policy behavior. The tradeoff is that labeling marked windows also removes labels from some clean windows.

The synthetic condition matters: the training marker is fixed in position, so these results do not establish the same effect for natural visual changes. In a real-robot test, the static-target model succeeded on 71.7% of clean trials but failed all 60 marked trials across three tasks; each task and setting had 20 trials. That is evidence of recurrence in those experiments, not broad deployment coverage.

One alternative remains: the restored policy may have learned to ignore the marker, or it may have learned a marker-specific action response. A **proposed follow-up**, not an author experiment, would train on the same scenes paired with two markers and static futures, then label only marker A in one run and only marker B in a mirrored run. Keep the total label budget and clean supervision fixed. Measure success and predicted motion under both markers and on clean inputs. Recovery only for the labeled marker would support a cue-specific explanation; recovery for both would be consistent with broader transfer, though it would not prove the mechanism.

Read for the fixed-budget label-placement control and the separate measurements of future prediction and closed-loop policy success.

[§3.3; §5.1–§5.2, Tables 1–2; §5.6, Table 3](https://arxiv.org/abs/2612.30659v1) · [Figure 1 caption; §3.2; Table 2](https://arxiv.org/abs/2603.16666v2)

## Edited prior answers shift vision-language models’ later counting totals

*[Coherent but Wrong: Internal Incoherence and Transcript Reliance in Vision-Language Models](https://arxiv.org/abs/2612.29826v1)*

An internally consistent count need not be an accurate one. On synthetic scenes with two object types, Qwen3-VL-8B and Qwen3.5-9B achieved near-perfect arithmetic coherence when asked for component counts and then a total in one conversation. Yet 40% and 27%, respectively, of their shared-context answers were coherent but wrong; these are not overall error rates. The total sometimes became more accurate and sometimes less accurate as it tracked the component answers.

To test dependence on prior text, Gupta records a clean counting conversation and replays it with one earlier assistant count changed, keeping the image fixed. A follow-up re-asks the component count or requests a total. The strict reliance measure checks whether the answer changes from the clean run to the value predicted by the edited transcript. It excludes trials where that prediction coincides with the clean prediction or with ground truth.

After a **+2 edit**, the five tested open models produced the corrupted component’s predicted total in 37–82% of eligible trials, using bf16 inference. For re-asking the edited type after a ±2 change, strict reliance ranged from 15% to 97%. By comparison, when the original answer remained visible and the same value was presented as a user claim, models explicitly repeated it in 0 of 3,215 trials.

Role and framing also mattered. In tests with Qwen3-VL and LLaVA-OneVision, the same false value in the final position was trusted more with an assistant tag than a user tag in seven of eight comparisons; the authors caution that framing matters too. For Qwen3-VL’s derived totals on synthetic scenes, strict reliance rose from 46% for 4–8 objects to 84% for 9–13 and 94% for 14–20, pooling ±2 edits. The gradient persisted when clean totals were separated by correctness.

The related [VisualSwap study](https://arxiv.org/abs/2605.15864v2) instead changes the image after an earlier reasoning trace and tests whether the answer reflects the new image. The two interventions therefore probe different dependencies.

For an evaluation, replay an earlier answer with a controlled edit, score accuracy separately from consistency, and compare role-matched conditions. Record answer probabilities as well: the exact-match measure can miss influence when the selected answer stays unchanged. The evidence is behavioral and centered on counting; it does not establish the internal computation or prove the model ignores the image. This brief relies on textual descriptions and extracted tables, not visual inspection of the figures.

Use the replay-and-edit probe to test whether a multimodal model’s consistent total depends on its earlier answer, while measuring accuracy separately.

[Sections 5, 8–9 and 12; Tables 3–5; Appendix Table 7](https://arxiv.org/abs/2612.29826v1) · [Abstract; §3.3](https://arxiv.org/abs/2605.15864v2)

## Placebo tests calibrate reasoning-step selection for test-time branching

*[Did That Step Matter? Placebo-Controlled Discovery of Pivotal Steps in Language Model Reasoning](https://arxiv.org/abs/2612.38375v1)*

Selective test-time search needs to decide where to branch a reasoning trace. With few probes, the usual plug-in divergence between answer histograms can be positive even when changing the step has no effect. Greater answer diversity increases that bias, making inconsequential checkpoints look important.

Intervention-and-continuation analysis was already used in [*Thought Anchors*](https://arxiv.org/abs/2506.19143v4): its selected MATH analysis replaced sentences with semantically different alternatives and compared final-answer distributions, using 100 rollouts per sentence. [*Placebo*](https://arxiv.org/abs/2612.38375v1) instead uses short, answer-producing probes to select checkpoints for branching.

At each checkpoint, Placebo compares continuations of the original step with continuations after a compatible alternative. Its unbiased kernel discrepancy has expectation zero when the two answer distributions are equal, though an individual estimate need not be zero. The method pools the answers and compares the observed discrepancy with placebo splits that relabel them into two arms. This gives a finite-sample permutation p-value under null exchangeability. Benjamini–Hochberg selection chooses checkpoints across the trace; if none are selected, the budget goes to fresh samples.

On 10,000 constructed null checkpoints, made by splitting ten probes from the same prefix into groups of five, Placebo rejected 4.7% at the nominal 5% level. The tested plug-in JSD threshold, tuned on development data, rejected 18.9%. This measures false alarms on the constructed nulls, not on every possible intervention.

In a three-seed benchmark with a Qwen2.5-7B-Instruct generator and a Qwen2.5-14B-Instruct verifier, Placebo averaged 79.9% across MATH-500, 500 GSM8K examples, 500 Blocksworld problems and 164 HumanEval problems, versus 79.0% for plug-in JSD; HumanEval used pass@1. Under a 32K 7B-equivalent-token budget per problem, Placebo used 17.6K versus 18.9K tokens and 1.7 versus 3.0 branches per trace. Its paired gain over plug-in JSD was 0.9 percentage points, with a 95% interval of 0.2 to 1.7. The interval for its 0.5-point gain over unbiased MMD with a fixed top three was −0.1 to 1.1, leaving that accuracy advantage uncertain.

The test depends on the proposed alternative: paraphrases can produce a null result even if a better alternative exists. It also measures changes in short-probe answers, which can differ from changes in final answers. For a new search policy, a useful experiment would construct same-prefix nulls and compare against an unbiased fixed-top-k selector at matched total token budgets, including probing costs.

Learn how to calibrate branch-point selection against same-prefix nulls, and why the comparison with an unbiased fixed-top-k selector matters.

[Abstract; §3.2; §5.2–5.3 and Tables 1 and 6; Limitations](https://arxiv.org/abs/2612.38375v1) · [Abstract; §§2.1, 2.3 and 3.2](https://arxiv.org/abs/2506.19143v4)

## SOLO trains agents on corrupted interaction logs and improves WebShop navigation transfer

*[SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions](https://arxiv.org/abs/2612.31328v1)*

Online RL for agents depends on environments that reproduce the workflows being trained on; the SOLO authors identify building and running those environments as a bottleneck. SOLO turns recorded agent interactions into a different training signal. It replaces selected actions or observations with plausible alternatives and rewards the policy for identifying those changes in a single response. Because the labels come from the replacements, this on-policy training task needs no environment rollout. [SOLO, abstract](https://arxiv.org/abs/2612.31328v1)

Replacement detection itself predates SOLO: ELECTRA trained a text discriminator to identify generated token replacements at each position. SOLO instead applies replacement detection to agent trajectories and trains a policy with on-policy RL. The papers address different settings and do not provide a matched performance comparison. [ELECTRA, Section 2](https://arxiv.org/abs/2003.10555v1)

The most informative result is a transfer–retention trade-off. With Qwen-3.5-9B trained on human WebShop shopping trajectories, SOLO achieved 66.8% pass@1 on 420 new goal-conditioned navigation targets, versus 35.8% for behavior cloning plus world modeling (BC+WM) and 0.0% for behavior cloning (BC). On the original shopping task, however, BC+WM reached 50.5% pass@1 versus SOLO’s 40.5%. The main comparison uses different trajectory subsets: SOLO trains on successes and failures, while BC and BC+WM imitate successful trajectories only. [SOLO, Table 1 and Appendix A.2](https://arxiv.org/abs/2612.31328v1)

A separate SOLO ablation makes the data choice consequential: training on all trajectories rather than successes alone gave shopping pass@1 of 40.5% versus 36.3%, and navigation pass@1 of 66.8% versus 64.2%. WebShop results average three trials per task, and the supplied evidence does not report uncertainty intervals for these comparisons. The authors also caution that their results do not establish a causal link between optimizing SOLO’s self-supervised reward and downstream performance. [SOLO, Section 3.3 and Appendix B.1](https://arxiv.org/abs/2612.31328v1)

For a follow-up, use the corruption task as a way to extract supervision from interaction logs, but compare methods with matched access to trajectory subsets and training budgets. Measure both the original task and held-out goals: the WebShop results show why either measurement alone would give an incomplete picture.

Read it for a concrete trajectory-corruption objective and a WebShop example where transfer and original-task performance favor different methods.

[Abstract; §3.1, Table 1; §3.3, Figure 7 discussion; Experiments, benchmarks; Appendices A.2 and B.1](https://arxiv.org/abs/2612.31328v1) · [Section 2, paragraph 2; Equations 3–7](https://arxiv.org/abs/2003.10555v1)

## DiffAR trades encoder refresh frequency against quality while retaining autoregressive token emission

*[DiffAR: Intra-Block Autoregressive Decoding for Efficient Diffusion Language Models](https://arxiv.org/abs/2612.30417v1)*

Masked diffusion models can predict positions in parallel, but the [DiffAR](https://arxiv.org/abs/2612.30417v1) authors identify a quality problem when a step emits multiple tokens. Their design moves parallelism into representation computation: a bidirectional encoder represents masked blocks, while a causal decoder emits tokens left to right. Training combines denoising with clean-stream next-token supervision.

A refresh stride, *k*, controls how many emitted tokens reuse an encoder representation before it is recomputed. The same checkpoint can therefore be evaluated with frequent refreshes or with more reuse. Encoder–decoder separation itself is not new: [E2D2](https://arxiv.org/abs/2510.22852v1) already amortizes encoding across repeated decoder denoising calls. The documented difference is DiffAR’s left-to-right token emission and selectable refresh stride; the supplied results are not a matched speed comparison between the papers.

The most informative stride comparison comes from the midtrained 16B DiffAR checkpoint. With greedy generation of up to 256 new tokens, refreshing every eight rather than every 64 tokens raised GSM8K eight-shot exact match from 49.20 to 64.29 and MBPP three-shot pass@1 from 38.60 to 44.20. The eight-token stride used eight times fewer encoder passes than refreshing every token, but did not fully recover token-refresh scores across both tasks. Encoder-pass counts alone do not establish an end-to-end latency improvement.

Measured throughput is clearest at 1B: with batch size one, greedy decoding of 2,048 tokens from a four-token prompt, and KV caching for both models, block-refresh DiffAR achieved 81.78 tokens/s versus GPT-1B’s 41.51, or 1.97×. The same refresh mode scored 51.74 versus 51.79 on the six-task average. The 16B system has only an unoptimized prototype speed measurement, so the 1B speedup should not be projected to that scale.

In a 1B ablation trained on 100B FineWeb-Edu tokens and evaluated with token refresh, adding clean-stream next-token supervision was the only tested change that pushed the six-task average above GPT-1B. The best reported setting scored 53.48 versus 51.79, while held-out sampled-stream negative log-likelihood remained 1.3% higher. Comparisons match training tokens, not training FLOPs; the authors estimate roughly twice the AR training compute, and each model size comes from a single run.

For a transferable experiment, sweep refresh stride on the same checkpoint and report task-level quality alongside encoder passes, end-to-end latency and training FLOPs. That separates a useful representation-reuse mechanism from claims about overall efficiency.

Read §5.5 and Table 4 to see how refresh frequency changes reasoning and code scores within one 16B checkpoint, then use the limitations to frame an efficiency experiment.

[§2.4; §5.2; §5.5, Table 4; §5.7, Table 5; §6.1; Appendix E.1, Table 12](https://arxiv.org/abs/2612.30417v1) · [Section 3, Efficient Encoder-Decoder Diffusion](https://arxiv.org/abs/2510.22852v1)
