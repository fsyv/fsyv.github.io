---
title: "生态韧性与预警：理论框架和受控酵母实验"
date: 2026-10-15
draft: false
tags: [ecology, dynamics, evidence]
id: "e0033c02-0663-4d8f-acaf-f1dae41f82dd"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

本页合并相互补充的来源记录，不重复存储完整解释。前两份于2026-10-15读取，2026-12-03新增Dai等2012原实验，2026-12-10增读2015后续；每份阅读范围分别保留，均属于近期发现的旧资料。

## Holling-1973

- 作者：C. S. Holling。
- 标题：*Resilience and Stability of Ecological Systems*。
- 书目：1973-11-01，*Annual Review of Ecology and Systematics* 4:1–23；[DOI 10.1146/annurev.es.04.110173.000245](https://doi.org/10.1146/annurev.es.04.110173.000245)。
- 实际材料：[UCF 托管期刊扫描](https://sciences.ucf.edu/biology/d4lab/wp-content/uploads/sites/23/2024/08/Holling-1973.pdf)，共 24 个 PDF 页面，首张为 JSTOR 封面，印刷 p.n 对应 PDF 第 n+1 页。
- 实读范围：印刷 pp.1–6 引言/Some Theory，p.14 定义段，pp.17–21 Synthesis/Measurement/Application；其余只检索上下文，不记为全文。IIASA 入口及重印本被 Anubis 拒绝，未以它们的页码作为证据。

**来源事实：**p.17 将 stability 定义为扰动后返回平衡的能力，将 resilience 定义为吸收变化仍维持系统关系的能力；pp.3–6、19–20 讨论吸引域及边界。这里须保留“按 Holling（1973）术语”，不将不同作者同名术语自动等同。

## Scheffer-2009

- 作者：Marten Scheffer、Jordi Bascompte、William A. Brock、Victor Brovkin、Stephen R. Carpenter、Vasilis Dakos、Hermann Held、Egbert H. van Nes、Max Rietkerk、George Sugihara。
- 标题：*Early-warning signals for critical transitions*。
- 书目：2009-09-03，*Nature* 461:53–59；[DOI 10.1038/nature08227](https://doi.org/10.1038/nature08227)。
- 实际材料：[大学托管 PDF](https://pdodds.w3.uvm.edu/files/papers/others/2009/scheffer2009a.pdf)，共 7 页，印刷 p.53 对应 PDF 第 1 页。
- 实读范围：pp.53–55 Theory、Boxes 1–3、Figures 1–2 图注；pp.57–58 Outlook。网页抓取超时后在内存成功读取 PDF；未将全文存入仓库。p.56 空间/混沌/实证展开、引用研究与补充材料未深入核验。

**来源事实：**Fig.1（p.54）在所示接近灾变分岔的模型路径中描述吸引域缩小与恢复变慢，使用的 resilience 范围不与 Holling 的术语直接相同。Box.2 的平衡点交换稳定性例子是 transcritical bifurcation。Box.3 的统计预警依赖局部指数恢复与加性随机扰动；pp.57–58 讨论突发驱动、噪声变化、短序列、滤波与测量噪声的漏报误报问题，未将跃迁时间视为可普遍准确预测。

## Dai-2012

- 作者：Lei Dai、Daan Vorselen、Kirill S. Korolev、Jeff Gore。
- 标题：*Generic Indicators for Loss of Resilience Before a Tipping Point Leading to Population Collapse*。
- 书目：Science336(6085):1175–1177，2012-06-01；[DOI10.1126/science.1219805](https://doi.org/10.1126/science.1219805)，[PubMed题录](https://pubmed.ncbi.nlm.nih.gov/22654061/)。原刊收稿2012-01-30/接受04-27；镜像目录2024不是发表日期。
- 实读：[UCF托管原刊PDF](https://sciences.ucf.edu/biology/d4lab/wp-content/uploads/sites/23/2024/08/Dai-etal-2012.pdf)，2026-12-03读3页主文全段与Fig1–3图注，无图像视觉核验。未读SOM/FigS1–S9/TableS1、原数据或复算。

1175–1177页/Fig1：蔗糖共享的低密度生长劣势、每日固定稀释与初密度对照，支持稳定/不稳定固定点及折叠路径。1176–1177页/Fig2：稳定4天后，第5天30g/L NaCl持续1天的盐冲击，测指定有限扰动耐受；不等同微小恢复率或瞬时状态脉冲。Fig3：固定条件、至少46个平行种群×5天，按日去均值，相邻日偏差配对；相关时间超过一周是拟合时标，不是预警提前量。原文另报指数返回时间增加，但其FigS5/算法本轮未读，保留为作者报告。

[Dryad数据DOI10.5061/dryad.p2481134](https://doi.org/10.5061/dryad.p2481134)及[数据页](https://datadryad.org/dataset/doi:10.5061/dryad.p2481134)可核作者、2012-06-01和data_bifurcation/data_indicator/data_saltshock/README目录；API元数据200、version1/lastModification2020-06-24不视为新实验。实际ZIP/README下载403，未读任何成员；[Science补充](https://www.science.org/doi/suppl/10.1126/science.1219805/suppl_file/dai.som.pdf)重定向cookieAbsent未取。不能由目录声称数据复现。

## Dai-2015

- 作者：Lei Dai、Kirill S. Korolev、Jeff Gore。
- 标题：*Relation between stability and resilience determines the performance of early warning signals under different environmental drivers*。
- 书目：PNAS112(32):10056–10061，online2015-07-27、issue2015-08-11；[DOI10.1073/pnas.1418415112](https://doi.org/10.1073/pnas.1418415112)，[PMC主文](https://pmc.ncbi.nlm.nih.gov/articles/PMC4538670/)。近期读取旧资料，非新发表。
- 2026-12-10两指定范围deep：主文Results/Figs1–5图注、Discussion/Methods；[MIT归档](https://dspace.mit.edu/entities/publication/2c80ed56-b142-4d4d-bc59-6dbca442a950)内[主文+SI合本](https://dspace.mit.edu/server/api/core/bitstreams/722431f5-ec36-4c91-a7d7-4a320fc3ad16/content)实际取得2387061B、SHA256 c29d13f9ec1f3c0740dd6232cb90c3d909e3012dfe9d82e34801c139846bfb0a；32PDF页为封面1+主文6+SI25。指定读SI印2–6/PDF9–13方法、TableS3印9/PDF16、TextS1–3印10–13/PDF17–20、FigS4印18/PDF25；其余仅定位图注，不称全文。
- 研究员视觉成功核PDF12的恢复率/余量估计、PDF16参数和20条件路径、PDF25梯度符号。PDF9图像输出截断未计成功；文本CFF警告处以关键页视觉补核。

主文Figs2–4与SI方法分别估每日映射局部恢复率和稳定/不稳定密度的绝对距离；按相同绝对距离比较稀释与蔗糖两驱动。动态Fig1的CV趋势显著，但两路径自相关Kendall τ=.27/.09均不显著。每日去平行群体均值不等于对单条时序充分去趋势，不能将图注的提前3日推广为预警保证。

Fig5联合反相关是现象模型模拟；TableS3与SI限定每日两阶段增长、参数及20等距条件，TextS3另以transcritical玩具模型讨论边界。研究员与主控独立重建确定映射，核20点上绝对余量下降而恢复率上升，并发现比例余量/对数距离反而增加；数字及扰动含义在[知识增补](../notes/ecological-resilience-and-early-warning.md#driver-paths-and-disturbance-units)。这是模型计算，不是原数据拟合、作者程序运行或完整实验复现。

PMC补充验证页、PNAS403、EuropePMC返回XML及超时、MIT标准download405均未取到目标，最后MIT内容API成功；不将失败入口算已读。主文所指2015 Dryad只见指针未打开，不宣称已读数据。2012 Dryad本日再取README_indicator25340、data_indicator25339、README25341仍403；元数据version1/2020-06-24修改时间不是新数据，旧FigS5和原成员仍未读。

## Support-and-limits

**AI 候选解读：**前两篇支持把局部恢复、状态边界与扰动过程分开提问，不支持在任意系统间用恢复率单独排序有限扰动容限。[完整解释](../notes/ecological-resilience-and-early-warning.md)中的三次方教学模型、AR(1) 方差数值与存储结构类比均为另行标记的 AI 推理，不是原文模型或实证结论。

[生态与动力学地图](../maps/ecology-and-dynamics.md)给出阅读顺序。现有原研究报告补充了受控实证，但尚无原数据读取、预警效果复现或跨系统映射验证；资料事实的核对不等于认可全部实证应用或追读全部引用。
