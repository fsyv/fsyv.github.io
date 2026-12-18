---
title: "Gianchandani 等对海盆纵横比与西边界流输运的分析"
date: 2026-12-16
draft: false
tags: [physical-oceanography, fluid-mechanics, similarity]
id: "dee328d3-66b2-499e-9fe6-c14c71ff8c9d"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Kaushal Gianchandani、Hezi Gildor、Nathan Paldor，*On the role of domain aspect ratio in the westward intensification of wind-driven surface ocean circulation*，Ocean Science 17, 351–363，[DOI 10.5194/os-17-351-2021](https://doi.org/10.5194/os-17-351-2021)。2020-09-16 收稿，09-30 开始讨论，2021-01-07 修订，01-12 接受，02-18 发表。

## Evidence

2026-12-16 读取[期刊正文](https://os.copernicus.org/articles/17/351/2021/)的摘要、引言相关部分、第 352–353 页 §2.1 式 (1)–(5) 与图 1 图注，并核对 §4 对内区摩擦项的讨论。式 (1) 之后的流函数和速度标度决定无量纲结果怎样换回实际流量。式 (2)–(4) 描述线性底拖曳下的流函数，式 (5) 只计算海盆中央纬度、自西岸起一个指定相对宽度内的输运。文中纵横比以南北长度除以东西长度。

[跨海盆算例](../notes/western-boundary-currents.md#transport-and-units)用完整式 (4)–(5) 计算并对解析速度做数值积分。§4 讨论的尺度关系不能直接用作跨任意参数的精确倍率。指数和系数也依赖几何，维度还原另有参数因子。例中的参数、数值和单位对照均为 AI 计算。未重做论文的时变模拟，未深入核验 Munk 模型、附录 B 或实海资料。

## Correction

按[期刊 PDF](https://os.copernicus.org/articles/17/351/2021/os-17-351-2021.pdf)第 359 页附录 A 的式 (A1)–(A2) 与[图 A1](https://os.copernicus.org/articles/17/351/2021/os-17-351-2021-f05.png)目视核对。[Stommel 1948](stommel-westward-intensification-1948.md) 第 204 页式 (19) 对南北坐标求导会带出 $\pi/b$ ，其中 $b$ 是原作海盆的南北长度，因此式 (21) 中 $(b/\pi)^2$ 应改为 $b/\pi$ 。

海面高度式 (23) 的修订仍有一处出入。2021 年正文式 (A2) 第二行的括号内出现 $q B e^{Bx}$ ，图 A1 红线修订保留的是 $q e^{Bx}$ 。有量纲的 $B$ 具有逆长度单位，两式不能直接互换。这里保留疑点，不据此计算高度。南北输运由流函数沿东西方向的导数或两端之差确定，不用这条高度公式。
