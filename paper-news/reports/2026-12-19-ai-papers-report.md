# 2026-12-19

## Label conventions and corpus mix can inflate verifier AUROC

*[Curse of Corpus: Do Models Reason Beyond Counting and Composition?](https://arxiv.org/abs/2612.29403v1)*

A [new evaluation study](https://arxiv.org/abs/2612.29403v1) shows how a process verifier can score well on step-level AUROC without reading the reasoning. Under **absorbing labels**, the first incorrect step and every subsequent step are marked incorrect. Position can therefore become a proxy for the label.

The decisive control changes the labels while holding the traces, scores, lengths and first-error locations fixed. On the Double Delta corpus, switching to absorbing labels raised a relative-position-only scorer’s AUROC from 0.6644 to 0.9768. The effect varied by corpus; already-absorbing corpora did not change.

Corpus composition creates another shortcut. On the held-out set with absorbing labels, 93.84% of pooled AUROC’s correct–incorrect step pairs crossed corpus boundaries. A text-blind corpus prior fitted on validation reached 0.9228 pooled AUROC, compared with 0.9151 for a fine-tuned 31B Gemma verifier on the same held-out evaluation.

The authors propose **A[hazard]**, a first-error ranking metric. It retains each solution through its first error and compares that error with correct steps at the same position. Its headline form also requires each pair to come from the same corpus and solutions of the same full length. Any scorer using only corpus, position and length ties within these comparisons and receives exactly 0.5. On the held-out set, Gemma and gpt-oss-20b scored 0.7723 and 0.7304, respectively.

An [earlier study](https://arxiv.org/abs/2610.25441v1) already truncated verification instances at the first annotated error and reported step-level AUC. The present increment is the conditional pair selection and shortcut audit, not first-error truncation itself.

The tighter comparison has a cost: comparable pairs fell from 1,300,848 to 194,780, widening intervals. The result is conditional on observed solution length, not a control for natural solution length. Ranking also differs from localization: in a matched Gemma training run, first-error localization worsened while pooled AUROC rose; the gpt-oss endpoint localization change was unresolved.

**A next experiment:** Above-baseline A[hazard] does not rule out shallow textual cues within matched strata. Construct independently checked solution pairs with the same corpus, step index and trace length, using minimal edits that switch a step between correct and incorrect. Compare the verifier’s error-score changes with a superficial-feature baseline and unedited controls. If scores follow correctness in both edit directions while the baseline fails, that would strengthen—but not prove—the case for sensitivity to the mathematical content.

Use the label-switching and text-blind controls to audit verifier AUROC before attributing a high score to step-level reasoning.

[Abstract; §3.4; §5.2, Table 2; §5.4; §5.5; Appendix J, Table 15; Appendix L, Table 21](https://arxiv.org/abs/2612.29403v1) · [Section 3.1; Section 5.1, Table 2](https://arxiv.org/abs/2610.25441v1)

## Predictive VAE adaptation improves some simulated rollouts despite worse reconstructions

*[Control-Aware Tokenization for Video World Models of Physical Interaction](https://arxiv.org/abs/2612.28335v1)*

A tokenizer trained to reconstruct individual frames need not produce latents that are easy to forecast under actions. Xue and colleagues test whether adapting that tokenizer for prediction changes downstream video-world-model performance.

Their Control-Aware Tokenization (CAT) recipe starts with a pretrained image VAE. It fine-tunes the encoder and decoder using reconstruction plus action-conditioned next-latent prediction; prediction gradients reach the encoder through both the input and target frames, while SIGReg regularizes the latent distribution. The authors then freeze the encoder and refit the decoder for reconstruction before training a separate causal diffusion transformer.

Predictive latent training itself is not the contribution: LeWorldModel already jointly trained an encoder and predictor with next-embedding prediction and SIGReg. Another study tested temporal autoencoder objectives on Bridge V2 robot-manipulation data and generally improved world-model prediction at matched reconstruction quality, although pixel prediction did not improve out-of-distribution pixel MSE. CAT’s reported contribution is its particular VAE adaptation and controlled evaluation on a different benchmark, not a direct performance comparison with those methods.

The controls matter. In the five in-distribution simulated environments, the authors hold the world-model architecture, data and compute fixed. Their reconstruction-only control receives the same decoder-refinement budget, and adapted latents are channel-wise ZCA-whitened. Reconstruction-only domain fine-tuning already improves rollout PSNR over the frozen VAE in all five environments, including by 8.35 dB on robot arm.

Against the stronger, budget-matched reconstruction control, CAT wins on all three paired seeds for robot arm, cloth move and push rope, with mean rollout-PSNR gains of 1.30, 0.35 and 0.25 dB respectively. Pour water and push sand show no clear advantage within seed variation. In the reported static-reconstruction comparisons for water, cloth and arm, CAT reconstructs worse while its rollouts are better or comparable.

The evidence has boundaries: it uses one per-frame VAE and one world-model backbone in simulation, and tokenizer rankings vary under distribution shift. The authors also did not compare their action-conditioned predictor with an action-blind predictor, leaving the specific value of action conditioning unresolved. In an additional rigid stack-cube scene, predictive training suppressed frame-to-frame latent motion; the authors propose a relative-motion diagnostic and report that a motion-floor penalty prevented collapse.

For a new domain, a useful experiment would match decoder compute and latent scaling, then compare reconstruction and multi-seed rollout quality while tracking latent motion and out-of-distribution performance.

Read this for a controlled way to test whether tokenizer predictability helps rollouts beyond ordinary domain fine-tuning.

[Abstract; Section 5.1, Tables 3–4; Section 5.2, Figure 5 caption; Section 5.4; Section 6; Appendix B, Table 6](https://arxiv.org/abs/2612.28335v1) · [Section 3.1, Training Objective, equations 1–3](https://arxiv.org/abs/2603.19312v3) · [Section 5.1; Table 1](https://arxiv.org/abs/2610.34663v1)

## Pooled observation loss lowers ScienceWorld success in a sealed test

*[When Predicting the Environment Hurts Control: Loss Normalization and Target Alignment in Multi-Turn LLM Agents](https://arxiv.org/abs/2612.28456v1)*

Training an agent to predict environment observations as well as its actions is not new: [ActObs](https://arxiv.org/abs/2609.20715v1) applied loss to both, and its 8B supervised-fine-tuning ablation found worse results when observations were shuffled. Its supplied description does not establish whether it used the pooling studied in the [new paper](https://arxiv.org/abs/2612.28456v1).

The new study examines a particular limitation of joint supervision: a single average over all action and observation tokens makes their relative weight depend on their lengths. With equal per-token weights, ten observation tokens for each action token give observations ten times the relative loss coefficient. The authors compare this pooled objective with action-only training and objectives that average action and observation losses separately before combining them. Separate averages remove the automatic length-dependent weighting.

On a pre-registered, sealed ScienceWorld test of 261 tasks, action-only training achieved 33.21% Mean Pass@1 versus 19.16% for global pooling, a 14.05-percentage-point difference across three seeds; the contrast cleared Holm correction. A separately normalized objective scored 30.27% versus pooling’s 22.61% in a single-seed comparison, but that difference did **not** clear the pre-specified Holm-adjusted threshold. It therefore does not confirm that normalization improves on pooling in this test, and the paper does not establish that decoupling beats action-only training for closed-loop execution.

Target content also mattered in a separate sealed SQL test: aligned observations scored 57.35% versus 52.87% for same-database mismatched observations on 1,034 queries from 20 unseen databases. This contrast cleared Holm correction but used one training seed. Three of the five registered contrasts did not clear their stated thresholds; the ALFWorld comparison was additionally limited to six task-type clusters.

The authors suggest that, when action loss remains unsaturated, near-orthogonal observation gradients can interfere with action updates through AdamW’s shared second moments. Their diagnostics do not directly isolate that mechanism. The training ablations used rank-64 LoRA on 4B or 8B models and 648 successful trajectories per benchmark; SQL and the primary text benchmarks also used different model backbones.

For a research audit, measure the observation-to-action token ratio and compare action-only, pooled, and separately averaged objectives across training seeds. Evaluate action legality and task success alongside prediction quality, and test whether observation targets actually correspond to the executed actions. This turns a loss-reduction default into a falsifiable question about control, rather than assuming that more prediction targets help.

Read it for a concrete audit of how token ratios and feedback alignment can change agent-training outcomes, including a normalization comparison that did not pass its registered threshold.

[§3, Observation 1 and Remark 1; §4.2, Table 3; §5, Table 5; Limitations](https://arxiv.org/abs/2612.28456v1) · [§2, ActObs; Appendix B, control interpretation and Table 2](https://arxiv.org/abs/2609.20715v1)

## IsoExec matches rollout and trainer log-probabilities bit for bit in an H100–B200 test

*[IsoExec: Eliminating Training-Inference Mismatch in LLM Reinforcement Learning Systems](https://arxiv.org/abs/2612.27534v1)*

An LLM’s rollout engine and trainer can assign different token log-probabilities even with identical weights, prefixes and scoring settings. Earlier work, [VeXact](https://arxiv.org/abs/2605.14220v1), aligned model and kernel implementations with FSDP and used deterministic, batch-invariant kernels to create a zero-mismatch diagnostic reference. In a Qwen3-1.7B GRPO experiment, its authors reported that aggregate K1/K3 KL estimates stayed close to the VeXact baseline during early reward degradation in a recomputation run; that observation is specific to those probes and the tested setup.

**What changes.** [IsoExec](https://arxiv.org/abs/2612.27534v1) partitions a model into regions with contracts for data types and invariance to execution choices such as batching and sharding. A schedule fixes numerics-affecting choices, including reduction structure, by logical coordinates; placement and pipelining remain free for each runtime. The system checks candidate schedules, selects among verified candidates for the target hardware and workload, and shares the resulting execution between training and inference. The transferable design is to separate choices that can change output bits from those that can be optimized without changing them.

**Evidence.** For Qwen3.8-27B, vLLM generated rollouts on four H100 GPUs and Megatron rescored them on four B200 GPUs, both with tensor parallelism of four; Megatron also used sequence parallelism. Across 64 GSM8K prompts and five responses per prompt, all 106,008 sampled-token log-probabilities matched bit for bit. Across six RL workloads in veRL, Slime and SkyRL, sampled-token differences were zero at all 220 evaluated steps; the native baselines had at least one discrepancy at every step.

On a separate DeepSeek-V4.1-Flash SkyRL workload using three eight-B200 nodes for 10 training steps, normalized step time averaged 6.82 versus 9.57 seconds per 1,000 generated tokens for the native baseline—a 28.7% reduction after excluding the first step for warmup.

**Boundaries and use.** Cross-hardware agreement depends on devices returning the same bits for each scheduled operation; the paper establishes agreement for the stated BF16 operations on Hopper and Blackwell, not arbitrary hardware. Some prefill and trainer-forward kernels were slower than native, and resumable Gated DeltaNet execution retains per-token rows for an open chunk, increasing memory use. Some RL runs lasted 50 steps; the paper does not report a controlled final task-quality or reward gain attributable to IsoExec.

For your own setup, compare rollout and trainer log-probabilities token by token under the actual batching, sharding and hardware configurations, then benchmark prefill, decode and memory separately. This tests both the numerical contract and its workload-specific cost rather than assuming either transfers.

Learn how to test rollout–trainer numerical agreement alongside the latency and memory costs of enforcing it.

[§3.2; §4.2; §5.1; §5.4; §5, Experimental setup](https://arxiv.org/abs/2612.27534v1) · [§3.1, VeXact; §4.1, KL estimators are not sufficient indicators](https://arxiv.org/abs/2605.14220v1)

## Supplied source-support metadata preserves shared claims in a controlled Mem0 test

*[Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems](https://arxiv.org/abs/2612.28144v1)*

Removing a source from agent memory creates two possible errors: keeping a claim supported only by the revoked source, or deleting a claim another source still supports. [Otsuka and colleagues](https://arxiv.org/abs/2612.28144v1) test both using 40 constructed, two-source cases across ten scenarios. They consolidate each case in Graphiti, Mem0 and Cognee, then revoke either source.

Graphiti leaked revoked claims through shared summaries, while Mem0 lost claims still supported by another source. Cognee exhibited neither error at the level reached by the study’s retrieval—not a guarantee about content beyond that retrieval.

Related work, [MemoRepair](https://arxiv.org/abs/2605.07242v1), uses influence provenance to withdraw affected descendants before repair; its guarantee depends on complete provenance. This paper examines a different dependency: whether an individual claim has sufficient remaining source support after revocation.

The authors’ Mem0 variant stores dataset-defined support sets at write time and prunes revoked-source clauses at deletion. With Mistral 7B Instruct v0.3 and support keyed by exact identifiers rather than inferred, the shared claim survived in all 78 scored events. The extractor omitted two of 80 events. A fused record could still retain an A-only identifier alongside a surviving shared claim, so preserving supported content did not guarantee removal of revoked content.

A separate Graphiti reader study tested revocation of source A only. Under the authors’ rubric, assertions fell from 33 of 35 cases before deletion to 14 afterward; under a stricter reread, they fell from 24 to 11. Strict counts varied on same-author retest, and the study used one annotator and one reader model.

Recovering support is itself an open problem. In a 48-case constructed check, a judge recovered 11 of 192 claim classes from one-round consolidated notes, versus 184 of 192 with sources visible; Gemma 3 12B served as both consolidator and judge. The paper did not test obtaining support sets for paraphrased or inferred claims, or measure their storage and pruning costs. Native runs also did not establish whether a jointly supported conclusion had been asserted.

**Research operation:** Build a two-sided revocation test with known revoked-only and independently shared claims. First supply the correct support sets; then separately test support extraction and records that fuse claims needing different deletion decisions. Report retained revoked content, lost supported content and downstream assertion separately.

The Mem0 experiment provides a concrete way to separate errors in support extraction from errors in revocation, while exposing a fused-record failure that metadata alone did not fix.

[Abstract; §§4.1.2–4.2.4, Tables 6–7; §4.3.1, Table 8; §5; Appendix B](https://arxiv.org/abs/2612.28144v1) · [Abstract; Section 2, Method; Section 5, Limitations](https://arxiv.org/abs/2605.07242v1)
