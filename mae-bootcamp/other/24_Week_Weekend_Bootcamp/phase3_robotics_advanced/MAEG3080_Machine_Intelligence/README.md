# MAEG3080 Fundamentals of Machine Intelligence

**Phase 3 · Robotics advanced · Course guide / 課程指南**

This guide connects machine-learning fundamentals to robot perception, manipulation and warehouse decisions. The linked course list names MAEG3080 as *Fundamentals of Machine Intelligence*; consult the current CUHK syllabus for term-specific teaching and assessment details. [1]

本指南把機器學習基礎連接到機械人感知、操作與倉庫決策。連結課程清單列出 MAEG3080 正式名稱為 *Fundamentals of Machine Intelligence*；學期授課和評核細節請查閱 CUHK 當年度 syllabus。[1]

## Learning outcomes / 學習成果

By completing this guide, you can formalize supervised, unsupervised and reinforcement-learning problems; select representations and evaluation metrics; explain generalization and data leakage; compute MDP returns and Q-learning updates; compare imitation, model-based and model-free methods; and design a guarded sim-to-real evaluation.

完成本指南後，你能形式化監督式、非監督式與強化學習問題，選擇表徵和評估指標，解釋泛化與資料洩漏，計算 MDP 回報及 Q-learning 更新，比較模仿式、基於模型與無模型方法，並設計有防護的 sim-to-real 評估。

## 5 mental models (5MM) / 五個核心心智模型

### 1. Representation is a task-dependent information bottleneck / 表徵是依任務而定的資訊瓶頸

A robot observes images, joint readings and force. A feature map \\(\\phi(o)\\) is useful when it preserves task-relevant information. For binary grasp success, object-centre coordinates may suffice; collision avoidance also needs obstacle geometry. The data-processing inequality gives \\(I(Y;\\phi(O))\\le I(Y;O)\\). More raw input does not guarantee better learning with finite data. Mnih et al. (2015) showed pixel-to-action learning on 49 Atari games; that result does not establish safe transfer to physical robots. [2]

機械人可觀察影像、關節讀數和力訊號。特徵映射 \\(\\phi(o)\\) 須保留任務所需資訊才有用。二元抓取成功或許只需物件中心座標；避碰還需要障礙物幾何。資料處理不等式為 \\(I(Y;\\phi(O))\\le I(Y;O)\\)。有限資料下，原始輸入更多不保證學得更好。Mnih 等人（2015）展示 49 款 Atari 遊戲的像素到動作學習；該結果並未證明可安全轉移到實體機械人。[2]

### 2. Generalization is a distributional claim / 泛化是關於資料分佈的主張

Training error \\(\\hat R(f)=n^{-1}\\sum_i\\ell(f(x_i),y_i)\\) describes sampled examples. Deployment risk is \\(R(f)=\\mathbb E_{(X,Y)\\sim P_{deploy}}[\\ell(f(X),Y)]\\). A split estimates deployment only if its groups resemble future use. Adjacent frames from one grasp must not leak across train and test. For 160 successes among 200 test trials the estimate is 0.80, not a guarantee across every object or lighting condition.

訓練誤差 \\(\\hat R(f)=n^{-1}\\sum_i\\ell(f(x_i),y_i)\\) 描述已抽樣例子。部署風險為 \\(R(f)=\\mathbb E_{(X,Y)\\sim P_{deploy}}[\\ell(f(X),Y)]\\)。只有切分群組接近未來使用情境，才能估計部署表現。同一次抓取的相鄰影格不可分散至訓練與測試集。200 次測試成功 160 次，估計為 0.80，不能保證所有物件及光線條件皆相同。

### 3. Loss, metric and objective differ / 損失、指標與目標不同

For logit \\(z\\), probability \\(p=\\sigma(z)\\), binary cross-entropy is \\(-[y\\log p+(1-y)\\log(1-p)]\\). This is a smooth training loss. Accuracy can hide class imbalance: if slips occur in 5% of trials, an always-no-slip classifier scores 95% accuracy while detecting zero slips. Track precision, recall, calibration, task success and collision rate according to failure costs.

logit \\(z\\) 對應機率 \\(p=\\sigma(z)\\)，二元交叉熵為 \\(-[y\\log p+(1-y)\\log(1-p)]\\)，是平滑的訓練損失。準確率可能掩蓋類別不平衡：若滑移只佔 5%，永遠預測無滑移仍有 95% 準確率，卻偵測不到任何滑移。應按失敗成本追蹤 precision、recall、校準度、任務成功率與碰撞率。

### 4. MDP is a decision model, not perfect sensing / MDP 是決策模型，不代表感測完美

An MDP is \\( (S,A,P,R,\\gamma) \\). Markov state requires \\(P(s_{t+1}|s_t,a_t,history)=P(s_{t+1}|s_t,a_t)\\). A gripper state containing only `object_detected` may omit velocity or contact force needed to predict the next state. Add those variables or use history. Discounted return is \\(G_t=\\sum_{k=0}^{\\infty}\\gamma^k r_{t+k+1}\\). For rewards 1 then 2 and \\(\\gamma=0.9\\), return is 2.8.

MDP 為 \\( (S,A,P,R,\\gamma) \\)。Markov 狀態要求 \\(P(s_{t+1}|s_t,a_t,history)=P(s_{t+1}|s_t,a_t)\\)。只含 `object_detected` 的夾爪狀態可能漏掉預測下一狀態所需的速度或接觸力。應加入變數或保留歷史資訊。折扣回報為 \\(G_t=\\sum_{k=0}^{\\infty}\\gamma^k r_{t+k+1}\\)。回饋依次為 1、2 且 \\(\\gamma=0.9\\)，回報為 2.8。

### 5. Exploration has physical cost / 探索有實體代價

Q-learning updates \\(Q(s,a)\\leftarrow Q(s,a)+\\alpha[r+\\gamma\\max_{a'}Q(s',a')-Q(s,a)]\\). Exploration may damage a part or exceed actuator limits. Simulation lowers exposure but adds model error. Peng et al. (2018, ICRA; arXiv first submitted 2017) randomized 95 simulation parameters for a 7-DOF Fetch pushing task and demonstrated transfer under that study's conditions—not a general safety certificate. Use a verified fallback, workspace limits and an independent stop circuit. [3]

Q-learning 更新為 \\(Q(s,a)\\leftarrow Q(s,a)+\\alpha[r+\\gamma\\max_{a'}Q(s',a')-Q(s,a)]\\)。探索可能損壞零件或超出致動器限制。模擬降低風險，但引入模型誤差。Peng 等人（2018，ICRA；arXiv 首次提交於 2017）在 7 自由度 Fetch 推物任務中隨機化 95 個模擬參數，並在該研究條件下展示轉移；這不是通用安全證明。需採用已驗證備援、工作空間限制及獨立急停迴路。[3]

## 3 divergent views (3DG) / 三個根本分歧

### 1. End-to-end policy or modular pipeline? / 端到端策略還是模組流程？

End-to-end methods jointly optimize perception and action, reducing hand-designed features. Failures can be difficult to localize and constrain. Modular perception, planning and control expose testable interfaces and permit verified controllers, but interfaces can mismatch. A warehouse robot can keep collision checks and emergency-stop logic outside a learned grasp proposal. Compare both on identical held-out objects and intervention budgets; neither architecture wins by definition.

端到端方法共同最佳化感知和動作，減少人工特徵。失敗較難定位和限制。模組化感知、規劃與控制提供可測試介面並容許使用已驗證控制器，但介面仍可能不匹配。倉庫機械人可把碰撞檢查與急停邏輯置於學得的抓取提案之外。應用相同保留物件和介入預算比較，不能預設任何一方必勝。

### 2. Model-based planning or model-free learning? / 基於模型規劃還是無模型學習？

A learned dynamics model enables rollouts and can improve sample efficiency, but prediction error compounds over time. Model-free methods avoid explicit prediction but may require many interactions. Sutton and Barto (2018) distinguish planning with a model from learning from experience. For an expensive arm, compare wall-clock trials and failure rates, not simulated reward alone. A hybrid may propose actions with a model and execute through a verified controller. [4]

學得的動力學模型可推演並提升樣本效率，但預測誤差會隨時間累積。無模型方法不需明確預測，卻可能需要大量互動。Sutton 與 Barto（2018）區分基於模型的規劃與從經驗學習。對昂貴機械臂，應比較實際試驗耗時和失敗率，而非只看模擬回饋。混合方法可用模型提出動作，再由已驗證控制器執行。[4]

### 3. Demonstrations first or online exploration? / 先示範還是線上探索？

Behaviour cloning minimizes \\(\\sum_i\\|\\pi(o_i)-a_i^{expert}\\|^2\\), but small sequential errors can lead to states absent from demonstrations. DAgger collects learner-visited states and asks an expert for corrective labels. Ross, Gordon and Bagnell introduced this method at AISTATS in 2011. Online RL may exceed the demonstrator but physical exploration needs risk controls. A staged pathway is supervised perception, bounded imitation, simulation RL, then guarded hardware evaluation. [5]

行為複製最小化 \\(\\sum_i\\|\\pi(o_i)-a_i^{expert}\\|^2\\)，但連續小誤差會使系統進入示範未涵蓋的狀態。DAgger 收集學習者實際造訪的狀態，再請專家標註修正動作。Ross、Gordon 與 Bagnell 於 2011 年 AISTATS 發表此方法。線上強化學習可能超越示範者，但實體探索必須受控。建議依序進行監督式感知、受限模仿、模擬強化學習及有防護硬體評估。[5]

## 10 deep questions (10Q) / 十條深度問題

1. Which hidden variable makes `object_detected` non-Markov for a closing gripper? What sensor or history repairs the state?
2. A classifier has 95% accuracy but misses every slip. Which loss, metric and data collection change would help?
3. Why can a random image split overestimate grasp generalization? Propose a split by object or session.
4. With reward −1 per step, terminal reward 10 after three steps, and \\(\\gamma=0.9\\), what is return under your stated timing convention?
5. When does a learned dynamics model help more than it hurts? Define a rollout-horizon error test.
6. How would you distinguish covariate shift from a bad reward when a policy retries a jammed bin?
7. Which constraints for a 7-DOF arm must sit outside the learned policy? What should a watchdog do with stale commands?
8. Design a DAgger iteration for soft-gripper grasping that does not ask an expert to label every frame.
9. What evidence shows catastrophic forgetting after adding a new object category? Which old-task replay set is needed?
10. Define a sim-to-real acceptance test including success, collision, latency and an abort threshold.

1. 夾爪閉合時，哪個隱藏變數會令 `object_detected` 不符合 Markov 性質？加入何種感測或歷史資訊可修補？
2. 分類器準確率為 95% 卻漏掉所有滑移，應如何改變損失、指標和資料收集？
3. 為何按影像隨機切分會高估抓取泛化？提出依物件或時段分組的切分法。
4. 每步回饋 −1，三步後終端回饋 10，且 \\(\\gamma=0.9\\)，在你聲明的時序慣例下回報是多少？
5. 何時學得的動力學模型利大於弊？定義一項跨推演時域誤差測試。
6. 策略持續重試卡住的料箱時，如何分辨協變量偏移與回饋設計不良？
7. 7 自由度手臂的哪些限制必須放在學得策略之外？看門狗遇到過期指令應如何處置？
8. 設計軟夾爪 DAgger 迭代，不要求專家標記每一影格。
9. 加入新物件類別後，何種證據顯示災難性遺忘？應保留哪些舊任務重播資料？
10. 定義 sim-to-real 驗收測試，包含成功、碰撞、延遲與中止閾值。

## 5 deep dives (5DD) / 五個深度主題

### DD1. Generalization and evaluation / 泛化與評估

**English.** Keep train, validation and test roles separate. Fit normalization on training data only. For unseen cartons, hold out carton identities rather than frames. Report confusion matrix and conditions. For 160/200 successes, the point estimate is 80%; the Wilson 95% interval is about 73.9–85.0%. Compare a fixed rule baseline and inspect failures.

**中文。** 訓練、驗證與測試分工。正規化只用訓練資料擬合。若目標是未見紙箱，應留出整個紙箱身份，而非只留影格。報告混淆矩陣與測試條件。200 次中成功 160 次，點估計為 80%；Wilson 95% 區間約 74–85%。須與固定規則基準比較並檢視失敗。

### DD2. Reward and Bellman target / 回饋與 Bellman 目標

**English.** Reward is a designed proxy. Rewarding every retry can make retrying optimal. The Bellman equation is \\(Q^*(s,a)=\\mathbb E[r+\\gamma\\max_{a'}Q^*(s',a')|s,a]\\). With reward 1, next best value 4 and \\(\\gamma=0.9\\), target is 4.6. Terminal states have no bootstrap term. Check reward timing; arbitrary shaping may change the optimal policy.

**中文。** 回饋是設計出來的代理目標。每次重試都給正回饋，可能令重試成為最優策略。Bellman 方程為 \\(Q^*(s,a)=\\mathbb E[r+\\gamma\\max_{a'}Q^*(s',a')|s,a]\\)。即時回饋 1、下一狀態最佳價值 4、折扣 0.9 時，目標為 4.6。終止狀態沒有 bootstrap 項。須核對回饋時序；任意塑形可能改變最優策略。

### DD3. Imitation and distribution shift / 模仿與分佈偏移

**English.** Behaviour cloning treats demonstrations as supervised pairs, but sequential errors alter later observations. DAgger mixes learner and expert states and requests corrective labels. Ross et al. (2011) formulate this as reduction to no-regret online learning. Query a robot-cell operator on low confidence or intervention triggers, log why, and retain human override.

**中文。** 行為複製把示範當監督配對，但序列誤差會改變後續觀測。DAgger 混合學習者與專家狀態，並請專家標註修正。Ross 等人（2011）將此形式化為無悔線上學習歸約。機械人工作單元可在信心低或介入觸發時詢問操作員，記錄原因並保留人工接管。

### DD4. Sim-to-real transfer / 模擬到實體轉移

**English.** Randomize mass, friction, actuator gain, latency and sensor noise. Peng et al. (2018) randomized 95 parameters in a 7-DOF pushing experiment and reported transfer under its study conditions. This does not establish transfer for another gripper. Randomization ranges should bracket measured hardware values. Validate sensing, timing and contact separately; start with low speed in a guarded workspace. [3]

**中文。** 隨機化質量、摩擦、致動增益、延遲與感測雜訊。Peng 等人（2018）在 7 自由度推物實驗中隨機化 95 個參數，並在其研究條件下報告轉移效果；這不代表其他夾爪也能轉移。隨機範圍應涵蓋實測硬體值。分別驗證感測、時序與接觸，再於防護空間低速開始。[3]

### DD5. Safe deployment and fallback / 安全部署與備援

**English.** An independent safety layer checks joint limits, workspace, speed, collision zones, command age and force before actuation. Timeout enters a defined safe state rather than replaying stale commands. Hardware E-stop and software watchdog have distinct failure modes; test both. Record interventions. Offline reward is not a safety case: commissioning requires hazards, verified limits and staged trials.

**中文。** 獨立安全層於致動前檢查關節限制、工作空間、速度、碰撞區、指令時效及作用力。逾時須進入明確安全狀態，而非重播過期命令。硬體急停和軟體看門狗失效模式不同，兩者都要測試並記錄介入。離線回饋不等於安全論證；試運轉需要危害分析、已驗證限制與分階段測試。

## 10 worked solutions (10SL) / 十個附解練習

Each Python 3 block uses only the standard library and runs independently. / 每段 Python 3 程式只用標準函式庫，可獨立執行。

### SL1. Least-squares line / 最小平方直線

Fit `(0,1),(1,3),(2,5)`, obtaining slope 2 and intercept 1.

```python
xs, ys = [0., 1., 2.], [1., 3., 5.]
xbar, ybar = sum(xs)/3, sum(ys)/3
w = sum((x-xbar)*(y-ybar) for x,y in zip(xs,ys))/sum((x-xbar)**2 for x in xs)
b = ybar-w*xbar
print(round(w, 3), round(b, 3))  # 2.0 1.0
```

### SL2. Logistic probability and loss / Logistic 機率與損失

```python
import math
z, y = 0.8, 1
p = 1/(1+math.exp(-z))
loss = -(y*math.log(p)+(1-y)*math.log(1-p))
print(round(p, 3), round(loss, 3))  # 0.69 0.371
```

### SL3. Precision and recall / Precision 與 recall

```python
y, pred = [1,1,0,0], [1,0,0,0]
tp = sum(a == b == 1 for a,b in zip(y,pred))
fp = sum(a == 0 and b == 1 for a,b in zip(y,pred))
fn = sum(a == 1 and b == 0 for a,b in zip(y,pred))
print(tp/(tp+fp), tp/(tp+fn))  # 1.0 0.5
```

### SL4. Population standardization / 母體標準化

```python
import math
x = [2.,4.,6.]
mu = sum(x)/len(x)
sigma = math.sqrt(sum((v-mu)**2 for v in x)/len(x))
print([round((v-mu)/sigma, 3) for v in x])  # [-1.225, 0.0, 1.225]
```

Fit statistics on training data only. / 統計量只用訓練資料擬合。

### SL5. Discounted return / 折扣回報

For rewards 1, 2, 3 and discount 0.9, return equals 5.23.

```python
rewards, gamma = [1,2,3], 0.9
G = sum(gamma**t*r for t,r in enumerate(rewards))
print(round(G, 3))  # 5.23
```

### SL6. Bellman target / Bellman 目標

```python
r, gamma, next_q = 1.0, 0.9, [2.0,4.0]
target = r + gamma*max(next_q)
print(target)  # 4.6
```

### SL7. Q-learning update / Q-learning 更新

```python
q, alpha, target = 1.2, 0.1, 4.6
q += alpha*(target-q)
print(round(q, 2))  # 1.54
```

### SL8. Epsilon-greedy action / Epsilon-greedy 動作

```python
import random
random.seed(7)
q_values, epsilon = [0.1,0.8,0.4], 0.2
if random.random() < epsilon:
    action = random.randrange(len(q_values))
else:
    action = max(range(len(q_values)), key=q_values.__getitem__)
print(action)  # 1 for this seed
```

This is not a safety filter; constrain proposed actions independently. / 此程式不是安全過濾器，須獨立限制提議動作。

### SL9. Behaviour-cloning MSE / 行為複製均方誤差

```python
expert, predicted = [0.2,-0.1], [0.1,0.0]
mse = sum((a-b)**2 for a,b in zip(expert,predicted))/len(expert)
print(round(mse, 4))  # 0.01
```

### SL10. Wilson interval / Wilson 區間

For 160 successes in 200 trials, calculate an approximate 95% interval.

```python
import math
n, x, z = 200, 160, 1.96
p = x/n
den = 1+z*z/n
center = (p+z*z/(2*n))/den
half = z*math.sqrt(p*(1-p)/n+z*z/(4*n*n))/den
print(round(p,3), round(center-half,3), round(center+half,3))
# 0.8 0.741 0.849
```

## 5 course-specific diagrams (5MR) / 五張本課專屬圖

### 1. Hybrid robot learning architecture / 混合式機械人學習架構

```mermaid
flowchart LR
  S[Camera, joints, force] --> P[State estimate]
  P --> L[Learned grasp proposal]
  L --> G{Safety gate}
  G -->|valid| C[Verified controller]
  G -->|reject| F[Rule fallback and stop]
  C --> A[Arm and gripper]
  A --> S
  F --> O[Operator review]
```

### 2. Dataset split without frame leakage / 避免影格洩漏的資料切分

```mermaid
flowchart TD
  D[Trials with object and session IDs] --> I[Group by object or session]
  I --> T[Training groups]
  I --> V[Validation groups]
  I --> E[Locked test groups]
  T --> M[Fit model and preprocessing]
  V --> C[Select threshold]
  C -->|freeze| X[Final test]
  E --> X
```

### 3. Warehouse grasp MDP / 倉庫抓取 MDP

```mermaid
stateDiagram-v2
  [*] --> Observe
  Observe --> Decide: estimate object and contact
  Decide --> Guard: propose approach or close
  Guard --> Execute: constraints pass
  Guard --> Fallback: violation or stale data
  Execute --> Reward: success, slip, collision, time
  Reward --> Observe: update and log
  Fallback --> Observe: reset or operator help
```

### 4. Sim-to-real validation funnel / 模擬到實體驗證流程

```mermaid
flowchart LR
  M[Measure hardware ranges] --> R[Randomize mass, friction, delay, noise]
  R --> S[Train and test across seeds]
  S --> G{Success, collision, latency gates}
  G -->|fail| U[Revise model or policy]
  U --> R
  G -->|pass| B[Guarded low-speed bench]
  B --> P[Limited object pilot]
  P --> A[Audit failures and shift]
```

### 5. DAgger collection loop / DAgger 收集循環

```mermaid
sequenceDiagram
  participant L as Learner
  participant R as Robot or simulator
  participant E as Expert
  participant D as Dataset
  L->>R: Bounded action proposal
  R-->>L: Observation and intervention flag
  L->>E: Query correction when triggered
  E-->>D: Add state-action label
  D-->>L: Retrain on learner states
  L->>R: Evaluate behind safety gate
```

## Practice project: safe adaptive grasp / 實作專題：安全自適應抓取

**Objective / 目標:** Improve slip recovery over a fixed rule baseline without increasing collisions or force-limit events. / 相較固定規則基準改善滑移復原，同時不增加碰撞或超力事件。

1. Record at least 200 simulated episodes with object ID, mass, friction, lighting, pose, action, slip label, success and collision. Split by object ID.
2. Train a slip detector; report precision, recall and calibration on held-out objects. Keep the baseline state machine unchanged.
3. Use states `{approach, contact, slip, secure, blocked}` and actions `{close, pause, regrasp, retreat, stop}`. State transition assumptions and reward units.
4. Implement tabular Q-learning and compare at least five fixed random seeds. Report means and standard deviations for success, collisions, steps and interventions.
5. Randomize measured ranges of friction, mass, sensor noise and command latency. Document the measurement source for each range.
6. Hardware trials require operator approval, low speed, guarded workspace and independent E-stop. Stop on collision, force-limit event, stale command or unexpected motion.

1. 記錄至少 200 次模擬試驗，包含物件 ID、質量、摩擦、光線、姿態、動作、滑移標籤、成功及碰撞；按物件 ID 切分。
2. 訓練滑移偵測器，報告保留物件上的 precision、recall 和校準度；固定狀態機作比較基準。
3. 使用狀態 `{approach, contact, slip, secure, blocked}` 和動作 `{close, pause, regrasp, retreat, stop}`，寫明轉移假設與回饋單位。
4. 實作表格式 Q-learning，以至少五個固定隨機種子比較，報告成功、碰撞、步數與介入次數的平均和標準差。
5. 依實測範圍隨機化摩擦、質量、感測雜訊與指令延遲，記錄各範圍的測量來源。
6. 硬體試驗須獲操作員批准，使用低速、防護空間及獨立急停。遇碰撞、超力、過期指令或異常運動立即停止。

### Deliverables / 交付物

Submit reproducible code, data schema, split manifest, baseline and learned-policy metrics, five-seed summary, failure analysis and a safety case listing hazards, limits, stop conditions and operator. Another student must be able to reproduce results from the documented seed and data split.

提交可重現程式、資料規格、切分清單、基準與學得策略指標、五種子摘要、失敗分析，以及列明危害、限制、中止條件和操作員的安全論證。其他同學應能依記錄的種子與資料切分重現結果。

## References

[1]: https://mase.ee.cuhk.edu.hk/sites/default/files/2025-05/3_MSE_X_SEA_course%20list_CUHK%20SZ_0303.pdf "CUHK course list including MAEG3080"
[2]: https://www.nature.com/articles/nature14236 "Mnih et al. Human-level control through deep reinforcement learning"
[3]: https://arxiv.org/abs/1710.06537 "Peng et al. Sim-to-Real Transfer of Robotic Control with Dynamics Randomization"
[4]: http://incompleteideas.net/book/the-book-2nd.html "Sutton and Barto Reinforcement Learning: An Introduction"
[5]: https://proceedings.mlr.press/v15/ross11a.html "Ross, Gordon and Bagnell. DAgger and imitation learning"
