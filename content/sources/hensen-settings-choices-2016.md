---
title: "Hensen 等 2016：首轮实验的四项设置检验"
date: 2026-12-25
draft: false
tags: [quantum-foundations, statistics, multiple-testing]
id: "e375eaab-be6c-466f-865d-19bd598ccda6"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

B. Hensen、N. Kalb、M. S. Blok 等，*Loophole-free Bell test using electron spins in diamond: second experiment and additional analysis*，Scientific Reports 6, 30289，2016-08-11，[doi:10.1038/srep30289](https://doi.org/10.1038/srep30289)。[arXiv:1603.05705](https://arxiv.org/abs/1603.05705) 于 2016-03-17 首提，4 月 1 日出 v2。2026-12-25 首次读到此文，正式版与预印本合并记一项。

读 [v2 第 4–6 页](https://arxiv.org/pdf/1603.05705v2#page=4)有关就绪窗、设置选择和多次比较的段落及表 1。另读[正式版全文档中的同名小节与表 1](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC4980695/fullTextXML)。未通读随机源模型推导、审查模拟程序或重新分析第二轮原始文件。

## Evidence

论文把两轮实验、各轮全部记录和各轮就绪试次分开。本次只用表 1 中 Run 1 的 Bell trials 行。按 00、01、10、11 排列的设置次数是 53、79、62、51，和[首轮数据的分组重计](hensen-event-ready-bell-test-2015.md#data-and-supplement)相同。表中 0.250 和 0.371 来自两端各自的双侧二项检验，0.054 来自四格均匀检验，0.029 来自 Fisher 检验。该行 Pearson 一栏为空。

作者对四格均匀性模拟十万次，正文报 0.053，表中报 0.054。对四项中至少一项低于 0.05 的事件，作者模拟一万次，表中报 0.121，正文写约 0.13。表中 0.021 是把总体误报率控制在约 5% 时的单项阈值估计。这里只保留各处实际数值，不据两处显示精度倒推出模拟过程。

## Scope

[四项设置检验的精确枚举](../notes/bell-local-models-and-event-ready-tests.md#setting-checks)另行定义四格表的极端性次序和同概率时的计入规则。按实测最小值重算的 0.06674、替换排序规则的结果和总权重核对均为 AI 计算。作者明确说明逐行校准不含跨行选择。正文关于预先定义的就绪筛选和研究假设，也没有给出首轮 245 次目标的独立事前记录。
