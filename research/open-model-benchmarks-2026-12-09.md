# Open decision models compared on shared tests

9 December 2026 · [Live presentation](https://dasheffie.github.io/decision-model-presentations/#overview) · [Presentation snapshot and scoring code](https://github.com/dasheffie/decision-model-presentations/blob/c623228aac24443b7255576701a342833340072a/decision-models-combined.html)

**Keep Bison 1 as the open baseline. Give all four challengers a direct test on the same workload.** The original five indices cover two of the four challengers’ 20 possible scores. The best common public test covers six of the seven open candidates. I found no single independent evaluation of all seven under a common protocol.

The presentation’s default foundation filter and measured three-index score define the comparison group. With 20% of GPU memory reserved for runtime, **Bison 1 and Span-02** form the self-hosting cost and performance frontier. **Groundhog 1** joins the comparison because it reaches the frontier with a 30% reserve, when Bison no longer fits. All three are on the open API cost frontier. The four challengers have incomplete measurements and remain eligible for evaluation. The presentation flags d1-2B for a [commercial license check](https://huggingface.co/LiquidAI/d1-2B/blob/main/LICENSE).

## 1. The five original indices

Raw values checked on 9 December. Lower is better for Drift. Higher is better for the other four. A dash means I could not verify a result for that model and protocol. The first three columns of numbers supply the three-index score.

| Model | [Decision Drift](https://decisiondrift.dev/models/) ↓ | [AIM System One](https://aimultiple.com/system-one) | [DecisionBench Overall](https://www.decisionbench.lol/leaderboard.json) | [Decision Index Full](https://huggingface.co/datasets/multimodalart/decision-index-leaderboard) | [JevBench Capability](https://benchmarkheaven.com/jev-models/v1.8.30) |
|---|---:|---:|---:|---:|---:|
| Bison 1 | 65 | 54.72 | 88.0 | — | [85.5](https://benchmarkheaven.com/jev-models/api) |
| Groundhog 1 | 454 | 52.57 | 71.7 | — | [80.9](https://benchmarkheaven.com/jev-models/api) |
| Span-02 | 33 | 49.64 | 57.6 | [59.07](https://huggingface.co/datasets/multimodalart/decision-index-leaderboard/viewer/leaderboard/test?p=1) | [69.3](https://benchmarkheaven.com/jev-models/respan-span-02) |
| [H2O Lightning 4B Nemotron Nano](https://huggingface.co/h2oai/h2o-lightning-4b-nemotron-nano) | — | — | — | — | — |
| [Nemotron Diffusion Decision Lab 8B](https://github.com/pst2154/Nemotron_Jev/blob/3b60fdc2d2be70ef8c49d73d2dece8998141adeb/evaluation/jevbench-8b/README.md) | — | — | — | — | [47.5](https://benchmarkheaven.com/jev-models/nemotron-diffusion-8b) |
| [Nemotron Diffusion Decision Lab 14B](https://github.com/fstandhartinger/jevbench/issues/34) | — | — | — | — | — |
| [Liquid d1-2B](https://huggingface.co/LiquidAI/d1-2B) | — | — | — | [34.39](https://huggingface.co/datasets/multimodalart/decision-index-leaderboard/viewer/leaderboard/test?p=2) | — |

Both verified challenger scores already appear in the presentation. None of the four has a verified score on any of the three primary indices. The two additional indices cannot substitute for those three.

- **Identity.** AIM’s H2O-Lightning-4B entry lacks the Nemotron Nano identifier. [H2O distinguishes the two checkpoints](https://huggingface.co/h2oai/h2o-lightning-4b-nemotron-nano). Hosted Liquid d1, d1.2 and d1.3-ultra and the earlier 3B model are distinct from LiquidAI/d1-2B.
- **Test names.** [Liquid’s technical report, section 11](https://arxiv.org/html/2612.00514v1#S11) lists 77.1 on [Hanno Labs DecisionBench v1](https://github.com/Hanno-Labs/decision-bench), 85.2 on [decisionbench.ai v4](https://decisionbench.ai/), 58.8 on Fast Decisions and 75.5 on ImajevBench v2.0-lite. These are separate tests. The presentation uses [decisionbench.lol](https://www.decisionbench.lol/).
- **Serving conditions.** JevBench lists Bison and Groundhog as unranked full-set hosted measurements. The 8B score describes the pst2154 implementation on an H100. Its 1,500 decisions had a median of 24 ms and a 95th percentile of 36 ms on local loopback. Draws and serving paths differ. Use the Capability scores as context and measure deployment latency separately.

## 2. The widest direct comparison

The public JevBench set has 231 examples. Results come from different operators and software versions. Each model name links to the run. The three rightmost columns show correct answers. This is public accuracy, separate from JevBench Capability.

| Model and configuration | Correct / 231 | Accuracy | Easy / 48 | Standard / 72 | Hard / 111 |
|---|---:|---:|---:|---:|---:|
| [Bison 1, hosted](https://huggingface.co/datasets/pratikgx/bison-1-m5-pro-mac-mini-bench) | 218 | 94.37% | 48 | 72 | 98 |
| [Groundhog 1, hosted](https://huggingface.co/pratikgx/groundhog-1-MLX-4bit) | 210 | 90.91% | 48 | 72 | 90 |
| [Span-02, submitter run](https://github.com/fstandhartinger/jevbench/issues/215) | 208 | 90.04% | 48 | 72 | 88 |
| [H2O Lightning 4B Nemotron Nano, as shipped](https://huggingface.co/h2oai/h2o-lightning-4b-nemotron-nano) | 192 | 83.12% | 48 | 71 | 73 |
| [Nemotron Diffusion 8B, inherited ordering](https://github.com/pst2154/Nemotron_Jev/blob/3b60fdc2d2be70ef8c49d73d2dece8998141adeb/evaluation/jevbench-8b/README.md) | 172 | 74.46% | 48 | 61 | 63 |
| [Nemotron Diffusion 14B, original order](https://github.com/fstandhartinger/jevbench/issues/34) | 161 | 69.70% | 48 | 55 | 58 |
| [Liquid d1-2B, split unverified](https://arxiv.org/html/2612.00514v1#S11) | — | — | — | — | — |

**Difficulty explains most of the gap.** All six scored 48/48 on easy examples. Bison answered 26 more questions correctly than H2O, including 25 more on the hard set. Compare by difficulty before choosing a model for routine work.

**Configuration matters.** Local 4-bit MLX scored 221/231 for Bison and 206/231 for Groundhog. The hosted rows above keep the serving mode consistent for those two. [Changing 14B answer order and internal codes](https://github.com/pst2154/Nemotron_Jev/blob/perf/nemotron-diffusion-8b/POSITION_ORDERING.md) raised its result to 174/231 (75.32%). The developer selected that rule on public examples. The 8B run inherited it. Neither run independently validates the rule on unseen cases.

**Liquid reports 77.9 on JevBench v1.4.1.** The [release](https://github.com/fstandhartinger/jevbench/blob/main/docs/RELEASE-v1.4.1.md) reports multiple metrics and includes 308 sealed decisions. [Liquid](https://arxiv.org/html/2612.00514v1#S11) does not specify a 231-question denominator. A direct run on the public set would fill the single missing row.

**Other reference points.** [Novyn](https://huggingface.co/novyn/novyn-looped-decider-v0_9) measured hosted d1.2 at 205/231 (88.74%) and d1.2 Ultra at 210/231. I could not verify a public-set result for d1.3-ultra, the other hosted Liquid model on the overall API frontier. Novyn also reports Decider v1.3 at 208/231, Jev 1.14 at 209/231 and Jev 1.13 at 200/231. GPT-6 Luna Decisions scored 207/231 with Novyn and 211/231 in the [Drex paper, table on page 43](https://arxiv.org/pdf/2611.07854#page=43). Retain both sources to show variation between implementations.

## 3. Comparisons against Span-02

Span-02 has the widest coverage. Each row below is one comparison. Different rows use different questions or scales. Percentages indicate accuracy. Index scores are points.

| Test | Span-02 | H2O Nemotron 4B | Diffusion 8B | Diffusion 14B | d1-2B |
|---|---:|---:|---:|---:|---:|
| [Decision Index public text](https://github.com/apolinario/decision-index) | [63.62](https://huggingface.co/datasets/multimodalart/decision-index-leaderboard/viewer/leaderboard/test?p=1) | [53.20](https://huggingface.co/h2oai/h2o-lightning-4b-nemotron-nano) | — | — | [51.10](https://huggingface.co/datasets/multimodalart/decision-index-leaderboard/viewer/leaderboard/test?p=2) |
| [System 1, 31 October, 1,342 cases](https://etsabary.github.io/system-1-decision-benchmark/local_updates_2026-10-31/report.html) | 1,127 (83.98%) | 823 (61.33%) | — | — | 795 (59.24%) |
| [System 1 v2, 1,934 cases](https://etsabary.github.io/system-1-decision-benchmark/report.html) | 1,425 (73.68%) | [1,083 (56.00%)](https://etsabary.github.io/system-1-decision-benchmark/system1_v2_presentation_2026-11-01/not_in_main.html) | — | — | — |
| [Werdykt 2.0, 5,000 cases](https://basal.si5.pl/en/benchmark/) | 80.24% | — | 51.54% | — | — |
| [Decision Index Vision Full](https://huggingface.co/datasets/multimodalart/decision-index-vision-leaderboard) | 65.77 | — | — | — | 57.91 |

- H2O ran the public text test with its shipped configuration on 140,178 scored rows. It reports 53.22 with trimming disabled. The [official kit](https://github.com/apolinario/decision-index) preserves the v0.3 public suite for v0.4. Full uses private cases only.
- System 1 used a hosted Span-02, an RTX 2060 for H2O and an Apple M2 for d1-2B in October. The v2 release retained H2O’s results in an archive below its display cutoff. The longer v2 test reuses the original 1,342 cases. Counting both as independent votes would overstate the evidence. The [provisional v5](https://github.com/etsabary/system-1-decision-benchmark) uses 1,456 cases and lacks a verified run for these four challengers.
- Werdykt averages 20 groups across English and Polish. Local Span-02 with reasoning off used an RTX PRO 6000. The 8B implementation used an H100. On English alone the scores were 81.08% and 54.36%. With 300 ms and 750 ms reasoning budgets, Span-02 reached 81.38% and 85.58% overall. Keep those runs separate.
- Vision Full tests images. The public and private scores were 70.69 and 60.85 for Span-02, and 64.43 and 51.38 for d1-2B. Only use these results for workflows that include images.

### Where d1-2B loses ground

| [Decision Index text v0.4.1](https://github.com/apolinario/decision-index) | Public | Private, familiar skills (60%) | Private, new domains (40%) | Full | Median / p95 latency |
|---|---:|---:|---:|---:|---:|
| [Span-02](https://huggingface.co/datasets/multimodalart/decision-index-leaderboard/viewer/leaderboard/test?p=1) | 63.62 | 58.95 | 59.26 | 59.07 | 33.0 / 822.4 ms |
| [d1-2B](https://huggingface.co/datasets/multimodalart/decision-index-leaderboard/viewer/leaderboard/test?p=2) | 51.10 | 44.64 | 19.02 | 34.39 | 94.7 / 224.9 ms |
| Score difference | 12.52 | 14.31 | 40.24 | 24.68 | — |

New domains account for 16.10 of the 24.68 Full points separating the models (40% × 40.24), about 65%. d1-2B had a slower median but a lower reported 95th-percentile latency. Test both on the same hardware before drawing a latency conclusion. Keep the components out of any composite that already counts Full.

## 4. How the updated Drift data affect the headline

The [9 December Drift board](https://decisiondrift.dev/models/) moved since the [7 December ranking snapshot](https://github.com/dasheffie/decision-model-presentations/blob/c623228aac24443b7255576701a342833340072a/decision-models-combined.html). This sensitivity check updates Drift only. AIM and DecisionBench stay fixed.

| Model | Drift, 7 → 9 Dec | Drift percentile, 7 → 9 Dec | Three-index points, snapshot → sensitivity |
|---|---:|---:|---:|
| Bison 1 | 30 → 65 | 50 → 30 | 92.58 → 90.65 |
| Groundhog 1 | 60 → 454 | 40 → 0 | 73.55 → 69.68 |
| Span-02 | 40 → 33 | 45 → 45 | 51.45 → 51.45 |

The ten updated reference values in presentation order are 7, 102, 16, 33, 381, 18, 21, 351, 56 and 16. A lower Drift value earns 10 percentile points per win and 5 per tie. The three-index calculation is (4.5 × Drift percentile + 12 × AIM percentile + 30 × DecisionBench percentile) / 46.5. Bison still leads eligible open models. Across all eligible models, hosted d1.3-ultra ties Bison in the snapshot and leads it in this sensitivity check at 92.58.

## 5. Recommended use

1. **Show the evidence next to the cost frontier.** Include all seven models in the table. Put raw accuracy and correct counts on a separate JevBench plot, with a hard-question view and links to the runs. Keep d1-2B visible with its split marked unverified. Let readers switch to the tests in section 3. Leave blank coordinates off numeric axes.
2. **Keep the measured ranking intact.** The public JevBench results collected here pair with six open models that have measured three-index scores across four labs. These are Bison and Groundhog, Span-02, Decider v1.3 and [Drex v1.5 and v2.0](https://arxiv.org/pdf/2611.07854#page=43). The [presentation’s estimation rules](https://github.com/dasheffie/decision-model-presentations/blob/c623228aac24443b7255576701a342833340072a/decision-models-combined.html) require ten models from five labs. Even the highest Nemotron count, 192, falls below the observed 196–218 range and its 10% extension to 193.8. Revise the coverage note when adding these results. Extra runs of one model do not increase the model count.
3. **Close the public gap, then run an independent comparison.** Reproduce d1-2B on the same 231 questions. Freeze the seven configurations and score the same unseen work items with the same deadlines, scoring rules and randomized answer orders. Report routine, hard and unfamiliar cases separately. Calculate paired confidence intervals from per-item outcomes. Weight the totals by the expected production mix.
4. **Compare deployment options at the same service level.** Measure accuracy, invalid responses, calibration, p95 latency and cost per correct decision, including retries and fallback. Test H2O alone and with Bison handling uncertain cases. In [H2O’s routing experiment](https://huggingface.co/h2oai/h2o-lightning-4b-nemotron-nano#routing-thresholds), a 0.9 confidence cutoff retained 38.7% of cases at 97.3% accuracy and escalated 61.3%. Those figures apply only to that test. Include both stages in the cost and compare with Bison alone. Plot the lowest-cost configurations meeting the agreed quality and latency targets.
5. **Refresh the ranking as one dated release.** Recheck all five boards, recompute reference percentiles, refit estimates and regenerate the frontiers together. Preserve the earlier snapshot for comparison.

The live presentation received the requested headline and scope clarification only. The comparisons and recommendations here are research for the next revision.
