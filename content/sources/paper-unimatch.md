---
title: "Unimatch：消除部分归约与共同整数合并"
date: 2026-12-01
draft: false
tags: [numerical-analysis, llm-inference, reproducibility]
id: "25c2c1a6-25d5-4bb4-849e-ed533654b475"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity-and-reading

Honglin Zhu、Tong Xin、Jingsheng Yan、Yingming Mao、Jiaping Cao、Yongguang Lin、Mingkai Dong、Wenxi Zhu、Haibo Chen，*Different Parallelism, Same Bits: Bitwise-Consistent LLM Reinforcement Learning with Unimatch*，2026，[arXiv:2611.37869v1](https://arxiv.org/abs/2611.37869v1)，首提2026-11-27T18:24:53Z、11-30公告。2026-12-01首次发现并指定读取[HTML](https://arxiv.org/html/2611.37869v1) §§2–5.5、6、7.1–7.6、9，重点§4的两种归约处理、§§5.1–5.3/5.5、Table1、§§7.3/7.4/7.6。图只读正文和图注，未读PDF像素、源码、原日志或GPU执行，未追引用。

## Mechanism

§4把可消除的跨设备部分求和与不可消除的合并分开。两投影的原生Col+Row布局在第二投影按求和维分割，各GPU先舍入部分和再all-reduce。Col+Col改为按完整输出列分割，每张GPU使用完整求和维，再gather输出；代价转到输入gather、布局与通信重叠。CP、splitKV和EP仍需合并，作者在第一次受布局影响的合并之前，把共同项转为共同尺度的整数。

注意力按绝对位置的128-key网格固定块项。local-anchor取query所在块中最大可见score，再按规则确定level和scale。单项算子、网格与尺度须共享，整数相加本身不能保证不同输入项的计算一致。§5.5明确attention backward仍用FA3，梯度依CP布局变化；所述保证仅forward token log-prob。§9还限于执行同指令输出相同bits的GPU，fixed-point布局按模型context与value范围设置，新非结合算子需两端的新kernel。

## Comparison-and-ablation

§7.4以64张H20、Qwen3-30B-A3B与含GDN的Qwen3.6-35B-A3B比较；native为vLLM rollout/Megatron trainer，端到端重放相同responses。四组短/长step-time相对native为1.036、1.000、1.023、0.985。TP通信量为native的2.00–2.30倍，一组长step的trainer峰值显存为1.21–1.34倍，CP单算子峰值最高4.34倍；不能把某些step均时相近解读为无资源成本。

§7.6是准确度边界的消融：Qwen3-30B-A3B改用norm-based Cauchy–Schwarz上界作attention anchor，仍通过该受测模型的every bitwise test，但62.55%的attention rows舍入成零，mean error为0.666。它不是正式local-anchor方案归零。正常local-anchor的FP64模拟mean error为1.632e-3，exact-row-max参照为1.630e-3；12.58 million rows中99.57%只用level0。§7.3定义逐行相对FP64的L2相对误差，§7.6称mean error但未再次明确绑定归一口径，本轮未另完整核该绑定，故晨报只用归零比例说明反例。§7.3另有EP8的0.03% rows误差超过native最大误差，尽管平均更低；平均精度仍不等于每行保证。

## Support-and-limits

支持[归约布局、数值对象与保证范围](../notes/certified-summation-and-layout-invariance.md#output-partitions-and-forward-guarantees)。本例与CertiSum互补，不是复现其MXFP4或跨平台训练hash。300步每臂一次的特定RL recipe不能给一般训练稳定性保证；本页不传播成普遍collapse结论。研究价值高、启发价值高，机制与原表定位可核，作者测量未独立执行，整体可靠性中。12-08优先固定实现、overflow契约及同responses原日志。
