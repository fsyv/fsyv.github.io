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

据 §4.1，原 S-LoRA 论文在这一对照下用吞吐比较，工件结果文件另存首块时延和达标率。0.2.5 在原论文首次公开后发布。Kliukovkin 未重跑被提议的系统。12 月 18 日未独立审查代码与日志或执行 GPU 实验，只能按预印本所述版本和环境解释这些测量。

## Length-records

2026-12-25 回看 v1 第 4 页 §4.1 和 §8 公开入口，核实 v1 未变。增量来自 Kliukovkin 的 [multi-lora-bench 固定版本](https://github.com/kliukovkin/multi-lora-bench/tree/d044fa69c29ceef866960f172ea2f756d3ceecf5/paper1/logs/a100-sxm-b1load)，下列文件均相对于该目录。12 月 18 日 17:01:59 UTC 的版本保留了 [12 月 13 日提交](https://github.com/kliukovkin/multi-lora-bench/commit/8d3b00c5e91132757eba0dddd5af86e022b230db)中的长度记录。实验发生于 12 月 4 日。没有将发现日期当作运行或发表日期。

- 读上级项目说明及 `extra.sh` 第 8、12、15–26 行、`extra.log` 第 5–8 行。比较 `launch_v025_n2_s42.log` 与 `launch_x025_n2_len.log` 第 15–24 行的启动输出，分开普通运行和加长度字段的运行。后者使用 LLaMA-7B 基座，标签为 `x025_n2_s42_len`。
- 读 `run_cell.py` 第 23–34、60–95 行、`cells.jsonl` 的对应行与 `perport2.py` 第 7–18 行。全局截止包住整次测试，逐请求文件只记录已返回项目。长度分类扣除固定字符，和程序保存的首块计时属于两套字段。
- 按实验指定的 [S-LoRA 客户端](https://github.com/S-LoRA/S-LoRA/blob/c1ddf488781ea7f551cd0bb07bfd097124c93411/benchmarks/run_exp.py#L81-L116)核 2024-01-04 版本的提示拼接、收块和解码，另查同文件第 152–156、196–197 行、同提交 `benchmarks/trace.py` 第 29–60 行与 `slora/utils/metric.py` 第 13–19 行。首块的计时早于响应解码完成。
- 逐项核 `cell_x025_n2_s42_len.log` 与 `cells_x025_n2_s42_len_requests.json`。后者没有请求编号。用提示重复次数、请求输出长度和保留两位小数的两项时延作键，2868 组一一对应，顺序一致。分类用文本字符数，门槛用 JSON 原精度。另按种子重建两个端口的分配，与输入和请求长度逐条核对。

[首块与字符长度的联合计数](../notes/storage-latency-and-slo.md#first-chunk-and-length)及单字符敏感性是 AI 复算。没有执行作者程序、复跑 GPU 或取得完整响应，分档的可复算性不保证它能识别真实内容。

## Capacity-check

2027-01-01 复查同一研究的 v1 题录、摘要和下列公开工件。新增问题是单序列的容量是否排除某些输出长度。这里分别固定日志、客户端、引擎和词表的版本，未把后两者认定为当时机器的逐字副本。

- 仍用 [Kliukovkin 的长度记录](https://github.com/kliukovkin/multi-lora-bench/tree/d044fa69c29ceef866960f172ea2f756d3ceecf5/paper1/logs/a100-sxm-b1load)。核对 `extra.sh` 第 8、12、15–24 行、`extra.log` 开头、`run_cell.py` 第 23–31、36–95 行、`perport2.py` 第 8–18 行和 `cells.jsonl` 第 13 行。启动日志 `launch_x025_n2_len.log` 第 7–24 行按输出顺序将 1,357 块对应到端口 8001，3 块对应到 8000。两进程日志交错，块数行没有直接标端口。全部 2,868 次 HTTP 200 中两个端口各占 1,515 和 1,353 次。
- [S-LoRA 客户端同一提交](https://github.com/S-LoRA/S-LoRA/tree/c1ddf488781ea7f551cd0bb07bfd097124c93411/benchmarks)的 `trace.py` 第 29–60 行、`run_exp.py` 第 51–55、81–116 行、`launch_server.py` 第 87–99 行说明如何生成提示、分配端口及传入长度。按 NumPy 的 RandomState 种子 42 先取 3,000 个形状参数为 1 的幂分布样本，各乘二取整作为端口偏移。再顺次取两组 3,000 个从 8 到 511 的均匀整数，作为提示重复次数和输出要求。用请求编号查两组长度，与长度日志逐行核对，再同延时表配对。例 837 在该日志第 834 行及 JSON 第 834 项。
- [vLLM 项目 0.2.5 的源码](https://github.com/vllm-project/vllm/tree/31c1f3255ee9771538da138396e1a50e369f8723/vllm)为 2023-12-14 的提交。下列行号相对于链接目录。`engine/arg_utils.py` 第 26、143–147、204–207 行、`config.py` 第 197–198 行和 `core/block_manager.py` 第 82–120、143–165 行定义块长、滑窗与分配。顺读 `sequence.py` 第 18–44、110–179 行、`core/scheduler.py` 第 139–168、214–235、351–377 行，可区分暂时无空位、释放后重算和总块数不足。`engine/llm_engine.py` 第 316–322、399–417、550–575、660–708 行及 `sampling_params.py` 第 90–115 行给出单序列的逐步生成与结束路径。`outputs.py` 第 77–112 行和 `entrypoints/api_server.py` 第 26–41、56–69 行区分内部输出字段和返回给客户端的文本。
- 分词路径见同版 `transformers_utils/tokenizer.py` 第 15–43、78–82 行、`engine/llm_engine.py` 第 277–283 行和 `engine/async_llm_engine.py` 第 186–199 行。用 [Huggy LLaMA 7B 的固定版本](https://huggingface.co/huggyllama/llama-7b/tree/4782ad278652c7c71b72204d462d6d01eaaf7549)的 `config.json`、`tokenizer_config.json` 与 `tokenizer.json` 核对滑窗、起始标记、空格规范化和词表合并规则。按此复算全部 504 种提示，依次为编号 1、重复相应次数的 15043 和一个 29871。日志的模型修订号未固定。

[容量界与三条返回](../notes/storage-latency-and-slo.md#capacity-and-output-length)为 AI 条件推导。独立核对方法是按 8000 端口完成记录的次序，提示长度超过 48 时记下提示长度，提示能装下但生成前所需长度超过 48 时记下首次装不下的 49。两类分别有 1,262 和 84 条，合起来与启动日志中调度器第 161 行的全部告警长度顺序吻合。长度 49 在两类中都可能出现，不能单凭告警值为请求指派停止原因。未重跑服务或验证现场软件包。
