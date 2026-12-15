---
title: "东西两岸风力相同，为什么强回流挤在西岸？"
date: 2026-12-16
draft: false
tags: [physical-oceanography, fluid-mechanics, circulation]
id: "6da13b46-023e-4a20-8eb6-2bdb26ac9942"
kind: note
maturity: developing
endorsement: ai-candidate
math: true
---

**判断归属为 AI 候选。** [Stommel 1948 年的三个算例](../sources/stommel-westward-intensification-1948.md)解释回流的位置。[Gianchandani、Gildor 与 Paldor 2021 年的无量纲分析](../sources/gianchandani-basin-aspect-ratio-2021.md)给出指定截面的输运。以下用统一符号说明两种比较，弱摩擦近似的推演和跨海盆数字是依据原式所做的 AI 推导。

## Symmetry-and-rotation

设一个平底矩形海盆，东西长 $L_x$ ，南北长 $L_y$ ，密度 $\rho_0$ 与水深 $H_0$ 均匀。向东为 $x$ 正向，向北为 $y$ 正向，西南角为原点。海面风应力只有东西分量 $\tau_x=-\tau_0\cos(\pi y/L_y)$ ，同一纬度的东西两端受力完全相同。为什么水在西岸形成向北的急流，盆内大部区域却缓缓向南？

Stommel 固定海盆、风应力和线性底摩擦，只改变旋转。无旋转时流线左右对称。把科里奥利参数设为非零常数时，海面高度可以改变，流线仍与第一种情形相同。只有让该参数随纬度向北增加，图 5 中的流线才在西侧聚集。“西岸强化”说的是急流所在的位置，急流本身主要沿岸运动。

在这个稳态、线性、海面起伏很小的模型里，东西速度 $u$ 与南北速度 $v$ 近似满足 $u_x+v_y=0$ ，下标表示偏导数。把科里奥利参数写作 $f=f_0+\beta y$ ，其中 $\beta$ 是向北的变化率。对两个方向的动量方程交叉求导并相减，海面高度的混合偏导相消。旋转的贡献留下

$$
(fu)_x+(fv)_y=f(u_x+v_y)+\beta v=\beta v .
$$

所以均匀旋转对这条环流方程没有贡献。为看清余项怎样选择岸边，令流函数 $\psi$ 满足 $u=\psi_y,\ v=-\psi_x$ 。它的等值线是流线，不穿岸条件使封闭岸线上的 $\psi$ 为同一常数，取为零。按 2021 年论文式 (1)，若底拖曳力与速度成正比、摩擦率为 $r>0$ ，则

$$
r(\psi_{xx}+\psi_{yy})+\beta\psi_x
=\frac{\pi\tau_0}{\rho_0H_0 L_y}\sin(\pi y/L_y).
$$

当 $\beta=0$ 时，东西镜像 $x\mapsto L_x-x$ 不改变方程与边界条件。镜像解与原解之差满足零边界的拉普拉斯方程，只能为零。若 $\beta>0$ ，一阶导数项在镜像下变号，东西对称的约束便消失。但要说明是哪一侧出现急流，还须看边界修正沿哪个方向衰减。

## Western-layer

取 $\beta>0$ ，用 $X=x/L_x,\ Y=y/L_y$ 表示相对位置。海盆纵横比为 $\delta=L_y/L_x$ ，相对摩擦尺度为 $\epsilon=r/(\beta L_x)$ 。用 $\Psi_0=\pi\tau_0 L_x/(\rho_0 H_0\beta L_y)$ 将流函数写成 $\psi=\Psi_0\Psi$ ，得到

$$
\epsilon\Psi_{XX}+\frac{\epsilon}{\delta^2}\Psi_{YY}+\Psi_X=\sin(\pi Y).
$$

这里的无量纲化使用了 $\beta$ 作除数，无旋转和均匀旋转的情形要回到上面的有量纲方程。即使 $\epsilon$ 很小，若 $\delta^2$ 与它同阶，南北二阶项在内区仍可能重要。

先固定 $\delta>0$ 再让 $\epsilon$ 趋近零。在远离岸边且变化平缓的内区，一阶近似给出 $\Psi_X\approx\sin(\pi Y)$ 。这个坡度使 $v$ 向南，同一纬度的直线却无法同时在两端取零。要在窄带内补上差额，东西二阶导数必须足够大，使摩擦重新进入平衡。此时边界修正 $h$ 的主要关系为 $\epsilon h''+h'=0$ ，非恒定部分正比于 $\exp(-X/\epsilon)$ 。它从西岸向内衰减，从东岸向内却会增长。

因此内区解取东岸值为零，再补西岸急弯，得到近似流函数

$$
\Psi(X,Y)\approx\big[X-1+\exp(-X/\epsilon)\big]\sin(\pi Y).
$$

靠近西岸，指数项的导数为负且绝对值很大，使 $\Psi_X$ 变负，水向北返。两岸流函数相等，意味着跨越整个海盆的同纬截面上南北净流量为零。狭窄的回流须补偿宽广内区的南流，因此速度更快。衰减长度约为 $L_x\epsilon=r/\beta$ ，它只描述指数项的变化尺度，不能据此把全部北向流量截在一倍衰减长度之内。

## Transport-and-units

回流的位置已经确定，若要比较海盆之间送回多少水，还要指定积分区间和单位。2021 年论文 §2.1 用 $\Psi_0/L_y$ 作速度单位，无量纲南北速度为 $V=-\delta\Psi_X$ 。式 (5) 的无量纲输运只计海盆中央纬度、西岸起宽 $\epsilon$ 的窄带。将该带的南北速度积分，得到

$$
\mathrm{Tr}=\int_0^\epsilon V(X,1/2)\,dX=-\delta\Psi(\epsilon,1/2).
$$

为复算这个指标，不再把内区的二阶项略去。将 $\Psi$ 分离为东西方向的函数 $G(X)$ 乘 $\sin(\pi Y)$ 。代入上面的无量纲方程，得到 $\epsilon G''+G'-\epsilon\pi^2G/\delta^2=1$ 。齐次方程的两个特征根为

$$
A,B=\frac{-1\pm\sqrt{1+4\pi^2\epsilon^2/\delta^2}}{2\epsilon},
$$

其中 $A$ 取加号， $B$ 取减号。原文式 (4) 的东西方向因子是 $\delta^2(pe^{AX}+qe^{BX}-1)/(\epsilon\pi^2)$ 。两端为零给出 $p=(1-e^B)/(e^A-e^B)$ 与 $q=1-p$ 。因此

$$
\mathrm{Tr}=\frac{\delta^3}{\epsilon\pi^2}\big[1-pe^{A\epsilon}-qe^{B\epsilon}\big].
$$

固定 $\epsilon=0.01$ ，代入两种纵横比，再把同一解析解求导，对速度作 800 等分的复合 Simpson 积分，两种算法得到相同的下表数值。另列出南北速度首次换号的位置，说明积分没有覆盖全部北向流。

| 南北长度 / 东西长度 | 方括号内的值 | 无量纲输运 | 速度首次换号的 $X$ |
| ---: | ---: | ---: | ---: |
| 0.5 | 0.203333 | 0.257524 | 0.047746 |
| 1 | 0.058492 | 0.592652 | 0.046467 |

纵横比加倍，式首的三次幂增至八倍，但方括号也在变，无量纲输运只增至约 2.30 倍。若比较实际体积流量 $Q$ ，还要乘上水深、横向长度单位和速度单位：

$$
Q=H_0 L_x\frac{\Psi_0}{L_y}\mathrm{Tr}
=\frac{\pi\tau_0}{\rho_0\beta}\frac{\mathrm{Tr}}{\delta^2}.
$$

固定 $L_x,H_0,\rho_0,\beta,r,\tau_0$ ，仅将 $L_y$ 加倍，两次积分带的实际宽度相同。相同振幅的余弦风型沿南北方向拉长，风应力旋度的幅度减半，速度单位降为四分之一。按立方米每秒计，窄带流量于是变为原来的 $2.301347/4\approx0.575337$ 。这组对照保留归一化风型，改变了实际风应力梯度。不能将其解释为风应力旋度相同条件下的纯几何效果。

## Links

[流体力学地图](../maps/fluid-mechanics-and-dynamic-similarity.md#wind-driven-circulation)将旋转海盆与[管流水实验的相似参数](reynolds-similarity-and-transition.md#similarity-parameter)并列。两者都要明确几何、边界、外力和测量单位。这里的相对摩擦尺度来自线性底拖曳和科里奥利参数梯度，与管流雷诺数的物理含义不同。线性稳态解也没有给出湍流转变阈值。

真实海盆的海岸、分层、横向混合和涡旋都可能改变回流结构。要用观测检验这个算例，需要一致的风强迫、积分截面和深度范围，并明确区分窄带输运与整条边界流的体积流量。
