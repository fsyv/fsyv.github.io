---
title: "North 与 Kovaleski 的葡萄芽耐寒性与萌芽时间数据"
date: 2026-12-28
draft: false
tags: [phenology, dormancy, cold-hardiness]
id: "fd9872c8-582f-4d7f-8c47-4c9face65f8f"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Michael G. North、Al P. Kovaleski，*Time to budbreak is not enough: cold hardiness evaluation is necessary in dormancy and spring phenology studies*，[Annals of Botany 133(2), 217–224](https://doi.org/10.1093/aob/mcad182)。[预印本](https://doi.org/10.1101/2022.09.15.508138) 2022-09-16 首提，仅读题录和版本关系。期刊页列 2023-11-16 在线发表，2024-01-06 更新排版版本，卷期标为 2024-02-01。[PubMed](https://pubmed.ncbi.nlm.nih.gov/37971306/) 所列 2024-04-10 与卷期标日期不同。2026-12-28 首次选读旧文。

阅读引言的休眠定义、耐寒性影响萌芽的段落、图 1A–C 图题与邻段、Box 1 式 (1) 和概念例、相关方法和数据声明。式 (1) 以萌芽前所需的耐寒变化量除以实际变化速率，分母由给定温度下的最大速率与响应系数相乘。Box 1D 的数字仅解释为何相同天数可对应不同响应。

## Figure-one

[作者数据版本](https://github.com/apkovaleski/CH_to_budbreak/tree/fd985e07650c9c9159bef9b119c21829d7e946aa)中，图 1B、C 共用[峰温表](https://github.com/apkovaleski/CH_to_budbreak/blob/fd985e07650c9c9159bef9b119c21829d7e946aa/data_Fig1BC.LTE.csv)和[天数表](https://github.com/apkovaleski/CH_to_budbreak/blob/fd985e07650c9c9159bef9b119c21829d7e946aa/data_Fig1BC.BB.csv)。[作图程序第 65–196 行](https://github.com/apkovaleski/CH_to_budbreak/blob/fd985e07650c9c9159bef9b119c21829d7e946aa/Figure%20preparation.R#L65-L196)按品种和处理汇总。LT50、BB50 两列实际为算术平均。339 条峰温和 272 条天数分别汇为 25 格，图 1C 用峰温作横轴，天数作纵轴。FR 对应 Frontenac，con-flu 为先恒后变，flu-con 为先变后恒。

图题写 2020–2021，方法和原表指向 2021–2022。天数表的开始日为 2022-01-19，峰温与图 1A 同日记录相符。图题描述误差条时将两轴写反，程序另有一处模型写作 BB50 对 LTE。这里依据图 1C 的合并列和绘图定义独立复算，未运行作者程序，也不依赖图像量取或年份推断。

## Scope

作者报告总斜率约 −0.5 天/°C。[分组解释](../notes/budbreak-and-cold-hardiness.md#cultivar-and-treatment)的 25 点回归、Frontenac 两组差值和按处理去均值后的比较是 AI 复算。未对该品种单独作显著性检验。组均值可核，单组转暖后的变化速率仍缺直接估计。
