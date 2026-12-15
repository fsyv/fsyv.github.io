# 知识研究待审 · 2026-12-01 起

本批次基于核对过的最新origin/main提交 c1c022a2a5426829f43e093c2efb9208a754ecbd。[上一批PR #33](https://github.com/fsyv/fsyv.github.io/pull/33)于2026-11-30T12:05:11Z合并，原44项及历史决定完整保留在[上一批固定清单](https://github.com/fsyv/fsyv.github.io/blob/67618de2bd59f08cc2e92a1b3da48fd7de1f4fa2/research/review.md)。本页只维护新批次候选，不自动更改旧知识认可字段或推断额外采纳范围。

| 日期 / 发现 | 具体提议与依据 | 知识位置及接受范围 | 决定 |
| --- | --- | --- | --- |
| 2026-12-01/A1 | 近端点下界的全单位圆正性首次独立整数/有理复算，零频因子、主子式与Bernstein区间树分层 | [下界证书](../content/notes/two-block-admm-multiplier-step.md#independent-lower-certificate)及固定数据。建议采纳限定代数复核与解析桥梁的范围；core四段、完整初始化形式化与精确端点仍待验。 | 待审 |
| 2026-12-01/B1 | Unimatch消除部分求和或在共同项上整数合并，anchor消融显示bitwise相同仍可失真 | [输出分区与forward保证](../content/notes/certified-summation-and-layout-invariance.md#output-partitions-and-forward-guarantees)及原文。建议采纳机制与一致/准确分验；不扩成backward、完整optimizer轨迹或任意硬件保证。 | 待审 |
| 2026-12-01/B2 | 相同输入输出边际的配对仍会改变累计驻留，同GPU跨模型服务预测只给平均量误差 | [联合请求长度](../content/notes/joint-request-lengths-and-serving-prediction.md)及ServeCast原表。建议采纳AI token步数例与条件化作者对照；不扩成峰值、跨GPU或保守SLO。 | 待审 |
| 2026-12-01/C1 | 固定亲本—后代映射后，选择重加权与传递改变可抵消；恒等式不自带生成与因果机制 | [选择与传递](../content/notes/selection-covariance-and-transmission.md)、Price两原文及新地图。建议采纳限定分解和AI精确例；真实谱系、有性贡献与群内群间机制仍待验。 | 待审 |
| 2026-12-02/B1 | 近似 KV 可伴随生成工作增加，某场景 TTFT 提前而完整完成更晚 | [近似 KV 与工作量](../content/notes/approximate-kv-and-generated-work.md)及原文同栈对照。采纳分项计量与限定测量解释；不扩成 PIC 普遍失败或修复配置普遍服务保证。 | 待审 |
| 2026-12-02/A1 | 边际 score 校准消掉静态缺口，隐藏初态仍可留下动态误差；原程序选最少试验次数而非最短时长 | [隐藏 score 与检测成本](../content/notes/telemetry-response-and-control-sufficiency.md#hidden-score-and-testing-cost)及固定功效投影程序。采纳原条件恒等式与模型投影范围；真实阶跃、估计噪声及严格误差未验。 | 待审 |
| 2026-12-02/B2 | 固定有限评分表可共享 parent 和冻结预测减少读取，路径级错误不等于新任务泛化 | [有限表与顺序判决](../content/notes/finite-score-tables-and-sequential-verdicts.md)、BranchCert 主文及费用口径。采纳保证对象与合同条件；未独立复证全部附录、评分恒同或墙钟收益。 | 待审 |
| 2026-12-02/C1 | 同供者接受与第三方排斥支持特异耐受，删除/抑制及反向攻击仍需不同证据 | [免疫耐受解释](../content/notes/immune-tolerance-and-specificity.md)、新地图及 1960 年两讲演。采纳限定历史对照解释；原逐只数据和现代机制另审。 | 待审 |
| 2026-12-03/B1 | 页粒度热度碎片限制净回收，zswap仍计RAM；稳态循环恢复不替代整段回收成本 | [净回收解释](../content/notes/hotness-fragmentation-and-net-reclaim.md)及作者36次受控运行。采纳布局/核算机制与限定测量；固定热集和预先给定聚集布局、未计在线识别/搬移成本的条件不扩成动态堆收益。 | 待审 |
| 2026-12-03/A1 | 酵母固定点、持续盐冲击与平行种群波动分别测量；相关时标不是预警提前量 | [受控酵母与采样](../content/notes/ecological-resilience-and-early-warning.md#controlled-yeast-and-sampling)及2012原刊。采纳原研究报告和采样解释；S5/原数据、误报/提前量与野外外推未验。 | 待审 |
| 2026-12-03/C1 | 多数行为无节律筛选株仍有RNA振荡，局部PER干预把组织反馈与运动输出分开 | [分子时钟与行为输出](../content/notes/circadian-clock-and-behavioral-output.md)、新地图及Rosbash讲演。采纳限定证据分层；原实验条件/轨迹、定量周期与临床不扩张。 | 待审 |
| 2026-12-03/B2 | 恢复保留物理祖先共享后，驻留/传输可按身份去重；工具争用仍影响任务完成 | [共享与放置](../content/notes/lineage-sharing-and-sandbox-placement.md)及ForkTide指定原文。采纳计量机制与字节对照；P95差区间跨零，未把应用边界恢复扩成通用检查点保证。 | 待审 |
| 2026-12-04/A1 | 固定AF3代码显示圆整改变赢家、近并列集合改变输出与分母；3%残余单值冲突不等于97%唯一一致 | [近并列与输出约定](../content/notes/numerical-conditioning-and-stability.md#near-ties-and-output-contracts)及固定作者表。采纳机制与AI精确例；原逐sample/manifest403，未统计或GPU复现，不升级作者测量。 | 待审 |
| 2026-12-04/B1 | 共同投机步骤与请求接受数不同，预算参照含drafter catch-up；主cap不bind与profile条件限制归因 | [公共步骤与预算](../content/notes/speculation-externality-and-request-budgets.md)及Cadence指定原文。采纳成本承担/参照解释与限定对照；不扩成普通AR25%上限或完整request硬SLO。 | 待审 |
| 2026-12-04/C1 | 可逆宿主还需两极/电解质相容；理论活性组分与完整电芯能量密度比非往返效率 | [嵌入与电芯能量](../content/notes/intercalation-voltage-and-cell-energy.md)、新地图及两讲演图/表脚注。采纳历史机制和计量边界；现代安全、寿命及组成损失份额另验。 | 待审 |
| 2026-12-04/B2 | 按写提交/整页归还/未来KV预约分开；已饱和CPU下更早首token不带来吞吐提高且stream更慢 | [CPU KV准入](../content/notes/cpu-kv-commit-return-and-admission.md)及原文/官方artifact指定实现。采纳物理机制和匹配stock对照；布局、全proxy、经验margin及早一步归还条件不扩成绝对OOM/跨调度输出保证。 | 待审 |
| 2026-12-07/A1 | 固定LMCache集成保活参数并等待完成，却未把完成字节数接入取回判定 | [结果验收修订](../content/notes/kv-cache-optimization.md#application-result-validation)与固定作者/上游代码。采纳限定接口解释；设备负结果、实际坏KV、当前重构全服务和论文精确二进制未验。 | 待审 |
| 2026-12-07/B1 | 删除调用依赖可使慢配置进入虚假并列，最差成员损失与随机选择后果不同 | [基准与部署选择](../content/notes/benchmark-fidelity-and-deployment-choice.md)及作者确认阶段结果。采纳指标/机制与限定对照；H1平均命题失败，零超额非零绝对损失，原数据/冻结时刻未独立核。 | 待审 |
| 2026-12-07/C1 | 受体对配体多对多响应且随浓度招募；同身份汇聚和受体替换分别支持线路组织与参与指导 | [嗅觉组合与投射](../content/notes/olfactory-combinations-and-projection.md)、两旧讲演与新地图。采纳受体—嗅球限定解释；不扩成受体独自定靶、知觉容量或现代所有例外。 | 待审 |
| 2026-12-07/B2 | 已接受未交ID的创建，本地取消后仍有远端清理责任与资源保留时间 | [取消与回收](../content/notes/storage-latency-and-slo.md#cancellation-and-reclamation)及固定SDK/试验。采纳事件与账本区分；manual为右删失，600.55非硬界，容量时长非能耗，修复与跨后端另验。 | 待审 |
| 2026-12-08/A1 | 有符号历史能量须配状态下界；core四段[1.5,1.885]的224有理LDL枢轴独立通过 | [core候选修订](../content/notes/two-block-admm-multiplier-step.md#independent-core-certificate)及固定数据。采纳限定代数执行与范围修正；小于1.5先行定理、完整解析桥梁及精确端点仍开放。 | 待审 |
| 2026-12-08/B1 | 前缀身份保真只保固定执行；并发准入/拒绝改变命中分母，总量接近仍有逐请求差异 | [身份与回放调度](../content/notes/kv-trace-identity-and-replay-schedule.md)及原文。采纳合同、反例和分母解释；未复现strict build、并发矩阵或引擎joins，残差原因未识别。 | 待审 |
| 2026-12-08/C1 | 早标记不足闭合光合循环；饱和后两种互补干预给相反活性池响应 | [光合碳池解释](../content/notes/photosynthetic-carbon-pools-and-perturbations.md)及Calvin讲演。采纳限定历史证据与测量分层；未原计数/重复/完整原子账本，不作唯一微观机制结论。 | 待审 |
| 2026-12-08/B2 | 特定储能LP的精确时间聚合等价于存在块内两类恒定最优对偶价值 | [时间聚合解释](../content/notes/storage-time-aggregation-and-dual-values.md)、原证明及AI精确例。采纳模型内保最优值条件；不扩成任意调度可展开、先验免费算法或不同末态/整数模型保证。 | 待审 |
| 2026-12-09/A1 | 打开实际补充成员并近似复核284商；平均通道0.5与自由反演比例、权重尺度分开 | [配对数据与条件拟合](../content/notes/bragg-diffraction-and-structural-inference.md#paired-data-and-weighted-fit)。采纳限定计算与通道解释；未重建筛除链、联合协方差或独立结构真实性。 | 待审 |
| 2026-12-09/B1 | SamePath同tier数值计划、按位置随机选择及投机提交共同保逻辑生成；bal8仍为近似 | [数值计划与跨厂商前向](../content/notes/certified-summation-and-layout-invariance.md#logical-plan-and-cross-vendor-forward)。采纳契约及范围；无源码/archive/GPU独验，不跨tier或推广完整训练。 | 待审 |
| 2026-12-09/C1 | 最小SNARE融合与ATP依赖回收分层；275组合与9阳性分母不同 | [膜融合与回收](../content/notes/snare-fusion-and-recycling.md)、Rothman旧讲演与新地图。采纳限定历史机制；原脂质/内容物/泄漏方法与细胞内完整定位仍开放。 | 待审 |
| 2026-12-10/A1 | 2015双驱动实验把每日恢复斜率与绝对固定点距离分开，限定日映射计算显示绝对/比例容限排序可反转 | [驱动与扰动单位](../content/notes/ecological-resilience-and-early-warning.md#driver-paths-and-disturbance-units)及指定主文/SI。采纳限定方法、实验比较和AI模型计算；不把联合模型当实测、绝对余量当一般灭绝风险，原数据仍缺。 | 待审 |
| 2026-12-10/B1 | TraceAssist把整轨迹测量、量级门槛、症状判决与完整解释分层；冻结表复算137/11/24/332对134/14/113/243 | [轨迹证据与判决](../content/notes/trace-evidence-and-diagnostic-verdicts.md)及原文/冻结表。采纳机制、同分母比较与限定计数；开发集/提示模型差异非单因素消融，未原trace、模型或工业复现。 | 待审 |
| 2026-12-10/C1 | 下降时钟的单站阈值行动与频道可行性分开，超时冻结保可行仍依赖原规则可行历史前提 | [拍卖与可行性](../content/notes/descending-clock-auctions-and-feasibility.md)、Milgrom旧讲演与已有地图。采纳限定机制/AI例及边界比较；完整定理、多站所有权、原求解器和效率效果另验，不扩成最低支付。 | 待审 |
| 2026-12-11/A1 | 原R2逐样本与R1冻结/run首次可取，独立重算11/300→2/139且9旧翻转进入多候选排除组 | [条件成功分母](../content/notes/numerical-conditioning-and-stability.md#paired-artifact-and-conditional-success)。采纳限定计数与身份链；不当原错误修复、原坐标重评分、bootstrap或模型复现，集合级目标/留出仍缺。 | 待审 |
| 2026-12-11/B1 | SCW模型全称安全仍依执行域，原子化持久化漏分写中间态；作者已证与本轮局部工件核查分开 | [执行覆盖与安全](../content/notes/scw-execution-coverage-and-safety.md)。采纳机制/作者案例与对象边界；未Lean编译或全部定理映射，不由kvraft待证文件推出全库无证，也不拼成整体etcd安全/活性。 | 待审 |
| 2026-12-11/C1 | 古核基因组共享偏斜与母系谱系分开，D非祖源份额，2010古祖先结构替代保留 | [古DNA与历史](../content/notes/ancient-dna-sharing-and-admixture-inference.md)、Green2010及既有遗传地图。采纳限定历史推理/AI分母例；Sanger合并值据718正文引S51，S51未读、Table4个体校正另说，不作现代综述或唯一混合事件。 | 待审 |
| 2026-12-11/B2 | 迁出KV字节须解除跨层块绑定才可回收；热缓存更大可减少miss却降低并发 | [跨阶段池化](../content/notes/kv-cache-optimization.md#cross-phase-pooling-and-layer-reclaim)及UnifiedKV指定正文。采纳机制和同设置消融；同NVLink/闭环/栈/SLO边界保留，未原代码/log/GPU，不以摘要最大比值作全局排名。 | 待审 |
| 2026-12-14/A1 | 三节点 AAB 空记忆的 80 暂态链首次精确求终局，77.725% 与重复时 80% 分开 | [三种概率与有限吸收](../content/notes/repetition-memory-and-plurality-consensus.md#finite-absorption-and-three-probabilities)。采纳限定模型的构造/有理结果与状态解释；不外推一般规模、拓扑或账本安全。 | 待审 |
| 2026-12-14/B2 | 同题重复只压低题内噪声；可预测深度、每深度条件均值及非负因子支撑顺序停止 | [任务聚类与可预测深度](../content/notes/adaptive-validation-and-holdout-reuse.md#task-clusters-and-predictable-depth)。采纳模型/条件与效率分层；Table1保留shortfall方向、冻结回放及假设计费，不作新任务/部署收益保证。 | 待审 |
| 2026-12-14/C1 | 光泵与空间光移闭合降温耗散循环，跨过多普勒模型下限仍受方案反冲尺度制约 | [激光冷却机制](../content/notes/laser-cooling-friction-and-optical-pumping.md)、1998讲演及既有统计物理分支。采纳限定机制与AI平方动量例；未原测温/完整量子理论，不作普适下限或钟准确度保证。 | 待审 |
| 2026-12-14/B1 | 扩容权重改变未来容量；同请求净联合TTFT/TPOT目标可提高总达标但允许部分TPOT受损 | [扩容与联合服务](../content/notes/storage-latency-and-slo.md#scale-out-bandwidth-and-joint-success)。采纳机制与限速测试对照；不同最强基线分开，未代码/log/GPU，不作逐请求或大型宽带部署保证。 | 待审 |
| 2026-12-15/A1 | 小步长先行定理经单位约束算子与首步重启接通；KKT存在不保证原子步取得最小值 | [原子步与小步长桥梁](../content/notes/two-block-admm-multiplier-step.md#attainment-and-small-step-bridge)。采纳限定条件映射与Chen等原反例解释，不扩大core独验区间；完整C.1、形式化与精确端点仍开放。 | 待审 |
| 2026-12-15/B2 | 嵌套位平面可直接归还整块；固定INT8参照须经验证才向用户提交token | [动态位宽与对外提交](../content/notes/kv-cache-optimization.md#dynamic-precision-and-output-commit)。采纳物理回收和参照机制；单卡/完整方案与DV另测分开，保留池外1GiB与质量负例，未代码/log/GPU独验。 | 待审 |
| 2026-12-15/C1 | 网格模块的周期与相位可组合，发育先后限制成熟网格作为位置场唯一前提 | [网格模块与重映射](../content/notes/grid-modules-and-spatial-remapping.md)及既有感觉编码地图。采纳限定历史观察/模型分层；模块相对对齐到位置细胞切换仍按假说，组合数非实测容量。 | 待审 |
| 2026-12-15/B1 | 必要对象互补、恢复点替代使缓存价值依当前集合变化；最便宜不必最长 | [恢复集合的条件价值](../content/notes/kv-cache-optimization.md#conditional-value-of-recovery-sets)。采纳依赖闭包与重定价机制；单层资源增强竞争分析与多rank实测分开，prefill吞吐不作完整生成或质量保证。 | 待审 |

## 每日简报源文件

- [2026-12-15](digests/2026-12-15.md)

- [2026-12-14](digests/2026-12-14.md)

- [2026-12-11](digests/2026-12-11.md)
- [2026-12-10](digests/2026-12-10.md)
- [2026-12-09](digests/2026-12-09.md)
- [2026-12-08](digests/2026-12-08.md)
- [2026-12-07](digests/2026-12-07.md)
- [2026-12-04](digests/2026-12-04.md)
- [2026-12-03](digests/2026-12-03.md)
- [2026-12-02](digests/2026-12-02.md)
- [2026-12-01](digests/2026-12-01.md)

## 审核范围

本批次十一个研究日共四十二项候选，可按日期/编号及文件小节接受、拒绝或暂缓。12-01至12-14原三十八项逐行保留，决定和endorsement未因本轮变化。12-15/A1补小步长原证桥梁与原子步取得边界，B2补动态降位与验证后外发，C1新增空间导航编码分支，B1补依赖恢复集合的条件价值。四项不替代旧TDC实现审计、设备或原实验缺口，继续研究独立于接受知识。

## 验证

各日实际检查在对应晨报所链的运行回执保留，旧通过不覆盖当前SHA。最新独立审核、同SHA构建和发布由[12-15回执](state/runs/2026-12-15.md)据实记录，不预填成功。发布程序拟组合最新晨报全文、本清单及十份往期全文，发布后另核实际正文、公式、表格与固定文件链接。
