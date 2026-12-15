---
title: "Flide：共享主干、独立分支与浮点负载不变性"
date: 2026-11-03
draft: false
tags: [llm-inference, attention]
id: "45829632-e529-4747-81e9-c8fc7967fce8"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Bobo Li、Jiajia Song、Hao Fei、Wynne Hsu、Mong Li Lee，*Flide: Accelerating Decision Inference with Exact State Forking*，2026，[arXiv2610.42148v1](https://arxiv.org/abs/2610.42148v1)，首提2026-10-30T17:59:38Z，当前仅v1，11-02公告。本日补上次遗漏，不称今天新首发。

2026-11-03指定读取[HTML](https://arxiv.org/html/2610.42148v1)§1、§3.1–3.5式1–4/Proposition3.1、§4.1–4.3/Table2–4代表行、Appendix A证明、B/Table8版本、D/Table9的Qwen3.5-4B部分、E/Table12不变性与Table13局部成本、G测试说明。未读PDF/视觉图、源码或执行复现；论文列出作者repo不等于本轮已审。

## Mechanism-and-proof

§3.1以各单题prompt逐token最长共同前缀为主干，分支接各问题，输出为选项对应head行softmax。§3.2按请求/分支/逻辑位置隔离注意力，并从同一主干末GatedDeltaNet状态及卷积窗口分别启动循环。兄弟分支不进入彼此的历史。Appendix A按层证明精确算术下等于隔离forward，依赖所列因果层，不适用于任意状态机只加mask。

§3.3 GPU buffers保存元数据，按总stream容量选择CUDA graph；padding不可见，超容量按请求拆或单请求eager。§3.4增量checkpoint同时保存循环层FP32状态、卷积窗口及全注意力KV，token前缀匹配才恢复。§3.5默认浮点布局仍可改bits；optional invariant固定求和次序/chunk边界，限同软硬件下随负载不变，不是跨硬件等价或任务正确性证明。

## Comparison

§4.1/Appendix B：单H200、BF16；vLLM与Flide同prompts/CUDA graphs，vLLM每格选0.32.0rc1（10-14）与0.32.1rc1中更快build。SGLang0.5.21用其模板，MIS关闭graphs/radix/chunked prefill，故不能把全部引擎差归于delimiter。每并发级清prefix cache、各引擎独占，dataset副本tag防跨请求复用；1/8/32/64 clients是闭环并发。

Table2/3/9：Qwen3.5-4B、RACE-all256requests/1019questions，平均每state约4题，vLLM→Flide单客户端中位57.6→14.1ms；64clients吞吐67→124requests/s，单位不是token/s。57.6/14.1约4.09是AI算术，为整体引擎效果，不能单归ForkAttention。单题QuALITY（截至3600token）同4B为68.6→62.3ms、19.3→19.9requests/s；两负载不构成共享比例的单变量消融。

Appendix E/Table12的Qwen3.5-4B/RACE-all，默认14.3ms、C64吞吐118requests/s、Bits33.2%；invariant16.7ms、118requests/s、Bits100%。Bits是答案bits随load不变的比例，不是accuracy；正文≤10%开销仅C64吞吐，不能泛指单客户端时延。Appendix G是作者有限测试说明，包括0.8B十个DI请求对float64误差门槛，不是本库复现。

## Support-and-limits

支持[完整状态与分支隔离](../notes/kv-cache-mechanism.md#hybrid-state-and-forks)，和[HiState恢复条件](../notes/kv-cache-optimization.md#hybrid-checkpoints)是相关但独立的机制。研究价值高在扩精确复用条件，启发价值高在逻辑依赖与物理铺平可分；正文推导可核、系统未经运行，可靠性中。语义等价、浮点接近/bit不变与实际答案正确分别评价，不外推任意生成、跨硬件恒同或HiState已能直接组合。

## Verifier-audit

2026-11-10 复查论文仍为 v1，核对 HTML 指向的作者仓库，指定读取 [Flide v0.1.11 发布页](https://github.com/OmniJev/Flide/releases/tag/v0.1.11)和固定提交 50db86c0ce917ec76c190fa9fe2b21cfd544a8d9 的源码。发布于 2026-11-09T21:03:27Z，上海时间为次日 05:03。该验证文件可追溯到 [10 月 28 日的提交](https://github.com/OmniJev/Flide/commit/5b42b62788561d30a62722cef37f890c929bc113)，此次首次在知识库定点核查既有验证逻辑。

- [verify.py L38–73](https://github.com/OmniJev/Flide/blob/50db86c0ce917ec76c190fa9fe2b21cfd544a8d9/flide/verify.py#L38-L73) 定义输出数值相等、最大概率坐标差和基准分差门槛。源码使用 Python 标量相等和张量数值相等。
- [L107–149](https://github.com/OmniJev/Flide/blob/50db86c0ce917ec76c190fa9fe2b21cfd544a8d9/flide/verify.py#L107-L149) 分别运行单独请求、分支及批次对照。分支逐项检查后缀数与问题数相等的请求，批次按请求量选择 2、8、32 的测试轮次。混合批次在批次不变模式下额外检查 head 输出数值相等。
- [L151–186](https://github.com/OmniJev/Flide/blob/50db86c0ce917ec76c190fa9fe2b21cfd544a8d9/flide/verify.py#L151-L186) 对增长状态比较缓存启用与关闭。会话恢复 token 为零时跳过。分支及会话检查均只把基准前两名概率相差至少 0.05 的首选变化计为失败。
- [引擎计算入口](https://github.com/OmniJev/Flide/blob/50db86c0ce917ec76c190fa9fe2b21cfd544a8d9/flide/runtime/engine.py#L597-L693)可查询和更新同一引擎的缓存。[会话匹配](https://github.com/OmniJev/Flide/blob/50db86c0ce917ec76c190fa9fe2b21cfd544a8d9/flide/runtime/session.py#L68-L112)确认 token 前缀，[Qwen3.5 恢复](https://github.com/OmniJev/Flide/blob/50db86c0ce917ec76c190fa9fe2b21cfd544a8d9/flide/backbones/qwen35/graphs.py#L1155-L1195)同时恢复循环状态、卷积窗口和前缀 KV。

支持[验证门槛与算例](../notes/kv-cache-mechanism.md#verification-gates)。源码能确定判据，研究价值在于限定通过的含义；启发在于先为相同执行条件定义数值和选择观测量。算例为 AI 推导。未执行 Flide，未将此处实现等同于上文论文 Appendix E 的实测设置或结果。

## Quantized-verifier-audit

2026-11-17 增读 [Flide v0.1.14 发布](https://github.com/OmniJev/Flide/releases/tag/v0.1.14)、[v0.1.16](https://github.com/OmniJev/Flide/releases/tag/v0.1.16) 固定提交 0a34895bac9dafb2af7a8be235718b7d269605b5 以及贡献者 Lumea-art 的[合并 PR #23 开帖测试报告](https://github.com/OmniJev/Flide/pull/23#issue-6331034801)。v0.1.14 发布于 2026-11-11T23:11:38Z。测试报告对应 PR head 01646ecea411ae9f61607c4abc693ec199f6855c，合并提交 ee6a919c2c1740743a3f4673ecd731145d23f358 进入 v0.1.14。指定范围如下。

- [verify.py L60–95、110–186、194–204](https://github.com/OmniJev/Flide/blob/0a34895bac9dafb2af7a8be235718b7d269605b5/flide/verify.py#L60-L204)定位首选门槛、数值相等和 FP8 选项传入。独算、同请求分支与混批对照用同一个引擎，显式指定 FP8 就同用 FP8。
- [engine.py L171–191](https://github.com/OmniJev/Flide/blob/0a34895bac9dafb2af7a8be235718b7d269605b5/flide/runtime/engine.py#L171-L191)拒绝 FP8 与批次不变模式并用。[fp8.py L90–106](https://github.com/OmniJev/Flide/blob/0a34895bac9dafb2af7a8be235718b7d269605b5/flide/kernels/fp8.py#L90-L106)的 FP8 线性路径用按 token 缩放的激活调用 torch._scaled_mm。
- PR #23 的 “How it was tested” 记载一张 RTX 5090 Laptop 24GB、torch 2.14.1+cu132、Triton 3.8.0、OneJev1.6-0.8B、4 请求 6 个问题、关闭批次不变模式。FP8 的 fork/load 最大坐标概率差为 0.0301/0.0387，同一报告普通权重下为 0.00736/0.00665。FP8 fork/load 均显示 PASS，符合首选容忍条件的比较各为 6/6。FP8 load 显示 “same bits” 0/6，但源码执行的是数值相等检查。混批是两请求一组，报告未列完整逐题概率或会话恢复实测。

[固定量化配置下的验证](../notes/kv-cache-mechanism.md#quantization-and-validation)据此限定能运行的配置与通过口径。研究价值高，因为新增选项容易被误读为量化误差对照。启发价值在于先确定参考路径，再决定要归因哪种扰动。固定代码的配置门槛可直接核对。概率差来自贡献者报告，未在 v0.1.16 上独立运行，FP8 相对普通权重的准确率与底层浮点差来源未测。

## Same-round-prefix-merging

2026-12-01回访，论文仍v1；[v0.2.1](https://github.com/OmniJev/Flide/releases/tag/v0.2.1)发布于2026-11-29T03:54:21Z，固定提交 `2e4688176fdd8e1de895ef75c7141b4c8ff21862`。指定读取该提交的 [merge.py L16–73](https://github.com/OmniJev/Flide/blob/2e4688176fdd8e1de895ef75c7141b4c8ff21862/flide/runtime/merge.py#L16-L73)、[engine.py L475–506](https://github.com/OmniJev/Flide/blob/2e4688176fdd8e1de895ef75c7141b4c8ff21862/flide/runtime/engine.py#L475-L506)及 [test_merge_plans.py L13–61](https://github.com/OmniJev/Flide/blob/2e4688176fdd8e1de895ef75c7141b4c8ff21862/tests/test_merge_plans.py#L13-L61)。仅读代码和测试，没有执行作者程序或下载模型。

这条路径把同一轮的完全相同前缀请求编译为共享主干和多个独立分支，并不要求先前调用已留下持久缓存。分组键包含前缀token元组、attention、offset和展平positions；media、空前缀、空后缀及携带vllm_ref的计划不合并。命中组后依次拼接suffixes并逐分支保留reads，返回时按原计划分支数拆回原索引。调用门槛同时要求_merge开启、batch_invariant开启且有多于一个非空计划。逻辑前缀相同与机器算术随形状不变分别受控，不能从这几个静态门槛推出所有输入逐位相同。

结构测试核组数、分支顺序、reads数量、还原输出以及空/不同前缀情形，不是GPU概率输出相等测试。[贡献者PR #64](https://github.com/OmniJev/Flide/pull/64)报告OneJev1.6-0.8B、RTX5090 Laptop、6045-token共同前缀与batch_invariant=True下的4/8/16请求各三次run_plans对照，最大概率差均为0。此为贡献者报告，不是本库运行；其计时与merge.py头注的另一组计时不可混用，本日不引用性能倍数。

engine.py L998–1075另涉及部分共同前缀的session-carrier路径，本轮只定位入口，未完整审其行为。新静态范围没有补上跨调用session恢复、32B冲击恢复或数值验证的执行缺口，因此仅记来源增量，不增加第五项晨报发现。研究价值中、启发价值中；固定代码门槛可靠性高，数值与性能整体仍中。12-08仅固定输入的同设备概率输出或session恢复原件触发后续。
