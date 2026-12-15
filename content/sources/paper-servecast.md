---
title: "ServeCast：联合长度与同GPU跨模型服务预测"
date: 2026-12-01
draft: false
tags: [llm-serving, performance-modeling]
id: "48dffb1f-000f-46ce-a103-5983cd1c194f"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity-and-reading

Emilio Incerto、Lishan Yang、Yu Sun、Mirco Tribastone，*ServeCast: Predicting LLM Serving Throughput and Latency Across Models from Microbenchmarks*，2026，[arXiv:2611.37708v1](https://arxiv.org/abs/2611.37708v1)，2026-11-27T16:29:38Z首提、11-30公告。2026-12-01指定读[HTML](https://arxiv.org/html/2611.37708v1) §§2–4.6、Tables1–8、Appendix A.2–A.3/A.5指标及邻段；未完整B/C/E、PDF像素、原数据或运行。[公开仓库](https://github.com/servecast/servecast)仅核入口与目录，未审源码，作为同研究别名不另计对象。

## Model-and-conditions

模型跟踪请求prompt长度、已生成长度、phase、准入年龄、排队与淘汰重算。batch进度决定缓存与下一batch构成，构成决定本步时间。prompt类别和output phase的联合入口概率保留长度相关性；被淘汰后再准入须重建完整context。计时把dense、vocab与attention各按算时/带宽时的较大者建模，再加(c0+cd*nd)/f残差。三个拟合系数为eta_c、c0、cd；迁移只在同一GPU冻结三系数、更新模型架构，不是跨GPU无校准通用。

§4.1用单GPU、BF16、vLLM0.25.1/FA2，六模型1.3B–8B，A100 SXM4 40GB、H100 SXM5 80GB、RTX3090Ti24GB，三类trace-derived联合长度（BurstGPT、Azure conversation、ServeGen）与六client populations，共324配置。client完成response后等待均值1秒的指数think time，再发下一请求，这是闭环负载，不是原trace的开放到达时序。context4096、token budget2048、KV block16、seq512；A100/Llama3-8B/BurstGPT例外seq256。

## Comparison

指标分别为mean request throughput、mean TTFT、request-weighted mean TPOT，不是token加权TPOT或P99。Table3目标模型重新profile的ServeCast三指标MAPE为6.4%、11.9%、7.5%，同表Vidur为8.9%、25.0%、8.6%。§4.3/Table4的同GPU跨模型transfer的ServeCast为7.7%、14.9%、8.7%，参照仍为target-profiled Vidur；11.9%不应写成transfer TTFT误差。

Table6的A100/Llama3.2-3B/Azure场景，保留联合长度、打散独立、固定均值的TTFT MAPE依次0.9%、15.3%、25.9%；A100/Qwen2.5-7B/Azure为10.7%、16.2%、93.9%。作者挑选TTFT误差最小、上中位和最大的三组作该表，不能把单组幅度外推所有配置。它支持保留边际仍可能因丢失配对关系而恶化。

§4.2总体82%的配置高估吞吐、62%低估TTFT、88%低估TPOT，误差不是保守SLO上界。A.3以每请求(Bblk−1)/2作平均block slack，不保精确块分配。未覆盖TP、多GPU或大于8B模型。Table5两方法profiling设置不同，不从耗时比较推出统一profiling加速。

## Support-and-limits

支持[联合请求长度与服务预测](../notes/joint-request-lengths-and-serving-prediction.md)。该页token步数例为AI独立推导，经研究员/主控精确分数核算；不是ServeCast实验或墙钟预测。研究价值高在推进微基准到服务平均量的桥梁，启发价值高在显示联合分布与边际均值的区别，整体可靠性中，未独立复现。12-08优先固定revision、同trace长度配对消融与原测量。
