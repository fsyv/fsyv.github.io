---
title: "Kuitems 等对纽芬兰诺斯木件的年度定年与图 2 数据核对"
date: 2026-12-22
draft: false
tags: [radiocarbon, dendrochronology, archaeology]
id: "538d8129-03a7-4ccf-b160-b5a86875ac08"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Margot Kuitems、Birgitta L. Wallace、Charles Lindsay 等，[*Evidence for European presence in the Americas in AD 1021*](https://doi.org/10.1038/s41586-021-03972-8)，Nature 601(7893)，388–391。线上发表 2021-10-20，卷期日期 2022-01-20。

2026-12-22 读[原文](https://www.nature.com/articles/s41586-021-03972-8.pdf)刊页 388–389、图 1c 和 2a–b、原刊 PDF 第 5 页 Methods 的序列与卡方匹配、扩展数据图 7，并核图 2 工作簿的相关区域。未运行 OxCal 或作者的年度匹配程序。

## Evidence

四件木材的 83 枚单独年轮共有 127 个测量值，其中格罗宁根 CIO 115 个、曼海姆 CEZA 12 个。4A 70 B5-14 只跨九年且不含 993 年异常，未用于精确定年。其余三件 4A 59 E3-1、4A 68 E2-2、4A 68 J4-6 的轮数、轮宽、缺轮情况等有别，作者据此判断来自三棵树，至少含两种树木。三件均可识别靠近树皮的天然最外生长边界。

图 1c 按已知年距，用 OxCal 4.4 的 D_Sequence 对 IntCal20 作全序列匹配。图 2a–b 另将末圈记为 0，取第 −31 至 −26 圈，与 [Büntgen 等的北半球年度参照](paper-buentgen-radiocarbon-events.md)匹配。原刊依次试末年 1016–1026，按 5 个自由度、临界值 11.07 比较每件木材的六项残差平方和，各项除以对应测量和参考值的方差之和。三个最低点都在 1021 年。按原刊数值，1022 年也没有被任何一件拒绝。

## Source-data

原刊的[图 2 源数据工作簿](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-021-03972-8/MediaObjects/41586_2021_3972_MOESM5_ESM.xlsx)内表名为 Data Fig 3 a、b、c。以下按 a、b、c 简称，保留工作簿行号以便复算。

- a 表 A2:D13 列出候选末年和三件木材的卡方值。B、C、D 列依次为 E3-1、E2-2、J4-6。
- b 表 A4:G5 为表头。三件的六圈分别在 A9:G16、A47:G58、A121:G126。按 B 列圈号取数，同圈已有均值时用 F、G 列的碳龄与标准误，否则用 D、E 列的单次测量与误差。重复测量行不再单列为年轮。
- c 表 A1:I14 列出参考值，B2 说明剔除 1 条后取 7 条的均值。A3 表头写作 Year BC，正文和图 2 标明公元纪年。这里按正文把 A 列的 990–1000 解释为公元年份，取 F、G 列的常规碳龄和误差。原文 Methods 从末年减去年距，向内数的年距取正值。b 表用负圈号，所以计算时把带符号的圈号加到末年上。

下面把直接代入 Methods 所得的 AI 复算值与 a 表比较。只有末年 1021–1026 的六个历年全在 c 表内，1016–1020 至少缺少一个 990 年以前的参考值。在可比范围内三件均以 1021 年的复算值最低。下表列出影响判读的两个年份。

| 候选末年 | 数值来源 | E3-1 | E2-2 | J4-6 |
| --- | --- | ---: | ---: | ---: |
| 1021 | a 表第 8 行 | 2.83 | 5.32 | 6.48 |
| 1021 | b、c 表直接计算 | 3.0195 | 4.3827 | 9.6178 |
| 1022 | a 表第 9 行 | 9.14 | 6.26 | 7.17 |
| 1022 | b、c 表直接计算 | 19.2105 | 17.3584 | 17.2761 |

差异只看一项就能定位。假定末年为 1022，b 表 B13 的第 −29 圈对应 c 表 A7 的 993 年。b 表 F13:G13 为 $1091\pm13$ ，c 表 F7:G7 约为 $1041.3125\pm4.9658$ ，单位均为常规碳年龄年数。以未舍入值计算，单项约为 12.7484，已经大于 a 表 B9 的六项合计 9.14。其余各项非负，按这里的输入和配对方式无法还原该行。

## Support-and-limits

[年度标记与木材末年](../notes/radiocarbon-calibration-and-age-identifiability.md#annual-event-and-timber)据此区分原刊最优年份、通过阈值的候选年份及木材加工时间。本次查看[作者仓库](https://github.com/mwdee/LAM1021)根目录与 README 仅定位到 OxCal 材料，尚缺年度匹配实际使用的输入、误差和处理步骤。上述差异足以影响 1022 年是否越过阈值，原因仍待核实。

正文和扩展数据图 7 图注对 a、b 两幅图的 E2-2、J4-6 编号顺序相反。本页不据此指定每件的砍伐季节。
