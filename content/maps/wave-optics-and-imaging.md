---
title: "波动光学与成像：孔径、像强度和分辨判据"
date: 2026-11-25
draft: false
tags: [wave-optics, imaging]
id: "d4eee69a-bce8-4015-8365-f88da804d79e"
kind: map
maturity: developing
endorsement: ai-candidate
---

## Overview

有限孔径怎样把点或窄线展开成衍射图样？为什么两个像之间的谷加深，仍不保证整幅图像更好？这条路径先研究等强独立双线与理想矩形孔径，再把光量、旁瓣和测量条件加入分辨判断。解释与组织为 AI 候选，尚未建立真实仪器的噪声模型。

## Prerequisites

需要波长、相位、复振幅的模平方和小角近似。先理解相干场在孔径内叠加，再区分独立光源的强度相加；两种操作的物理前提不同。若要核对两光子的最小误判率，还需知道投影、特征值和张量积如何表示模式、判决与独立观测。

## Reading

按[孔径遮挡与分辨判据](../notes/aperture-shaping-and-resolution-criteria.md)依次阅读：

1. 从相位和孔径振幅理解单线像的宽度，分开矩形与圆孔的几何常数。
2. 对等强独立双线相加强度，计算名义中心与中点，而不是把“分辨”理解为两像不重叠。
3. 固定外宽和照度，比较中央遮挡后谷、中心光强、总光量和旁瓣的共同变化。
4. 用[一源与两源的判决](../notes/aperture-shaping-and-resolution-criteria.md#one-versus-two)把像强度归一化为落点概率。先看两个位置区间的虚警和漏判，再用振幅内积理解匹配模式与正交模式的分选。
5. 回到[入射光子预算](../notes/aperture-shaping-and-resolution-criteria.md#incident-budget)，将漏失概率纳入平均误判率，检查比较结果是否依赖读出和预算。
6. 把[主源位置改成固定但未知的左右两点之一](../notes/aperture-shaping-and-resolution-criteria.md#fixed-unknown-source)，先辨认单个光子丢失的信息，再比较两个光子的对称读出、左右半轴与模式分选。
7. 将两点拉近，读[模式不正交时的两光子判决](../notes/aperture-shaping-and-resolution-criteria.md#nonorthogonal-modes)，看逐个分选后为什么只需比较正负号。再分别改变[入射与探测的计数方式](../notes/aperture-shaping-and-resolution-criteria.md#two-incident-photons)和[分选器的对准位置](../notes/aperture-shaping-and-resolution-criteria.md#alignment)，区分光量损失与读出损失。

[Rayleigh 原文来源](../sources/rayleigh-optics-resolution-1879.md)保留实际页码、扫描范围和历史判据，不把数字上线日期当原文首发。

## Connections

[晶体结构推断](crystallography-and-structural-inference.md)提供振幅先于强度的前置方法联系；晶体原子间的相干散射不能直接换成两个独立光源的强度叠加。光学像间谷和晶体结构可识别性不是同一个判断。

## Open

两光子算例允许模式重叠，仍需知道两个候选位置，并假定一次观测内主源位置不变。若主源可以在连续范围内移动，完整像素读出和存在对轴误差的模式分选如何识别弱伴星？另一个问题是间距估计的误差怎样随光子数变化，不能用源数判错率直接推断。

[返回主题地图](_index.md)。
