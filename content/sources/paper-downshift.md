---
title: "Downshift：运行时降位与验证后提交"
date: 2026-12-15
draft: false
tags: [inference, caching, quantization]
id: "f68a5ff9-6b6b-4dba-921c-3a5cae62a304"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Tianle Zhou、Yang Zhang、Tianyu Wu、Zhuohan Wang、William Nixon、Zhaoyuan Su、Juncheng Yang，*Downshift: Workload-Adaptive LLM Serving with Dynamic KV Precision*，2026，[arXiv2612.18060v1](https://arxiv.org/abs/2612.18060v1)，[HTML](https://arxiv.org/html/2612.18060v1)。首提2026-12-11T07:00:55Z，12-14公告；12-15在窗口内首次指定深读。

实际读§§2.3–2.4、3.1–3.5、4.1–4.4、5.1/Table2、5.2–5.3、6、AppendixA/Tables3–5与B/Tables6–7。非整篇全文，没有视觉、代码、原logs或GPU复现。

## Mechanism-and-reference

嵌套位平面把运行时INT8→INT4→K4V2降精度接到分配器的整块归还，避免先创建另一完整表示；BASE/VMID/REFINE分层与固定描述符表的设备地址避免降位时重捕CUDA graph，表项仍会更新（丢平面offset=-1，验证时临时指向恢复平面），同一捕获内核按每页当前平面读取。被删旧低位无法直接恢复，后续新写可升精度，全部降位也无法避免抢占时照常抢占。

默认近似，约1%的被降位Qwen3-8B token变化。可选delayed verification写时镜像低位到pinned host，内部投机span不超过32，验证前不对外提交、终止也延后；KV池外另留1GiB HBM重建INT8，以相同batch-invariant内核teacher force，提交最长匹配前缀并在首错处换INT8 token。Gumbel按请求seed/token位置/vocab索引保持随机选择。参照是指定INT8引擎，作者300请求greedy/温度0.6与1的bit-identical测试不是BF16、跨厂商或本库独验；DV与host prefix tier不同时开启。

## Experimental-scope

全部单GPU。主RTX PRO6000 Blackwell Max-Q96GB/300W/PCIe5，另H100/H200，五模型至8B、人为KV池压力，vLLM0.26。Azure/Burst保到达而替换成长reasoning文本，阶梯每级1000秒、前三百秒不计；FreeInference闭环36分钟前四分钟不计，保长度、前缀和工具时间而非原文。联合SLO为TTFT不超过2秒且平均TPOT不超过100毫秒，排队/准入迟到和没有首token算miss。

Table2(c)RTX/Qwen3-8B agent同host预算下FP8+offload73.0%、Downshift无host86.8%、完整99.0%。Ouro模型另为69.4%、87.1%、94.8%，不混用。Fixed INT4/K4V2无prefix命中，差值不单独识别动态位宽。DV99.6%来自Qwen3-8B的另一三轮6分钟1.39请求/秒加18分钟0.57请求/秒负载，不能同99.0%合并。

404题无负载测试相对BF16准确率差的置信区间每边3至4个百分点且含零，并不证明等价。served只配对两边均完成请求，Azure five-step对FP8一项低1.4个百分点、p=0.006、4691个配对且区间不含零；相同gate与INT8参照另有不同结果，不能因果归于单组件。TurboQuant在部分小模型Azure的miss更低，不能宣称对全部基线都胜。

## Support-and-limits

支持[动态位宽与对外提交](../notes/kv-cache-optimization.md#dynamic-precision-and-output-commit)，补静态四位内核、机器舍入和完整请求工作量。原实现、固定batch-invariant契约和所有到达请求的输出logs仍待获取；本库未复现性能、质量或逐位一致性。
