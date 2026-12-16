# 2026-12-12

## Tested resume-screening audit conclusions change under alternative evaluation designs

*[Are Evaluation Outcomes Artifacts of Design Choices? Lessons from Audit Studies of Generative AI Resume Screening](https://arxiv.org/abs/2612.15599v1)*

Generative-AI resume-screening audits can ask the same broad question yet disagree. In the authors’ annotations of 40 papers, gender-bias findings ranged from general preference for women or men to stereotype-linked preferences, no significant difference, and no discernible pattern; racial-bias annotations also pointed in different directions. That is the concrete limitation this paper targets: one audit result, considered in isolation, does not show how its conclusion behaves under other reasonable designs.

The authors turn that problem into retrospective sensitivity analysis. They organize evaluation variation into 46 dimensions across 10 modules. The detailed inventory covered 12 evaluations from 9 papers with sufficient code or data. They then recombined compatible choices from prior papers into 762 counterfactual configurations across three gender-bias task designs, using six models; task designs and their outcome metrics were not pooled as directly comparable outcomes. Each configuration was compared with a reproduced GPT-4o-mini setting under its task’s own conclusion rule.

Under tested alternatives, conclusion changes were common: 80.6% (154/191) for Yin, 52.5% for Wang, and 37.7% for Armstrong. The Yin rate excludes the reproduced configuration and uses selection-rate classification with the four-fifths threshold. In a 25-run identical-configuration noise-floor check, none of the three reproduced task designs changed conclusion, supporting the authors’ attribution of tested changes to design choices rather than random-seed variation. For unseen configurations in Yin, under the reported five-fold cross-validation, OLS with two-way interactions achieved mean held-out R² of 0.779 (SD=0.052); the best reported models reached 0.602 on Wang and 0.300 on Armstrong.

The transferable operation is to treat an audit conclusion as a design-space outcome: enumerate dimensions, bundle interdependent choices, recombine compatible values, define the conclusion rule, and run an identical-configuration seed check. Then hold out configurations and ask whether design choices predict outcomes, not merely whether one configuration crosses a fairness threshold.

The scope matters. The 46-dimension inventory is broader than the subset varied experimentally because of budget. Most original models in the studies had been deprecated, so substitute models were used rather than exact historical reproductions. The counterfactual evidence is restricted to gender-bias resume-screening designs in three task formulations; it does not directly establish the same sensitivity for racial-bias outcomes or other evaluation domains. None of the 40 papers tested real-world deployment, so the corpus simulates screening rather than deployed hiring systems. The paper therefore demonstrates sensitivity in this testbed, not for all evaluations.

Read it to learn how to turn a single LLM audit into a bounded design-space sensitivity analysis, while seeing the conditions under which its strongest fragility and predictability results do—and do not—apply.

[abstract; §1 Table 1; §3.2; abstract; §4.2; Appendix Table 10; abstract; §5.1; Appendix A.1.5; abstract; §6 Limitations; abstract; §7 Conclusion](https://arxiv.org/abs/2612.15599v1)

## Adaptive selection and independent evaluation certify trade-off curves without monotone likelihood ratios

*[$f$-Differential Privacy Auditing without Distributional Assumptions](https://arxiv.org/abs/2612.15603v1)*

Threshold audits can miss part of the evidence in a privacy audit: a one-sided threshold sweep recovers the full trade-off curve exactly only when the likelihood ratio is monotone in the score order; otherwise, optimal rejection regions may be unions of disjoint intervals. The monotonicity condition is a property of the chosen score, not of the mechanism. A second failure is statistical: in the paper’s narrow-spike example, fitting a parametric GDP curve to one operating point makes the fitted curve fall below the true trade-off curve away from that point, so the converted bound overstates leakage.

The proposed change is to separate discovery from certification. With independent i.i.d. samples from P and Q, the auditor splits data into selection and evaluation sets; selection proposes K rejection regions, while evaluation data supply error-rate bounds. Simultaneous one-sided Clopper–Pearson bounds, adjusted by a union bound over 4K tests, are convexified into a high-confidence upper bound on the entire trade-off function, which yields lower bounds on privacy loss. The procedure assumes neither monotone likelihood ratios, smooth densities, nor a parametric trade-off family.

The paper is careful about novelty: independent selection and evaluation of a single rejection region is acknowledged as prior work; the stated advance is certifying a nested family and the resulting full trade-off bound. Full-curve confidence bands are also not new in the supplied comparison: a prior paper obtains simultaneous bands by inverting a corrected witness-set test, with an assumption-free upper bound and an attainability-dependent lower bound.

Under the paper’s narrow-spike setup, with 10^5 samples per distribution, δ=10^-3, and γ=0.05, the proposed method reports a high-confidence ε lower bound of 3.26, close to the stated truth of 3.4210. The same table reports 0.36 for thresholding and 1.44 and 1.89 for fixed-bin audits with 15 and 100 bins. In the same-mean Gaussian example, the method reports ε=3.945 versus 3.068 for the threshold sweep; its AUC and TPR are point estimates without confidence guarantees.

The certificate is batch-based, and its stated setup uses independent samples from the two score distributions. A concrete operation to borrow is therefore: freeze the evaluation split before adaptive region search, record K and the 4K adjustment, and test whether non-monotone regions matter before trusting a threshold audit.

Read it for a concrete statistical design pattern: adaptively search for informative rejection regions, then reserve independent data for simultaneous certification when thresholding or parametric curve fitting may miss the relevant evidence.

[abstract; Section 3, certified adaptive auditing (S3.p1–p2); Theorem 4 (S3.E1)](https://arxiv.org/abs/2612.15603v1) · [§4.4, Corollary 4.1](https://arxiv.org/abs/2605.10774v1)

## One LLM quantization pipeline exposes rerun noise in autonomous accept rules

*[Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation](https://arxiv.org/abs/2612.15967v1)*

Autonomous research loops can keep a change because a single reported number improves. This paper tests whether that rule can see an effect through rerun variability, using ρ, the ratio between the effect being hunted and the standard deviation of re-executing the same code. The authors re-executed each of 16 conditions 30 times under a pinned evaluation environment: 480 runs and 7,680 logged hyperparameter trials.

Scores were recorded before and after 4-bit quantization. The authors used repeated-quantization and calibration-order controls to investigate where variability enters, and tested whether validation loss tracked benchmark accuracy. They also replayed candidate-acceptance rules on observed runs rather than evaluating only a proposed formula.

Before 4-bit quantization, replicate SD was 0.09–0.32 accuracy points; after quantization, the reported metric varied by 0.21–0.89. Repeated quantization of the same trained models produced variability comparable to the across-run variability, consistent with the quantizer adding noise of its own. The calibration-order control made a model’s weights reproducible when fixed, but did not detectably remove between-model score variation. The targeted optimizer effect was not detected in this replication: the inverse-variance pooled estimate was 0.00 ± 0.07 accuracy points at 95% confidence, with a reported pooled effect-to-noise bound of ρ ≤ 0.13. The search objective, validation loss, was not a dependable proxy for benchmark accuracy in this experiment: the pooled association was weak, and its direction varied substantially by task.

In the replay, best-of-one accepted 45.8% of null candidates. Repeatedly peeking at a one-sided Welch test also exceeded the nominal 5% false-accept rate, reaching 11.4%. The plug-in e-process did not retain its apparent error control at longer horizons: its false-accept rate rose to 14.9% at 32 runs and 28.0% at 128 runs. The tested information-clock e-process had low power for a half-standard-deviation effect at this horizon, despite controlling false accepts in the reported replay; the fixed-sample Welch test had higher power while using five candidate runs. The reported powers were 1.9% and 18.0%, respectively.

The operational recommendation is to estimate rerun variation on the exact artifact being scored, then replay the intended accept rule against null runs before trusting gains. The measured noise levels and optimizer result come from a single pipeline configuration and should not be assumed to transfer to other models, quantizers, or evaluation setups. The study does not directly measure the noise floor of the named autoresearch system. Its replay treats proposals as independent, so it does not establish stream-wide error control when an agent’s proposals depend on previously accepted changes. Thirty replicates still leave some condition-level standard-deviation intervals wide, so the precise noise floor is uncertain in at least one condition.

Read it to learn a concrete protocol for calibrating rerun noise before an autonomous loop accepts a change, and to see the power cost of an anytime-valid rule.

[abstract; §5 and Table 2, PDF p.6; §8, PDF p.8](https://arxiv.org/abs/2612.15967v1)

## Evaluation Criteria Can Reorder Checkpoints and Change Rubric-Conditioned Outputs

*[When the Gain Is in the Ruler: Criteria, Sampling, and Models: Quantifying Measurement Sensitivity in Post-Training and Agent Evaluation](https://arxiv.org/abs/2612.16742v1)*

A prior tool-calling audit reported an 18.9-percentage-point spread across 23 LiveMCPBench reruns, but that experiment combined changes in agent trajectories with stochastic key-point generation and judging; it therefore measured total pipeline variability, not judge-only variance. This paper changes the experimental design by treating the scoring criterion as an experimental variable alongside the model and training process.

In its scoring test, the authors rescored the same cached outputs offline under four cumulative strictness levels, with no inference rerun, then compared criterion shifts with checkpoint spread. Changing scoring strictness alone produced 570 one-way incorrect-to-correct flips across the 14 runs; for the base model, L0-to-L3 increased hits from 127 to 168, while checkpoint variation at a fixed level spanned only 0–4 items and rankings changed. The result is a concrete ruler-versus-checkpoint comparison on identical outputs, rather than a comparison confounded by new generations.

The audit also reconstructs model identity from per-call execution logs. Correcting model attribution using per-call execution logs reversed the inferred internal winner: the mixed-LoRA checkpoint scored 88.2% versus 70.0% for the base model. This is an operational lesson for agent evaluation: preserve execution-level provenance before interpreting a leaderboard or post-training comparison.

The abstract additionally reports a training-side effect: two LoRA adapters differing only in the rubric version behind their supervision disagreed on 74.8% of held-out items versus 4.6% for a seed change. A useful replication would therefore version the criterion as a treatment: freeze outputs, replay alternative scoring rules, and separately train on alternative label rubrics before attributing changes to the model recipe. The paper proposes reporting three reference layers—programmatic facts, a versioned silver standard, and multi-family agreement—to keep those effects visible.

Interpretation has hard boundaries. Most results come from one confidential production system, limiting independent verification and transfer to other tasks. Because expert_signatures = 0, all internal metrics quantify agreement with silver standards or deterministic programmatic checks rather than human ground-truth accuracy. The GRPO result is a within-trajectory observation-window sensitivity finding, not an estimate of training variance or a controlled comparison of RL recipes.

Read it to learn a concrete cached-output test for separating scoring-rule effects from checkpoint effects before attributing a post-training gain to the model.

[abstract; Section 4.2, Magnitude Comparison and Checkpoint Reordering; Section 5, Mechanism 2: Label- and Attribution-Artifacts; Section 10, Limitations; Section 6.4, Methodological Scope and Limitations](https://arxiv.org/abs/2612.16742v1) · [§4.4, paragraph 3; Appendix A.2](https://arxiv.org/abs/2607.02577v1)

## Probe Hygiene shows that defensible pipeline choices can reverse a probe conclusion

*[Probe Hygiene: Same Hidden States, Opposite Probe Conclusions](https://arxiv.org/abs/2612.16903v1)*

# Probe Hygiene shows that defensible pipeline choices can reverse a probe conclusion

Linear probes are widely used to argue that a language model's hidden states encode a target property, but a favorable held-out score also depends on the evaluation pipeline around those states.

The paper introduces Probe Hygiene, a three-stage audit based on paired prompt interventions, nested configuration selection, and strong text- and output-based baselines. The concrete limitation it targets is that semantic grouping can reduce item leakage without removing a template shortcut: semantic grouping reduced item leakage but did not remove the planted template shortcut; paired label-balanced prompt reversal reduced target accuracy to near zero in the controlled tasks.

In its controlled reasoning benchmark and repurposed TruthfulQA audit, paired label-balanced shifts reduced target accuracy from 0.76–0.97 to at most 0.009; these are audit results, not original TruthfulQA results.

On claim-only FEVER with Llama-3.1-8B, changing only the inner validation aggregation rule reversed the one-shift-minus-ID-only locked-test hard-accuracy effect from -1.74 points to +1.56 points on identical outer folds, while AUROC ordering stayed unchanged. Across five additional frozen fold assignments, Llama's locked-test effect was positive in four assignments, while its plain-prompt effect was negative in all five. These five repeats are descriptive split-sensitivity evidence, not confidence intervals.

The robustness verdict was sensitive to activation readout in the FEVER factorial; the authors caution that the relatively small mean-claim effect does not make that readout intrinsically robust. With the stronger fully nested text-and-output baseline, activation scores add little or negative AUROC on the unseen prompt, while balanced accuracy declines; the activation increment is metric- and prompt-dependent.

The paper therefore supports conditional recoverability on claim-only FEVER, but distinguishes this from stable environment robustness or evidence that activations identify a unique semantic construct. For a new probe study, the transferable operation is to keep prompt interventions, selection, readout, and output-based baselines as separate audit dimensions rather than compressing them into one score.

The boundary is important: the experiments cover three benchmarks and five open models, while the causal diagnostics use narrow true/false proxies; they do not establish broad construct validity or open-ended behavioral control. The inner-four-fold result is a post-audit sensitivity analysis, not an independent confirmation of the historical result. Reported intervals condition on realized folds and fitted pipelines; they do not quantify full algorithm-level uncertainty. The authors also did not perform a full selection-matched permutation analysis.

Read this to learn a concrete pre-publication check for whether a probe result survives defensible changes to prompts, selection rules, readouts, and non-activation baselines.

[abstract](https://arxiv.org/abs/2612.16903v1)

Prepared retrospectively from the 2026-12-12 candidate papers; verified on 2026-12-16.
