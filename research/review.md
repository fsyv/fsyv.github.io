# 知识研究待审 · 2026-12-01 起

本批次基于核对过的最新origin/main提交 c1c022a2a5426829f43e093c2efb9208a754ecbd。[上一批PR #33](https://github.com/fsyv/fsyv.github.io/pull/33)于2026-11-30T12:05:11Z合并，原44项及历史决定完整保留在[上一批固定清单](https://github.com/fsyv/fsyv.github.io/blob/67618de2bd59f08cc2e92a1b3da48fd7de1f4fa2/research/review.md)。本页只维护新批次候选，不自动更改旧知识认可字段或推断额外采纳范围。

| 日期 / 发现 | 具体提议与依据 | 知识位置及接受范围 | 决定 |
| --- | --- | --- | --- |
| 2026-12-01/A1 | 近端点下界的全单位圆正性首次独立整数/有理复算，零频因子、主子式与Bernstein区间树分层 | [下界证书](../content/notes/two-block-admm-multiplier-step.md#independent-lower-certificate)及固定数据。建议采纳限定代数复核与解析桥梁的范围；core四段、完整初始化形式化与精确端点仍待验。 | 待审 |
| 2026-12-01/B1 | Unimatch消除部分求和或在共同项上整数合并，anchor消融显示bitwise相同仍可失真 | [输出分区与forward保证](../content/notes/certified-summation-and-layout-invariance.md#output-partitions-and-forward-guarantees)及原文。建议采纳机制与一致/准确分验；不扩成backward、完整optimizer轨迹或任意硬件保证。 | 待审 |
| 2026-12-01/B2 | 相同输入输出边际的配对仍会改变累计驻留，同GPU跨模型服务预测只给平均量误差 | [联合请求长度](../content/notes/joint-request-lengths-and-serving-prediction.md)及ServeCast原表。建议采纳AI token步数例与条件化作者对照；不扩成峰值、跨GPU或保守SLO。 | 待审 |
| 2026-12-01/C1 | 固定亲本—后代映射后，选择重加权与传递改变可抵消；恒等式不自带生成与因果机制 | [选择与传递](../content/notes/selection-covariance-and-transmission.md)、Price两原文及新地图。建议采纳限定分解和AI精确例；真实谱系、有性贡献与群内群间机制仍待验。 | 待审 |

## 每日简报源文件

- [2026-12-01](digests/2026-12-01.md)

## 审核范围

本批次新四项可按日期/编号与文件小节接受、拒绝或暂缓。Flide同轮完全相同前缀的合并只补来源范围，没有增加第五发现，也没有用它替代跨调用恢复的执行缺口。继续研究另行记录，不以提出追问作为采纳。TDC终止、重置和终端价值的明确实现审计仍沿原排期开放。

## 验证

本日独立审核、同提交生产构建与发布由主控实际执行后记录在[12-01回执](state/runs/2026-12-01.md)。本清单不预填未来通过，旧批回执不替代新SHA审核。发布程序直接展开本日完整晨报并组合本清单；本批尚无往期日报，旧批历史由固定清单与PR追溯。
