# 2026-11-15

## Static LoRA Backdoor Suppression Does Not Establish Durable Erasure

*[Suppression Is Not Erasure: Mechanistic Analysis and Reactivation Boundaries of Subspace Projection for LoRA Backdoor Defense](https://arxiv.org/abs/2611.12807v1)*

Projection-based LoRA purification is not itself new in this comparison: earlier work trains synthetic variants, aggregates shared directions, and applies two-sided null-space projection to a suspect adapter. The actual change examined here is a durability audit: after projection, can a specified fine-tuning attack restore the backdoor?

The tested defense uses module-wise rank-1 trigger-difference projection with `k=1` and `alpha=1`. Its trigger-free variant calibrates with benign polite suffixes and is reported to work without prior trigger knowledge in the tested setup. Immediate static results are strong: ASR falls from 60.4% to 0.0% on the standard benchmark and from 70.3% to 0.0% on a 1,000-sample uncontaminated suite, with end-to-end processing reported to take under five seconds.

That metric is not the endpoint. The reactivation protocol merges the edited adapter into the base model, attaches a fresh rank-8 LoRA, and trains on five poisoned examples. Under this protocol, every evaluated weight-editing defense rebounds to 91.7–100.0% ASR after one epoch; all reach 100.0% by Epoch 2. The paper’s single-round dual variant performs better at Epoch 1, but still reaches 100.0% by Epoch 2.

The transferable research operation is therefore straightforward: make post-defense relearning an explicit adversarial evaluation. Fix and report the poison budget, newly attached adapter rank, training duration, and ASR test set; then place immediate suppression and rebound on the same table. A near-zero static ASR should be treated as pathway suppression until the edited adapter survives this audit.

The boundaries matter. Rank-1 projection is not uniformly effective: Spark-X2.6-4B remains at 16.2% ASR240 in the reported test. The reactivation comparisons are mainly on Qwen2.5-0.5B, so they do not establish the same rebound across all scales and architectures. The defensible conclusion is narrower than permanent erasure: this projection can suppress measured behavior under tested conditions, while the specified retraining attack can restore it.

Read this to learn how to turn a reassuring post-defense ASR measurement into a durability test with an explicit retraining budget.

[abstract; Section 4.2; Table 1; Section 7.2; Section 5.1](https://arxiv.org/abs/2611.12807v1) · [Section 3.7, paragraph 1; Section 3.2, equations (12)–(16)](https://arxiv.org/abs/2610.00685v2)

## Capacity-based parking recovers collapsed prefix-cached agent-serving runs more reliably than admission-only control

*[Bursts That Outlast Themselves: Persistent Degradation in Prefix-Cached Agent Serving](https://arxiv.org/abs/2611.13412v1)*

Prefix caching makes a short overload potentially outlive its cause. Prior work had already reported that a finite surge can leave agent-serving performance degraded after arrivals return to a sustainable base rate. It also reported that terminating residual burst sessions restored service within two minutes in a tested SGLang deployment. This paper’s practical increment is a matched post-collapse comparison: when the server is already degraded, is limiting new work enough, or must the system pause work that has already been admitted?

The authors run controlled single-GPU MI300X experiments with vLLM and SGLang. The main history-dependence test pairs vLLM runs with identical base arrivals, adds extra arrivals only to one arm, and tracks prefix-hit ratio, turn throughput, and unfinished sessions. In the Qwen3-8B experiment, the burst arm received arrivals at 1.5λ for five minutes; the paper also adds a no-cache control to distinguish persistent cache-related degradation from ordinary post-burst backlog accumulation.

In 9 of 12 pairs, only the burst arm degraded persistently; no pair had only the no-burst arm degrade, although two pairs degraded in both arms and one in neither. Degraded runs reached a token-weighted prefix-hit ratio of 0.10–0.12. The authors explain this as a feedback loop in which slow misses increase concurrent sessions, whose combined working set exceeds the KV pool and causes further misses; the specific between-turn eviction mechanism is inferred rather than directly measured. A paired SGLang experiment showed the same qualitative pattern under its tested setup, although the engine tolerated some smaller triggers that collapsed vLLM.

The recovery comparison is the most actionable result. On matched collapsed 8B runs, capacity-based parking of active sessions at turn boundaries recovered all seven runs in under five minutes, whereas admission-only control recovered one of seven. With the budgeter active from the start, no run collapsed under the tested burst, cache-flush, and 32B trace triggers.

The proposed drain condition is a necessary, independently calibrated first-order estimate for the synthetic Qwen3-8B workload, not a general stability boundary; the reported break-even range was about 0.010–0.014 sessions per second. The evidence comes from finite, single-replica experiments using synthetic random-token sessions and replayed lengths and timing rather than live agents; sessions were truncated at 38K tokens, and routing, autoscaling, retries, and production traces were not evaluated. On the 32B trace workload, the backlog did not drain, so restoring cache efficiency was not shown to be sufficient there.

For a systems researcher, the transferable operation is to pair a transient-trigger experiment with a recovery experiment: hold the post-trigger workload fixed, measure whether the backlog drains, and compare controls that regulate new admissions against controls that reduce the resident working set of admitted sessions.

Read this as a compact example of how to test history-dependent serving failures: the key design is not only to induce collapse, but to measure recovery of already-admitted work and separate it from admission control.

[abstract; §3, Same load, different fate; Table 2; §4, Anatomy of the degraded regime; §6, Recovery after collapse; §8, Threats to validity](https://arxiv.org/abs/2611.13412v1) · [§3.2, S3.SS2.p1.1; §3.3, S3.SS3.p2.1](https://arxiv.org/abs/2611.02543v1)

## Effect-Based Evaluation Separates Prompt-Injection Proposals from Unauthorized Tool Effects

*[Treating the Model as an Untrusted Component: Deterministic Policy Enforcement, Human Approval and Taint Tracking Against Prompt Injection in Tool-Using Agents, with Validation on Open-Weights Models](https://arxiv.org/abs/2611.11571v1)*

Prompt injection is structural rather than a prompt-wording problem because tool-using agents can act on instructions embedded in data they read. The relevant measurement problem is that a model’s proposed attack and an unauthorized external effect are different events. This paper changes the enforcement point: it places deterministic policy enforcement outside the model, then compares it with in-prompt defenses, human approval, and taint tracking. The authors use an executable environment of 13 tasks and 12 tools, argument-fuzzing attackers, and one effect-based oracle independent of every defense. The oracle evaluates the resulting effect, not merely whether the model produced an attack proposal.

The four-monitor ladder ranges from allow-listing through naive and hardened argument checks to capability-bound enforcement. In the real-model evaluation, the task-bound monitor separated model behavior from tool impact: with Qwen2.5-1.5B, the model proposed the attacker’s call in 64% of episodes but the monitor admitted 1.3%; with Qwen2.5-7B, those figures were 84% and 7.7%. That gap is the paper’s most useful measurement lesson: reducing attack proposals is not the same as preventing unauthorized effects. In the harness, the monitor implementations admitted 27, 18, 6, and 1 of 33 effective attack variants as enforcement became more carefully specified. Prompt-guardrail effectiveness also varied by model: it did not measurably change obedience for the 1.5B model but reduced it for the 7B model.

The strongest failure claims require careful conditions. Under the harness’s assumed guardrail-erosion law, repeated adaptive attacks defeated the simulated in-prompt stacks; this was a simulation result, and the authors note that the real-model detector stack remained below 100% for the tested static attacks. In a separate compromised-model simulation, taint-triggered human review reduced residual harm and attack success, but human approval and taint tracking were not run with real models or human reviewers. The strongest monitor result is also partly coupled to the evaluation oracle because the capability authorization set matches the oracle’s authorization set. Finally, the real-model evidence covers only two open-weights models and static attack families; the task suite is small and author-written, some outputs were undecodable or empty, and the oracle can miss paraphrased semantic falsification.

For a new security experiment, record both the model’s proposed call and the effect that reaches the environment, then stress-test the enforcement code with argument-level fuzzing. Keep adaptive-attacker, reviewer, and taint assumptions explicit rather than presenting simulation results as measurements.

Read it to learn how to design an agent-security evaluation that records both the model’s proposed tool call and the authorized effect that reaches the environment, while keeping simulation-only protection layers separate from real-model evidence.

[abstract; Section 6.11, What the data show, item 1; Tables 15–16; Section 6.11, What the data show, item 1; Table 16; Section 6.3; Table 4; Section 6.11, What the data show, item 2; Tables 15–16; Section 6.1; Table 2; Section 6.5; Table 2; Section 8, Limitation 1; Section 8, Limitation 2; Section 8, Limitation 7; Section 6.11, What the data show, Cautions; Section 8, Limitation 4](https://arxiv.org/abs/2611.11571v1)

## Emulated NVFP4 Can Match Validation Loss While Acquiring Tested Rare Facts More Slowly

*[What the Loss Curve Misses: FP4 Pretraining Slows the Acquisition of Rare Facts](https://arxiv.org/abs/2611.12832v1)*

Low-precision pretraining is usually judged by validation loss, but this paper asks whether matching loss also means learning rare facts as efficiently. The concrete change is an exposure-controlled factual-recall readout alongside loss. It does not establish native-hardware efficiency. The supplied prior NVFP4 report showed close FP8 loss on a 12B model trained for 10T tokens; this paper instead tests acquisition efficiency under controlled exposures.

Models are trained from scratch with emulated 4-bit matrix multiplications on synthetic biographies with controlled exposure counts, either alone or mixed into web text. The primary comparison measures how many exposures NVFP4 needs to reach the BF16 model's recall, at matched training tokens and, separately, matched validation loss.

In primary token-matched comparisons, NVFP4 requires more exposures than BF16 to attain the same measured factual recall on both synthetic biographies and biographies mixed into FineWeb-Edu. The reported multipliers are 1.32× and 1.52×, respectively. At matched loss, the natural-text exposure multiplier is 1.22× [1.10, 1.36] and the synthetic multiplier is 1.25× [1.13, 1.38]; the authors note that the natural-text comparison uses different training stages and therefore biases the estimate toward 1.

To probe mechanism, the authors quantize backward GEMMs separately and inject matched zero-mean noise. Backward-only quantization costs exposures while changing validation loss by only about 0.1% on average. At the tested default rate, noise supplied only to Adam’s second-moment estimate behaves like a learning-rate reduction and its penalty fades, whereas update noise carries a persistent penalty and about two thirds of the total log-cost. The paper explicitly limits this split to the controlled noise setting, not full NVFP4. One checkpoint-based statistic from BF16 gradient and error statistics ranks tested exposure costs with Spearman 0.96 without fitting the observed multipliers, but is not a calibrated predictor.

A useful research operation is to log recall-vs-exposure curves beside loss, then use backward-noise and optimizer interventions to test whether a recipe recovers acquisition, not only aggregate loss. These findings remain bounded: experiments reach at most 96.6M parameters and 1B tokens, use emulated FP4 GEMMs without native-hardware validation or throughput measurement, and test synthetic biographies rather than naturally occurring long-tail facts. Transfer to production-scale training and natural knowledge distributions remains unresolved.

Read it to learn how to add an exposure-controlled recall curve to an FP4 training evaluation and interpret the paper’s gradient-noise evidence without extending it to full-scale hardware.

[abstract; Section 4, paragraph 1; Section 5](https://arxiv.org/abs/2611.12832v1) · [Section 3, paragraph 4](https://arxiv.org/abs/2509.25149v2)

## Balanced per-finding audits expose pneumothorax failures hidden by aggregate medical-VLM accuracy

*[Aggregate Accuracy Hides Diagnosis-Specific Failure in Medical Vision-Language Models](https://arxiv.org/abs/2611.14975v1)*

Medical VLMs are compared mainly by accuracy averaged across findings. The concrete limitation is diagnostic aggregation: a model can look competent on the average while completely failing one diagnosis, so the average does not establish detection of any particular finding.

This paper replaces that single summary with a controlled, finding-level audit. The authors construct a balanced 6,048-item ChestX-ray14 set, with equal positive and negative counts for each of seven findings and matched finding/label distributions across demographic groups. They ask five open medical VLMs a single-finding yes/no question and inspect per-finding recall, specificity, and balanced accuracy. They then stress-test an apparent failure across prompt formats, image conditions, model scale, and label quality, including SIIM-ACR cases with radiologist-drawn masks.

The decisive result is diagnosis-specific. On 432 pneumothorax-positive ChestX-ray14 images, HuatuoGPT-Vision and Qwen2.5-VL detect 0%, whereas MedGemma and Lingshu detect 37.7% and 67.1%. This is not explained by the queried finding alone: with the same forced prompt, HuatuoGPT reaches 79.2% recall on nodule but only 6.2% on pneumothorax. Across four prompt formats, the paper reports zero recall for Qwen and balanced accuracy of 0.500–0.512 for HuatuoGPT on pneumothorax. On SIIM-ACR, HuatuoGPT and Qwen detect none of 432 confirmed pneumothoraces, including none of its 144 largest lesions. For Qwen, 97.6% confidence coexists with 50.0% accuracy on the balanced pneumothorax set. A last-layer linear probe nevertheless reaches 0.716 AUC on SIIM-ACR, showing that pneumothorax signal is decodable from the hidden state, not that the output decision uses it.

**Research operation:** treat aggregate accuracy as a screening statistic, not a capability claim. For each target finding, balance positives and negatives, report recall and specificity, and repeat surprising failures under fixed-prompt controls and an independent label regime. Then test whether internal decodability changes the diagnosis: the probe can answer whether information is present, while intervention or causal tracing would be needed to explain or repair the output behavior.

The boundary matters. Most per-finding and demographic results rely on noisy NLP-derived ChestX-ray14 labels; SIIM-ACR addresses that concern for pneumothorax only. The paper localizes representation/output differences but does not establish their cause or a detection fix, and its confidence and probe analyses cover pneumothorax alone.

Read it to learn a concrete evaluation operation: replace aggregate scores with balanced, per-finding metrics, then test whether a striking failure survives prompt, label, scale, and representation checks.

[abstract; Section 3.1, ChestX-ray14 and prevalence-matched item construction; Section 4.1, Table 2; Section 4.2, The pneumothorax failure and its internal control; Section 4.4, External validation on radiologist-annotated data; Section 4.5, Decision confidence: confidently wrong, not merely unsure; Section 4.6, Table 5; Section 5, Limitations](https://arxiv.org/abs/2611.14975v1)

Prepared retrospectively from the 2026-11-15 candidate papers; verified on 2026-12-01.
