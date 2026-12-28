---
title: "Valse 与 Jannesari：前缀缓存陷阱的更新定律"
date: 2026-11-10
draft: false
tags: [kv-cache, serving, queueing]
id: "acb0d099-d417-4928-805d-f5c6983ec1e5"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Akshat Valse、Ali Jannesari，*Inside the Trap: A Renewal Law for Prefix-Cache Collapse in LLM Agent Serving*，2026，[arXiv:2611.08902v1](https://arxiv.org/abs/2611.08902v1)。首次提交 2026-11-06T02:44:08Z，11-09 官方公告。本轮指定读取 [HTML](https://arxiv.org/html/2611.08902v1) §2/Table 1、§3/F1–F6/Lemma 1/Theorems 1–2/Proposition 1/Corollary 3、§4/Table 2/§4.1、§5/Fig. 3、§7、Appendix E.7/Tables 8–9。未看 PDF 视觉、源码或运行日志，未核验注册时间戳或复现。

## Model-evidence

§3 的模型 F 将全未命中的请求视为流体，单服务器工作守恒、按请求 FIFO 服务，未结束的会话立即回队尾。每轮有正的固定服务成本，轮数有有限上界。Proposition 1 将所有现有会话未来轮次也计入总工作，给出严格低于全未命中容量时的排空时间。Lemma 1 的更新方程和 Theorem 1 的渐近解给出服务轮次构成、完成率与积压斜率。Theorem 2 分开两种贡献，一种来自结束轮次分布，另一种来自较早轮次的较低成本。§4.1 中，标准负载的截断几何轮数和增长的每轮成本使渐近完成率为排空阈值的 1.223 倍。近固定轮数的 MIRROR 对照中，轮数效应压过成本增长，模型比值为 0.771。

## Engine-comparisons

标准对照在单张 A100 80GB 上以 SGLang 0.5.22 运行 Qwen2.5-7B，KV 池为 30 万 token。合成会话使用随机 token，后续轮次以缓存覆盖提示过半为命中。实验的 $\lambda_{\mathrm{ref}}$ 来自关闭缓存的 32 会话测量。模型 F 对标准和 MIRROR 两类负载分别估计 $\lambda_{\mathrm{miss}}/\lambda_{\mathrm{ref}}$ 为 1.004 和 1.046，两个标尺需区分。MIRROR 将轮数改为成功参数 1/1000、上限 20 的截断几何分布，约 98% 恰好 20 轮。§4.1 的观测指标是指定时间窗的完成率及完成波峰，0.771 属于模型渐近量。

§5 的 CUT-A 和 CUT-B 在已有缓存陷阱时削减到达，并沿用同一 300k A100 标准合成工作负载。CUT-A 于 2400 秒由 1.65 降至名义 1.15 倍参考率，三次实际入流为 1.12–1.20 倍。匹配的不降流运行完成率为 1.32–1.41 倍。三次均零后续轮命中至 8700 秒，区间 [3000,8700) 的积压斜率为 +0.0040、−0.0022、+0.0029 会话/秒。CUT-B 的名义入流为参考率的 0.85 倍，三次积压斜率均为负，窗口末仍积压 77–140 会话。比较规则在预报可见后确定，测试排除了指定的固定速率比较对象，其他中间模型仍可能拟合这些有限窗数据。

同节另测试限制同时活跃的会话数。在单卡 300k 与原生缓存池两类设置，作者重放相同供给负载，以匹配的新服务运行比较。R1/R4 共九次在陷阱中启用上限 20 或 64。客户端在工具边界暂停会话并优先恢复它们，队列清空 300 秒后移除上限。按论文规则九次均恢复且无丢弃，暂停会话的平均等待代价为 386–569 秒，各次移除限额后追踪 2560–4720 秒。该干预结果限于论文合成负载、客户端机制和比较窗口。

## Support-and-limits

支持[已有会话压力解释的全未命中分支](../notes/session-cache-pressure-and-metastability.md#all-miss-renewal)。Lu 等不同引擎和负载下的低复用反馈模型可解释进入陷阱，模型 F 则显示陷阱内完成的会话构成也会变化。论文的会话完成率与按延迟限制筛选的会话 goodput 有不同成功分母。实际引擎可并行、抢占、恢复命中，现有比较未证明真实系统的排空阈值等于模型值。研究价值高在区分恢复标尺，启发价值高在识别完成者构成偏移。给定假设的数学结论可核，实测可靠性中，未独立复现。

## Rescue-artifact

2026-11-11 指定增读论文所链接的 [作者实现 trap-arxiv-v1](https://github.com/AkshatValse/surviving-llm-stampede/tree/7bb94b768dc209ff43894f5f602716024dc9f7c6)，固定提交 `7bb94b768dc209ff43894f5f602716024dc9f7c6`。原论文与此实现为同一研究。代码定位为 [gate.py L155–223](https://github.com/AkshatValse/surviving-llm-stampede/blob/7bb94b768dc209ff43894f5f602716024dc9f7c6/src/agentload/gate.py#L155-L223)，[client.py L367–436](https://github.com/AkshatValse/surviving-llm-stampede/blob/7bb94b768dc209ff43894f5f602716024dc9f7c6/src/agentload/client.py#L367-L436)、[L493–516](https://github.com/AkshatValse/surviving-llm-stampede/blob/7bb94b768dc209ff43894f5f602716024dc9f7c6/src/agentload/client.py#L493-L516)、[L637–649](https://github.com/AkshatValse/surviving-llm-stampede/blob/7bb94b768dc209ff43894f5f602716024dc9f7c6/src/agentload/client.py#L637-L649)，`analysis/rescue_prereg.py` L65–122 和 `analysis/rescue.py` L645–676、L1110–1129。前两者分别控制等待队列和会话轮次，后两者定义固定时点方案与派生统计。客户端只在下一轮发出前让超额会话腾槽。释放控制需启用至少 600 秒、双队列连续空 300 秒，并由 10 秒间隔检查。R1/300k 上限为 20，参考到达率倍数为 1.35 和 1.65，固定 1800 秒启用。R4/955757 上限为 64，参考到达率倍数为 4，固定 2100 秒启用。

- [R1 1.35 倍 seed 0 RESCUE 原件目录](https://github.com/AkshatValse/surviving-llm-stampede/tree/7bb94b768dc209ff43894f5f602716024dc9f7c6/results/nova/rescue_1716896x_pulled_20261031-070502/results/agentload_e2_burst/20261031-022506)与[配对 BURST 目录](https://github.com/AkshatValse/surviving-llm-stampede/tree/7bb94b768dc209ff43894f5f602716024dc9f7c6/results/nova/e2_170933xx_pulled_20261025-144558/results/agentload_e2_burst/20261024-153951)。两份 `plan.csv` 的 SHA256 均为 `c9195aadedc4b609de10427f7e7ebaa6095b6932ffd0929c331165a4878c1787`。`sessions.csv` 分别记录 1091 完成、10 截止取消和 831 完成、270 截止取消。两组失败均为零。RESCUE 的 `gate_events.csv` 在约 1800 秒启用时记录 158 活跃，约 4550 秒解除时记录 6 活跃且双队列空，全程暂停和恢复各 124 次。
- [派生 costs.csv](https://github.com/AkshatValse/surviving-llm-stampede/blob/7bb94b768dc209ff43894f5f602716024dc9f7c6/results/nova/rescue_1716896x_pulled_20261031-070502/results/rescue_paper_data/20261031-071938/costs.csv) 第 2、6、10、14、18、22、26、30、34 行为九个 RESCUE 运行。计划数等于开始数，试验所计失败均为零，期末准入和暂停队列均空，仍有 5–36 会话未完成。seed 0 的额外客户端等待合计 53.11 会话·小时，由首次准入 36.84 与暂停 16.27 组成，排除引擎请求时间。

这一增读支持[客户端恢复与固定窗验收](../notes/session-cache-pressure-and-metastability.md#client-gate-and-session-completion)。源码和限定数据可核，运行级检查涵盖一对原件与九次派生表。未重跑 GPU、独立核对九次所有原请求或核实预注册的独立时间戳。研究价值高在厘清实施与评价口径，启发价值高在同时检查两条队列、会话结果和等待代价，外部部署可靠性中。

## Fleet-evidence

Akshat Valse、Mahdi Samani、Ali Jannesari，*Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving*，[arXiv:2612.29390](https://arxiv.org/abs/2612.29390)，是对上文 2611.08902 的另编号扩展。新编号 v1 于 2026-12-17 18:50:32 UTC 首提，12 月 21 日仅查题录、摘要和作者说明。v2 于 12 月 21 日 05:24:54 UTC 提交。12 月 28 日增读 [v2 第 5.3 节、图 5a 图注和表 5](https://arxiv.org/html/2612.29390v2#S5.SS3)，以及[附录 B.5](https://arxiv.org/html/2612.29390v2#A2.SS5)的设计、路由、命中口径、表 24–25、版本变化及未完成会话处理。

四个 SGLang 0.5.22 副本各用一张 A100 运行 Qwen2.5-7B-Instruct。名义输入为每副本参考到达率的 1.35 倍。聊天、模拟编程和单轮会话占 50%、35%、15%，会话间不共享前缀。运行共 8,700 秒。这里选取从第 1,200 秒起的一分钟内向单个副本追加 400 个编程会话的三种策略。转派先以未完成词元量除以全未命中时的词元吞吐估计等待。原副本估计值超过可选最小值的两倍、且相差至少 30 秒时才转派。EC4 还要检查接收方空位和排队状态。

附录 B.5 的版本说明称，v1 的 13.7 倍只比较首个成功请求在指定窗口内就绪且最终完成的会话，漏掉此前的准入等待，两种策略选出的会话也不同。v2 用同一批运行改按计划到达选样，计入等待并保留未完成者，E4 与 EC4 的未舍入中位耗时之比为 6.35。该修订同时改变选样和计时，不能把比值变化全部归因于一项。这里依据 v2 的回顾，未另读 v1 表 21。

作者仓库固定在 [8c5f5c7](https://github.com/AkshatValse/prefix-cache-thrashing/tree/8c5f5c7fbfcc2dc28caab9967c435c966eed1704)。支持[按整会话时限比较路由](../notes/session-cache-pressure-and-metastability.md#fleet-deadlines)的证据分三层。

- [计划校验表](https://github.com/AkshatValse/prefix-cache-thrashing/blob/8c5f5c7fbfcc2dc28caab9967c435c966eed1704/configs/fleet/plan_checksums.json)中，同一种子的 S4、E4 和 EC4 报告相同的计划校验值和会话总数。[提取代码第 31–102 行](https://github.com/AkshatValse/prefix-cache-thrashing/blob/8c5f5c7fbfcc2dc28caab9967c435c966eed1704/reproduce/analysis/fleet_cost/extract_fleet_cost.py#L31-L102)按编号、到达时间、轮数和类别匹配常规会话。此处核对报告值和判据，未重建逐条计划。
- [逐次耗时摘要](https://github.com/AkshatValse/prefix-cache-thrashing/blob/8c5f5c7fbfcc2dc28caab9967c435c966eed1704/reproduce/analysis/fleet_cost/fleet_session_cost.json)的各策略分种子记录给出完整群体和仅完成者的中位数，以及准入等待统计。到达窗内，E4、EC4 和 S4 各有 773、0 和 480 个会话未完成。EC4 在整个实验另有 199 个窗外会话被取消。仅完成者与全体中位数在种子 821 下的排序变化是本次 AI 对照。
- [逐次完成比例](https://github.com/AkshatValse/prefix-cache-thrashing/blob/8c5f5c7fbfcc2dc28caab9967c435c966eed1704/reproduce/analysis/fleet_cost/cohorts.csv)与[作者统计检查](https://github.com/AkshatValse/prefix-cache-thrashing/blob/8c5f5c7fbfcc2dc28caab9967c435c966eed1704/reproduce/analysis/fleet_cost/verify_service.py)对应表 5 的 300、600 和 1,200 秒。表中每列分别取三个种子的中位数。S4 和 EC4 的第 95 百分位耗时分别为 1,923–2,201 秒和 1,133 秒，前者保留未完成时长上下界。本次 AI 另用数据文件里的 60 和 1,500 秒两列，按各自分母还原整数并比较五档累计数，未从论文里舍入到一位小数的百分比倒推。

这些作者汇总允许核算分组总数和排序。未读取完整证明、取得逐请求原始日志或重跑硬件，无法仅由这三组计划估计新负载下的策略胜率。
