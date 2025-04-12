---
tags:
  - "#RL"
doc_type: 
aliases: 
finished: false
creation: 2025-04-07 10:39
---

Stochastic approximation(SA):
- SA 指代一大类随机迭代算法，用于求解寻根问退和优化问题
- 跟很多其他的寻根算法（例如基于梯度的算法）比较，SA的强大之处在于其不需要知道目标函数及其导数。

# Robbins-Monro algorithm
- RM是SA领域的探索工作.
- 著名的随机梯度下降算法是RM算法的一种特殊形式.
- It can be used tio analyze the mean estimation algorithms introduced in the beginning.
## Algorithm description
- 问题表述：假设我们想要求解下列等式：
$$
g(w)=0
$$
where $w=\mathbb{R}$ is the variable to be solved and $g:\mathbb{R}\to \mathbb{R}$ is a function.
很多问题都能转换为寻根问题.

## Illustrative examples
## Convergence analysis

## Application to mean estimation

# Stochastic Gradient Descent

# BGD, MBGD, and SGD

# Summary
