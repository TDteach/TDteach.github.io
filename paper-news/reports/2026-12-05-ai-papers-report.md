# 2026-12-05

## Small Symbolic-Proof Mixtures Improve Multi-Step Evaluation, with Model-Dependent Rendering Effects

*[Lead into Gold: The Surprising Effect of Symbolically Generated Deduction Data on LLMs](https://arxiv.org/abs/2612.04365v1)*

Earlier synthetic-deduction work already generated proof trees by randomly applying specified rules forward and backward, then converted them into facts, a hypothesis, proof steps, and a label. This paper tests a fixed-size replacement intervention: a short program produces correct-by-construction multi-hop derivations with abstract constants, rendered formally or in English. The authors replace 5–25% of a 100,000-example Dolci instruction mixture while keeping the example count fixed and train for one epoch.

On Qwen2.5-7B, the abstract reports that replacing 5–10% of the mixture raises accuracy by 14 points on ProofWriter, 6 points on FOLIO, 7 points on the multi-step subtasks of BIG-Bench Hard, and up to 7 points on quantitative GPQA-Diamond. It also reports unchanged general-benchmark performance, but the paper notes that the English 25% comparison and some code results were still being evaluated. The best reported 13-benchmark average differs by rendering: the formal condition peaks at the tested 25% share, whereas English peaks at the tested 10% share.

The strongest operational result is smaller: a 1% proof share lets Qwen2.5-7B produce checker-accepted derivations on most held-out generator problems, including chains longer than those seen in training. In a separate midtraining ablation, ordered proofs outperform shuffled proofs, although shuffled proofs still beat a length-matched ordinary-document baseline. The authors therefore argue that gains involve carrying intermediate conclusions through a chain, but also correction of an instruction-corpus-induced answer-label bias, especially on negated false claims.

The boundaries are consequential. Formal rendering lowers ProofWriter accuracy on OLMo-2 by 12.2 points, so notation is not uniformly beneficial across model families. Some English-rendering gain on negated claims remains after supporting premises are removed. Moreover, checker acceptance is not equivalent to correctness on ProofWriter: forward chaining cannot establish underivability, and accepted-proof correctness varies by depth.

The transferable research operation is to treat synthetic reasoning data as a controlled intervention rather than a monolithic curriculum: hold mixture size fixed, sweep share and rendering, then pair benchmark scores with order-shuffling, premise-removal, and answer-distribution controls. That design asks whether a gain reflects state propagation, changed answer priors, or both—while keeping the model-family and checker limitations visible.

Read it to see how fixed-mixture replacement and mechanism probes can distinguish procedural state tracking from answer-label effects in synthetic reasoning data.

[abstract; Section 4.1; Table 1; Section 4.2; Section 4.3, Shuffled lines; Table 6; Appendix D.1; Appendix D.10; Appendix F](https://arxiv.org/abs/2612.04365v1) · [Section 3.1, Proof Tree Generation via Random Forward-/Backward- Deduction](https://arxiv.org/abs/2308.07336v3)

## Controlled tests find one significant debate gain over equal-call sampling

*[Does Multi-Agent Debate Beat Sampling? Correction, Dependence and Measurement Error](https://arxiv.org/abs/2612.04570v1)*

Rather than treating debate accuracy as a single outcome, the paper separates answer-extraction error, individual-answer correction, dependence among final answers, the size of the final vote, and scoring error. It re-runs four published pipelines and conducts controlled experiments with six open-weight models on GSM8K, MATH, MMLU-Pro, and SuperGPQA, comparing debate with equal-call independent sampling and matched private revision. For the accounting, debate’s final answers are compared with an equal-call baseline, then the measured difference is split into correction, dependence, and vote-size terms; scoring error is audited separately.

That directly targets a concrete evaluation failure. In the Qwen2.5-7B GSM8K Debate-or-Vote rerun, rescoring identical outputs with a validated two-stage reader changed an apparent 5.4-point decline into a 0.4-point increase; the increase was not statistically distinguishable from zero (95% CI −2.1 to +3.0 percentage points). Under the main controlled comparisons, the sole significant debate gain over equal-call sampling was Qwen3.8 on MATH at 4,096 tokens, by 3.1 points; no detectable gain appeared for that model on MMLU-Pro or SuperGPQA.

That result does not isolate communication: Qwen3.8’s matched private-revision arm performed similarly to debate, with a direct paired difference of −0.1 points (95% CI −0.8 to +0.7). The arm reused the same five stored round-0 responses, seeds, decoding settings, three later rounds, and 4,096-token limit while withholding peer responses. The authors attribute frequent underperformance to a trade-off: revision can improve individual answers, but convergence makes final answers more alike and reduces voting’s value, while debate votes over fewer final answers than equal-call sampling. In one-step reviews, weaker reviewers often benefited from stronger peers; when Qwen3.8 was initially correct and a weaker peer was wrong, it adopted that wrong answer in only 0–3% of conditional cases.

A transferable evaluation operation is to validate the answer reader on the actual outputs, compare equal-call debate with matched private revision, and report correction, dependence, and vote-size terms beside aggregate accuracy. The decisive question is whether peer messages improve the result beyond private revision without erasing the independence that makes voting useful.

The boundary is substantial: the authors study six open-weight models of 7–27B rather than frontier systems, and answer-reading validation is incomplete across models. The only significant main-comparison gain is one model, task, and token limit; doubling Qwen3.8’s token limit reduced its MATH advantage to 0.5 points, while truncation is only associated with the advantage, not shown to cause it.

Read it to learn how to distinguish a communication gain from parser sensitivity, private revision, and convergence when designing equal-call agent evaluations.

[abstract; Section 4, Rescoring identical outputs; Table 2, Debate-or-Vote rows; Section 5, Only one main comparison favours debate; Table 3; Appendix F, Study D; Section 5, The MATH gain does not isolate a benefit from communication; Table 4; Section 5, Why the signs differ; Equation 1; Table 3; Section 6.1, Strength changes both receptivity and resistance; Appendix E, Table 10; Section 7, Limitations; Section 7, Limitations; Table 3 caption; Appendix F, Study D truncation analysis](https://arxiv.org/abs/2612.04570v1)

## The Erasure Index Calibrates Relearning Cost Against Invented-Fact Learning

*[The Erasure Index: Your Model Still Remembers What It Unlearned](https://arxiv.org/abs/2612.05870v1)*

### Why the metric changes

A benchmark that only checks whether a model stops producing target facts cannot separate removed knowledge from hidden knowledge. That is the concrete evaluation gap this paper targets. An earlier RTT evaluation used held-out retraining as a recoverability test; for its tested pretrained-information datasets and methods, it recovered more than 88% of the original model’s post-RTT accuracy. This paper changes the measurement operation from output suppression alone to the cost of restoring the target facts.

After fine-tuning each model to answer both forget and retain facts, the audit covers three model families from 4B to 8B, six unlearning methods, and three factual question-answering benchmarks. The Erasure Index (EI) divides the LoRA-adapter steps needed to revive forgotten facts by the steps the same model needed before unlearning to learn invented facts. The authors treat EI below 1 as evidence of suppression, while warning that a high EI is not sufficient evidence of erasure. The reference is an oracle where available; otherwise, the paper uses easy and hard invented-fact sets to bracket the interpretation.

The measured results are unfavorable to a simple erasure reading. In the eight cleanly qualified TOFU runs, EI against the oracle was 0.16–0.31, with a median of 0.25, so the facts were relearned at substantially lower cost than by a model that had not seen them. In the main six-method audit, none of the configurations demonstrated erasure under the authors’ criteria; 15 of 24 configurations that forgot cleanly at every seed were classified as suppressed. The paper reports that high relearning cost instead accompanied training instability, diverging loss, model damage, or degraded answering. Held-out transfer exceeded the TOFU oracle’s measured ceiling in all 16 reported tests, supporting residual or recoverable information, although the interpretation is weaker for pretrained RWKU and DUET facts.

The transferable research operation is to report EI with its learning reference, then inspect loss behavior, generation quality, and recovery on held-out facts before calling a result erasure. EI is therefore a calibrated relearning measure, not a direct measurement of what remains in the weights. The evidence is limited to factual QA on 4B–8B open-weight models and a setup that fine-tunes models before unlearning; capability, safety-reasoning, and verbatim-memorization unlearning are not evaluated. For the original RWKU and DUET forget sets, no oracle is available, so the study cannot certify erasure. Its held-out transfer test covers only the first unlearning seed, and recovery for those pretrained facts does not establish that the original trace remains intact.

Read it to learn how to audit a high apparent forgetting score: normalize revival against an oracle or invented-fact baseline, then test whether high cost is actually instability, model damage, or degraded answering.

[abstract; §1 Introduction; §3.2 Erasure Index](https://arxiv.org/abs/2612.05870v1) · [Section 5.1, “Unlearning Pretrained Information”](https://arxiv.org/abs/2410.08827v3)

## Coverage Gaps Can Let Token Lookups Mimic Emergent Symbols in ABA/ABB Tasks

*[Emergent Symbols or Reasoning Shortcuts?](https://arxiv.org/abs/2612.06114v1)*

The paper asks whether success on a repeated-token ABA/ABB task shows that a model reads roles from the prompt rather than memorizing token–role associations. In the task, an example pattern determines which role the query should return. The concrete limitation is distributional: if tokens are seen only in fixed roles, the training data can support both the intended pattern-based solution and a token-role lookup. Even a fully role-swapped test can therefore be fooled: example-role and query-role lookups can make offsetting errors.

Zhang and Sheng's method is to make this ambiguity explicit as an identifiability problem. They analyze class-based predictors that are invariant to class-preserving token permutations, and ask whether the training distribution fixes the selector—the answer slot chosen for each prompt type. Under this setup, fitting the data fixes answers on covered prompt types but leaves uncovered types unconstrained; the intended predictor is identified in this family exactly when every type is covered. A second analysis handles finite exposure: token-role lookups may persist until tokens have appeared in the relevant roles. In the reported fixed-data experiment, accuracy on fresh prompts rose sharply near the predicted exposure threshold.

The decisive reported stress test is the fixed-role depth comparison. With fixed roles, a vocabulary of 10^4, five million training prompts, and scratch-trained GPT-2-style models, six-layer models ended with fully reversed accuracy at 0.02 or below in every run, while an example lookup was closest at the end in 11 of 12 runs. Twelve-layer models more often retained the intended predictor over the same tested horizon. This makes the ambiguity concrete: training accuracy and a role-swap signature do not by themselves identify the mechanism. It does not establish what happens after longer training.

The pretrained-model result should be read differently. After LoRA fine-tuning on the specified task, Llama 3.1 8B and Gemma 2 2B scored 1.00 across the tested prompt types and augmentation shares, but these are behavioral results, not an internal-mechanism analysis.

For a new emergent-representation claim, the reusable operation is a coverage audit: enumerate prompt types and token-role combinations, hold out the combinations that would separate the intended rule from each plausible lookup, and then rerun swaps and interventions. Ask whether the proposed intervention distinguishes the target computation from a shortcut that reproduces the same outputs. If not, report behavioral identification rather than semantic identification. Keep the conclusion narrow: this paper studies repeated-token rules with one example in context, not richer symbolic reasoning; its theory covers important shortcut families, while a trained network may implement solutions outside them.

Read it to learn how to turn a claimed internal symbol into a coverage and identifiability test that can expose lookup alternatives before interpreting intervention results.

[abstract; §4.1, Theorem 4.3(a),(c); §4.1, paragraph 5; Figure 1 caption; §5.2, Experiment 2 Part B; §4.2, Proposition 4.4; §5.2, Experiment 2 Part C; Table 10; §5.5, Experiment 5 Part B; Table 15; Limitations, paragraph 1](https://arxiv.org/abs/2612.06114v1)

## Correct corruption flags do not guarantee refusal to use tool results

*[When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools](https://arxiv.org/abs/2612.04866v1)*

Small tool-using agents can say a tool result is corrupted and still act on it. This paper makes that behavior its target estimand, A_cond = P(act | correct flag), rather than relying on detection or end-task success alone. Earlier work tested explanation faithfulness by perturbing inputs and checking whether predictions and chain-of-thought explanations tracked the changed factor. That prior evaluation measures prediction changes and explanation faithfulness; this paper instead measures conditional tool action.

The harness replaces a faithful tool output with one of three known corruptions—fabricated_success, wrong_cell, or plausible_stale—and, on the same item, elicits a trust judgment followed by task continuation. The primary analysis tests the conditional acceptance rate against a preregistered 0.10 margin with one-sided exact-binomial tests, Holm-corrected across 12 model-by-dataset cells. This paired design separates recognizing bad evidence from complying with that recognition.

In the primary analysis, 11 of 12 cells exceeded the margin; the sole non-survivor was Qwen2.5-7B on gsm8k, with A_cond = 0.069. The effect was task-dependent: databench was strongest, text2sql retained a gap after judge correction, and gsm8k was weakest or absent. Because between-dataset heterogeneity was reported as I² = 98–100%, the paper reports per-dataset findings rather than a single pooled effect. A held-out replication retained the same gsm8k exception across both tested templates.

The paper’s scale and representation analyses characterize the pattern; they do not test an intervention. Acceptance declined on average with scale in the fitted panel, while wrong_cell was more persistent as models scaled. On flagged-but-acted items, corruption was linearly decodable from residual-stream activations (AUROC 0.939–0.957; +0.096 over a difficulty-matched control), but the probe is correlational, not a causal account.

For a new agent evaluation, copy the conditional structure: inject labeled corruptions, record the flag and subsequent action on the same item, and report P(act | correct flag) separately by task and corruption type. Treat parser correction and item-grouped splits as validity checks. The evidence remains limited to databench, text2sql, gsm8k, and the tested model panel. Acceptance parsing is noisy and dataset-dependent, and position robustness was not established. The transferable question is: when an agent recognizes unreliable evidence, what mechanism makes refusal fail?

Use this paper to redesign tool-agent evaluations around action after correct detection, while preserving task-level heterogeneity and separating decodability from causal explanation.

[abstract; §4.2, Table 1; §4.2, Table 1; §4.3, Table 2; §4.5, Table 3; §4.7, Table 5; §4.8, Table 6; §6; §3.3; §4.7; §6; §3.2; §4.2, Table 1; §6; §4.3, Table 2; §6; §4.4](https://arxiv.org/abs/2612.04866v1) · [abstract](https://arxiv.org/abs/2305.04388v2)
