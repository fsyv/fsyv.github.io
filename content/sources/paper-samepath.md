---
title: "SamePath：跨 GPU 数值计划与同种子前向重放"
date: 2026-12-09
draft: false
tags: [llm-inference, reproducibility, numerical-analysis]
id: "6ac7605f-f814-424a-b4d3-8eae4e4a5be4"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Yifei Wang、Jianxing Qin、Hancheng Ye、Qinsi Wang、Tingjun Chen、Hai Helen Li、Danyang Zhuo、Yiran Chen，*SamePath: Full-Stack Deterministic LLM Inference Across GPU Generations and Vendors*，2026，[arXiv:2612.11575v1](https://arxiv.org/abs/2612.11575v1)、[固定 HTML](https://arxiv.org/html/2612.11575v1)。首提 2026-12-07T17:53:07Z，12-08 公告；首提换算上海时间为 12-08T01:53:07+08，早于上轮终点 12-08T07:30+08；本轮是补 12-08 新公告与遗漏，不称上轮终点后新首提。

2026-12-09 Domain Monitor 指定读 §§3–7 的数值计划、运行时、硬件、实验与限制，式 1–4、Tables 3–5；图只读文字与图注，未核 PDF 像素、源码、原 archive、日志或 GPU 执行。Architect 据会话证据整合，不能把指定范围称全文复现。

当前工件补核读取 [固定 README](https://github.com/Afterglow231/SamePath/blob/f1f9143cef87c12ddc9bfb18794df90e685c90d6/README.md) 全文与完整非截断树，提交 `f1f9143cef87c12ddc9bfb18794df90e685c90d6` 的 committer 时间 2026-12-08T22:41:42Z，换算上海时间为本日 06:41:42，早于 07:30 监测终点；实际读取为启动后的工件补核。树仅有 LICENSE、README.md、assets/overview.png；README 称完整代码、kernel 与 checkgate 约两周后发布。当前记录不是可运行 artifact 审核。

## Numerical-object

同 tier 内固定 BF16 checkpoint、prompt、采样参数、seed，目标为 token ID 与逐项 FP32 log-prob 全 32 位相同。Family 保留原生 BF16 路径，限受测 Hopper/Blackwell；Cross 采用 exact int8 产品替换线性层及定序 FP32 FMA，跨受测 NVIDIA Ampere–Blackwell，但依赖 NVIDIA 特殊函数与 warp 约定；XV 进一步软件化特殊函数与固定点归约以跨 NVIDIA/AMD。不同 tier 的算术对象不同，不共享一个 bits 相同承诺。

bal8 在 128 宽 K 块上，以行/列最大绝对值取二幂指数，截断缩放值后拆成三个 balanced base-256 int8 digit。九种 digit 乘积中略去最低×最低项，余八组 exact int8→int32，整数合并后一次 FP32 舍入和二幂缩放，再定序累加各块。tiny operand 截断和遗漏项使它成为明确的 BF16 乘积近似，而非原生 BF16 复制。

注意力按绝对 512-key 块、内部 64-key tile 从左到右合并；GDN 按绝对 64-token 块，末块补零，只在块界存状态。TP 求和维固定四逻辑 cell，各 cell 按同一 BF16 舍入，再以 FP32 的固定括号合并。TP 仅支持 1/2/4，更多设备需更改网格和计划。XV 对 exp/log/Newton 采用定序 IEEE 运算，以 int64 定点归约消除 warp 宽度造成的树差异；编译器设置与显式 FMA 同属契约，不能只凭源级公式推出机器输出。

## Sampling-and-speculation

目标选择器以请求 seed、绝对 token 位置及候选 token 索引散列 Gumbel 噪声，不按 batch 位置或已经消费的随机数计数。报告 log-prob 使用 top-k/top-p 过滤前的统一 log-softmax。普通投机 rejection 保持目标分布，却不自动保持同 seed 的具体轨迹。

SamePath 逐位置比较 draft token 与目标选择器结果，相同则继续，首次不同时提交目标 token 并丢弃其后行；KV/GDN 只推进实际接受长度，全匹配另交 bonus。前提是相同已承诺 prefix 对应同一 logits 行，即 row invariance。内核、module、端到端三个层次须比对同 tier 的 reference archive；有限 checkgate 不证明未测输入、硬件或编译器普遍相同。

## Measurements

§6 的 SGLang v0.5.21 分支覆盖四个 BF16 Qwen checkpoint、八种 GPU 的不同子集：Qwen3-8B，含 GDN 的 Qwen3.5-4B/Qwen3.8-27B，以及 Qwen3.6-35B-A3B MoE。Table 3a 为 Family 416/416、Cross 1128/1128、XV 12337/12337 次 response comparison 成功，合 13881 次，含重复与不同池；并非完整八 GPU×四模型×功能笛卡尔。Family/Cross reference 为 H100，XV 为 MI325X。最多 4096 新 token 的完整长生成池只覆盖 Qwen3.5-4B、1819 道 MATH500+GSM8K 问题与 MI325X/H200/B200；长 prompt 的 chunked prefill 未端到端测。

§6.4 并发 64、每请求 512 新 token、同 GPU 默认 SGLang 无投机作分母的 output token/s：Family 在 H100 为默认的 60–80%，B200 为 64–74%；XV 在 B200 的 Qwen3-8B/3.5-4B 为 36%/55%，MI325X 四模型为 39–48%。低并发开启投机相对无投机 default 的比例，不是双方同开投机的优势；MI300X 同开投机 default 分母下，XV 仅 46%。

§6.3 在同 H100、64 条 1024-token 固定序列上 teacher-forced 计算 log-prob，参考为 HuggingFace FP32（禁 TF32，FP64 log-softmax）。Qwen3.5-4B default 平均绝对误差为 5.50e-3，XV 相对增 2.8%（95% 区间 +1.1% 至 +4.6%），约多 1.5e-4/token；Qwen3-8B 相对 −0.3%（区间 −2.0% 至 +1.5%）。任务分数一个 seed/题；4B MATH500 为 XV 87.2%、default MI325X 87.8%，差 −0.6 个百分点、区间 [−3.1,+1.9]，未显著不证明等价。作者也未把不同默认 GPU 的分数与截断率共同变化归为质量提高。

## Support-and-limits

支持[逻辑计划与跨厂商前向](../notes/certified-summation-and-layout-invariance.md#logical-plan-and-cross-vendor-forward)，新增数值计划、绝对位置随机性和投机提交共同维持逻辑生成的条件。CertiSum 的 MXFP4 训练、Unimatch 的布局前向和本研究的不同 tier 是不同承诺对象，不互相继承。

研究价值高；启发价值高，逐位重放可与数值近似并存。机制条件可核，整体实测可靠性中，因缺源码、reference archive、原日志和 GPU 独立执行。下一步先取得实现和 manifest，再核实际 checkgate、编译器与新硬件；不把 README 发布时间承诺当工件已经发布。
