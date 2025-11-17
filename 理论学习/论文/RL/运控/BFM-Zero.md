论文提出的主要方法包括以下几个关键部分：
### 1. 共享 latent 表示空间
- 作者开发一个 latent 空间（embedding space），把**运动（motions）**、**目标（goals）**、**奖励（rewards）**都投影到这一空间。 [arXiv](https://arxiv.org/abs/2511.04131)
- 通过这个方式，一个单一策略（policy）就能被“提示”（prompted）以执行不同任务：例如运动追踪、目标达成、奖励最大化。
- 关键在于**无监督强化学习**与 **Forward-Backward 模型（FB 模型）**的结合：FB 模型能提供“可解释的、平滑的”latent 表示，用于 whole-body（整身体）运动控制。 [arXiv](https://arxiv.org/abs/2511.04131)

### 2. 技术细节／训练机制

- 使用无监督强化学习：不像传统 RL 那样每个任务都有特定 reward，而是先学习通用“行为技能”或“动作表示”。
- Forward-Backward 模型：一种从当前状态“前向（forward）”预测，将来状态，从将来状态“后向（backward）”预测回当前状态，借此学习 latent 表示的逆向可预测性与可控性。
- 为了真实机器人部署，还加入了：
    - **奖励塑形（reward shaping）**：帮助政策学习合适行为。
    - **域随机化（domain randomization）**：模拟-真实差距（sim-to-real gap）处理中常见手段。
    - **历史依赖的非对称学习（history-dependent asymmetric learning）**：强调过去历史状态对策略的影响，从而提升策略鲁棒性。 这些设计被作者在仿真实验中做了消融（ablation）研究。 [arXiv](https://arxiv.org/abs/2511.04131)

### 3. 任务提示（Prompting）与下游应用
- 得益于这个 latent 空间，策略可以通过“提示”方式被驱动，而非为每个任务专门训练。例如：
    - 零样本（zero-shot）运动追踪（跟随给定动作轨迹）
    - 目标达成（goal reaching）
    - 奖励优化（reward-optimization）
    - 少样本（few-shot）基于优化的方法适配新任务。 [arXiv](https://arxiv.org/abs/2511.04131)
- 在真实机器人（例如 Unitree G1 人形机器人）上部署时，展示了整身体动作技能。
