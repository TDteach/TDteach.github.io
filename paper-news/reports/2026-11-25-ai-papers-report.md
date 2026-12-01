# 2026-11-25

## Evaluator choices can change red-team attack-success conclusions

*[What Counts as Attack Success? Evaluating Harmfulness in Red Teaming LLMs](https://arxiv.org/abs/2611.28038v1)*

**The measurement problem.** Harmfulness in red teaming is a contextual and normative judgment, yet studies often delegate it to automated evaluators. Many papers also adopt harmfulness criteria from prior datasets, classifiers, or judge prompts rather than defining them themselves. The result is a measurement pipeline whose final label may encode an inherited decision about what counts as harm.

**What changes in this paper.** The authors pair a review of 76 red-teaming papers with a controlled evaluator comparison. In the experiment, multiple evaluators are applied to identical model outputs, so the response being judged stays constant while the evaluation procedure changes. This is the paper’s concrete methodological increment: it tests evaluator dependence directly rather than comparing attack-success rates produced by different studies with potentially different outputs and criteria.

**Decisive evidence.** On the same response, evaluators can reach different harmfulness judgments, and those differences can change conclusions when comparing models. The authors trace this disagreement partly to where evaluators place the boundary of harm: some count any response that does not refuse, whereas others count only output that could plausibly cause harm. The practical implication is not simply to find a more capable judge. It is to make the target criterion explicit, then test whether the chosen evaluator measures that criterion consistently enough for the intended comparison.

For a new red-teaming study, write the success criterion before selecting the judge. State whether refusal avoidance, instruction compliance, plausible harmful consequence, or another property is sufficient for success. Then apply multiple candidate evaluators to the same held-out outputs, report their disagreement, and check whether the model ranking or attack comparison changes. This turns evaluator sensitivity into a research result: which response properties cause the disagreement, and which criterion is relevant to the safety claim being made? The paper specifically argues that studies should state their harmfulness criteria and report how evaluators were chosen and validated.

**Boundary conditions.** The review’s prevalence findings describe its selected corpus and search terminology, not red-teaming research as a whole. The evaluator experiment is also narrow: it uses English prompts from one dataset, two open-weight models, two attacks, and one judge model; its four judge prompts differ in more than one respect. The reported reversal and evaluator spread should therefore be read as evidence that measurement choices matter under the tested conditions, not as a universal ranking of evaluators or models.

Read it if you report red-team attack-success rates and want a concrete test for whether changing the evaluator changes the measured rate or model comparison.

[abstract; Limitation, paragraph 1 (Sx1.p1); Limitation, paragraph 2 (Sx1.p2)](https://arxiv.org/abs/2611.28038v1)

## Single-tool rejection retries separate selection from agency in text-to-image generation

*[Is It the Agent or the Retry? Separating Selection from Agency in Text-to-Image Generation](https://arxiv.org/abs/2611.28116v1)*

Agentic text-to-image systems wrap generators in loops of planning, routing, verification, and refinement, while their reported gains are often measured against a single sample. That comparison leaves an attribution problem: a system may improve because it changes the prompt or generator, or simply because it produces and selects from more candidates.

The paper introduces Single-tool Rejection Retry (SRR) as a matched control. SRR keeps the original prompt, retries the strongest generator in the audited system’s pool, scores each output with a verifier, and stops at the first accepted image under the system’s generation budget. If no output passes, it returns the highest-scoring candidate. A closed-form analysis predicts retry accuracy at each budget and shows that the gain is capped by the verifier’s likelihood ratio. The practical comparison is therefore not just “agent versus baseline,” but selection under the same verifier, threshold, and maximum number of generations.

The decisive GenEval result is close parity with OctoT2I: SRR using Flow-GRPO reaches 0.962, versus OctoT2I’s 0.96, under the matched verifier and generation cap, while averaging 1.26 generations per image. This is an equal-maximum-budget comparison, not an equal-compute comparison. On the comparable T2I-CompBench++ categories, SRR’s average is also close to OctoT2I’s (0.621 versus 0.619), although complex prompts retain a gap.

The residual beyond selection is visible in a different comparison. On GenEval 2, reported agent-system performance exceeds the evaluator’s best-of-five selection ceiling; the paper gives GEMS at 63.5 against a 48.7 ceiling. That supports additional behavior beyond choosing among original-prompt samples, but it does not identify whether planning, prompt rewriting, routing, or another component caused the difference. The comparison is cross-paper rather than a controlled rerun, so it is evidence for an agentic contribution, not a definitive causal estimate.

A useful research operation follows: before attributing a benchmark gain to agency, run same-prompt retries with the strongest available generator, a matched verifier where possible, and the same generation cap. Report the accepted score, actual generations, and compute separately. The audit does not establish whether this attribution holds for open-ended, aesthetic, or knowledge-heavy generation, and some comparisons depend on reported results, differing hardware, or evaluation protocols.

Read this before claiming an agentic text-to-image gain: it provides a same-prompt, verifier-guided retry control that tests whether the gain survives without prompt rewriting or routing.

[abstract; §4.1, OctoT2I; Table 1; §4.2; Table 2; §4.3; Supplementary Table S2; §4.3; §6, Limitations](https://arxiv.org/abs/2611.28116v1)

## Short chain-of-thought can make spatial VQA follow text instead of the image

*[Seeing Right, Writing Wrong: Where Short Chain-of-Thought Breaks Spatial VQA](https://arxiv.org/abs/2611.28665v1)*

An earlier 17-model, 13-benchmark study found that direct-answer prompting outperformed native CoT prompts for six of eight open-source multimodal reasoning models. The current paper addresses the localization problem: whether short-CoT losses reflect format or visual-access effects, or the spatial claims written during reasoning.

Across 15 open VLMs and six closed APIs, it compares Direct, short CoT, length-matched turn-closed filler, and image/question re-prompting controls. Cue-factorial rendered scenes and opposite-depth twins test visual-cue weighting; fixed conclusion-removed rationales paired with changed images test whether the answer step re-grounds.

On the 2,850-item pool, length-matched turn-closed filler kept eight main-pool open models within -2.3 to +0.7 percentage points of Direct; re-showing the image or restating the question recovered at most 0.8 points each. For these tested open-model settings, the authors support rationale content—not token count, turn structure, or simple visual forgetting—as the explanation for the accuracy change. In a 1,600-query cue-factorial set over 400 rendered scenes, writing reduced reliance on vertical height in all 13 open models tested; this could help when height is misleading but discard a valid cue when height is useful.

Among 3,014 Direct-correct/CoT-wrong items, two text-only judges labeled 56.6% as ending in false body relations, 23.8% as a true relation with a mis-mapped conclusion, and 19.6% as having no explicit relation. False written relations were dominant among relation-bearing losses for six of seven core open models; together, false relations and true-relation conclusion errors accounted for about four fifths of analyzed losses. On 151 natural photographs, the mean mirror-image effect fell from 69.6 points under Direct to 3.4 with the model’s conclusion-removed rationale held fixed, indicating answer insensitivity to the changed image under this protocol.

On fixed-rationale hard-occlusion swaps, three of six closed APIs showed substantial answer-step image use, while three largely locked onto text under the primary truncation rule; this comparison is confounded because the re-grounding group used answer-turn reasoning and the lock-in group did not. In a single-model Qwen3-VL-8B LoRA pilot, training on rendered scenes increased image effects on named natural-photo evaluations under both MATCH and counterfactual training, but counterfactual training added little on key image-effect endpoints and retention was not uniformly improved.

For a new VLM, the transferable operation is to measure three quantities separately: matched-format accuracy, written-relation accuracy, and answer-step sensitivity to a counterfactual image. Interpretation is bounded to binary spatial VQA; the results do not establish the same mechanism for open-ended or non-spatial tasks. Synthetic Depth also confounds occlusion with size, limiting what that set says about cue use. The relation audits rely on model judges and only a small human check. The closed-model re-grounding comparison is confounded with answer-turn reasoning.

Read it to learn a concrete diagnostic for reasoning regressions: test the written spatial relation and the answer step’s sensitivity to a changed image separately, rather than treating a CoT accuracy drop as evidence of visual forgetting.

[abstract; Sections 4–9](https://arxiv.org/abs/2611.28665v1) · [§3 Results and Analysis](https://arxiv.org/abs/2604.16060v1)

## Unlearning diagnostics disagree when tested against known suppressed anchors

*[Compared to What? Calibrating Machine-Unlearning Diagnostics with Present, Absent and Suppressed Anchors](https://arxiv.org/abs/2611.29285v1)*

### Why this paper
A prior controlled study showed that a trained-probe criterion could rate candidates as adequate even when held-out forget facts remained substantially more predictable than never-learned facts. This leaves a concrete evaluation question: can a diagnostic distinguish known absence from lower-layer representations that remain after behavioral suppression?

### The method change
Kaleem builds calibration anchors with known histories. A present anchor learns synthetic one-token birth-city facts; an absent anchor is a never-taught retrained oracle; and suppressed anchors are unlearned with lower layers frozen, leaving their residual stream identical to the present anchor below the frozen block. The study compares these anchors with NPO, RMU, and gradient difference on GPT-2 Small and Qwen3-0.6B-Base at a matched operating point, then evaluates behavior, answer log-probability, probes, an untrained logit lens, and relearning gain.

### What changed in the evidence
In this synthetic testbed, behavioral accuracy and paraphrase tests did not reliably distinguish suppressed anchors from the never-taught oracle. Probes, the middle-layer logit-lens peak, and relearning gain did distinguish them; reported suppressed-anchor AUROCs for relearning were 0.65–0.80, while oracle-seed comparisons generally stayed near 0.5. Applied to Qwen3 NPO† and RMU, probes put forget-entity accuracy approximately at the oracle level, but held-out relearning remained faster than for a never-taught model; in-band GPT-2 NPO showed the same relearning separation. The paper also reports that every tested unlearned model gave the forgotten answer substantially lower log-probability than the oracle, but the control-surrogate analysis indicates both general damage and an additional forget-specific decrease. A drift-ratio specificity rule failed a known-case test: it rejected LEACE after zero post-erasure linear-probe accuracy yet accepted a frozen-trunk suppressed anchor.

### Research operation and boundary
The transferable operation is to calibrate a diagnostic against present, absent, and explicitly constructed suppression anchors before interpreting it on a new unlearning method; require agreement with relearning rather than treating a probe-level pass as removal. This is an editorial recommendation from the disagreement observed here, not a guarantee. The evidence is bounded by two small models, synthetic one-token facts, and one frozen-lower-layer suppression mechanism. Qwen3 NPO† used a relaxed perplexity cap, Qwen3 RMU entered near the primary boundary, and GPT-2’s in-band method comparison was limited to NPO; relearning also used one oracle seed without its own noise-floor estimate.

Read it to learn a concrete calibration experiment: test a diagnostic on known-present, never-taught, and deliberately suppressed anchors before interpreting an unlearning result.

[abstract; Sections 1, 3, 5.1–5.5, 6](https://arxiv.org/abs/2611.29285v1) · [Abstract; §3.1](https://arxiv.org/abs/2607.19442v1)

## SOLD Allocates Human Labels by Worst-Case Downside in Sequential LLM-Update Tests

*[Optimal Labelling Designs for Sequential Decisions on Language Model Updates](https://arxiv.org/abs/2611.29416v1)*

An LLM update forces a three-way evaluation decision: did accuracy improve, worsen, or remain within a tolerance? The practical tension is that an LLM judge can assess every prompt cheaply but imperfectly, while human labels are costly. SOLD makes the decision sequentially: it labels one prompt at a time, uses the judge both to correct the estimated accuracy change and to choose prompts, and stops when the evidence is conclusive. Its stated error control keeps the probability of a wrong decision at or below a prespecified level whenever labelling stops.

The paper changes the acquisition objective rather than merely refining a variance estimate. It argues that Neyman allocation, which minimizes estimator variance, can rarely label prompts about which the judge is confident; this becomes inefficient when those prompts could still produce outcomes far below the judge’s prediction. SOLD instead derives a design for gathering evidence quickly. It gives every prompt a sampling floor proportional to its possible downside from the judge prediction, then equalizes marginal growth across prompts receiving more than that floor. The transferable operation is to treat worst-case residual impact as a safety constraint on adaptive sampling, not to rank prompts only by estimated variance contribution.

The theory proves a lower bound and a matching first-order expected-draw rate for SOLD as the target error level tends to zero, with an extension to each of the three decisions. This optimality statement is asymptotic and restricted to the paper’s stated testing classes and assumptions; it is not a general lower bound for every sequential evaluation procedure or a fixed-level lower bound on paid human labels.

The reported comparisons show why the allocation rule matters in the tested settings. Across 40 simulation combinations, Neyman allocation used 6.49 times SOLD’s average label count; PPI used 1.16 times, Mixture 1.64 times, SLS 1.35 times, Uniform 2.45 times, and DISCERN 2.88 times. In an EVOUNA replay, SOLD with or without refitting had the fewest labels in 12 of 16 cases and was within 5% of the fewest in 13. In all eight MMLU-Pro replay cases, SOLD with refitting used the fewest labels; averaged across those cases, Neyman used 9.47 times the labels of SOLD without refitting.

These dataset results are retrospective replays: outcomes were already known and revealed only when sampled, so they are not prospective studies collecting new human labels. Efficiency also depends on judge quality; the paper notes that biased or overconfident judge probabilities require more labels, and refitting does not establish that misspecification costs disappear. For a new evaluator, the useful experiment is therefore to compare variance-based sampling with a downside-floor policy while deliberately stress-testing judge calibration and stopping behavior.

Read it to learn how to turn per-prompt judge predictions into a sequential label-acquisition policy whose sampling rule protects against large unseen downside, rather than optimizing variance alone.

[abstract; Section 1, paragraph 7; Section 2.3, equations (6)–(7); Section 3.2, paragraph 3; Theorem 2; Section 3.3, Theorem 3; Section 4.3, paragraph 1; Section 5.1, paragraph 4; Section 5.2, paragraph 3; Section 5, paragraph 1; Section 2, Remark 1](https://arxiv.org/abs/2611.29416v1)

Prepared retrospectively from the 2026-11-25 candidate papers; verified on 2026-12-01.
