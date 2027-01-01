---
title: "Smith 等对八站降水风偏订正的后续两冬检验"
date: 2026-12-31
draft: false
tags: [meteorology, precipitation, measurement]
id: "a05a5126-c5da-4c37-9741-08f30e49ccc2"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Craig D. Smith、Amber Ross、John Kochendorfer、Michael E. Earle、Mareile Wolff、Samuel Buisán、Yves-Alain Roulet、Timo Laine，*Evaluation of the WMO Solid Precipitation Intercomparison Experiment (SPICE) transfer functions for adjusting the wind bias in solid precipitation measurements*。[2020 年 8 月 20 日的期刊版](https://hess.copernicus.org/articles/24/4025/2020/)，*Hydrology and Earth System Sciences* 24，4025–4043，DOI 10.5194/hess-24-4025-2020。2026 年 12 月 31 日首次选读。

同组作者的 [2019 年 Post-SPICE 数据集](https://doi.org/10.1594/PANGAEA.907379)提供经过质控的半小时表。复算用加拿大 Bratt’s Lake 站（XBK）的 [2015/16](https://doi.org/10.1594/PANGAEA.907362) 与 [2016/17](https://doi.org/10.1594/PANGAEA.907363) 两张表，各 7,297、10,177 行。第一张从 2015 年 12 月开始，第二张从 2016 年 10 月开始。时间标记为该半小时的终点。配套说明第 5–8 页用于辨认仪器及字段。

## Evidence

选读原刊第 1–4 节中有关风偏、输入上限、质控、指标和站点差异的段落，核对表 2–5、8–9 的原表。式（1）按温度和风速估计捕获效率。用筒口高度风速时，超过 7.2 米/秒的部分按上限处理。式（1）连续使用温度，先分雨雪是下文比较样本时的选择。天气分类按气温，低于 −2°C 归为雪。

取 XBK 的雪类和筒口测风列。表 2–5 中，无遮蔽仪器的累计量与参考量之比从 23% 升到 69%，半小时均方根误差从 0.182 升到 0.236 毫米。单层 Alter 挡风罩组从 42% 升到 71%，误差从 0.138 降到 0.126 毫米。按参考仪或相应被测仪任一报正分别选出 550、561 段，可复得上述舍入值。这个筛法与原表相容，未取得作者程序确认。

## Matching

[同窗复算](../notes/snowfall-adjustment-and-time-scale.md#matched-snow)改用参考仪报正的共同样本。按表头从 1 编号，第 2、4、6 列分别为双围栏参考 R2G、单罩 R3AG、无遮蔽 R3UG。第 8 列是气温，第 12 列是筒口高度平均风速。第 16 和 20 列用名称末尾为 `adj_eq3_gh` 的已订正值，对应本文式（1）。取第 8 列低于 −2°C 且第 2 列大于零，得到 155 和 343 段。以上七列在所选时段均有值。沿用发布表的百分之一毫米精度，没有用分钟记录重建订正。空白缺测标记不解释成明确的零。

改取三台仪器原读数至少一台为正，且七列齐全的 608 段，参考仍合计 83.52 毫米。无遮蔽总量从 19.50 增到 57.65 毫米，均方根误差从 0.173 升到 0.224 毫米。单罩总量从 34.95 增到 58.91 毫米，误差从 0.133 降到 0.121 毫米。方向与 498 段相比未变。参考为零而另一台报正也可能与时间边界有关，未定为误报。

## Limits

原刊第 4 节提到无遮蔽仪器没有记录到的 376 段占总参考降水的 24%。将这些时段的 51.97 毫米除以两冬所有非空参考值的合计 216.75 毫米，结果为 23.98%。后者还含跨缺测期归集的降水，无法给每段确定相态。这个计算只说明数字相容。若只除以本次有温度记录的雪类参考量 83.52 毫米，则为 62.22%。

按公开精度没有逐项复得表 8–9 中相差不到 0.1 毫米的比例，也未从温度分组复得表 1 的相态占比。未据此改写原表。双围栏内带挡风罩的称重仪依然是有测量误差的参照。后两个冬季提供了新时段，没有把八个站点全部换成新地点。
