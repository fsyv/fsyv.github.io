---
title: "归约树改变后，怎样仍得到逐位相同的结果？"
date: 2026-11-18
draft: false
tags: [numerical-analysis, reproducibility, training]
id: "79d67b0a-d89b-4b96-9e2b-2de5573a0568"
kind: note
maturity: developing
endorsement: ai-candidate
math: true
---

**判断归属：AI 候选。** 原有条件化机制与实验来自 [CertiSum v1 指定阅读](../sources/paper-certisum.md)；12-01新增 [Unimatch v1](../sources/paper-unimatch.md) 的输出分区、forward保证与准确度反例。本页解释未获用户确认，未独立审查内核或运行GPU。

## Fixed-terms-and-exact-sums

普通浮点加法会在中间步骤舍入，改变括号可能改变结果。保持原归约次序是一种办法；另一种办法是固定求和项，并让所有部分和都精确，直到最后一次统一舍入。CertiSum 研究后一条路线，目标是指定量化计算在平台和并行布局变化后逐位相同，比较对象不是未量化的实数模型。

先固定输入量化对象。MXFP4 每 32 个元素共享一个二幂尺度；若先按设备切片再各自分块，边界变化就可能改变尺度和量化值。作者按全张量位置固定分块，并要求量化维度的分区边界对齐 32 个元素。只有乘积项本身一致，讨论求和顺序才有意义。

在共同二幂单位下，把一个点积的各项表示为整数。为了判断任意归约树是否都能精确相加，检查所有整数乘积的绝对值之和是否小于 $2^{24}$ ，并核对对应指数是否落在 FP32 有效范围。任意中间子集和的绝对值不超过这一绝对和，因此也可被 FP32 精确表示。最终结果很小不够：很大的正负项可能在最后才抵消，而抵消之前已经丢位。

该证书还需要平台内核满足契约：精确可表示的乘积与加法不得在隐蔽步骤丢位，不能先截成 BF16。符合 MX 数据格式本身不保证内核满足这项计算契约。未能取得证书时，作者转入精确计算路径；这表示充分条件未被证明，不等于原生输出已经被判错。

## Preserve-partial-sums

局部精确还不足以保证全局精确。合并前若先将各设备的部分真值分别舍入，会重新引入布局相关误差。原文附录 B.3 的例子取两个部分真值为 $2^{24}+1$ 和 $-2^{24}$ 。第一部分先舍入到 FP32 后变成 $2^{24}$ ，两部分相加得到 0；若先精确合并，再统一舍入，就得到 1。

因此跨设备中间表示必须保留精确部分和。注意力还要对分子与归一化分母分别精确合并，并保持 mask、随机选择、全局 loss 归一化和其他算子的数值定义一致。只替换 GEMM 不足以使整个训练轨迹一致。原文注意力定义还包含固定参考下的剪枝，不能把结果解读为标准未剪枝实数注意力的精确值。

## Evidence-and-cost

作者以 Qwen3-8B-Base、FineWeb-Edu 与 The Stack v3、200 步 AdamW 训练比较 AMD MI350X 和 NVIDIA GB200。全局每步 $1\times4096$ token，在单 GPU 和 TP4 设置下，逐步 loss、张量指纹、末参数和优化器状态 hash 相同。此处 TP4 切输出行和 attention head，没有跨 GPU 拆分同一归约，所以它主要检验跨平台及该分区设置。

另一组在 MI350X 上用全局 $4\times4096$ ，每 40 步恢复并依次切换 1 GPU、DP4、CP2、TP4、DP2。CertiSum 与不间断的单 GPU 参考保持 200 步相同；非精确 MXFP4 twin 从第 41 步开始分歧。同点单 GPU 恢复对照帮助排除仅由 checkpoint 引起差异。这一组才直接补上执行布局变化的证据。

精确性有代价。在 FineWeb-Edu、三种 8B–14B 模型和较大输入 $4\times4096$ 或 $1\times16384$ 下，CertiSum 相对非精确 MXFP4 twin 的时延高 11.8%–60.5%。较小输入的六个 TP 设置中，其时延为普通 BF16 的 1.05–1.36 倍。通信、时钟和部分 graph replay 等实现差异也在比较内，不能把这些数值解释为纯证书开销。相对 BF16 的某些较大输入加速亦不建立相同训练轨迹下的因果消融。

## Output-partitions-and-forward-guarantees

2026-12-01新增AI候选：[Unimatch](../sources/paper-unimatch.md)提供另一条实现路线。问题仍是并行布局改变时哪些运算必须相同，但它先问能否消除那次部分求和，再处理无法消除的归约。这不同于先要求所有原生归约都满足同一证书，也不替代前述CertiSum的特定MXFP4训练轨迹证据。

考虑一个两层投影。原生Col+Row布局在第二投影按求和维度分割，因此各GPU算一段部分和、先舍入，再通过all-reduce合并；分割方式改变会改变舍入位置。改成Col+Col后，第二投影按完整输出列分给GPU，每个输出列都在同一GPU使用完整求和维，最后gather完整输出。这样消除了该输出的跨GPU部分求和，却增加输入gather和布局转换。作者用tile分布与epilogue重叠通信处理这笔成本，逻辑变化本身不保证免费。

上下文并行、splitKV与专家并行仍需合并。Unimatch在第一次受布局影响的合并之前，把共同项转成共同尺度的整数。注意力把key按绝对位置固定在128-key网格，anchor、level和scale规则也固定。正式local-anchor取query所在块中最大可见score。归约树可以变化的前提仍是相同的单项算子、块网格与尺度，以及整数范围满足实现约束；不能仅由整数加法可结合就推出任意实现逐位相同。

原文§7.4在64张H20、Qwen3-30B-A3B与含GDN的Qwen3.6-35B-A3B上，对同一批responses作端到端重放。相对原生vLLM rollout/Megatron trainer，四组短长step-time比为1.036、1.000、1.023、0.985。时间接近原生时，资源代价仍可能显著：TP通信量为2.00–2.30倍，一组长step的trainer峰值显存为1.21–1.34倍，CP单算子峰值最高4.34倍。这些是不同测量范围，不能把单算子峰值当完整训练峰值，也不能仅用step均时判断部署容量。

更关键的增量是逐位一致与准确度可以分离。§7.6把Qwen3-30B-A3B的attention anchor改成一个norm-based Cauchy–Schwarz上界；该上界过宽，数值在共同固定尺度上大量被舍掉。这个消融仍通过受测模型的每项bitwise test，却有62.55%的attention行被舍入成零。它是故意更换anchor的消融，不是正式local-anchor方案的归零率。这个消融直接把“布局间相同”和“接近数值参照”分开，一个不能替代另一个。

保证范围也要随计算阶段区分。作者保证forward token log-prob；attention backward仍用FA3，梯度会随CP布局变化，不能扩成整个optimizer轨迹恒同。硬件限于同指令输出相同bits的GPU，定点布局依模型context和value范围设置，新非结合算子需要对应kernel。研究价值在补具体布局变换，启发价值在用真实消融分开一致与准确；整体作者实验仍未经本库GPU复现。

## Logical-plan-and-cross-vendor-forward

**2026-12-09 AI 候选增量。** [Wang 等的 SamePath v1](../sources/paper-samepath.md)把问题推进到未修改 BF16 checkpoint 的前向推理：批组成、缓存、分块、张量并行和投机执行变化时，怎样保留同一次逻辑生成？它增加数值计划和随机选择的约定，不替代 CertiSum 的训练轨迹或 Unimatch 的布局证据。

其比较对象先按 tier 固定。对同一 tier 内的 checkpoint、prompt、采样参数和 seed，目标是生成 token ID 与每项 FP32 log-prob 的全部 32 位相同。Family 使用原生 BF16 路径，覆盖受测 Hopper/Blackwell；Cross 更换线性层乘积与定序计算，跨受测 NVIDIA 代际；XV 再用软件特殊函数和固定点归约处理 NVIDIA/AMD 的差异。三个 tier 有不同算术计划，不承诺彼此 bits 相同。“checkpoint 未修改”也不表示执行算法复制了原生 BF16。

数值计划为每个逻辑输出规定算子、求和次序和舍入点，索引依绝对 token 位置，而非当前 batch 或设备切片。注意力按绝对 512-key 块、内部 64-key tile 及从左到右的合并顺序执行；GDN 采用绝对 64-token 块，末块补零并只在块边界保存状态。张量并行的求和维度固定为四个逻辑 cell，各 cell 先按同一规则舍入，再以固定 FP32 括号合并。受支持 TP 为 1/2/4；改变为更多设备需要新的网格与计划，不能只改部署参数。

Cross/XV 的 bal8 说明确定性与数值目标如何分开。每个 128 宽点积块中，激活行与权重列各取二幂尺度，截断后拆成三个有符号 base-256 的 int8 数位。九个数位乘积中省去最低位乘最低位，余八组在范围内用精确整数积和合并，再统一转 FP32、缩放并按块顺序累加。很小输入的截断和省略项都会改变结果，所以这是明确定义的 BF16 乘积近似；整数内核的逐位一致并没有消除近似误差。

定序算子仍不足以让同 seed 的投机生成与普通生成相同。普通 rejection sampling 保持目标分布，却可能随草稿概率和随机数消费顺序改变具体样本。SamePath 把目标 token 写成 $D(\ell,s,t)$ ： $\ell$ 为该位置 logits， $s$ 为请求 seed， $t$ 为绝对生成位置。每个候选 token 的 Gumbel 扰动由 seed、位置和候选索引散列得到；随机性不依赖它在 batch 中的行号或之前消费了多少随机数。报告的 log-prob 则由统一的、top-k/top-p 过滤之前的 log-softmax 计算。

草稿只影响一次验证能向前推进几步。目标逐行计算自己的 $D$ ，若草稿与目标相同就继续，首次不同便提交目标 token、丢弃后续草稿行；KV/GDN 状态只推进实际接受长度，全匹配后再提交 bonus token。AI 说明例：某位置的 $D$ 选 A，草稿为 A 时接受并继续，草稿为 B 时也提交 A；两条路径的该位置输出相同，耗时可以不同。这依赖相同已承诺前缀在不同执行方式下产生同一 logits 行，称为 row invariance；检验随机数索引不能代替这个前提。

作者在 SGLang 0.5.21 分支、四个 BF16 Qwen checkpoint、八种 GPU 的不同覆盖子集上报告 Family 416/416、Cross 1128/1128、XV 12337/12337 次 response comparison 成功，总计 13881 次。它包含重复与不同覆盖池，并非八 GPU×四模型×全部功能的完整笛卡尔验证；长 prompt 的 chunked prefill 未作端到端测试。每个 kernel、module 与端到端输出还须与相应 tier 的 reference archive 比较，有限 checkgate 不构成任意新硬件、编译器或输入的证明。

确定性有可测成本，也须单独检查保真。在并发 64、每请求 512 个新 token、相对同 GPU 默认 SGLang 且双方不启用投机的 output token/s 比较中，XV 在 B200 上的 Qwen3-8B 为默认的 36%，Qwen3.5-4B 为 55%。同 H100、64 条各 1024 token 的固定序列 teacher-forced 比较中，相对 HuggingFace FP32 参考，Qwen3.5-4B 的 XV 平均绝对 log-prob 误差比 default 高 2.8%（95% 区间 +1.1% 至 +4.6%）。前者说明执行成本，后者直接说明逐位重放与接近参照不是同一目标；未检出某任务分数差也不自动证明质量等价。

研究价值高，补上数值、随机性和投机提交的共同逻辑身份；启发价值高，允许物理计划变化的前提是先固定什么不可变化。整体实测可靠性中：论文指定范围可核，当前固定仓库只有说明和图片，完整核与 checkgate 尚未发布，未独立读原 archive、日志或运行 GPU。后续应先取得数值计划、reference archive 与实际实现，再核新编译器及跨设备保证。

## Links

[数值误差与稳定性](numerical-conditioning-and-stability.md)先定义问题误差；本页保证指定机器计算对象一致，不保证它接近未量化目标或训练质量更高。[优化与数值地图](../maps/optimization-and-numerics.md)把它放在条件数、机器误差之后。

与[固定舍入边界的执行](kv-cache-mechanism.md#rounding-and-execution)互补：固定次序是一种实现约束，固定求和项并精确合并则允许某些归约树变化。不能从训练内核的契约直接推出 KV 会话恢复或任意推理引擎也逐位一致。
