---
title: "交互推理中的等待、忙卡准入与全池能量"
date: 2026-12-24
draft: false
tags: [inference, scheduling, energy]
id: "11f5b738-4992-472e-8b9b-3a218a142f90"
kind: source
maturity: seed
endorsement: not-applicable
read_status: partial
---

## Identity

Hanbo Ma、Zhongguo Li、Zezhi Tang、Zhengtao Ding，*When Does Waiting Save Energy in Interactive LLM Serving?*，[arXiv:2612.36686v1](https://arxiv.org/abs/2612.36686v1)。2026-12-22 09:59:50 UTC 首次提交，12 月 23 日公告。12 月 24 日首次阅读[预印本 PDF](https://arxiv.org/pdf/2612.36686v1)的下列部分。

## Evidence

- 第 2–6 页第 2.1–2.3 节、第 3 节和第 4.1 节开头。式 (1) 规定首词时延和首词之后的平均间隔。式 (2)–(4) 与图 2 给出可见状态、插入检查和固定预测参数的教学算例。式 (7) 说明固定状态下单纯经过时间不会把失败变成通过。普通模式和回退模式的路由规则需分开看。
- 第 7–8 页第 4.2 节式 (10)、表 2、4、5、图 5 的图注和解释段。表 5 在同一组窗口交叉改变两项决策。Qwen 名义负载 0.5 的窗口为 W03、W11、W19、W04、W05、W20。作者用未舍入数据给出差值。表 2 同一模型与负载的对照有九窗，表 4 分列单项与共同失约，不把九窗结果填入六窗比较。
- 第 10 页第 4.4 节指定段与表 2 对照，四卡 Llama 在负载 0.7 下给出能量方向相反的例子。逐窗百分比再平均与两个能量均值的比可能不同。

## Measurement

每张 A800-SXM4 80GB 的功率上限为 400 W。vLLM 0.25.1 运行 BF16 模型，启用分块预填，关闭前缀缓存。Azure 2024 轨迹给出到达与词元数，内容用合成词元，输入和输出分别截到最多 1,536 和 512 个词元，按轨迹长度强制生成。用 Qwen 批量 32 的固定性能模型选择窗口，再把到达时刻缩放到 1,800 秒。两臂都须通过注入延迟第 99 百分位不超过 50 毫秒的检查。首词计时起点是计划到达，包含注入延迟。板卡能量由 NVML 在回放前和排空后的累计读数相减后求和。

## Support-and-limits

[等待与全池能量](../notes/storage-latency-and-slo.md#waiting-and-pool-energy)据此比较受控回放。阈值是实验设定，跨窗共享起点、同队列请求存在依赖。第 4.2 节还指出，部分顺序检查与其他 GPU 工作重叠。未重跑硬件、核原始日志或验证单次决策的因果效应。没有测得独立的预填电量、整机电量或真实回答的质量。
