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

## 每日简报源文件

- [2026-12-02](digests/2026-12-02.md)
- [2026-12-01](digests/2026-12-01.md)

## 审核范围

本批次两日共八项候选可按日期/编号与文件小节接受、拒绝或暂缓。12-01 原四项完整保留，未因新增候选改变其决定或 endorsement。Flide 同轮完全前缀合并仍只属旧来源增量，不替代跨调用恢复；12-02 晶体只读到补充包目录，不列新增精修发现。TDC 终止、重置和终端价值的明确实现审计仍开放。继续研究独立于接受知识。

## 验证

各日独立审核、同提交生产构建与发布由主控据实记录于[12-01回执](state/runs/2026-12-01.md)和[12-02回执](state/runs/2026-12-02.md)。旧回执不替代当前 SHA。发布程序从同一审核提交直接展开最新晨报与本清单，12-01 全文在同一 PR 内按日期展开；上一批历史由固定清单与 PR 追溯。本页不预填本日审核或发布成功。
