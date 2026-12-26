# Markdown
---

## 定义
Markdown 是一种轻量级标记语言，文件后缀为 .md

## 使用什么软件编写？
推荐使用 VS Code
操作步骤：
1. 打开 VS Code。
2. 点击「文件 → 打开文件夹」。
3. 选择你的 GitHub 本地仓库。
4. 新建一个文件，例如 test.md。
5. 输入 Markdown 内容。
6. 按下 Ctrl + Shift + V 查看预览。
也可以使用 Ctrl + K，随后按 V，打开侧边预览，实现左边编辑、右边实时查看

[VS Code 官方教程](https://code.visualstudio.com/docs/languages/markdown)

## Markdown基础语法

### 标题
使用 # 表示标题，数量越多，标题级别越低
注意： # 和标题文字之间需要有一个空格

### 字体与排版
**加粗**
*斜体*
***加粗斜体***
~~删除线~~(~~)
`行内代码`

排版：两个段落之间建议空一行

### 无序列表
例如：
- 智能体 Agent
- 环境 Environment
- 状态 State
- 动作 Action
- 奖励 Reward
- 策略 Policy

### 有序列表
例如：
1. 初始化策略
2. 与环境交互
3. 获取奖励
4. 更新策略
5. 重复上述过程

### Todo List
- [x] 学习基础概念
- [x] 阅读几篇论文
- [ ] 写代码
- [ ] 做试验

以后每完成一章，就可以将 [ ] 改为 [x]

### 引用
> 这是一段引用，使用 > 可以突出显示某段内容

### 表格
使用 | 分隔不同的列
|算法|中文|是否need Model|
|---|---|:---:|
|VI|值迭代|T|
|PI|策略迭代|T|
|MC|蒙特卡洛|F|
|TD|时序差分|F|

表格还可以控制对齐方式：
|语法 |	含义|
|---|---|
|:---|左对齐|
|:---: |居中对齐|
|---: |右对齐|

### 代码块
使用三个反引号包围代码，并在开头指定编程语言
反引号是"英文输入法"下，键盘左上角 Esc 下方的按键

```python
gamma = 0.9
reward = 1
next_value = 10

value = reward + gamma * next_value

print(value)
```

### 数学公式LaTeX

#### 行内公式
使用一个美元符号 $ 包围公式

$s_t$
$a_t$
$r_{t+1}$


#### 独立公式
使用两个美元符号 $$ 包围公式

例如
$$
V^\pi(s)=\mathbb{E}_\pi[G_t\mid S_t=s]
$$

#### 强化学习常用数学符号速查表
注：转义符 \ 位于Backspace键下方
上标    $x^2$
下标    $s_t$
多字符下标  $s_{t+1}$
策略    $\pi$
折扣因子    $\gamma$
学习率  $\alpha$
探索概率    $\epsilon$
参数    $\theta$
时序差分误差    $\delta_E$
期望    $\mathbb{E}$
概率    $\mathbb{P}$
分数    $\frac{a}{b}$ 
求和    $\sum_{i=1}^{n}$ 
无穷大  $\infty$
最大值  $\max_a$
梯度    $\nabla_\theta$
最优价值函数    $V^*(s)$
近似等于    $\approx$
属于    $\in$
实数集合    $\mathbb{R}$


#### 应用
贝尔曼方程
$$
V^\pi(s)=
\sum_a \pi(a\mid s)
\sum_{s',r}p(s',r\mid s,a)
[r+\gamma V^\pi(s')]
$$

矩阵
$$
P=
\begin{bmatrix}
0.8 & 0.2 \\
0.3 & 0.7 \\
\end{bmatrix}
$$

多行公式推导
$$
\begin{aligned}
V_\pi &= R_\pi+\gamma P_\pi V_\pi \\
(I-\gamma P_\pi)V_\pi & = R_\pi \\
V_\pi &= (I-\gamma P_\pi)^{-1}R_\pi
\end{aligned}
$$

注意：其中 & 表示对齐位置，\\ 表示换行


### 图片与文件链接
#### 插入网页链接
基本语法：
[显示的文字](网址)
注意：[  ]和(  )必须在同一行

例如：
[ZongzhenOvO的强化学习仓库](https://github.com/ZongzhenOvO/ReinforcementLearning)


#### 插入仓库内部文件链接
- [参考教材](../books_and_slides/Book-all-in-one.pdf)
- [我的笔记](./RL_notes.docx)

注意：
./ 当前目录
../ 上一级目录
../../ 上两级目录

利用 Ctrl+H 进行查找与替换


#### 插入图片
图片语法只需要在普通链接前面增加一个感叹号
也就是：![图片说明](图片路径)

首先建立一个image文件夹
插入图片
![贝尔曼方程示意图](../images/bellman.svg)

注意：不要在 GitHub 的 Markdown 中使用带有本地目录的路径


#### 控制图片大小

使用HTML语法
<img src="../images/bellman.svg" width="500" alt="贝尔曼方程示意图">

居中显示：
<p align="center">
  <img src="../images/bellman.svg" width="500" alt="贝尔曼方程示意图">
</p>


### Mermaid 流程图
可以直接通过代码绘制流程图，后续修改起来很方便。

#### 基础流程图
```mermaid
flowchart LR
    A[基本概念] --> B[贝尔曼方程]
    B --> C[贝尔曼最优方程]
    C --> D[值迭代与策略迭代]
```

![常用符号](../images/grammar.png)

再举一个例子：
```mermaid
flowchart LR
    A[智能体 Agent]
    B[环境 Environment]
    A -->|动作 Action| B
    B -->|状态 State 与奖励 Reward| A

    style A fill:#dbeafe,stroke:#2563eb,color:#172554
    style B fill:#dcfce7,stroke:#16a34a,color:#14532d
```

### 美化技巧
#### 折叠内容
适合用来隐藏详细推导、习题答案和大段代码

例如

<details>
<summary>点击展开数学推导</summary>

这里填写详细的数学推导过程

</details>



#### Github提示框

> [!NOTE]
> 这里是补充说明。

> [!TIP]
> 这里是学习技巧。

> [!IMPORTANT]
> 这里是重要知识点。

> [!WARNING]
> 这里是容易出错的地方。

> [!CAUTION]
> 这里是需要特别谨慎处理的内容。


#### 页面内部跳转

假设你写了一篇很长的笔记：
## 目录

- [定义](#定义)


End