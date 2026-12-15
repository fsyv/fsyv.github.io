---
title: "Fast to Start, Slow to Finish：位置无关缓存与推理生成成本"
date: 2026-12-02
draft: false
tags: [llm-inference, kv-cache, evaluation]
id: "10c1cd0c-711c-4f68-9af9-01673082f28d"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Shuxiao Xie、Shuyang Xie、Dezhi Ran、Wei Yang、Tao Xie，*Fast to Start, Slow to Finish: Revisiting Position-Independent Caching for Reasoning Models*，2026，arXiv:2611.41720v1。[题录与历史](https://arxiv.org/abs/2611.41720v1)、[固定版本正文](https://arxiv.org/html/2611.41720v1)。首提为 2026-11-30T17:42:25Z，12-01 公告；本轮新发现，不把公告日等同首提。

2026-12-02 指定读 §§2.3、3.1–3.4、4.1–4.4、5.1–5.5、6.1–6.2，Appendix C Algorithm 1、D Table 3 指定行；其余图仅正文与图注。未读完整附录、PDF 像素、源码或原日志，未运行 GPU。文章 artifact 链接只指向 arXiv 反馈工具，限定读取未定位作者实现，不断言代码不存在。

## Evidence

§3.1–3.3 的离线比较含 Qwen3-8B/14B、R1-Distill-Llama-8B、Nemotron-Nano-8B 与三个 QA 数据集：RULER 32K 一百问，LongBench-E 的 2Wiki 二百九十四问、Hotpot 二百八十八问。thinking temperature 0.6、top-p 0.95、四 seed，生成上限 6144/8192。总 token 包含推理及答案；RULER 用 normalized contains，LongBench 用 post-thinking F1，Nemotron 为 boxed F1；按问题作配对 95% bootstrap。不同任务的分数不可无条件改写为同一种准确率。

§3.4 是统一重实现的服务比较：同 SGLang、每系统独占 H20，三工作负载，ProphetKV/CacheBlend 均重算 20%。各场景最低到达率下，首 token 等待缩短数倍，总 token 为完整 prefill 的 1.37–3.59 倍。Qwen3-8B/RULER 32K 的平均完成时长为 1.88–2.09 倍，另两场景 Qwen3-8B/2WikiMQA-E、Qwen3-14B/RULER 32K 为 0.66–0.97 倍。不是 PIC 普遍失败或全配置排名。

§4 以完整 prefill 自身前 512 token 进行 teacher-forced 回放，三主配置各三十二问；九修复变体中 replay damage 与额外 token 的 Spearman 相关为 0.68–0.87，与质量为 −0.77 至 −0.67。跨真实上下文平均后剩余 key error 0.04–0.22、value error 0.08–0.37 为作者诊断；这些关联不构成全部因果中介证明。

§5 与 Algorithm 1 的 recipe 使用固定约 2.2K Wiki 文本离线编译，之后丢其 KV。在线从所有块 token 挑注意力最高 20% 全层重算；逐块/层/KV head 从选中行估计变化，K 先逆 RoPE 再平均，未选行加 0.5 倍按目标位置旋回的平均变化，V 加一倍平均变化。无选中行的块不传播。正文中“每块 20%”与算法选择范围不同，机制解释以 Algorithm 1 的全体选择为准。20% recipe 仍有三/十二组显著质量损失 0.011–0.075；40% 未检出显著损失不证明等价。

§6.1 服务为 SGLang 0.5.11、INT4 主存加载/解量化与同步 repair、同节点同步运行，所有 radix cache 关闭；每 rate 两 seed、相同一百请求 Poisson 轨迹。同轮最低负载平均完成时长 0.31–0.49 倍；另行运行的峰值完成率 1.6–2.5 倍。完成率在轨迹中段的到达时间窗内计完成数，两端试过剔十/二十/三十请求，主图取二十。§5.3 是 batch-one 步组成的时间估算，不与该服务测量混用。

§6.2 明确服务实验在 warmup 期间预编译各块，未计入受测请求时长；§6.2 冷启动摊销用八问×十六次同问 passages 重排，首请求承担编译，20% recipe 累计平均时长最终 0.762 倍，第五次才低于一并保持。回本点仅属于该轨迹。

## Support-and-limits

支持[近似 KV 与生成工作量](../notes/approximate-kv-and-generated-work.md)的条件解释：局部 prefill 节省、输出工作量和完整请求完成必须分别计量。作者测量未在本库复现，不推向任意任务、缓存热度或跨调用恢复。

研究价值高，补完成时长桥梁；启发价值高，揭示执行方式可能改变工作量；可靠性中，原文可定位但实现与原日志未核。
