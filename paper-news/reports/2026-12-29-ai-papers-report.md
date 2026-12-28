# 2026-12-29

## High internal AUROC masks weak census-weighted malaria rankings in Liberia

*[Open-Data Malaria Risk Estimation Without Surveillance Data: An End-to-End Pipeline and Validation Framework for Data-Scarce Settings, Applied to Liberia](https://arxiv.org/abs/2612.37074v1)*

Liberia has no publicly available monthly county malaria incidence, so Timothy Belekollie and Emmanuel J. Dorley construct the labels their models are trained and tested against. Their experiment asks whether high internal scores survive an independent check of geographic risk rankings.

The panel covers 15 counties and 96 months, from 2016 through 2023. The authors distribute WHO national annual incidence across counties in two ways: using rural-weighted census population, or using mean county parasite prevalence from 2009 and 2011 surveys. Both targets distribute incidence across months using rainfall seasonality; rainfall also enters the predictors. This shared information means internal scores can partly reflect recovery of the label-construction procedure.

On their respective constructed test targets, the census-weighted and survey-anchored XGBoost models achieved AUROCs of 0.994 and 0.982. Yet their county rankings differed against held-out surveys. For average 2022–2023 predictions, the census-weighted model’s Spearman correlations with 2016 and 2022 prevalence were 0.19 and −0.37; the survey-anchored model’s were 0.73 (p = 0.002) and 0.49 (p = 0.062), respectively. The earlier survey anchor alone correlated 0.75 with 2016 prevalence, so the model is not shown to improve on that input for the 2016 spatial comparison.

A seasonal-naive baseline that repeats each county’s training-period monthly mean achieved AUROC 1.000 on both constructed targets; outbreak thresholds were fixed at each target’s training-set 75th percentile. The authors interpret this result as indicating that classification primarily reflects seasonality, rather than independently demonstrated outbreak-prediction skill.

The external outcome is child parasite prevalence, an imperfect measure of transmission, not observed incidence, and the rankings cover only 15 counties. The 2016 survey also predates the 2022–2023 prediction period. These comparisons cannot establish outbreak timing; the authors identify monthly county health-management data as essential before operational use.

One plausible explanation is that early prevalence patterns persist and the model inherits them, rather than extracting additional geographic signal from climate. That is a hypothesis, not a demonstrated mechanism. A discriminating follow-up, proposed here, would obtain observed monthly county incidence and compare model rankings with an anchor-only control across the same subsequent period and counties. Separately, it would compare outbreak-timing forecasts with a seasonal-naive control. Rank correlation and event-detection performance would test spatial and temporal value separately.

See how an anchor-only control and an external survey check can reveal what a model adds beyond its constructed labels.

[Abstract; Sections III-B–III-E, V-A–V-B, VI-B, VI-E](https://arxiv.org/abs/2612.37074v1)

## BF16 storage reduced forgetting in tested LLM fine-tuning comparisons

*[Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning](https://arxiv.org/abs/2612.39602v1)*

An [earlier self-distillation fine-tuning study](https://arxiv.org/abs/2601.19897v2) reported Science Q&A prior-benchmark averages of 64.5 for SDFT and 53.4 for supervised fine-tuning (SFT), versus 65.5 for the base model. In its experiments, SDFT cost approximately 2.5 times the FLOPs of SFT. That makes it useful to ask whether an implementation choice can change retention without changing the training algorithm.

In the [new study](https://arxiv.org/abs/2612.39602v1), Nahum and Maalouf fine-tune Qwen2.5-7B-Instruct on Science Q&A or Countdown using AdamW. They compare BF16 with FP32 storage for trained weights, gradients and optimizer states together, while keeping forward and backward computation in BF16. Forgetting is the point loss on the average of six prior-skill benchmarks.

In one full-SFT Science Q&A setting, BF16 storage lost 1.36 points on that average versus 10.94 with FP32. New-task accuracies were 69.6% and 69.0%, respectively, with no detected difference. The comparison used a learning rate of 5×10⁻⁵, batch size 32 and two seeds; its 9.58-point forgetting gap had an interval of [8.34, 10.83] over benchmark items, not training seeds. Across all 16 tested full-SFT comparisons matched by task, learning rate, batch size and seed, BF16 forgot less.

Precision also affected a method comparison. In a separate Science Q&A setting, switching from FP32 to BF16 reduced forgetting by 11.79 points for SFT and 11.76 for SDFT; the observed SFT–SDFT differences did not establish an advantage for either method. The earlier SDFT study is not a matched comparison, and the supplied record does not establish whether precision explains its reported advantage.

The authors suggest that BF16 rounding may discard small weight updates. An [earlier analysis](https://arxiv.org/abs/2010.06192v2) studied cancellation of sufficiently small updates under nearest rounding and specific mathematical assumptions. In the new study, BF16 storage was associated with fewer net-changed weights, but the experiments do not establish that update restriction caused the retention effect. Because all three storage quantities changed together, their individual contributions remain unknown.

The evidence covers one model, two tasks, AdamW and one to three seeds per setting. For a follow-up, log each storage precision, vary the three quantities separately across learning rates, and repeat across seeds while measuring both new-task accuracy and retention.

Use the matched Science Q&A comparison to design a fine-tuning study that separates storage precision from the choice of training method.

[Sections 4.1–4.2, 5 and 6; Appendix A.4](https://arxiv.org/abs/2612.39602v1) · [Appendix B, Table 5, Science Q&A rows; §5, Computational Costs](https://arxiv.org/abs/2601.19897v2) · [Section 3.1, Theorem 1 and Equation (1); proof in Appendix A.1](https://arxiv.org/abs/2010.06192v2)

## Rerunning full agent investigations calibrates a randomized-trial test

*[Agent-Agnostic Inference](https://arxiv.org/abs/2612.30056v1)*

An AI agent analyzing a study can choose different hypotheses and methods across runs, making its reported p-values potentially unreliable for a researcher’s prespecified question. In [Agent-Agnostic Inference](https://arxiv.org/abs/2612.30056v1), Wang and colleagues propose testing that question by recalibrating the entire investigation, rather than relying on the agent’s internal analysis.

For a randomized experiment, the researcher fixes the agent, prompt and report-scoring rule in advance. Under the sharp no-effect null, the procedure holds outcomes and covariates fixed, draws new treatment assignments from the experimental design and reruns the complete investigation for each assignment. It compares the observed report’s score with the rerun scores using an add-one rank p-value. Each run, including scoring, must use a fresh session with independent randomness and no access to other runs’ outputs.

The finite-sample Type I error guarantee concerns the researcher’s target null, even if the agent changes hypotheses, performs invalid analyses or hallucinates. Its basis is exchangeability of the scores under that null, not the correctness of the agent’s reported p-values. The same principle can extend to other settings if observed and regenerated datasets are exchangeable under the relevant null.

In one demonstration, the authors used a fixed clinical-trial dataset of 6,030 patients, independently reassigned treatment with probability one-half and ran a ReAct agent using Qwen3-32B. Of 1,000 scored runs, 106 had reported p-values below 0.05; six runs without valid outputs were assigned 0.5. In a separate check on the same null setup, 25 agentic randomization tests with 39 reassignments each rejected once: 4% at a nominal 5% level. That small empirical check is not the proof of the guarantee.

A [related ML-assisted randomization test](https://arxiv.org/abs/2501.07722v1) uses a defined statistic: the improvement in cross-validation error from adding treatment to outcome prediction. The new procedure instead scores reports from full investigations whose analysis choices may change across reruns. This is a difference in calibration targets, not evidence of a general power advantage.

**Research use:** For an agent audit, specify the scientific null and a report score before running the analysis, then ask whether your null-generation scheme and independent sessions make the scores exchangeable. Validity does not ensure useful power: the agent must surface features sensitive to the effect. Nor does rejecting the target null automatically validate a subgroup or other specific claim in its report.

Read it for a concrete way to test a prespecified null while treating an agent’s changing analysis choices as part of the procedure being calibrated.

[Sections 2–4; Sections 6.1.1, 6.2 and 7.4; Table 2](https://arxiv.org/abs/2612.30056v1) · [Abstract; Section 2.1, Equation (2) and Procedure 1](https://arxiv.org/abs/2501.07722v1)

## Upsampling Rare Agent Stages Improves Distillation on Two Benchmarks

*[Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling](https://arxiv.org/abs/2612.38896v1)*

Recreating an agent’s environment for further training can be impractical, but training from logged trajectories has its own coverage problem. A weak collecting agent may rarely reach later task stages, leaving few examples of the decisions needed there. In WebShop, for example, few episodes may reach a product page where the agent must choose options and place an order.

[CDUP](https://arxiv.org/abs/2612.38896v1) reallocates training exposure within those logs. A language model segments trajectories into task stages; the method identifies the first stage reached by too few episodes as the bottleneck. It gives steps at that stage and later stages more training passes at a fixed ratio, without adding data or interacting with the environment. The intervention can be applied to context distillation (CD), on-policy context distillation (OPCD), or an external teacher.

The distinction from earlier work is the allocation rule. [Experience distillation](https://arxiv.org/abs/2607.21051v1) already trained on experience-conditioned teacher decisions at recorded histories without additional environment interaction. CDUP specifically directs extra exposure toward stages identified by episode reach.

The paper’s abstract reports success gains over CD on WebShop of 16.4 percentage points with Llama-3.2-3B and 3.1 with Qwen2.5-3B; on ScienceWorld, the respective gains are 16.9 and 9.9 points. In a separate multi-seed evaluation, CDUP’s mean success exceeded both CD and OPCD in all four 3B model–benchmark settings. Each used three training seeds, except WebShop Qwen CD and CDUP, which used five; each run was evaluated on 384 held-out episodes. CD and CDUP match training passes and optimizer updates, but comparisons across CD and OPCD are not compute-matched.

A matched control gave extra passes to randomly selected non-bottleneck states. The authors interpret its results as evidence that targeting matters, though the WebShop Qwen2.5-3B success difference was not significant in the paired test. Stage definitions also affect the gain, and CDUP cannot create states absent from the logs.

For a research replication, measure episode reach by stage, then compare bottleneck targeting with the matched random-state control. Vary the stage definition as well: the useful question is whether the selection rule remains effective when the boundary between stages changes.

Read it for a concrete fixed-budget test of whether rare, late-stage agent decisions deserve more training exposure than randomly selected logged states.

[Abstract; Section 1, paragraph 5; Section 4.2 and Appendix D.4, Tables 12–13; Appendices E.2, F.2 and F.5; Section 5, State coverage](https://arxiv.org/abs/2612.38896v1) · [§3.2, paragraph following Equation 2](https://arxiv.org/abs/2607.21051v1)

## Matched comparison favors a world-action model on 62 of 114 simulated tasks

*[WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454v1)*

Comparisons of vision-language-action models (VLAs) and world-action models (WAMs) can conflate differences in backbones, action experts and training data. In [this study](https://arxiv.org/abs/2612.41454v1), Wu and colleagues compare two policies with independently initialized, same-design 638-million-parameter flow-matching action experts, using matched demonstrations, schedules, precision and evaluation protocols. Q-VLA starts from Qwen3-VL-8B; W-WAM uses Wan2.2-TI2V-5B with a frozen UMT5-XXL text encoder. The backbones and their pretraining differ, so the comparison does not isolate a general effect of model family.

W-WAM additionally predicts future video frames during training. At inference, standard W-WAM, like Q-VLA, predicts actions from the current observation without generating future frames. Earlier work, [Fast-WAM](https://arxiv.org/abs/2603.16666v2), had already used video co-training without future-frame generation at inference. In its RoboTwin experiment, removing video co-training reduced average success from 91.8% to 83.8%. The increment here is the matched comparison between a VLA and a WAM, together with the new study’s evaluations and ablations.

Across LIBERO, RoboTwin and RoboCasa, W-WAM wins 62 of 114 task comparisons, with 20 ties, and has higher aggregate success on each benchmark. The perturbation results are more conditional: on LIBERO-Plus without further training, W-WAM scores 88.87% under language changes versus 31.16–44.70% for Q-VLA and two layer-window variants, but 39.41% under background changes versus 68.77–79.37% for those VLA configurations. On four physical-robot tasks, W-WAM completes 78 of 100 standard trials versus 72 for Q-VLA; each policy leads on two tasks.

The video objective matters in the tested ablation: across six RoboCasa and LIBERO-Plus data-and-schedule settings, removing it makes W-WAM trail Q-VLA, while restoring it reverses the ordering. In a separate LIBERO-Plus setting with 1.5× data and ten epochs, generating future video at inference raises success from 87.17% to 90.31%, while latency per 32-action chunk rises from 83.25 to 399.91 ms on an RTX 5090 at batch size one.

For a transferable experiment, separate the training objective from inference-time computation: ablate video supervision, then test future-video generation independently. Report perturbation categories and latency alongside aggregate success, rather than treating either robustness or the value of imagined frames as a single number.

Useful for designing a controlled action-policy comparison that separates video supervision from inference-time generation and exposes category-specific robustness failures.

[Abstract; §§1, 3–5; Tables 1–7 and 11; Figure 7; Tables S16–S17 and S21](https://arxiv.org/abs/2612.41454v1) · [Figure 1 caption; §3.2; §3.3, paragraph 3; Table 1](https://arxiv.org/abs/2603.16666v2)
