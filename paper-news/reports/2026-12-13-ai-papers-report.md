# 2026-12-13

## TRACE Separates Benchmark Retention from Measurable Accuracy Inflation

*[A Randomized Framework for Validating Benchmark Contamination Claims](https://arxiv.org/abs/2612.13256v1)*

Benchmark contamination has an attribution problem. An item may appear in training without changing evaluation performance: a model may retain it yet still solve it by reasoning. For a released model, the score it would have achieved without that item cannot be measured directly.

TRACE addresses this counterfactual with two sibling copies trained under the same recipe. For each benchmark item, a random assignment gives the item to one copy and withholds it from the other; the siblings otherwise share benchmark-style training and format changes. The paper measures retention as target-control preference for assigned versus unassigned valid variants, and inflation as target-control accuracy on the canonical public form. Because this is controlled additional exposure, TRACE estimates a marginal effect, not the total effect of unknown pretraining exposure.

The key result is divergence between these endpoints. At low exposure, TRACE detects item-specific retention without a measurable accuracy increase in the pooled admitted settings: pooled GSM8K greedy inflation was +0.4 points (95% CI [−0.7, +1.5]). The low-dose result is not explained by a ceiling effect: on GSM8K items that the parent answered incorrectly, inflation was −0.2 points ([−2.5, +2.1]). At standard exposure, the admitted positive-control settings show accuracy gains on exposed items while maintaining held-out accuracy; for SmolLM3-3B, Table 1 reports +10.4 greedy and +8.2 eight-sample GSM8K points.

The audit calibration adds a warning about proxies. On a benchmark with no added exposure, Min-K% still reports a +3.1-point offset for standard-dose SmolLM3 and +1.6 for standard-dose Qwen3, even though randomized ground truth is zero. Likelihood signals can therefore indicate exposure without, by themselves, establishing score inflation.

A practical research operation follows: randomize exposure at the item level, report retention and accuracy as separate endpoints, and calibrate audit signals against known exposure conditions. This design also makes shared replay and format effects part of the sibling contrast rather than attributing them to item exposure.

Interpretation remains bounded. The evaluation covers five pretrained models from four families and two benchmarks, and the main admitted results use recipes passing held-out damage checks; the low-dose finding is not a claim about all models, tasks, or exposure regimes. Sibling-to-sibling variation creates a nontrivial noise floor, so small estimated effects cannot establish either the presence or absence of inflation.

Read it to learn how to turn a contamination signal into an item-level randomized counterfactual, then test whether retention actually changes accuracy.

[Abstract; Sections 2–5; Appendices A–C](https://arxiv.org/abs/2612.13256v1)

## AutoLogi Audit Finds Text–Verifier Inconsistencies in 38 English Base Puzzles

*[Errata for the AutoLogi English Verifiers: Missing Global Rules, Mis-encoded Constraints, and Unsatisfiable Variants](https://arxiv.org/abs/2612.06329v1)*

AutoLogi’s English benchmark grades open-ended logic-puzzle answers with a program verifier. The audit found a concrete integrity failure: an official verifier can accept an answer that violates a rule in the puzzle text, while rejecting a correct answer.

**Scope and method.** The code audit covered 93 base puzzles and 698 Calibration/Test tasks, rather than the full dataset. The author read the official verifier code without executing it and wrote an independent checker for each puzzle from its text, then used the checker to regrade the authors’ model outputs. This changes the validation question from whether an implementation produces a label to whether its label matches the stated task.

**Findings.** The authors demonstrate text–verifier inconsistencies on at least one complete task in 38 audited base puzzles; the count becomes 39 if base puzzle 139’s official exemption is treated as a relaxation of the printed rule. A broader classification gives 43 puzzles with a finding, and 37 in which at least one label changes. The failure modes include omitted global scenario rules, mis-encoded constraints, format checks stricter or looser than the text, and task variants with no solution. Categories can overlap, and some classified findings do not by themselves demonstrate an error on a complete task.

**Decisive measurement.** On 13,262 outputs from three Qwen3 models, across the 698 audited tasks, the checker changed 695 labels and reduced aggregate pass rate by 2.68 percentage points under the authors’ readings and format policy. The direction was model-dependent: the smaller models lost pass labels overall, while Qwen3-8B gained them. These are effects on the tested outputs, not an AutoLogi-wide error rate.

**Research operation.** Before trusting an executable benchmark, compare its official implementation with a separately written checker derived from the task text. Ask, for each global rule, constraint, and format requirement: can a candidate satisfy the encoded checks while violating the prose, or can the prose admit no solution? Report demonstrated task-level discrepancies separately from interpretation-dependent findings. This workflow makes the label-generation layer an object of evaluation rather than an invisible assumption.

**Boundary.** The checker has had no human validation; the audit’s validation therefore does not establish its overall accuracy. Coverage is also partial: it excludes the Chinese set and training data and cannot establish a benchmark-wide error rate. Decisions depend on ambiguous puzzle readings, and the reported pass-rate change shifts under some alternatives. Finally, some changes depend on treating textually unsolvable tasks as failures; the paper reports different net changes when those cases are excluded.

Read this to see how a text-grounded reimplementation changed 695 labels—and why those corrected labels remain scope- and interpretation-dependent.

[abstract; §2, Scope (S2.SS0.SSS0.Px1.p1); §3, Findings (S3.p1); Abstract; see also §5, Table 1 (S5.T1); §5, Effect on labels (S5.I1.i1); §7, Limitations (S7.I1.i1); §7, Limitations (S7.I1.i2); §7, Limitations (S7.I1.i3); §7, Limitations (S7.I1.i4)](https://arxiv.org/abs/2612.06329v1)

## UseCast shows that low WQL does not certify deployment-ready time-series forecasts

*[Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events](https://arxiv.org/abs/2612.07139v1)*

### The limitation
UseCast targets a specific limitation of leaderboard evaluation: low per-step WQL can coexist with forecasts that violate documented facts, produce implausible joint paths, or answer threshold questions incorrectly. The paper therefore treats “usable” as more than numerical closeness.

### Method change
UseCast turns those concerns into fixed, task-card questions about three objects: publisher-documented laws, sample-path realism, and events. A forecast window passes only when every required answer is correct and its error is not much worse than seasonal naive. This is a fail-closed criterion rather than a replacement error score: WQL remains an accuracy guard, while law, path, and event checks expose different failure modes.

The benchmark also validates whether its path questions see information WQL cannot. On 28 scored synthetic tasks, the exact forecast succeeded on 78% of windows, whereas impostors with the same WQL succeeded on 7% and 2%; the impostors preserved per-step distributions while changing path dependence. For a researcher, the transferable operation is to construct same-marginal, same-score counterexamples before trusting a new diagnostic.

### Evidence
On the fresh 2026 tasks, five quantile-only TSFMs achieved about half the WQL of seasonal naive but succeeded on only 15–21% of windows, versus 21% for seasonal naive. A simple law post-processor—rounding, clipping, and reconciliation—raised success to 33–41%. Yet path and event failures remained: sample-path TSFMs passed the realism check on 13–31% of tasks on their own paths, and after law fixing, wrong threshold decisions were the first failure in 28–31% of windows. WQL and deployment success selected different winners for 33% of non-tied system pairs.

This suggests a concrete evaluation question: which property is the application actually buying—accurate amounts, correct alarms, or realistic extremes? In the paper’s post-hoc action-cost analysis, threshold-call accuracy aligned better with alarm costs, while the realism check aligned better with the cost of sizing for the largest jump; treat this as exploratory rather than preregistered evidence.

### Boundaries
Do not read the result as a pure test of quantile-only models’ native paths: their relations, decisions, and realism depend on the benchmark’s Schaake wrapper. Binary pass/fail also does not distinguish a 51%-supported decision from a 99%-supported one. Finally, the real-data conclusions are bounded by public-data domains mostly drawn from energy, hydrology, weather, health, and public finance; synthetic tasks do not estimate real-world failure rates.

Read it to learn a concrete fail-closed evaluation design that tests whether probabilistic forecasts preserve laws, generate realistic paths, and support decisions that WQL alone can miss.

[abstract](https://arxiv.org/abs/2612.07139v1)

## Matched references find no measurable zero-shot LLM skill gain in a bounded tropical-cyclone testbed

*[How Much Usable Scientific Knowledge Do Zero-Shot LLMs Bring? A Controlled Evaluation Protocol Applied to Tropical Cyclones](https://arxiv.org/abs/2612.07644v1)*

### The controlled comparison

The paper targets a specific attribution problem: evaluations with weak baselines cannot show what the language model itself contributes. Its protocol gives every policy the same tool briefing and the same bounded safety contract, then compares zero-shot policies with static, regime-conditioned, and supervised references on a frozen test set. This comparison ladder asks whether the LLM adds skill beyond increasingly capable policies built from identical inputs.

The first control separates safety from forecasting skill. Without the contract, 43–45% of freely generated positions land more than 2,000 km off track. The bounded contract therefore supplies basic numeric safety; that result should not be mistaken for evidence that the LLM has learned the forecast.

The primary 14B office was statistically equivalent to the static prior on track at every lead and on intensity at 24 and 48 hours under the paper’s pre-specified equivalence tests; intensity equivalence at 72 hours remained unresolved. The reference ladder gives a more useful diagnosis than a single baseline: at 72 hours, the basin table captured only 47% of the bounded supervised gate’s gain. In the authors’ interpretation, short-lead track headroom is largely regime-level, while a substantial 72-hour component requires case-specific adaptation—and the zero-shot office misses both.

Prompting harder did not repair that gap. In an exploratory intervention, decisive reweighting with worked calibration examples roughly tripled the loss as the model pushed a third of its factors toward 0.25. By contrast, fine-tuning the same model on prior-season supervision was equivalent to the bounded supervised gate at every track lead. This positive control supports the narrower explanation that the briefing contains usable signal that the tested zero-shot policy did not reliably convert into calibrated actions.

The rapid-intensification result points in the same direction: on the homogeneous comparison, the office’s high detection did not translate into better overall classification or probabilistic skill than a same-information logistic baseline. That comparison covers 87 of the 97 test-season RI events because some systems lacked required inputs.

For researchers, the reusable operation is to build the reference ladder before optimizing prompts: first test contract-free failure, then matched static and regime references, then a same-input supervised control. The result is evidence about these tested policies, inputs, contract, and manifest—not a general impossibility claim about zero-shot forecasting. Absolute operational interpretation is also limited because the guidance was initialized from ERA5 rather than operational analyses; the authors additionally report no external preregistration, with equivalence margins chosen by expert judgment.

Read it to learn a concrete way to separate numeric safety, tool access, regime information, and genuine agent skill before attributing forecast performance to an LLM.

[abstract](https://arxiv.org/abs/2612.07644v1)

## In a fixed-pool construction, a public reranking audit leaves correctness at zero despite near-perfect AUC

*[Detection Is Not Protection: What Public Audits Certify After LLM Reranking](https://arxiv.org/abs/2612.11532v1)*

The concrete limitation is identification: an accepted aggregate record may be compatible with selectors whose correctness differs, so a pass does not by itself establish a worst-case correctness guarantee. On fixed candidate pools, the paper asks for the minimum correctness among all selectors matching an accepted record, rather than asking only whether a detector notices a change.

The method is to characterize that minimum over the allowed selector class and the audit record. For discrete records, a failure-capacity criterion decides when the floor is zero, and min-cost flow computes it. The transferable research operation is therefore simple: before interpreting an audit pass as protection, solve the minimum correctness compatible with the accepted-record region.

In a finite-pool construction with exact binary correctness and a complete score histogram, a perfectly calibrated score has AUC `1 - [2(m+1)]^-1` while an all-incorrect selector matches the histogram. As `m` grows, the AUC approaches one even though the worst-case correctness floor is zero. This is a construction, not a claim that every calibrated score has this failure mode.

The empirical test targets a published finite-sample acceptance region. Across 60 held-out batches from four generators and three tasks, a batch optimizer trained without held-out correctness labels selected audit-compatible batches; the median correctness drop across 12 generator–task units was 7.2 points, with a unit-bootstrap 95% interval of 3.9–8.9 points. All batches passed by construction, so this demonstrates feasible degradation under the specified audit rather than an independently estimated evasion rate. In the evaluated historical cells, correctness-minimizing endpoints also had lower total coordinate variance than the uniform reference in every cell, with a median trace-variance ratio of 0.242.

A hidden post-commitment fingerprint can detect fixed cross-prompt compensation, but it cannot create objective information: candidates with identical prompt-local features and different objective values remain indistinguishable to challenges built from those features. The result is consequently a protection analysis, not a claim that every passing selector is bad. The study is fixed-pool, single-turn, and programmatically scored; it does not establish effects on human judgments or live APIs. Finite-sample coverage can also fail when the selector is constructed from the same observations used for the audit; a fresh holdout or an adaptivity-valid bound is required.

Read it to practice computing the minimum correctness compatible with an accepted audit record before treating a pass as a safety claim.

[abstract; Section 2.1, Proposition 2 and proof sketch; Appendix C.1, Proposition 18; Appendix F.5, Test-gold-free attack under the finite strong audit; Tables 9–10; Appendix F.6, Endpoint variance and noise-inversion evaluation; Table 12; Section 4, Theorem 6, parts 2–3; Appendix D.3, Theorem 28; Appendix C, What the minimum means; Section 2, Finite-sample validity; Section 6, Nonlinear detectors and Discussion](https://arxiv.org/abs/2612.11532v1)
