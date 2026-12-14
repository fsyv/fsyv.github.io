---
title: "Chen、Sun、Toh：ADMM收敛与子问题可解性"
date: 2026-12-15
draft: false
tags: [optimization, admm, convex-analysis]
id: "4468dd1d-fd25-423b-a243-e5f86755d987"
kind: source
maturity: developing
endorsement: not-applicable
read_status: partial
math: true
---

## Identity

Liang Chen、Defeng Sun、Kim-Chuan Toh，*A note on the convergence of ADMM for linearly constrained convex optimization problems*，*Computational Optimization and Applications* 66 (2017), 327–343；[DOI10.1007/s10589-016-9864-7](https://doi.org/10.1007/s10589-016-9864-7)。期刊版首页记在线日期2016-08-01。2026-12-15为本库近期发现旧资料，不是新发表。

实际读取[大学作者保存的期刊PDF](https://www.polyu.edu.hk/ama/profile/dfsun/files/A%20note%20on%20the%20convergence%20of%20ADMM%20for%20linearly_published.pdf)首页题录、§3 Example3.1印333–336、§4 Proposition4.1与Theorem4.1尤其(d)及相应证明印337–341。PDF为591833字节，SHA256 `6cb48e02c4d3c86b22923ad581e067dbdddda0b1780f33b8aaf35e89ea99e9d4`。DOI工具入口失败，作者期刊版可取；另打开同研究arXiv PDF首页，仅核版本差异，不混用其定理编号。未读全文、未获得可见截图、未运行求解器或形式化证明。

## Evidence

Example3.1说明闭真凸目标和KKT点存在仍不保证ADMM每个子问题取得最小值。将原符号改为  $(a,t),z$ 后，目标是  $\max\{e^{-a}+t,t^2\}+\delta_{[0,\infty)}(z)$ 、约束  $t-z=2$ 。原问题在  $(0,2,0)$ 达到最优值4，但罚参数1、第二块与乘子初值为零时，第一块下确界为  $3/2$ ，只能沿  $a\to\infty$ 逼近。反例归作者，知识页的分段展开与KKT符号核对是AI独立代数核对。

Theorem4.1(d)给出一般线性约束下的迭代收敛条件，含初态有效域、子问题可解性与正定性要求。在[Liu等的像空间规范形式](paper-admm-multiplier-step.md#small-step-followup)中，两个约束算子均取单位矩阵，凸性下界矩阵取零、罚参数归一到1，正定条件因单位矩阵成立。首轮近端输出进入有效域后可重启；因此 $0<\gamma<3/2$ 的固定乘子步长位于该先行定理的黄金比例范围内。该映射针对像空间已定义的轨道，不反推原变量子问题一定有最小点。

## Support-and-limits

支持[原子步取得与小步长桥梁](../notes/two-block-admm-multiplier-step.md#attainment-and-small-step-bridge)，补齐12-08明确尚未补读的先行引用。它不改变core证书只覆盖  $[1.5,1.885]$ 的执行范围，也不证明近端点完整解析桥梁、精确统一端点或最优调参。没有重新运行原论文实验，未复制全文。
