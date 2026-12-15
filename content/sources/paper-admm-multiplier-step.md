---
title: "Liu、Dai 与 Wen：经典双块 ADMM 的乘子步长边界"
date: 2026-11-10
draft: false
tags: [optimization, admm, convex-analysis]
id: "932e637f-ffc0-4d75-b39c-41b06a0c1c22"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Benqi Liu、Qiming Dai、Zaiwen Wen，*The multiplier step size in classical two-block ADMM: convergence and counterexamples*，2026，[arXiv:2611.09169v1](https://arxiv.org/abs/2611.09169v1)。首提于 2026-11-06T08:51:05Z，11-09 官方公告。指定读取 [HTML](https://arxiv.org/html/2611.09169v1) §1–2、§3.1–3.3 和 Table 1、§4.1–4.2 的 Eq. (4.1)–(4.4) 和 Table 2、§5.1–5.2、§6、Appendix C.1–C.3。11-10当时未读PDF视觉、未执行证书或轨道；11-24新增的独立验证范围见下节。

## Evidence

- §1 的迭代式固定罚参数，两块按序精确最小化，单独改变乘子反馈倍数。Theorem 2.1 保证有限维闭真凸、存在 KKT 解且每步取得最小值的轨道，在 $0<\gamma\le L$ 时约束像和乘子收敛、残差趋零、目标趋最优。两块约束矩阵均满列秩足以推出原变量收敛。
- §3 先还原为像空间的两个近端步。证明把凸次梯度的内积不等式加权，验证有限记忆能量的下降和有下界这两种不同条件。Appendix C.1–C.2 近 $L$ 使用 256 项滞后乘子，在单位圆上检查 Hermitian 型不等式，并以有理 Bernstein 正性证书验证全频率条件。
- §4 构造两个固定凸多面体，逐相位验算投影法向量与凸集顶点的支持不等式。Theorem 2.2 的 96 维 48 相位投影周期适用于 $\gamma\ge\widehat{\gamma}$。§5 的严格化与有限插值在 $\widehat{\gamma}$ 处给出光滑强凸版本。
- Corollary 2.3 把统一端点严格夹在 $L=1.886882470025$ 与 $U=1.886882643762680$ 之间。上界来自 Appendix C.3 的另一条 1024 相位严格投影周期。支持不等式严格，故稍降步长仍有反例。论文保留精确端点与该端点是否收敛。

## Independent-check

2026-11-24回访，arXiv仍v1，作者仓库HEAD为b47d6b67a0a9ec4d4d9079d8e5f8ae6a73aff11b（11-06说明澄清），不列新版本。实际重读§2 Corollary2.3与Appendix C相关段；读取[固定归档dbc85ba](https://github.com/bqliu815/ADMM-Multiplier-Step-Size/tree/dbc85ba3e257a389e95106c2b3c50431ce1ef9d1)根README、endpoint/README.txt L15–76、verify.py L18–97、symbols.py符号/正性定义、gram.py L15–83和intervals.py。只把代码当证据读取，没有执行、import或exec作者代码。

独立执行只用[periodic.json](https://raw.githubusercontent.com/bqliu815/ADMM-Multiplier-Step-Size/dbc85ba3e257a389e95106c2b3c50431ce1ef9d1/endpoint/periodic.json)作为数据，SHA256为6cfd884830bc2495760c5298b9a3e5624eaa2db865d4f4e6f6cf4d03acdc92e0。JSON的75个整数因子和共同分母用于构造1024相位实向量；参数为有理 $U=47172066094067/25000000000000$ 。用 $10^{70}$ 格点整数区间、半角单位根和向外舍入重写内积，逐项验证2048个循环支持代表以及正的约束残差。最小支持约 $2.9471799162143615\times10^{-20}$ ，残差平方约 $0.0009765625000000002$ ，根分量最大包围宽约 $4.54122\times10^{-64}$ 。显示小数不参与接受判断。

另以支持对参数的仿射斜率逐项包围，核正的保守左延续量约 $1.4724146266\times10^{-20}$ 。该执行是AI独立复算，不是作者新实验；完整投影桥梁与计数见[知识解释](../notes/two-block-admm-multiplier-step.md#independent-upper-witness)。没有执行core全频/Bernstein下界、作者verify.py或Lean，故read_status保持partial。独立Reviewer和主控的重复复核分别记当天回执，不冒充新增阅读或提前完成审核。

## Lower-certificate-check

2026-12-01回访，仍为arXiv v1，作者main仍为 `b47d6b67a0a9ec4d4d9079d8e5f8ae6a73aff11b`。指定增读原文C.1完整折扣初始化与去折扣段、C.2，以及固定归档的 `endpoint/README.txt` L15–45、`symbols.py` L36–86/L114–155和 `verify.py` L18–76。代码仅作证据读取，没有运行、导入或执行作者程序。

本轮独立计算只把[固定positive.json](https://raw.githubusercontent.com/bqliu815/ADMM-Multiplier-Step-Size/dbc85ba3e257a389e95106c2b3c50431ce1ef9d1/endpoint/positive.json)作为数据，SHA256为 `777a0489d62fc8541713d5782d5b5fd95d0f41a6f13aa77b0043409c8771005e`。1024个权重覆盖X/Y及正负滞后至256，核非负、归一化、X/Y有符号一阶矩相等，$\varepsilon=\kappa=10^{-14}$。参数为 $g_0=377/200$ 与 $L=75475298801/40000000000$。

独立Python以整数/有理数重写Laurent除法、Hermitian行列式、切比雪夫转换和Bernstein二分。两端各三个条目除以 $2-z-z^{-1}$ 的余项全为零。$H_\gamma-\kappa I$ 首对角次数256、行列式次数512；$g_0$ 的正性树为首对角7叶/深4、行列式9叶/深5，$L$ 为7叶/深4、24叶/深11。首对角的原量纲下界均约 $2.7645057035938796\times10^{-9}$，两端行列式约 $2.7191859339041497\times10^{-17}$ 和 $2.720723266042525\times10^{-17}$。全域接受只用精确整数正号，小数不参与。

由矩阵对步长的仿射性，覆盖整个 $[g_0,L]$。另核导数系数绝对值和界 $M\approx1.825069149197381$，保守右延续 $\min\{(2-L)/2,\kappa/(2M)\}\approx2.7396222231902136\times10^{-15}$。原理与解析初始化桥梁分层见[知识解释](../notes/two-block-admm-multiplier-step.md#independent-lower-certificate)。这是AI独立复算，不是作者新实验；没有执行core四段、Lean或完整解析形式化，不称统一收敛定理全部复现。read_status保持partial，12-08仅在core证书、独立解析桥梁或端点实质新证据时回访。

## Support-and-limits

2026-12-08的core增量另见下节；此前各日期的未执行范围保留其当时含义，不将后续复核倒填到历史记录。

支持[双块 ADMM 的反馈边界](../notes/two-block-admm-multiplier-step.md)。统一保证需要问题与迭代的明确条件，不能当成任一近似实现的推荐值。研究价值高在推进一般凸问题的证明区间；启发价值高在把周期轨道作为可检验反例。11-24上界投影见证、12-01近端点全频条件和12-08 core矩阵条件已分别独立验算，完整解析证明仍未全部独立形式化。

## Core-certificate-check

2026-12-08回访，arXiv仍v1，作者main仍 `b47d6b67a0a9ec4d4d9079d8e5f8ae6a73aff11b`。实际指定读原HTML§3.2–3.3，含Lemma3.2完整推理、式(3.2)–(3.11)、Table1，以及Appendix A式(A.1)–(A.8)。另读固定归档[core/README.txt](https://github.com/bqliu815/ADMM-Multiplier-Step-Size/blob/dbc85ba3e257a389e95106c2b3c50431ce1ef9d1/core/README.txt)第14–32行、[verify.py](https://github.com/bqliu815/ADMM-Multiplier-Step-Size/blob/dbc85ba3e257a389e95106c2b3c50431ce1ef9d1/core/verify.py)第12–170行及JSON字段；作者程序只作证据，没有执行、导入或exec。

独立Fraction运算仅将[core/positive.json](https://raw.githubusercontent.com/bqliu815/ADMM-Multiplier-Step-Size/dbc85ba3e257a389e95106c2b3c50431ce1ef9d1/core/positive.json)作为数据，28,745字节，SHA256 `3434149f168696c94029fc83da7b3158513c3f013c134dba6e1ec490444dfaaa`。按原文(3.4)/(3.6)/(3.7)重建供给、能量和状态下界矩阵，核非负权、有符号函数值流平衡、对称性及二维常数历史核。通过首主块正定和核恒等式还原完整下降矩阵的半正定，不把有核矩阵称为正定。

四段区间为 `[3/2,17/10]`、`[17/10,187/100]`、`[187/100,47/25]`、`[47/25,377/200]`，记忆长2/6/8/8。状态阶6/14/18/18，完整下降阶8/16/20/20；每端点检查下降首状态阶主块和状态下界矩阵，八端点16矩阵共224个精确LDL枢轴，全部大于 $10^{-7}$ 。最小约 $9.98987659208113\times10^{-7}$ ，第四段右端；这是枢轴而非最小特征值或收敛率。原量和接受判断都用有理运算，未使用显示小数作证。

端点线性插值覆盖各段，core范围是 $[1.5,1.885]$ ；小于1.5依原文引用的先行定理，本轮未补读。旧稿把core与较小步长保证合并表述的范围已在[候选修订](../notes/two-block-admm-multiplier-step.md#independent-core-certificate)明确收窄。没有运行普通ADMM、Lean、完整折扣初始化形式化或全部周期构造，不称整篇定理复现。研究高、启发高、限定代数可靠高；完整理论独立复核仍中。12-15按完整解析桥梁、先行定理或端点新证据回访。


## Small-step-followup

2026-12-15题录仍仅v1，没有新版本。实际复读§3.1–3.3，重点Lemma3.1的实际原子步最优性到像空间近端轨道的方向、§3.3小于 $3/2$ 的先行引用；另复读Appendix C.1初始化与去折扣段，未将完整分析独立形式化。今日新读[Chen、Sun、Toh期刊版指定部分](chen-sun-toh-admm-convergence-2017.md)，核Theorem4.1(d)在单位约束算子、零凸性下界、归一罚参数和首轮后重启条件下可用。其黄金比例范围覆盖 $0<\gamma<3/2$ ，不将core区间扩大。Example3.1补原子步未取得的反例，见[完整解释](../notes/two-block-admm-multiplier-step.md#attainment-and-small-step-bridge)。限定条件与分段代数已核，完整C.1/Lean及精确端点仍未验证。
