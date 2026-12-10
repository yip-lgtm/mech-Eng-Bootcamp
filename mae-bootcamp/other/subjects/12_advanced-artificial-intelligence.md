# 12 Advanced Artificial Intelligence

**用途 / Purpose:** 12-week bilingual self-study guide for advanced AI methods in mechanical and automation engineering. It is a guided route, not a catalog entry or a claim about an official CUHK course. / 本文件是機械與自動化工程的 12 週雙語自學指南，不是課程目錄，也不宣稱為中大正式課程。

**成果 / Outcomes:** By the end, build and evaluate a small supervised model, an RL controller in simulation, and a constrained language-model interface; report uncertainty, failure cases, and a safe deployment boundary. / 完成後，學習者能建立並評估小型監督式模型、模擬環境 RL 控制器及受約束的語言模型介面，並報告不確定性、失敗案例及安全部署邊界。

## 12-week route

Assume about 4–6 hours per week, Python, basic calculus, linear algebra, and introductory mechanics. MIT 6.S191 lists calculus and linear algebra as prerequisites; Hugging Face describes its RL course as self-paced and suggests 3–4 hours per unit. [1] [2] / 建議每週約 4–6 小時，先備為 Python、微積分、線性代數及基礎力學。MIT 6.S191 列出微積分和線性代數先備；Hugging Face 的 RL 課程則建議每單元約 3–4 小時，並採自定進度。[1] [2]

| Week / 週 | Focus / 主題 | Evidence of learning / 學習證據 |
|---|---|---|
| 1 | AI problem framing, data leakage, train/validation/test splits / 問題定義、資料洩漏與資料切分 | One-page task and data card / 一頁任務與資料卡 |
| 2 | Regression, classification, loss and metrics / 迴歸、分類、損失與指標 | Baseline plus error analysis / 基準模型與誤差分析 |
| 3 | Neural networks, gradients, regularization / 神經網路、梯度、正則化 | Train a small PyTorch model / 訓練小型 PyTorch 模型 |
| 4 | Sequences, attention and Transformer / 序列、注意力與 Transformer | Explain scaled dot-product attention / 解釋縮放點積注意力 |
| 5 | MDPs, returns, Bellman equations / MDP、回報與 Bellman 方程 | Solve a two-state MDP / 解兩狀態 MDP |
| 6 | Tabular Q-learning and exploration / 表格 Q-learning 與探索 | Compare ε-greedy settings / 比較 ε-greedy 設定 |
| 7 | Deep RL: DQN, replay, target network / 深度 RL：DQN、重播與目標網路 | Explain instability controls / 說明穩定化措施 |
| 8 | Policy gradients and PPO / 策略梯度與 PPO | Train and evaluate PPO in a toy task / 在簡單任務訓練及評估 PPO |
| 9 | Robotics simulation, observations and actions / 機械人模擬、觀測與動作 | Specify interface and limits / 定義介面及限制 |
| 10 | Sim-to-real, domain randomization, robustness / 仿真到真機、領域隨機化與穩健性 | Perturb dynamics and measure degradation / 擾動動態並量度退化 |
| 11 | LLMs as tools, retrieval, structured outputs / LLM 工具、檢索與結構化輸出 | Build a read-only maintenance assistant / 建立唯讀維護助理 |
| 12 | Safety, evaluation and capstone / 安全、評估與總專題 | Reproducible report and demo / 可重現報告與示範 |

Suggested free materials include [MIT 6.S191](https://ocw.mit.edu/courses/6-s191-introduction-to-deep-learning-january-iap-2020/), [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course/unit0/introduction), Sutton and Barto's [*Reinforcement Learning: An Introduction*, 2nd ed.](http://incompleteideas.net/book/the-book-2nd.html), [Stable-Baselines3 PPO docs](https://stable-baselines3.readthedocs.io/en/v2.7.1/modules/ppo.html), and the [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1). The Hugging Face course itself reports low-maintenance status and notes that its AI-vs-AI unit and leaderboard are non-functional; use the accessible theory and hands-on instead. [2] / 建議教材包括 MIT 6.S191、Hugging Face Deep RL 課程、Sutton 與 Barto《強化學習：導論》第二版、Stable-Baselines3 PPO 文件及 NIST AI RMF 1.0。Hugging Face 課程頁註明目前低維護，AI 對戰單元和排行榜已不可用；可使用仍開放的理論內容和實作。[2]

## 5 mental models / 五個心智模型

1. **Prediction is not control / 預測不等於控制.** A predictor minimizes a data loss such as mean squared error, while a controller must choose actions under dynamics and constraints. If a 1-step model has error 0.02 m, repeated rollout error can compound; validate closed-loop trajectories, not only one-step accuracy. / 預測器最小化資料損失，例如均方誤差；控制器則須在動態與限制下選擇動作。單步模型誤差 0.02 m 不保證長軌跡準確，必須驗證閉迴路軌跡。

2. **An MDP is a modeling contract / MDP 是建模契約.** Define state, action, transition, reward, and discount before selecting an algorithm. For reward 1 now and 2 next step with γ=0.9, return is 1+0.9×2=2.8. If the state omits velocity, a robot's position-only observation may not be Markov. Sutton and Barto (2018) provide the standard formulation. [3] / 使用演算法前先定義狀態、動作、轉移、回報及折扣。若即時回報為 1、下一步為 2、γ=0.9，折扣回報為 2.8。若狀態漏掉速度，只有位置的機械人觀測可能不滿足 Markov 性質。Sutton 與 Barto（2018）提供標準表述。[3]

3. **Learning is a feedback loop / 學習是回饋迴路.** Policy changes the data distribution that trains the policy. DQN's replay buffer samples prior transitions to reduce sequential correlation; it does not make samples independent in every statistical sense. Mnih et al. (2013) demonstrated deep Q-learning on Atari pixels. [4] / 策略會改變訓練資料分布。DQN 的經驗重播抽取過往轉移以降低連續樣本相關性，但不代表所有樣本在統計上完全獨立。Mnih 等人（2013）以 Atari 畫面示範深度 Q-learning。[4]

4. **Generalization is a distribution claim / 泛化是分布主張.** A test score estimates performance only for the tested sampling regime. For control, report multiple random seeds and perturbed mass, friction, sensor delay, and noise; a mean return alone can hide catastrophic tails. / 測試分數只估計該抽樣條件下的表現。控制任務應報告多個隨機種子及質量、摩擦、感測延遲和雜訊擾動；單一平均回報可能掩蓋嚴重失敗。

5. **Safety is a system property / 安全是系統屬性.** A good model does not guarantee safe actuation. Keep a deterministic safety layer, bounded commands, watchdog, emergency stop, and human review. NIST AI RMF 1.0 (2023) organizes risk work as GOVERN, MAP, MEASURE, MANAGE, with governance cross-cutting. [5] / 模型良好不等於致動安全。須配置確定性的安全層、命令限幅、看門狗、急停及人工覆核。NIST AI RMF 1.0（2023）以 GOVERN、MAP、MEASURE、MANAGE 組織風險工作，治理貫穿其他功能。[5]

## 3 divergent views / 三個根本分歧

1. **Model-free versus model-based RL / 無模型與基於模型的 RL.** Model-free PPO avoids planning with an explicit learned dynamics model, which can simplify optimization, but often consumes many interactions. Model-based control can plan with fewer real trials, but errors in learned dynamics compound during imagined rollouts. Choose by measuring interaction cost, model error, and safety constraints, not by assuming one family always wins. Sutton and Barto (2018) distinguish learning value/policy from learning a model for planning. [3] / 無模型 PPO 不需以明確學得的動態模型規劃，優化流程較直接，但常需大量互動。基於模型的方法可用較少真實試驗規劃，然而想像軌跡會累積動態模型誤差。應依互動成本、模型誤差和安全限制選擇，不預設某一類永遠較佳。Sutton 與 Barto（2018）區分直接學策略／價值與學模型再規劃。[3]

2. **End-to-end policy versus modular robotics / 端到端策略與模組化機械人.** End-to-end policies can learn useful sensor-action mappings but are harder to inspect and may be data-hungry. Modular perception, state estimation, planning, and control expose interfaces and failure modes, but errors can propagate between modules. Compare both on identical held-out disturbances and log intermediate signals. / 端到端策略能學得感測到動作的映射，但較難檢視且可能需要大量資料。模組化感知、狀態估測、規劃及控制容易檢查介面和失效模式，但錯誤可能逐層傳播。以相同保留擾動測試兩者並記錄中間訊號。

3. **Language model as planner versus constrained interface / LLM 作規劃器或受限介面.** A language model can parse operator intent and retrieve procedures; free-form generation is not a reliable source of actuator commands. Prefer typed, validated actions that map to a small allowlist, then check limits in conventional software. Vaswani et al. (2017) introduced Transformer attention for sequence transduction; that architecture alone does not establish factuality or control safety. [6] / 語言模型可解析操作員意圖及檢索程序；自由生成不應直接成為致動命令來源。宜轉成具型別且經驗證的允許清單動作，再由傳統軟體檢查限制。Vaswani 等人（2017）提出用注意力進行序列轉換的 Transformer；架構本身不保證事實正確或控制安全。[6]

## 10 deep questions / 十個深度問題

1. What condition makes a state representation Markov? / 狀態表示須符合甚麼條件才具 Markov 性質？
2. Why can low training loss coexist with poor test performance? / 為何訓練損失低仍可能測試表現差？
3. What does γ=0.99 imply about reward 100 steps away? / γ=0.99 對 100 步後的回報有何影響？
4. Why can replay improve DQN training, and what does it not fix? / 經驗重播如何改善 DQN 訓練，又無法解決甚麼？
5. How does PPO clipping constrain a policy update without guaranteeing monotonic improvement? / PPO clipping 如何限制策略更新，為何不保證單調改善？
6. Which measurement can reveal a sim-to-real gap that average reward misses? / 哪種量測能揭露平均回報看不到的仿真到真機落差？
7. When is domain randomization likely to hurt as well as help? / 領域隨機化何時可能有害？
8. What evidence supports deployment beyond the training distribution? / 需要甚麼證據才能支持超出訓練分布的部署？
9. What must be validated between an LLM tool call and a robot actuator? / LLM 工具呼叫與機械人致動器之間必須驗證甚麼？
10. What is the smallest safe experiment that can falsify your capstone's main claim? / 哪個最小且安全的實驗可推翻總專題的主要主張？

## 5 deep dives / 五個中英深度解析

### 1. Supervised learning and leakage / 監督式學習與洩漏
A random split is invalid when adjacent sensor windows from the same machine appear in both train and test sets. The model can identify machine-specific signatures rather than general dynamics. Group by machine or run, fit preprocessing on training data only, and report the held-out unit score. / 若同一機器相鄰感測視窗同時落入訓練集和測試集，隨機切分便會失效。模型可能辨識機器特徵，而非一般動態。應按機器或運行批次分組，只用訓練資料擬合前處理，並報告保留機台分數。

### 2. Bellman backup / Bellman 備份
For a finite MDP, the optimal action-value relation is $Q^*(s,a)=\sum_{s',r}p(s',r\mid s,a)[r+\gamma\max_{a'}Q^*(s',a')]$. The expectation averages possible next states and rewards. In a deterministic example with reward 1, next value 4, and γ=0.9, target=4.6. A mistaken terminal mask bootstraps beyond the episode and biases this target. / 有限 MDP 的最優動作價值關係如式。期望值對可能的下一狀態與回報取平均。若確定性案例的即時回報為 1、下一狀態價值為 4、γ=0.9，目標為 4.6。終止旗標處理錯誤會跨越回合繼續 bootstrap，造成偏差。

### 3. PPO clipping / PPO 截斷
PPO's clipped surrogate uses probability ratio $r_t(\theta)=\pi_\theta(a_t\mid s_t)/\pi_{\theta_{old}}(a_t\mid s_t)$ and $L^{CLIP}=\mathbb{E}[\min(r_tA_t,\mathrm{clip}(r_t,1-\epsilon,1+\epsilon)A_t)]$. With ε=0.2, ratios outside [0.8,1.2] stop gaining objective advantage in the direction of the clip. This is not a hard constraint on all policy behavior and does not prove safe improvement. Schulman et al. (2017) introduced PPO; SB3 documents defaults including γ=0.99 and clip_range=0.2. [7] [8] / PPO 截斷目標使用機率比與優勢值。ε=0.2 時，比率超出 [0.8,1.2] 後，目標函數不再沿截斷方向增加收益。這不是對所有策略行為的硬限制，也不能證明安全改善。Schulman 等人（2017）提出 PPO；SB3 文件列出 γ=0.99、clip_range=0.2 等預設值。[7] [8]

### 4. Sim-to-real / 仿真到真機
Simulation parameters such as mass, friction, motor saturation, latency, and sensor noise are model assumptions. Randomizing them during training can encourage policies that tolerate variation, but only within the sampled range and simulator's structural fidelity. Measure success and constraint violations across seeded parameter draws before any physical test. / 質量、摩擦、馬達飽和、延遲及感測雜訊都是模擬器假設。訓練時隨機化可能提升對變化的容忍度，但只限抽樣範圍及模擬器結構忠實度。任何實機測試前，先以多個參數種子量度成功率和限制違反次數。

### 5. LLM boundary and risk / LLM 邊界與風險
Treat generated text as untrusted input. A maintenance assistant can retrieve approved manuals and return a schema such as `{"procedure_id":"...","needs_human":true}`. Validate the ID against an allowlist, confirm the machine and revision, and require human authorization before any state-changing operation. NIST's 2023 AI RMF calls for lifecycle risk activities rather than a one-time model score. [5] / 將生成文字視為不可信輸入。維護助理可檢索核准手冊，並回傳如 `{ "procedure_id":"...", "needs_human":true }` 的結構。系統須以允許清單驗證 ID、確認機器與文件版本，並在任何改變設備狀態的操作前要求人員授權。NIST 2023 AI RMF 要求全生命週期風險工作，而非只看一次模型分數。[5]

## 10 worked solutions / 十個完整解題

Each code block is independently executable with Python 3; no external packages are required. / 每段程式均可用 Python 3 獨立執行，不需外部套件。

### 1. Mean squared error / 均方誤差
For targets [1, 3] and predictions [2, 2], MSE=((1−2)²+(3−2)²)/2=1. / 目標值為 [1,3]，預測值為 [2,2]，MSE=1。
```python
y, pred = [1.0, 3.0], [2.0, 2.0]
mse = sum((a-b)**2 for a, b in zip(y, pred)) / len(y)
print(mse)
assert mse == 1.0
```

### 2. Sigmoid and binary cross-entropy / Sigmoid 與二元交叉熵
At logit 0, p=0.5. For positive label y=1, loss=−ln(0.5)=0.6931. / logit 為 0 時 p=0.5；正類標籤的損失為 0.6931。
```python
import math
z, y = 0.0, 1
p = 1 / (1 + math.exp(-z))
loss = -(y*math.log(p) + (1-y)*math.log(1-p))
print(round(p, 4), round(loss, 4))
assert abs(loss - math.log(2)) < 1e-12
```

### 3. Gradient step / 梯度更新
For $L=(w x-y)^2$, gradient is $2(wx-y)x$. With w=0, x=2, y=1 and learning rate 0.1, gradient=−4 and new w=0.4. / 損失梯度為 $2(wx-y)x$。取 w=0、x=2、y=1、學習率 0.1，梯度為 −4，新 w=0.4。
```python
w, x, y, lr = 0.0, 2.0, 1.0, 0.1
grad = 2 * (w*x-y) * x
w -= lr * grad
print(w)
assert abs(w - 0.4) < 1e-12
```

### 4. Discounted return / 折扣回報
Rewards [1,2,3] with γ=0.9 yield 1+1.8+2.43=5.23. / 回報序列 [1,2,3]、γ=0.9，折扣總和為 5.23。
```python
rewards, gamma = [1, 2, 3], 0.9
G = sum((gamma**t)*r for t, r in enumerate(rewards))
print(round(G, 2))
assert abs(G - 5.23) < 1e-12
```

### 5. One Q-learning update / 一次 Q-learning 更新
With Q(s,a)=0, reward=1, terminal=False, max Q(next)=2, α=0.5 and γ=0.9, target=2.8 and updated Q=1.4. / Q=0、回報 1、非終止、下一狀態最大 Q=2、α=0.5、γ=0.9，目標 2.8，更新後 Q=1.4。
```python
q, reward, next_max, alpha, gamma = 0.0, 1.0, 2.0, 0.5, 0.9
terminal = False
target = reward if terminal else reward + gamma*next_max
q_new = q + alpha*(target-q)
print(target, q_new)
assert abs(q_new - 1.4) < 1e-12
```

### 6. ε-greedy action / ε-greedy 動作
With two actions and ε=0.1, a uniform exploration branch selects either action with probability 0.05; exploitation picks the greedy action with probability 0.9, so total probability for the greedy action is 0.95. / 兩個動作、ε=0.1 時，探索分支各以 0.05 選擇；利用分支以 0.9 選最優動作，故最優動作總機率為 0.95。
```python
epsilon, n_actions = 0.1, 2
p_greedy = (1-epsilon) + epsilon/n_actions
p_other = epsilon/n_actions
print(p_greedy, p_other)
assert abs(p_greedy - 0.95) < 1e-12
```

### 7. PPO ratio clipping / PPO 比率截斷
For r=1.3, A=2, ε=0.2, clipped objective term is min(2.6, 1.2×2)=2.4. / r=1.3、A=2、ε=0.2 時，截斷目標項為 min(2.6, 2.4)=2.4。
```python
r, advantage, eps = 1.3, 2.0, 0.2
term = min(r*advantage, max(1-eps, min(1+eps, r))*advantage)
print(term)
assert abs(term - 2.4) < 1e-12
```

### 8. Two-point attention / 兩點注意力
For scalar query q=1, keys [0,1], values [10,20], softmax weights are approximately [0.269,0.731], giving output 17.31. / 標量 query=1、keys=[0,1]、values=[10,20]，softmax 權重約 [0.269,0.731]，輸出約 17.31。
```python
import math
scores = [0.0, 1.0]
e = [math.exp(v) for v in scores]
w = [v/sum(e) for v in e]
out = w[0]*10 + w[1]*20
print([round(v, 3) for v in w], round(out, 2))
assert abs(out - 17.3105857863) < 1e-6
```

### 9. Robust score / 穩健分數
Returns [10, 8, −20] have mean −0.67. The negative run is important; report quantiles and failures, not only the mean. / 回報 [10,8,−20] 的平均為 −0.67。負值回合不可忽略，須同時報告分位數及失敗情況。
```python
returns = sorted([10.0, 8.0, -20.0])
mean = sum(returns)/len(returns)
print(round(mean, 2), returns[0], returns[-1])
assert abs(mean + 2/3) < 1e-12
```

### 10. Safety saturation / 安全限幅
A requested speed of 2.5 m/s with permitted magnitude 1.0 m/s must be clipped to 1.0 m/s before reaching an actuator. / 命令速度 2.5 m/s、允許幅值 1.0 m/s，必須先限幅至 1.0 m/s 才能傳至致動器。
```python
command, limit = 2.5, 1.0
safe_command = max(-limit, min(limit, command))
print(safe_command)
assert safe_command == 1.0
```

## Weekly record and capstone / 每週紀錄與總專題

| Week / 週 | Date / 日期 | Done / 完成 | Artifact or finding / 產物或發現 |
|---|---|---|---|
| 1–4 |  | ☐ | Baseline model, data split rationale, error analysis / 基準模型、切分理由、誤差分析 |
| 5–8 |  | ☐ | MDP specification, RL learning curves over ≥5 seeds / MDP 規格、至少 5 個種子的學習曲線 |
| 9–10 |  | ☐ | Simulated robot task, parameter perturbation results / 模擬機械人任務、參數擾動結果 |
| 11–12 |  | ☐ | LLM read-only interface, risk register, reproducible report / LLM 唯讀介面、風險清單、可重現報告 |

**Capstone / 總專題:** Train a policy for a low-risk simulated mobile robot to reach a waypoint while avoiding obstacles. Compare a hand-coded baseline with PPO across at least five seeds. Perturb robot mass by ±20%, observation noise standard deviation by 0.02 (normalized units), and action delay by one simulation step. Report mean return, success fraction, collision count, and worst-seed outcome. Do not connect a learned policy directly to a physical actuator. Deliver code, environment description, seed list, plots, and a two-page bilingual safety note. / 為低風險模擬移動機械人訓練抵達航點並避障的策略。以至少五個種子比較手寫基準控制器與 PPO。將機器人質量擾動 ±20%、觀測雜訊標準差設為 0.02（正規化單位），並加入一個模擬步的動作延遲。報告平均回報、成功比例、碰撞數及最差種子結果。不得把學得策略直接連接實體致動器。交付程式、環境描述、種子清單、圖表及兩頁雙語安全說明。

## Five course-specific diagrams / 五張本課專屬圖表

### 1. Learning route / 學習路線
```mermaid
flowchart LR
  A[Task and data / 任務與資料] --> B[Supervised baseline / 監督式基準]
  B --> C[MDP specification / MDP 規格]
  C --> D[Tabular RL / 表格式 RL]
  D --> E[Deep RL in simulation / 模擬深度 RL]
  E --> F[Robustness tests / 穩健性測試]
  F --> G[Safety review / 安全審查]
```

### 2. MDP feedback loop / MDP 回饋迴路
```mermaid
flowchart TD
  S[State s_t / 狀態] --> P[Policy distribution / 策略分布]
  P --> A[Action a_t / 動作]
  A --> E[Plant or simulator / 實體或模擬器]
  E --> R[Reward r_t / 回報]
  E --> SN[Next state s_t+1 / 下一狀態]
  SN --> S
  R --> U[Value or policy update / 價值或策略更新]
  U --> P
```

### 3. DQN target construction / DQN 目標值建立
```mermaid
flowchart LR
  T[Transition s,a,r,s',done / 轉移資料] --> M[Replay minibatch / 重播小批次]
  M --> Q[Online action value / 線上動作價值]
  M --> N[Target action value / 目標動作價值]
  N --> Y{Terminal? / 終止?}
  Y -->|Yes| Y1[target = r / 目標 r]
  Y -->|No| Y2[Reward plus discounted next value / 回報加折扣後續價值]
  Q --> L[TD loss / TD 損失]
  Y1 --> L
  Y2 --> L
  L --> G[Gradient update / 梯度更新]
```

### 4. Sim-to-real verification gate / 仿真到真機驗證閘
```mermaid
stateDiagram-v2
  [*] --> SimBaseline
  SimBaseline --> PerturbationTests
  PerturbationTests --> Review: metrics pass / 指標通過
  PerturbationTests --> Revise: failure / 失敗
  Revise --> SimBaseline
  Review --> ShadowMode: approved / 核准
  ShadowMode --> HumanSupervisedTest: bounded test / 限制測試
  HumanSupervisedTest --> Stop: any unsafe event / 任一不安全事件
  HumanSupervisedTest --> [*]: evidence accepted / 證據接受
```

### 5. Constrained LLM-to-robot interface / 受限 LLM 至機械人介面
```mermaid
sequenceDiagram
  actor Operator
  participant LLM as Language model / 語言模型
  participant Validator as Schema and allowlist / 結構與允許清單
  participant Safety as Safety controller / 安全控制器
  participant Robot as Robot / 機械人
  Operator->>LLM: Request / 提出要求
  LLM-->>Validator: Typed intent, no raw actuator command / 型別意圖
  Validator->>Validator: Check schema, ID, range / 檢查格式、ID、範圍
  Validator-->>Operator: Reject or request confirmation / 拒絕或要求確認
  Operator->>Safety: Confirm bounded action / 確認受限動作
  Safety->>Robot: Enforce limits and watchdog / 執行限幅與看門狗
  Robot-->>Operator: Status and fault / 狀態與故障
```

## References

[1]: https://ocw.mit.edu/courses/6-s191-introduction-to-deep-learning-january-iap-2020/ "MIT 6.S191 Introduction to Deep Learning"
[2]: https://huggingface.co/learn/deep-rl-course/unit0/introduction "Hugging Face Deep Reinforcement Learning Course Introduction"
[3]: http://incompleteideas.net/book/the-book-2nd.html "Sutton and Barto, Reinforcement Learning: An Introduction, Second Edition"
[4]: https://arxiv.org/abs/1312.5602 "Mnih et al., Playing Atari with Deep Reinforcement Learning"
[5]: https://doi.org/10.6028/NIST.AI.100-1 "NIST AI Risk Management Framework 1.0"
[6]: https://arxiv.org/abs/1706.03762 "Vaswani et al., Attention Is All You Need"
[7]: https://arxiv.org/abs/1707.06347 "Schulman et al., Proximal Policy Optimization Algorithms"
[8]: https://stable-baselines3.readthedocs.io/en/v2.7.1/modules/ppo.html "Stable-Baselines3 PPO Documentation"

## Assessment rubric / 評核規準

Score each dimension from 0 to 2. A score of 0 means the evidence is absent or invalid. A score of 1 means the evidence exists but has a specific limitation. A score of 2 means the evidence is reproducible and supports the stated conclusion. / 每個維度評 0 至 2 分。0 分代表沒有有效證據；1 分代表有證據但存在明確限制；2 分代表結果可重現，且足以支持所述結論。

| Dimension / 維度 | 0 points / 0 分 | 1 point / 1 分 | 2 points / 2 分 |
|---|---|---|---|
| Task and data / 任務與資料 | Target or split unclear / 目標或切分不明 | Documented, but leakage risk remains / 有文件但仍可能洩漏 | Group split and leakage checks explained / 說明分組切分及洩漏檢查 |
| Baseline / 基準 | No baseline / 沒有基準 | Baseline not comparable / 基準不可比較 | Same observations and test episodes / 使用相同觀測與測試回合 |
| Reproducibility / 可重現性 | No code or seeds / 沒有程式或種子 | Partial setup / 設定不完整 | Code, versions, seeds, and commands recorded / 記錄程式、版本、種子及指令 |
| Evaluation / 評估 | One run or training score only / 只有單次或訓練分數 | Several runs, narrow metrics / 多次執行但指標單一 | At least five seeds plus tail and failure measures / 至少五個種子並報告尾端及失敗指標 |
| Safety boundary / 安全邊界 | Direct uncontrolled actuation / 直接不受控致動 | Limits stated, not tested / 列出限制但未測試 | Limits tested; stop and human authorization defined / 測試限制並定義停止及人工授權 |
| Technical explanation / 技術解釋 | Equations or claims incorrect / 方程或主張錯誤 | Mostly correct, gaps remain / 大致正確但有缺口 | Equations, units, assumptions and limitations explicit / 明確說明方程、單位、假設與限制 |

A passing capstone should score at least 9/12, with no zero in Evaluation or Safety boundary. This is a learning threshold, not a certification or deployment approval. / 總專題至少須得 9/12 分，且「評估」和「安全邊界」不可得 0 分。此門檻只用於學習，不是認證或部署許可。

## Study checks / 學習自檢

Before training / 訓練前：

- State the prediction target or control objective in one sentence. / 用一句話說明預測目標或控制目的。
- Identify the unit of observation and the unit of train/test separation. / 指出觀測單位及訓練／測試分隔單位。
- Name the baseline that would falsify a claimed improvement. / 指出可推翻「有所改善」主張的基準。
- Write down constraints that must never be violated. / 寫下絕不可違反的限制。

During training / 訓練中：

- Save configuration and random seed before starting a run. / 執行前保存設定及隨機種子。
- Track environment steps separately from gradient updates. / 分開記錄環境步數及梯度更新次數。
- Check reward, episode length, and constraint violations. / 檢查回報、回合長度及限制違反次數。
- Stop when a run produces NaN, unbounded action, or simulator failure. / 出現 NaN、無界動作或模擬器故障時停止執行。

Before reporting / 報告前：

- Evaluate on episodes not used to tune hyperparameters. / 使用未用於調參的回合評估。
- Show seed-level results as well as aggregate statistics. / 同時呈現各種子結果及彙總統計。
- Separate measured facts from hypotheses about why a policy works. / 區分量測事實與對策略有效原因的假說。
- State what the result does not establish, especially physical safety. / 說明結果無法證明的事項，尤其是實體安全性。
- Include a command to reproduce each reported result. / 為每項報告結果附上重現指令。
