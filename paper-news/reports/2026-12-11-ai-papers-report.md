# 2026-12-11

## Stopped-Sum Links RLVR Prompt Weight to Expected Rollout Compute Under Explicit Assumptions

*[Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR](https://arxiv.org/abs/2612.14065v1)*

Reward-dependent rollout selection can change the prompt weighting implied by an RLVR update, so this paper treats sampling as part of objective analysis rather than merely data collection. Earlier objective analysis already mapped binary-reward, reward-count-dependent estimators to prompt-level objective transforms and discussed rejection sampling and GRPO. It did not provide an experimentally grounded choice of objective or a practical recommendation. ([arxiv:2510.13651v1](https://arxiv.org/abs/2510.13651v1), abstract; Section 7, paragraph 1)

The paper’s concrete change is **stopped-sum**: sample rollout chunks until both binary reward outcomes appear or a cap is reached, retain all sampled rollouts, and sum their gradient contributions with a predictable baseline. Under the stated on-policy estimator assumptions, the expected number of collected rollouts equals the prompt’s expected-gradient weight. With single-rollout chunks and no cap, stopped-sum induces the objective `logit(p) − p`; a finite cap limits emphasis on prompts with extreme success probabilities. ([arxiv:2612.14065v1](https://arxiv.org/abs/2612.14065v1), abstract; Introduction [Sx1.p4])

The analysis also clarifies a common interpretation of refill: under binary rewards and group-mean centering, dynamic refill preserves relative prompt weights up to a global scaling factor, although intermediate-difficulty prompts are retained more often. Separately, for the specified fixed-size estimator class—fixed rollout count, binary rewards, reward-measurable coefficients, and a rich policy family—the exactly realizable prompt weights are polynomials of degree at most `n−1`. That boundary rules out exact realization of the paper’s uncapped logarithmic and log-odds-family weights with such fixed-size estimators. ([arxiv:2612.14065v1](https://arxiv.org/abs/2612.14065v1), abstract; Theorem 3 [Thmtheorem3]; scope and extensions [Sx13.SSx1.SSSx1.Px8])

The empirical signal is positive but attribution-sensitive. In the reported GSM8K-trained Qwen2.5-Math-1.5B experiment, a hard-cap stopped-sum run reached 0.463 pass@1 on MATH500 versus 0.382 for GRPO and improved pass@1 on all four sufficiently powered competition benchmarks at a matched generated-rollout budget; the learning-rate schedules were not matched. The control instead attributes most validation/test and benchmark pass@1 gains to the predictable keep-all baseline, with a smaller stopping-associated increment and no significant pooled pass@32 difference between stopped-sum and fixed-EMA. ([arxiv:2612.14065v1](https://arxiv.org/abs/2612.14065v1), Experiments, benchmark results [Sx5.SSx2.p5]; benchmark table [Sx5.T3]; schedule note [Sx9.SSx4.SSSx1.Px2]; Experiments, ablation results [Sx5.SSx2.SSS0.Px2.p1])

The theorem should not be read as a guarantee for the deployed update: training samples with temperature and top-p/top-k truncation but differentiates the untempered policy, while the deployed loss also normalizes by rollout count and sequence length. For research practice, use the paper as an estimator-audit template: compute both selection frequency and conditional gradient contributions, then run a predictable-baseline control before crediting adaptive stopping for a benchmark gain. ([arxiv:2612.14065v1](https://arxiv.org/abs/2612.14065v1), Appendix G.8, “Sampler versus differentiated policy” and “What is not exact for the deployed update” [Sx13.SSx9.SSSx1.Px4; Sx13.SSx9.SSSx1.Px2])

Read it to learn how to audit whether a refill or stopping rule changes prompt weighting before attributing an RLVR gain to adaptive sampling.

[abstract; Introduction \[Sx1.p4\]; Theorem 3 \[Thmtheorem3\]; scope and extensions \[Sx13.SSx1.SSSx1.Px8\]; Experiments, benchmark results \[Sx5.SSx2.p5\]; benchmark table \[Sx5.T3\]; schedule note \[Sx9.SSx4.SSSx1.Px2\]; Experiments, ablation results \[Sx5.SSx2.SSS0.Px2.p1\]; Appendix C.6, “Reading” \[Sx9.SSx5.SSSx1.Px4\]; Appendix G.8, “Sampler versus differentiated policy” and “What is not exact for the deployed update” \[Sx13.SSx9.SSSx1.Px4; Sx13.SSx9.SSSx1.Px2\]](https://arxiv.org/abs/2612.14065v1) · [abstract; Section 7, paragraph 1](https://arxiv.org/abs/2510.13651v1)

## ProofKV makes complete evidence chains the unit of KV-budgeted QA compression

*[ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA](https://arxiv.org/abs/2612.14415v1)*

## What changes

The paper frames a failure in token-, chunk-, or head-wise compression: multi-hop questions can require every link of an evidence chain. On MuSiQue, its reported SnapKV result retained 90.5% of gold-evidence tokens but produced 14.3 F1 because no cache held a complete chain.

ProofKV instead reads a document once into a reusable evidence index, composes question-specific evidence chains with a small scorer, and prefills the decoder only over chains that fit a KV-byte budget. This is a narrower change than general long-context compression: it treats complete proofs, rather than independently high-scoring spans, as the selection unit for structured-evidence QA.

## Evidence

On a held-out MuSiQue selector test of 500 questions with an exact 512-token budget, ProofKV retained a complete gold chain for 46.0% of questions, versus 27.0% when the same scorer ranked spans independently. Across five tasks, two 7B decoders, exact 128/256/512-token caps, and 1,380 paired observations, the same-scorer comparison reported a 13.32 F1 gain for composing chains instead of ranking spans independently. Against LLMLingua-2, with exactly the same retained-token count for every example, the reported gain was 19.33 F1.

An equal-byte intervention supports the proposed mechanism: removing one chain link while holding the token budget fixed reduced answer F1 by 10.6–15.6 points across the reported MuSiQue, HotpotQA, and 2WikiMultiHopQA evaluations.

## Deployment boundary

The method is scoped to structured-evidence workloads; the paper leaves multilingual documents, tables, summarization, free-form generation, code, and larger decoders for future work. Reuse is also conditional: reported cold end-to-end ratios range from 0.71× to 0.99×, with break-even from the second query, under one H100 and one vLLM configuration. Selecting a complete chain does not guarantee correct generation: the paper documents a case where the decoder misread a selected gold chain. Chain composition therefore remains scorer-limited; the authors attribute 26.2 of the 33.4 percentage-point gap to the oracle to under-scored links or start/end spans excluded by search gates.

## Research operation

For a replication, keep the scorer, decoder, and byte cap fixed while changing only the selection unit; report complete-chain retention alongside answer F1, then remove one link at equal bytes. This separates evidence coverage from generation errors and tests whether completeness transfers beyond the paper’s structured-evidence setting.

Read it to study a concrete compression-unit intervention: same-scorer controls and equal-byte link removal test whether complete evidence chains, rather than individually relevant spans, preserve multi-hop QA under a strict KV budget.

[abstract; Section 6.1, paragraph 1; Appendix E.1, Table 14; Section 6.2, paragraph 2; Appendix G.6, Table 29; Section 6.4, paragraph 1; Appendix F.2, Table 20; Limitations, paragraph 1; Limitations, paragraph 2; Appendix K.1, Table 42; Appendix F.5, Table 24, example 2; Section 6.1, paragraph beginning “Where the remaining headroom is”; Table 2](https://arxiv.org/abs/2612.14415v1)

## TOFU forgetting verdicts can reverse when the evaluator reads fewer authors

*[Same Checkpoint, Different Verdict: An Audit of How Forgetting Is Evaluated](https://arxiv.org/abs/2612.14433v1)*

Unlearning benchmark verdicts can depend on evaluation size even when the checkpoint and evaluator are unchanged. On TOFU’s released NPO checkpoint, the official KS-based Forget Quality test fails on all 20 forget authors but passes on 189 of the 190 two-author panels; the full evaluation reads 400 questions, whereas each two-author panel reads 40.

The audit compares author subsets and decomposes the 1%-to-10% Forget Quality gap into evaluation size, author composition, and checkpoint differences. In nested-split experiments, evaluation size explains most or more than all of the gap for every tested method at the reported model scales; the authors report the same pattern with another author roster and Phi-1.5. Across 398 public TOFU checkpoints, smaller panels often pass checkpoints rejected at full size, while checkpoints passing at full size do not fail on most two-author panels.

The authors attribute this direction to the decision rule: treating a non-significant difference test as a pass makes a smaller evaluation provide less evidence against forgetting. Their replacement requires positive evidence of equivalence. For TOFU, it fixes a distance margin at the full-size pass line, bounds distance over the whole author roster by exact calculation or author-level bootstrap, compares each author with ranges from never-trained controls, checks whether the model generates forgotten names, and returns “not enough evidence” when the evidence cannot decide.

The calibration changes the practical meaning of small evaluations. On reported known-ground-truth controls, the rule gives no verdict for two-author evaluations and has a distance-bound error of at most 3.2% at full size; the separate per-author and name checks catch the tested question–answer-trained controls. Only three of the 74 TOFU checkpoints that pass the benchmark test pass the proposed rule under its primary settings, but the accepted count varies from 3 to 153 across tested margins and reference ranges.

The reusable research operation is to predeclare an equivalence margin, resample the meaningful unit of variation—here, authors—calibrate against positive and negative controls, and allow abstention. The boundary is important: the rule covers only tested benchmark outputs and knowledge represented by its positive controls, not resistance to relearning, internal probing, or rephrased questions. At full size, the remaining control-model errors came from models that learned forget authors from prose biographies rather than question–answer pairs.

Read this to learn how to audit any benchmark that turns a non-significant difference into a success claim: vary evaluation size, calibrate against known controls, and report “not enough evidence” instead of forcing a verdict.

[abstract](https://arxiv.org/abs/2612.14433v1)

## CRT Factorization Predicts Fourier Streams in Grokked One-Layer Transformers

*[The Factorization Was the Circuit: Chinese Remainder Theorem in Transformers](https://arxiv.org/abs/2612.14046v1)*

Earlier work on modular exponentiation reported that reciprocal operand sampling substantially improved test accuracy over uniform sampling, while activation-patched final-layer decoder heads matched the full model at 70% on a tested regular-exponentiation subset. The current paper changes the mechanistic target: it uses the task’s algebra to predict internal components before reading the weights, then tests those predictions with causal interventions.

In its reported sweep, 25 of 40 trained one-layer models grokked; the mechanistic analysis focuses on a smaller selected set of grokked models. For a primitive root `g`, the model rewrites the answer as `g^γ`, with `γ = log_g(a) · b mod q` and `q = p − 1`. Factoring `q` into pairwise-coprime prime powers `m_i` predicts separate Fourier bands for the residues `γ mod m_i`. The authors test this decomposition with MLP-band ablations, band-restricted readouts, and causal activation or rotation interventions. The unembedding then recombines the stream residues into the answer token.

Keeping only the union of the predicted CRT bands preserved joint accuracy at 0.966–1.000 across the nine analyzed models, whereas a randomly initialized control achieved 0.003–0.018. Conversely, removing a component’s band generally disrupted that component’s decode while leaving other components near their majority baselines, although the effect was not uniform across every seed and component. For prime streams, rotating a fitted operand circle changed the stream product as predicted in the displayed tests. For prime-power streams, order-specific ablations supported a filtration in which higher-order characters carry higher-level residue information.

In the analyzed models, these interventions support a circuit in which CRT streams carry separate residues and the unembedding recombines them. Stream independence is approximate, not an exact invariant: Appendix Q reports ablation, patching, and entanglement exceptions, including interactions between the mod-5 and mod-13 streams for `p = 131`, seed 67. Linear-probe accessibility is also insufficient evidence of causal use: the mod-2 residue is readable before the MLP, but the causal test indicates that the MLP still computes it. The scope remains narrow—one training recipe, models no wider than 512, and a small set of training trajectories—and the paper does not analyze query-key routing or resolve the computation inside prime-power streams.

For a researcher, the reusable operation is to derive intervention targets from task algebra, test necessity with ablation, sufficiency with subspace restriction, and counterfactual behavior with patching or rotation; treat probes as leads rather than causal conclusions.

It demonstrates a concrete workflow for turning a task’s algebra into falsifiable intervention targets, while documenting where apparent stream independence and probe evidence fail.

[abstract; Introduction, PDF p. 2; The CRT Decomposition §3.2, PDF p. 3; Introduction, PDF p. 1; Setup, PDF p. 3; Appendix B, PDF p. 14; Appendix L, PDF p. 22; Causal Interventions §5.5, PDF p. 6; Causal Interventions §5.5, PDF p. 5; Appendix Q, PDF pp. 27–28; Inside a Stream §6.4, PDF p. 8; Appendix V, PDF pp. 37–38; Inside a Prime Power §7, PDF p. 9; Appendix S, PDF pp. 30–32; Appendix Q, PDF p. 28; Appendix J, PDF p. 21; Discussion and Conclusion, PDF p. 10](https://arxiv.org/abs/2612.14046v1) · [§4, Table 1; §4, Figure 3 caption; activation-patching text in §4](https://arxiv.org/abs/2506.23679v2)

## PESTO Trains Research Guidance on Paper-Derived Decisions and Tests Transfer Through Implemented Proposals

*[Training LLMs to Guide Research by Studying AI Research Papers](https://arxiv.org/abs/2612.15445v1)*

Open-ended research guidance has a supervision bottleneck: feedback from an idea, method, or experiment is hard to attribute to one decision; direct rewards for intermediate decisions can become prescriptive; and reliable feedback is expensive. Earlier rubric-reward work showed a narrower result: in an ML expert comparison, annotations preferred the fine-tuned model’s plans in 70.0% of cases, but that was a judged-preference result, not an implementation-success measure.

PESTO changes the unit of supervision. It decomposes scientific papers into connected decisions—finding literature gaps, proposing methods, designing experiments, and interpreting results—and turns them into shorter-horizon tasks with criterion-level rubric rewards. The paper describes a 27B-parameter model trained with SFT followed by RL on paper-derived tasks. Its training tasks do not require executing proposed research; implementation and evaluation are used to test transfer into more open-ended settings.

The scale and matched evaluations are substantial. The paper-derived dataset contains 336,840 question-rubric records spanning 10,596 papers, with a separate held-out ICLR evaluation set. On 3,964 held-out ICLR 2026 question variants, Qwen3.6-27B’s mean rubric score rose from 41.02% to 54.02% after SFT plus rubric-guided RL, while the matched PaperGym-data RL baseline reached 48.75%. On selected local-guidance tasks, PESTO improved mean implemented-proposal scores on six of seven task families and maximum scores on all seven. In a fixed-objective GRPO task, mean executed-proposal accuracy increased from 38.23% to 45.80%; the best-proposal gain was smaller, reaching 48.4% versus 47.6% for the base model.

The transfer evidence remains conditional. Two NatureBench tasks stayed below their paper-reported references even at PESTO’s best score. A 100-question rubric audit met its joint validity-and-discrimination criteria on 71 questions, so rubric scores are useful but incomplete proxies for research quality. The authors also do not isolate which data-construction or rubric components are necessary or optimal, and report that the full-scale RL run took about two weeks on 16 GPU nodes. The practical research operation is therefore to pair cheap, decision-specific paper supervision with a pre-specified execution test, keeping rubric gains separate from implemented outcomes and published-reference comparisons.

Read this to assess whether paper-derived rubric supervision transfers from cheap question scoring to implemented research proposals, and to see exactly where that inference weakens.

[abstract](https://arxiv.org/abs/2612.15445v1) · [Section 3.3, paragraph 2; Section 4.1, paragraph 1](https://arxiv.org/abs/2512.23707v1)
