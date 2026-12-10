# 05 Advanced Control Technology

## Course purpose / 課程目的

This 12-week self-study guide develops a practical route from feedback fundamentals to model predictive control (MPC), state estimation, nonlinear control, and robot simulation. Its intended capstone is a simulated Panda-arm joint or end-effector tracking task; complete it in simulation before considering hardware. MIT’s undergraduate Feedback Control Systems course provides a verified topic spine: state-space models, controllability, state feedback, pole placement, LQR/LQG, digital control, nonlinear systems, and anti-windup [1].

本指南以 12 週由回授基礎走到模型預測控制（MPC）、狀態估測、非線性控制與機械人模擬。期末交付物是在 Panda 手臂模擬器中完成關節或末端軌跡追蹤；先在模擬環境驗證，再考慮實機。MIT 的本科《Feedback Control Systems》課程列出狀態空間、可控性、狀態回授、極點配置、LQR/LQG、數位控制、非線性系統及 anti-windup 等主題 [1]。

### Learning outcomes / 學習成果

By the end, learners can: derive a continuous and sampled state-space model; check controllability and observability; design and compare pole-placement and LQR feedback; construct an observer; formulate a constrained linear MPC problem; explain sampling, saturation, delay, and model mismatch; and integrate a controller with a simulator interface.

完成本指南後，學習者能推導連續與離散狀態空間模型、檢查可控性與可觀性、設計並比較極點配置及 LQR、建立觀測器、寫出受限線性 MPC 問題，並解釋取樣、飽和、延遲與模型偏差對控制的影響；亦能把控制器接到模擬器介面。

### Prerequisites and setup / 先備知識與環境

Assumed: calculus, linear algebra, ordinary differential equations, basic mechanics, and Python. Use Python 3 with `numpy`, `scipy`, `matplotlib`, and the Python Control Systems Library. The code examples below use NumPy/SciPy for reproducible calculations; install with `python3 -m pip install numpy scipy matplotlib control`. Library state-space and `lqr` functions are documented by the project [2]. ROS 2 integration is an optional final extension; `ros2_control` separates controller logic from hardware components and runs a read-update-write control loop [3].

先備：微積分、線性代數、常微分方程、基礎力學及 Python。使用 Python 3，安裝 `numpy`、`scipy`、`matplotlib` 及 Python Control Systems Library。以下示例以 NumPy/SciPy 作可重現計算；可執行 `python3 -m pip install numpy scipy matplotlib control` 安裝。套件的狀態空間與 `lqr` 函式見官方文件 [2]。ROS 2 整合是最後的選修延伸；`ros2_control` 將控制器邏輯與硬體元件分開，並以讀取、更新、寫入構成控制循環 [3]。

## 12-week roadmap / 十二週路線

| Week / 週 | Focus / 主題 | Evidence of learning / 學習證據 |
|---|---|---|
| 1 | Feedback, transfer functions, step response / 回授、傳遞函數、階躍響應 | Plot open- and closed-loop step responses; identify rise time, overshoot, settling time. / 繪圖並量度上升時間、超越量及調節時間。 |
| 2 | Stability margins and frequency response / 穩定裕度與頻率響應 | Bode plot and explain gain/phase margins. / 繪製 Bode 圖並解釋增益與相位裕度。 |
| 3 | State-space modelling and linearization / 狀態空間建模與線性化 | Derive a mass-spring-damper model and verify its units. / 推導質量－彈簧－阻尼模型並核對單位。 |
| 4 | Controllability, observability, pole placement / 可控性、可觀性、極點配置 | Compute matrix ranks and place stable poles. / 計算矩陣秩並配置穩定極點。 |
| 5 | LQR and cost tuning / LQR 與代價權重調校 | Compare state error and input effort under two Q/R choices. / 比較兩組 Q/R 的狀態誤差及控制量。 |
| 6 | State estimation: observer and Kalman filter / 狀態估測：觀測器與 Kalman filter | Simulate noisy position measurements and estimate velocity. / 模擬含雜訊位置量測並估算速度。 |
| 7 | Sampling, discretization, and digital implementation / 取樣、離散化與數位實作 | Compare a sampled controller at two sample periods. / 比較兩個取樣週期下的控制效果。 |
| 8 | MPC formulation and constraints / MPC 建模與限制 | Solve a short-horizon constrained tracking problem. / 求解短預測視窗的受限追蹤問題。 |
| 9 | Nonlinearity, saturation, anti-windup / 非線性、飽和、anti-windup | Demonstrate integrator windup and implement a clamp or back-calculation remedy. / 展示積分飽和並實作積分限制或回算補償。 |
| 10 | Robot dynamics and task-space control / 機械人動力學與任務空間控制 | Map a desired joint response to a simulated manipulator. / 把期望關節響應接上模擬機械臂。 |
| 11 | Webots/ROS 2 simulation integration / Webots／ROS 2 模擬整合 | Log reference, measured state, command, and timing. / 記錄參考值、量測狀態、命令及時間戳。 |
| 12 | Validation and capstone / 驗證與期末專題 | Submit plots, code, model assumptions, and a failure analysis. / 提交圖表、程式、模型假設及失效分析。 |

### Weekly progress log / 每週進度紀錄

| Week / 週 | Date / 日期 | Status / 狀態 | Evidence or notes / 證據或筆記 |
|---:|---|---|---|
| 1 |  | ☐ |  |
| 2 |  | ☐ |  |
| 3 |  | ☐ |  |
| 4 |  | ☐ |  |
| 5 |  | ☐ |  |
| 6 |  | ☐ |  |
| 7 |  | ☐ |  |
| 8 |  | ☐ |  |
| 9 |  | ☐ |  |
| 10 |  | ☐ |  |
| 11 |  | ☐ |  |
| 12 |  | ☐ |  |

## 5 mental models / 五個核心心智模型（5MM）

### MM1 — Feedback closes the loop / 回授令系統形成閉環

For a plant `G(s)` and controller `C(s)` under unity negative feedback, the reference-to-output transfer function is `T(s)=C(s)G(s)/(1+C(s)G(s))`. The denominator `1+C(s)G(s)` determines closed-loop poles. For `G(s)=1/(s+1)` and proportional `C(s)=2`, `T(s)=2/(s+3)` and the pole is `−3 rad/s`; the time constant is `1/3 s`. Feedback changes dynamics, not just the static error. The interpretation of feedback and practical implementation effects is central to MIT 16.30 [1].

對被控對象 `G(s)` 及單位負回授控制器 `C(s)`，參考輸入至輸出的傳遞函數為 `T(s)=C(s)G(s)/(1+C(s)G(s))`。分母 `1+C(s)G(s)` 決定閉迴路極點。若 `G(s)=1/(s+1)`、比例控制器 `C(s)=2`，則 `T(s)=2/(s+3)`，極點為 `−3 rad/s`，時間常數為 `1/3 s`。回授會改變系統動態，而不只改變穩態誤差。

### MM2 — A model is a map from state to evolution / 模型把狀態映射到演化

A linear time-invariant model is `ẋ=Ax+Bu`, `y=Cx+Du`. State `x` stores the minimum information needed to predict future evolution under an input. For a mass-spring-damper system, `m ẍ+c ẋ+kx=u`, choose `x₁=x`, `x₂=ẋ`; then `A=[[0,1],[-k/m,-c/m]]`, `B=[[0],[1/m]]`. With `m=1 kg`, `c=2 N·s/m`, `k=5 N/m`, the second row of `A` is `[-5,-2]` and acceleration has units `m/s²`. State-space representation supports multi-input, multi-output analysis [1,2].

線性時不變模型寫成 `ẋ=Ax+Bu`、`y=Cx+Du`。狀態 `x` 保留在給定輸入下預測未來所需的最少資訊。對質量－彈簧－阻尼系統 `m ẍ+c ẋ+kx=u`，令 `x₁=x`、`x₂=ẋ`，則 `A=[[0,1],[-k/m,-c/m]]`、`B=[[0],[1/m]]`。當 `m=1 kg`、`c=2 N·s/m`、`k=5 N/m`，`A` 第二列為 `[-5,-2]`，加速度單位為 `m/s²`。狀態空間表示亦適用於多輸入、多輸出分析 [1,2]。

### MM3 — Authority depends on reachability and sensing / 控制能力取決於可達性與可觀測性

The controllability matrix is `𝒞=[B,AB,…,Aⁿ⁻¹B]`; full rank means every state can be reached in finite time for an unconstrained LTI model. The observability matrix is `𝒪=[C;CA;…;CAⁿ⁻¹]`; full rank means the initial state can be reconstructed from output history. For a two-state system, rank 2 is required. Pole placement cannot stabilize an uncontrollable unstable mode, and an observer cannot infer an unobservable state. MIT 16.30 treats these as design prerequisites [1].

可控性矩陣為 `𝒞=[B,AB,…,Aⁿ⁻¹B]`；對無限制的線性時不變模型，滿秩代表可在有限時間內把系統帶到任意狀態。可觀性矩陣為 `𝒪=[C;CA;…;CAⁿ⁻¹]`；滿秩代表可由輸出歷史重建初始狀態。二階系統需要秩為 2。極點配置不能穩定不可控的不穩定模態，觀測器也不能推斷不可觀測狀態 [1]。

### MM4 — LQR trades state error against effort / LQR 在狀態誤差與控制力度間取捨

For `ẋ=Ax+Bu`, continuous LQR minimizes `J=∫₀∞(xᵀQx+uᵀRu)dt`, with `Q⪰0`, `R≻0`. The solution is `u=−Kx`, where `K=R⁻¹BᵀP` and `P` solves `AᵀP+PA−PBR⁻¹BᵀP+Q=0`. Larger state weights penalize deviations more; larger input weights penalize effort. For scalar integrator `ẋ=u`, `Q=4`, `R=1`, the positive Riccati solution is `P=2`, so `u=−2x`. Python Control's `lqr` returns gain, Riccati solution, and closed-loop poles [2].

對 `ẋ=Ax+Bu`，連續 LQR 最小化 `J=∫₀∞(xᵀQx+uᵀRu)dt`，其中 `Q⪰0`、`R≻0`。解為 `u=−Kx`，`K=R⁻¹BᵀP`，而 `P` 滿足代數 Riccati 方程 `AᵀP+PA−PBR⁻¹BᵀP+Q=0`。提高狀態權重會加重偏差懲罰；提高輸入權重會加重控制力度懲罰。對純積分器 `ẋ=u`，若 `Q=4`、`R=1`，正 Riccati 解為 `P=2`，控制律即 `u=−2x` [2]。

### MM5 — MPC makes constraints part of the decision / MPC 把限制直接納入決策

At each sample, MPC predicts `xₖ₊₁=Axₖ+Buₖ` over a finite horizon and minimizes a cost such as `Σ(xᵀQx+uᵀRu)+x_NᵀQ_fx_N`, subject to state and actuator limits. It applies the first optimal input, measures again, and resolves. This receding-horizon optimization can handle explicit constraints, but depends on model quality and available computation; Schwenzer et al. (2021) review these engineering trade-offs [4].

每個取樣時刻，MPC 以 `xₖ₊₁=Axₖ+Buₖ` 在有限預測視窗內預測，最小化 `Σ(xᵀQx+uᵀRu)+x_NᵀQ_fx_N`，並滿足狀態及致動器限制。控制器只執行第一個最優輸入，重新量測後再求解。滾動視窗可直接處理限制，但效果依賴模型品質及可用計算資源；Schwenzer 等人（2021）回顧了這些工程取捨 [4]。

## 3 design divergences / 三組設計分歧（3DG）

### DG1 — Pole placement or LQR? / 極點配置還是 LQR？

Pole placement directly specifies closed-loop eigenvalues and is easy to explain when a response target is known. It does not by itself encode actuator effort, and aggressive poles can demand large inputs. LQR chooses gains by an explicit quadratic state/input cost, but its tuning weights are design choices rather than unique physical truths. MIT’s course covers both pole placement and deterministic LQR [1]; compare them on the same model and input limit instead of declaring a universal winner.

極點配置直接指定閉迴路特徵值，已知響應目標時容易說明；但它本身不會懲罰控制力度，過快的極點可能要求很大輸入。LQR 依明確的狀態／輸入二次代價選增益，但權重是設計者選擇，並非唯一的物理真值。MIT 課程同時涵蓋兩種方法 [1]；應在同一模型與輸入限制下比較，而非宣稱某方法永遠較佳。

### DG2 — PID simplicity or MPC constraint handling? / PID 的簡潔還是 MPC 的限制處理？

PID is computationally light and familiar in industry. MPC is attractive when actuator or state constraints and preview matter, but it requires an online optimization and a sufficiently useful model. Schwenzer et al. (2021) describe MPC’s model-based prediction and computational burden [4]. For a well-behaved single loop, begin with PID; adopt MPC when a measured requirement such as coupled constraints justifies the added model and computation.

PID 計算量低，工業應用成熟。當致動器或狀態限制、前瞻規劃很重要時，MPC 有吸引力，但需要在線求解最佳化問題及足夠可靠的模型。Schwenzer 等人（2021）說明 MPC 的模型預測方式及計算負擔 [4]。單一且表現良好的控制迴路可先用 PID；只有在耦合限制等明確需求值得額外模型與運算時，才採用 MPC。

### DG3 — Full-state feedback or estimated-state feedback? / 全狀態回授還是估測狀態回授？

Full-state feedback `u=−Kx` assumes the state is measured. In practice, encoders may provide position while velocity is estimated from noisy samples; an observer adds dynamics and a noise/model trade-off. Kalman’s 1960 paper established a recursive filtering formulation for linear estimation [5]. Use direct state feedback when sensors truly supply the required state with adequate quality; otherwise validate observer error and closed-loop behavior together.

全狀態回授 `u=−Kx` 假設狀態均可量測。實務上，編碼器可能只提供位置，速度則需由含雜訊的取樣估算；觀測器會引入額外動態，並帶來雜訊與模型誤差的取捨。Kalman 於 1960 年提出線性估測的遞迴濾波架構 [5]。只有當感測器能以足夠品質直接提供所需狀態時才採直接回授；否則需一併驗證觀測誤差及閉迴路表現。

## 10 deep questions / 十個深度問題（10Q）

1. **What is the difference between open-loop and closed-loop poles? / 開迴路與閉迴路極點有何分別？** Explain using `G(s)=1/(s+1)` and `C=2`.
2. **Why does a stable plant not guarantee a stable feedback loop? / 為何穩定被控對象不保證閉迴路穩定？** Use the characteristic equation and a chosen controller.
3. **What physical units belong to each entry of A and B? / A、B 各元素應有甚麼物理單位？** Derive for a mass-spring-damper model.
4. **How can a system be controllable but poorly controllable in practice? / 系統如何在理論上可控、實際上卻難控制？** Discuss actuator bounds and conditioning.
5. **What does increasing R do in LQR, and what does it not guarantee? / 增大 LQR 的 R 有甚麼作用，又不能保證甚麼？** Discuss control effort and constrained actuator behavior.
6. **When does an observer amplify measurement noise? / 觀測器何時會放大量測雜訊？** Relate observer poles to bandwidth.
7. **How does sampling period affect a continuous-time design? / 取樣週期如何影響連續時間設計？** Compare discretization and intersample behavior.
8. **Why can integral action worsen a saturated actuator response? / 為何積分作用會令飽和致動器的響應惡化？** Explain windup and one remedy.
9. **Which MPC constraints are physical, and which are tuning conveniences? / 哪些 MPC 限制源自物理，哪些只是調校便利？** Justify bounds and feasibility slack.
10. **What evidence is needed before moving a simulated Panda controller to hardware? / 模擬 Panda 控制器轉到實機前需要甚麼證據？** Include timing, safety limits, model error, and failure response.

## 5 deep dives / 五個深度解析（5DD）

### DD1 — From force balance to state-space / 從力平衡到狀態空間

Start with Newton’s law `m ẍ+c ẋ+kx=u`. Selecting position and velocity as states converts a second-order equation into two first-order equations. This exposes the matrix structure needed for stability, reachability, and feedback design. With `m=1 kg`, `c=2 N·s/m`, `k=5 N/m`, a 1 N force initially at rest gives `ẍ(0)=1 m/s²`.

由牛頓定律 `m ẍ+c ẋ+kx=u` 開始。把位置與速度選作狀態，就能把二階方程改寫成兩條一階方程，並顯示穩定性、可達性及回授設計所需的矩陣結構。若 `m=1 kg`、`c=2 N·s/m`、`k=5 N/m`，系統初始靜止時施加 1 N 力，則 `ẍ(0)=1 m/s²`。

### DD2 — Stability is a property of the interconnection / 穩定性屬於互聯系統

A plant can be stable alone while feedback makes the combined system unstable. For a negative-feedback loop, closed-loop poles are roots of `1+C(s)G(s)=0`; delay and unmodelled dynamics change that equation. Therefore inspect the complete loop, including sensor filtering, actuator dynamics, computation delay, and sign conventions. MIT explicitly includes implementation issues such as nonlinearity and delay in its learning outcomes [1].

被控對象單獨穩定，不代表接上回授後仍穩定。負回授閉迴路極點是 `1+C(s)G(s)=0` 的根；延遲及未建模動態都會改變此方程。因此要檢查完整迴路，包括感測器濾波、致動器動態、計算延遲及正負號。MIT 課程亦將非線性與延遲等實作問題列為學習成果 [1]。

### DD3 — State estimation is part of the controller / 狀態估測本身就是控制器的一部分

When only `y=Cx+v` is measured, an observer propagates a model and corrects it using output residual `y−C x̂`. A high observer bandwidth can reduce lag but may inject more measurement noise into `x̂`; a low bandwidth filters noise but estimates changing states more slowly. The controller should be tested with the estimator and realistic sensor noise in the loop, not with perfect simulated state access. Kalman (1960) is the foundational recursive linear-estimation reference [5].

當量測只有 `y=Cx+v`，觀測器會先用模型推進狀態，再以輸出殘差 `y−C x̂` 修正估計。提高觀測器頻寬可減少延遲，卻可能把更多量測雜訊帶入 `x̂`；降低頻寬可濾除雜訊，但對變動狀態的估算較慢。控制器應與估測器及合理感測雜訊一同測試，不應依賴完美狀態讀取。Kalman（1960）是遞迴線性估測的基礎文獻 [5]。

### DD4 — MPC’s advantage is also its engineering obligation / MPC 的優勢亦帶來工程責任

MPC optimizes predicted motion subject to bounds. That is valuable when limits are central to the task, such as joint position or torque. The optimization must still finish before the next control update, and predictions are only as useful as the model. Schwenzer et al. (2021) identify computational burden and implementation strategies as practical concerns [4]. Log solver status and deadline misses; never silently reuse a stale command as if it were a new solution.

MPC 在限制條件下最佳化預測運動。當關節位置或扭矩等限制是任務核心時，這項能力很有用。但最佳化必須在下次控制更新前完成，預測品質亦取決於模型。Schwenzer 等人（2021）把計算負擔及實作策略列為實務關注點 [4]。應記錄求解器狀態與逾時；不可把過期命令當成新解而不作標示。

### DD5 — Simulation evidence is not hardware evidence / 模擬證據不等於實機證據

A simulator helps isolate algorithms and reproduce test cases, but it does not automatically reproduce friction, backlash, communication jitter, payload variation, or emergency-stop behavior. ROS 2 control’s architecture explicitly separates controller and hardware components and coordinates read-update-write operations [3]. A safe progression is offline analysis, simulation, bounded low-energy tests, then supervised deployment under approved robot safety procedures.

模擬器有助隔離演算法及重現測試案例，但不會自動重現摩擦、齒隙、通訊抖動、負載變化或急停行為。ROS 2 control 架構明確區分控制器與硬體元件，並協調讀取、更新及寫入 [3]。安全流程應依次為離線分析、模擬、有界低能量測試，再按核准的機械人安全程序監督部署。

## 10 worked solutions / 十個解題示範（10SL）

Each block is an executable Python 3 command using only the standard library. The equations and computed outputs are shown alongside the code.

每個程式區塊都是只用 Python 標準函式庫即可執行的 Python 3 指令，並列出方程及數值結果。

### SL1 — Closed-loop pole / 閉迴路極點

`G(s)=1/(s+1)`, `C=2` gives `T=2/(s+3)`, so pole `−3 rad/s`, time constant `τ=1/3 s`.

```python
pole = -1 - 2
print(pole, -1 / pole)
```

Expected: `-3 0.3333333333333333`. / 預期輸出如上。

### SL2 — Initial acceleration / 初始加速度

At rest, `x=ẋ=0`, so `ẍ=(u−c ẋ−kx)/m=1/1=1 m/s²` for `u=1 N` and `m=1 kg`.

```python
m, c, k, force, x, v = 1.0, 2.0, 5.0, 1.0, 0.0, 0.0
accel = (force - c*v - k*x) / m
print(f"{accel:.1f} m/s^2")
```

### SL3 — Eigenvalues of a second-order plant / 二階系統特徵值

For `m=1`, `c=2`, `k=5`, characteristic polynomial is `s²+2s+5`; roots are `−1±2j rad/s`.

```python
import cmath
roots = [(-2 + cmath.sqrt(4 - 20))/2, (-2 - cmath.sqrt(4 - 20))/2]
print(roots)
```

### SL4 — Controllability rank / 可控性矩陣秩

For `A=[[0,1],[-5,-2]]`, `B=[[0],[1]]`, `AB=[[1],[-2]]`; hence `𝒞=[[0,1],[1,-2]]`, determinant `−1`, rank 2.

```python
import numpy as np
A = np.array([[0., 1.], [-5., -2.]])
B = np.array([[0.], [1.]])
C = np.hstack((B, A @ B))
print(C.tolist(), round(float(np.linalg.det(C))))
```

### SL5 — LQR scalar integrator / 純積分器 LQR

For `ẋ=u`, `Q=4`, `R=1`: Riccati equation is `−P²+4=0`, positive solution `P=2`, so `K=2` and closed-loop pole `−2`.

```python
import math
Q, R = 4.0, 1.0
P = math.sqrt(Q * R)
K = P / R
print(P, K, -K)
```

### SL6 — Exact discrete update / 精確離散更新

For `ẋ=−x+u` with zero-order-held `u=1`, `x(0)=0`, after `T=0.1 s`, `x(T)=1−e^(−0.1)=0.09516`.

```python
import math
T = 0.1
x = 1.0 - math.exp(-T)
print(f"{x:.5f}")
```

### SL7 — Sampled feedback step / 取樣回授步進

For `ẋ=−x+u`, feedback `u=−2x` gives `ẋ=−3x`. Exact sampled update at `T=0.1 s` is `x₁=e^(−0.3)x₀`; with `x₀=1`, `x₁≈0.74082`.

```python
import math
x0, T = 1.0, 0.1
x1 = math.exp(-3*T) * x0
print(f"{x1:.5f}")
```

### SL8 — One-step constrained MPC choice / 一步受限 MPC 選擇

Let `x₁=x₀+u`, `x₀=1`, and minimize `x₁²+0.1u²` subject to `−0.5≤u≤0.5`. The unconstrained minimizer is `u=−1/1.1≈−0.909`; clipping to the feasible interval gives `u*=−0.5`, `x₁=0.5`.

```python
u_free = -1.0 / 1.1
u = max(-0.5, min(0.5, u_free))
x1 = 1.0 + u
print(f"u={u:.1f}, x1={x1:.1f}")
```

### SL9 — Saturation and integral windup / 飽和與積分累積

If the requested command is `u_raw=Kp e+I=12` but actuator limit is `5`, applied command is `5`. The excess `7` must not be treated as delivered actuator effort; conditional integration can freeze the integrator when error would deepen saturation.

```python
raw, limit = 12.0, 5.0
applied = max(-limit, min(limit, raw))
print(f"raw={raw:.1f}, applied={applied:.1f}")
```

### SL10 — MPC timing margin / MPC 計算時限餘裕

At a `100 Hz` controller rate, the update period is `10 ms`. A solver taking `8 ms` leaves `2 ms` for communication and scheduling; a `12 ms` solve misses the deadline by `2 ms`.

```python
period_ms, solve_ms = 10.0, 8.0
print(f"margin={period_ms-solve_ms:.1f} ms")
```

## Capstone deliverable / 期末專題交付物

Implement one simulated tracking task with a documented plant model, reference trajectory, feedback law, actuator bounds, and sample period. Compare a baseline PID or pole-placement controller against LQR; add constrained MPC only if the task has a constraint that warrants it. Provide a reproducible Python script, plots of reference/output/error/control input, and a short failure analysis covering at least one model mismatch and one timing or saturation case. Record simulator version, configuration, units, and random seed. For a ROS 2 implementation, identify the command/state interfaces and controller update rate; the official framework documents the Controller Manager, Resource Manager, and hardware interfaces [3]. Do not connect an experimental controller to hardware without the required supervision and safety approval.

實作一項模擬追蹤任務，記錄被控模型、參考軌跡、回授律、致動器限制及取樣週期。以基準 PID 或極點配置與 LQR 比較；只有在任務有值得處理的限制時才加入 MPC。提交可重現 Python 程式、參考值／輸出／誤差／控制輸入圖，以及簡短失效分析，至少涵蓋一項模型偏差及一項計時或飽和案例。記錄模擬器版本、設定、單位及隨機種子。若使用 ROS 2，列明命令／狀態介面及控制器更新頻率；官方文件說明 Controller Manager、Resource Manager 及硬體介面 [3]。未經監督及安全批准，不得把實驗控制器連接到實機。

## 5 course-specific diagrams / 五張本課專屬圖（5MR）

### Diagram 1 — Course concept map / 課程概念圖

```mermaid
mindmap
  root((Advanced Control))
    Model
      Transfer function
      State space
      Linearization
    Analyze
      Stability
      Controllability
      Observability
    Design
      PID
      Pole placement
      LQR
      Observer
      MPC
    Implement
      Sampling
      Saturation
      Delay
      ROS 2 control
    Validate
      Simulation
      Constraints
      Logs
      Failure analysis
```

### Diagram 2 — Controller selection / 控制器選擇

```mermaid
flowchart TD
    A[Define plant and requirement] --> B{Hard coupled constraints?}
    B -->|Yes| C{Model and solve time adequate?}
    C -->|Yes| D[Evaluate constrained MPC]
    C -->|No| E[Use simpler safe baseline]
    B -->|No| F{State model and sensors available?}
    F -->|Yes| G[Compare pole placement and LQR]
    F -->|No| H[Start with PID and improve sensing/model]
    D --> I[Validate limits and timing]
    E --> I
    G --> I
    H --> I
```

### Diagram 3 — Receding-horizon MPC loop / MPC 滾動視窗循環

```mermaid
sequenceDiagram
    participant S as Sensors
    participant E as State estimate
    participant O as MPC optimizer
    participant A as Actuator
    participant P as Plant
    S->>E: measured output y(k)
    E->>O: estimated state xhat(k)
    O->>O: predict and optimize within bounds
    O->>A: apply first command u(k)
    A->>P: physical/simulated input
    P->>S: next measured output
```

### Diagram 4 — State-space feedback and observer / 狀態回授與觀測器

```mermaid
flowchart LR
    R[Reference r] --> SUM((Error / tracking law))
    Y[Measured output y] --> OBS[Observer: xhat]
    OBS --> FB[State feedback u = -K xhat]
    FB --> LIM[Actuator limits]
    LIM --> PLANT[Plant: xdot = Ax + Bu]
    PLANT --> Y
    PLANT -. hidden state .-> OBS
```

### Diagram 5 — Safe validation ladder / 安全驗證階梯

```mermaid
stateDiagram-v2
    [*] --> ModelCheck
    ModelCheck --> OfflineTest: equations and units pass
    OfflineTest --> Simulation: tests reproducible
    Simulation --> BoundedTrial: limits and timing pass
    BoundedTrial --> SupervisedDeployment: safety approval
    Simulation --> ModelCheck: mismatch found
    BoundedTrial --> Simulation: unsafe response
    SupervisedDeployment --> [*]: monitored and documented
```

## References / 參考資料

[1]: https://ocw.mit.edu/courses/16-30-feedback-control-systems-fall-2010/ "MIT OpenCourseWare 16.30 Feedback Control Systems"
[2]: https://python-control.readthedocs.io/en/latest/statesp.html "Python Control Systems Library State Space Analysis and Design"
[3]: https://control.ros.org/lyrical/doc/getting_started/getting_started.html "ROS 2 Control Getting Started"
[4]: https://doi.org/10.1007/s00170-021-07682-3 "Schwenzer et al. Review on model predictive control: an engineering perspective"
[5]: https://doi.org/10.1115/1.3662552 "Kalman 1960 A New Approach to Linear Filtering and Prediction Problems"

### Source notes / 來源註記

MIT OCW 16.30 identifies its subject as state-space control design and analysis, including robustness, implementation effects, and nonlinear-system linearization [1]. The Python Control Systems Library documents `lqr` as minimizing a quadratic state/input cost through the Riccati equation and returning gain, Riccati solution, and closed-loop eigenvalues [2]. ROS 2 control documents the Controller Manager’s role in coordinating controller updates and hardware read/write [3]. Schwenzer, Ay, Bergs, and Abel’s 2021 review describes MPC as model-based prediction with potentially constrained optimization and discusses computational burden [4]. Kalman’s 1960 paper is the foundational primary source for recursive linear filtering and prediction [5].
