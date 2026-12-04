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

支持[双块 ADMM 的反馈边界](../notes/two-block-admm-multiplier-step.md)。统一保证需要问题与迭代的明确条件，不能当成任一近似实现的推荐值。研究价值高在推进一般凸问题的证明区间；启发价值高在把周期轨道作为可检验反例。定理和构造的定位可核；11-24上界投影见证及12-01近端点下界全频代数条件已分别独立验算，core与完整解析证明仍未独立复核。
