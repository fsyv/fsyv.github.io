# 选题轮换与问题回访

历史候选只用于去重/轮换，未合并不是已接受知识。来源规范标识及分支完整SHA见[sources.md](sources.md)；[最新简报](../digests/2026-12-01.md)记录发现，审核、构建和 PR 的精确结果由[当日回执](runs/2026-12-01.md)记录。模拟反馈与沉默均不推导偏好。

## 截至2026-10-16的历史覆盖

| 日期（上海） | A：问题 id / 进展 / 回访 | B：方向与窗口 | C：独立领域与真实范围 | 归属与下一步 |
| --- | --- | --- | --- | --- |
| 2026-10-12（local-only模拟） | 3db2de50-733a-4b18-9543-6711badb6597；方法证据候选，未接受/未解决；10-19复评 | 知识工具/迁移，历史10-05—12窗口，原记录东京时区不改写为今日实测 | 信息论：任务相关压缩，旧资料 | P12 research/2026-10-12；模拟意见不是真实偏好，无PR |
| 2026-10-13（正式候选，停审核前） | 5abc4104-b7c4-55b2-ab6b-ea699f3cb4a0；策略改进理论候选，部署/状态未验；10-20回访 | KV分层/淘汰，10-06T07:35+08—13T07:35+08；索引受阻 | 因果推断：干预与调整，旧资料指定部分 | P13 research/2026-10-13；未有审核/发布成功证据 |
| 2026-10-14（formal，监测partial） | 3e05ac47-c0c2-4a68-9910-421b37b77760/d6b61153-b16b-4d3b-a691-56a783c6da11；两旧来源增读，open；10-19回访 | 存储/推理/网络/优化/工具，10-07T07:36+08—14T07:36+08；可见至12日/API零不证明完整 | 数值分析：条件数/算法稳定性，两旧短文/两指定深读 | P14 research/2026-10-14；PR #21已于2026-10-16合并；旧回执仍只属旧SHA |
| 2026-10-15（formal，研究partial） | a5c9c122-ac45-42dd-b6e9-81657d62caac；共同输入/对象绑定/跨view继承候选，评分操纵未解，open；10-19回访 | 服务/推理/网络/优化/工具，10-08T07:36+08—15T07:36+08，可见至14日，未穷尽 | 生态学首次覆盖：持续性、有限扰动与临界减速，2旧资料指定深读 | P15来源research/2026-10-15；原PR #22候选已整合到当前批次，仍待用户审核；10候选/6深读 |
| 2026-10-16（formal，整体partial） | b56b26de-8ff6-41c2-acd3-f0eaf728d02e；限定LRU判定/同频率反例/对照规程已候选整合，真实负载未验，open；10-19复评 | 放置/推理质量与服务目标，10-09T07:30+08—16T07:30+08，核查至07:36:46；可见至15日，分页/版本/期刊会议未穷尽 | **经济机制设计首次覆盖**：Sol初筛2旧候选，Astra指定深读Myerson1份；背景403未读；离散模型/保密时序/弱贝叶斯均衡，系统映射未验 | A1/B1/B2/C1四项，10候选/5指定部分深读；另5既有预印本版本与3工具入口；研究交接/候选整合完成，独立审核与同SHA构建/PR由主控继续 |

40/35/25 是投入参考，未精确采集角色研究时长或推理用量，不称实测达成比例。C连续五次为信息论、因果推断、数值分析、生态学、经济机制设计，连续三次没有重复，最近四次包含首次覆盖的新领域；未因反馈减为零，不自行改长期权重。

## 重要问题进展与遗漏

| 问题 id / 入口 | 今日进展或未选原因 | 下次复评（上海） |
| --- | --- | --- |
| b56b26de-8ff6-41c2-acd3-f0eaf728d02e；[基础模型验证](../../content/questions/foundations-validation.md) | A给出精确LRU/重用距离与11请求教学反例；B补放置计时/质量时延联合指标。没有真实轨迹或同实现复现，open | 2026-10-19 |
| a5c9c122-ac45-42dd-b6e9-81657d62caac；[评价与保证](../../content/questions/evidence-to-guarantees.md) | C新增效用/信息时序/逐类型偏离的建模入口；未核评分收益/惩罚，未接受昨日协议候选，open | 2026-10-19 |
| 3e05ac47-c0c2-4a68-9910-421b37b77760；[迁移评估](../../content/questions/storage-migration-evaluation.md) | 本轮转时序/缓存；P14已合并的记录，追赶/切换/重试/Algo2计费仍缺实现证据 | 2026-10-19 |
| d6b61153-b16b-4d3b-a691-56a783c6da11；[存储来源](../../content/questions/storage-source-evidence.md) | 预算未继续补旧放置/迁移来源；新增微基准不能替代既有存储证据 | 2026-10-19 |
| 3db2de50-733a-4b18-9543-6711badb6597；[笔记拆分](../../content/questions/evaluate-note-splitting.md) | 缺真实公开样本与对照，不重复同一方法文献，不采模拟反馈 | 2026-10-19 |
| 5abc4104-b7c4-55b2-ab6b-ea699f3cb4a0；[贪心价值](../../content/questions/greedy-value-improvement.md) | P13理论候选未接受；状态充分性/估计误差/部署仍缺证据，本轮未深读 | 2026-10-20 |
| 82ea0c0a-8b0e-458d-be1e-b8f53093570a；[协同缓存](../../content/questions/web3-caching-evaluation.md) | LRU反例只提供前置对照，不代替协同路由/通信/更新成本实验 | 2026-10-19 |
| b08fa18d-8644-4bbe-9d56-5a695c7829cc；[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 本轮未覆盖跨系统基准、控制实体与能耗，局部缓存证据不关闭总问题 | 2026-10-19 |

## 覆盖缺口与后续方向

优先补2026-10-16T07:30+08之后的公告、未穷尽分页/版本替换及期刊会议。B六新候选均早于昨日终点，属于补遗漏；没有把零命中或新页面时间当无成果或首发证据。Native v2与Obsidian阶段日期更正见来源账本，不重复推荐。

10-19复评重要开放问题，贪心按10-20；21天未触及规则的待复评日分别为信息论11-02、因果11-03、数值11-04、生态11-05、机制设计11-06。下轮C可考虑科学史或统计物理，但由可读证据决定，不永久改变比例。

主控07:30:51+08起复核#21/#22普通评论/review/行级评论各均0，无真实明确反馈；未把沉默解释为支持或拒绝。历史模拟/未审核/未合并状态及完整分支SHA均保留在来源账本。

## 2026-10-19 复评与新批次

本轮 A 继续存储迁移问题，B 监测 10-12T07:30+08—10-19T07:30+08、核至07:35:33，C 首次进入统计物理自身问题。11候选/5指定正文深读/4发现（A1/B1/B2/C1）；计划选择性监测完成，未声称穷尽。投入40/35/25未精确实测。此前15/16日七项已由PR #25合入本轮基线，不再当待审；合并未更改判断归属。

| 通道 | 实际增量与边界 | 后续 |
| --- | --- | --- |
| A | Squall指定正文补按需拉取、确认、路由和恢复；旧计费/多源全文限定补查仍无新正文，问题open | 两个存储问题10-26复评 |
| B | 远程KV加载/重算联合条件，字节容量下请求与字节命中可反向排序；两入选均补窗口遗漏，不称上次终点后新发 | 真实轨迹、跨长度和实现验证仍缺；选择性索引最新公告16日，不将未确认写成无成果 |
| C | **统计物理首次覆盖**：2旧候选、2指定部分深读，形成1项完整解释；非平衡功等式、有限样本稀有事件与严格限定的KL特例 | 不映射缓存/训练成本为耗散；低功尾部诊断留地图开放问题，11-09复评 |

### 本轮重要问题复评

以下为当前下一次回访安排；上方历史日期和当时范围保留。

| 问题 / id | 进展、未选原因及具体障碍 | 下一次（上海） |
| --- | --- | --- |
| [迁移评估](../../content/questions/storage-migration-evaluation.md) / 3e05ac47-c0c2-4a68-9910-421b37b77760 | A取得具体协议正文；计费实现与作者说明仍未取得，跨DC逐请求测量未执行，open | 2026-10-26 |
| [存储来源](../../content/questions/storage-source-evidence.md) / d6b61153-b16b-4d3b-a691-56a783c6da11 | 新Squall不能替代旧多源论文；本轮补查仍无全文，旧单位/计费仍无实现证据，不重复推介 | 2026-10-26 |
| [基础验证](../../content/questions/foundations-validation.md) / b56b26de-8ff6-41c2-acd3-f0eaf728d02e | B补负载/长度/大小与指标条件，没有真实轨迹或同实现实验；理论模型不关闭问题 | 2026-10-22 |
| [评价与保证](../../content/questions/evidence-to-guarantees.md) / a5c9c122-ac45-42dd-b6e9-81657d62caac | 本轮优先迁移；既有协议候选保留，评分效用与实现仍未代码核验，不以重复搜综述代替 | 2026-10-23 |
| [笔记拆分](../../content/questions/evaluate-note-splitting.md) / 3db2de50-733a-4b18-9543-6711badb6597 | 连续回访仍缺明确目标读者、公开样本及对照；没有新实证对象，不重复方法资料或沿用模拟反馈 | 2026-10-23 |
| [协同缓存](../../content/questions/web3-caching-evaluation.md) / 82ea0c0a-8b0e-458d-be1e-b8f53093570a | B只补基础指标；连续回访仍缺同实现轨迹、通信/更新与训练成本对照，未新增系统正文，不重复同一基础文献 | 2026-10-23 |
| [跨层评价](../../content/questions/web3-evaluation-evidence.md) / b08fa18d-8644-4bbe-9d56-5a695c7829cc | 连续回访仍缺跨层基准、控制实体和能耗证据，局部缓存论文不能补齐；本轮未重搜同类摘要 | 2026-10-26 |
| [贪心价值](../../content/questions/greedy-value-improvement.md) / 5abc4104-b7c4-55b2-ab6b-ea699f3cb4a0 | 尚未到原定20日；状态充分性/估计误差/部署仍缺，本轮不重复理论资料 | 2026-10-20 |

C最近三次为生态学、经济机制设计、统计物理，未重复；最近四次包括未覆盖领域。21天回访日期保留：信息论11-02、因果11-03、数值11-04、生态11-05、机制设计11-06，新增统计物理11-09。不把本轮选题当永久主题权重调整；真实评论及回执以主控核对为准，不由沉默推导偏好。

## 2026-10-20 复评与新批次

昨日四项已由 PR #26 合入，今日从核对的 origin/main d1a8f84 开始唯一 research/batch-2026-10-20；待审清单仅列今日四项，合并不升级判断归属。A2/B6/C1共9去重候选、A2/B2/C1共5深读；A/B指定部分、C原文12扫描全读但未追引用/复现。投入40/35/25为参考，没有精确实测比例。

| 通道 | 实际增量和边界 | 下一步 |
| --- | --- | --- |
| A | 到期回访贪心价值问题5abc4104-b7c4-55b2-ab6b-ea699f3cb4a0；旧教材/QMIX重新核验、补表示限制/附录，重建P13同一候选身份；新推导估计优势覆盖两端误差的充分门槛 | 理论候选不等于状态充分、统一误差证书或缓存收益；researching，10-27针对公开状态/奖励和评价对象复评，避免重复基础定理 |
| B | 窗口10-13T07:30+08—10-20T07:30+08，核至07:34:55；四recent首屏/DC与OC new最新19日。六候选均补15/16日遗漏；形成驻留/表示/可访问性与峰值/实现契约两项 | 未穷尽；真实恢复、质量、每副本容量、allocator与时延未复现；四摘要候选暂缓，不按摘要建永久笔记 |
| C | **分子遗传首次覆盖**：一份1958旧原文、12扫描全读，三理想模型同平均/不同分布及热处理证据；原文保留子单位分子结构边界 | 需要独立后续结构证据才能识别单多核苷酸链；不强接缓存，地图开放问题，11-10复评 |

### 当前回访安排

上方是各历史日期当时的状态；以下只更新当前下一次安排，不覆盖旧记录。

| 问题 | 今日进展或未选原因/具体障碍 | 下一次（上海） |
| --- | --- | --- |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | 完成限定证明/反例/保守门槛候选；仍缺应用状态、价值目标、统一误差和部署评价对象 | 2026-10-27 |
| [基础验证](../../content/questions/foundations-validation.md) | B明确驻留身份/计费、同kernel/形状、输出/allocator实测要求，无公开同实现实验，open | 2026-10-22 |
| [评价与保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 未到23日；评分实现、公开读者/样本、协同成本和真实轨迹等旧障碍未新增证据，优先到期贪心问题 | 2026-10-23 |
| [迁移评估](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 未到26日；计费澄清/多源全文、跨DC与跨层能耗控制实体仍缺，不重复同一摘要检索 | 2026-10-26 |

C最近三次为经济机制设计、统计物理、分子遗传，无重复；最近四次含未覆盖领域。21天回访保留：信息论11-02、因果11-03、数值11-04、生态11-05、机制设计11-06、统计物理11-09，新增分子遗传11-10。没有根据沉默或单次反馈调整长期主题权重，真实评论出处与运行结果以主控记录为准。

## 2026-10-21 复评与新批次

昨日四项由 PR #28 合入，今日以核对的 origin/main af525f779464752dfa4d08a8e895dc54cd93ef81 开始唯一 research/batch-2026-10-21；当前 review 只列今日，历史来源与判断归属保留。实际8候选A1/B6/C1、4指定正文深读A1/B2/C1、4发现；A的README/样本计算和跨角色复核另列，不重复计候选。40/35/25为投入参考，没有精确采集实际时长。

| 通道 | 实际增量与边界 | 下一步 |
| --- | --- | --- |
| A | 提前推进明日到期基础验证问题；公开固定cluster026的61,874 GET在相同计数下，文件序与单排列于三容量得到不同LRU命中，研究员/主控复算一致；非严格时间序，未保留SET/TTL/大小 | 已完成有限样本投影，未完成生产语义回放，open；10-22仅查样本选择、遗漏、实例范围和时序说明，无新证据不重复同seed |
| B | 窗口10-14T07:30+08—10-21T07:30+08，核至07:34:46，选择性recent首屏/DC与OC new等最新20日；六候选均补上次终点前遗漏。两入选为训练表示与重规划、交通驱动/传播/吸收和条件增长界 | 未穷尽。PlaneZip无GPU引擎原型/整步复现；交通真实数据未到无界阶段，阈值为近似，AI条件界不跨系统搬用；四摘要候选暂缓 |
| C | **天文学首次覆盖**：Hubble1929本文六扫描全读，NASA转录/PNAS表图辅助；共同标尺—系数抵消是AI代数，24个体/9组同批、共同Virgo运动与Table2反算距离分别处理 | 缺独立距离校准、跨方向/跨星系团观测及含距离误差/组内相关的估计；地图问题open，11-11复评 |

### 当前回访安排

上方历史日期反映当时状态；下表为当前安排，不追溯改写历史“尚未实验”的记录。

| 问题 / 入口 | 今日进展或未选原因及具体障碍 | 下次（上海） |
| --- | --- | --- |
| [基础验证](../../content/questions/foundations-validation.md) / b56b26de-8ff6-41c2-acd3-f0eaf728d02e | A已有公开GET投影；真实来源不自动保证操作/寿命/时序可回放。原论文完整采集性质不能转给短样本，当前元数据缺口明确；其他KV和端到端分支未因此解决 | 2026-10-22，仅样本范围/选择/遗漏和时序证据 |
| [评价与保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 未到23日；评分效用/代码、公开读者与样本对照、协同通信/更新成本仍缺。不以新Pangolin摘要替代已定协议证据，也不把单缓存GET实验当协同验证 | 2026-10-23 |
| [迁移评估](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 未到26日；计费实现澄清、多源全文、跨DC/跨层与能耗控制实体仍缺，本轮优先可计算缓存证据 | 2026-10-26 |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | 昨日刚补理论/误差证书边界，应用状态/统一误差和真实收益仍缺；不重复基础定理 | 2026-10-27 |
| [压缩与重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload) | 模拟定义和单向算例已明确，仍无GPU压缩引擎与同实现整步验证；不要据压缩比预测吞吐 | 2026-10-28，先核硬件/代码证据可得性 |
| [交通阈值](../../content/notes/transport-delay-propagation-and-thresholds.md#boundaries-and-open) | 近似阈值与完整α/截断更新已区分；未比较异质雨场、时变T和非零初态，也未复现 | 2026-10-28，先明确可公开数值对照范围 |

C最近三次为统计物理、分子遗传、天文学，无重复；最近四次包含新领域。21天安排保留信息论11-02、因果11-03、数值11-04、生态11-05、机制设计11-06、统计物理11-09、分子遗传11-10，新增天文学11-11。独立探索未因反馈减为零，也未依据本轮主题自行调整永久权重。

主控分别核对旧研究PR #22/#23/#25/#26/#28的普通评论/review/行级评论，未发现新增 fsyv 明确反馈；沉默不等于接受或拒绝。具体工具/角色与独立审核、同SHA构建、发布结果以[当日回执](runs/2026-10-21.md)为准，本账本不预填成功。


## 2026-10-22 复评与活动批次续写

继续唯一 research/batch-2026-10-21，basis af525f779464752dfa4d08a8e895dc54cd93ef81；PR #29 open draft，昨日四项继续待审，本日另四项，不创建日分支也不将未合并候选当正式知识。实际8去重候选A1/B6/C1（A旧研究实质回访）、4正文深读A1/B2/C1、4发现；README/官方讨论同研究、样本重解析/Git核查、工具/版本及跨角色原文复核不重复计数。40/35/25是参考，未精确实测角色投入比例。

| 通道 | 实际增量与边界 | 下一步 |
| --- | --- | --- |
| A | 到期回访基础验证问题：增读论文p192及官方2021/2023讨论，分请求采样配置/论文两个实例/公开一个实例/短sample/排序版本；百万一般说明与固定80,000行仍未闭合，不重复同seed LRU | 问题open；缺逐文件manifest、sample→full映射、导出脚本、.sort版本/同秒和操作语义，10-29仅取得新证据后再推进 |
| B | 窗口10-15T07:30+08—10-22T07:30+08，补昨日终点后遗漏，核至07:40:43；选择性recent首屏/DC与OC new，最新可见21日，6候选全部早于昨日终点。2项为固定图页压实执行、概率/校准/前缀保证 | 非穷尽；KPage GPU型号/元数据摊销/代码缺证；Budget guard32决定全零正动作，不证明有效准入/真实内生容量；4摘要候选暂缓 |
| C | **地球物理首次覆盖**：Vine/Matthews1963三页本文全视觉读；形成/记录/外移机制、磁异常正负≠极性、AI年龄—位置与单/全速例，保留非详细拟合和同向强弱替代 | 未读后续独立倒转年代及跨脊定量匹配，不声称唯一识别或完整板块理论；2026-11-12复评，先找独立年代—剖面原始证据 |

### 当前回访安排

历史日期反映当时已知；以下更新下次安排，不覆盖旧缺口或当时“未读取/未实验”记录。

| 问题 / 入口 | 今日进展、未选原因与具体障碍 | 下次（上海） |
| --- | --- | --- |
| [基础验证](../../content/questions/foundations-validation.md) / b56b26de-8ff6-41c2-acd3-f0eaf728d02e | 到期回访取得作者范围/排序说明，仍无逐文件导出关系和完整操作语义；没有新同实现KV/端到端实验，不以配置100%推无遗漏或全cluster | 2026-10-29，限定新元数据/导出证据 |
| [评价与保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 明日到期；本日优先真实样本元数据。评分效用/协议代码、公开读者与样本对照、协同通信/更新成本仍缺；预算准入不是评分操纵解答 | 2026-10-23 |
| [迁移评估](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 未到26日；计费实现、多源全文、跨DC/跨层及能耗控制实体仍缺；本轮未重搜同摘要 | 2026-10-26 |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | 未到27日；状态/统一误差/真实收益仍缺，不重复理论基础 | 2026-10-27 |
| [压缩与重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[交通阈值](../../content/notes/transport-delay-propagation-and-thresholds.md#boundaries-and-open) | 昨日候选仍未获用户确认；旧GPU硬件/整步复现及异质雨场/时变T/非零初态缺口未被新执行/DeGroot摘要补齐 | 2026-10-28 |
| [固定图物理执行](../../content/notes/attention-spatiotemporal.md#physical-execution) | 页数算例与内核口径明确；实验GPU、动态元数据、公开代码及端到端视频证据未取得 | 2026-10-29，先核证据可得性 |
| [概率准入与前缀保护](../../content/notes/timestamped-admission-and-prefix-budgets.md) | 数学分层明确；guard正动作、延迟释放、真实标签及内生多单元容量尚无验证 | 2026-10-29，先核代码与有效路径 |

C最近三次为分子遗传、天文学、地球物理，无重复；最近四次含新领域，独立探索未减为零。21天安排保留信息论11-02、因果11-03、数值11-04、生态11-05、机制设计11-06、统计物理11-09、分子遗传11-10、天文11-11，新增地球物理11-12。无新增真实评论不代表用户不喜欢旧领域，也不调整永久权重。精确评论、角色与同提交审核/构建/发布由[今日回执](runs/2026-10-22.md)记录。


## 2026-10-23 复评与活动批次续写

复用唯一research/batch-2026-10-21，basis af525f779464752dfa4d08a8e895dc54cd93ef81，PR29未合并；10-21/22八项继续候选，本日四项累加共十二项，不把未合并理解当正式知识。实际8canonical候选A1/B6/C1、4指定深读A1/B2/C1、4发现；旧源重取、版本/工具和跨角色核查另列。40/35/25是投入参考，没有精确采集角色时长或推理用量，不称实测达成。

| 通道 | 实际增量及边界 | 下一步 |
| --- | --- | --- |
| A | 到期复评评价/笔记拆分/协同缓存三问题，重点读Dwork2015，增加诚实固定族挑优反例、统一界与自适应访问区别；未审应用代码或数据暴露时序，另两问题无新实证 | 三问题保持open，10-30回访具体数据、公开读者样本、同实现成本对照；不重复同一理论资料 |
| B | 窗口10-16T07:30+08—10-23T07:30+08，核至07:40:24；四recent首屏可见22日。六新候选均补昨日终点前遗漏，形成KV恢复成本/质量与文档任务信息两项 | 不穷尽。RISK未真实无线/长上下文；格式gold任务不等于人类学习。其余四摘要暂缓，工具Catalyst变化只记版本 |
| C | **实验心理学首次覆盖**：Stroop1935指定转录及关键表图，区分任务、错误罚时、100/50项计量与非同期练习差分；作者解释未唯一识别机制 | 11-13先找区分语义/反应选择/策略的原始对照；不临床、不映射Transformer、不证明拆分效果 |

### 当前回访安排

上方历史日期保留当时状态；以下只更新当前下一次安排，不抹去旧缺口。

| 问题 / 入口 | 今日进展、未选原因与具体障碍 | 下次（上海） |
| --- | --- | --- |
| [评价与保证](../../content/questions/evidence-to-guarantees.md) / a5c9c122-ac45-42dd-b6e9-81657d62caac | 第三项推进为统计反例/条件；rPoA重取失败未新读、TDC仅版本核查，仍缺实际数据取得/轮换/暴露/重复访问与候选生成时序、代码和评分效用模型，open | 2026-10-30，先核具体时序证据 |
| [笔记拆分](../../content/questions/evaluate-note-splitting.md) / 3db2de50-733a-4b18-9543-6711badb6597 | 连续回访仍无明确目标读者、公开样本与推理遗漏对照；B文档gold任务/C心理设计关系不构成人类理解证据，不重复方法资料，open | 2026-10-30，先核样本/目标读者可得性 |
| [协同缓存](../../content/questions/web3-caching-evaluation.md) / 82ea0c0a-8b0e-458d-be1e-b8f53093570a | 仍缺同实现同轨迹扣通信/更新/训练成本对照，RISK特定推理对象不补齐协同收益；不重复缓存基础文献，open | 2026-10-30，限定可公开对照对象 |
| [迁移评估](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 未到26日；计费实现/多源全文、跨DC/跨层能耗与控制实体仍缺，本日不重搜旧摘要 | 2026-10-26 |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | 未到27日；应用状态/统一误差与真实收益未被统计挑优反例解决 | 2026-10-27 |
| [压缩与重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[交通阈值](../../content/notes/transport-delay-propagation-and-thresholds.md#boundaries-and-open) | 未到28日，GPU硬件/整步复现、异质雨场/时变T/非零初态仍缺 | 2026-10-28 |
| [基础验证](../../content/questions/foundations-validation.md)、[固定图物理执行](../../content/notes/attention-spatiotemporal.md#physical-execution)、[预算准入](../../content/notes/timestamped-admission-and-prefix-budgets.md) | 未到29日；sample导出映射、动态metadata/端到端、正动作guard/真实标签等旧缺口保留，新KV恢复不能代替 | 2026-10-29 |
| [KV选择性重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档任务信息](../../content/notes/document-cues-and-semantic-preservation.md) | predictor净摊销/长上下文/同基线恢复、人工gold/公开代码与本库公开样本未核；限定解释已形成候选 | 2026-10-30，先核代码与证据可得性 |

C最近三次为天文学、地球物理、实验心理学，未重复；最近四次包含未覆盖领域，C机会未减为零。21天回访保留信息论11-02、因果11-03、数值11-04、生态11-05、机制设计11-06、统计物理11-09、分子遗传11-10、天文11-11、地球物理11-12，新增实验心理11-13。没有用沉默、暂缓单条发现或一次反馈修改长期主题权重；真实评论、角色与最终审核/构建/发布均以[今日回执](runs/2026-10-23.md)为准。


## 2026-10-26 复评与活动批次续写

继续唯一research/batch-2026-10-21、basis af525f779464752dfa4d08a8e895dc54cd93ef81、PR29；此前十二候选与今日四项共十六项，未合并不等于正式知识。实际10canonical回访/候选A3/B6/C1、4指定部分深读A1/B2/C1；A两旧缺口访问/澄清未取得不当新正文，版本/工具和跨角色复核另列。40/35/25为投入参考，没有精确采集角色时长或推理量。

| 通道 | 实际增量与边界 | 下一步 |
| --- | --- | --- |
| A | 到期回访迁移评价/存储来源/跨层评价；Rocksteady早转归属、按需读取及源恢复依赖目标新写设计，迁移率与请求完成反向对照；恢复扩展当时ongoing | 三问题open；旧多源/计费未取得正文或澄清，跨层基准/控制实体/能耗仍缺；11-02先核具体实现与评价对象 |
| B | 10-19T07:30—26T07:30+08，核至07:36:04；四recent首屏可见23日，六22日UTC首提均补遗漏；两发现为GPU直存执行/语义与修复感知剪枝目标/能力/成本 | 非穷尽。未复现或部署，raw与POSIX不等语义、Gemma折叠例外、PPL与任务反向保留；四仅摘要暂缓 |
| C | **流体力学首次覆盖**：Reynolds1883指定正文/六页视觉，原半径尺度与现代直径Re分开，两行TableI复算、入口扰动与下游观测判据 | 不补现代普适阈值或稳定性证明，不建生态状态映射；11-16先核可控扰动/距离/时长现代原始实验 |

### 当前回访安排

以下更新当前计划，历史日期及当时缺口保留，不追溯改写旧失败为完成。

| 问题 / 入口 | 今日进展、未选原因与具体障碍 | 下次（上海） |
| --- | --- | --- |
| [迁移评价](../../content/questions/storage-migration-evaluation.md) / 3e05ac47-c0c2-4a68-9910-421b37b77760 | 取得Rocksteady设计与服务对照，仍缺版本/删除竞争、日志依赖持久化、故障注入和跨DC逐请求SLO，不以字节率或ongoing设计关闭问题 | 2026-11-02，优先公开代码/完整故障路径 |
| [存储来源](../../content/questions/storage-source-evidence.md) / d6b61153-b16b-4d3b-a691-56a783c6da11 | 多源作者页无可读pdf、另一作者页403，冷热计费检索只命中不同研究，连续回访仍无澄清；原阅读状态保留 | 2026-11-02，仅新正文/实现或作者说明 |
| [跨层评价](../../content/questions/web3-evaluation-evidence.md) / b08fa18d-8644-4bbe-9d56-5a695c7829cc | 局部迁移/直存不能补跨层基准、控制实体或能耗；本轮优先具体协议，没有可公开同口径服务对象，不重复一般综述 | 2026-11-02，先限定场景/对照对象 |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | 明日到期；应用状态/统一误差/真实收益仍缺，新剪枝greedy不满足原策略改进前提 | 2026-10-27 |
| [压缩与重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[交通阈值](../../content/notes/transport-delay-propagation-and-thresholds.md#boundaries-and-open) | 未到28日；GPU硬件/整步复现、异质雨场/时变T/非零初态仍缺，直存和管流不替代 | 2026-10-28 |
| [基础验证](../../content/questions/foundations-validation.md)、[固定图执行](../../content/notes/attention-spatiotemporal.md#physical-execution)、[预算准入](../../content/notes/timestamped-admission-and-prefix-budgets.md) | 未到29日；sample导出映射、动态metadata/端到端、正动作guard/真实标签仍缺 | 2026-10-29 |
| [评价与保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 未到30日；具体评分时序/公开读者样本/同实现端到端成本缺口未由剪枝独立评价或局部直存补齐 | 2026-10-30 |
| [KV选择性重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档任务信息](../../content/notes/document-cues-and-semantic-preservation.md) | 仍缺predictor净摊销/长上下文、人工gold/代码及公开样本，新直存不关闭 | 2026-10-30 |
| [直存执行契约](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝与修复](../../content/notes/depth-pruning-and-repair.md) | 新限定解释已候选整合，仍缺同语义/混合负载/故障和公开剪枝实现、映射折叠/匹配部署成本，不直接应用 | 2026-11-02，先核代码和可复核对象 |

C最近三次为地球物理、实验心理学、流体力学，无重复；最近四次均有首次覆盖领域，C机会未减为零。21天回访保留信息论11-02、因果11-03、数值11-04、生态11-05、机制设计11-06、统计物理11-09、分子遗传11-10、天文11-11、地球物理11-12、心理11-13，新增流体11-16。没有依沉默或一次反馈修改长期权重。真实评论、角色及独立审核/同提交构建/PR由[今日回执](runs/2026-10-26.md)记实。


## 2026-10-28 复评与活动批次续写

继续唯一research/batch-2026-10-21、basis af525f779464752dfa4d08a8e895dc54cd93ef81、PR29未合并；原十六项保留，今日五项累计二十一项候选。未发现10-27晨报成果，今日补原定27日的贪心应用回访，不虚构昨日未交付原因。12研究候选/回访（研究员A3+交通1+B6+C2），另2误取、实际canonical触达14，超过12入口上限2；6指定正文深读、5发现A1/A2/B1/B2/C1，预算偏差在来源账本与run保留，不能称全部预算满足。40/35/25仍为投入参考，未精确测量实际比例。

| 通道 | 实际增量与边界 | 下一步 |
| --- | --- | --- |
| A | TDC公开状态/差分奖励/最优性bootstrap目标，Ng势函数指定定理；AI有限和恒等式/终端反例/处罚缩放。交通精确截断总量、固定与时变交换反例，100步有理数核算 | 原贪心问题researching；状态历史、done/bootstrap、统一误差和真实收益未核。交通是教学模型，不是铁路复现；PlaneZip仅可得性回访，无新硬件原型证据 |
| B | 10-21T07:30—28T07:30+08并补10-26核查后遗漏；四recent首屏最新公告27日。WorldPager预测/stale语义与尾部/质量，Claim Smoothing结论范围与模型测量边界 | 非穷尽；五候选为上次终点后，33927补遗漏。两新预印本未复现、工具/版本另计；四仅摘要暂缓，误取另计 |
| C | **放射化学首次覆盖**：Rutherford/Soddy1902指定学术转录与Fig2–5视觉，分离/连续生成/衰减恢复、归一与二次响应；AI一阶有效模型 | 未读现代核素身份、独立残余机制或定年全文；Arnold/Libby1949只有题录、无摘要，不深读不建知识；11-18先核独立后续与校准 |

### 当前回访安排

历史日期及当时缺口保留；下表更新当前计划，不把未审核候选当正式知识。

| 问题 / 入口 | 今日进展、未选原因与具体障碍 | 下次（上海） |
| --- | --- | --- |
| [贪心价值](../../content/questions/greedy-value-improvement.md) / 5abc4104-b7c4-55b2-ab6b-ea699f3cb4a0 | 补原27日回访，已对应公开状态/reward与bootstrap；仍缺environment、history充分性、done/truncation/terminal、罚项实现与统一误差。限定检索未定位实现不等不存在，researching | 2026-11-04，只有明确环境/代码/终端证据再推进 |
| [压缩与重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload) | 题录仍v1、next steps仍将GPU copy engine/software prototype列未来工作；未重读模拟，限定检索未定位作者实现，没有新硬件/整步证据 | 2026-11-04，先核新原型/源码，不重复压缩比 |
| [交通阈值](../../content/notes/transport-delay-propagation-and-thresholds.md#clipped-balance) | 已补截断恒等式/两站点固定与时变交换；公开repo README入口已核，执行函数/气候数据/拟合参数/非零初态尚未运行，不称没有代码或已复现 | 2026-11-04，先核已有实现与数据条件，再定真实对照 |
| [基础验证](../../content/questions/foundations-validation.md)、[固定图执行](../../content/notes/attention-spatiotemporal.md#physical-execution)、[预算准入](../../content/notes/timestamped-admission-and-prefix-budgets.md) | 明日到期；sample导出映射、动态metadata/端到端、正动作guard/真实标签仍缺，世界模型dense revisit不补这些对象 | 2026-10-29 |
| [评价与保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 未到30日；具体评分时序/公开读者样本/同实现端到端成本仍缺。claim范围审计不是统计泛化证书或读者效果 | 2026-10-30 |
| [KV选择性重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档任务信息](../../content/notes/document-cues-and-semantic-preservation.md) | 原predictor净摊销/长上下文、人工gold/代码及公开样本缺口保留；RISK/SilentCue仅旧版本核查，不重推 | 2026-10-30 |
| [迁移评价](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 未到11-02；恢复完整故障路径、多源全文/计费澄清、跨层能耗与控制实体仍缺，今日不重搜一般摘要 | 2026-11-02 |
| [直存执行](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝与修复](../../content/notes/depth-pruning-and-repair.md) | uGDS题录已v2、10-23提交，纠正旧“仅v1”核查但未读v2正文；10-26固定v1阅读仍有效。剪枝仅旧版本，无新实现/部署证据 | 2026-11-02，先比较uGDS版本差异/代码与同语义对象 |
| [预测预取](../../content/notes/kv-cache-optimization.md#predictive-prefetch-and-staleness)、[综合结论范围](../../content/notes/claim-scope-and-evidence-synthesis.md) | 新限定解释已候选整合，仍缺同检索语义/真实drive/tail/长期质量、公开rubric与评分内部差异澄清，不自动部署或批准 | 2026-11-04，先核代码、可复核对象与原文修订 |

C最近三次为实验心理学、流体力学、放射化学，无重复；最近四次包括新领域，机会未降为零。21天安排保留信息论11-02、因果11-03、数值11-04、生态11-05、机制设计11-06、统计物理11-09、遗传11-10、天文11-11、地球11-12、心理11-13、流体11-16，新增放射化学11-18。未以沉默或单次反馈调整长期权重；六个近期PR讨论时间线无新增明确反馈，由主控回执记录具体查询，同SHA审核/构建/发布不在此预填。

## 2026-10-29 用户优先任务与新领域

继续唯一research/batch-2026-10-21、basis af525f779464752dfa4d08a8e895dc54cd93ef81、Draft PR29；既有21项候选加今日3项共24项，未合并或继续深入都不等于接受。fsyv评论6458746818（10-28T02:09:18Z）明确要求继续2026-10-28/A1，今日优先响应，不据一次兴趣调整长期权重。6canonical回访/候选（A2/B3/C1）、4指定正文深读（A2/B1/C1）、3发现；40/35/25是参考，未精确实测投入比例。

| 通道 | 实际推进与边界 | 后续 |
| --- | --- | --- |
| A | 用户优先任务：TDC/Ng指定重读，AI统一基奖励/势/截断bootstrap、真终止/重置及处罚最小反例；公开搜索未定位可归属作者代码，**实际实现审计未完成，partial** | 理论整合不是接受或算法缺陷判断；10-30仅核新URL/版本，无入口则11-04实现回访，不重复基础理论 |
| B | 10-22T07:30—29T07:30+08、最后显式时钟07:38:53，四recent首屏至28日；三新候选均补遗漏。EdgePace增加观测年龄、实际排空/恢复与吞吐取舍 | 未穷尽/未复现；profile非WCET，机器人输出未入控制。另两摘要暂缓，11-05先核代码与同负载 |
| C | **历史流行病学首次覆盖**，Snow1855原文指定页及83/86视觉；两公司汇总非仅同街匹配，死亡/房屋非个人风险，七周部分归类推算与第三行不符保留 | 新解释/来源/地图，11-19先读Snow1856分区人口与修订，不把因果方法旧账本当本次已接受理论 |

### 当前回访安排

| 问题 / 入口 | 本次处理、未选原因与证据障碍 | 下次（上海） |
| --- | --- | --- |
| [贪心价值](../../content/questions/greedy-value-improvement.md) / 5abc4104-b7c4-55b2-ab6b-ea699f3cb4a0 | 用户明确继续深入，完成统一推导/最小例；尚无作者实现入口，终止/重置/终端价值无法实际审计，researching | 10-30先核明确URL/版本；无新入口则2026-11-04 |
| [基础验证](../../content/questions/foundations-validation.md)、[固定图执行](../../content/notes/attention-spatiotemporal.md#physical-execution)、[预算准入](../../content/notes/timestamped-admission-and-prefix-budgets.md) | 今日到期，本地复评旧缺口；因明确用户优先任务未再外搜三对象，不能声称已核实没有新证据。sample导出关系、动态metadata/端到端、guard正动作/真实标签仍缺 | 2026-11-05，先核具体新入口或对象 |
| [评价与保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 明日到期；评分时序、公开读者样本和同实现端到端成本不由本次奖励代数或历史观察补齐 | 2026-10-30 |
| [选择性KV重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档任务信息](../../content/notes/document-cues-and-semantic-preservation.md) | predictor净摊销/长上下文、人工gold/公开代码及本库样本仍缺，未重读旧摘要 | 2026-10-30 |
| [迁移评价](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md)、[直存执行](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝修复](../../content/notes/depth-pruning-and-repair.md) | 尚未到期；完整故障路径、多源全文/计费、跨层能耗、uGDS版本差异/同语义与剪枝代码等具体缺口保留 | 2026-11-02 |
| [压缩与重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[交通阈值](../../content/notes/transport-delay-propagation-and-thresholds.md#clipped-balance)、[预测预取](../../content/notes/kv-cache-optimization.md#predictive-prefetch-and-staleness)、[综合结论范围](../../content/notes/claim-scope-and-evidence-synthesis.md) | 未到期；硬件原型/整步、代码数据/真实驱动、同语义尾部与rubric内部差异均不由EdgePace补足 | 2026-11-04 |
| [新鲜度与控制生效](../../content/notes/storage-latency-and-slo.md#freshness-and-actuation) | 指定平台取舍已候选整合，未取得代码/数值窗口/同负载复核或最坏执行证明 | 2026-11-05 |

C最近三次为流体力学、放射化学、历史流行病学，没有重复；最近四次均含新领域，C机会未减为零。21天安排保留信息论11-02、因果11-03、数值11-04、生态11-05、机制11-06、统计物理11-09、遗传11-10、天文11-11、地球11-12、心理11-13、流体11-16、放射11-18，新增历史流行病11-19。真实反馈出处和实际角色/审核/构建/发布由[今日回执](runs/2026-10-29.md)记录，未预填成功。


## 2026-10-30 用户问题解释与制度分析

继续唯一research/batch-2026-10-21，basis仍af525f779464752dfa4d08a8e895dc54cd93ef81；旧24项与今日3项累计27项候选，未合并与继续深入不等于接受。fsyv评论6485979453（10-29T02:12:23Z）询问10-29/A1推导对象/目标/证明对象，今日优先响应；10-28继续深入反馈仍有效，不从一次兴趣改长期权重。11canonical（A3/B7/C1）、6指定正文深读（A3/B2/C1）、3发现，投入40/35/25未精确实测。

| 通道 | 实际进展及边界 | 下一步 |
| --- | --- | --- |
| A | 原评分时序任务已读TDC/rPoA后，转向用户对统一式的询问；重核Ng，解释目标一致性先于学习成功、持续处罚比价、真终端与采集截断，旧证明不重建 | 用户解释请求已回应；评分时序原计划未完成、实际实现审计仍缺明确作者代码，整体partial；11-06/11-04按下表回访 |
| B | 窗口10-23T07:30—30T07:30+08、最后07:41:36.965969，选择性首屏/new至28日；IOSage新增模式/建议/等价工作端到端证据链及负例/日间漂移 | 未穷尽。RISK净bank/长上下文、SilentCue作者原实现、EdgePace同负载仍缺；同名零LLM模拟仓库不当原复现，另两摘要暂缓 |
| C | **制度分析首次覆盖**：Ostrom2010修订讲座指定页，分资源属性/产权、固定行动/交流/规则选择；36仅更高联合收益，90%仅扣罚金后约最优水平 | 未核原实验参数、分组/顺序与全部成本，不推DAO/去中心化普遍优势或共识安全；扩既有信息与激励地图，不另造平行解释 |

### 当前回访安排

历史日期及当时缺口保留；以下记录未执行部分，不以本地复读冒充外部核查。

| 问题 / 入口 | 本轮处理、遗漏原因与具体障碍 | 下次（上海） |
| --- | --- | --- |
| [贪心价值](../../content/questions/greedy-value-improvement.md) / 5abc4104-b7c4-55b2-ab6b-ea699f3cb4a0 | 优先回应统一式目的，补目标比较/处罚比价；未取得作者终止/重置/terminal价值代码，researching。解释完成不关闭应用审计 | 2026-11-04，明确代码/新版本再推进，不重复空搜 |
| [评价与保证](../../content/questions/evidence-to-guarantees.md) / a5c9c122-ac45-42dd-b6e9-81657d62caac | 到期，已读TDC VI-A/B和rPoA §3.1–3.3后因新反馈转向，评分数据取得/轮换/暴露/重复访问与候选生成时序审查未完成；不报新评分发现 | 2026-11-06，补具体时序/代码证据 |
| [笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 到期；因用户明确解释请求和深读预算未开展公开读者样本/同实现端到端对照，不能声称已外查无新证据。无目标读者/样本及通信/更新/训练成本对照，仍open | 2026-11-06，先限定可公开样本/实现对象 |
| [选择性KV重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档信息](../../content/notes/document-cues-and-semantic-preservation.md) | 到期，已核RISK指定成本段/旧版本和SilentCue S30/外链；未取得净bank/长上下文、人工gold/作者实现。同名合成模拟排除，不借其数字复现原论文 | 2026-11-06，仅新代码/可核数据再推进 |
| [新鲜度/控制](../../content/notes/storage-latency-and-slo.md#freshness-and-actuation) | 只核EdgePace版本/外链，仍v1，未读代码或同负载数值窗口；不重复旧发现 | 2026-11-05 |
| [基础验证](../../content/questions/foundations-validation.md)、[固定图执行](../../content/notes/attention-spatiotemporal.md#physical-execution)、[预算准入](../../content/notes/timestamped-admission-and-prefix-budgets.md) | 昨日延期仍保留；本轮未外搜sample导出映射、动态metadata/端到端、guard正动作/真实标签，不能称再核无新证据 | 2026-11-05 |
| [迁移评价](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md)、[直存](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝](../../content/notes/depth-pruning-and-repair.md) | 尚未到期；恢复故障路径、多源全文/计费、跨层能耗、uGDS版本/同语义、剪枝代码缺口不由IOSage代替 | 2026-11-02 |
| [压缩重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[交通](../../content/notes/transport-delay-propagation-and-thresholds.md#clipped-balance)、[预测预取](../../content/notes/kv-cache-optimization.md#predictive-prefetch-and-staleness)、[结论范围](../../content/notes/claim-scope-and-evidence-synthesis.md) | 未到期；硬件/整步、执行数据、同语义尾部、rubric差异均无本轮新增证据 | 2026-11-04 |
| [日志建议验证](../../content/notes/storage-latency-and-slo.md#patterns-and-end-to-end) | 新候选已整合；代码/原测量待发布，需核配对原数据、日间漂移和完整建议语义，不据分类分数自动执行 | 2026-11-06 |
| [公共池资源与规则](../../content/notes/common-pool-resources-and-institutional-rules.md) | 新候选已整合；综述不是本轮独立原实验核验，缺完整收益参数、分组/顺序与制裁成本范围 | 2026-11-20，先读原实验设计 |

C最近三次为放射化学、历史流行病学、制度分析，未重复；最近四次包括首次覆盖领域，机会未降为零。21天安排保留信息论11-02、因果11-03、数值11-04、生态11-05、机制设计11-06、统计物理11-09、遗传11-10、天文11-11、地球11-12、心理11-13、流体11-16、放射11-18、历史流行病11-19，新增制度分析11-20。真实反馈与角色、独立审核、同SHA构建和发布由[今日回执](runs/2026-10-30.md)记实，未预填成功。

## 2026-11-02 新批次与实现证据

PR29已合并；从实核最新origin/main a2386a2fd7196353a0b4aed64e5ba2177a40f7ac开始唯一research/batch-2026-11-02。旧日报/来源/反馈及其当时状态保留，旧候选归属不因合并自动改确认。当前批次3项待审。9canonical（A2/B6/C1）、4指定深读（A1/B2/C1），40/35/25仅投入参考，不称实测比例。

| 通道 | 本轮实际进展与边界 | 归属与下一步 |
| --- | --- | --- |
| A | 到期迁移问题：首读Rocksteady作者固定历史实现的状态、重试、版本/tombstone、持久化及停表/提交函数；未编译/故障注入/论文图复算。多源/冷热无新入口未重复空搜；跨层场景未选定，原计划这部分未完成 | A1限定机制已整合，完整故障与同语义场景仍open；不把源码TODO判全系统缺实现 |
| B | 10-26T07:30—11-02T07:30+08，last07:42:06，recent首屏至10-30；能耗新预印本补遗漏。uGDS v1/v2 HTML与README限范围复核、Repair版本复查，无新性能；另两摘要暂缓 | B1最终token/板卡能量/批量/平均时延已整合；prefill计量脚本未核，不证线上/整机收益。未穷尽也未核工具版本 |
| C | **形态发生首次覆盖**：Turing1952原篇指定部分，43页视觉与AI模态/数值复算；两细胞局部稳定而空间差异增长 | C1新完整解释/来源/地图；未核非线性稳定图样、真实生物或跨系统等价，11-23先核非线性与实验识别 |

### 当前回访安排

以下更新当前计划，历史遗漏与失败仍保留；没有把未读/未执行写成没有新证据。

| 问题 / 入口 | 本轮处理、具体障碍与未完成项 | 下次（上海） |
| --- | --- | --- |
| [迁移评价](../../content/questions/storage-migration-evaluation.md) / 3e05ac47-c0c2-4a68-9910-421b37b77760 | 到期已审Rocksteady固定函数，删除迁移态不直接执行但client重试；后台停表早于side-log提交。仍缺未搬旧键全交错、删除等待、故障注入及原日志对应 | 2026-11-09，先固定SHA执行/故障对象，不重复一般迁移率 |
| [存储来源](../../content/questions/storage-source-evidence.md) / d6b61153-b16b-4d3b-a691-56a783c6da11 | 到期补实现局部证据；多源全文/冷热计费无新入口，连续障碍下未空搜、原读取状态保留，不以RAMCloud替代两原研究 | 2026-11-09，仅新原文/实现/作者说明推进 |
| [跨层评价](../../content/questions/web3-evaluation-evidence.md) / b08fa18d-8644-4bbe-9d56-5a695c7829cc | 到期，优先迁移代码后未选完整服务场景/控制实体/能耗对照；此计划未完成。GPU板卡能量不补完整跨层能耗 | 2026-11-09，先限定可公开场景与同语义基线 |
| [直存执行](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝修复](../../content/notes/depth-pruning-and-repair.md) | 到期，uGDS两版HTML可见文字仅横幅日期不同，README raw接口/POSIX未来；未PDF/图/TeX/源码差分或同语义尾部。Repair仍v1，未定位新代码不等不存在 | 2026-11-09，仅新原证/源码与可复核部署对象 |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | 用户继续深入请求保留；今天未空搜TDC终止/重置/terminal代码，既有解释完成不关闭应用审计 | 2026-11-04，明确作者URL/新版本再推进 |
| [压缩重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[交通](../../content/notes/transport-delay-propagation-and-thresholds.md#clipped-balance)、[预测预取](../../content/notes/kv-cache-optimization.md#predictive-prefetch-and-staleness)、[结论范围](../../content/notes/claim-scope-and-evidence-synthesis.md) | 未到期，硬件原型/整步、代码数据/真实驱动、同语义尾部和rubric差异本轮未外查 | 2026-11-04，原安排保留 |
| [基础验证](../../content/questions/foundations-validation.md)、[固定图执行](../../content/notes/attention-spatiotemporal.md#physical-execution)、[预算准入](../../content/notes/timestamped-admission-and-prefix-budgets.md)、[新鲜度控制](../../content/notes/storage-latency-and-slo.md#freshness-and-actuation) | sample导出/动态metadata/端到端、正动作guard与同负载窗口仍缺，本轮未外查，不称再核无成果 | 2026-11-05，原安排保留 |
| [评价保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md)、[KV选择性重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档信息](../../content/notes/document-cues-and-semantic-preservation.md)、[日志建议](../../content/notes/storage-latency-and-slo.md#patterns-and-end-to-end) | 评分时序/读者样本/同实现成本、净bank/原作者代码/真实gold、配对原测量与日间漂移仍缺，本轮优先到期实现与新领域 | 2026-11-06，原安排保留 |
| [最终token与能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy) | 新候选已整合；作者decode表述与whole generation计量边界仍须脚本/时间戳，未执行同请求原测量 | 2026-11-09，先核prefill能量读取实现 |
| [公共池制度](../../content/notes/common-pool-resources-and-institutional-rules.md) | 未到期，原实验参数/分组/顺序与成本边界未新读 | 2026-11-20，原安排保留 |
| 信息论21天复评 | 公开正文/地图未见独立正式解释，账本只有10-12本地模拟范围，不能当已接受；本轮先新领域，不重复信息瓶颈摘要，没有外部增读 | 2026-11-09，先围绕公开问题与可读证明判增量 |

C最近三次为历史流行病学、制度分析、形态发生，无重复；最近四次含首次领域，C机会未减为零。21天其余安排保留：因果11-03、数值11-04、生态11-05、机制11-06、统计物理11-09、遗传11-10、天文11-11、地球11-12、心理11-13、流体11-16、放射11-18、历史流行病11-19、制度11-20，新增形态发生11-23。没有新增真实评论或永久主题权重调整；独立审核与同SHA构建/发布见[当天回执](runs/2026-11-02.md)，不预填通过。


## 2026-11-03 记录机制、混合状态与首次计量学

复用research/batch-2026-11-02和Draft PR30；核过的origin/main仍a2386a2fd7196353a0b4aed64e5ba2177a40f7ac，无新main提交，昨日三候选不当已接受。10canonical（A3/B6/C1）、5指定部分深读（A2/B2/C1）、4发现；40/35/25为投入参考，未实测比例。TDC实际作者实现未定位，既定审计未完成，研究partial；选择性监测范围另列，不伪装穷尽。

| 通道 | 本轮进展与条件 | 归属与下一步 |
| --- | --- | --- |
| A | 优先核TDC仍v1及限定代码入口，未定位，不重读奖励推导；转基础验证，Twemcache固定历史源码有采样后缓冲满discard，AI遗漏反例可双向改变LRU。没有2020部署/实际丢弃计数或CSV映射 | A1扩旧解释/来源/问题，未判公开样本实际遗漏，生产回放仍open |
| B | 10-27T07:30—11-03T07:30+08，last07:43:28，四recent首屏最新11-02；六新候选均10-30首提/11-02公告。HiState与Flide指定正文深读，另四仅题录摘要暂缓 | B1完整检查点/分层，B2主干分支隔离/浮点边界，均未审代码/复现，不能将两个系统写成已组合 |
| C | 计量学首次覆盖：Allan1966指定理论/关键式视觉，现代相邻差整理与AI平移例、独立/相关平均条件 | C1完整解释/来源/新地图；固定偏差不见于差分，不等于仪器准确或均值误差，11-24先核现实测量和CI |

### 当前回访安排

保留上方历史日期/失败；以下更新本轮实际触及及后续安排，未触及项不写成查过无结果。

| 问题 / 入口 | 本轮处理与具体缺口 | 下次（上海） |
| --- | --- | --- |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | 用户继续深入有效，TDC仍v1；精确题名及DRL-DC/PoCL限定搜索未定位作者实现，不等不存在，终止/重置/terminal审计仍缺 | 2026-11-04，保留原安排，仅明确代码/版本推进 |
| [基础验证](../../content/questions/foundations-validation.md) | 提前取得记录器舍弃机制；完整采集/CSV映射未补齐，不重跑旧GET表。混合状态的正文不能代替同实现测量 | 2026-11-05先部署/导出证据；HiState/Flide实现11-10 |
| 因果21天复评 | 主控仅复读公开main地图/笔记及P13历史候选，未外部增读；P13完整解释未审未合并，不复制当已接受，也不算今日新发现 | 2026-11-10围绕成功请求选择或明确公开问题再评 |
| [压缩重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[交通](../../content/notes/transport-delay-propagation-and-thresholds.md#clipped-balance)、[预测预取](../../content/notes/kv-cache-optimization.md#predictive-prefetch-and-staleness)、[结论范围](../../content/notes/claim-scope-and-evidence-synthesis.md) | 未到期，本轮未新查硬件整步/代码数据/同语义尾部/rubric；不由新混合缓存论文替代 | 2026-11-04 |
| [固定图](../../content/notes/attention-spatiotemporal.md#physical-execution)、[预算准入](../../content/notes/timestamped-admission-and-prefix-budgets.md)、[新鲜度控制](../../content/notes/storage-latency-and-slo.md#freshness-and-actuation) | 原实现/guard正动作及同负载窗口未新查，Flide仅另一种逻辑与物理布局条件 | 2026-11-05 |
| [评价保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md)、[选择性KV重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档信息](../../content/notes/document-cues-and-semantic-preservation.md)、[日志建议](../../content/notes/storage-latency-and-slo.md#patterns-and-end-to-end) | 未到期，本轮无新评分时序/读者样本/同实现成本、净bank/作者实现/配对原测量；不称再核无成果 | 2026-11-06 |
| [迁移评价](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md)、[直存](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝](../../content/notes/depth-pruning-and-repair.md)、[最终token能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy) | 昨日安排保留，今天未新执行故障路径、多源/计费/完整场景、同语义尾部、剪枝代码和prefill计量 | 2026-11-09 |
| [频率稳定度](../../content/notes/frequency-stability-and-allan-variance.md) | 新候选只有限定理论与AI算例，缺参考钟贡献、漂移/低频截止和有效自由度 | 2026-11-24，先原始测量与有限CI |

C最近三次为制度分析、形态发生、计量学，无重复；最近四次含首次领域，C机会未降为零。21天后续保留数值11-04、生态11-05、机制11-06、信息论/统计物理11-09、遗传/因果11-10、天文11-11、地球11-12、心理11-13、流体11-16、放射11-18、历史流行病11-19、制度11-20、形态发生11-23，新增计量11-24。没有按沉默或单次评论永久改权重，旧采纳/反馈范围与历史回执不改；实际审核/构建见[今日回执](runs/2026-11-03.md)。


## 2026-11-04 指标分母、会话反馈与首次晶体学

复用唯一research/batch-2026-11-02与Draft PR30；实核origin/main仍a2386a2fd7196353a0b4aed64e5ba2177a40f7ac，无新main合并。此前七候选继续待审，今日四项后累计十一项，不将未合并候选当正式接受。10canonical（A3/B6/C1）、4指定部分深读（A1/B2/C1），40/35/25仅参考未实测。TDC实际实现审计未完成，研究partial；选择性监测范围另记。

| 通道 | 本轮真实增量与边界 | 后续 |
| --- | --- | --- |
| A | TDC/PlaneZip仍v1，仅公开可得性复查无可归属作者实现；WorldPager新增§IV-F/V，分LPIPS归一保留率与画质、开发int2与封存int4 | A1评价轴候选已整合，不代替同语义尾部/实际终止审计；11-11仅新实现/原结果推进 |
| B | 10-28T07:30—11-04T07:30+08，最终约07:40，四recent首屏至11-03；六新canonical两篇11-01/四篇11-02首提，均补昨日遗漏；两指定深读形成B1会话反馈、B2可行性泵，四摘要暂缓 | 非穷尽，未工具release。B1未核完整预测硬件，B2内凸收敛不保证整数外循环，源码/公平消融11-11 |
| C | 晶体学首次覆盖，Bragg1922指定页/关键三图视觉，理想周期双中心强度与镜像例为AI | C1完整解释/来源/新地图；不把历史近似当现代理论，不推有限晶体精确峰顶/唯一反演，11-25补真实修正 |

### 当前回访安排

保留所有上方历史读取范围与失败，以下记录本轮触及和遗漏；没有外查的项目不写成“无新成果”。

| 问题 / 入口 | 本轮处理与具体缺口 | 下次（上海） |
| --- | --- | --- |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | 到期，TDC仍v1，限定公开网页/仓库未定位可归属作者入口；实际environment/state、终止/重置/terminal审计未完成，不重复奖励证明，researching | 2026-11-11，仅明确新入口或版本推进，有入口可提前 |
| [压缩重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload) | 到期仅PlaneZip版本/§VII可得性，原型仍future，未新硬件/整步；不由PDFP GPU计算替代训练压缩执行证据 | 2026-11-11，仅新原型/代码 |
| [预测预取](../../content/notes/kv-cache-optimization.md#predictive-prefetch-and-staleness) | 到期新增评价轴和归一分母，仍无代码/原结果及同语义尾部；不是新版本，不重复旧等待数值 | 2026-11-11，先新原结果/实现 |
| [交通](../../content/notes/transport-delay-propagation-and-thresholds.md#clipped-balance)、[结论范围](../../content/notes/claim-scope-and-evidence-synthesis.md) | 到期，因明确TDC回访与WorldPager评价增量，本轮未外查交通代码/数据及ClaimSmoothing rubric；评价例扩展不当原rubric已审 | 2026-11-05优先明确执行/评分入口 |
| 数值分析21天复评 | 主控只读正式数值笔记/优化地图，理论无需重复，未测固定算子高精度参考；昨日Flide候选不当验证 | 2026-11-11，先明确算子/参考误差 |
| [基础验证](../../content/questions/foundations-validation.md)、[固定图](../../content/notes/attention-spatiotemporal.md#physical-execution)、[预算准入](../../content/notes/timestamped-admission-and-prefix-budgets.md)、[新鲜度](../../content/notes/storage-latency-and-slo.md#freshness-and-actuation) | 原部署/导出、metadata摊销、guard正动作/同负载窗口未新查；新会话模型不能替代原实现 | 2026-11-05原安排 |
| [评价保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md)、[选择性重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档信息](../../content/notes/document-cues-and-semantic-preservation.md)、[日志建议](../../content/notes/storage-latency-and-slo.md#patterns-and-end-to-end) | 评分时序/读者样本/同实现净成本、净bank/作者实现/配对原测量均未新查，不改历史状态 | 2026-11-06原安排 |
| [迁移评价](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md)、[直存](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝](../../content/notes/depth-pruning-and-repair.md)、[最终token能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy) | 未新执行故障路径/旧多源计费/完整场景/同语义尾部/剪枝实现/prefill计量，新模型与GPU优化不能替代 | 2026-11-09原安排 |
| [新会话反馈](../../content/notes/session-cache-pressure-and-metastability.md)、[可行性泵](../../content/notes/feasibility-pump-and-continuous-projection.md) | 指定正文已整合，未审作者实现/原测量，模拟控制和配置组合边界保留 | 2026-11-11，先实现/配置与公平对照 |
| [混合检查点](../../content/notes/kv-cache-optimization.md#hybrid-checkpoints)、[分支隔离](../../content/notes/kv-cache-mechanism.md#hybrid-state-and-forks) | 昨日候选未受用户确认，今天未新核源码与浮点执行 | 2026-11-10原安排 |
| [晶体衍射](../../content/notes/bragg-diffraction-and-structural-inference.md) | 只有限定几何/代数与历史证据，缺真实强度修正、现代相位与唯一性原证 | 2026-11-25，先实际修正和额外信息 |

C最近三次形态发生/计量学/晶体学，不重复；最近四次含新领域，C机会未降为零。21天后续保留生态11-05、机制11-06、信息论/统计物理11-09、遗传/因果11-10、天文11-11、地球11-12、心理11-13、流体11-16、放射11-18、历史流行病11-19、制度11-20、形态发生11-23、计量11-24，新增晶体11-25。数值今日完成本地复评、实验方向11-11。未依据沉默或单次反馈永久改主题权重，真实评论出处与实际审核/构建/发布见[当日回执](runs/2026-11-04.md)，未预填通过。

## 2026-11-05 新批次、实际算子与群体谱系

PR30已于11-04合并，prepare从双重核对的origin/main850802624926eb2d839dd3d9bec34d520cdff488建立唯一research/batch-2026-11-05。旧十一项在基线与PR30固定记录中保留，合并不自动升级endorsement。今日5项候选A1/B1/A2/C1/B2进入新清单；9canonical（A2/B6/C1）、5指定部分深读（A2/B2/C1），40/35/25为投入参考未实测比例。

| 通道 | 实际增量与边界 | 下一步 |
| --- | --- | --- |
| A | 交通固定代码把传播底图/默认等边权与8点雨驱分开，补0/1000初态和有限停止；SmoothScore完整rubric补语义修订与逻辑力度 | 未运行交通输入/拟合/原图映射，未得73标注/程序或裁alpha差异；11-12按明确输入/新发布推进 |
| B | 10-29T07:30—11-05T07:30+08，last07:38:10，四recent首屏至11-04；六候选均11-03首提/v1，补遗漏，两指定正文为舍入执行与按需重放 | 未源码/复现，尚未建立任意输入bitwise或全局最优保证；省时须区分显存预算。四摘要暂缓。工具索引补Obsidian发布阶段，未升级 |
| C | **微生物群体遗传实验识别首次覆盖**：Luria–Delbrück1943指定原文与503/504/510视觉；独立培养/同培养分样、AI早晚Poisson与b1表型边界 | 扩既有遗传地图为分子复制/群体谱系两支，没有新造重复地图；11-26独立表型与异质模型 |

### 当前回访安排

历史失败与读取范围均保留；以下只更新本轮实际触及或延期项目，不把未外查写成没有新成果。

| 问题 / 入口 | 本轮处理与具体障碍 | 下次（上海） |
| --- | --- | --- |
| [交通](../../content/notes/transport-delay-propagation-and-thresholds.md#implementation-and-inputs) | 已审指定调用链；传播/雨驱图和默认权重与论文映射未闭合，额外气候输入、拟合cache/参数和原图输出未运行 | 2026-11-12，先固定输入/配置及结果对应 |
| [结论范围](../../content/notes/claim-scope-and-evidence-synthesis.md#semantic-repair-and-logical-strength) | 已读完整rubric与固定README；五档非唯一自动编辑算法，未得原标注/程序，alpha差异保留 | 2026-11-12，仅明确数据/代码或作者修订再复算 |
| [基础验证](../../content/questions/foundations-validation.md)、[固定图](../../content/notes/attention-spatiotemporal.md#physical-execution)、[预算准入](../../content/notes/timestamped-admission-and-prefix-budgets.md)、[新鲜度](../../content/notes/storage-latency-and-slo.md#freshness-and-actuation) | 今日到期的Twitter部署导出、metadata/端到端、guard正动作和EdgePace同负载，因优先A两个具体入口与深读预算未外查，原计划这部分未完成；两新B不代替原对象 | 2026-11-12，明确实现/数据对象后推进，不重复旧GET表 |
| [舍入执行](../../content/notes/kv-cache-mechanism.md#rounding-and-execution)、[按需重放](../../content/notes/tensor-liveness-and-peak-memory.md#demand-driven-replay) | 今日指定正文候选已整合，仍缺固定artifact、批次对照/线上稳定、具体硬件与实际峰位置 | 2026-11-12，优先实现与可复核条件 |
| 生态21天复评 | 主控仅复读正式生态note/map；恢复率/吸引域/噪声反例已有完整解释，未新读外部证据或测真实预警，保留独立扰动/噪声/采样/误报漏报缺口 | 2026-11-26，先独立观测或扰动数据 |
| [贪心价值](../../content/questions/greedy-value-improvement.md)、[压缩重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[预测预取](../../content/notes/kv-cache-optimization.md#predictive-prefetch-and-staleness) | 本轮未再空搜TDC入口、PlaneZip硬件或WorldPager同语义尾部；明确实现审计缺口保留，不重复奖励证明 | 2026-11-11原安排，仅新入口/版本/原测量 |
| [评价保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md)、[选择性重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档信息](../../content/notes/document-cues-and-semantic-preservation.md)、[日志建议](../../content/notes/storage-latency-and-slo.md#patterns-and-end-to-end) | 评分时序/真实读者/同实现成本、净bank/作者实现/配对原测量未新增；rubric不等于原评价数据或读者实证 | 2026-11-06原安排 |
| [迁移评价](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md)、[直存](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝](../../content/notes/depth-pruning-and-repair.md)、[最终token能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy) | 未新执行故障、旧多源计费、完整场景、同语义尾部、剪枝实现或prefill计量；不由训练或浮点论文替代 | 2026-11-09原安排 |
| [群体谱系](../../content/notes/fluctuation-tests-and-preexisting-variation.md) | 新增限定实验识别与AI例，完整选择前不吸附表型和异质机制未独立验证 | 2026-11-26，先选择前独立表型/替代模型 |

C最近三次为计量/晶体/微生物群体遗传；后者与10-20的DNA分子复制是不同自身问题，扩同一遗传地图不重复知识。最近四次含首次领域，C机会未减为零，没有按历史兴趣或沉默改长期权重。21天其余安排保留：机制11-06、信息论/统计物理11-09、分子遗传/因果11-10、天文11-11、地球11-12、心理11-13、流体11-16、放射11-18、历史流行病11-19、制度11-20、形态11-23、计量11-24、晶体11-25；数值固定算子11-11，生态今日仅本地复评后至11-26。研究partial与选择性检索范围分开记录；真实独立审核、同SHA构建及发布由[当天回执](runs/2026-11-05.md)记实，不由旧回执继承通过。


## 2026-11-06 评分对象、排队与首次社会选择

继续唯一 research/batch-2026-11-05 与 Draft PR32，核对的 origin/main 仍850802624926eb2d839dd3d9bec34d520cdff488，无新基线合并。昨日五候选保留，今日四项后累计九项待审，不以候选当正式认可。实际12份不同canonical（A1/B10/C1），包括B6新/3旧版本回访/1误开；指定部分深读4次（A1/B2/C1），40/35/25仅投入参考，未实测。

| 通道 | 本轮实际推进与边界 | 后续 |
| --- | --- | --- |
| A | rPoA旧正文把哈希规则复算、DAC时序和可靠数据假设分开；真实合约/重试/门槛仍缺。公开读者与协同端到端仅本地复评，未外搜/未实验 | A1整合已有note/source/question，open；另两计划无实证不写成查过无结果 |
| B | 10-30T07:30—11-06T07:30+08，last07:37:13；四recent首屏至11-05，六新v1均11-04首提。两指定正文补历史配置/队列和非前缀上下文兼容；四摘要暂缓 | 非穷尽，未tool release/源码/复现；三旧入口回访不关闭净bank/作者实现/配对数据缺口 |
| C | **社会选择首次覆盖**：Arrow1950指定部分、341/342关键页视觉，循环/IIA/原条件两人机制；AI计分与议程例 | 扩现有信息激励地图独立分支，不新增重复地图；未读多人一般证明或现实选举数据，不映射为IC/BFT不可能 |

### 当前回访安排

保留全部历史范围与失败；下表更新本轮实际触及及遗漏，未检索项不称没有新成果。

| 问题 / 入口 | 本轮进展或具体障碍 | 下次（上海） |
| --- | --- | --- |
| [评价与保证](../../content/questions/evidence-to-guarantees.md) | 到期，论文描述层面完成评分函数/对象/时序；真实合约版本、门槛/重试旧票/数据绑定、惩罚/申诉未核，保持open | 2026-11-13，仅明确代码或规格对象推进 |
| [笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 到期，仅本地复评，仍缺真实读者/公开对照及同实现轨迹/通信更新训练净成本；无新实证，不拿模板与两新B替代，原计划实证未完成 | 2026-11-13，先确定可公开读者/样本与同语义实验对象 |
| [选择性重建](../../content/notes/kv-cache-optimization.md#selective-reconstruction)、[文档线索](../../content/notes/document-cues-and-semantic-preservation.md)、[模式诊断](../../content/notes/storage-latency-and-slo.md#patterns-and-end-to-end) | 到期，RISK/SilentCue/IOSage仍v1，限版本/外链/代码入口查；IOSage见Zenodo未开核，不能说无数据；净bank/明确作者实现/配对原测量未完成 | 2026-11-13，仅明确新入口/原数据推进 |
| [配置与排队](../../content/notes/storage-latency-and-slo.md#configuration-and-queueing)、[上下文兼容](../../content/notes/kv-cache-mechanism.md#contextual-compatibility) | 新候选限历史两部署/三seed与Q*/oracle条件，仍缺当前版本同部署交错、无oracle质量时延 | 2026-11-13，先固定artifact与比较边界 |
| 机制设计21天复评 | 主控复读正式private-information-and-trade及信息地图，旧q=5/6和报告时序已有完整解释，未新读外部机制资料；C为另一个问题，不当原交易实证 | 2026-11-27，围绕实际时序/机制对象再评，不重复旧例 |
| [社会选择](../../content/notes/social-choice-and-preference-aggregation.md) | 只核限定原条件/两人机制；具体限制偏好域的充分性和多人一般证明未读 | 2026-11-27，先固定限制域、检查构造是否合法 |
| [贪心价值](../../content/questions/greedy-value-improvement.md)、[压缩重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[预测预取](../../content/notes/kv-cache-optimization.md#predictive-prefetch-and-staleness) | TDC用户继续深入请求有效，今日未新搜作者实现；原终止/重置/terminal、PlaneZip硬件、WorldPager原结果缺口保留 | 2026-11-11原安排，明确新入口/版本可提前 |
| [迁移评价](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 今日优先评分与新正文，未再执行故障/多源计费/完整跨层实验，不由KV条件实验替代 | 2026-11-09原安排 |

C最近三次为晶体/微生物群体遗传/社会选择，无重复；最近四次含首次领域，独立机会未减少。其余既定回访保留：信息论/统计物理11-09、分子遗传/因果及混合状态11-10、数值固定算子/天文11-11、地球及11-05实现/数据对象11-12、心理11-13、流体11-16、放射11-18、历史流行病11-19、制度11-20、形态11-23、计量11-24、晶体11-25、生态/群体谱系11-26。没有从沉默或一次反馈改变长期权重；研究partial与选择性覆盖分别记录，实际独立审核、同SHA构建和发布见[当日回执](runs/2026-11-06.md)。

## 2026-11-09 同键版本、注意力淘汰与决策信息

复用 research/batch-2026-11-05 与 Draft PR #32，基线仍为 850802624926eb2d839dd3d9bec34d520cdff488。原九项继续待审，新增四项后累计十三项。三通道实际触及 9 个 canonical（A1/B6/C2），4 份指定部分深读（A1/B2/C1），40/35/25 为投入参考。发布和验证状态由[本日回执](runs/2026-11-09.md)记录。

| 通道 | 推进 | 仍缺 |
| --- | --- | --- |
| A | 对 Rocksteady 固定历史提交增读并构造无故障的同键版本时序，整合既有迁移问题。多源、冷热计费、跨层与 TDC 仅作既有知识复评。 | 待验证真实运行、故障恢复、多源原文、计费与跨层同语义对照。 |
| B | 11-02T10:06 至 11-09T10:06+08，外查至 10:13:19，6 个 arXiv 分类 recent 首屏至 11-06。新预印本三份，其中两份指定正文和一份仅摘要。另有三个旧源入口回访。 | 选择性监测，未穷尽分页、期刊会议、工具版本，也未审新预印本实现或复现。 |
| C | 首次进入统计决策中的实验比较。Blackwell 1951 指定原文与视觉复核，有限信道的正向推导与两组算例。1953 原文访问受阻。 | 二状态逆向只读题旨，一般逆向与应用未验证。统计物理尾部采样仅本地复评。 |

### 当前回访安排

| 问题 / 入口 | 进展及障碍 | 下次（上海） |
| --- | --- | --- |
| [迁移评价](../../content/questions/storage-migration-evaluation.md) | 已取得限定历史源码反例。先核同键确认、回放与读取的执行证据，再加故障；仍 open。 | 2026-11-16 |
| [存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 多源全文、冷热计费原始证据、跨层同语义实验仍缺。本轮只复评原材料，未对这些问题外查。 | 2026-11-16，只以新原文或明确同语义对象推进 |
| [直存执行](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝修复](../../content/notes/depth-pruning-and-repair.md)、[最终 token 能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy) | 版本及入口回访尚未补齐 uGDS 同语义尾部、Repair 实现和 prefill 能量计量。 | 2026-11-16，仅新版本或明确入口 |
| [KV 淘汰](../../content/notes/kv-cache-optimization.md#attention-gates-and-eviction)、[扩散模拟](../../content/notes/masked-diffusion-speculative-simulation.md) | 已整合两项指定正文。若继续，优先可检查的部署淘汰策略或相同目标核下的计时和数值路径。 | 2026-11-16 |
| [观测与决策](../../content/notes/blackwell-comparison-of-experiments.md)、[非平衡功](../../content/notes/nonequilibrium-work-and-free-energy.md) | 新统计决策主题保留逆向与计算成本问题。统计物理复评保留低尾抽样与估计缺口，未新增外部材料。 | 2026-11-30，仅明确新对象 |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | PR #29 的 TDC 追问仍有效，本轮未复搜明确作者实现或版本。 | 2026-11-11 原安排 |

C 最近三次为微生物群体遗传、社会选择、统计决策，保持独立探索机会。11-10 的分子遗传、因果和混合状态，以及其他既定安排保留。整体研究 partial，与选择性检索范围、独立审核和构建状态分别记录。

## 2026-11-10 验证门槛、排空阈值、钆配比和乘子步长

复用 research/batch-2026-11-05 与 Draft PR #32，基线仍为 850802624926eb2d839dd3d9bec34d520cdff488。新增四项候选后累计十七项。触及 10 个证据对象，A3、B6、C1；其中 Flide 论文和代码按研究合并为一项。指定部分深读 4 次，A 源码 1、B 正文 2、C 正文 1。40/35/25 为投入参考，未测时长。[本日回执](runs/2026-11-10.md)记录检查及发布的实际状态。

| 通道 | 推进 | 仍缺 |
| --- | --- | --- |
| A | 定点读取 Flide v0.1.11 验证器与恢复状态。说明分支、批次和会话检查通过的区别，构造低分差翻转算例。 | HiState 作者实现未定位，Flide GPU、数值稳定性与恢复隔离对照未运行。 |
| B | 11-03T07:35 至 11-10T07:35+08，补上次遗漏。arXiv 六类首屏 11-09 公告，新 v1 共六篇，两篇指定正文与四篇题录摘要。 | 选择性监测。未穷尽分页、期刊会议与工具版本，未执行证书或复现实测。 |
| C | 首次进入分析化学。读钆同位素稀释原文指定方程、实验与关键页视觉，构造混合前后损失算例。分子遗传和因果到期项仅复读既有知识与候选。 | 混合未平衡、非同比损失和读数漂移的实证区分。分子遗传仍缺独立结构证据，因果仍缺可核真实选择机制。 |

### 当前回访安排

| 问题 / 入口 | 进展及障碍 | 下次（上海） |
| --- | --- | --- |
| [Flide 验证门槛](../../content/notes/kv-cache-mechanism.md#verification-gates)与[基础验证](../../content/questions/foundations-validation.md) | 已定点核查验证器和恢复状态。先固定模型、输入、GPU 和恢复边界，分批次与恢复对照，HiState 仅以明确作者对象推进。 | 2026-11-17 |
| [FIFO 陷阱更新过程](../../content/notes/session-cache-pressure-and-metastability.md#all-miss-renewal) | 完成条件化正文深读。待核可复现原件、相同工作负载下的到达干预和完整会话成功口径。 | 2026-11-17 |
| [双块 ADMM](../../content/notes/two-block-admm-multiplier-step.md) | 已区分一般保证、48 步光滑反例与紧上界的另一投影构造。待明确证书运行入口及精确端点信息。 | 2026-11-17 |
| [分析化学与测量](../../content/maps/analytical-chemistry-and-measurement.md) | 已明确测量目标和实验边界。关注达到同位素平衡与不同损失阶段的独立证据。 | 2026-12-01 |
| [分子遗传](../../content/maps/molecular-genetics-and-experimental-inference.md)及因果识别复评 | 仅本地回顾结构辨认与选择机制缺口。今天的化学示踪不替代独立结构观察，B 的因果配置也只读摘要。 | 2026-12-01 |
| [贪心价值](../../content/questions/greedy-value-improvement.md) | TDC 明确追问仍开放，保留作者实现与终止、重置和终端价值审计。 | 2026-11-11 原安排 |

C 最近三次为社会选择、统计决策、分析化学，保持独立探索机会。其他既定回访沿历史记录继续，研究仍为 partial。

## 2026-11-11 客户端验收、KV 生命周期、天文校准与输运熵

上一批 PR #32 已合并。本轮基于核对的 bc0cd97e74fd8b5e110ade6d1377ce546ebd428d 开始新批次 research/batch-2026-11-11。形成 A1、B1、C1、B2 四项候选，11 个不同来源对象，四次指定深读。A1 的原件与昨日已读论文同属一项研究。40/35/25 是投入参考，未实测。TDC 执行审计等仍缺，整体研究为 partial。

| 通道 | 本次推进 | 证据缺口与回访 |
| --- | --- | --- |
| A | 以固定作者原件核客户端限流介入、双队列与全会话完成的区别。TDC、PlaneZip、WorldPager 仍为 v1，定向查阅未取得相应作者执行入口、新原型或同语义原结果。 | [TDC 问题](../../content/questions/greedy-value-improvement.md)仍在研究，11-18 仅凭可归属实现或版本推进。PlaneZip 与 WorldPager 同日仅按明确新证据复评。固定数值算子未独立重测，同日优先有可复现算子与高精度参考时推进。 |
| B | 选择性扫描 arXiv 六类 recent 首屏至 11-10 公告，结合轨迹寿命和输运熵两份新预印本。工具发布索引仅作版本复核。 | 未覆盖全部公告页与会议。11-18 复评[同语义有限容量及命中保留](../../content/notes/kv-cache-optimization.md#session-lifecycle-and-sharing)与[实际采样成本](../../content/notes/transport-budget-and-conditional-entropy.md)，分别先查明确可复现数据和生成核。 |
| C | 天文回访。已有速度拟合的共同尺度问题，本轮从旧 Gaia EDR3 论文新增角度零点识别，另筛同主题几何标尺候选。 | 12-02 可优先查极红对象另一半球的独立样本，或查几何标尺如何进入速度拟合。无 EDR3 表复算或跨发布外推。 |

[客户端恢复原件](../../content/notes/session-cache-pressure-and-metastability.md#client-gate-and-session-completion)已补一对原件与九次派生表。11-18 只在明确自动触发指标或对照原件可取时继续，待分离触发时点、上限与缓存容量。前几日其他未完成项沿历史日期与证据条件继续，不改旧回执。C 最近三次为统计决策、分析化学和天文回访，未重复主题。独立审核、构建和实际发布见[当日回执](runs/2026-11-11.md)。


## 2026-11-13 铁路验证配对、跨权重缓存与心理机制识别

延续 research/batch-2026-11-11 和 Draft PR #33，基线 bc0cd97e74fd8b5e110ade6d1377ce546ebd428d。11-12 无可核晨报或回执。今日新增 A1、B1、C1、B2，累计八项待审。实际研究候选 12 项、指定深读四次，40/35/25 为投入参考。既有反馈和历史状态保留。研究仍为 partial，[当日回执](runs/2026-11-13.md)记录独立审核、构建与交付的实际结果。

| 问题 / 入口 | 本轮推进或具体障碍 | 下次（上海） |
| --- | --- | --- |
| [交通模型](../../content/notes/transport-delay-propagation-and-thresholds.md#validation-pairing) | 用原日期表证明固定公开拟合评分至少一对日期不同，核实稳态与拟合权重及外部输入。未执行模型、未查原 ERA5 输入或实际参数与论文产物绑定。 | 2026-11-20，优先有作者原缓存或运行记录时推进。 |
| [贪心价值与 TDC](../../content/questions/greedy-value-improvement.md)、[应用评价与保证](../../content/questions/evidence-to-guarantees.md) | TDC v1 与明确公开入口回访，无新的作者执行证据。rPoA 定向题名、作者及出版链接，仍缺可归属的评分合约，未运行。 | 2026-11-18 查 TDC 明确执行入口；2026-11-20 查 rPoA 指定合约或规格。 |
| [笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存评价](../../content/questions/web3-caching-evaluation.md) | 仅本地复评，仍缺目标读者、公开对照样本和同实现同轨迹的端到端净成本。 | 2026-11-20，先固定可公开样本与对照，不重复一般实验设计。 |
| [原标注与评分](../../content/notes/claim-scope-and-evidence-synthesis.md#semantic-repair-and-logical-strength)、[执行与舍入](../../content/notes/kv-cache-mechanism.md#rounding-and-execution) | 回访了公开 README 与工件说明。SmoothScore 原标注及执行程序、ExactLoop 修改快照与线上日志仍缺。TapeSAC 峰位置、Twitter 部署导出、metadata 端到端、guard 正动作及 EdgePace 同负载未另查。 | 2026-11-20，仅有明确工件、配置或原始测量时推进。 |
| [跨权重状态](../../content/notes/kv-cache-mechanism.md#cross-checkpoint-reuse)、[路由预填](../../content/notes/kv-cache-optimization.md#routing-and-native-prefill) | 窗口内两份新论文指定深读，覆盖核至 11-11 公告。11-12 美东恢复批次未核。未复现同版恢复或路由服务，RISK/SilentCue/IOSage 仅回访版本或外链，11-06 同部署交错、无 oracle 质量时延及 11-11 摘要候选未深读。 | 2026-11-16 先补公告；2026-11-20 以固定恢复或服务运行对象复评两新篇和仍缺的实证。 |
| [心理实验](../../content/maps/experimental-psychology-and-inference.md)、[地球物理](../../content/maps/geophysics-and-inverse-evidence.md) | 独立 C 深读两色同键原始实验，试次预测与净时差可核，机制分量及修改设计结果未审。11-12 到期的地球物理只做本地复评，未取得独立反转年代或跨脊剖面原件。 | 地球物理 2026-11-23 优先独立剖面和时间锚；心理 2026-12-04 先核修改设计的中性基线和结果。 |

最近三次 C 为分析化学、天文及实验心理学，主题未重复。最近四次含此前未覆盖的分析化学，C 保有独立机会。原定其他回访沿历史日期继续。


## 2026-11-16 同键读值、共享 GPU 计量、管流与工具调度

复用 research/batch-2026-11-11 和 Draft PR #33，基线 bc0cd97e74fd8b5e110ade6d1377ce546ebd428d。今日四项候选加入后累计十二项待审。共触及十二个研究对象，六次指定深读，投入比例只作参考。固定历史实现的同键读写和故障测试未运行，研究为 partial。[当天回执](runs/2026-11-16.md)记录实际研究与交付结果。

| 问题 / 入口 | 本轮推进或具体障碍 | 下次（上海） |
| --- | --- | --- |
| [迁移评价](../../content/questions/storage-migration-evaluation.md) | 定点核对固定历史实现的普通读、日志同步与特定单测，提出两次读值和版本的断言。没有跨实际故障的运行日志。 | 2026-11-23，优先固定提交的无故障同键时序。 |
| [存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 多源迁移外部入口受阻，仅核题录与会议片段。冷热费用发表稿和早稿仍缺可归属执行口径。跨层仅库内复评，缺同语义对照。 | 2026-11-23，优先可核正文、作者程序或完整跨层工作负载。 |
| [GPU 直存](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[剪枝修复](../../content/notes/depth-pruning-and-repair.md)、[最终 token 能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy) | 回访题录版本。同语义直存尾部、修复执行与原投机解码预填能量代码证据未增。新逐请求归属建立另一项计量问题，不关闭旧预填缺口。 | 2026-11-23，仅新版本或明确执行入口。 |
| [KV 淘汰](../../content/notes/kv-cache-optimization.md#attention-gates-and-eviction)、[扩散模拟](../../content/notes/masked-diffusion-speculative-simulation.md) | 两份 11-09 来源仅本地复评。仍缺可检查的部署淘汰策略或固定目标核下的计时和数值路径。 | 2026-11-23，仅新运行对象。 |
| [逐请求能量归属](../../content/notes/storage-latency-and-slo.md#request-energy-attribution)、[工具并发与批结束](../../content/notes/storage-latency-and-slo.md#batch-completion-and-environment) | 11-11 补遗漏与 11-13 恢复公告各形成一项。能量限固定输出与冷缓存比较。工具派发限固定重放及实测特定配置，线上持续到达与原始执行数据未核。 | 2026-11-23，优先热缓存增量和同样本工具负载的可归属原件。 |
| [流体力学](../../content/maps/fluid-mechanics-and-dynamic-similarity.md) | 独立复访流体的单斑衰减和空间更新问题。已获得单脉冲和压力计数的原始证据，未直接检验临界标度或有限尺寸。 | 2026-12-07，查群体空间关联、有限尺寸及临界标度。 |

C 最近三次为天文、实验心理学和流体力学，无主题重复。近四次含分析化学首次覆盖，保留独立机会。11-17 仍按原计划复评 FIFO 运行材料和批次验收，并核 Huang、Liu 的新摘要线索。11-18 继续检查 TDC 执行入口。其余排期沿历史记录。

## 2026-11-17 缓存恢复、语音辨别与滚动预测

复用 research/batch-2026-11-11 与 Draft PR #33，基线 bc0cd97e74fd8b5e110ade6d1377ce546ebd428d。今日五项候选，累计十七项待审。12 个研究对象，指定深读六次，40/35/25 为投入参考。研究为 partial，未完成的执行核验和重现范围见[当天回执](runs/2026-11-17.md)。

| 问题 / 入口 | 本轮推进或具体障碍 | 下次（上海） |
| --- | --- | --- |
| [缓存陷阱与完整会话验收](../../content/notes/session-cache-pressure-and-metastability.md) | 新读带热端容量边界的作者对照。仍缺同论文的 32B 公开运行日志。旧 FIFO/CUT 降流固定原件仅核指针，未复算。 | 2026-11-24，优先明确的日志或同计划、同会话口径。 |
| [FP8 与验证门槛](../../content/notes/kv-cache-mechanism.md#verification-gates)、[基础验证](../../content/questions/foundations-validation.md) | 确认新版验证器和引擎拒绝规则，读到单设备贡献者报告。未运行 GPU 或恢复验证。HiState 仍缺作者实现。 | 2026-11-24，以固定模型、输入、GPU 和会话恢复边界为条件。 |
| [双块 ADMM](../../content/notes/two-block-admm-multiplier-step.md) | 归档证书入口已定位，部分有理输入可复算。全频矩阵和投影证书未执行，精确端点未知。 | 2026-11-24，有独立验算或新端点证据时推进。 |
| [推理优化](../../content/notes/kv-cache-optimization.md)及[验证数据复用](../../content/notes/adaptive-validation-and-holdout-reuse.md) | B 完成六类 11-16 公告扫描和前一公告补漏。新入选两项，分别保留请求与会话统计、同流量下的普通请求成本，以及固定事前种子与公开回顾性选种的区分。 | 2026-11-24，先核 Callo 普通流量分位和公开产物，再核另一预测种子流程可否评分。 |
| [实验心理学与机制识别](../../content/maps/experimental-psychology-and-inference.md) | C 首次覆盖语音知觉，已核等声学步距的辨别和仅类别模型的系统缺口。勘误式图与跨母语/非语音对照仍欠。 | 2026-12-08，优先对照是否固定声学维度和任务。 |

C 最近三次为实验心理学的同键控制、流体力学与语音知觉的两种任务，语音知觉为此前未覆盖领域，保持独立探索。11-18 TDC 明确追问及既定回访顺序延续。


## 2026-11-18 精确归约、采样预算、碳定年与遥测响应

延续 research/batch-2026-11-11 与 Draft PR #33，基线 bc0cd97e74fd8b5e110ade6d1377ce546ebd428d 未变。四项新增候选接续原十七项，累计二十一项；11 个研究对象，5 次指定部分深读。40/35/25 为投入参考，未实测各通道时长。TDC 实现等明确任务未完成，研究为 partial；选择性监测范围另见[来源账本](sources.md)与[回执](runs/2026-11-18.md)。

| 问题 / 入口 | 本轮推进或具体障碍 | 下次（上海） |
| --- | --- | --- |
| [TDC 贪心价值](../../content/questions/greedy-value-improvement.md) | 已核期刊身份，正式全文访问受阻。限定公开查询未定位作者实现，终止/重置/terminal 审计仍未完成；不重复基础推导代替证据。 | 2026-11-25，仅作者实现、可取正式全文或实质版本变化。 |
| [压缩重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[WorldPager](../../content/notes/kv-cache-optimization.md#revisit-similarity-and-quality) | 两文仍 v1，PlaneZip 原型仍列未来工作；WorldPager 未得可归属结果文件或同语义尾部原测量。 | 2026-11-25，仅新原型或作者执行原件。 |
| [客户端控制](../../content/notes/session-cache-pressure-and-metastability.md#client-gate-and-session-completion) | RESCUE 固定源码仍是配置时点启用、双队列反馈解除；与 11-11 无实质新结论。自动触发、暂停时 KV 保留及跨负载运行未补。 | 2026-11-25，仅新控制代码或明确原件。 |
| [输运实际采样](../../content/notes/transport-budget-and-conditional-entropy.md#multidimensional-sampling-and-budget) | 增读多维核并执行 AI 说明性采样，区分总预算、单次和有限批均。一般生成器、附加硬上限及性能未测。 | 2026-12-02，先固定明确生成器或业务硬约束。 |
| [数值算子](../../content/notes/numerical-conditioning-and-stability.md)、[KV 有限容量](../../content/notes/kv-cache-optimization.md#session-lifecycle-and-sharing) | 未独立重测原定固定算子与高精度参考，也未取得同语义有限容量 KV 新运行证据。B1 的条件化训练路线不替代这些旧任务。 | 2026-11-25，须有固定算子/参考或可复现容量运行对象。 |
| [精确归约](../../content/notes/certified-summation-and-layout-invariance.md)、[遥测响应](../../content/notes/telemetry-response-and-control-sufficiency.md) | 两份新预印本指定深读。内核契约/原日志、表2程序与真实动态充分性均未独立执行。 | 2026-11-25，仅可归属实现、原始日志或新版本推进。 |
| [放射化学](../../content/maps/radiochemistry-and-transformation.md) | 从持续周转进入此前未覆盖的放射定年校准。已核独立标尺和多峰机制；未解决1902实验残余成因或现代ThX身份，未运行校准软件。 | 2026-12-09，固定曲线下比较单样本、年距序列与地层先验并保留相关误差。 |

C 最近三次为流体力学、语音知觉、放射定年；近四次含此前未覆盖的语音知觉与定年校准，独立探索机会保留。11-19 历史流行病、11-20 交通/rPoA/读者与净成本、11-23 存储/跨层/地球物理及其他排期延续，不由今天的新项替代。实际审核与同提交构建由主控填写，未在此预填。


## 2026-11-19 比例补缺、固定注意力与持久压缩局部性

继续唯一 research/batch-2026-11-11 与开放 Draft PR #33，基线 bc0cd97e74fd8b5e110ade6d1377ce546ebd428d 未变。今日C1/A1/B1三项接续原二十一项，累计二十四项待审。8个去重研究对象、4次指定部分深读，另有AI固定算子执行；40/35/25仅投入参考，未实测时长。TDC执行审计等未完，研究partial，选择性监测范围和交付状态分别记录于[回执](runs/2026-11-19.md)。

| 问题 / 入口 | 本轮推进或未选原因 | 下一次（上海） |
| --- | --- | --- |
| [历史供水比较](../../content/notes/water-supply-comparison-and-denominators.md#followup-denominators-and-imputation) | 到期回访1856后续，核人口估计/未知分类/关键表，推导比例补缺恒保率比及受限端点；未取得原名单、登记或旧错表根因，不能关闭个体因果问题。 | 2026-12-10，仅原公司名单或可归属逐区资料。 |
| [固定数值算子](../../content/notes/numerical-conditioning-and-stability.md#fixed-attention-and-input-rounding)、[基础验证](../../content/questions/foundations-validation.md) | 已完成两键固定算子与100/160位参考，区分输入转换与算术误差、同范数方向。真实模型/格式/GPU、有限容量KV与生成影响仍缺。 | 2026-11-25，仅公开固定模型切片、格式和参考或明确容量运行。 |
| [TDC贪心价值](../../content/questions/greedy-value-improvement.md) | 今日仅定点题录及作者代码查询，仍v1未定位实现；无实质新发现，不重复昨日书目或一般证明。 | 2026-11-25，仅作者实现、正式全文或实质版本。 |
| [压缩记录与重排](../../content/notes/record-reordering-and-compression-granularity.md) | 新增持久布局完整解释，同记录/压缩器比较空间与读写；XM-Sparse已指定深读但择优独立存储主题，非否定领域。 | 2026-11-26，仅明确代码、冷映射/恢复及更新原件；XM优先真实容量与运行。 |
| [评价与保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 未到明日排期；rPoA评分合约、公开目标读者/样本对照和同实现净成本仍缺，本日未另行外查。 | 2026-11-20，沿既定证据条件。 |
| [迁移评价](../../content/questions/storage-migration-evaluation.md)、[存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 未到23日；同键时序/恢复、冷热计费/多源全文与同语义跨层能耗等障碍保留，不由新压缩原型替代。 | 2026-11-23，沿既定工件/正文条件。 |

C最近三次为语音知觉、放射定年与历史流行病回访，无连续主题重复；近四次含此前未覆盖的语音知觉和定年，C独立机会保留。11-20交通/原标注与跨权重路由、11-23地球物理/形态和其他原定回访继续，不由本日新项替代。没有新用户反馈，不推断长期兴趣变化。


## 2026-11-20 原实验净成本、裂纹系数与 CLOCK 容量

继续唯一 research/batch-2026-11-11 与 Draft PR #33，基线 bc0cd97e74fd8b5e110ade6d1377ce546ebd428d。今日 A1/C1/B1 加入原二十四项，累计二十七项待审。8 canonical 研究、6 次指定部分深读；40/35/25 为投入参考，未实测。研究仍为 partial，TDC 等执行缺口未由新结果替代，实际审核和发布见 [当天回执](runs/2026-11-20.md)。

| 问题 / 入口 | 本轮推进或遗漏原因 | 下一次（上海） |
| --- | --- | --- |
| [公共池原实验](../../content/notes/common-pool-resources-and-institutional-rules.md#sanction-costs-and-selection) | 按10-30到期方向读1992原刊及1991前稿指定部分，核机会成本、扣制裁和制度自选；原始数据及全成本、随机选择仍缺。 | 2026-12-04，仅明确随机制度权限/同费率交流或完整成本原件。 |
| [TDC](../../content/questions/greedy-value-improvement.md) | 题录仍v1，定点代码查询未定位作者执行入口；没有新算法审计，不把查询0项当实现不存在。 | 2026-11-25，沿作者实现、正式全文或实质版本条件。 |
| [交通](../../content/notes/transport-delay-propagation-and-thresholds.md#validation-pairing)、[评价保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 今日仅库内复评；主线优先已有原实验。分别仍缺气候原缓存/可归属评分合约/目标读者配对/同实现同轨迹净成本，没有外查不能声称无新公开成果。 | 2026-11-27，优先上述可归属对象，避免重复一般设计。 |
| [原标注与评分](../../content/notes/claim-scope-and-evidence-synthesis.md#semantic-repair-and-logical-strength)、[跨权重恢复与路由](../../content/notes/kv-cache-mechanism.md#cross-checkpoint-reuse) | 今日仅库内复评，原标注、修改快照和固定服务恢复/路由原件仍缺，未再次外查。 | 2026-11-27，仅明确工件、配置或原始运行。 |
| [CLOCK与平均容量](../../content/notes/clock-ttl-approximation-and-capacity.md) | 新论文给独立更新近似，AI单槽对照区分匹配期望与真实槽位；作者trace及PH拟合未核。B另计费来源已读择优未入选，不视为否定领域。 | 2026-11-27，作者实现、PH拟合或真实容量误差原件；计费先核同收入/原附件。 |
| [断裂力学](../../content/maps/fracture-mechanics-and-energy.md) | 首次新领域，原尺寸表/作者末注和现代能量式分开，尚未确定有限曲率、耗散及外推各贡献。 | 2026-12-11，优先匹配有限几何与独立耗散的原始证据。 |

C 最近三次为放射定年、历史流行病回访和首次断裂力学，无重复主题；近四次含语音知觉与断裂的新领域，独立机会保留。11-23 存储/跨层/地球物理/形态、11-24 恢复/ADMM 等此前排期与具体障碍继续，不因今日新项覆盖。没有新用户反馈，不推断永久兴趣变化。


## 2026-11-23 原生追赶、日志债与电压控制

继续唯一research/batch-2026-11-11和Draft PR #33，basis bc0cd97e74fd8b5e110ade6d1377ce546ebd428d。A零发现，B1/C1两项加入原27项，累计29待审；旧候选不变成正式知识。8canonical、3次指定正文深读，A构建配置核对、七旧题录和一仓库指针另列。40/35/25仍为投入参考，未精确实测。TDC与历史执行任务未完成，整体partial；监测只覆盖真实可见首屏，不声称穷尽。

| 问题 / 入口 | 今日进展或具体遗漏原因 | 下一次（上海） |
| --- | --- | --- |
| [迁移评价](../../content/questions/storage-migration-evaluation.md) / 3e05ac47-c0c2-4a68-9910-421b37b77760 | 固定历史构建入口可核，但本机未发现匹配的Linux/x86环境或作者运行日志；未编译，不称编译失败。无新同键读写/故障/论文binary绑定，不重复包装11-09/16推演。 | 2026-11-30，仅固定执行对象、作者日志或可运行测试。 |
| [存储来源](../../content/questions/storage-source-evidence.md)、[跨层评价](../../content/questions/web3-evaluation-evidence.md) | 多源正文仍不可取，作者清单和学位库0命中不说明不存在；冷热计费与跨层仅库内复评，未外查，缺可归属计费和同语义全路径对照。 | 2026-11-30，以可核正文/作者程序/固定工作负载为条件。 |
| [GPU直存](../../content/notes/kv-cache-optimization.md#direct-storage-and-ordering)、[修复剪枝](../../content/notes/depth-pruning-and-repair.md)、[最终token能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy) | 旧题录与uGDS库指针无版本增量；未补混合负载尾部、修复执行或预填原计量。 | 2026-11-30，仅新原件或实际同语义测量。 |
| [KV门控与淘汰](../../content/notes/kv-cache-optimization.md#attention-gates-and-eviction)、[扩散模拟](../../content/notes/masked-diffusion-speculative-simulation.md)、[请求能量](../../content/notes/storage-latency-and-slo.md#request-energy-attribution)、[工具收尾](../../content/notes/storage-latency-and-slo.md#batch-completion-and-environment) | 门控只库内复评；其余旧题录仍v1，没有运行对象增量。未另核部署淘汰、固定核墙钟、热缓存归属或同样本工具原件。 | 2026-11-30，仅明确作者工件或原日志推进。 |
| [活迁移](../../content/notes/kv-cache-optimization.md#live-migration-and-log-backlog) | 新预印本增完整输入边界、目的原生参照及同口径链路反转，gap与release分开。未审源码/复现，联合KV/GDN真实多请求和故障仍缺。TideCache另指定深读择优未入选；Aggron和Held While Waiting只摘要。 | 2026-11-30，优先联合实现和原始日志；其余按sources指定条件。 |
| [地球物理](../../content/maps/geophysics-and-inverse-evidence.md)、[形态发生](../../content/maps/morphogenesis-and-spatial-dynamics.md) | 今日只库内复评，仍缺独立年代/跨脊剖面与真实物质/非线性图样原证。C保留新领域机会，未完成这两项外查，不说无新公开成果。 | 2026-11-30，以可得原件触发。 |
| [电生理](../../content/maps/electrophysiology-and-dynamic-models.md) | C首次进入神经电生理，固定电压识别、恢复反馈预测及门控解释分开；原图上下刺激单位不同，AI算例非完整HH模拟。 | 2026-12-14，优先同速率复算Fig12及电容/K延迟原始对照。 |

C最近三次为历史流行病回访、断裂力学和首次神经电生理，连续主题不重复；近四次含断裂与电生理的新领域，机会未因反馈减为零。TDC沿11-25仅作者实现/正式全文/实质版本回访；11-24恢复/ADMM与其他历史排期继续，不由今天的新项覆盖。未发现新增用户反馈，不推断永久兴趣变化。独立审核、构建与发布实际范围见[当日回执](runs/2026-11-23.md)。


## 2026-11-24 上界见证、年度波动与酶准稳态

继续唯一research/batch-2026-11-11及Draft PR #33，basis仍bc0cd97e74fd8b5e110ade6d1377ce546ebd428d。A1/B1/C1三项加入原29项，累计32待审；候选不转为正式知识。10候选canonical加2旧题录，共12研究对象；5次指定部分深读。A局部分配3实际4已据实报告并计全预算，未另增对象。40/35/25未实测。研究仍partial，TDC和原始运行审计未由新项替代；监测仅真实可见首屏。具体状态见[当日回执](runs/2026-11-24.md)。

| 问题 / 入口 | 今日进展、遗漏理由或条件 | 下一次（上海） |
| --- | --- | --- |
| [ADMM乘子步长](../../content/notes/two-block-admm-multiplier-step.md#independent-upper-witness) | 旧上界见证2048循环支持代表、正残差和保守左延续独立验算，未执行下界core全频/Bernstein或Lean，精确端点未知。 | 2026-12-01，优先独立全频正性及完整解析桥梁。 |
| [会话恢复](../../content/notes/session-cache-pressure-and-metastability.md#cache-recovery-and-session-backlog)与[验证门槛](../../content/notes/kv-cache-mechanism.md#verification-gates) | 32B与HiState题录仍v1，限定查询未取可归属原日志/实现；Flide v0.1.20为真实新发行，仅读说明，恢复/continuation声明未运行或审实现。 | 2026-12-01，只用明确原日志、固定模型/GPU/输入与恢复边界、作者实现推进。 |
| [Callo与普通请求](../../content/notes/kv-cache-optimization.md#invalidated-kv-and-verification)、[预测区间与选种](../../content/notes/epidemic-forecast-interval-validation.md) | 仅题录/history仍v1；今日择优补现场故障与证书，没有重审普通流量分位/公开产物或重算选种评分。 | 2026-12-01，以可归属原件、随机种子时点和可评分对象触发。 |
| [现场故障区间](../../content/notes/storage-replica-reliability.md#annual-counts-and-repair-risk) | 新入arXiv报告补同169型号年对照；保留开发复用、运营终点、年度边界和群拆分限制，未验证短修复窗。DICE择优未入选，PLoQ只摘要，不解释为否定领域。 | 2026-12-01，先核同群定义/退役/修复策略的短时原件；DICE随机流独立性与PLoQ具体配置另依明确工件。 |
| [计量与稳定度](../../content/maps/metrology-and-frequency-stability.md) | 到期复读既有页并新增NIST1065印刷37–38方法文字，有限区间需edf/噪声/平均因子；无真实频率序列CI、参考钟贡献或视觉公式成功。 | 2026-12-01，公开序列、采样/间隙、参考贡献与匹配估计法齐备再推进。 |
| [生化与酶动力学](../../content/maps/biochemistry-and-enzyme-kinetics.md) | C首次独立领域，原两页/视觉与AI反例分开；相同准稳态曲线不识别通量，冻结底物瞬态有区分预测，未检验实际仪器。 | 2026-12-15，优先可归属起始瞬态及采样/混合条件，区分结合物解离与催化。 |

C最近三次为断裂力学、神经电生理和首次酶动力学，没有连续重复主题；近四次含多个此前未覆盖领域，独立机会保留。TDC沿11-25仅作者实现/可取正式全文/实质版本回访，晶体亦沿11-25原有独立结构证据方向；11-26压缩冷映射/真实容量及生态、11-27交通/rPoA/读者净成本/跨权重等、11-30存储/修复/能量/地球/形态等历史排期继续。九PR无新增fsyv反馈，不从沉默推断兴趣或长期权重。独立审核、构建和发布只以当日真实回执为准。


## 2026-11-25 四位请求成本、反演配对、传播次序与波动光学

继续唯一 research/batch-2026-11-11 与 Draft PR #33，basis仍bc0cd97e74fd8b5e110ade6d1377ce546ebd428d。原32项保留，新增B1/A2/A1/C1，累计36项待审，旧候选没有转为正式知识。12个canonical研究对象、5次指定部分深读；跨角色核验和同研究代码不重复计数。40/35/25未实测。TDC执行与真实GPU/模型任务未完成，研究partial；选择性索引范围和真实审核/构建/发布由[当日回执](runs/2026-11-30.md)分别记录。

| 问题 / 入口 | 今日进展、具体障碍或遗漏原因 | 下一次（上海） |
| --- | --- | --- |
| [TDC贪心价值](../../content/questions/greedy-value-improvement.md) | 题录仍v1；正式IEEE全文/stamp未取，Crossref链接返回HTML非PDF。限定GitHub题名查询未定位实现，不证明不存在，终止/重置/terminal审计未完成。 | 2026-12-02，仅明确作者实现、正式全文或实质版本。 |
| [客户端控制](../../content/notes/session-cache-pressure-and-metastability.md#client-gate-and-session-completion)、[精确归约](../../content/notes/certified-summation-and-layout-invariance.md) | RESCUE默认tip对固定实现仅文档改变，无新控制数据；CertiSum仍v1，未定位作者实现。未作新深读或运行，不重复旧结论。 | 2026-12-02，仅明确控制/内核实现、原日志或实质版本。 |
| [PlaneZip重规划](../../content/notes/tensor-liveness-and-peak-memory.md#compression-and-offload)、[WorldPager](../../content/notes/kv-cache-optimization.md#revisit-similarity-and-quality)、[固定模型数值](../../content/notes/numerical-conditioning-and-stability.md#fixed-attention-and-input-rounding) | 今天仅库内复评，未外查PlaneZip/WorldPager，不能沿旧记录断言当前版本；真实模型/GPU切片与同语义KV容量执行未补。 | 2026-12-02，须有可归属原型、执行对象、固定配置或原测量。 |
| [遥测响应](../../content/notes/telemetry-response-and-control-sufficiency.md#propagation-order-and-independent-check) | 固定作者程序指定增读，独立均匀化与解析切线复得Table2并推短时二阶/一阶差异。非作者全部实验、严格包围或真实遥测。 | 2026-12-02，固定截断误差界，或控制/平稳/观测匹配的真实对象。 |
| [四位KV请求成本](../../content/notes/kv-cache-optimization.md#four-bit-kernels-and-request-cost) | 新原文补内核—整步—混合容量—完整请求。decode TPOT改善未抵消prefill，总时长反转；质量不显著非等价。GB10第二深读择优未选，不否定测量方法。 | 2026-12-02，固定GPU/完整质量配置/同负载端到端原件；GB10先核revision与分配类型。 |
| [晶体反演](../../content/notes/bragg-diffraction-and-structural-inference.md#anomalous-scattering-and-inversion-pairs) | 到期从仅库内复评推进到Flack1983题录摘要及2013方法正文。异常散射、反演畴、配对保留和同数据不确定度分开；未精修或关闭完整唯一性。 | 2026-12-02，优先可归属反射对、波长、权重及系统误差条件。 |
| [波动光学](../../content/maps/wave-optics-and-imaging.md) | C首次领域，Rayleigh原式/关键扫描与AI比值分开；固定照度等强双线谷加深伴光量减少/旁瓣增强，未纳入仪器噪声与统计估计。 | 2026-12-16，固定光子预算、明暗比、采样与观测误差模型后比较。 |

C最近三次为神经电生理、酶动力学和波动光学，没有连续主题重复；近四次包含多个此前未覆盖领域，独立机会保留。11-26压缩冷映射/真实容量及生态、11-27交通/rPoA/读者净成本/原标注与跨权重/CLOCK、11-30存储/跨层/修复/能量/地球/形态和12-01恢复/ADMM/计量等既定排期继续。没有新增用户采纳反馈，不从沉默或单次反馈调整长期权重。只将已实际执行的研究记入本日，不回写旧运行状态。


## 2026-11-27 联合保留、折间包络、跨平台排名与局域检验

继续唯一 research/batch-2026-11-11、Draft PR #33，basis bc0cd97e74fd8b5e110ade6d1377ce546ebd428d 未变。原 36 决定逐行保留，新增 B1/A1/B2/C1，累计 40 项待审；未并知识不转为正式已接受。10 canonical 对象、6 次指定部分深读，40/35/25 未精确计时。TDC 与真实执行缺口未由新项替代，整体 partial；选择性监测与运行完成状态分开，见[当日回执](runs/2026-11-27.md)。未见 11-26 晨报，不推测原因、不伪造该日研究，原回访障碍继续记录。

| 问题 / 入口 | 本日进展、具体障碍或遗漏理由 | 下次（上海） |
| --- | --- | --- |
| [交通验证](../../content/notes/transport-delay-propagation-and-thresholds.md#fold-envelope-and-coverage) | 增读同固定脚本的各折/中位参数包络、日期域及原图注，新增 A1。参数 cache、ERA5、原图执行版本仍缺；未运行或重估0.80。 | 2026-12-04，仅原参数/气候/图日志或明确覆盖校准对象。 |
| [CLOCK容量近似](../../content/notes/clock-ttl-approximation-and-capacity.md) | 题录仍v1，§§2–4/6复读计深读；通用作者模拟库只README/目录/tip，未与PH分析及原trace绑定，零新发现，不称实现不存在。 | 2026-12-04，优先明确PH拟合/真实容量原件，连续无增量不重复一般解释。 |
| [联合路由与保留](../../content/notes/kv-cache-optimization.md#joint-routing-and-retention) | PARK 新读提供有效保留期限、单副本消融和同栈整组三小时运行；理论精确LP与实际启发式分开。未源码/原日志、任务成功、完整会话或外生恢复。 | 2026-12-04，固定实现和同轨迹任务/请求/会话口径齐备再推进。 |
| [数值与跨平台选择](../../content/notes/numerical-conditioning-and-stability.md#af3-cross-platform-selection) | AF3 新原文补固定模型、重编译对照、排名/阈值/成本分项；本库未运行GPU，原评分与精确误差运算未核。 | 2026-12-04，优先冻结评分表、候选身份和成功阈值复算。 |
| [评价保证](../../content/questions/evidence-to-guarantees.md)、[笔记拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存](../../content/questions/web3-caching-evaluation.md) | 本日库内到期复评，A预算优先交通和CLOCK；没有新增评分合约、目标读者配对或同实现同轨迹净成本，未外查不能称无公开成果。 | 2026-12-04，仅明确可归属合约、公开样本或同轨迹对象；不重复一般设计。 |
| [原标注与结论范围](../../content/notes/claim-scope-and-evidence-synthesis.md#semantic-repair-and-logical-strength)、[跨权重恢复](../../content/notes/kv-cache-mechanism.md#cross-checkpoint-reuse) | 到期仅库内复评，原标注/修改快照、固定服务恢复与路由原件仍缺；AF3新项不是跨权重KV验证。 | 2026-12-04，以明确快照/配置/原运行触发。 |
| [压缩冷映射](../../content/notes/record-reordering-and-compression-granularity.md)、[生态](../../content/maps/ecology-and-dynamics.md) | 11-26原定回访未见该日日报，本轮未新增外查，不用今天新模型代替冷映射/恢复、真实容量和生态原证。 | 2026-12-03，优先明确工件；原障碍保留。 |
| [量子相关与实验检验](../../content/maps/quantum-correlations-and-tests.md) | C 首次进入量子基础，两旧原文指定读；共同总体界和缺测反例为 AI 推导，事件就绪实例与p值条件分开。未逐试次与完整统计复现。 | 2026-12-18，优先原数据、停止规则和随机性界。 |

C 最近三次为酶动力学、波动光学和首次量子基础，没有连续重复主题；近四次均保留新领域机会。11-30 存储/跨层/修复/能量/地球/形态、12-01 恢复/ADMM/计量与12-02 TDC/晶体/遥测等既定排期继续，不由新项覆盖。九个近期 PR 没有新增可信反馈，不从沉默调整长期权重。独立审核和同提交构建由主控实际执行后记录，不预填成功。

## 2026-11-30 激活粒度、隐藏记忆、确定性预测与异步结果

继续唯一research/batch-2026-11-11、开放Draft PR #33，basis bc0cd97e74fd8b5e110ade6d1377ce546ebd428d未变。旧40项决定逐行保留，新增B1/B2/C1/A1，累计44；历史晨报共30份，其中29份字节不变，11-27仅修三处公式定界符；加今日共31份。未并知识只作候选去重。10个canonical对象（A4/B5/C1），5次指定部分深读（A2同一对象、B2、C1），对应4个不同研究对象；40/35/25未精确计时。旧明确执行任务未完，整体partial；覆盖范围、研究与实际审核/发布状态分开，见[当日回执](runs/2026-11-30.md)。

| 问题 / 入口 | 本日进展、具体障碍或遗漏理由 | 下次（上海） |
| --- | --- | --- |
| [GPU直存](../../content/notes/kv-cache-optimization.md#async-result-and-service-observation) | 首次深读固定作者异步实现、原测试与e2e脚本，新增A1。入队、I/O字节数、内容与路径命中分开；未GPU/SSD运行，也未审LMCache真实结果消费。 | 2026-12-07，仅实际调用点、原日志或匹配运行推进。 |
| [迁移评价](../../content/questions/storage-migration-evaluation.md)、[来源](../../content/questions/storage-source-evidence.md)、[跨层](../../content/questions/web3-evaluation-evidence.md) | Rocksteady仅库内复评，Darwin arm64无已识别Linux x86运行对象，未编译而非编译失败。多源正文、冷热计费与完整跨层场景仅库内复评，无新增外查，不能称无公开成果。 | 2026-12-07，优先固定可运行对象/原日志、可归属正文和完整同语义场景。 |
| [剪枝修复](../../content/notes/depth-pruning-and-repair.md)、[投机能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy) | 两文仍v1；官方入口和限定查询未取得作者代码/CSV、计量脚本/原日志，不称实现不存在，不重复性能表。 | 2026-12-07，仅修复折叠/匹配部署，或含能量时间戳与prefill边界的请求原件。 |
| [逐请求能量归属](../../content/notes/storage-latency-and-slo.md#request-energy-attribution)、[工具收尾](../../content/notes/storage-latency-and-slo.md#batch-completion-and-environment) | 仅库内到期复评，热缓存归属、同样本工具原件未增；新激活流水不是这些执行任务的替代。 | 2026-12-07，沿热缓存共同成本与原同样本轨迹条件。 |
| [预填与传输粒度](../../content/notes/prefill-layer-slicing-and-transport-granularity.md) | 11-27摘要线索首次指定正文深读，新增B1。同批达标计数与完整会话分验；每秒goodput计量时段不足，代码/JSON原日志只未来公开承诺。 | 2026-12-07，固定作者实现、prefix-hit与完整会话同工作量原件。 |
| [群体意见与记忆](../../content/notes/repetition-memory-and-plurality-consensus.md) | 新预印本补遗漏，新增B2。AI四节点精确反例经主控独立枚举；完整定理、异步和一般图未验。 | 2026-12-07，先有限规模分组条件律模拟，拓扑推广须新证据。 |
| [地球物理](../../content/maps/geophysics-and-inverse-evidence.md)、[形态发生](../../content/maps/morphogenesis-and-spatial-dynamics.md) | 主控仅库内复评两正式地图，缺独立磁年代/跨脊剖面和非线性图样/实际物质证据。本日未外查，预算优先首次混沌探索；没有用新C宣告旧问题解决。 | 2026-12-07，优先上述独立原始证据，连续无增量时只明确工件触发。 |
| [非线性动力学与可预报性](../../content/maps/nonlinear-dynamics-and-predictability.md) | C首次进入该学科，Lorenz旧文后半指定读，AI同分支tent误差例经精确分数独立复核。未原ODE积分、全局证明或真实天气外推。 | 2026-12-21，固定ODE、时间窗/范数/初态误差，比高精度与不同步长。 |

C最近三次为波动光学、量子基础和首次确定性混沌，主题未连续重复，近四次保留未覆盖领域的独立机会。12-01恢复/ADMM/计量，12-02TDC/晶体/遥测，12-03压缩冷映射/生态，12-04交通/CLOCK/路由/跨平台及其他既定原件排期继续，不被本日新项覆盖。十个近期research PR没有新增可信反馈；TDC两既有明确追问保持原范围，不从沉默调整长期权重。实际独立审核、构建和发表由主控记录，不预填成功。

## 2026-12-01 全频下界、数值一致、联合长度与选择分解

PR33已于11-30合并，本轮从核对过的origin/main c1c022a2a5426829f43e093c2efb9208a754ecbd开启唯一research/batch-2026-12-01。旧批44项保留固定清单，本批A1/B1/B2/C1共4项待审，不自动改变旧认可字段。11 canonical（A4/B4/C3）、6次指定deep（各通道2）；40/35/25未精确计时。真实研究与交付范围见[回执](runs/2026-12-01.md)，重要执行缺口保留，整体partial。

| 问题 / 入口 | 本日进展、障碍或遗漏理由 | 下次（上海） |
| --- | --- | --- |
| [ADMM乘子步长](../../content/notes/two-block-admm-multiplier-step.md#independent-lower-certificate) | 新增A1，下界近端点两端的整数/有理全频正性首次独立通过，矩阵仿射覆盖区间并给保守右延续；初始化桥梁仅读原论证，core四段/Lean/完整解析仍未独立执行。 | 2026-12-08，优先明确core证书与独立初始化桥梁，或实质端点证据。 |
| [会话恢复](../../content/notes/session-cache-pressure-and-metastability.md#cache-recovery-and-session-backlog)、[验证门槛](../../content/notes/kv-cache-mechanism.md#verification-gates) | HiState/Bursts仍v1，限定外链未取归属执行原件；Flide v0.2.1指定源码只补同轮完全前缀计划合并和结构测试，不是跨轮恢复，也未执行GPU。只来源增量，不凑第五发现。 | 2026-12-08，仅固定模型/GPU/输入/恢复边界原日志，或同设备概率输出原件。 |
| [Callo](../../content/notes/kv-cache-optimization.md#invalidated-kv-and-verification)、[预测区间选种](../../content/notes/epidemic-forecast-interval-validation.md)、[现场故障](../../content/notes/storage-replica-reliability.md#annual-counts-and-repair-risk) | 到期仅库内复评，预算优先ADMM与固定Flide实现；未外查，不能称无公开成果。普通流量分位、选种时点重算、同群退役/修复短时原件仍缺。 | 2026-12-08，仅明确可归属运行/可评分样本与短时故障时序触发，连续无增量不重复一般解释。 |
| [计量稳定度](../../content/maps/metrology-and-frequency-stability.md) | 主控库内读地图、Allan笔记/来源；没有匹配公开序列、采样间隙、参考钟与CI对象，本日未外查或计算新置信区间。新选择分解不替代此实验缺口。 | 2026-12-08，公开序列与参考贡献、采样/间隙及估计法齐备再推进。 |
| [数值一致与准确](../../content/notes/certified-summation-and-layout-invariance.md#output-partitions-and-forward-guarantees) | B1新增输出分区消除/共同整数合并；宽松anchor消融证明受测逐位相同仍可失真。保证只forward，backward、完整optimizer和任意硬件未扩张。 | 2026-12-08，固定实现/overflow契约和同responses原日志。 |
| [联合长度与服务预测](../../content/notes/joint-request-lengths-and-serving-prediction.md) | B2新增配对token步例与同GPU跨模型平均量；原闭环/324配置范围明确，非尾部或保守SLO，未原测量复现。 | 2026-12-08，固定revision、同trace配对消融及原测量。 |
| [进化与选择](../../content/maps/evolution-and-selection.md) | C首次进入进化选择的贡献/传递问题，两旧原文指定读，AI抵消例精确分数独立核。恒等式不自带生成/因果；未实际谱系、有性分摊或群选择机制。 | 2026-12-22，公开谱系、繁殖终点、亲本与对应后代性状原件。 |

C最近三次为量子基础、混沌与首次进化选择，主题不连续重复，近四次保留未覆盖领域的独立机会。原12-02 TDC/晶体/遥测，12-03压缩冷映射/生态，12-04交通/CLOCK/PARK/跨平台与12-07存储/修复/能量/地球/形态排期继续；新项不替代旧明确请求。十个近期研究PR没有新增可信评论，不从沉默推断兴趣或永久权重。上一批合并不意味着自动把所有旧元数据变成user-confirmed；本日新结论继续待审。


## 2026-12-02 生成工作量、隐藏score、固定表证书与免疫耐受

继续唯一research/batch-2026-12-01和Draft PR34，basis仍c1c022a2a5426829f43e093c2efb9208a754ecbd。12-01四项逐行保留，新增B1/A1/B2/C1，本批累计八项待审。11canonical（A3/B4/C4）、6指定部分deep（各2）；C两经济学初筛虽排除仍计数，晶体目录范围不冒充数据精修。40/35/25未精确计时。TDC明确实现及真实执行任务未完，整体partial；研究覆盖与真实审核/构建/发布分别见[回执](runs/2026-12-02.md)。

| 问题 / 入口 | 本日进展、具体障碍或遗漏理由 | 下次（上海） |
| --- | --- | --- |
| [TDC终止与重置](../../content/questions/greedy-value-improvement.md) | 到期题录仍v1，限定精确题名代码/网页查询未定位归属作者实现；0查询结果不证明不存在。没有实际终止/截断/重置/bootstrap审计，不以既有教学推导凑新发现。 | 2026-12-09，仅明确作者实现、可取正式全文或实质版本。 |
| [遥测动态充分性](../../content/notes/telemetry-response-and-control-sufficiency.md#hidden-score-and-testing-cost) | 新增A1：原Remark8隐藏score误差式和模型功效投影；固定代码选择最少独立次数，不是最短遥测时长。未真实score估计/阶跃、非线性/lag校正或新严格界。 | 2026-12-09，仅实际独立阶跃、估计噪声和固定匹配原数据。 |
| [晶体反演](../../content/notes/bragg-diffraction-and-structural-inference.md#anomalous-scattering-and-inversion-pairs) | 实际取得补充包并列外层与嵌套ZIP目录；未打开alanine数值、解析反射对、复算x或精修。目录不填补原始配对/权重/系统误差的验证缺口，本日零新发现。 | 2026-12-09，仅实际可读成员、固定波长/配对/权重后推进。 |
| [输运采样预算](../../content/notes/transport-budget-and-conditional-entropy.md#multidimensional-sampling-and-budget) | 到期只库内复评，A优先TLOE与晶体原件；仍缺一般生成器或附加硬上限业务对象，本日未新增外查。 | 2026-12-09，以固定生成器/硬约束推进，不重复高斯教学采样。 |
| [近似KV与生成工作量](../../content/notes/approximate-kv-and-generated-work.md) | 新增B1：同栈受测近似状态与额外token、完整时长分项，保留另两场景仍获益和修复质量损失。未实现/原logs/GPU，非跨调用恢复。 | 2026-12-09，固定实现、同问题质量/token/完整计时及冷编译原件。 |
| [固定表顺序判决](../../content/notes/finite-score-tables-and-sequential-verdicts.md) | 新增B2：共享parent、冻结预测和随机读序的路径级错误对象；读格/已执行/墙钟区分，temperature0不等评分恒同。未独立完整证明或评分执行契约。 | 2026-12-09，固定commit、评分身份、batch/order与重执行契约。 |
| [免疫学与识别](../../content/maps/immunology-and-recognition.md) | C首次新领域，两1960讲演指定读。供者特异、宿主反应、删除/抑制与双向攻击分层；没有原逐只分组/剂量、现代机制或实验复现。 | 2026-12-23，仅原分组、剂量、发育/挑战时序与抗原持续条件。 |

C最近三次为确定性混沌、进化选择和首次免疫学，连续主题不重复，近四次保留此前未覆盖领域。12-03压缩冷映射/生态、12-04交通/CLOCK/PARK/AF3及评分/读者/跨权重等、12-07存储/跨层/修复/能量/地球/形态、12-08ADMM/恢复/计量等原件排期继续，本日新项不替代旧缺口。十一近期研究PR三类反馈仅PR29两条既有明确追问，原文/updated不变，跨日去重；无新反馈不等于拒绝，不自行调整长期权重。独立审核与同提交构建只由主控实际执行后记录。


## 2026-12-03 页粒度回收、受控生态、分子时钟与祖先放置

继续唯一research/batch-2026-12-01与Draft PR34，basis c1c022a2a5426829f43e093c2efb9208a754ecbd未变。旧八项逐行保留，新增B1/A1/C1/B2，本批累计十二项待审。11canonical（A3/B4/C4）/6指定部分deep（各2），不是6篇全文；40/35/25未精确计时。未并候选不是正式接受，TDC执行/旧原件与原数据复算未完，研究整体partial；各阶段真实状态见[回执](runs/2026-12-03.md)。

| 问题 / 入口 | 本轮推进、具体障碍或遗漏原因 | 下一次（上海） |
| --- | --- | --- |
| [压缩冷映射](../../content/notes/record-reordering-and-compression-granularity.md)、[XM-Sparse题录](https://arxiv.org/abs/2611.22280v1) | 到期外查两题录仍v1，前者未定位归属冷映射/崩溃/混合更新工件；后者指定深读仍为映射模拟容量、固定miss与synthetic专家循环。零新发现，不重复热映射表或把repo查询零当不存在。 | 2026-12-10，仅明确作者实现、冷映射/恢复原件或真实物理容量推进。 |
| [生态预警](../../content/notes/ecological-resilience-and-early-warning.md#controlled-yeast-and-sampling) | A1补2012受控酵母原刊，分别定位状态结构、1日盐冲击、46+平行种群5日统计；相关时标非提前量。Dryad只目录、成员403，S5未读，未复算恢复或预警评分。 | 2026-12-10，可读README/S5/原数据与稀释/批次/日均处理固定后复算。 |
| [净内存回收](../../content/notes/hotness-fragmentation-and-net-reclaim.md) | 新B1给页粒度/压缩池核算与整窗口代价；静态已知热集及预先给定布局不覆盖动态堆。未源码/CSV。 | 2026-12-10，明确作者代码/CSV或含识别/搬移成本的动态热集运行。 |
| [沙箱共享与放置](../../content/notes/lineage-sharing-and-sandbox-placement.md) | 新B2给物理共享与工具争用，受跟踪预算不等于全RSS；字节收益和跨零P95区间分开，主队列零成功需求迁移。 | 2026-12-10，固定实现/原logs、异常恢复与重复云运行，或自由搜索成功证据。 |
| [昼夜节律学](../../content/maps/chronobiology-and-circadian-clocks.md) | C首次进入独立领域，发现者回顾的行为/RNA与局部干预分层；未原轨迹、Clock/Cycle个体配对或全部条件。 | 2026-12-24，原筛选行为—组织RNA配对、LD/DD/温度及reporter/过表达原件。 |

C最近三次为进化选择、免疫耐受和昼夜节律，不连续重复；近四次含新领域，保留独立探索机会。12-04交通/CLOCK/PARK/AF3与评分/读者/原标注/跨权重原件，12-07存储/跨层/修复/能量/地球/形态，12-08ADMM/恢复/计量等，12-09TDC/晶体/TLOE/输运/B新项以及其余既定回访继续，不因新发现覆盖。11研究PR三类评论没有新增可信反馈，不从沉默或合并旧批次推断永久兴趣变化。


## 2026-12-04 近并列集合、公共步骤、电芯边界与物理准入

继续唯一research/batch-2026-12-01、开放Draft PR34，basis仍c1c022a2a5426829f43e093c2efb9208a754ecbd。原十二项逐行保留，新增A1/B1/C1/B2，累计十六项待审；未并候选不作正式接受。12canonical（A4/B4/C4）、6指定部分deep，A两范围属于同一研究；40/35/25未精确计时。TDC明确实现、原样本与真实执行仍缺，研究partial；今天研究整合、独立审核/同SHA构建和发布各自据实见[回执](runs/2026-12-04.md)。

| 问题 / 入口 | 本日进展、具体障碍或遗漏理由 | 下次（上海） |
| --- | --- | --- |
| [AF3与输出规则](../../content/notes/numerical-conditioning-and-stability.md#near-ties-and-output-contracts) | A1新增固定代码/三规则表审计与Decimal例，圆整及集合改变输出/分母；v1已有此分析，不称v2新实验。原R1/R2和samples/manifest403，未统计或GPU复现。 | 2026-12-11，可取逐sample原件、冻结身份与评分条件后复算。 |
| [交通验证](../../content/notes/transport-delay-propagation-and-thresholds.md#fold-envelope-and-coverage) | 作者tip未变，完整树1493项指定筛未取参数cache/ERA5/图日志。未重估包络/0.80；零新发现，不由代码目录充当运行。 | 2026-12-11，仅明确原参数、气候与原图日志。 |
| [CLOCK](../../content/notes/clock-ttl-approximation-and-capacity.md)与[PARK](../../content/notes/kv-cache-optimization.md#joint-routing-and-retention) | 题录均仍v1，限定入口未定位PH/trace或归属作者路由工件；查询未取不证明不存在。未重述旧表或新增深读。 | 2026-12-11，仅明确工件/同trace原件或实质版本。 |
| [评分保证](../../content/questions/evidence-to-guarantees.md)、[读者拆分](../../content/questions/evaluate-note-splitting.md)、[协同缓存净成本](../../content/questions/web3-caching-evaluation.md) | 到期库内复评，A预算优先AF3可得工件，无新增外查；真实评分合同、目标读者配对、扣通信/更新/训练的同trace净成本仍缺。不能称无公开成果。 | 2026-12-11，以明确可归属对象再推进。 |
| [原标注](../../content/notes/claim-scope-and-evidence-synthesis.md#semantic-repair-and-logical-strength)、[跨权重恢复](../../content/notes/kv-cache-mechanism.md#cross-checkpoint-reuse) | 到期只库内复评，缺原标注快照、固定服务恢复与跨权重运行；AF3不替代这些对象。 | 2026-12-11，原快照/配置/原运行触发。 |
| [公共投机步骤](../../content/notes/speculation-externality-and-request-budgets.md) | B1新论文给请求承担的共同延迟、参考预算与深度选择；主cap不bind/floor日志同，profile条件存在违例，非完整requestSLO。未源码/原log/GPU。 | 2026-12-11，固定实现、步骤log/profile及含prefill完整计时。 |
| [CPU KV准入](../../content/notes/cpu-kv-commit-return-and-admission.md) | B2实际读artifact指定实现，按写提交/归还/未来预约分开；调好stock下首token与stream取舍，布局/全proxy/margin保留。未执行/复算510runs。 | 2026-12-11，原数据、释放断连时序、同batch正确性及更新stock。 |
| [电化学与储能](../../content/maps/electrochemistry-and-energy-storage.md) | C首次进入该领域，旧两讲演指定读并视觉核关键图/表脚注。全电池相容与能量分母分开，19.3%/25%非往返效率；无原组成/放电/循环轨迹。 | 2026-12-25，同电芯清单及固定倍率、温度、截止电压原记录。 |

C最近三次为免疫耐受、昼夜节律与首次电化学，不连续重复，近四次含新领域，独立机会保留。Sol两天文初筛因已有覆盖择优排除，但仍计canonical；不按兴趣降低C。12-07存储/跨层/修复/能量/地球/形态，12-08ADMM/恢复/计量，12-09TDC/晶体/TLOE/输运，12-10压缩冷映射/生态/B原件与其余既定回访继续，不由本日新项覆盖。11近期PR三类33端点仅旧PR29两条fsyv明确追问，原文/时间未变并跨日去重；沉默不形成拒绝或永久权重。


## 2026-12-07 结果验收、并列选择、嗅觉组合与远端回收

复用唯一research/batch-2026-12-01与OPEN Draft PR34，basis c1c022a2a5426829f43e093c2efb9208a754ecbd未变。旧16项决定逐行保留，新增A1/B1/C1/B2，共20待审；未合并候选不当正式接受。12canonical（A6/B4/C2）、6指定部分deep（各2），不是6篇全文，40/35/25未实测。旧明确TDC实现/设备验证与原件任务仍缺，研究partial；实际审核、构建与交付另记[回执](runs/2026-12-07.md)。

| 问题 / 入口 | 本日进展、障碍或未选原因 | 下次（上海） |
| --- | --- | --- |
| [GPU直存](../../content/notes/kv-cache-optimization.md#application-result-validation) | A1首次追到固定LMCache合并/实际旧服务链。参数保活与事件完成未接完成字节验收；当前重构只局部对照，设备故障/同请求输出未运行。 | 2026-12-14，仅固定设备/版本的deferred-error、字节与输出原件。 |
| [迁移](../../content/questions/storage-migration-evaluation.md)、[来源](../../content/questions/storage-source-evidence.md)、[跨层](../../content/questions/web3-evaluation-evidence.md) | 仅库内到期复评。Rocksteady无已识别Linux x86运行对象，未编译而非编译失败；多源全文/冷热计费新入口及完整同语义跨层服务场景未增，本轮未外查。 | 2026-12-14，仅两读/新写/回放side-log、可归属原文或完整场景原件。 |
| [剪枝修复](../../content/notes/depth-pruning-and-repair.md)、[投机能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy)、[能量归属](../../content/notes/storage-latency-and-slo.md#request-energy-attribution) | 三题录仍v1、限定工件查询未取归属实现/CSV/计量日志。fold与部署、prefill边界、热缓存固定背景原件未执行；不把未取得写成不存在。 | 2026-12-14，仅上述归属实现/原记录推进。 |
| [工具收尾](../../content/notes/storage-latency-and-slo.md#batch-completion-and-environment)、[预填传输](../../content/notes/prefill-layer-slicing-and-transport-granularity.md) | 旧同样本工具轨迹仍仅库内复评；PipeAxes只限定查询摘要片段，未新正文/版本或prefix-hit/完整会话原件。B2补取消边界，不替代原工具调度任务。 | 2026-12-14，固定同样本/完整会话同工作量原件。 |
| [群体记忆](../../content/notes/repetition-memory-and-plurality-consensus.md) | 库内读规则与既有四节点例，未新增有限规模模拟，不重复旧反例凑发现。 | 2026-12-14，明确有限规模和按记忆年龄组的条件律模拟。 |
| [地球物理](../../content/maps/geophysics-and-inverse-evidence.md)、[形态发生](../../content/maps/morphogenesis-and-spatial-dynamics.md) | 主控仅库内复评两地图；独立磁年代/跨脊剖面、非线性稳定图样/实际物质仍缺。今天未外查，不称无公开成果。 | 2026-12-14，仅上述独立原件触发，不重复一般机制。 |
| [基准与部署选择](../../content/notes/benchmark-fidelity-and-deployment-choice.md) | B1新读旧窗口遗漏，分数失真、集合并列和真实选择损失分开；H1失败保留，原receipt/逐task数据/分析代码与GPU未复核。 | 2026-12-14，明确原冻结材料/逐task数据与实际tie政策。 |
| [取消与回收](../../content/notes/storage-latency-and-slo.md#cancellation-and-reclamation) | B2读固定SDK/实验指定范围与default600 CSV，18主试验和另3样本分开。未原events复算/Docker，manual右删失、容量时长不当能量。 | 2026-12-14，原events、其他cancel窗口或修复对照。 |
| [感觉神经科学](../../content/maps/sensory-neuroscience-and-coding.md) | C首次进入嗅觉编码，两旧讲演指定读/关键图视觉核；多对多与浓度招募、受体参与定靶分层，未原逐细胞数据/行为读出或现代普遍性。 | 2026-12-28，原浓度/阈值/重复及独立行为证据。 |

C最近三次为昼夜节律、电化学、首次嗅觉神经编码，不连续重复，近四次保留未覆盖领域独立机会。12-08 ADMM/恢复/计量，12-09 TDC/晶体/TLOE/输运/B原件，12-10压缩冷映射/生态/B原件，12-11 AF3/交通/CLOCK/PARK与其他既定原件，12-22进化、12-23免疫、12-24昼夜、12-25电化学安排保留。新项不替代旧明确追问，无新反馈不等于负反馈或长期主题权重变化。


## 2026-12-08 状态下界、回放合同、光合干预与双价值聚合

沿唯一research/batch-2026-12-01与OPEN Draft PR34，basis c1c022a2a5426829f43e093c2efb9208a754ecbd未变。旧20项决定逐行保留，新增A1/B1/C1/B2，共24待审；未并候选不视为正式接受。实际9canonical（A4/B4/C1）、6指定范围deep（各2），40/35/25未精确计时。旧明确TDC实现、真实设备和原数据执行缺口仍在，研究partial；选择性检索范围与交付阶段分开见[回执](runs/2026-12-08.md)。

| 问题 / 入口 | 本日进展、障碍或未选原因 | 下次（上海） |
| --- | --- | --- |
| [ADMM有限记忆](../../content/notes/two-block-admm-multiplier-step.md#independent-core-certificate) | A1独立重建下降/状态下界及224个有理LDL枢轴；核清core只覆盖[1.5,1.885]，不是从0覆盖。小于1.5先行定理未读，完整解析/Lean未形式化。 | 2026-12-15，仅完整解析桥梁、先行定理核验或端点新证据。 |
| [恢复与积压](../../content/notes/session-cache-pressure-and-metastability.md#cache-recovery-and-session-backlog)、[验证门槛](../../content/notes/kv-cache-mechanism.md#verification-gates) | HiState/Bursts仍v1，限定查询未取归属恢复原日志；Flide有12-06 v0.2.3 release，仅读元数据未新版kernel，不继承v0.2.1验证。 | 2026-12-15，固定模型/GPU/输入/恢复边界原件或v0.2.3同请求概率/内核验证。 |
| [Callo](../../content/notes/kv-cache-optimization.md#invalidated-kv-and-verification)、[选种区间](../../content/notes/epidemic-forecast-interval-validation.md)、[现场故障](../../content/notes/storage-replica-reliability.md#annual-counts-and-repair-risk) | 主控到期库内复评，A预算优先core可得数据，未新增外查。普通流量分位/门槛、选种时点重算、同群退役/短时修复原件仍缺；不称外部无成果。 | 2026-12-15，仅相应可归属运行、可评分样本或短时故障时序。 |
| [计量稳定度](../../content/maps/metrology-and-frequency-stability.md) | 主控库内读地图/Allan解释及来源，无匹配公开序列及参考钟/采样间隙/CI对象；未新增外查、仪器或置信区间计算。 | 2026-12-15，公开序列、参考贡献和采样/间隙/估计法齐备后推进。 |
| [数值一致](../../content/notes/certified-summation-and-layout-invariance.md#output-partitions-and-forward-guarantees)、[联合长度](../../content/notes/joint-request-lengths-and-serving-prediction.md) | 库内复评，无新原kernel/同responses或固定revision/配对trace外查；B1的身份与调度不替代数值/完整服务原测量。 | 2026-12-15，仅明确实现/配对trace/原测量。 |
| [KV trace回放](../../content/notes/kv-trace-identity-and-replay-schedule.md) | B1新增身份合同、准入反例、两命中分母及留出逐请求差。原build/12日志对/258矩阵/joins未提供，16百分数算术不当回放复现。 | 2026-12-15，原件或具体引擎最小事件集合及收集成本。 |
| [储能时间聚合](../../content/notes/storage-time-aggregation-and-dual-values.md) | B2新读双对偶存在性条件，AI时序例100/1/1精确原始/对偶核。只保模型内最优值，非任意解可展开或先验算法，原24配置未复现。 | 2026-12-15，公开时序/原解/对偶或明确扩展模型。 |
| CENT$与designed noise | 前者仅摘要/版本择优暂缓，后者仍v1仅摘要复查；未将吞吐、staging验收或生态干预机制当已核。 | 2026-12-15，有正文预算或明确原件再读。 |
| [生化与光合碳代谢](../../content/maps/biochemistry-and-enzyme-kinetics.md) | C首次植物光合代谢，单源两范围/关键图核；活性池与互补干预建立历史机制链，未原计数/重复/完整原子账本。 | 2026-12-29，以可归属原方法、逐时计数、标记程度及重复记录触发。 |

C最近三次为电化学、嗅觉神经编码和首次植物光合代谢，不连续重复，近四次保留未覆盖领域机会；共享生化地图不代表本次选题已被旧单酶问题覆盖。12-09 TDC/晶体/TLOE/输运、12-10压缩冷映射/生态、12-11 AF3/交通/CLOCK/PARK、12-14存储/地球/形态等既定原件回访继续，12-22进化/23免疫/24昼夜/25电化学/28嗅觉安排保留。没有新增真实反馈，不从沉默或一次意见永久改变方向权重。


## 2026-12-09 实际配对、按位置生成与膜融合回收

沿唯一 research/batch-2026-12-01、Draft PR34，basis c1c022a2a5426829f43e093c2efb9208a754ecbd。旧24决定逐行保留，新增A1/B1/C1共27待审；未并候选不升级认可。实际9canonical（A2/B4/C3）、6指定范围deep，不是6篇全文；40/35/25未精确计时。TDC明确作者实现、真实设备与原实验验证仍缺，研究partial；真实阶段见[当日回执](runs/2026-12-09.md)。

| 问题 / 入口 | 本日推进、具体障碍或未选原因 | 下次（上海） |
| --- | --- | --- |
| [TDC明确实现](../../content/questions/greedy-value-improvement.md) | 到期题录仍v1，限定查询未定位作者代码入口，不证明不存在。未实际审终止/重置/terminal bootstrap，不重复已知推导凑发现。 | 2026-12-16，仅可归属作者实现、可取正式全文或实质版本。 |
| [晶体反演](../../content/notes/bragg-diffraction-and-structural-inference.md#paired-data-and-weighted-fit) | A1首次实际打开数值成员，分平均/商、284约束与权重尺度；研究员/主控近似条件fit一致。sup2与sup4不同处理阶段，未重建原FCF至最终商的筛除链/完整协方差或联合精修。 | 2026-12-16，绑定同阶段反射—商—筛除—联合协方差后推进，不倒选阈值。 |
| [TLOE](../../content/notes/telemetry-response-and-control-sufficiency.md#hidden-score-and-testing-cost)、[输运采样](../../content/notes/transport-budget-and-conditional-entropy.md#multidimensional-sampling-and-budget) | 到期主控只库内复读，预算优先可得晶体原件，未新增外查。分别仍缺真实独立阶跃/估计score噪声，以及一般生成器或附加硬约束对象；不称外部无成果。 | 2026-12-16，仅相应原数据、明确生成器或硬约束业务对象。 |
| [近似KV生成工作](../../content/notes/approximate-kv-and-generated-work.md)、[有限评分表](../../content/notes/finite-score-tables-and-sequential-verdicts.md) | 到期只库内复评，未新外查。仍缺固定实现/原logs及评分身份、batch/order重执行契约；SamePath不替代这些原测量。 | 2026-12-16，以归属原件及固定执行对象推进。 |
| [跨厂商前向](../../content/notes/certified-summation-and-layout-invariance.md#logical-plan-and-cross-vendor-forward) | B1补数值计划/随机索引/投机提交，明确bal8近似、tier及覆盖子集。当前作者树仅README/图/许可证，未源码/archive/GPU独验。 | 2026-12-16，实际kernel/checkgate/plan manifest/reference archive或明确新GPU/compiler。 |
| SALT / StayPut / Retrobench | SALT已指定deep，有会话准入与寿命预算增量但择优暂缓，原实现/trace未取；另两项仅摘要，不当实测，不否定领域。 | 2026-12-16，SALT原实现/日志/终止信号部署，另两项正文预算或明确工件。 |
| [细胞生物与膜运输](../../content/maps/cell-biology-and-membrane-transport.md) | C首次独立领域，旧讲演两范围与关键图核，整体运输/最小融合/ATP回收分开。未原lipid/content mixing、泄漏、275矩阵或NSF时序干预。 | 2026-12-30，仅原Weber1998方法或NSF时序原件，不以讲演图补缺。 |

C最近三次为嗅觉神经编码、植物光合代谢和首次细胞膜融合，没有连续主题重复，近四次含此前未覆盖领域，独立机会保留。Ostrom已覆盖、Kahneman题录让位新领域，两项筛选均计预算，不推断长期兴趣。12-10压缩冷映射/生态、12-11AF3/交通/CLOCK/PARK、12-14存储/地球/形态、12-15ADMM/恢复/计量及其他排期继续；12-22进化/23免疫/24昼夜/25电化学/28嗅觉/29光合回访保留。无新增真实反馈，不改变永久主题权重。


## 2026-12-10 驱动路径、诊断门槛与拍卖可行性

沿唯一research/batch-2026-12-01与OPEN Draft PR34，basis c1c022a2a5426829f43e093c2efb9208a754ecbd未变，旧27决定逐行保留，本日A1/B1/C1加入后30项均待审。实际10canonical（A3/B5/C2）、6指定范围deep，非6篇全文，40/35/25未精确计时。旧TDC、真实设备与原实验缺口仍开放，研究partial，发布容量与真实阶段见[回执](runs/2026-12-10.md)。

| 问题 / 入口 | 本日推进、障碍或未选原因 | 下次（上海） |
| --- | --- | --- |
| [压缩冷映射](../../content/notes/record-reordering-and-compression-granularity.md) | Huang题录仍v1，限定题名/外链未定位归属冷映射/崩溃/混合更新工件，不证明不存在；未新deep/发现。XM-Sparse真实物理容量旧缺口仅库内复评，未新外查。 | 2026-12-17，仅归属实现/冷恢复原件或真实物理容量推进。 |
| [生态恢复与预警](../../content/notes/ecological-resilience-and-early-warning.md#driver-paths-and-disturbance-units) | A1补2015原方法及SI，双驱动实验和联合现象模型分开；限定日映射20点独立数值核，绝对余量降、比例容限反升。2012 Dryad三成员仍403，未S5或原数据复算。 | 2026-12-17，优先可读2012原数据/2015对应原件与扰动口径，不重复一般机制。 |
| [净内存回收](../../content/notes/hotness-fragmentation-and-net-reclaim.md)、[沙箱共享放置](../../content/notes/lineage-sharing-and-sandbox-placement.md) | 到期库内复评，A预算优先生态可取SI，未新增外查；分别仍缺作者CSV/动态识别搬移成本，以及固定实现/异常恢复/原logs与自由搜索成功证据。不称外部无新成果。 | 2026-12-17，仅上述可归属原件或含完整成本/异常的运行。 |
| [轨迹证据与判决](../../content/notes/trace-evidence-and-diagnostic-verdicts.md) | B1新读确定测量/量级门槛，复核冻结3612行发布分类而非重跑；阈值/模型提示差异、开发集和成稿不由代码强制一致保留。 | 2026-12-17，冻结阈值的留出程序/机器、原trace真值及成稿一致性。 |
| TraCT / Fast Paxos / 低精度最小二乘 / OS压缩 | TraCT指定deep，CXL互斥/可见性/完成与路由差异有增量但择优暂缓；另三项仅摘要，不引算法或性能实测。 | 2026-12-17，明确工件或正文预算再推进，不否定领域。 |
| [拍卖与计算](../../content/notes/descending-clock-auctions-and-feasibility.md) | C首次进入该分支，旧讲演两范围/关键页视觉核；单站阈值、超时可行历史及成本分层。未原机制定理/求解器/超时日志，不宣传最优或量化优势。 | 2026-12-31，以原定理/真实频道和超时工件检验，另核多站所有权。 |

C最近三次为植物光合代谢、细胞膜融合及首次拍卖计算，不连续重复，近四次含此前未覆盖分支，独立探索机会保留；Duflo初筛让位仍计来源。12-11AF3/交通/CLOCK/PARK及评分/读者/原标注/跨权重等、12-14存储/地球/形态、12-15ADMM/恢复/计量、12-16TDC/晶体/TLOE/输运/PIC/BranchCert/SamePath/SALT等既定原件排期继续；12-22进化/23免疫/24昼夜/25电化学/28嗅觉/29光合/30细胞融合均保留。新项不覆盖旧明确追问，不从沉默改长期权重或认可状态。

## 2026-12-11 条件分母、执行覆盖、古谱系与逐层回收

沿唯一research/batch-2026-12-01/OPEN Draft PR34，basis c1c022a2a5426829f43e093c2efb9208a754ecbd经prepare核验未变。旧30决定逐行保留，新增A1/B1/C1/B2后34项待审；未并候选不当已接受知识。12canonical（A4/B5/C2/主控1）/6指定范围deep，各通道2，非6篇全文；40/35/25未精确计时。旧TDC/真实设备/原实验缺口继续，研究partial；本日实际阶段见[回执](runs/2026-12-11.md)。

| 问题 / 入口 | 本日推进、障碍或遗漏原因 | 下一次（上海） |
| --- | --- | --- |
| [AF3条件分母](../../content/notes/numerical-conditioning-and-stability.md#paired-artifact-and-conditional-success) | A1取得R2派生表/R1冻结与900run；研究员/主控分别核全表身份和主线计数。11/300变2/139、另9旧翻转进入161多候选排除组；不是原错误修复。未原mmCIF/重评分/模型或bootstrap。 | 2026-12-18，原坐标、集合级决策/成功规则与留出target。 |
| [交通](../../content/notes/transport-delay-propagation-and-thresholds.md#fold-envelope-and-coverage) | 作者HEAD与1493树未变，指定入口未取原参数/ERA5/图日志；未执行/重估包络，不重复旧表。 | 2026-12-18，仅明确原件触发。 |
| [CLOCK](../../content/notes/clock-ttl-approximation-and-capacity.md) / [PARK](../../content/notes/kv-cache-optimization.md#joint-routing-and-retention) | 题录仍v1，限定检索未定位归属新工件，零新deep/发现；查询未得不证明不存在。 | 2026-12-18，PH/trace/路由原件或实质版本。 |
| [评分保证](../../content/questions/evidence-to-guarantees.md)、[读者拆分](../../content/questions/evaluate-note-splitting.md)、[协同净成本](../../content/questions/web3-caching-evaluation.md)、[跨权重恢复](../../content/notes/kv-cache-mechanism.md#cross-checkpoint-reuse) | 主控到期仅库内复评，未新外查或实验。真实评分合同、目标读者配对、扣完整成本同trace及固定服务恢复原件仍缺；B1不替代这些对象。 | 2026-12-18，仅明确可归属规格/样本/配置/完整场景推进。 |
| [原标注](../../content/notes/claim-scope-and-evidence-synthesis.md#semantic-repair-and-logical-strength) | 主控真实核SmoothScore HEAD仍c77a61e，仅README，未取73原标注/程序，不据此裁定alpha矛盾。 | 2026-12-18，原标注/程序或明确修订。 |
| [公共投机步骤](../../content/notes/speculation-externality-and-request-budgets.md)、[CPU KV准入](../../content/notes/cpu-kv-commit-return-and-admission.md) | 今日只库内到期复评，新B预算选SCW/UnifiedKV，未外查原步骤/profile/释放断连日志；不称外部无进展。 | 2026-12-18，固定原日志/同batch正确性与更新stock。 |
| [SCW执行覆盖](../../content/notes/scw-execution-coverage-and-safety.md) | B1新增执行域、分写中间态和安全/活性/TCB分层。已读固定设计与另一路径顶层声明，未核论文全对象映射或编Lean；不宣称独立证明整个etcd。 | 2026-12-18，精确工作负载→最终定理→假设/可编译目标。 |
| [跨阶段KV池化](../../content/notes/kv-cache-optimization.md#cross-phase-pooling-and-layer-reclaim) | B2新增逐层回收和热缓存容量/访问取舍；同NVLink/指定闭环SLO与并行基线分开，未代码/原logs/GPU。 | 2026-12-18，同栈原件、完整负载及逐请求结果。 |
| ANN / BDRS / 专家tier | 仅摘要择优暂缓，未性能/证明/配置核验，不将摘要数字当独验，也不否定领域。 | 2026-12-18，正文预算或明确工件。 |
| [古DNA与谱系](../../content/maps/molecular-genetics-and-experimental-inference.md#ancient-lineage-branch) | C首次进入该分支。讲演不可取，转Green2010两指定范围；母系/核DNA、D/祖源及2010替代结构分开，Sanger合并值归718正文，S51未读，Table4个体校正另列。未SOM/reads/可见图像或现代综述。 | 2027-01-01，明确SOM/后续古样本/片段长证据；可取对象提前则提前推进。 |

C最近三次为细胞膜融合、拍卖计算和首次古DNA，不连续重复，近四次含新领域，机会保留。12-14存储/跨层/修复/能量/地球/形态、12-15ADMM/恢复/计量、12-16TDC/晶体/TLOE/输运/PIC/BranchCert/SamePath/SALT、12-17压缩冷映射/生态/净回收/共享/TraceAssist等既定回访继续；12-22进化/23免疫/24昼夜/25电化学/28嗅觉/29光合/30细胞膜/31拍卖原件排期保留。11近期研究PR三类33端点只有PR29两旧fsyv评论，原文/updated未变；不从沉默改变认可或长期权重。

发布预览发现12-10唯一q/λ/r公式移入往期details后裸露分隔符，按主控已验证格式仅改该块为独立单行公式；公式含义、历史正文与原运行状态保持。此为已知GitHub渲染问题的最小修复，非重新研究旧发现。

## 2026-12-14 有限终局、任务深度、光泵循环与扩容净服务

复用唯一research/batch-2026-12-01、OPEN Draft PR34，basis c1c022a2a5426829f43e093c2efb9208a754ecbd经prepare核验未变。旧34决定逐行保留，新增A1/B2/C1/B1后38项待审；未并候选不当正式知识。8canonical（A2/B5/C1）/6指定范围deep，各通道2，不是6篇全文；40/35/25未精确计时。TDC作者实现、设备/原实验旧缺口仍在，研究partial；实际整合/审核/构建/交付见[回执](runs/2026-12-14.md)。

| 问题 / 入口 | 本日推进、障碍或遗漏原因 | 下一次（上海） |
| --- | --- | --- |
| [首次重复与完整状态](../../content/notes/repetition-memory-and-plurality-consensus.md#finite-absorption-and-three-probabilities) | A1新算三节点完整80暂态，分条件采纳4/5、第二轮份额20/27与最终.7772495563，均时4.3822504663；两独立精确实现相同。未一般规模/拓扑、作者代码或真实网络。 | 2026-12-21，有明确更大有限对象/原实现再推进，不重复三节点结果。 |
| [TDC作者实现](../../content/questions/greedy-value-improvement.md) | 题录仍v1，限定code/github入口未定位可归属作者实现，不证明不存在；终止/重置/terminal bootstrap审计未执行，零新deep/发现。 | 2026-12-21，可归属对象提前则提前；保留用户原追问。 |
| [存储迁移](../../content/questions/storage-migration-evaluation.md)、[来源](../../content/questions/storage-source-evidence.md)、[跨层](../../content/questions/web3-evaluation-evidence.md) | 主控到期仅库内复评；仍缺Rocksteady固定运行、原多源/冷热计费澄清、完整同语义跨层场景。B1是权重扩容，不替代持久副本/完整Web3证据，本轮未新增外查或故障运行。 | 2026-12-21，明确可归属运行/原文/完整场景。 |
| [GPU直存验收](../../content/notes/kv-cache-optimization.md#application-result-validation)、[剪枝修复](../../content/notes/depth-pruning-and-repair.md) | 今日A优先有限可计算对象，主控仅库内复评。设备deferred-error/完成字节/同请求输出、归属修复实现与完整部署成本仍缺；未新增外查/实机。 | 2026-12-21，仅固定版本设备日志或修复工件。 |
| [投机能量](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy)、[能量归属](../../content/notes/storage-latency-and-slo.md#request-energy-attribution) | 到期库内复评，未新外查或计量运行。prefill起止、热缓存固定背景与原计量日志仍缺；不把容量时长或B1请求达标当能量。 | 2026-12-21，固定同请求原计量/脚本。 |
| [工具收尾](../../content/notes/storage-latency-and-slo.md#batch-completion-and-environment)、[取消回收](../../content/notes/storage-latency-and-slo.md#cancellation-and-reclamation)、[预填传输](../../content/notes/prefill-layer-slicing-and-transport-granularity.md)、[基准选择](../../content/notes/benchmark-fidelity-and-deployment-choice.md) | 主控仅到期库内复评，未新外查；同样本轨迹、原events/修复对照、完整会话计时和冻结receipt仍缺，不称外部无成果。 | 2026-12-21，仅对应原件/明确版本/匹配运行。 |
| [地球物理](../../content/maps/geophysics-and-inverse-evidence.md)、[形态发生](../../content/maps/morphogenesis-and-spatial-dynamics.md)、[电生理](../../content/maps/electrophysiology-and-dynamic-models.md) | 主控实际只库内读地图和缺口，未外查。独立磁年代/跨脊剖面、非线性稳定与实际物质、同速率Fig12原件仍缺。新C不替代这些任务。 | 2026-12-21，仅上述独立原件或固定复算对象推进。 |
| [任务级顺序评估](../../content/notes/adaptive-validation-and-holdout-reuse.md#task-clusters-and-predictable-depth) | B2新增方差单位、每深度条件均值与合法赌注，效率近似另计；HumanEval冻结回放/假设计费、六比较筛选/事后参考保留。未code/新生成。 | 2026-12-21，原code/真实成本/任务漂移与生成依赖。 |
| [扩容与联合服务](../../content/notes/storage-latency-and-slo.md#scale-out-bandwidth-and-joint-success) | B1新增权重未来容量、净达标与撤回窗口；限速小卡测试中Llama比最强+.52pp且TPOT损失，非全请求保证。未code/log/GPU。 | 2026-12-21，原实现/逐请求得失/更宽带大模型。 |
| PicoVMs / NOAH / EdgeEnergyBench | 前两仅题录摘要择优暂缓，回放/隔离、算法/证明未核；后者日期与ID月份不协调，未决不称新发表，均不引性能。 | 2026-12-21，正文预算/正式题录或明确工件。 |
| [原子冷却与涨落](../../content/maps/statistical-physics.md#laser-cooling-branch) | C首次进入原子激光冷却，旧讲演两范围/关键图核；光移转换与光泵耗散分开，多普勒模型限与Sisyphus反冲界分开。未原测温/完整量子理论，不把降温当钟准确。 | 2027-01-04，原铯测温/偏振磁场对照，原件早得则提前。 |

C最近三次为拍卖计算、古DNA和首次原子激光冷却，不连续重复，近四次含此前未覆盖领域，独立机会保留。12-15ADMM/恢复/计量、12-16晶体/TLOE/输运/PIC/BranchCert/SamePath/SALT、12-17压缩冷映射/生态/净回收/共享/TraceAssist、12-18AF3/交通/CLOCK/PARK/SCW/UnifiedKV及其它既定原件继续；TDC本日已额外复评后排12-21，不删除旧追问。12-22进化/23免疫/24昼夜/25电化学/28嗅觉/29光合/30细胞膜/31拍卖/2027-01-01古DNA保留。无新增真实反馈，不由沉默改变认可或长期权重。


## 2026-12-15 可执行原子步、动态精度、空间模块与条件价值

唯一research/batch-2026-12-01、OPEN Draft PR34沿用，prepare核basis c1c022a2a5426829f43e093c2efb9208a754ecbd未变，没有merge或修改主目录/main。旧38决定逐行保留，新增A1/B2/C1/B1后42待审；候选不当正式知识。11canonical（A2/B5/C2/主控2）与6指定范围deep（各通道2），不是6全文，40/35/25未精确计时。旧TDC实现、设备和原实验缺口仍开放，研究partial；审核/生产/交付另见[当日回执](runs/2026-12-15.md)。

| 问题 / 入口 | 本日推进、障碍或遗漏原因 | 下一次（上海） |
| --- | --- | --- |
| [ADMM原子步与先行定理](../../content/notes/two-block-admm-multiplier-step.md#attainment-and-small-step-bridge) | A1首次核Chen/Sun/Toh期刊Theorem4.1(d)及原反例，单位算子/首步restart接上小于1.5。KKT存在不保证子步取得，core区间不扩大；C.1完整逐项解析/Lean和精确端点未完成。 | 2026-12-22，仅完整独立解析桥梁、可编译形式化目标或端点实质新证据。 |
| [恢复积压](../../content/notes/session-cache-pressure-and-metastability.md#cache-recovery-and-session-backlog)、[验证门槛](../../content/notes/kv-cache-mechanism.md#verification-gates) | 主控外核Bursts题录仍v1与Flide0.2.3 release；后者声明舍入/末位变化，未核新版kernel/验证/原logs/GPU，不继承v0.2.1结果。未取得固定模型/输入/恢复边界新增原件。 | 2026-12-22，仅固定恢复原logs或新版同请求概率/内核原件。 |
| [Callo](../../content/notes/kv-cache-optimization.md#invalidated-kv-and-verification)、[选种区间](../../content/notes/epidemic-forecast-interval-validation.md)、[现场故障](../../content/notes/storage-replica-reliability.md#annual-counts-and-repair-risk) | 到期仅库内复评，A预算优先可取ADMM先行证据，未新外查。普通流量门槛/trace、按起报重选重算、退役及短时修复原件仍缺，不称外部无成果。 | 2026-12-22，仅相应可归属运行、可评分样本或短时故障时序。 |
| [计量稳定度](../../content/maps/metrology-and-frequency-stability.md) | 主控库内地图/Allan解释与缺口复评，无匹配公开序列、参考钟贡献、采样间隙与CI对象，未新增外查、仪器或区间复算。 | 2026-12-22，公开序列/参考贡献/采样及估计法齐备再推进。 |
| [数值一致](../../content/notes/certified-summation-and-layout-invariance.md#output-partitions-and-forward-guarantees)、[联合长度](../../content/notes/joint-request-lengths-and-serving-prediction.md) | 主控仅库内到期复评，无新原kernel/配对trace外查；B2指定INT8参照不替代跨厂商或联合长度原测量。 | 2026-12-22，仅明确实现/同responses或固定revision配对trace。 |
| [KV回放](../../content/notes/kv-trace-identity-and-replay-schedule.md)、[储能聚合](../../content/notes/storage-time-aggregation-and-dual-values.md) | 到期仅库内复评，仍缺strict build/原12对logs/258矩阵/引擎joins，以及储能原时序/解/对偶或扩展模型。本轮无外查/重算，不重复旧算术。 | 2026-12-22，仅明确原件、最小事件集合或可核扩展模型。 |
| [动态位宽与外发](../../content/notes/kv-cache-optimization.md#dynamic-precision-and-output-commit) | B2新读位平面回收/延迟验证/固定INT8参照及负载口径，保DV独立运行、池外1GiB和质量负例。未作者代码/原logs/GPU，未扩大逐位一致范围。 | 2026-12-22，固定实现、batch-invariant契约和所有到达输出logs。 |
| [恢复集合的条件价值](../../content/notes/kv-cache-optimization.md#conditional-value-of-recovery-sets) | B1新读依赖闭包/分层定价，完整恢复点互补与替代。单层资源增强竞争界非多rank保证，prefill吞吐非完整交付；未library/trace/设备。 | 2026-12-22，原library/trace或明确小对象独验。 |
| BRACE / MTP acceptance transfer / KVCC | B仅abs/history择优暂缓，未质量预算/配对运行/DSL-runtime正文，不引性能或保证，不否定领域。 | 2026-12-22，正文预算或明确工件。 |
| [空间导航编码](../../content/maps/sensory-neuroscience-and-coding.md#spatial-coding-route) | C首次进入空间分支，2015综述两正式节/图注，成熟网格非唯一前提；重映射因果仍假说。NobelPDF未取、图页CAPTCHA，未原实验/视觉或路径积分/地标/巩固。 | 2027-01-05，独立模块相对操控与位置细胞同录原实验，原件早得提前。 |

C最近三次为古DNA、原子激光冷却和首次空间导航编码，没有连续主题重复，近四次含此前未覆盖分支；复用感觉编码地图不把新问题当旧嗅觉重复，也不强行认定共同机制。12-16晶体/TLOE/输运/PIC/BranchCert/SamePath/SALT、12-17压缩冷映射/生态/净回收/共享/TraceAssist、12-18 AF3/交通/CLOCK/PARK/SCW/UnifiedKV及其他既定原件安排继续；TDC昨已额外复评后12-21，不抹除旧明确追问。12-22进化/23免疫/24昼夜/25电化学/28嗅觉/29光合/30细胞膜/31拍卖、2027-01-01古DNA/01-04冷却保留。无新真实反馈，不从沉默改认可状态或长期主题权重。

## 2026-12-16 光子预算、短周期、西岸回流与缓存能耗

[上一批 42 项](https://github.com/fsyv/fsyv.github.io/blob/b342d7bea21b69e15756e8fa9b07ba126918afae/research/review.md)已随 PR #34 合并。新批次 research/batch-2026-12-16 从核对过的 origin/main 提交 b91a374261c8d4eee4b49116fe3c878bdf4a98e2 起步，原认可字段不变。[本日晨报](../digests/2026-12-16.md)和[新批决定清单](../review.md)提出四项候选。三通道与主控共 11 项去重来源，6 次限定范围深读，详见[来源账本](sources.md)和[当日回执](runs/2026-12-16.md)。

| 问题与入口 | 今天的增量或尚缺的对象 | 上海日期与回访条件 |
| --- | --- | --- |
| [一源与双源](../../content/notes/aperture-shaping-and-resolution-criteria.md#one-versus-two) | A1 实际算两种读出的虚警与漏判、两种光子预算。几何中点固定时对称读出不辨亮度权重。未测仪器误差、连续像素的最佳决策与未知中心。 | 2026-12-23，指定背景、偏轴或未知主源位置模型。 |
| [乘子步长](../../content/notes/two-block-admm-multiplier-step.md#short-polyhedral-cycle) | B1 两路精确运算核十二周期。目标可达最优值而残差不消失。未复证另一组六步轨道，不改变原收敛端点。 | 2026-12-23，六步独立证书或必要维数。原 12-22 的解析桥梁、端点任务仍单列。 |
| [物理海洋学](../../content/maps/fluid-mechanics-and-dynamic-similarity.md#wind-driven-circulation) | C1 首次进入。以西岸强化为独立问题，分清旋转梯度、几何与量纲。只在窄带复核，海面高度图式不一致未用。未核侧向黏性和实海数据。 | 2027-01-06，侧向黏性或同一截面定义下的实测。 |
| [历史增量能耗](../../content/notes/kv-cache-mechanism.md#cached-context-energy) | B2 新读串行固定输出测量。不同回复长度、计量原件及并发归属仍缺，未跑 GPU。 | 2026-12-23，原日志或固定其他条件只变回复长度的试验。 |
| [跨厂商前向](../../content/notes/certified-summation-and-layout-invariance.md#logical-plan-and-cross-vendor-forward)及 SALT | 复核两个作者仓库的默认分支完整树，均与上次相同。仍缺 SamePath 核函数和参考归档、SALT 实现及会话事件，未重做已读原文。 | 2026-12-23，相关代码、验证记录或新版本出现时提前。 |
| [晶体反演](../../content/notes/bragg-diffraction-and-structural-inference.md#paired-data-and-weighted-fit) | 库内复评。原反射与最终商所处处理阶段不同，未取得筛除链或联合协方差，未新外查或重做精修。A 优先有明确探测模型的光学问题。 | 2026-12-23，可归属的同阶段反射、筛除和联合权重。 |
| [遥测充分性](../../content/notes/telemetry-response-and-control-sufficiency.md#hidden-score-and-testing-cost)、[输运采样](../../content/notes/transport-budget-and-conditional-entropy.md#multidimensional-sampling-and-budget) | 库内复评。前者缺独立控制阶跃及估计噪声，后者缺一般生成器或明确硬约束。未新外查或运行。 | 2026-12-23，仅有相应数据或约束对象时继续。 |
| [近似 KV 的生成工作](../../content/notes/approximate-kv-and-generated-work.md)、[有限评分表](../../content/notes/finite-score-tables-and-sequential-verdicts.md#contract-and-generalization) | 库内复评。仍缺配对的原生成与质量日志、分数身份及读序和批量重执行条件。B2 固定回复长度不能解决生成量本身的变化。未新外查。 | 2026-12-23，原实现及执行日志或明确评分契约。 |
| StayPut、Retrobench 和本日 TierSim、Interlace、KVStripe | 旧两项仍缺事件模型和实际负载对照，今天的正文预算优先给 B1、B2。新三项只读摘要与版本，不引用性能。 | 2026-12-23，分配正文阅读或发现对应工件时回访。 |
| [TDC 的明确追问](../../content/questions/greedy-value-improvement.md) | 延续 12-14 的提前回访结果。未取得可归属实现，未查验实际终止、重置和终端价值。今天复核历史评论，未重复旧检索和推导。 | 2026-12-21，出现实现、正式全文或实质新版可提前。 |

C 最近三次为原子激光冷却、空间导航和物理海洋学。今天复用流体地图组织新分支，管流与海流只比较无量纲条件和观测口径。保留 12-17 冷映射、生态、净回收、共享及 TraceAssist，12-18 AF3、交通、CLOCK、PARK、SCW、UnifiedKV 及其余原件回访。12-21、12-22 既定问题不后移。12-22 进化、12-23 免疫、12-24 昼夜、12-25 电化学、12-28 嗅觉、12-29 光合、12-30 膜融合、12-31 拍卖、2027-01-01 古 DNA、01-04 原子冷却、01-05 空间编码的复评日期保留。没有新增明确反馈，不据此调整长期偏好。

## 2026-12-17 分片后的旧值、在线判冷、冰芯时序和时延校准

沿 research/batch-2026-12-16 与 [Draft PR #36](https://github.com/fsyv/fsyv.github.io/pull/36) 继续，基线 b91a374 未变。[晨报](../digests/2026-12-17.md)新增四项，[清单](../review.md)保留昨天四项。两个日期的决定分别记录。[来源账本](sources.md)登记 12 项研究和六次限定深读，原始数据、模型运行与已做的复核见[回执](runs/2026-12-17.md)。

| 问题与入口 | 增量或继续保留的缺口 | 下次复评与条件 |
| --- | --- | --- |
| [分片后的版本](../../content/notes/kv-cache-optimization.md#merged-counts-and-latest-values) | B1 在固定输入下分开权重保证和更新保存。实际分片还可能改变输入，未测错误频率。 | 2026-12-24，核附加版本索引、回查内容的开销，或作者修订。 |
| [在线判冷和净回收](../../content/notes/hotness-fragmentation-and-net-reclaim.md#online-layout-and-control) | A1 从预置布局推进到动态识别、阈值和换出提示。OBASE 固定实现与论文目标不同，Ju 的 CSV 仍未取到。 | 2026-12-24，实验同版脚本、逐窗目标与阈值、缺页及净容量，保留搬移窗口。 |
| [冰芯年代](../../content/maps/geophysics-and-inverse-evidence.md#ice-core-chronology) | C1 首次进入古气候学。区分年龄差、定年误差、混合尺度和峰位。未用实测分布独立确定事件先后。 | 2027-01-07，独立锚点、气龄分布形状和共同误差。 |
| [单点校准](../../content/notes/storage-latency-and-slo.md#single-point-calibration) | B2 比较同引擎逐模型误差和总体误差，另看切换缓存后的容量分配。未隔离软件开关与实际并行数。 | 2026-12-24，同版本日志或固定容量和工作负载的分离对照。 |
| [轨迹判决](../../content/notes/trace-evidence-and-diagnostic-verdicts.md)、[沙箱共享](../../content/notes/lineage-sharing-and-sandbox-placement.md) | TraceAssist 两个仓库默认分支未变。ForkTide 仍未定位可归属的固定实现和原日志。均未重跑。 | 2026-12-24，分别查留出机器与成稿一致性、异常恢复与自由搜索的任务成功记录。 |
| [冷映射](../../content/notes/record-reordering-and-compression-granularity.md)、XM-Sparse | 仅库内复评。OBASE 不能补齐首次加载、崩溃和混合更新。真实物理容量仍缺。优先推进有明确实现的净回收。 | 2026-12-24，仅在可归属的冷映射原件、恢复记录或实际物理配置出现时深入。 |
| [生态预警](../../content/notes/ecological-resilience-and-early-warning.md#driver-paths-and-disturbance-units) | 仅复核旧阅读范围。2012 年数据成员此前受限，2015 年原时序与扰动口径尚未匹配。未重复受阻访问，未新增统计结论。 | 2026-12-24，可读的原序列与明确采样口径。 |
| TraCT、Fast Paxos、低精度最小二乘与 OS 压缩 | 库内复评，TraCT 尚缺可见性及完成事件的实现与负载日志，其余仍只有摘要。有限深读机会给新公告中可验的反例和配置比较。 | 2026-12-24，明确实现、证明或正文预算。 |
| 成像 ADMM、Episod 与 Willow | 新公告初筛，未核通信证明、路由假设与范围维护成本。暂缓不代表否定主题。 | 2026-12-24，取得对应证明、测量和写入成本时复核。 |
| [缓存策略的明确追问](../../content/questions/greedy-value-improvement.md) | 复核既有评论与处理范围，不用今天的缓存摘要结论替代 TDC-Cache 的终止、重置和终端价值审计。 | 2026-12-21，作者实现、正式全文或实质新版可取时提前。 |

C 最近三次为空间导航、物理海洋学和首次进入的古气候学。复用地球物理地图，海底运动与气体混合仅作测量坐标到时间标尺的方法比较。12 月 18 日量子实验、AF3、交通、CLOCK、PARK、SCW、UnifiedKV 和其他原件排期保留。12 月 21 至 23 日既定任务不后移，12 月 22 日进化、23 日免疫、24 日昼夜、25 日电化学、28 日嗅觉、29 日光合、30 日膜融合、31 日拍卖，2027 年 1 月 1 日古 DNA、4 日冷却、5 日空间导航、6 日海流继续按原安排复评。无新增明确意见，不改变长期主题权重。

## 2026-12-18 分页复制、有效试次、强透镜与流式响应

[本日晨报](../digests/2026-12-18.md)沿用 [Draft PR #36](https://github.com/fsyv/fsyv.github.io/pull/36)。基线 b91a374 未变。前两日八项和今日四项按[日期与编号](../review.md)分开处理。三通道共六次限定深读。其余资料的版本与阅读深度见[来源账本](sources.md)，回访的实际范围见[运行记录](runs/2026-12-18.md)。

| 问题 | 今日证据与缺口 | 下次复评及推进条件 |
| --- | --- | --- |
| [分页读取与交付](../../content/notes/storage-placement-and-migration.md#paginated-replication) | B1 从已知的迁移量推进到观测本身要求的最低写入量。允许多余键的首次期限不能替代删除确认或一致快照。 | 2026-12-25，已核结束标志可减少写入，后续比较更紧的读预算、共享快照与明确删除语义。 |
| [事件就绪实验](../../content/notes/bell-local-models-and-event-ready-tests.md#fixed-trial-count) | A1 取得首轮补充材料和逐条记录。核实资格、得分、允许记忆的尾界及停止条款。未独验事前计划和设备在每种历史下的随机性。 | 2026-12-25，优先事前方案、运行记录或独立校准。顺序检验另按路径事件研究。 |
| [强引力透镜](../../content/maps/astronomy-and-observational-inference.md#mass-sheet) | C1 首次进入强透镜时延宇宙学。精确缩放与模拟中的近似拟合分开，保留恒星轨道与质量剖面的混淆。 | 2027-01-08，复评空间分辨的恒星运动学，以及不同透镜样本能否共享分布。 |
| [首块与完成](../../content/notes/storage-latency-and-slo.md#response-chunks-and-completion) | B2 比较同一推理基线的客户端计时。另一次版本对照有空响应，缺逐请求内容和达标的交叉计数。 | 2026-12-25，优先论文第 8 节对应日志、客户端和实际长度，按相同请求核首个有效输出与完整成功。 |
| [缓存学习的明确追问](../../content/questions/greedy-value-improvement.md) | 额外提前回访。TDC-Cache 仍未定位作者实现，正式入口受限。缺终止条件、重置和终端价值代码。 | 保留 2026-12-21 复评，仅沿明确实现、正式全文或实质新版推进。 |
| [联合路由](../../content/sources/paper-park.md#version-boundary)、[CLOCK](../../content/notes/clock-ttl-approximation-and-capacity.md) | PARK 补查到 v2，两版摘要的路由描述与对照组已变。CLOCK 题录仍为 v1。未定位作者提供的同轨迹工件。 | 2026-12-21 优先比较 PARK 两版方法及最强基线。2026-12-25 仅沿新版本或相位型参数和轨迹对应关系回访 CLOCK。 |
| [论断范围与标注](../../content/notes/claim-scope-and-evidence-synthesis.md#semantic-repair-and-logical-strength) | 复查 SmoothScore 作者仓库，仍缺 73 条标注和评分实现。 | 2026-12-25，仅有原始标注、程序或明确修订时再核一致性。 |
| [数值复核](../../content/questions/foundations-validation.md)、[交通延迟](../../content/notes/transport-delay-propagation-and-thresholds.md#fold-envelope-and-coverage) | 仅复评库内缺口。前者缺原坐标与集合级成功规则的留出检验，后者缺原参数、雨场输入和制图记录。未重新评分或重算包络。 | 2026-12-25，有可归属的输入与判定规则再推进。 |
| [评分保证](../../content/questions/evidence-to-guarantees.md)、[执行覆盖](../../content/notes/scw-execution-coverage-and-safety.md)、[协同净成本](../../content/questions/web3-caching-evaluation.md) | 仅复评库内证据。缺实际评分合约、SCW 工作负载与最终定理的完整对应，以及计入通信和更新的同轨迹对照。B1 的读写单位无法代替这些证据。 | 2026-12-25，优先可编译证明目标或有完整成本的实现。 |
| [拆分笔记](../../content/questions/evaluate-note-splitting.md) | 库内尚无目标读者对成对材料的论证重建记录，未做人类阅读研究。 | 2026-12-25，有明确样本和评估条件后再作比较。 |
| [公共投机步骤](../../content/notes/speculation-externality-and-request-budgets.md)、[CPU 准入](../../content/notes/cpu-kv-commit-return-and-admission.md)、[跨权重恢复](../../content/notes/kv-cache-mechanism.md#cross-checkpoint-reuse)、[跨阶段池化](../../content/notes/kv-cache-optimization.md#cross-phase-pooling-and-layer-reclaim) | 仅复评已有解释。缺同批步骤、断连释放日志、固定版本的恢复和池化逐请求证据。B2 只解决另一组计时口径。 | 2026-12-25，优先同栈的逐步和逐请求记录，含批组成与完成条件。 |
| ANN、BDRS、专家分层、本日排程与记忆审计 | 深读预算给了可直接检查的原始数据、数学证明和同基线对照。上述项目本次未核证明、排程重建或原日志。 | 2026-12-25，取得原件或分配正文预算时复评。 |

C 最近三次为物理海洋学、古气候学、强引力透镜时延宇宙学。今天在既有天文学地图增加独立分支。历史速度标尺与透镜仅有参数乘积的代数结构相似。12 月 21–24 日既有排期保留，含 22 日进化、23 日免疫、24 日昼夜节律。25 日电化学、28 日嗅觉、29 日光合、30 日膜融合、31 日拍卖以及 2027 年 1 月 1 日古 DNA、4 日激光冷却、5 日空间导航、6 日海流、7 日冰芯仍按原定日期复评。没有新增明确反馈，不调整长期主题权重。

## 2026-12-21 · 新批次与五项候选

[上一批 #36](https://github.com/fsyv/fsyv.github.io/pull/36) 已合并，原清单保存在[最后一次提交](https://github.com/fsyv/fsyv.github.io/blob/28a3b3997c2b17abe538c7ff41f8b3831bbb556e/research/review.md)。从核对过的 3d9817a 开始新批次。[当天晨报](../digests/2026-12-21.md)与[决定清单](../review.md)采用相同顺序。读到的版本与原件见[来源记录](sources.md)，失败及复算见[当日回执](runs/2026-12-21.md)。

| 方向 | 今日进展与空缺 | 复评日与可推进条件 |
| --- | --- | --- |
| [缓存学习的明确追问](../../content/questions/greedy-value-improvement.md) | 回访预印本、作者目录、期刊和代码入口。仍缺可归属的实现，未核终止条件、重置和终端价值。维持研究中，原有排序解释不重写。 | 2026-12-28，仅沿有作者归属的程序、可比对的正式全文或实质修订推进，有新入口可提前。 |
| [追加词元](../../content/notes/kv-cache-optimization.md#attention-after-append) | B1 补出相同输出下分母误差的可见条件及固定字节上限的对照。Qwen 32K 的在线 RULER 分布偏差增加，同组答对数未变。 | 2026-12-28，核 Qwen 32K 在线 RULER 的配对日志。五条提示占差值 95.6% 的原文分析只覆盖离线对照。 |
| [清理时机](../../content/notes/kv-cache-optimization.md#when-to-edit-cached-history) | B2 把共同费用与保留、改写的差价分开。计价与引擎的缓存常驻条件不同。 | 2026-12-28，找相同到达顺序的重复测量和逐请求逐出记录，区分命中口径。 |
| [建筑声学](../../content/maps/room-acoustics.md) | C1 首次覆盖，比较吸声面积相等时的频带、声源与反射路径。单室重复测点不能替代独立重装或跨房间试验。 | 2027-01-11，复评独立重装与不同几何下的低频反向。 |
| [联合路由](../../content/notes/kv-cache-optimization.md#routing-without-switching) | A1 由两版摘要推进到实际分母、保留参数和回访行为。更换准入和路由仍混合多项因素。 | 2026-12-28，限定固定版本同输入、仅调整出价或保留上限的对照，核完整会话和任务成功。 |
| [首次重复与终局](../../content/notes/repetition-memory-and-plurality-consensus.md#memory-and-conditional-winners) | A2 完成五节点条件胜率，包含同票数、同记忆年龄和同标签边际的比较。未验证一般拓扑。 | 2026-12-28，考察去自环或不等度抽样时的状态合并条件，避免只增加一个规模。 |
| [前缀抖动](../../content/notes/session-cache-pressure-and-metastability.md)和[贡献来源](../../content/maps/knowledge-practice.md) | 新编号扩展与旧作补见只核摘要和题录。深读预算优先可复算的同预算对照和实际成本。 | 2026-12-28，核前者的多副本干预和后者的人工判断审计实例。 |

### 其余到期问题

以下为库内复评，没有据此推断外部没有新证据。有限阅读优先给既有追问、已确认有新版的 PARK 和可独立验证的有限对象。以下各项于 2026-12-28 再评，原件或固定算例提前可得时再推进。

- [迁移](../../content/questions/storage-migration-evaluation.md)、[来源](../../content/questions/storage-source-evidence.md)和[跨层评价](../../content/questions/web3-evaluation-evidence.md)仍分别缺 Rocksteady 的固定版本运行、原多源材料与冷热计费澄清、完整同口径的跨层实验。B2 的输入计费不补足这些缺口。
- [直存](../../content/notes/kv-cache-optimization.md#application-result-validation)与[剪枝](../../content/notes/depth-pruning-and-repair.md)需要同请求的完成字节、延迟错误和输出记录，以及可归属的修复工件和部署代价。未做设备运行。
- [投机能耗](../../content/notes/storage-latency-and-slo.md#accepted-tokens-and-energy)与[请求归属](../../content/notes/storage-latency-and-slo.md#request-energy-attribution)都缺同请求的预填起止、固定背景和量测日志。不能由生成速率推算。
- [收尾](../../content/notes/storage-latency-and-slo.md#batch-completion-and-environment)、[取消](../../content/notes/storage-latency-and-slo.md#cancellation-and-reclamation)、[传输](../../content/notes/prefill-layer-slicing-and-transport-granularity.md)和[部署选择](../../content/notes/benchmark-fidelity-and-deployment-choice.md)仍需对应的同样本收尾轨迹、释放事件、整会话计时和冻结部署明细。
- [任务级评估](../../content/notes/adaptive-validation-and-holdout-reuse.md#task-clusters-and-predictable-depth)与[扩容](../../content/notes/storage-latency-and-slo.md#scale-out-bandwidth-and-joint-success)需要真实成本和生成依赖、原实现和带宽改变时逐请求得失。PicoVMs、NOAH 尚未核回放和证明，EdgeEnergyBench 仍缺能澄清时间差的题录。
- [地球物理](../../content/maps/geophysics-and-inverse-evidence.md)、[形态发生](../../content/maps/morphogenesis-and-spatial-dynamics.md)与[电生理](../../content/maps/electrophysiology-and-dynamic-models.md)分别缺独立磁年代和跨脊剖面、稳定图样与物质测量、相同速率下的图 12 对照。[非线性预测](../../content/maps/nonlinear-dynamics-and-predictability.md)已到三周复评点，高精度积分和步长对照留待固定误差范数与时窗后开展，今天计算预算用于概率终局。

C 最近三次为古气候、强引力透镜时延宇宙学和建筑声学。12 月 22–25 日原有复评保留，包括进化、免疫、昼夜节律、电化学。12 月 28–31 日嗅觉、光合、膜融合、拍卖，2027 年 1 月 1 日古 DNA、4–8 日激光冷却、空间编码、海流、冰芯和强透镜的轮换不变。[历史意见](../feedback/2026-12-21.md)不重复计入新决定。

## 2026-12-22 · 年轮、跨轮恢复、储能损耗与投影梯度

[今日晨报](../digests/2026-12-22.md)沿用 [Draft PR #37](https://github.com/fsyv/fsyv.github.io/pull/37) 的正式批次，基线 3d9817a 未变。[清单](../review.md)保留昨天五项，今天再加五项。实际阅读和未选理由分别见[来源](sources.md)和[当天回执](runs/2026-12-22.md)。

| 方向 | 复评、增量与限制 | 下次复评条件 |
| --- | --- | --- |
| [考古年轮测年](../../content/notes/radiocarbon-calibration-and-age-identifiability.md#annual-event-and-timber) | C1 首次进入遗址活动测年。复算同一工作簿的六圈，与作者表值不同，影响对 1022 年的判断。未运行 OxCal，原有地层先验对照仍开放。 | 2026-12-29 优先追查实际参考列、990 年前输入及误差处理。2027-01-12 复评单树缺轮和木材使用时点。 |
| [跨轮恢复](../../content/notes/session-cache-pressure-and-metastability.md#recovery-obligations) | B1 按同后端回放区分准入记账与释放保护。仍缺固定恢复时点的逐请求积压记录。 | 2026-12-29，找同轨迹逐页收回、回访、重算、完成事件，核全部会话分母。 |
| [单槽选择](../../content/notes/kv-cache-optimization.md#checkpoint-choice-before-arrival) | A2 用两个分支独验下一条请求的条件价值。固定的串行回载成本不含预取和排队。 | 2026-12-29，在固定实现及同请求回放中区分排队、传输重叠与失效。 |
| [储能聚合](../../content/notes/storage-time-aggregation-and-dual-values.md#self-discharge) | A1 通过自放电的扩展模型明确最坏误差。仍缺真实时序与对偶原解。 | 2026-12-29，优先容量受限或出现中间负荷时，检查折损加权量何时仍足够。 |
| [投影梯度](../../content/notes/projected-gradient-same-radius.md) | B2 核单步证明和统一下界的取等例。尚未独立完成多步权重与剩余项推导。 | 2026-12-29，固定同一比较点，核多步剩余项及第二步后的严格改进。 |
| [乘子步长](../../content/notes/two-block-admm-multiplier-step.md) | 复读附录 C.1，局部验算初值截断和残差尾和。未完成整条解析证明、形式化或端点推进。 | 2026-12-29，优先折扣上一致的界及去折扣条件。原 12-23 六步证书或必要维数另行保留。 |
| 暂缓的领域动态 | Caesura、填充位置投机、时变意见只核题录与摘要。上轮 BRACE、MTP 接受率迁移及 KVCC 仍未得到质量预算、配对运行或运行时对应关系的独验。 | 2026-12-29，优先原始排队记录、草稿验证与外发、跨时段影响条件或可读工件。 |

### 其余到期问题

下列项目做了库内复评。深读优先给可直接检验的恢复选择、ADMM 解析条件、近期论文及年表原件。未做新的外查或实测，不能由缺少记录推断外部没有新材料。

- [分支验证](../../content/notes/kv-cache-mechanism.md#verification-gates)、[动态位宽](../../content/notes/kv-cache-optimization.md#dynamic-precision-and-output-commit)、[数值一致](../../content/notes/certified-summation-and-layout-invariance.md)分别缺新版同请求概率、完整输出日志与跨厂商归约实现。2026-12-29 核固定版本和同一输出参照。
- [编辑与验证](../../content/notes/kv-cache-optimization.md#invalidated-kv-and-verification)、[联合长度](../../content/notes/joint-request-lengths-and-serving-prediction.md)和[回放身份](../../content/notes/kv-trace-identity-and-replay-schedule.md)分别缺普通流量门槛、固定边际的配对数据和原矩阵对应引擎事件。B1 的整批时间不能补齐。2026-12-29 按同轨迹重算条件复评。
- [滚动预测](../../content/notes/epidemic-forecast-interval-validation.md)、[现场故障](../../content/notes/storage-replica-reliability.md#annual-counts-and-repair-risk)、[计量稳定度](../../content/maps/metrology-and-frequency-stability.md)仍待各起报时点可用的选种记录、退役和短时修复时序、已知参考贡献及间隙的频率序列。2026-12-29 复评可评分输入。
- [进化与选择](../../content/maps/evolution-and-selection.md)仍缺同时有亲本性状、完整繁殖终点和对应后代性状的公开谱系。2026-12-29 回访贡献分摊和记录完整性。未沿用教学算例代替观测。
- [缓存学习的实现追问](../../content/questions/greedy-value-improvement.md)昨天已回访，暂无新增明确入口。保留 2026-12-28 复评，优先可归属的作者代码或正式全文。未重复解释原有策略排序。

最近三次 C 为强透镜、建筑声学和考古年轮测年。保留 12 月 23–25 日既有排期，包括免疫、昼夜节律和电化学。28–31 日嗅觉、光合、膜融合与拍卖，2027 年 1 月 1 日古 DNA、4–8 日激光冷却、空间编码、海流、冰芯与强透镜，11 日建筑声学按原定回访。[反馈](../feedback/2026-12-22.md)未增加采纳或继续研究意见，未改变长期权重。

## 2026-12-23 · 联合观测、循环轨迹、语音分类、稀疏状态与群体会面

沿用 12 月 21 日的正式批次和基线 3d9817a。[今日晨报](../digests/2026-12-23.md)五项均为候选，[累计清单](../review.md)保留原十项。[反馈](../feedback/2026-12-23.md)没有新决定。

| 方向 | 本次复评及限制 | 下次复评 |
| --- | --- | --- |
| [一源与两源](../../content/notes/aperture-shaping-and-resolution-criteria.md#fixed-unknown-source) | A1 将对轴单源改成固定未知两位置，比较相同光子数下三种读出。连续位置和非正交判决仍开放。 | 2026-12-30 固定间距与入射数，核非正交读出和偏轴代价。 |
| [乘子步长](../../content/notes/two-block-admm-multiplier-step.md#six-step-geometry) | A2 核两版六步数据，推得指定点列界限和另一五维构造。没有证明维数下界。 | 2026-12-30 优先固定其他点列或可验证的更低维限制。12 月 29 日的解析桥梁仍单列。 |
| [实验语音学](../../content/notes/phoneme-labels-and-abx-discrimination.md#voice-onset-time) | C1 回到 11 月 17 日的语音知觉问题，首次进入跨母语的词首起声时间研究。对照分类与找异，只能用个人原始概率及配对次数检验模型。 | 2026-12-30 复评独立标注与重复方向，2027-01-13 复评非语音刺激和语言经历。 |
| [动态稀疏索引](../../content/notes/kv-cache-mechanism.md#sparse-index-and-prefix-reuse) | B2 固定解码器区分读取与回收。缺同解码器联合改动和逐请求配对日志。 | 2026-12-30 查齐四种预填配置及原历史，核有效副本和在途引用。 |
| [群体会面](../../content/notes/group-size-and-opinion-consensus.md) | B1 六人例分开可达与必然，缺部分组别可开会时的长期条件。 | 2026-12-30 先固定一个缺组的会面分布，检查可持久分离的初态。 |

### 到期但未列入晨报的方向

- [跨厂商前向](../../content/notes/certified-summation-and-layout-invariance.md#logical-plan-and-cross-vendor-forward)和 SALT 的默认分支完整目录均未改变，仍缺核函数、验收归档以及准入、退出事件。2026-12-30 复查可归属工件，有可执行版本时提前。
- [历史增量能耗](../../content/notes/kv-cache-mechanism.md#cached-context-energy)需要固定历史后只改变生成长度的计量。[近似状态与生成量](../../content/notes/approximate-kv-and-generated-work.md)另需同题质量与生成日志。FolioKV 的固定输出计时不能回答这两问。2026-12-30 复评原始事件和计量窗口。
- [晶体反演](../../content/notes/bragg-diffraction-and-structural-inference.md#paired-data-and-weighted-fit)仍缺同一处理阶段的反射、筛选与联合权重。[遥测](../../content/notes/telemetry-response-and-control-sufficiency.md#hidden-score-and-testing-cost)缺独立阶跃及估计噪声。[输运采样](../../content/notes/transport-budget-and-conditional-entropy.md#multidimensional-sampling-and-budget)缺可检验的生成器与硬约束。[有限评分表](../../content/notes/finite-score-tables-and-sequential-verdicts.md#contract-and-generalization)缺评分身份和重执行约定。本轮 A 优先有具体算例的两个问题，以上只做库内复评，2026-12-30 按列出的证据要求回访。
- [免疫识别](../../content/maps/immunology-and-recognition.md)只复评历史叙述的证据等级，未取得可独立支持全部概述的原始记录，机制归因保持开放。2026-12-30 复评史料的可追溯性。
- [12 月 9 日和 16 日的资料](sources.md)中，StayPut、Retrobench 仍缺事件与实际工作负载对照，TierSim、Interlace、KVStripe 仍缺留出负载、复制完成事件及布局成本。本轮深读留给有直接对照或定理边界的新稿，未新查这五项正文。2026-12-30 将这组与 CertK、ZipBack、调度界限一起按工件和可核对条件择优复评。
- [缓存学习的明确追问](../../content/questions/greedy-value-improvement.md)沿用 12 月 21 日的版本与公开入口核查，2026-12-28 继续按作者实现或正式全文回访。没有把其他缓存论文当成终止处理证据。

最近三次 C 为建筑声学、考古年轮测年、跨母语起声时间。12 月 24 日至 2027 年 1 月 12 日的其余轮换与回访沿用昨日记录。未因无新评论或单次选题调整长期权重。

## 2026-12-24 · 等待与准入、判决门槛、南极大气化学、版本状态和迟开额度

[本日晨报](../digests/2026-12-24.md)在[批次清单](../review.md)中追加五项，累计二十项均待审。按 12 月 17 日记录和既有轮换复评，保留独立的[反馈](../feedback/2026-12-24.md)、[来源记录](sources.md)和[执行范围](runs/2026-12-24.md)。

| 问题 | 本轮推进与证据缺口 | 下次复评 |
| --- | --- | --- |
| [网关等待](../../content/notes/storage-latency-and-slo.md#waiting-and-pool-energy) | B1 将六窗四组电量与双达标率配对。没有固定回退路径，未隔离派单的单次影响。 | 2026-12-31，核逐窗顺序、真实停止条件、服务达标可比的对照。 |
| [同一轨迹两种问法](../../content/notes/trace-evidence-and-diagnostic-verdicts.md#repeated-verdicts) | A2 读到新对照，核三轮判决与十二份答卷。两条延迟证据的跨措辞差异仍有待解释。 | 2026-12-31，先核 1759 轨迹的两项最大值与窗口，另查固定测量只补判据的对照和留出机器。 |
| [气团回推](../../content/maps/geophysics-and-inverse-evidence.md#air-mass-transport) | C1 首次进入大气化学。匹配终点不能定位沿途反应。错配算例把偏差和时间联系起来。 | 2027-01-14，按独立示踪物、收紧半径和改用不重叠窗复评。 |
| [分片后的版本](../../content/notes/kv-cache-optimization.md#latest-value-information) | A1 给出不可回查的状态下界和保留日志的备选索引。固定类别与到达流，尚未测量实际模型上的错误和访问量。 | 2026-12-31，按作者修订、分片级更新真值或回查日志复评。 |
| [资源占用与迟开](../../content/notes/timestamped-admission-and-prefix-budgets.md#reserving-for-future-arrivals) | B2 核算一次决策最多延迟一个宽作业的信用规则。未核多个释放时钟或按延迟时长收费。 | 2026-12-31，改到达间隔或资源释放条件，查单次决策影响次数。 |

### 其余回访

- [在线判冷](../../content/notes/hotness-fragmentation-and-net-reclaim.md#online-layout-and-control)的 OBASE 提交未变，未新增按实验版本的目标、缺页与净容量证据。Ju 的原表未重取。[单点校准](../../content/notes/storage-latency-and-slo.md#single-point-calibration)定位到作者给出的七行容量记录，尚需匹配关闭缓存时的批量和容量。[沙箱共享](../../content/notes/lineage-sharing-and-sandbox-placement.md)没有定位到可归属的异常恢复或自由搜索工件。2026-12-31 按上述条件回访，出现固定版本可提前。
- [冷映射](../../content/notes/record-reordering-and-compression-granularity.md)、XM-Sparse、TraCT、Fast Paxos、低精度最小二乘、OS 压缩、成像 ADMM、Episod 和 Willow 复核上次阅读范围。缺首次加载与恢复、物理配置、可见性事件、算法证明、路由对照或写入成本。本轮优先逐题证据和可验证的状态下界，未重查这组正文。2026-12-31 连同 Sluice、意见图极限和 ReplayKV 按问题与原件可读性择优。
- [生态预警](../../content/maps/ecology-and-dynamics.md)与[昼夜节律](../../content/maps/chronobiology-and-circadian-clocks.md)本轮只作库内复评。前者仍缺口径对应的时间序列和采样元数据，后者仍需区分行为记录与组织平均的证据范围，未据回顾材料添加机制判断。2026-12-31 复评公开观测记录的可追溯性。
- [历史明确追问](../../content/questions/greedy-value-improvement.md)的数学解释已保留。TDC-Cache 终止、重置与终端价值仍待可归属实现或期刊正文，按 12 月 21 日安排于 2026-12-28 回访，和本日分片问题分别记录。

最近三次 C 是考古年轮、跨母语起声时间和南极大气化学。12 月 25 日电化学，28 日嗅觉，29 日光合，30 日膜融合，31 日拍卖及此后至 1 月 13 日的既定轮换保留。没有根据未回复或单次选题改变长期偏好。

## 2026-12-25 · 分页的读数与写数、逐请求交付、舍入方向、电分析和多项检查

[当天晨报](../digests/2026-12-25.md)为[当前批次](../review.md)增加五项，累计二十五项均待审。结合[原件与版本](sources.md)、[反馈](../feedback/2026-12-25.md)及[运行记录](runs/2026-12-25.md)，按 12 月 18 日的计划复评。

| 问题 | 本日增量与缺口 | 下次复评 |
| --- | --- | --- |
| [分页复制](../../content/notes/storage-placement-and-migration.md#twenty-reads) | A1 在三写约束下给出精确读数。任取游标和同次结束标志不可省。 | 2027-01-01，改成只能向前的游标，或要求确认删除，分开检查可行性。 |
| [服务端首块](../../content/notes/storage-latency-and-slo.md#first-chunk-and-length) | A2 逐条对齐字符数与首块时延，仍缺首段有效内容和实际词元。 | 2027-01-01，优先核逐请求文本、停止原因和实际生成长度。 |
| [键误差](../../content/notes/numerical-conditioning-and-stability.md#key-error-direction) | B1 从两键推导到同范数方向对照和单层精度分配。跨模型存在反向结果。 | 2027-01-01，按相同历史下的逐头误差、真实吞吐与留出任务复评。 |
| [电极面积](../../content/maps/electrochemistry-and-energy-storage.md#electrode-measurement) | C1 首次进入电分析化学。四个均值与单一倍率不符，缺逐支配对。原储能分支仍缺同一电芯组成和固定倍率、温度与截止电压的循环原记录。 | 2027-01-15，找控制 pH 和介质其一的配对曲线，另按同电芯条件回访储能。 |
| [设置检查](../../content/notes/bell-local-models-and-event-ready-tests.md#setting-checks) | A3 精确枚举一行四项的最小值，未找到能验明 245 次目标何时确定的事前记录。 | 2027-01-01，若有事前方案、独立随机源校准或实际停止记录则核实。 |

### 其余到期项

- [明确追问](../../content/questions/greedy-value-improvement.md)仍待 TDC-Cache 可归属作者的实现、正式全文或实质新版本。2026-12-28 复评终止、重置和终端价值。未用今天的服务客户端代替缓存学习实现。
- [论断范围](../../content/notes/claim-scope-and-evidence-synthesis.md)的 SmoothScore 仍未见原始标注。[CLOCK](../../content/notes/clock-ttl-approximation-and-capacity.md)在库内仍缺相位型参数及轨迹对应，未新查版本。2027-01-01 仅按明确修订、实现或原始记录复评。
- [基础模型与负载](../../content/questions/foundations-validation.md)中的数值对照仍缺预先确定的集合级成功规则与独立留出检验。[交通时延](../../content/notes/transport-delay-propagation-and-thresholds.md)缺参数、降雨输入和制图数据。[笔记拆分](../../content/questions/evaluate-note-splitting.md)缺目标读者的成对论证复述。2027-01-01 按原输入、样本与评价口径复评。
- [评分保证](../../content/questions/evidence-to-guarantees.md)和 [SCW](../../content/notes/scw-execution-coverage-and-safety.md)缺合约与完整执行模型的对应。[协同净成本](../../content/questions/web3-caching-evaluation.md)缺同轨迹通信与更新开销。2027-01-01 优先复评可对照的规格与运行记录。
- [公共投机步骤](../../content/notes/speculation-externality-and-request-budgets.md)、[CPU 准入](../../content/notes/cpu-kv-commit-return-and-admission.md)、跨权重恢复与阶段池化仍缺同批次步骤、释放事件和恢复质量对照。ANN、BDRS、专家分层、排程与记忆审计仍需原证明或工作负载记录。本轮限于库内回看，本日预算优先可复算的数据与读取界。2027-01-01 按原件可用性复评。
- [会话缓存压力](../../content/notes/session-cache-pressure-and-metastability.md)的三种回放已读到同计划比较。开放式请求会在上轮结束前出现，不能由此直接提出恢复方法。2027-01-01 将其与 RampMeter 一起复评到达定义、重叠和入场分母。同日按实际证明对象复评两篇梯度下降预印本。

最近三次 C 为跨母语起声时间、南极大气化学、电分析化学。2026-12-28 嗅觉、29 日光合、30 日膜融合、31 日拍卖及其后至 2027-01-14 的轮换保留。未据沉默或一次筛选改变长期偏好。

## 2026-12-28 · 图的奇偶性、服务时限、植物物候、缓存读写与误差敏感性

[本日晨报](../digests/2026-12-28.md)与[累计清单](../review.md)新增五项，未改变旧决定。本日阅读范围和未入选材料见[来源账本](sources.md)。[历史追问](../feedback/2026-12-28.md)按原作者和发现去重。

| 方向 | 本次推进和缺口 | 下一次复评 |
| --- | --- | --- |
| [缓存学习](../../content/questions/greedy-value-improvement.md) | 复查出版、作者与公开实现入口，确认仍只读到 v1。终止、重置、终端价值执行核查为 partial，保持 researching。 | 2027-01-04，仅在可取得正式全文、新版本或作者明确给出的实现时增读。有实质新入口可提前。 |
| [首次重复](../../content/notes/repetition-memory-and-plurality-consensus.md#odd-cycles) | A2 区分固定分组何时够用，以及在哪些图上几乎必然达成一致。奇环证明仅含二元意见，未判断原多数能否取胜。 | 2027-01-04，考察三种意见时同票边能否通过有限步产生，保留同步与邻居抽样。 |
| [前缀抖动](../../content/notes/session-cache-pressure-and-metastability.md#fleet-deadlines) | A1 已核多副本干预。按时限和未完成者计数，缺同会话的等待与换端日志。 | 2027-01-04，优先查原始准入时间、换端和重算量，核每对会话的得失。 |
| [植物物候](../../content/maps/ecology-and-dynamics.md#phenology) | C1 首次覆盖。两个起点和两种速率可以给出相同天数。图 1 数据无法直接确定各组转暖后的速率。 | 2027-01-18，找同品种、同萌芽判据的连续耐寒测量。 |
| [循环写入](../../content/notes/kv-cache-mechanism.md#loop-writes) | B1 在已有缓存有效性条件上增加产生写入时的读取历史。整页计数不能直接换算提速。 | 2027-01-04，核分段切换、批组成与相同缓存预算下的端到端代价。 |
| [追加失真](../../content/notes/kv-cache-optimization.md#paired-online-errors) | A3 已取得 Qwen 32K 在线逐题表。最少三对可翻转，未检验新任务。 | 2027-01-04，优先核独立提示与预先固定的聚合规则，区分配对和来源聚类。 |

### 未入选与其他到期项

[知识实践](../../content/maps/knowledge-practice.md)的 Matrica 只补查筛选与单元格记录的覆盖差异。主题页检索论文给出每题查询消耗与阶段判定，但三种资料的参考事实拆分数量不同。受五项限额约束，先保留可独立核算的现有问题、新领域和具有直接干预的循环写入。2026-12-29 优先复评能否把最终答对与每阶段都有证据分开，缺逐条判断记录时不做配对归因。主题页研究没有测[读者能否重建拆分的论证](../../content/questions/evaluate-note-splitting.md)。末轮梯度下降和稀疏复制头两项于 2027-01-04 按定理假设和读取总量复评。

[嗅觉](../../content/maps/sensory-neuroscience-and-coding.md)本次定位到 Malnic 原论文题录与图 6 线索。没有取得逐细胞重复、阈值和独立行为读出，本轮 C 以新学科为先，2027-01-18 复评原图和读出条件。最近三次 C 为南极大气、电分析化学、植物物候。12 月 29–31 日光合、膜融合、拍卖及其后至 1 月 15 日的既定回访保留。

以下是库内复评。当天外部核查优先给用户追问、能配对的原始表和新领域。对下列事项未宣称外部检索无结果，均于 2027-01-04 复评，有可用原件时提前。

- [改写费用](../../content/notes/kv-cache-optimization.md#when-to-edit-cached-history)仍缺同到达顺序的逐出记录和重复测量。[PARK](../../content/notes/kv-cache-optimization.md#routing-without-switching)仍需固定版本只变更出价或保留上限的会话级对照。A1 的另一套引擎设置不能单独回答这两问。
- [迁移](../../content/questions/storage-migration-evaluation.md)、[来源缺口](../../content/questions/storage-source-evidence.md)、[跨层实验](../../content/questions/web3-evaluation-evidence.md)仍分别需固定实现的写入与回放时序、多源正文和冷热计费澄清、相同口径的端到端结果。
- 直存、剪枝、投机与服务能耗仍缺完成字节与延迟错误、修复工件和部署代价、同请求的预填窗口和背景功率。收尾与取消需跟踪资源释放。传输、部署、任务成本与扩容仍需固定请求集、生成依赖和逐项得失。PicoVMs、NOAH、EdgeEnergyBench 仍待运行、证明或题录澄清。
- 地球物理、形态发生和电生理仍缺独立年代与跨脊剖面、稳定图样对应的物质测量、同速率下的曲线。非线性预测还需要固定误差范数下的高精度步长比较。未以今天的物候学回归替代独立动力学证据。

## 2026-12-29 · 分阶段判决、分组交付、昆虫定向、年轮和储能

[晨报](../digests/2026-12-29.md)与[待审清单](../review.md)新增五项。历史反馈按[两条原始评论](../feedback/2026-12-29.md)去重。研究对象和版本见[当日来源](sources.md#evidence-2026-12-29)。下面的复评日期均用上海时间。

| 方向 | 本次变化与缺口 | 下次复评 |
| --- | --- | --- |
| [主题页的证据](../../content/notes/document-cues-and-semantic-preservation.md#stage-verdicts) | A1 由图 2B 和表 6 把编写首次未过且最终未覆盖的数量限至 49 或 50。图 6 柱高支持 49。逐事实判决须申请，未取得。 | 2027-01-05 优先公开的同一事实跨阶段标签和原段落。保留 01-01 的[读者复述](../../content/questions/evaluate-note-splitting.md)问题。 |
| [检索服务](../../content/notes/storage-latency-and-slo.md#cohort-delivery) | B1 区分最坏计数分配和实际延迟组。窗口抽查补出最大间距条件。 | 2027-01-05 核逐条时刻、参考组及组内未服务数，加入前十段不可覆盖的约束。 |
| [昆虫定向](../../content/maps/sensory-neuroscience-and-coding.md#insect-orientation) | C1 首次进入动物行为学的夜间定向。缺少逐对转角正负，不能独立重建等亮组方向。 | 2027-01-19 找亮点方位与整体梯度分开的干预及逐对转向。 |
| [木材末年](../../content/notes/radiocarbon-calibration-and-age-identifiability.md#missing-reference-years) | A3 补早年值与半单位木样舍入均不足以消除分歧。图 1c 的程序不回答图 2 的实际输入。 | 2027-01-05 仅凭逐年匹配程序、不同参照列或明确勘误推进。保留 01-12 缺轮和使用时点回访。 |
| [容量与中间需求](../../content/notes/storage-time-aggregation-and-dual-values.md#capacity-and-overflow) | A2 已给容量损失公式和中途有负荷时下界可达条件。 | 2027-01-05 优先中途库存越界后的最低成本，或同一时序的原始解与对偶量。 |

### 其余到期项

[多步投影梯度](../../content/notes/projected-gradient-same-radius.md)补查完整步长的严格改进系数，未核 §3.2–3.5 全部权重和剩余项。[乘子步长](../../content/notes/two-block-admm-multiplier-step.md)仍缺折扣参数上一致的估计及去折扣的完整推导。2027-01-05 按原引理复评，保留 12-30 的六步点列问题。B 的跨话题传播和随机梯度步长同在 01-05 按假设复评。

[跨轮恢复](../../content/notes/session-cache-pressure-and-metastability.md#recovery-obligations)与[单槽选择](../../content/notes/kv-cache-optimization.md#checkpoint-choice-before-arrival)重查版本和代码链接，仍缺同一批会话的逐页回收、失效、等待、重算及交付。SluiceKV 的早停和准入对照只到负载分组，未解决这些缺口。2027-01-05 先核留出段选择对单段的依赖和原始事件表。

以下项目是库内复评。当天外查优先核有原始计数、工作簿或可直接推导的问题。缺口只描述现有资料范围，均于 2027-01-05 按所列条件再评。

- Caesura、填充投机、时变意见、BRACE、MTP 迁移、KVCC 仍待排队及外发事件、跨时段影响条件、配对运行或实现参照。分支验证、动态位宽和归约数值一致仍需固定版本、同请求概率和完整输出。编辑、联合长度与回放身份分别缺普通流量门槛、固定边际的配对输入、原矩阵对应的引擎事件。
- [滚动预测](../../content/notes/epidemic-forecast-interval-validation.md)需要逐起报日可见的选种记录。[副本失效](../../content/notes/storage-replica-reliability.md)缺退役与短修时序。[频率稳定度](../../content/maps/metrology-and-frequency-stability.md)缺已知参考贡献与间隙的序列。[进化与选择](../../content/maps/evolution-and-selection.md)还要匹配亲本性状、完整繁殖终点和后代记录。

[光合碳代谢](../../content/maps/biochemistry-and-enzyme-kinetics.md)在本轮三周轮换点复核讲演证据。讲演图的计数与相对储量口径不同，仍缺可归属的逐时计数及重复记录，2027-01-19 再评。最近三次 C 是电分析化学、植物物候、昆虫定向。12-30 膜融合、12-31 拍卖及至 01-18 的既定回访保留。2026-10-28/A1 仍按 01-04 的作者实现条件推进，未重复导入或改变选题权重。

## 2026-12-31 · 两类等待、降水订正、推理准入、入射光量和台站所有权

[本日晨报](../digests/2026-12-31.md)与[累计决定](../review.md)新增五项。12 月 30 日在本批没有独立日报，今天复评两日到期问题，不补写当天运行。按[来源和阅读范围](sources.md#evidence-2026-12-31)区分外查与库内复评。[两条旧意见](../feedback/2026-12-31.md)不重复计入新决定。

| 问题 | 新证据或仍缺的条件 | 下次复评 |
| --- | --- | --- |
| [判决与等待](../../content/notes/trace-evidence-and-diagnostic-verdicts.md#two-wait-maxima) | A1 复核轨迹 1759 的两个起点、局部窗口和整段最大值。没有逐条生成输入。 | 2027-01-07 优先固定同一份测量只加判据的配对，另核留出机器。 |
| [降水观测](../../content/notes/snowfall-adjustment-and-time-scale.md) | C1 首次进入气象仪器的固态降水比较。高风速组的非零值全在第二冬。 | 2027-01-21 独立站点配对风速和雪强，分开漏测与时段错配。 |
| [准入与汇总](../../content/notes/session-cache-pressure-and-metastability.md#final-call-and-task) | B1 复核同一任务内的三项时限，另查不同容量的负载点。缺逐任务记录。 | 2027-01-07 按任务匹配到达、准入、抢占和汇总，核同一计分分母。 |
| [非正交模式](../../content/notes/aperture-shaping-and-resolution-criteria.md#nonorthogonal-modes) | A2 解除两光场正交限制，给出两种光量口径的错率及固定分选器偏移例。 | 2027-01-07 固定两次入射，核位置连续不确定时的读出损失。 |
| [下降时钟](../../content/notes/descending-clock-auctions-and-feasibility.md#common-ownership) | A3 取得原刊，补弱群体保证与多站反例。频道求解器、超时记录和实际竞价影响未核。 | 2027-01-07 只用可归属的实际约束和按步可行性记录推进。 |

### 到期复评

[群体会面](../../content/notes/group-size-and-opinion-consensus.md)核原式与反复会面前提。缺组分布下的限制未由原命题给出。2027-01-06 先固定九人、八对一初态、全体两人组可选，比较少数派可否参加六人会。此次未列为新发现。[乘子步长](../../content/notes/two-block-admm-multiplier-step.md#six-step-geometry)回看两组点列，未取得固定低维的排除证据，保留 01-05 的解析条件复评，01-06 再查低维构造。以下均只按库内已知范围复评。外查优先有原始时间戳、可闭合推导和可核对原刊的项目。

- 01-06 核[起声时间](../../content/notes/phoneme-labels-and-abx-discrimination.md#voice-onset-time)的个人分类和重复方向，保留 01-13 的非语音对照。膜运输仍缺独立于历史讲演的直接证据，免疫识别仍缺对应史料，两者 01-06 复评资料出处。生态预警与昼夜节律 01-07 再核采样时序和组织平均的区分。
- 01-06 复评稀疏索引四种预填组合、历史增量能耗、近似状态与生成量、跨厂商前向和 SALT。分别缺在途引用和有效副本、计量窗口、同题输出质量、验收归档及进出队记录。StayPut、Retrobench、TierSim、Interlace、KVStripe、CertK、ZipBack 和调度界限仍需留出负载、布局与完成事件。晶体反演、遥测、输运采样与有限评分表分别缺联合权重、独立扰动、硬约束下的实际生成器及重执行约定，同日按原件可读性选择。
- 01-07 核网关六窗电量的真实停止条件、分片更新真值和回查量、多个释放时钟的迟开代价。Cardea 未提供这些实验。在线判冷、单点校准与沙箱共享还缺运行配置、关闭缓存的批量记录和异常恢复证据。冷映射、XM-Sparse、TraCT、Fast Paxos、低精度最小二乘、OS 压缩、成像 ADMM、Episod、Willow、Sluice、意见图极限和 ReplayKV 仍待原始加载、故障时序、证明前提或可见成本，未重读正文，同日复评。
- 01-07 按原始输出和步间事件复评 Same Text, Different Cache，另核前缀闭包的离散约束和 DocLayout-MM-RAG 的逐项标签。后者不替代 01-01 的读者复述和 01-05 的主题页逐事实判决。

最近三次 C 为植物物候、昆虫定向和降水观测。既有 01-01 至 01-19 的其他排期保留。2026-10-28/A1 的作者实现仍按 01-04 回访，未用新论文替代。正式问题中的迁移、基础验证、学习和应用评价继续开放。

## 2027-01-01 · 输出上界、时移背景、续页权限和混长分段

[晨报](../digests/2027-01-01.md)新增四项，[累计清单](../review.md)共四十四项。按[本日证据](sources.md#evidence-2027-01-01)区分重新核查、窗口内首次识别和旧文新读。未把轮换计划当作[用户反馈](../feedback/2027-01-01.md)。

| 问题 | 进展和边界 | 下次复评 |
| --- | --- | --- |
| [首块和词元](../../content/notes/storage-latency-and-slo.md#capacity-and-output-length) | A2 从字符交集推进到容量上界。未取得逐条生成序列，版本与端口绑定有条件。 | 2027-01-08 查带请求编号的原文、分词版本和结束标志，分开及时、足量及允许自然结束的目标。 |
| [双台符合](../../content/notes/time-slides-and-coincidence-background.md) | C1 首次进入引力波搜索，复算图 5 的可见频数，区分计数差方差与整段均值误差。 | 2027-01-22 找同版作图输入和归一分母，比较多个门槛下独立时段的尾部。 |
| [分页复制](../../content/notes/storage-placement-and-migration.md#cursor-contracts) | A1 补齐不退游标与页末令牌的最坏读写界。首次允许多余行，未解决删除确认。 | 2027-01-08 将上一页已读任意键和允许重开结合，另分开按键确认缺席与整表快照的要求。 |
| [混长分段](../../content/notes/kv-cache-optimization.md#wavefit-splits) | B1 核逐批调参和整步反转。各模型注意力占比不同，不能从单层直接判用户耗时。 | 2027-01-08 优先同批分段、合并和逐单日志，另核边缘设备驻留量与峰值的计量时刻。 |
| [学习实现](../../content/questions/greedy-value-improvement.md) | 复核 TDC-Cache 版本、期刊摘要和公开代码入口，未取得能核对重置与末步处理的作者程序。 | 保留 2027-01-04 的回访，仅在可归属实现或新版本能提供增量时推进。 |

### 到期项

[原标注](../../content/notes/claim-scope-and-evidence-synthesis.md#semantic-repair-and-logical-strength)和 [CLOCK](../../content/notes/clock-ttl-approximation-and-capacity.md)均回到外部入口。前者仓库仍只有说明，后者未定位相位型参数与轨迹配对。01-08 只查明确修订和可用工件。下列项目限于正式问题、候选笔记和既有账本的复评。今日优先可独立重算的程序记录、游标证明、双台图示和近期推理对照。

- 01-08 复评[键量化](../../content/notes/numerical-conditioning-and-stability.md#key-error-direction)的同一历史逐头误差、留出任务及吞吐。WaveFit 的速度表没有固定这些误差。[设置分布](../../content/notes/bell-local-models-and-event-ready-tests.md#setting-checks)仍缺 245 次目标的事前记录、独立校准和实际停止记录。检验多个门槛与时移重复使用同一批触发是不同问题。
- 01-08 按[基础验证](../../content/questions/foundations-validation.md)的集合级成功标准、[交通](../../content/notes/transport-delay-propagation-and-thresholds.md)的原始降雨和运行图、[笔记拆分](../../content/questions/evaluate-note-splitting.md)的读者配对复述再评。12-29 的主题页事实得分未测读者，01-05 的跨阶段判决另查。
- 01-08 复评[评价保证](../../content/questions/evidence-to-guarantees.md)、[执行覆盖](../../content/notes/scw-execution-coverage-and-safety.md)的规格与完整执行对应，以及[缓存净成本](../../content/questions/web3-caching-evaluation.md)的同轨迹通信和更新开销。具体协议、计费与部署收益均未关闭。
- 01-08 对[投机](../../content/notes/speculation-externality-and-request-budgets.md)、[CPU 准入](../../content/notes/cpu-kv-commit-return-and-admission.md)、跨权重恢复与阶段池化，先找同批步骤、页释放和恢复质量对照。ANN、BDRS、专家分层、排程、记忆审计仍待可检验的证明或工作负载原件，同日按原件可读性选择。
- [会话压力](../../content/notes/session-cache-pressure-and-metastability.md)的回放允许上轮未完就发下轮。RampMeter 仍缺准入前的完整到达分母。今天 Ling 的价值保留模拟按各自容量点比较，不能控制重叠。01-08 优先同到达率的远读、等待与实机对照。优化方面，12-25 两份预印本分别涉及非凸近驻点和自适应步长。今天随机步长末次期望与异步步长独立性均只读摘要。01-08 按证明对象区分维度、查询预算、随机性与工作者分派。
- [古谱系](../../content/maps/molecular-genetics-and-experimental-inference.md#ancient-lineage-branch)的历史来源仍缺对应补充表和可比的后续史料。01-22 复评文献出处及结论范围，未引入新的谱系判断。

最近三次 C 为昆虫定向、固态降水观测和引力波背景。其余 01-04 至 01-21 已定回访保留。所有新理解均待用户审核。
