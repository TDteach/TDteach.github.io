# 2026-12-22

## Camera-motion controls reveal shortcut-consistent errors and a training tradeoff

*[Turn or Move? Vision-Language Models Cannot Tell When the Camera Does Both](https://arxiv.org/abs/2612.29751v1)*

Camera turns and sideways translations both shift an image. When their directions agree, answering from the net shift can give the right side for both questions; when they conflict, the authors’ shortcut hypothesis predicts the side of the dominant motion. Earlier, [DSI-Bench](https://arxiv.org/abs/2510.18873v1) identified rotation–translation confusion in manually examined video responses, without quantifying its frequency in the reported analysis. The [new paper](https://arxiv.org/abs/2612.29751v1) tests a particular explanation for such errors.

The authors label two-view pairs from ScanNet and ARKitScenes using ground-truth camera poses. They compare pairs where turn and translation agree with pairs where they conflict, matching the ScanNet groups for motion magnitudes. They also render views that change the turn while holding camera position fixed, so the correct position answer stays the same.

On 171 agreeing and 171 conflicting motion-matched ScanNet pairs, all four tested VLMs lost at least 17.8 percentage points of position accuracy on the conflict group. For Qwen3.5-9B, position accuracy on conflict pairs fell from 66% to 9% between the low and high turn-share thirds, while turn accuracy reached 95% in the high-turn-share third. In the rendered test, its position accuracy was 93.9% with a turn agreeing with translation and 7.8% with an opposing turn. The compared views had the same shared-view fraction, but the opposing turn was larger.

Training produced a tradeoff. Answer-only fine-tuning on a pose-labeled ScanNet pool balanced across agreeing and conflicting motions reduced Qwen3.5-9B’s accuracy gap from 33.0 to 6.7 points and raised rendered opposing-turn accuracy from 9.2% to 85.8%. Yet its four-option MindCube move-item accuracy was 19.3%, versus 43.8% for the base model; across three runs, it answered only 8–11 of 24 hardest pairs correctly. Better performance on the targeted controls therefore did not establish broad transfer.

The observations are consistent with a net-shift shortcut, not proof of a unique mechanism: the authors did not test rival accounts. For example, correspondence failures in changed views might also contribute; matching the shared-view fraction may not match the difficulty of identifying corresponding features.

**A follow-up experiment:** render agreeing and opposing turns at equal magnitudes, attempting to match translation, shared-view fraction and trackable feature overlap. Include pure-translation controls and vary correspondence reliability. If position answers still follow net shift when correspondence is reliable, that would support the shortcut account; if errors instead track correspondence difficulty at comparable motion conflicts, the alternative gains support. This is a proposed test, not a reported measurement.

Use its motion-matched and fixed-position controls to test whether a spatial-reasoning improvement survives conflicting cues and transfers beyond the targeted training setting.

[Figure 3; §§5.1, 5.3 and 7; Tables 3 and 6](https://arxiv.org/abs/2612.29751v1) · [§5.1, Confuse rotation with translation](https://arxiv.org/abs/2510.18873v1)

## Item-marginalized IRT improves ranking recovery in tested item-rich settings

*[Rethinking Item Response Theory for LLM Evaluation with Item-Marginalized Maximum Likelihood](https://arxiv.org/abs/2612.29610v1)*

Conventional item response theory (IRT) estimates separate item characteristics while treating model abilities as draws from a population. That orientation is difficult to use with a small model panel: in an earlier benchmark-calibrated 2PL study, 30 models were insufficient for reliable item-parameter recovery across the tested estimators. Recovery improved at 100 models, although that tested point is not a universal threshold (prior study, §5.3; Appendix E.3).

Cong and colleagues change which axis is marginalized. Their item-marginalized formulation treats the abilities of the evaluated models as fixed targets and item characteristics as draws from a population. In the main binary-response model, it integrates over a joint distribution of item difficulty and log-discrimination rather than estimating each item as a separate fixed effect (new paper, §3.1–3.2).

In simulations calibrated to six benchmarks, item marginalization reduced average Kendall ranking loss by **56% relative to person marginalization** when there were 12 models. This is a relative reduction in ranking loss, not a 56-percentage-point increase in Kendall’s τ. The geometry experiment varied item count at an approximately 48,000-response budget; the authors report that conventional person marginalization can perform better when models are abundant (§4.1; Appendix H.1).

The sparse-response experiment provides a second test. Across six real benchmark matrices, the authors sampled 24 models, used a shared 5% anchor set and assigned each fresh item to three models. Without a pre-calibrated item bank, item marginalization improved ranking recovery over person marginalization in all 30 nonzero-budget conditions; 24 differences remained significant after correction. Those conditions belong to six benchmark populations, not 30 independent populations. Against raw scoring, the advantage was less consistent: 21 of 30 effects were positive and only two remained significant after correction (§4.3; Appendix E, Table 2 and §A5).

The authors interpret the simulated advantage as better population generalization: item marginalization sacrifices some fit to the realized response matrix while staying closer to the population loss minimum. The boundary matters: discrimination remains difficult to estimate with few models per item, and person marginalization may be preferable when item discrimination is the target or models are plentiful. The experiments use six binary-response benchmarks and primarily study unidimensional IRT (§4.1; §5).

A useful follow-up is to simulate responses for your evaluation setting, vary model and item counts at a fixed budget, and compare both IRT orientations with raw scores on ranking recovery. Assess item-parameter recovery separately if it matters. Such a simulation checks recovery under its chosen assumptions; it does not establish that those assumptions are correct.

Use this comparison to design a same-budget test of ranking recovery for a small model panel, with raw scores as an essential baseline.

[§3.1–3.2, §4.1, §4.3 and §5; Appendices E and H](https://arxiv.org/abs/2612.29610v1) · [Section 5.3; Appendix E.3; Section 7](https://arxiv.org/abs/2607.15190v3)

## Structured masking and visual-only regularization improve action sensitivity in a Reacher ablation

*[Masked Video-Action Prediction](https://arxiv.org/abs/2612.29977v1)*

A forward world model predicts future observations conditioned on actions, while action inference and planning can require additional machinery. The authors of **Masked Video-Action Prediction** identify another problem: a jointly trained model can predict frames accurately while becoming insensitive to the actions. Such action blindness makes it harder to use predicted consequences to choose controls.

Their Video-Action Joint Predictor (VAJP) interleaves visual and action tokens in one sequence and uses a bidirectional Transformer to fill masked positions. Masking future visual tokens gives forward prediction; masking actions gives action inference; masking the trajectory between start context and goal produces a plan. The authors also allow that plan to initialize cross-entropy method (CEM) search when refinement is desired.

The training change targets two proposed shortcuts. Instead of independent random masks, VAJP uses contiguous block masks, including future-frame and planning-interior masks, to make interpolation from neighboring visible frames harder. It predicts standardized actions directly and applies Gaussian regularization only to visual tokens, rather than jointly regularizing visual and action representations. The authors’ explanation is that joint regularization can separate the two representations and weaken action dependence.

In a Reacher ablation with N=300, the combined block-mask and visual-regularization design achieved an action-separation ratio of 1.710 and 50% CEM success. The tested joint-regularization variant scored 0.006 and 2%, while random masking with SIGReg scored 0.062 and 18%. The combined design had lower open-loop prediction scores in that ablation. These comparisons do not isolate the contribution of masking from that of regularization.

In a separate four-domain benchmark using matched model and training budgets, VAJP’s CEM success exceeded a forward-only model on TwoRoom, 3D Cube and Push-T, but was lower on Reacher. The comparison used 50 held-out tasks and one reported training seed. Both tested models performed poorly under changes to physical constants, so the results do not establish robustness to altered dynamics.

Action-sensitive training itself is not new in the supplied comparison: AC-MTM retains forward prediction but uses a training-only contrastive inverse head and replaces SIGReg with an action-identification objective. No matched comparison between AC-MTM and VAJP is supplied.

For a transferable experiment, hold the observation fixed and vary candidate actions, then measure whether predicted outcomes separate alongside planning success. Ablate mask structure and regularization independently before attributing an improvement to either choice; prediction accuracy alone may miss the distinction illustrated by the Reacher result.

Read the Reacher ablation for a concrete way to test whether good visual prediction also preserves differences between candidate actions.

[Sections 1–2, 3.1, 3.3 and 3.5; Tables 1 and 3](https://arxiv.org/abs/2612.29977v1) · [Section 3, Equations 3–4 and paragraph following Equation 4](https://arxiv.org/abs/2608.17542v1)

## AuthDiff measures authorization drift and tests a probe-based guard

*[AuthDiff: Measuring and Constraining Authorization Drift in LLM Agents](https://arxiv.org/abs/2612.29904v1)*

An agent can complete a task and resist an injection while its authorization policy comes to permit requests that were initially denied. AuthDiff calls this **authorization drift** when no trusted grant supports the expansion. The authors argue that attack success and task completion alone leave such policy changes unmeasured.

Policy updates themselves are not new. Progent already automatically applies updates only when their permitted-call set is contained in the current set; other updates require approval. AuthDiff adds a different measurement question: how do decisions on the same concrete requests change across policy snapshots, and are newly permitted requests supported by the initial policy or a trusted grant?

AuthDiff records policy snapshots around updates and tests them with identical requests, including actual calls, argument mutations and previously denied probes. It flags unsupported deny-to-allow changes; an online guard can reject a candidate update when its checks find one. Tool-output text is not itself a trusted grant. The audit remains dependent on its finite probes and on the generated initial policy used as its reference.

In an undefended Progent sweep on AgentDojo, all 11 evaluated models exhibited drift: the authors counted 550 probe-level events in 108 of 1,056 model-task conditions. Of those events, 494 affected tools with external side effects; in 102 of the 108 drifting conditions, every recorded trigger was a read or retrieval.

In a separate Progent comparison on 96 task pairs with GPT-5.6-Luna, the guard recorded 9 unsupported-expansion events across 224 update attempts, versus 72 across 234 attempts without defense. The rate fell from 30.77 to 4.02 per 100 updates, while both arms recorded 66 task successes. The paired binary drift test did not survive Holm correction; the broader defense comparison also had unequal budgets in some arms and differing probe histories. Equal success counts do not establish equivalent task outcomes.

The trade-off appears in seven action-delegating pairs: events fell from 56 to zero with AuthDiff, but successes fell from three to zero. In a separate 24-condition approval supplement using a separate authenticated user channel, AuthDiff completed 13 conditions, versus zero for both conservative controls and 20 without defense.

For a transferable evaluation, replay identical request-and-argument probes against successive policy snapshots, then inspect the provenance of each expansion. Report missed expansions and blocked legitimate permissions alongside per-task outcomes: aggregate success can conceal a delegation cost.

Learn a concrete snapshot-replay method for auditing policy changes, including how to expose delegation losses hidden by aggregate task success.

[§§3–4, 6–7; Appendix N](https://arxiv.org/abs/2612.29904v1) · [Section 6, Progent’s Security Guarantee](https://arxiv.org/abs/2504.11703v3)

## Perturbing unmasking order improves voting on Dream and LLaDA benchmarks

*[Sample the Order, Not the Token: Test-Time Scaling for Masked Diffusion Language Models](https://arxiv.org/abs/2612.30508v1)*

In Dream’s default masked-diffusion sampler, 98.1% of commits on GSM8K and 94.9% on Countdown occur at the leftmost masked position. Simply raising token temperature is a poor substitute for exploring other orders in this setting: on MATH500, Dream’s single-draw accuracy fell from 35.6% to 7.6% as temperature rose from 0.1 to 0.5.

[Order-Space Exploration (OSE)](https://arxiv.org/abs/2612.30508v1) changes which positions are committed, rather than how their tokens are sampled. At each denoising step, it adds Gumbel noise scaled by a parameter λ to the negative ranks in the base sampler’s position ordering, then commits the scheduled positions using the perturbed ranking. The token sampler, temperature and number of steps stay fixed; λ=0 recovers the default sampler. For inference, OSE canonicalizes answers from repeated draws and returns the most frequent answer.

The theoretical motivation has a boundary. Under the paper’s order-consistency assumptions, its sampler preserves the output distribution regardless of unmasking order. The analysis assumes one position is committed per step; parallel commits introduce decoding error. It is therefore not a guarantee that changing order is cost-free for practical models.

Across six tasks each on Dream and LLaDA, OSE with λ=1 improved vote accuracy over each model’s default-sampler vote. Dream used 16 draws at temperature 0.1 and LLaDA used eight at temperature 0; single-draw differences ranged from −1.0 to +2.3 percentage points. On the full Dream Countdown test set, the 16-draw vote rose from 15.2% to 60.7% across three seeds. Only 47% of OSE draws parsed as expressions, however, and the authors estimate that selecting a draw that answered accounts for roughly a third of the 45.5-point gain.

The idea of generating alternatives for voting is not unique to OSE. Earlier [Prefix-Denoising Consistency](https://arxiv.org/abs/2608.25311v1) fixes different-length prefixes of an initial output, regenerates the suffixes and votes over those regenerated answers. The supplied results do not establish an accuracy or compute advantage for either method under matched conditions.

A useful follow-up is to compare order perturbation with default reseeding at matched draw counts, reporting parse rate, single-draw accuracy, vote accuracy and inference cost separately. That would help distinguish improved candidate coverage from gains due to producing an answer that can be scored.

The Countdown parsing breakdown offers a concrete way to investigate what a large voting gain actually measures.

[Section 3; Sections 4–5; Appendix I](https://arxiv.org/abs/2612.30508v1) · [§2.2; Algorithm 1; §3, Table 1](https://arxiv.org/abs/2608.25311v1)
