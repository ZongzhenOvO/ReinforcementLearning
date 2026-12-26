# 强化学习笔记

**眼前奖励更高的动作，长期来看也更好吗？**

这份笔记跟随赵世钰老师的《强化学习的数学原理》，从格子世界里的一个选择出发，用 10 课串起价值评估、策略改进和 Actor-Critic。

[▶ 课程导览](https://www.bilibili.com/video/BV1sd4y167NS/?p=1) · [📖 仓库教材](./books_and_slides/Book-all-in-one.pdf) · [📚 官方课程资料](https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning) · [🧩 两步决策练习](#两步决策练习)

## 学习路线

```mermaid
flowchart LR
    A["01–03 · 基础<br/>衡量策略好坏"] --> B["04 · 动态规划<br/>用模型求解"]
    B --> C["05–07 · 采样<br/>从经验中学习"]
    C --> D["08 · 值函数近似<br/>学会估计价值"]
    C --> E["09 · 策略梯度<br/>直接优化策略"]
    D --> F["10 · Actor-Critic<br/>用价值指导策略"]
    E --> F
    classDef theory fill:#e0edff,stroke:#4775b6,color:#173861
    classDef sample fill:#d9f5ed,stroke:#288673,color:#124a40
    classDef method fill:#efe8ff,stroke:#8464c5,color:#432979
    classDef joint fill:#ffefcd,stroke:#c28520,color:#663b06
    class A,B theory
    class C sample
    class D,E method
    class F joint
```

第一次学建议按 **01 → 10** 顺序看。复习时可以从第 10 课往回看，沿着 Critic 这条线回顾第 8 课的价值估计，沿着 Actor 这条线回顾第 9 课的策略优化。

## 逐课导航

点击分集号可从该课的第一段开始播放。课件对应录课版本，页码从 [PDF](./books_and_slides/Book-all-in-one.pdf) 封面算起，封面为第 1 页。

| 课次与主题 | B 站分集 | 课件 | 教材起始页 | 学完试着回答 |
| :--- | :--- | :---: | ---: | :--- |
| **01** 基本概念 | [P2–3][v1] | [讲义][s1] | 14 | 在格子世界里，状态、动作、奖励和策略各是什么？ |
| **02** 贝尔曼方程 | [P4–8][v2] | [讲义][s2] | 28 | 给定策略，如何用动作价值 $Q^\pi$ 算出状态价值 $V^\pi$？ |
| **03** 贝尔曼最优方程 | [P9–12][v3] | [讲义][s3] | 48 | 为什么求最优价值时，可以把按策略加权平均换成取最大值？ |
| **04** 值迭代与策略迭代 | [P13–15][v4] | [讲义][s4] | 70 | 每轮只做几次策略评估就改进策略，会得到什么算法？ |
| **05** 蒙特卡洛方法 | [P16–21][v5] | [讲义][s5] | 90 | 如何用完整轨迹估计动作价值？为什么还需要 ε-贪心探索？ |
| **06** 随机近似与随机梯度下降 | [P22–28][v6] | [讲义][s6] | 114 | 不保存历史样本，怎样逐步更新均值？步长如何影响更新？ |
| **07** 时序差分方法 | [P29–36][v7] | [讲义][s7] | 138 | 更新动作价值时，Sarsa 和 Q-learning 各用哪个下一步动作？ |
| **08** 值函数近似 | [P37–44][v8] | [讲义][s8] | 164 | 用神经网络代替 Q 表后，DQN 为什么需要经验回放和目标网络？ |
| **09** 策略梯度方法 | [P45–49][v9] | [讲义][s9] | 204 | REINFORCE 如何用一条轨迹的回报调整动作概率？ |
| **10** Actor-Critic 方法 | [P50–54][v10] | [讲义][s10] | 228 | 在 A2C 中，Critic 怎样判断这次动作比平常好多少？Actor 如何利用这个信号？ |

## 两步决策练习

**现在拿 6 分，还是多走一步拿 10 分？** 从起点 S 出发，箭头旁是即时奖励。进入终点后本回合结束。设折扣因子 $\gamma = 0.9$，当前策略在起点等概率选择两条路。

```mermaid
flowchart LR
    S((起点 S)) -->|"走近路 · +6"| G1(["终点"])
    S -->|"走远路 · 0"| A((中间格 A))
    A -->|"前进 · +10"| G2(["终点"])
    classDef start fill:#e0edff,stroke:#4775b6,color:#173861
    classDef step fill:#ffefcd,stroke:#c28520,color:#663b06
    classDef goal fill:#d9f5ed,stroke:#288673,color:#124a40
    class S start
    class A step
    class G1,G2 goal
```

<details>
<summary><b>第 1–4 课</b> · 当前策略值多少分？最优策略呢？</summary>

走近路的回报是 $6$，走远路的回报是 $0 + 0.9 \times 10 = 9$。

- **评价当前策略**时，按两条路被选中的概率加权，得到 $V^\pi(S) = 0.5 \times 6 + 0.5 \times 9 = 7.5$。
- **寻找最优策略**时，选回报较高的远路，得到 $V^\star(S) = \max(6, 9) = 9$。

把折扣因子调到 $0.6$，两条路恰好打平。再调低一点，近路就更划算了。

</details>

<details>
<summary><b>第 5–7 课</b> · 走到 A 时，能马上更新起点的价值吗？</summary>

假设这次走远路，当前估计为 $V(S) = 5$、$V(A) = 8$，学习率为 $0.1$。从同一组初值出发，比较两种更新。

| 方法 | 什么时候更新 S | 更新目标 | 更新后的 V(S) |
| :--- | :--- | :--- | :--- |
| 蒙特卡洛（MC） | 等本回合结束 | 0 + 0.9 × 10 = 9 | 5 + 0.1 × (9 − 5) = **5.4** |
| 一步时序差分 TD(0) | 刚走到 A | 0 + 0.9 × 8 = 7.2 | 5 + 0.1 × (7.2 − 5) = **5.22** |

两种方法都用第 6 课的增量更新思路。区别在于 MC 要等实际回报，TD 可以先用对下一状态的价值估计。

</details>

<details>
<summary><b>第 8–10 课</b> · 如果把地图扩大，怎样学会更常选远路？</summary>

地图大到难以逐格存表时，可以用格子坐标等特征作为输入，让一个函数估计不同位置的价值。

回到起点，假设 Critic 已准确估计当前策略的价值为 $7.5$。远路的优势为 $9 - 7.5 = +1.5$，近路的优势为 $6 - 7.5 = -1.5$。Actor 根据这个信号更新策略，让远路更容易被选中。

可以用[教材配套的格子世界代码](https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/tree/main/Code%20for%20grid%20world)继续练习，改变折扣因子，观察最优路径是否变化。

</details>

[v1]: https://www.bilibili.com/video/BV1sd4y167NS/?p=2
[v2]: https://www.bilibili.com/video/BV1sd4y167NS/?p=4
[v3]: https://www.bilibili.com/video/BV1sd4y167NS/?p=9
[v4]: https://www.bilibili.com/video/BV1sd4y167NS/?p=13
[v5]: https://www.bilibili.com/video/BV1sd4y167NS/?p=16
[v6]: https://www.bilibili.com/video/BV1sd4y167NS/?p=22
[v7]: https://www.bilibili.com/video/BV1sd4y167NS/?p=29
[v8]: https://www.bilibili.com/video/BV1sd4y167NS/?p=37
[v9]: https://www.bilibili.com/video/BV1sd4y167NS/?p=45
[v10]: https://www.bilibili.com/video/BV1sd4y167NS/?p=50
[s1]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L1-basic%20concepts.pdf
[s2]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L2-Bellman%20equation.pdf
[s3]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L3-Bellman%20optimality%20equation.pdf
[s4]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L4-Value%20iteration%20and%20policy%20iteration.pdf
[s5]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L5-MC.pdf
[s6]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L6-Stochastic%20approximation%20and%20stochastic%20gradient%20descent.pdf
[s7]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L7-Temporal-difference%20learning.pdf
[s8]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L8_Value%20function%20approximation.pdf
[s9]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L9_Policy%20gradient.pdf
[s10]: https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning/blob/main/Lecture%20slides/slidesForMyLectureVideos/L10_Actor%20Critic.pdf
