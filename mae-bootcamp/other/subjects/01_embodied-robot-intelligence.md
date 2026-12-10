# Course 01: Embodied Robot Intelligence — Deep Study Format

> **Subject / 科目**: Embodied Robot Intelligence + Advanced Artificial Intelligence
> **Week 1 self-study guide / 第 1 週自學指南**: from sensorimotor control to vision-language-action systems
> **Scope / 範圍**: Course 01 is a bootcamp subject, not a CUHK course code. Use the robotics, control, probability, and programming prerequisites listed below.

## Learning outcomes / 學習成果

By the end, learners can model a robot as a closed-loop dynamical system; explain why embodiment and environment affect policy performance; calculate a linear Kalman update; distinguish a VLA model from a low-level controller; design a basic sim-to-real experiment; and state the assumptions behind a control-barrier safety constraint.

完成本課後，學習者能以閉環動態系統描述機械人，解釋身體與環境如何影響策略表現，計算線性 Kalman 更新，分辨 VLA 模型與低層控制器，設計基本 sim-to-real 實驗，並說明控制障礙函數安全限制的假設。

**Prerequisites / 先修**: vectors and matrices; derivatives; Python 3; elementary probability; Newtonian mechanics. A learner missing one prerequisite should first review the relevant algebra or mechanics rather than skip the worked examples.

**Study route / 建議次序**: read MM-1 through MM-5, compare the three disputes, work through DD-1 through DD-5, answer 10Q without notes, then reproduce the 10SL calculations and inspect the five diagrams.

## 5MM — Five mental models / 五個心智模型

### MM-1. Intelligence as a perception–action loop / 智能是感知—動作閉環

A robot does not merely map a fixed input to an output. Its action changes the world, and that changed world produces the next observation. Brooks argued in 1991 that parallel activity-producing layers coupled directly to perception and action can support useful mobile-robot behaviour without a single central world representation.[1]

機械人不是只把固定輸入轉成輸出。動作會改變環境，環境再產生下一次觀測。Brooks 在 1991 年主張，直接連接感知與動作的平行行為層，能在沒有單一中央世界表徵的情況下支援有用的移動機械人行為。[1]

A general discrete-time model is

$$x_{t+1}=f(x_t,u_t,w_t),\qquad y_t=h(x_t)+v_t,\qquad u_t=\pi(y_{0:t},u_{0:t-1}),$$

where $x$ is physical state, $u$ is control, $y$ is observation, and $w,v$ represent process and measurement disturbances. For a scalar sampled system $x_{t+1}=0.9x_t+u_t$, with $x_0=1$ and constant $u=-0.2$, the first state is $x_1=0.7$. The next observation must be interpreted after that physical change. The numeric model is illustrative, not a universal robot parameter.

**Engineering use / 工程用途**: measure end-to-end delay and closed-loop behaviour, not model inference quality alone. A stable high-level planner cannot compensate for a delayed or saturated actuator indefinitely.

### MM-2. Embodiment changes the task / 身體形態會改變任務

Embodiment includes the robot's geometry, mass distribution, actuators, sensors, and contact mechanics. These properties shape which states are reachable and which feedback policies are practical. Pfeifer and Bongard (2006) develop this body–brain–environment account; Moravec's 1988 discussion highlights the mismatch between tasks that are easy for humans and tasks that are easy to compute.[2] [3]

具身包括機械人的幾何形狀、質量分布、致動器、感測器與接觸力學。這些性質會限制可達狀態，也會改變可行的回饋策略。Pfeifer 與 Bongard（2006）闡述身體、控制與環境的共同作用；Moravec（1988）指出人類容易完成的工作，未必容易計算。[2] [3]

For a planar two-link arm with link lengths $l_1=l_2=0.30\,\mathrm{m}$, the end-effector position is

$$x=l_1\cos q_1+l_2\cos(q_1+q_2),\quad y=l_1\sin q_1+l_2\sin(q_1+q_2).$$

At $q_1=q_2=0$, the hand is at $(0.60,0)\,\mathrm{m}$. At $q_1=0, q_2=\pi$, it is at $(0,0)\,\mathrm{m}$. Thus the same controller and command cannot ignore configuration and morphology.

**Engineering use / 工程用途**: design the mechanical embodiment and the learning task together. Report the robot, gripper, camera placement, and contact conditions whenever publishing a manipulation result.

### MM-3. State estimation is uncertainty management / 狀態估計是管理不確定性

A sensor reading is not the state itself. Kalman's 1960 formulation combines a model prediction with a measurement according to their uncertainty.[4] For the linear model $x_k=Ax_{k-1}+Bu_{k-1}+w_k$ and $z_k=Hx_k+v_k$, the prediction and correction are

$$\hat{x}_{k|k-1}=A\hat{x}_{k-1|k-1}+Bu_{k-1},\quad P_{k|k-1}=AP_{k-1|k-1}A^T+Q,$$
$$K_k=P_{k|k-1}H^T(HP_{k|k-1}H^T+R)^{-1},\quad \hat{x}_{k|k}=\hat{x}_{k|k-1}+K_k(z_k-H\hat{x}_{k|k-1}).$$

Example: predict scalar position $\hat{x}^-=2.0\,\mathrm{m}$ with variance $P^-=0.25\,\mathrm{m}^2$. A sensor reports $z=2.4\,\mathrm{m}$ with variance $R=0.09\,\mathrm{m}^2$. Then $K=0.25/(0.25+0.09)=0.7353$ and $\hat{x}=2.294\,\mathrm{m}$. The estimate moves toward the more precise measurement, but not all the way to it.

感測值不等於真實狀態。Kalman 在 1960 年提出以模型預測及量測不確定度共同估計狀態的方法。[4] 上述例子中，估計值由 $2.0\,\mathrm{m}$ 更新至約 $2.294\,\mathrm{m}$，因量測雖較精確，仍帶有雜訊。

**Assumptions / 假設**: the standard Kalman filter is optimal for a linear system with appropriate Gaussian noise assumptions. For nonlinear robot kinematics, an EKF, UKF, particle filter, or another estimator may be more suitable; one must not call all sensor fusion a Kalman filter.

### MM-4. VLA is a policy family, not a safety controller / VLA 是策略模型，不是安全控制器

A vision-language-action model conditions action output on visual input and language. RT-2 by Zitkovich et al. (2023) represents robot actions as tokens and co-fine-tunes vision-language models on web and robot data. Its paper reports about 6,000 evaluation trials and describes 5B and 55B PaLI-X variants plus a 12B PaLM-E variant.[5] OpenVLA by Kim et al. (2024) describes a 7B-parameter model trained on 970,000 real-world robot demonstrations.[6]

Vision-language-action（VLA）模型以視覺輸入和語言指令為條件輸出動作。Zitkovich 等人（2023）的 RT-2 把機械人動作表示成 token，並以網頁與機械人資料共同微調視覺語言模型。論文報告約 6,000 次評估試驗，並介紹 5B、55B PaLI-X 及 12B PaLM-E 版本。[5] Kim 等人（2024）的 OpenVLA 則是 7B 參數模型，以 970,000 段真實機械人示範訓練。[6]

A simplified policy is $a_t\sim\pi_\theta(a\mid I_t,\ell_t,q_t)$, with image $I$, language instruction $\ell$, and optional proprioception $q$. If a continuous joint target in $[-1,1]$ rad is uniformly quantized into 256 bins, bin width is $2/256=0.0078125$ rad, or about $0.448^\circ$. This is a quantization resolution, not a guarantee of positioning accuracy.

**Engineering use / 工程用途**: separate semantic task selection from servo control and safety supervision. Evaluate latency, action scaling, out-of-distribution scenes, and recovery behaviour on the target robot. A benchmark score is not a safety certificate.

### MM-5. Simulation transfer is a distribution-shift problem / 模擬轉移是分布偏移問題

A policy trained under simulated distribution $p_s$ is tested under real distribution $p_r$. A useful performance gap is $\Delta=J_r(\pi)-J_s(\pi)$, where $J$ is a clearly specified expected return or task success rate. A policy-output norm alone is not a meaningful gap unless the state correspondence and action scaling are defined.

在模擬分布 $p_s$ 訓練的策略，會在真實分布 $p_r$ 上測試。可用 $\Delta=J_r(\pi)-J_s(\pi)$ 表示效能差距，其中 $J$ 必須明確定義為期望回報或任務成功率。若狀態對應及動作尺度未定義，單看策略輸出差異並不是有意義的 sim-to-real 指標。

Tobin et al. (2017) randomized simulated image properties and transferred an object-localization network to a real setup. Their reported localization accuracy was about $1.5\,\mathrm{cm}$ in their specific experiment; this is not a general manipulation success rate.[7] Domain randomization samples simulator parameters $\phi\sim p(\phi)$ and optimizes $\mathbb{E}_{\phi}[J(\pi;\phi)]$. Other tools include system identification, real-world demonstrations, and residual adaptation.

**Engineering use / 工程用途**: pre-register the real-world test distribution and report both numerator and denominator for success rates. Randomization helps only when its sampled variations cover relevant deployment variation.

## 3DG — Three fundamental disagreements / 三個根本分歧

### DG-1. Internal world models or direct sensorimotor coupling?

**Position A — explicit representation**: a robot should estimate objects, geometry, and task state, then plan over that model. This supports prediction and structured replanning.

**Position B — direct coupling**: Brooks (1991) argues that layered activities linked to perception and action can solve many situated tasks without a central symbolic model.[1]

**Tension / 張力**: explicit maps help when goals require long-range reasoning, but model errors can make a planner confidently wrong. Reactive coupling handles local changes quickly, but can fail when the task requires unobserved future consequences. A useful experiment holds hardware fixed and compares map-based, reactive, and hybrid controllers on a test set with occlusion and layout changes.

### DG-2. End-to-end learned policy or modular system?

**Position A — end-to-end**: train a single policy from observation and instruction to action. RT-2 and OpenVLA demonstrate how pretrained vision-language representations can be connected to robot actions.[5] [6]

**Position B — modular**: compose perception, state estimation, planning, control, and safety monitor. Each component has an interface that can be tested independently.

**Tension / 張力**: end-to-end learning can use statistical regularities across interfaces; modular design makes faults easier to localize. Modules can accumulate interface mismatch, while learned policies can fail opaquely. A fair comparison fixes hardware, training exposure, task distribution, and safety layer, then reports success, latency, and failure categories.

### DG-3. Scale data and models, or prioritize embodiment and contact?

**Position A — scaling**: larger and more diverse pretraining can improve semantic generalization. RT-2 and OpenVLA test transfer from web vision-language data and large robot datasets.[5] [6]

**Position B — embodiment-first**: policy quality also depends on morphology, sensing, contact, and the distribution of physical experience. A model cannot infer unobserved tactile dynamics from image-language pretraining alone.

**Tension / 張力**: scale can reduce data scarcity for semantics, but does not automatically solve force control, wear, latency, or safety. To isolate the contribution of embodiment, compare the same policy with and without proprioceptive or tactile channels under matched training data and report contact-sensitive failures.

## 10Q — Ten probing questions / 十個深入問題

### Q1. What does “embodied” add to the definition of robot intelligence?

It makes the physical feedback loop part of the system being evaluated. A policy is conditioned by what the body can sense and actuate, and its actions change later observations. Therefore report the body, sensors, environment, and controller interface alongside model details. A language model's ability to describe an action is not evidence that a robot can execute it safely.

「具身」把物理回饋迴路納入智能系統的定義。策略受身體的感測和致動能力限制，而動作又會改變後續觀測。因此，評估時須交代本體、感測器、環境和控制介面。語言模型能描述動作，不代表機械人能安全執行。

### Q2. Why can a purely reactive controller work in one setting and fail in another?

Reactive feedback can be effective when relevant hazards are observable and the task is local. It may fail when the correct action depends on hidden state or delayed consequences. Brooks's behaviour-based argument is a design hypothesis about useful decompositions, not a theorem that representations are never needed.[1] Test the controller under occlusion, sensor dropouts, and changed task goals.

若重要危險可觀測，而且任務局部，反應式回饋可能有效。若決策依賴隱藏狀態或延遲後果，單靠反應可能失效。Brooks 的行為式觀點是對有效系統分解的主張，不是「永遠不需表徵」的定理。[1] 應在遮擋、感測器中斷和目標改變下測試。

### Q3. What does the Kalman gain mean physically?

The gain weights the innovation $z-H\hat{x}^-$. In the scalar case $K=P^-/(P^-+R)$, large prior uncertainty $P^-$ increases reliance on the new sensor; large sensor noise $R$ decreases it. It is not an arbitrary smoothing knob. Incorrect noise covariances can make the estimator inconsistent, so validate residuals and covariance assumptions.

Kalman 增益乘上創新量 $z-H\hat{x}^-$。標量情況下 $K=P^-/(P^-+R)$；先驗不確定度較大時更依賴新量測，感測雜訊較大時則降低其權重。它不是任意的平滑旋鈕。雜訊協方差設定錯誤會令估計不一致，故須檢查殘差與協方差假設。

### Q4. What does RT-2's evaluation establish, and what does it not establish?

The paper reports approximately 6,000 evaluation trials and improved generalization on its studied tasks, including novel objects and semantic instructions.[5] That supports claims about those experiments. It does not prove unrestricted household competence, guaranteed safety, or universal transfer to other robots. A result needs the task definition, robot embodiment, success criterion, and comparator.

RT-2 論文報告約 6,000 次評估試驗，並在研究所涵蓋的任務中改善泛化，包括新物件與語意指令。[5] 這支持對該實驗的結論，但不能證明它能勝任所有家務、保證安全或普遍轉移到其他機械人。結果須連同任務定義、本體、成功準則及比較基線解讀。

### Q5. Why is action tokenization not equivalent to accurate motion control?

Tokenization discretizes a command representation. It introduces a finite bin width and says nothing by itself about calibration, actuator tracking, backlash, compliance, or contact force. For a $2$ rad range divided into $256$ equal bins, width is $0.0078125$ rad. Physical end-effector error also depends on kinematics and hardware. Measure command error and realized motion separately.

動作 token 化是把命令離散編碼。它帶來有限量化寬度，但不會自行保證校準、致動追蹤、齒隙、柔順或接觸力。若 $2$ rad 範圍分成 $256$ 個等寬區間，每格為 $0.0078125$ rad。末端實際誤差還取決於運動學和硬件。命令誤差與實際運動應分別量度。

### Q6. When does domain randomization improve transfer?

It can help when deployment variation is represented by the randomized parameters and training samples sufficiently cover their relevant range. Tobin et al. (2017) randomized rendering and transferred object localization in a particular setup.[7] Randomizing irrelevant variables wastes data; omitting important friction or camera changes leaves the shift intact. Use ablations and a held-out real test set.

當部署變化能由隨機化參數描述，而且訓練樣本涵蓋其相關範圍時，域隨機化可能改善轉移。Tobin 等人（2017）在特定設定中隨機化影像渲染並轉移物件定位模型。[7] 隨機化無關變量會浪費資料；漏掉重要摩擦或相機變化則仍保留分布偏移。需進行消融實驗和保留真實測試集。

### Q7. What is the limitation of a control barrier function safety filter?

For safe set $\mathcal C=\{x:h(x)\geq0\}$ and control-affine dynamics $\dot{x}=f(x)+g(x)u$, a common sufficient condition is $\dot h+\alpha(h)\geq0$. It can enforce forward invariance under model, regularity, feasibility, and state-estimation assumptions.[8] If no control satisfies the constraint, sensors are wrong, or dynamics are outside the model, the guarantee does not apply automatically.

對安全集合 $\mathcal C=\{x:h(x)\geq0\}$ 和控制仿射動態 $\dot{x}=f(x)+g(x)u$，常見充分條件是 $\dot h+\alpha(h)\geq0$。在模型、正則性、可行性和狀態估計假設成立時，它可約束前向不變性。[8] 若沒有控制輸入能滿足限制、感測器失準或真實動態超出模型，保證便不會自動成立。

### Q8. Why should a robot system use multiple control time scales?

Perception and semantic planning can be slower than motor feedback. A lower-level controller can track setpoints and stop on local hazards while a high-level policy selects the next subgoal. This architecture reduces dependence on continuous large-model inference, but requires explicit timeout, stale-command, and handoff rules. Measure worst-case—not only average—latency.

視覺感知和語意規劃可能比馬達回饋慢。低層控制器可追蹤設定值並在局部危險時停機，高層策略則選擇下一子目標。這降低系統對大型模型持續推理的依賴，但須明確設定逾時、過期命令和控制權交接規則。應量度最壞延遲，而非只看平均值。

### Q9. How should one compare a VLA with a modular baseline?

Use the same robot, task distribution, number of demonstrations, and safety wrapper. Split evaluation by object, scene, and instruction novelty. Report success with confidence intervals, collisions, dropped objects, recovery count, and wall-clock latency. Without matched exposure, higher performance may reflect more data rather than a better architecture.

比較應使用相同機械人、任務分布、示範數量和安全外層。按新物件、新場景及新指令切分測試。報告成功率及信賴區間、碰撞、掉落、復原次數和實際延遲。若訓練資料量不匹配，較佳表現可能只是資料更多，而非架構更好。

### Q10. What is a defensible first embodied-AI experiment?

Choose a bounded pick-and-place task with a guarded workspace, one robot, a repeatable object set, and a measurable success criterion. Record RGB, joint state, action commands, timestamps, and failures. Compare a scripted baseline, a feedback controller, and a learned policy. Begin with low speed and an emergency stop, then change one domain variable at a time. Publish the setup and failure cases so another learner can reproduce it.

可辯護的第一個具身 AI 實驗，是在有防護工作區內選擇範圍清楚的取放任務，固定機械人、可重複物件集合和量化成功準則。記錄 RGB、關節狀態、命令、時間戳和失敗。比較腳本基線、回饋控制器與學習策略。先低速並設急停，再逐次改變一個域變量。公開設定和失敗案例，讓其他學習者能重現。

## 5DD — Five deep dives / 五個深入研習

### DD-1. From behaviour-based robotics to embodied learning

**EN.** Brooks's 1991 paper describes parallel activity producers that connect directly to the world through perception and action.[1] The key contribution is an architectural challenge: useful behaviour need not wait for a complete symbolic world model. Modern learned policies add statistical representations and broad pretraining, but retain the need for physical feedback. The productive comparison is not “old robotics versus AI”; it is which computations belong in reactive control, state estimation, and task-level reasoning. A robot that only predicts actions offline has not yet demonstrated closed-loop competence.

**中文。** Brooks 在 1991 年描述多個平行活動層，透過感知與動作直接連接環境。[1] 其重要挑戰是：有用行為不必等待完整符號世界模型。現代學習策略加入統計表徵和大規模預訓練，仍需要物理回饋。比較重點不是「舊機械人學對新 AI」，而是反應控制、狀態估計和任務推理各自應負責哪些運算。只在離線預測動作，尚未證明閉環能力。

### DD-2. Kalman filtering as an auditable sensor-fusion baseline

**EN.** Kalman's 1960 paper formulates linear filtering through state transitions and covariance evolution.[4] For a position sensor, prediction propagates the state and uncertainty; correction uses innovation weighted by $K$. With predicted variance $0.25\,\mathrm{m}^2$ and measurement variance $0.09\,\mathrm{m}^2$, the scalar gain is $0.7353$. This explicit calculation is valuable because every assumption can be inspected. Real robots may need nonlinear estimators and time synchronization. A low residual does not prove unbiased state estimation if the measurement model is wrong.

**中文。** Kalman 在 1960 年以狀態轉移和協方差演化表述線性濾波。[4] 對位置感測器而言，預測步驟傳遞狀態與不確定度，校正步驟再按 $K$ 加權創新量。若預測變異數是 $0.25\,\mathrm{m}^2$、量測變異數是 $0.09\,\mathrm{m}^2$，標量增益為 $0.7353$。每個假設都能檢查，這使它適合作為可稽核基線。真實機械人可能需要非線性估計器和時間同步。殘差小也不能證明估計無偏，因為量測模型可能錯誤。

### DD-3. VLA action representations and physical control

**EN.** RT-2 places action tokens in the same prediction stream as language tokens and combines robot demonstrations with web-scale vision-language data.[5] OpenVLA uses a 7B model trained on 970,000 robot demonstrations and studies fine-tuning across tasks.[6] Such results motivate generalist policies, but action representation is only one layer of the control stack. Token prediction does not specify a joint limit, collision response, or verified stopping distance. The physical controller must decode units, enforce limits, check freshness, and define a safe fallback.

**中文。** RT-2 把動作 token 與語言 token 放在同一預測序列，並結合機械人示範和大規模網頁視覺語言資料。[5] OpenVLA 使用 7B 模型，以 970,000 段機械人示範訓練，並研究跨任務微調。[6] 這些成果支持通用策略的研究方向，但動作表示只是控制堆疊的一層。Token 預測不會自動指定關節限位、碰撞反應或可驗證停止距離。物理控制器須解碼單位、執行限制、檢查命令時效並定義安全退化狀態。

### DD-4. Reality gap and experiment design

**EN.** Tobin et al. randomized camera pose, lighting, textures, object arrangements, and image noise; they reported about 1.5 cm object-localization accuracy in their setup.[7] This is evidence for a specific transfer experiment, not a universal guarantee. A useful study separates visual domain shift from dynamics shift: first transfer perception with fixed motion, then transfer motion with calibrated perception. Record simulator parameters and real test conditions. Include a no-randomization baseline and report confidence intervals over repeated trials.

**中文。** Tobin 等人隨機化相機姿態、光線、材質、物件排列和影像雜訊，並在其設定中報告約 1.5 cm 的物件定位準確度。[7] 這是特定轉移實驗的證據，不是普遍保證。有效研究應分開視覺域偏移與動態偏移：先固定動作測試感知轉移，再以校準感知測試動作轉移。記錄模擬參數和真實測試條件，加入不做隨機化的基線，並報告重複試驗的信賴區間。

### DD-5. Safety filters and evidence boundaries

**EN.** Ames et al. survey control barrier functions as a way to encode safe sets and constrain control inputs.[8] For a distance-to-obstacle function $h(x)=d(x)-d_{min}$, the constraint attempts to keep $h\geq0$. The derivative condition is meaningful only with a model relating input to state change and with a feasible control at each step. Practical robot safety also needs mechanical stops, emergency-stop hardware, risk assessment, and operational procedures. A learned policy plus a barrier filter is not, by itself, a complete certification argument.

**中文。** Ames 等人整理控制障礙函數，說明如何表示安全集合並限制控制輸入。[8] 若定義與障礙物距離函數 $h(x)=d(x)-d_{min}$，限制目標是保持 $h\geq0$。導數條件只有在具備輸入與狀態變化模型、且每一步都有可行控制時才有意義。實際機械人安全亦需機械限位、急停硬件、風險評估和操作程序。學習策略加上障礙函數濾波器，本身並非完整認證論證。

## 10SL — Ten self-learning solutions / 十個自學解答

Each Python block is executable with Python 3 and uses only the standard library. Run each block separately. 每段 Python 3 程式均可獨立執行，只使用標準函式庫。

### SL-1. Propagate a one-dimensional robot state

For $x_{t+1}=0.9x_t+u_t$, $x_0=1$ and $u=-0.2$, calculate two steps. 第一步為 $0.7$，第二步為 $0.43$。

```python
x, u = 1.0, -0.2
states = []
for _ in range(2):
    x = 0.9 * x + u
    states.append(x)
assert abs(states[0] - 0.7) < 1e-12
assert abs(states[1] - 0.43) < 1e-12
print(states)
```

### SL-2. Compute a planar two-link arm position

Let $l_1=l_2=0.30\,\mathrm m$, $q_1=0$, $q_2=\pi/2$. The hand is at $(0.30,0.30)\,\mathrm m$.

```python
import math
l1 = l2 = 0.30
q1, q2 = 0.0, math.pi / 2
x = l1 * math.cos(q1) + l2 * math.cos(q1 + q2)
y = l1 * math.sin(q1) + l2 * math.sin(q1 + q2)
assert abs(x - 0.30) < 1e-12
assert abs(y - 0.30) < 1e-12
print(x, y, "m")
```

### SL-3. Apply a scalar Kalman correction

Use $\hat{x}^-=2.0$, $P^-=0.25$, $z=2.4$, and $R=0.09$. Gain is $0.735294...$ and estimate is $2.294117...$ m.

```python
x_pred, p_pred, z, r = 2.0, 0.25, 2.4, 0.09
k = p_pred / (p_pred + r)
x_post = x_pred + k * (z - x_pred)
assert abs(k - 0.7352941176470589) < 1e-12
assert abs(x_post - 2.2941176470588234) < 1e-12
print(k, x_post, "m")
```

### SL-4. Quantize a joint command

Quantize $0.37$ rad in $[-1,1]$ rad to 256 uniformly spaced bins. With bin-centre reconstruction, the resolution is $2/256$ rad. 將 $0.37$ rad 量化到 256 個區間。

```python
low, high, bins, value = -1.0, 1.0, 256, 0.37
width = (high - low) / bins
index = min(bins - 1, max(0, int((value - low) / width)))
reconstructed = low + (index + 0.5) * width
assert 0 <= index < bins
assert abs(reconstructed - value) <= width / 2
print(index, reconstructed, "rad; width", width)
```

### SL-5. Calculate empirical task success and uncertainty

In 80 trials, 68 succeed. Estimate is $68/80=0.85$. A Wilson interval is more informative than presenting the point estimate alone.

```python
import math
n, successes, z = 80, 68, 1.96
p = successes / n
den = 1 + z*z/n
center = (p + z*z/(2*n)) / den
half = z * math.sqrt(p*(1-p)/n + z*z/(4*n*n)) / den
lo, hi = center-half, center+half
assert abs(p - 0.85) < 1e-12
assert 0 < lo < p < hi < 1
print(f"success={p:.3f}; Wilson 95% interval=({lo:.3f}, {hi:.3f})")
```

### SL-6. Calculate end-effector speed from a Jacobian

For planar two-link arm, $\dot p=J(q)\dot q$. At $q=(0,\pi/2)$, equal links $0.3$ m and $\dot q=(1,0)$ rad/s, $J=[[-0.3,-0.3],[0.3,0]]$, so velocity is $(-0.3,0.3)$ m/s.

```python
q1, q2, l1, l2 = 0.0, 1.5707963267948966, 0.3, 0.3
qd1, qd2 = 1.0, 0.0
j11 = -l1*__import__("math").sin(q1) - l2*__import__("math").sin(q1+q2)
j12 = -l2*__import__("math").sin(q1+q2)
j21 = l1*__import__("math").cos(q1) + l2*__import__("math").cos(q1+q2)
j22 = l2*__import__("math").cos(q1+q2)
xd, yd = j11*qd1+j12*qd2, j21*qd1+j22*qd2
assert abs(xd + 0.3) < 1e-12 and abs(yd - 0.3) < 1e-12
print(xd, yd, "m/s")
```

### SL-7. Check a first-order barrier constraint

For $h=d-d_{min}$, $\dot h=v_{rel}$. At $h=0.20$ m, $\alpha=2\,s^{-1}$, the condition is $v_{rel}+0.4\geq0$ m/s. A relative closing speed of $-0.3$ satisfies it.

```python
h, alpha, hdot = 0.20, 2.0, -0.30
margin = hdot + alpha*h
assert abs(margin - 0.10) < 1e-12
assert margin >= 0
print("constraint margin:", margin, "m/s")
```

### SL-8. Compare simulation and real success rates

Simulation: 95/100; real: 76/100. The gap in success rate, real minus simulation, is $-0.19$ or $-19$ percentage points.

```python
sim_rate = 95 / 100
real_rate = 76 / 100
gap = real_rate - sim_rate
assert abs(gap + 0.19) < 1e-12
print(f"sim={sim_rate:.2%}, real={real_rate:.2%}, gap={gap:.1%}")
```

### SL-9. Compute a sensor fusion time budget

A 30 Hz camera has a nominal frame interval of $1/30=33.33$ ms. If inference takes 40 ms and command transmission 5 ms, their sum already exceeds one frame interval: 45 ms, before actuation or settling.

```python
camera_hz = 30.0
inference_ms, transport_ms = 40.0, 5.0
frame_ms = 1000 / camera_hz
total_ms = inference_ms + transport_ms
assert abs(frame_ms - 33.3333333333) < 1e-8
assert total_ms > frame_ms
print(f"frame={frame_ms:.2f} ms; measured stages={total_ms:.1f} ms")
```

### SL-10. Estimate a two-sample mean and variance

Position errors are $[0.02,-0.04,0.01]$ m. Their mean is $-0.00333$ m and sample standard deviation is approximately $0.03215$ m. This small sample illustrates the calculation, not a reliable performance estimate.

```python
import statistics
errors = [0.02, -0.04, 0.01]
mean = statistics.mean(errors)
sample_sd = statistics.stdev(errors)
assert abs(mean - (-0.0033333333333333335)) < 1e-12
assert abs(sample_sd - 0.032145503) < 1e-8
print(f"mean={mean:.5f} m; sample_sd={sample_sd:.5f} m")
```

## 5MR — Five course-specific Mermaid diagrams / 五張本課專屬圖

### MR-1. Closed-loop VLA robot flow / VLA 機械人閉環流程

```mermaid
flowchart LR
    W[World and objects] --> S[Camera and proprioception]
    S --> E[State estimation]
    E --> V[VLA task policy]
    V --> G[Action decoder and limits]
    G --> C[Feedback controller]
    C --> A[Actuators and body]
    A --> W
    G -->|invalid command| H[Safe stop]
    H --> C
```

### MR-2. Robot operating states / 機械人操作狀態

```mermaid
stateDiagram-v2
    [*] --> Boot
    Boot --> SelfTest
    SelfTest --> Ready: sensors and stop circuit pass
    SelfTest --> Fault: failed check
    Ready --> Planning: task accepted
    Planning --> Executing: plan within limits
    Planning --> Ready: rejected
    Executing --> Paused: stale command or operator pause
    Executing --> SafeStop: safety limit reached
    Paused --> Executing: validated resume
    SafeStop --> Fault: latched stop
    Fault --> SelfTest: inspected and reset
```

### MR-3. Control stack components / 控制堆疊類別

```mermaid
classDiagram
    class Sensor {
      +timestamp
      +measurement
      +calibration()
    }
    class StateEstimator {
      +state_estimate
      +covariance
      +update(sensor_data)
    }
    class TaskPolicy {
      +instruction
      +propose_action(state)
    }
    class SafetyFilter {
      +limits
      +check(action, state)
    }
    class LowLevelController {
      +track(setpoint)
      +stop()
    }
    Sensor --> StateEstimator : measurements
    StateEstimator --> TaskPolicy : estimated state
    TaskPolicy --> SafetyFilter : proposed action
    SafetyFilter --> LowLevelController : approved setpoint
```

### MR-4. Robot experiment data entities / 機械人實驗資料關係

```mermaid
erDiagram
    ROBOT ||--o{ TRIAL : executes
    TASK ||--o{ TRIAL : defines
    TRIAL ||--|{ TIMESTAMPED_SAMPLE : records
    TRIAL ||--o{ FAILURE_EVENT : may_have
    ROBOT {
        string robot_id
        string embodiment
        string sensor_config
    }
    TASK {
        string task_id
        string success_criterion
    }
    TRIAL {
        string trial_id
        string condition
        boolean success
    }
    TIMESTAMPED_SAMPLE {
        float time_s
        string modality
        string value
    }
    FAILURE_EVENT {
        string category
        float time_s
        string recovery
    }
```

### MR-5. Command-to-actuation sequence / 命令至致動時序

```mermaid
sequenceDiagram
    actor Operator
    participant Policy as VLA policy
    participant Filter as Safety filter
    participant Controller
    participant Robot
    Operator->>Policy: instruction and scene
    Robot->>Policy: timestamped observation
    Policy->>Filter: proposed action with units
    Filter->>Filter: check limits and freshness
    alt action valid
        Filter->>Controller: approved setpoint
        Controller->>Robot: bounded motor command
        Robot-->>Policy: updated observation
    else invalid or stale
        Filter->>Controller: stop request
        Controller->>Robot: safe-stop command
    end
```

## References

[1]: https://people.csail.mit.edu/brooks/papers/representation.pdf "Rodney A. Brooks, Intelligence without representation, Artificial Intelligence 47, 1991"
[2]: https://mitpress.mit.edu/9780262162395/how-the-body-shapes-the-way-we-think/ "Rolf Pfeifer and Josh Bongard, How the Body Shapes the Way We Think, 2006"
[3]: https://archive.org/details/mindchildrenfutu00mora "Hans Moravec, Mind Children, 1988"
[4]: https://asmedigitalcollection.asme.org/fluidsengineering/article/82/1/35/397706/A-New-Approach-to-Linear-Filtering-and-Prediction "R. E. Kalman, A New Approach to Linear Filtering and Prediction Problems, 1960"
[5]: https://proceedings.mlr.press/v229/zitkovich23a.html "Brianna Zitkovich et al., RT-2, Proceedings of Machine Learning Research 229, 2023"
[6]: https://arxiv.org/abs/2406.09246 "Moo Jin Kim et al., OpenVLA, 2024"
[7]: https://arxiv.org/abs/1703.06907 "Josh Tobin et al., Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World, 2017"
[8]: https://arxiv.org/abs/1903.11199 "Aaron D. Ames et al., Control Barrier Functions: Theory and Applications, 2019"
