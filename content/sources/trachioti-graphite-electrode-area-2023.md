---
title: "Trachioti 等 2023：石墨印刷电极面积的两种测量"
date: 2026-12-25
draft: false
tags: [electrochemistry, analytical-chemistry, measurement]
id: "f17766f7-5a2a-44cd-83b7-42049097834f"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Maria G. Trachioti、Alexandros Ch. Lazanas、Mamas I. Prodromidis，*Shedding light on the calculation of electrode electroactive area and heterogeneous electron transfer rate constants at graphite screen-printed electrodes*，Microchimica Acta 190(7), 251，2023-06-07。[doi:10.1007/s00604-023-05832-w](https://doi.org/10.1007/s00604-023-05832-w) · [Europe PMC 正文](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10244294/fullTextXML)。

2026-12-25 首次读到这篇旧文。读题录、面积测定理论及式 (1)–(9)、Nicholson 法相关段、实验装置与电极制作、结果中的面积测量段、表 1–2 与脚注、图 1、3–6 图题及结论。没有从图形重新取数，未核全部速率常数或取得逐支电极的原始曲线。

## Two-measurements

表 1 的计时库仑法把电荷曲线转成 Anson 图。作者记录双阶跃的两段各三秒，扣去相同电解质中无探针的电荷信号，认为返回末电位一段的线性与重复性较好，取该段斜率。六氨合钌与铁氰化物所用扩散系数分别是 9.1 和 7.6，单位均为 10⁻⁶ cm²/s。

表 2 及注 a–f 中，直径 4 mm 的石墨丝网印刷电极几何投影面积为 0.1256 cm²。结果报告三支电极的均值与标准差。各探针浓度为 1 mM，表中面积单位为 cm²。

| 探针与电解质 | 双阶跃计时库仑法 | 循环伏安法及处理 |
| --- | ---: | --- |
| 六氨合钌，0.1 M KCl | 0.1154 ± 0.0032 | 5–300 mV/s 准可逆段 0.1002 ± 0.0023，逐点校正后全段斜率 0.1015 ± 0.0010 |
| 铁氰化物，0.1 M KCl，pH 3 | 0.1510 ± 0.0052 | 低速段 0.0990 ± 0.0023，高速段 0.0941 ± 0.0058，逐点校正后全段斜率 0.0951 ± 0.0021 |
| 铁氰化物，0.1 M 磷酸盐缓冲盐水，pH 7 | 0.1481 ± 0.0087 | 5–500 mV/s 全段用式 (8)，0.0331 ± 0.0035 |

表 2 注 c–f 对铁氰化物在两种介质中的峰间距、扫描区间和计算关系逐一说明。大峰间距时用峰形反推面积的稳定性是局限。作者倾向在信号对称、可重复及拟合条件满足时用六氨合钌做计时库仑测量，同时说明缺少独立参考面积。

## Support

[两种面积能否固定换算](../notes/electroactive-area-and-calibration.md)从两个观测量反推面积。表中数值由原文提供，介质间的均值比、固定倍率预测与共同扩散系数的消去为 AI 推导。未据此证明任何一种方法给出真实表面积。
