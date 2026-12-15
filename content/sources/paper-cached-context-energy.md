---
title: "Sreenivasa 对长历史缓存命中能量的测量"
date: 2026-12-16
draft: false
tags: [inference, kv-cache, energy]
id: "b78523aa-180c-4eaa-bcc3-71df5fb557bf"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Mekhala Hithyshini Sreenivasa，*What It Costs to Remember: The Energy of Cached Context in LLM Agents*，[arXiv:2612.20495v1](https://arxiv.org/abs/2612.20495v1)，2026-12-13T07:05:59Z 首次提交，12 月 15 日公告。2026-12-16 读取 [v1 PDF](https://arxiv.org/pdf/2612.20495v1) 第 2–5 页 §§2–7、表 1–2 与图 3–5 图注。

## Evidence

§3 和表 1 规定主测量的边界。Qwen3-30B-A3B-Instruct-2507 在两张 H100 SXM 80GB 上做两路张量并行，vLLM 0.32 开启前缀缓存，KV 采用 bf16。提示为合成文本，长度参考代理调用。每次未命中从头读入指定长度的历史，随后连续八次命中，每次加约 1.3k 个新输入 token，强制生成 256 个 token。作者把八次命中放在一个连续窗口中计量再除以八，表 2 报告三次重复的中位数。两卡 NVML 累计能量差相加，按窗口时长扣去运行开头测得的闲置功耗贡献。

§§4.1–4.2 与表 2 区分三种测量。128k 历史一行从头预填为 8099 J，整次未命中为 9015 J，整次命中为 1173 J。历史带来的额外能量须再扣去零历史命中的能量。用这项增量除以从头预填，表中四舍五入为 0.10。表中没有单列零历史的能量，不宜用已圆整比例反推精确基线。图 3 和正文报告，在 16k 至 240k 范围，每次调用每千历史 token 的增量约 5.9–6.5 J，主要来自生成阶段。

§4.4 在另一台同型设备上用 vLLM 0.33、bf16 重测，128k 的整次命中为 1143 J，原组为 1173 J。相应比例为 0.093 和 0.096。§4.3 的 FP8 及多会话对照另有配置，不能当作这一重测的条件。该研究没有验证 FP8 的回答质量。

## Scope

[缓存历史的单次增量能量](../notes/kv-cache-mechanism.md#cached-context-energy)解释主实验为何可能同时出现命中能量上升和增量占比下降。§6 说明用于估计命中预填能耗的调用仅持续 0.1–0.9 秒，计数器每约 0.1 秒更新，阶段拆分的精度有限。其他输出长度的线性外推未实测。主实验按请求串行执行，不覆盖生产并发调度、整机能量和真实语义负载。本轮未单独核对图像、作者脚本、原计数日志或运行设备。
