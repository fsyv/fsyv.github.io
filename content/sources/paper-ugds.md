---
title: "uGDS：GPU直存的数据、控制与完成路径"
date: 2026-10-26
draft: false
tags: [storage, inference, papers]
id: "bb940f39-3f8e-4b1a-9aec-bd91b2b42769"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

- 作者：Jing Wei、Guanyi Chen、Qi Chen、Chuyu Zhang、Zheng Zhou、Chutian Wang、Jian Zhang。
- 原题：*uGDS: A User-Space Development Kit for High-Performance GPU Direct Storage*，2026。
- Canonical：[arXiv2610.30868](https://arxiv.org/abs/2610.30868)，首提v1于2026-10-22T07:45:58Z；当前已核v2于2026-10-23T01:57:07Z提交。10-26实际指定阅读固定v1，不能写成当时已核只有v1。属于监测窗口补遗漏，非上次运行后新首发。
- 实际材料：[HTML](https://arxiv.org/html/2610.30868v1)，2026-10-26读取。

## Reading

§2.1–2.3、2.5–2.6、3.1–3.4、§4设置及4.3–4.6，另§4.2指定比较段；图仅图注和正文数字。未读PDF、代码、全部图像或复现实验，未核故障注入。正式出版限定检索没有取得可核记录，不证明没有发表。

## Evidence

NVMe命令构造、doorbell和完成队列在CPU用户态，payload经SSD→GPU的PCIe P2P DMA。预注册移出pinning/地址转换，不能据此说CPU控制成本消失。异步入口排入host callback，callback在上游stream工作完成后执行I/O并等待DMA完成，才放行下游kernel；同流严格顺序，独立流或无依赖批请求才可重叠/乱序完成。跨GPU/NVMe/RDMA的生产者—消费者同步仍需应用events或完成令牌。

§4.6同16MiB读，uGDS/GDS单线程同步为5.54/5.78GiB/s，单异步stream为5.49/2.36GiB/s。应用平台A100-SXM4-40GB、Samsung990PRO、PCIeGen4×4、cross-root-port P2P；Qwen3-0.6B、vLLM0.20.1+cu129、LMCache0.5.1.dev35、PyTorch2.11.0+cu129、CUDA12.9，关闭vLLM内存automatic prefix caching、强制SSD-only cache hit。32,768token单请求中位TTFT为GDS1915ms、uGDS715ms。不能把受控路径比较解释为物理链路上限提高或全部端到端因素已独立隔离。

Figure14用发起线程CPU time/wall time定义利用率：一线程/一QP/1MiB时，polling100%与中断4.15%，延迟232.6→245.3μs。中断涉及kernel MSI-X/eventfd/ppoll；不是整机CPU或能耗测量。

## Limits

解绑目标SSD的kernel NVMe driver，以raw block/aligned offset访问，放弃普通POSIX目录、锁和OS page-cache coherency，API相近不等于接口语义完全等价。硬件超时隔离handle并保留潜在DMA资源、等待外部reset是作者设计，未复现验证。应用只测特定命中路径，未覆盖miss、混合负载、长期稳定性或输出质量。原文goodput图注为logical KV tokens/s，未见SLO阈值/成功分母，不沿用本库SLO-goodput定义。

## Support

扩展[KV访问成本](../notes/kv-cache-optimization.md#direct-storage-and-ordering)中有效带宽的执行条件；不替代[逐请求服务目标](../notes/storage-latency-and-slo.md)的完整评价。

## Version-followup

2026-10-28，题录/history核到v2于2026-10-23T01:57:07Z提交，纠正10-26研究账本/回执曾称“仅v1”的版本核查。10-26实际读取固定v1的范围仍保留；本轮没有比较或读取v2正文，不把v1机制与数字升级为v2证据，也不将旧更新称为今日新发表。历史run不追溯改写。

2026-11-02，实际分别取得v1/v2 HTML，将可见文字归一空白逐行比较，仅见版本横幅日期不同；人工指定复查§2.1 raw语义。此范围不包含PDF、图像、TeX或源码差分，不能称两个完整版本相同。作者[ScaleX-IO/uGDS固定提交README](https://github.com/ScaleX-IO/uGDS/blob/05bada9174eed5055cf886fac385ff191cf86f6a/README.md)（committer时间2026-10-23T11:22:37Z）只读API Coverage/Roadmap：block-device fd/no filesystem，POSIX路径仍是未来计划；未读代码、故障或新性能实验。没有新增同语义/混合负载尾部证据，不重复推介性能数字。

## Async-implementation-and-bench

2026-11-30 首次指定深读作者实现；题录仍v2，GitHub默认HEAD仍为[05bada9174eed5055cf886fac385ff191cf86f6a](https://github.com/ScaleX-IO/uGDS/tree/05bada9174eed5055cf886fac385ff191cf86f6a)，committer时间2026-10-23T11:22:37Z。新增是旧实现的读取范围，不是新版本或新性能实验。

两次指定深读范围属于同一canonical研究：一为async/API/I/O/原测试，二为e2e客户端、脚本与说明。具体读取：ugds_async.cpp 1–428；ugds_io.cpp 12–162指定上下文及165–340；ugds.h 150–180指定上下文及236–303；ugds_buf.cpp 1–80；test_async_errors.cu 1–97、test_async_stream_order.cu 1–69、test_async_late_binding.cu 1–86；bench_client.py 75–272；run_e2e_bench.sh 1–75/155–205/215–247；bench README 1–180。论文仅定位官方代码/数据入口和题录等，没有重新深读。

- [async_validate与参数保存](https://github.com/ScaleX-IO/uGDS/blob/05bada9174eed5055cf886fac385ff191cf86f6a/src/ugds_async.cpp#L55-L102)检查指针/注册状态并持有引用，未解引用size/offset；同文件171–184为host函数入队返回，214–267为读入口和失败回滚。
- [callback](https://github.com/ScaleX-IO/uGDS/blob/05bada9174eed5055cf886fac385ff191cf86f6a/src/ugds_async.cpp#L28-L53)执行时读取参数，把do_io_internal返回值写入bytes_done，再释放引用并正常返回；[I/O 84–101行](https://github.com/ScaleX-IO/uGDS/blob/05bada9174eed5055cf886fac385ff191cf86f6a/src/ugds_io.cpp#L84-L101)支持执行时size为零的负EINVAL静态例。AI未执行此例，不把源码分支当真实设备故障报告。
- [stream-order测试22–59行](https://github.com/ScaleX-IO/uGDS/blob/05bada9174eed5055cf886fac385ff191cf86f6a/test/functional/test_async_stream_order.cu#L22-L59)在同步后另查完成字节数与内容；[late-binding测试33–75行](https://github.com/ScaleX-IO/uGDS/blob/05bada9174eed5055cf886fac385ff191cf86f6a/test/functional/test_async_late_binding.cu#L33-L75)先将pinned size设零，再由同流前置kernel改4096。
- [bench客户端196–244行](https://github.com/ScaleX-IO/uGDS/blob/05bada9174eed5055cf886fac385ff191cf86f6a/examples/vllm_lmcache_bench/bench_client.py#L196-L244)将两项外部query/hit计数正增量作为通过条件；[README121–129行](https://github.com/ScaleX-IO/uGDS/blob/05bada9174eed5055cf886fac385ff191cf86f6a/examples/vllm_lmcache_bench/README.md#L121-L129)再要求初始化日志，TTFT speedup不是通过门槛。脚本215–247行核raw-device初始化并关内存prefix cache；客户端98–157行仅计时与token计数，没有文本比较。

未编译或执行原测试、服务、GPU、SSD或故障注入，未审LMCache实际结果消费函数。因此只支持[异步结果与服务观测](../notes/kv-cache-optimization.md#async-result-and-service-observation)的限定契约和验收区分，不称LMCache静默吞错、输出正确性或线上SLO已验证。

## Lmcache-result-consumption

2026-12-07 回访旧实现。官方题录仍为 v2，本轮没有重读论文正文。作者固定 README 的 News 链到 [LMCache PR4420](https://github.com/LMCache/LMCache/pull/4420)，实际核 merged=true、2026-08-18T01:54:10Z 合并，提交为 [ac2f9cf3e19aa9282df61a5e0769227ae41cf225](https://github.com/LMCache/LMCache/tree/ac2f9cf3e19aa9282df61a5e0769227ae41cf225)。uGDS 作者 HEAD 仍为前述 05bada 提交；示例环境脚本安装本地 sibling LMCache/vLLM，没有固定其 revision，不能据路径追溯将合并代码绑定为每次性能运行的二进制。

指定实际读取的两范围是 uGDS README/环境路径与 callback 1–58 行，以及 LMCache 固定集成/测试和局部当前重构：

- [`_ugds_async.py` 289–315/362–408](https://github.com/LMCache/LMCache/blob/ac2f9cf3e19aa9282df61a5e0769227ae41cf225/lmcache/v1/gpu_connector/_ugds_async.py#L289)：保存延后使用参数与结果字段，入口 `_check` 后返回 `Submission`；结果属性可读，不意味着调用者已读。
- [`gds_context.py` 203–205/238–243/392–448](https://github.com/LMCache/LMCache/blob/ac2f9cf3e19aa9282df61a5e0769227ae41cf225/lmcache/v1/gpu_connector/gds_context.py#L392)：按流保活，每 64 次提交后建立事件，按事件完成释放；未读取结果字节数。
- [`gpu_ops.py` 29–32](https://github.com/LMCache/LMCache/blob/ac2f9cf3e19aa9282df61a5e0769227ae41cf225/lmcache/v1/gpu_connector/gpu_ops.py#L29)将 GDS 对象交给 `transfer_async` 后返回。旧 [`lmcache_driven_transfer.py` 490–502/545–553/599–609/1355–1435](https://github.com/LMCache/LMCache/blob/ac2f9cf3e19aa9282df61a5e0769227ae41cf225/lmcache/v1/multiprocess/modules/lmcache_driven_transfer.py#L1355)给出 slab→临时缓冲→分页 KV 的顺序，以及同步入队异常、键数、事件和成功标志的关系。
- [`test_gds_context.py` 523–561](https://github.com/LMCache/LMCache/blob/ac2f9cf3e19aa9282df61a5e0769227ae41cf225/tests/v1/gpu_connector/test_gds_context.py#L523)为 24 MiB 正常 round-trip，同步后 `torch.equal` 比内容；`test_ugds_async.py` 的 fake-library 指定测试只核参数、入口错误和结果属性。只读未执行，不覆盖设备延迟错误。

研究员还在内存中读取该固定提交的 GitHub tar.gz，8,165,797 字节，SHA256 `055e948e10624140c43c139fae7f3e1516d23dc11fe868f55a10c18876175b62`。2,285 文件中 1,195 个 Python 文件做 `bytes_done/_bytes_done` 精确符号筛查，命中仅三个 backend 的定义、传指针与文档及两个单测读取，未见生产 Python 直接消费。这是限定符号筛查，不覆盖其他语言、别名或全部代码语义；未解压落盘或执行外部代码。

局部当前对照固定到 [980aeedae9aa8cd95c15b7ec981a19c3ace43ad8](https://github.com/LMCache/LMCache/tree/980aeedae9aa8cd95c15b7ec981a19c3ace43ad8)，committer 2026-12-06T13:36:41Z：实际读 `gds_backends/base.py` 17–36 及 GDSHandle 文档、`gds_backends/ugds.py` 提交/结果实现、`gds_context.py` 515–529 的 `event.is_complete()` 释放。当前 `gpu_ops.py` 已移除旧 GDS 特判，未追新 staging 全链，因此不把旧链写成当前所有服务行为。

这些原码支持[生命周期与结果验收分开](../notes/kv-cache-optimization.md#application-result-validation)的候选修订。代码事实可靠性高，设备和用户后果未验证；未 GPU/NVMe 运行、注入故障或复现性能。下一次 2026-12-14 以固定版本 deferred-error 注入和逐请求输出原件推进。
