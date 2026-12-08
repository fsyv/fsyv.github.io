---
title: "Parsons、Flack、Wagner：反射强度商与绝对结构精修"
date: 2026-11-25
draft: false
tags: [crystallography, anomalous-scattering, inverse-problems]
id: "130efd6d-c299-4013-92a2-76b3e3c9402f"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Simon Parsons、Howard D. Flack、Trixie Wagner，*Use of intensity quotients and differences in absolute structure refinement*，*Acta Crystallographica B* 69:249–259，2013，[doi:10.1107/s2052519213010014](https://doi.org/10.1107/S2052519213010014)、[作者公开重印](https://crystal.flack.ch/dox/gp5062.pdf)、[PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3661305/)。2013-05-17 在线，2013-06-01 卷期，不把检索日当首发。

2026-11-25 指定读 §1–2、式 1–6、§3.1–3.4 测量与权重、表 1 的 l-alanine B 行、§4.1/4.5/4.6/5。作者重印 PDF 12 页可取；PMC web 遇验证码，经指定文本入口恢复。两页截图超时，未视觉核验，不记全文、supplement、原始数据、独立精修或新实验已完成。

## Evidence

- §1–2、式 1：异常散射允许 Friedel 对强度不同。反演畴比例 $x$ 下，参考单畴强度 $A,B$ 形成测量值 $I_+=(1-x)A+xB$ 、 $I_-=(1-x)B+xA$ 。
- 式 6：差和商为 $Q=(I_+-I_-)/(I_++I_-)=(1-2x)(A-B)/(A+B)$ 。 $A=B$ 没有反演比例信息； $x=1/2$ 消掉配对差不等于晶体中心对称。先合并反向反射会丢掉该识别信号。
- §3、表 1：l-alanine B、100 K、Cu Kα、Bruker B 数据多重度为 25。对同一测量，传统估计 $x=-0.04$ 、标准不确定度 0.27；post-refinement quotient 估计 0.01、标准不确定度 0.04；TOPAS quotient 估计 0.01、标准不确定度 0.03。标准不确定度不是置信区间；估计为负不代表负物理比例，不能裁剪后冒充提高精度。
- §2.2/4.5：现代 area detector 不保证反射对的系统误差匹配，商不保证消掉所有误差。§3.4、§4.1/4.6/5 的配对、权重、异常值及弱信号边界须与结果同读。quotient 与 difference 的误差差别通常很小，不能据单行对照宣布商普遍更好。

## Support-and-limits

[既有衍射笔记的反演扩展](../notes/bragg-diffraction-and-structural-inference.md#anomalous-scattering-and-inversion-pairs)保留原先实因子镜像例，并用 AI 复振幅算例解释假设改变后为何可能出现反向强度差。这是对理想模型的候选推广，未把一维例子当真实原子参数、三维手性或结构唯一性证明。

研究价值高，给到期的镜像歧义问题增加原始方法和同数据比较；启发价值高，说明平均化可能抹掉识别所需的不对称。11-25 阅读范围的可靠性中：指定原文可定位，当时没有配对原数据、系统误差复算或独立精修；12-09 增读范围见下。本文不解决一般相位问题或所有结构唯一性。


## Supplement-index-followup

2026-12-02 到期增读原方法和官方补充目录。IUCr 的三 ZIP 直接获取返回 403，PMC 附件遇挑战；EuropePMC 全文 XML 可读，同研究[补充包接口](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC3661305/supplementaryFiles)一次成功返回 application/zip、12671642 字节，SHA256 为 d61ec396ae45667caef7593377f5e05a31be50ea5151ad7827b941615fddb3b0。实际只列外层及嵌套目录：sup2 有 L_Alanine_B.cif；sup3 有 L_Alanine_B.fcf；sup4 有 cif2ta.out、xtopas.dat、weighted.hkl、cif2ta.inp、TA.cif。文件名与归档可取得不证明其具体内容已验证。

成功包没有保存；随后重取超时或慢流中止，未打开上述成员正文、解析反射对或权重、计算反演比例、执行 TOPAS 或独立精修。故本轮只补可追溯工件入口与读取界限，不列新精修发现，既有数值仍是原论文报告。2026-12-09 仅在实际可读成员与波长/配对/权重条件齐备后推进。


## Paired-data-followup

2026-12-09，近期增读旧研究。Researcher 指定读原文 §3.4、§4.2–4.3/4.6、Tables 2–3，以及同一 [EuropePMC 补充接口](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC3661305/supplementaryFiles) 内 sup2 CIF 指定元数据、sup3 FCF 反射表、sup4 的输入输出及 `xtopas.dat` 指定局部；不是通读所有代码或运行作者软件。12-02 的目录阅读状态保留，不追溯声称当时已取数值。

- sup2 `L_Alanine_B.cif` 第 59/88 行温度 100(2) K，第 89–90 行波长 1.54178 Å、Cu Kα；第 113 行总反射 776，第 161 行记 290 个 quotient，第 164 行 $x=0.02(3)$ 。它与 sup4 的 284 个 quotient/0.00861 不是同一处理状态。
- sup3 `L_Alanine_B.fcf` 45049 B，SHA256 `40044fd3ce007bedcba0b94330160696842d36a7b781044668bc732d2c99ddef` 。独立解析 776 行，189 行有零指标；用点群 222 等价代表配成 291 个完整非中心 Friedel 对、5 个单边记录。未由此完整重建表 2 的异常点筛除链。
- sup4 `cif2ta.out` 第 6 行 `pen_weight=1/.660`；第 10–13 行说明传统 sigma 栏实际为 CRYSTALS 权重，除以 700 恢复。第 31 行平均通道 Flack=0.5，第 33 行 ENANTIO=0.00861、s.u.=0.03400；第 37–320 行为 284 条商约束，第 324–336 行为 13 个原子输出。`cif2ta.inp` 的 ENANTIO 初值为 0.5。
- sup4 `xtopas.dat` 第 1–69 行给散射系数，71 行起含相位/热运动，176 行起 QUOT 为 $(1-2x)$ 乘参考反向强度差与和的比。原文 §3.4 将 Laue 平均通道与商通道分开；其中固定 0.5 不声明物理畴比例。

Researcher 未执行或 import 作者程序，另写原子求和与过原点加权拟合；主控独立重取指定成员并重跑同一条件计算，数值一致，固定作者输出中圆整的原子参数，得 $\beta\approx0.98378931$ 、 $x\approx0.00810534$ 、未缩放条件标准差约 0.04178051、约化残差平方和约 0.65928743；按作者固定 0.660 缩放后条件标准差约 0.03394265。与作者 0.00861/0.03400 接近只支持该限定算术解释，不是联合精修或独立物理验证。输出残差表与独立固定模型的最大标准化残差偏差约 0.001985，圆整几何和数值处理仍有差别。

[知识笔记](../notes/bragg-diffraction-and-structural-inference.md#paired-data-and-weighted-fit)解释平均值不含畴比例信息、商保留不对称，以及统一权重尺度为何改变标准差而不改点估计。研究与启发价值高；数据位置与条件计算可靠性高，物理一般性中。未执行 TOPAS/SHELXL/CRYSTALS，未重新优化原子参数、系统误差或完整协方差；FCF 的一个代理筛选试算未匹配作者排除数，不能倒选阈值使结果对齐。下一步需绑定同一处理阶段的反射表、商、筛除规则与联合协方差。
