---
title: "Write, Return, Reserve：CPU KV物理页与外部准入"
date: 2026-12-04
draft: false
tags: [kv-cache, cpu-inference, memory]
id: "d5f4a5ba-5674-4524-8549-79b9dabdb775"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
---

## Identity

Hariraam Kethisvarasuthan、Suresh Michael Peiris，*Write, Return, Reserve: KV Memory for Multi-User CPU LLM Servers under a Memory Budget*，[arXiv:2612.02487v1](https://arxiv.org/abs/2612.02487v1)。原始submission history、citation_date与HTML页眉均为2026-11-27T10:42:06Z，12-03公告，本轮12-04首次发现。ID月份与首提跨月原因未核，不推断延期或改写日期。

实际读[HTML](https://arxiv.org/html/2612.02487v1) §§3–5.3、6.1–6.6、6.9–6.11、8、D，Table2–3与§6.3指定行。固定llama.cpp基线为 `c060ca974c773c7c3d17fd1b66dc9d312bc292c0`。

本轮实际取得[官方ancillary artifact.zip](https://arxiv.org/src/2612.02487v1/anc/artifact.zip)，22,382,501 bytes、6505成员，SHA256 `52525116689cb879598aac743b12cd2fe439562511d6e79011607de8405d131b`。仅内存解包指定读取：`artifact/artifact/README.md`、`kvsnoop/kvmem.py`1–51、`kvsnoop/admit.py`准入/记账/relay/路由指定段（重点107–179、181–208、227–299）、`patches/t8-lazy-kv-v6.patch`65–105、122–165、210–243、261–267、307–327。不是只读目录，也没有遍读6505成员、执行脚本或重建作者系统。

## Evidence

指定patch和准入实现将匿名按写提交、MADV_DONTNEED归还与按prompt+最大输出预约分开。逐tensor页面取整和额外一页承担KV对齐，非KV增长另靠经验margin。relay结束的账面归还可能早于server真正释页约一步，需匹配flash attention启用且K/V按位置优先存储的布局并让所有生成经过proxy，非整个进程严格OOM保证。

同Qwen2.5-1.5B、每slot16k、stock promptcache关闭的峰值对照为12.3倍，但计量未包含已暖共享文件权重pagecache，不能推成整机RAM。§6.6 Table2在15服务核、6GiB、64用户、10%长文档、30分钟截止、两边cache关闭下，修改版64slot与调好stock10slot加队列均完成192请求。吞吐0.135/0.144 req/s、TTFT约3/362 s、每输出token1.11/0.11 s；已饱和CPU吞吐未增。Table3未饱和4核、2/3GiB才有1.26/1.17倍吞吐，不混用。

§6.11的8用户6轮、充足内存对照显示立即回收的复用代价：重处理prompt7,464→50,966 token，后3轮TTFT1.1→6.2 s、吞吐下降1.71倍。同批组成输出验证与任意调度恒同不同；部分统一KV基线在PR29510修复前的版本，保留版本边界。

## Support-and-limits

支持[CPU KV提交、归还与准入](../notes/cpu-kv-commit-return-and-admission.md)，补充既有分页/驻留和请求时延解释。研究与启发价值高，局部代码可定位，测量可靠性中；未复算原数据、510次运行、释放/取消时序、当前upstream或完整会话。2026-12-11优先原归档分析与更新对照。
