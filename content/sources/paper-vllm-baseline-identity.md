---
title: "多 LoRA 服务评测中的 vLLM 基线与首块计时"
date: 2026-12-18
draft: false
tags: [inference, benchmarking, llm-serving]
id: "7def43bf-6cfc-4191-a060-909401551a11"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Georgii Kliukovkin，*Which vLLM? Baseline Identity and Version Sensitivity in Multi-LoRA Serving Evaluations*，[arXiv:2612.25800v1](https://arxiv.org/abs/2612.25800v1)，2026-12-16 03:04:06 UTC 首次提交，12 月 17 日公告。12 月 18 日读 [v1 原文](https://arxiv.org/pdf/2612.25800v1) §§3–4.1、表 1–5、§5 指定对照和 §7 局限。以下只采用 S-LoRA 基线的实验，不混入 §5 用另一个模型、版本和联合时限测得的有效吞吐。

## Evidence

§3.1 记载 S-LoRA 工件提交 `c1ddf48` 中的 `vllm-packed` 为各进程加载相同的未修改基座，均分显存预算。作者在 L40S 上用 vLLM 0.2.2 检查过启动命令、权重和八个输入的贪心输出。此处加载方式模拟多个副本所需的计算，不提供各自训练后的适配器功能。

§4.1 第 4–5 页给出工件负载及客户端计时，表 4 说明六秒门槛。表 5 第 6 页另用 A100 80 GB PCIe、开启 MPS、vLLM 0.2.4，比较相同请求生成种子下非流式和流式请求。双进程每秒提供 10 个请求，输入和输出长度各为 8–512 token，持续 300 秒。种子 42、43、44 的平均首块时间分别从 30.0、24.8、22.9 秒变为 6.1、6.2、4.4 秒。对应达标比例与吞吐见[首块与完整交付](../notes/storage-latency-and-slo.md#response-chunks-and-completion)。

§4 第 4 页表 3 是单次启动检查。A100 上两个进程、总显存比例 0.95 时，0.2.4 各有 3151 个 KV 块，0.2.5 分得 1357 和 6 块。每块可容纳 16 token。§4.1 的 0.2.5 负载实验另报 1349 和 3 块，并给出记录响应长度时的逐进程汇总。启动检查和有负载运行的块数不能互换。

## Limits

据 §4.1，原 S-LoRA 论文在这一对照下用吞吐比较，工件结果文件另存首块时延和达标率。0.2.5 在原论文首次公开后发布。Kliukovkin 未重跑被提议的系统。本页未独立审查代码与日志或执行 GPU 实验，只能按预印本所述版本和环境解释这些测量。
