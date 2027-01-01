---
title: "GW150914 的时移背景与双台符合计数的方差"
date: 2027-01-01
draft: false
tags: [astronomy, gravitational-waves, statistics]
id: "25b56a83-8fcc-4495-80d2-c04b80e6809a"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Search

B. P. Abbott 等，LIGO Scientific Collaboration 与 Virgo Collaboration，*GW150914: First results from the search for binary black hole coalescence with Advanced LIGO*。[arXiv:1602.03839](https://arxiv.org/abs/1602.03839) 于 2016-02-11 首投，03-12 修订，04-27 第三版。[Physical Review D 93, 122003](https://doi.org/10.1103/PhysRevD.93.122003) 于 2016-06-07 在线发表。

2027-01-01 读[预印本第三版](https://arxiv.org/pdf/1602.03839v3)第 III 节第 9–11 页式（5）–（8）、图 4 题注与图 5，第 V 节第 13–14 页及图 7、表 I。第 IV 节只核另一流程的时长。PyCBC 的 16 天和 GstLAL 的 17 天不能互换。图 7 左图黑线保留强信号与另一台噪声的重配，紫线用于次强事件。论文未提供本次复核所需的逐次时移计数表。未比对正刊排版或复跑搜索。

## Figure-five

第 10 页末给出分数大于 9 的门槛。第 11 页图 5 横坐标是相邻两次时移计数之差，纵轴从 1 到一亿，对数等距。以下是 AI 从该版 PDF 的矢量坐标还原的图示数量。以图框下沿为零、上沿为一，柱顶相对高度为 $h$ 时取 $10^{8h}$ 的最近整数。按横坐标 −5 到 5 排列，得到

| 差值绝对值 | 负侧 | 正侧 | 零 |
| ---: | ---: | ---: | ---: |
| 0 | — | — | 10,845,076 |
| 1 | 1,432,574 | 1,432,385 | — |
| 2 | 95,669 | 95,722 | — |
| 3 | 4,254 | 4,267 | — |
| 4 | 119 | 130 | — |
| 5 | 2 | 2 | — |

可见柱合计 13,910,200，差的加权和为零，加权平方和为 3,711,296。用同一纵轴换算理论曲线，横坐标 0、1、2、3、4 处分别约为 10,844,218.06、1,436,419.12、95,696.21、4,256.58、142.08。按[独立泊松差的递推](../notes/time-slides-and-coincidence-background.md#differences)，以第 1、2、3 点分别作为中心，用 $kG_k/(G_{k-1}-G_{k+1})$ 反解都约为 0.133639。图示差方差除以这一均值得到与题注相容的数，未验证作图程序。

## Model

Michał Wąs（arXiv 题录作 Michal Was）、Marie-Anne Bizouard、Violette Brisson、Fabien Cavalier、Michel Davier、Patrice Hello、Nicolas Leroy、Florent Robinet、Miltiadis Vavoulidis，*On the background estimation by time slides in a network of gravitational wave detectors*。[arXiv:0906.2120](https://arxiv.org/abs/0906.2120) 于 2009-06-11 首投，11-25 第二版。[Classical and Quantum Gravity 27, 015005](https://doi.org/10.1088/0264-9381/27/1/015005) 于 2009-12-15 在线，2010 年第 1 期。

2027-01-01 核[第二版](https://arxiv.org/pdf/0906.2120v2)首页署名，读第 2–6 页引言相关段落、第 2 节、第 3.1–3.3 节及 3.4 开头，含式（1）–（10）与图 1。式（4）说明循环错位的平均符合数无偏，式（6）给出方差，式（7）为小触发概率和多次错位下的近似。第 3.3 节解释单台速率估计的误差如何传给各次错位。[共用触发的算例](../notes/time-slides-and-coincidence-background.md#shared-triggers)用等概率特例重推精确式，数值由 AI 另选。未重跑模拟、通读附录或检验三台情形。
