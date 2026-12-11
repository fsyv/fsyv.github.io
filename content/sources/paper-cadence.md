---
title: "Cadence：投机公共延迟与逐请求预算"
date: 2026-12-04
draft: false
tags: [llm-serving, speculative-decoding, scheduling]
id: "12e697c4-f25b-41c7-b45b-6b37926cb4fe"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Swapnil Gandhi、Christos Kozyrakis，*Cadence: Regulating the Speculation Externality in LLM Serving*，[arXiv:2612.04294v1](https://arxiv.org/abs/2612.04294v1)，首提2026-12-02T18:31:39Z，12-03公告。2026-12-04首次发现，首提早于昨日监测终点，不称昨日监测后首发。

实际读取[原HTML](https://arxiv.org/html/2612.04294v1) §§2.2–3.4、4.1–4.4、6，Algorithm1、式1–4、Table1指定行，Appendix B.2–B.3、C、D.9指定段；主控与Reviewer另核D.13的关键消融。未核完整A.3证明、全部附录或PDF像素，未读作者实现、原日志或执行GPU。

## Evidence

§2.3把共同step时长与各请求最终接受数分开；§3.2用事后实测扣账、按最终token返还参考额度，执行前限制共同步骤。AR-step不验证草稿但保留drafter catch-up，满112请求为32.9 ms；drafter-off SGL-AR为28.8 ms。ε=.25、β=40 ms约对应后者decode时间1.43倍再加40 ms，非整请求25%保证。

主实验为单H200、Qwen3-32B BF16与EAGLE-3、greedy、最多112请求，600秒轨迹、每配置10 seed、固定到达/prompt/抽取输出长度。高负载吞吐相对SGL-AR 1.30倍、SGL-SD 1.26倍，退步请求比例31.4%→0.53%。吞吐分母只含队列有等待者时开始的decode steps实测总时长，主测量不含prefill。输出长度与接受率独立，非完整任务成功测量。

§4.4消融说明主ε=.25 cap未改变计划，主要收益来自深度选择；去掉floor的日志相同，不将收益全归cap/floor。profile overshoot条件与overlap两步条件限制界的范围；主轨迹0.18%step因host stall违反条件，即使没有最终请求越cap也非无条件SLO。

## Support-and-limits

支持[共同步骤成本与请求预算](../notes/speculation-externality-and-request-budgets.md)。AI二请求例为说明性计数，非论文测量。研究/启发价值高，机制与指定条件可定位，测量可靠性中，未复现实验。2026-12-11凭固定实现与步骤原日志、profile校准及完整prefill/request边界继续。
