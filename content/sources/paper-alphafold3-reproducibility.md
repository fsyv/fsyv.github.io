---
title: "AlphaFold 3：同种子跨平台的排名与成功标签"
date: 2026-11-27
draft: false
tags: [numerical-analysis, reproducibility, scientific-ml]
id: "fa284b19-b52d-4fde-91b4-69fc480c493d"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Lorenzo Pazienza，*Same Seed, Different Top Prediction: Cross-Platform Reproducibility of AlphaFold 3 Inference on TPUs, GPUs, and CPUs*，[arXiv:2611.34462v1](https://arxiv.org/abs/2611.34462v1)，首次提交 2026-11-25T14:35:24Z、11-26 公告。本轮 11-27 发现的新预印本。

实际读取 [v1 HTML](https://arxiv.org/html/2611.34462v1) I–III、IV-A–E 与表 II–IV、V-A–C、VI 及 Data/Code availability 指定主文。未读另列的 88 页 supplement、作者代码、原始 run 或逐预测评分表，未视觉核 PDF、运行 AF3 或复现。下述数据均为作者报告。

## Evidence

- III-A 固定 DeepMind AF3 v3.0.4、commit `85c4d20`、官方权重及其 hash、冻结 ColabFold 输入和 seed。60 个 PoseBusters V2 蛋白—配体 target×5 seed，每 prediction 五候选中取 full-precision score 最大者，即 300 prediction/平台。target 限 ≤1024 token、一条 protein/一个 ligand、无模板/cofactor；21 个可能训练见过。TPU v5e/v6e 与 L4 基线统一 portable XLA attention，但 TPU 有七行非官方 patch，平台不只指芯片。
- 表 II：v5e–v6e top1 翻转 54/300=18.0%，95% CI [14.3,21.7]，两 TPU 重编译均 0/300。v6e–L4 20.7% [16.3,25.3]，L4 重编译 7.3% [4.7,10.3]，超重编译 13.3 pp [8.7,18.0]。CI 按 target 配对 bootstrap 10,000 次，不按独立 prediction 二项解释。
- IV-B/C：同索引候选配体的 TPU 中位 RMSD 0.0165 Å，top1 翻转后 returned candidate 的中位差 0.18 Å。TPU 中位排名 score 漂移 0.000321，top2 margin 中位数 0.0012；margin 分析为 posthoc exploratory，不是已定位的数值因果。
- 成功定义为对实验配体的 symmetry-corrected heavy-atom RMSD <2 Å 且通过 PoseBusters 0.6.5。TPU 成功标签翻转 3.7% [1.7,5.7]；v6e–L4 3.3% [1.0,6.0]，超过 L4 重编译仅 1.7 pp [−0.7,4.3]。这是双向标签变化，不是平均质量下降。九组比较中同时 top1/成功翻转的 39 case，33 仅变 protein minimum-distance check，另六跨 2 Å，仅一 target 换 binding mode。
- IV-C 表 IV、V：仅 highest float32 matmul precision 时 v6e–L4 top1 翻转 20.7%；仅 float32 trunk 仍 20.0%。联合使用后五加速器十组 top1 翻转 0.3%–2.0%，同 seed 成功率 70.7%，原为 70.0%–71.0%，不能称更成功。运行时间 ratio 中位约 1.43–1.58，最大 token bucket 可到 2.19。deterministic flag 使 L4 重编译翻转为零，跨 v6e–L4 仍 21.0%。

## Support-and-limits

支持[固定问题之后的跨平台离散选择](../notes/numerical-conditioning-and-stability.md#af3-cross-platform-selection)，把教学算子与真实模型作者测量分开。host preparation 的 26,550 个比较一致支持已测差异不来自这一步，但未排除 trunk 内表示舍入，精确出错 operation 未知。跨五 seed 合 25 候选的 main-output 是另一 posthoc 口径，不与本页 per-seed 300 prediction 混合。

论文提供作者仓库 `lorenzopazienza/af3-cross-platform`、tag `zenodo-v1` 及 R1/R2 数据 DOI、OSF 指针；本轮未独立读取这些原件，不把它们另列为已读来源。12-04 优先核冻结评分表、候选身份和阈值。研究价值高、启发价值高，原测量可靠性中；不据结果推断所有科学机器学习结论失效。

## Rounding-and-tie-set-artifacts

2026-12-04新增读取。同一研究当前为[v2](https://arxiv.org/abs/2611.34462v2)，版本提交2026-11-29T22:12:23Z；首提与v1范围保留在上文。实际读v2 III-B/C、IV-E、V-B/C及v1对应V-B，确认圆整与近并列内容在v1已存在，不把本轮发现误作v2新增实验。

作者仓库tag `zenodo-v1` peeled至固定提交 [564883afcb00e87b5c6441657829f8fe23efed91](https://github.com/lorenzopazienza/af3-cross-platform/tree/564883afcb00e87b5c6441657829f8fe23efed91)。实际读取README、analysis/README；`analysis/rounded_score.py`全101行；`analysis/ranking_rules.py`文档及112–174的加载、197–267的指标/集合、270–284的圆整；`collect.py`读取score的指定段、`score_ligand.py`336–363；`paper_assets_isc.py`3864–3886的表定义；`NUMBERS.md`有关51.9%的行。读取作者汇总表 `paper/assets/isc/tables/TS_rules_rounded.csv`、`TS_rules_ties.csv`、`TS_rules_tieshare.csv`和`TII_headline.csv`，没有复制整个第三方代码或表到本仓库。

两位小数规则下，TPUv5e–v6e的top1翻转18.0%→11.3%，差−6.7pp，95%区间[−12.0,−1.7]；这些是作者汇总与target bootstrap，不是本轮统计复现。`ranking_rules.py`197–207把全单位的唯一winner冲突、条件于both-single的成功翻转和独立的空交集冲突分开。n1、t=.001时，v5e–v6e三项分别为3.0%唯一冲突、53.7%任一侧多候选、4.0%空交集；v6e–L4为6.0%、54.0%、6.7%。t是后验选择，需新target校准。另一个1533/2952≈51.9309%圆整计数涉及全部主实验fresh exit0的八arm及重复，分母不是300对；仅核作者汇总算术，不与本页主比较混用。

R1 [Zenodo24057470](https://zenodo.org/records/24057470)、R2 [24057544](https://zenodo.org/records/24057544)的API/records及R2 `analysis_outputs.tar.gz`下载端点均403。未读原samples.csv、mmCIF或冻结manifest，未重跑bootstrap、PoseBusters或模型。评分代码将RMSD先圆整为四位小数再比较<2，仅定位方法，不据此断言已有case误标。

支持[近并列与输出约定](../notes/numerical-conditioning-and-stability.md#near-ties-and-output-contracts)。研究价值与启发价值高，局部代码定义可靠性高、作者汇总测量中。2026-12-11仅在原逐sample归档可取、冻结身份及评分条件齐备时推进。

## Paired-scores-and-freeze-binding

2026-12-11 新增读取，旧资料首次可取，不是新论文或新版本。当前论文仍 v2；作者主分支另到 `e30be3aae59a91ce403de07533990058d6c146d3`（12-08），本轮计算固定旧发布工件，不将主分支变化混入冻结数据。

两次指定深读分别为 R2 派生逐 sample 评分/排名代码，及 R1 冻结/运行身份绑定。实际 API/下载成功；保留上节 12-04 的 403 历史。读取范围与核算如下：

- R2 [analysis_outputs.tar.gz](https://zenodo.org/api/records/24057544/files/analysis_outputs.tar.gz/content)：38923947 字节、1443 成员，SHA256 `e6a0f848fc7316867278e8fea05d558f577d7531a14b3279e7c388db1a5a6da4`，MD5 `a275f80cdfead3f94c985fe31acaf3ab` 与 API/清单一致。R2 版本 v1、11-25 发布、11-26 updated；文件更新时间不当作新研究。
- 实读 README、SHA256SUMS、`main_20261014/primary_v2/samples.csv`、`ranking_20261110/{inputs.tsv,rounded.csv,tie_tolerance.csv,report.md}`、`rounded_20261114` 对应表/报告及固定排名/评分代码。主线表为 14960 行，SHA256 `3f11ae6edf0a8c4ee92afaed23a15773d436e1d9f68b61b930de166de0f9eb01`，与 inputs.tsv 一致；PAPER_ASSETS_COMMIT 为 `564883afcb00e87b5c6441657829f8fe23efed91`。没有通读归档全部成员。
- 主线筛选 10 recycles、5 samples、fresh/r1/XLA 的三平台 4500 行，60 target×5 seed，每组 sample 0–4 唯一；每对平台 300 配对。完整精度身份翻转 v5e–v6e 为 54，v6e–L4 为 62；圆整后为 34、49。
- full 成功翻转为 11/300、10/300；t=.001 后两侧均单候选为 139、138，成功翻转为 2/139、3/138。被排除的多候选组 161、162 配对包含原成功翻转 9、7 次。唯一身份冲突 9/300、18/300，集合空交 12/300、20/300。未重做 target bootstrap 或计算新置信区间。
- 主线 225 行 missingO1 按原方案计 False，其余 4275 行由派生 RMSD/PoseBusters 字段计算成功零冲突；没有重跑坐标测量和 PoseBusters。
- R1 [freeze.tar.gz](https://zenodo.org/api/records/24057470/files/freeze.tar.gz/content)：88593215 字节，SHA256 `ad0bc82219d831f4877b93e0db114a3c49b23296c9ec2a45b22eb99be77d074e`。指定末版 `results/freeze/followups1721_20261125/manifest_sha256.tsv` 为 83954134 字节、433074 行、SHA256 `d706dffc07fec6d86471e28f062178e4f309193d3bfd6a66de47959eb3bfdd8f`。按 session/path 与 model_path/model_sha256 连接，主线 4500 及全表 14960 行均零缺失、零哈希冲突。
- R1 [session_records.tar.gz](https://zenodo.org/api/records/24057470/files/session_records.tar.gz/content)：5191386 字节，SHA256 `cdd8454ba164266bbfb4a1d1afaa24e6b2102dca60bf2d7bf56d15a41fe9e656`；900 个主线 run.json 与 samples 的 input/run_input/weights/exit_code 零不符。

研究员与主控分别重算主线指标并得到一致计数。研究员与主控亦分别完成 R1 全表模型哈希和 900 主线运行记录的连接，均无不符；具体执行范围在当日回执记录。作者说明原结构另在约 1.34 GB 的 `af3_main_structures.tar.gz`；本轮未下载原 mmCIF、重算 RMSD/PoseBusters 或运行 AF3。哈希链说明记录对应，不保证原结构质量或模型行为正确。

支持[配对原件与条件成功分母](../notes/numerical-conditioning-and-stability.md#paired-artifact-and-conditional-success)。研究/启发价值高，限定计数和身份连接可核，整体可靠性中。2026-12-18 沿原坐标、集合级成功规则与留出目标推进。
