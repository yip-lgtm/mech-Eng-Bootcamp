# MAEG4050 Modern Control Systems Analysis and Design

**Phase 3 · Robotics and advanced control**  
**課程定位｜Course scope:** CUHK MAEG4050 covers continuous- and discrete-time state-space representation, transition matrices, stability, controllability and observability, pole-placement control, state estimation, emulation design, discrete design, and case studies.[1] This guide follows that scope; it is a self-study map, not an official term-by-term syllabus.

## Learning route and prerequisites

Start with linear algebra, eigenvalues, differential equations, Laplace transforms, and feedback fundamentals. Represent a plant as `ẋ=Ax+Bu, y=Cx+Du` in continuous time or `x[k+1]=A_dx[k]+B_du[k], y[k]=C_dx[k]+D_du[k]` in discrete time. Use the continuous model for analysis and initial design, then design directly in discrete time when sampling and implementation matter. The course's verified topic list does not specify weekly sequencing or assessment weights.[1]

By the end, derive state models from differential equations; compute transition matrices and assess stability; test controllability and observability; design pole-placement feedback and a state observer; discretize models; distinguish emulation from direct discrete design; and validate a sensor-based robotics example in simulation.[1][3][4]

## 5MM — five mental models

### 1. State is a sufficient summary of the past

For an LTI plant, `ẋ=Ax+Bu` and `y=Cx+Du`. The state is chosen so the current state and future input determine future output. The solution is `x(t)=e^{A(t−t₀)}x(t₀)+∫[t₀,t]e^{A(t−τ)}Bu(τ)dτ`; `e^{At}` propagates initial conditions while the integral accounts for input history. For `A=[[0,1],[-4,-3]]`, the state `[position, velocity]ᵀ` has poles `−1,−2 s⁻¹`, so both free-response modes decay. State-space representation and state-transition analysis are central to the official course scope.[1] **English:** State is a compact predictor, not necessarily a directly measured quantity. **中文：** 狀態是能預測未來的精簡描述，不一定可直接量度。

### 2. Controllability asks whether actuators can reach every mode

For `ẋ=Ax+Bu`, form `𝒞=[B, AB, …, Aⁿ⁻¹B]`. Full row rank means every state is reachable in finite time for an unconstrained linear model. Example: `A=[[0,1],[0,0]]`, `B=[[0],[1]]` gives `𝒞=[[0,1],[1,0]]`, rank 2. The input first changes acceleration (second state), and system evolution couples that effect into position. For a stable system, the reachability Gramian `Wc=∫₀∞e^{At}BBᵀe^{Aᵀt}dt` measures direction-dependent input authority; minimum energy to reach `x_f` from zero over a fixed horizon is `x_fᵀWc⁻¹x_f` when the finite-horizon Gramian is nonsingular. Kalman's 1960 work established controllability and observability as central system concepts.[2][3]

### 3. Observability asks whether sensors reveal every mode

For `y=Cx`, form `𝒪=[Cᵀ,(CA)ᵀ,…,(CAⁿ⁻¹)ᵀ]ᵀ`; full column rank means the initial state can be reconstructed from input/output observations over a finite interval.[3] With `A=[[0,1],[-4,-3]]` and position-only sensor `C=[1,0]`, `𝒪=[[1,0],[0,1]]`, rank 2: velocity is inferred from the changing position. A stable system's observability Gramian `Wo=∫₀∞e^{Aᵀt}CᵀCe^{At}dt` indicates which state directions produce distinguishable outputs. Poor conditioning can make a formally observable state practically noisy to estimate.

### 4. Feedback relocates modes, but not without cost

With `u=−Kx`, the closed-loop matrix is `A−BK`. If the pair `(A,B)` is controllable, state feedback can assign its poles (with limits for repeated/robust assignments). For the double integrator `A=[[0,1],[0,0]]`, `B=[0,1]ᵀ`, choosing `K=[5,4]` gives characteristic polynomial `s²+4s+5` and poles `−2±j`. Faster poles usually demand larger actuator effort and amplify sensitivity to model error and noise. Pole location is one performance dimension, not a robustness certificate.[4]

### 5. Sampling changes the plant seen by the controller

Under zero-order hold with sample period `T`, `A_d=e^{AT}` and `B_d=∫₀ᵀe^{Aτ}B dτ`. Continuous pole `s` maps to discrete pole `z=e^{sT}`; stable discrete poles lie inside the unit circle. A continuous pole `−2 s⁻¹` sampled at `T=0.1 s` maps to `z=e^{−0.2}=0.8187`. Emulation designs continuous feedback then discretizes it; direct discrete design chooses the implemented `z`-plane dynamics. They are not generally equivalent at a finite sample period, a distinction reflected in the official MAEG4050 topic list.[1]

## 3DG — three design disagreements

### 1. State-space synthesis or frequency-domain loop shaping?

**State-space view:** matrix models handle coupled multi-input/multi-output plants, state estimation, and pole assignment in one framework. Kalman's 1960 system theory and the modern course scope establish its analytical reach.[2][1] **Frequency-domain view:** Bode and Nyquist plots expose bandwidth, gain/phase margins, resonances, and unmodelled high-frequency behavior directly. **Resolution:** use state-space to model and synthesize coupled robot axes; check loop margins and frequency response before deployment. The tools answer different questions, so neither replaces the other.

### 2. Pole placement or optimal LQR?

**Pole-placement view:** directly express desired transient modes and make the design interpretable. **LQR view:** minimize `J=∫₀∞(xᵀQx+uᵀRu)dt`; the stabilizing solution of `AᵀP+PA−PBR⁻¹BᵀP+Q=0` gives `K=R⁻¹BᵀP` for `u=−Kx`. Stanford EE363 derives this law and Riccati equation.[5] **Resolution:** choose pole placement for transparent low-order specifications; choose LQR when state and actuator penalties have defensible units and trade-offs. Neither design alone guarantees robustness to all plant uncertainty.

### 3. Emulation first or design directly in discrete time?

**Emulation view:** design a continuous controller, then discretize it; this preserves a familiar continuous-time interpretation and is useful when sampling is fast relative to closed-loop bandwidth. **Direct discrete view:** optimize the sampled model and digital implementation, accounting for hold, sampling period, and discrete poles from the start. CUHK explicitly lists both emulation design and discrete design.[1] **Resolution:** compare both on the exact sampled plant, actuator limits, and latency. A lower sampling period does not by itself fix quantization, delay, saturation, or noisy derivatives.

## 10Q — questions for deep understanding

1. What information must be included in `x` for `ẋ=f(x,u)` to predict future output without retaining the full past?
2. Why does full rank of `[B,AB,…,Aⁿ⁻¹B]` establish reachability, and what changes when input saturation is present?
3. For `A=diag(−1,−3)` and `B=[1,0]ᵀ`, which mode cannot be controlled, and is the system stabilizable?
4. How does position-only sensing reveal velocity in a damped oscillator, and when does sampling destroy that information?
5. Why can two state-space realizations have different state coordinates but identical input-output behavior?
6. What does a small singular value of the finite-horizon observability matrix imply for sensor noise and state reconstruction?
7. What practical trade-off follows from moving a closed-loop pole farther left?
8. In LQR, how do multiplying `R` by 100 and holding `Q` fixed change the controller's relative aversion to input effort?
9. For sample interval `T=0.05 s`, where does continuous pole `−10 s⁻¹` map in the z-plane, and why does this not capture delay or aliasing by itself?
10. A soft gripper measures chamber pressure and fingertip force. Which state variables would you include, and how would you test whether the chosen sensor set can distinguish them?

## 5DD — five deep dives

### 1. State realization and transition matrix

**English.** For `ẋ=Ax+Bu`, the matrix exponential `Φ(t,t₀)=e^{A(t−t₀)}` is the state-transition matrix of a time-invariant system. It maps the initial condition to its unforced future. A realization is not unique: an invertible coordinate transform `z=Tx` changes matrices to `(TAT⁻¹, TB, CT⁻¹, D)` without changing input-output behavior. Minimal realizations remove uncontrollable or unobservable state components.

**中文。** 對 `ẋ=Ax+Bu`，時不變系統的狀態轉移矩陣是 `Φ(t,t₀)=e^{A(t−t₀)}`，將初始狀態映射到無輸入時的未來。實現並非唯一：可逆座標變換 `z=Tx` 會把矩陣改為 `(TAT⁻¹, TB, CT⁻¹, D)`，但輸入輸出不變。最小實現會刪去不可控或不可觀的狀態部分。

### 2. Stability is a property of modes and the operating model

**English.** A continuous LTI equilibrium is asymptotically stable when every eigenvalue of `A` has negative real part. A discrete LTI equilibrium is asymptotically stable when every eigenvalue of `A_d` is strictly inside the unit circle. For a scalar mechanical mode `ẋ=−2x`, the response is `x(t)=x(0)e^{−2t}`; after `1 s`, 13.53% of the initial value remains. Stability of the linearized model is local evidence near its operating point, not a guarantee under contact, saturation, or large robot motion.

**中文。** 連續 LTI 平衡點漸近穩定的條件是 `A` 的所有特徵值實部為負；離散 LTI 系統則要求 `A_d` 所有特徵值嚴格位於單位圓內。對 `ẋ=−2x`，響應為 `x(t)=x(0)e^{−2t}`；一秒後剩下初值的 13.53%。線性化模型的穩定性只描述工作點附近，不能保證接觸、飽和或機械臂大幅運動時仍穩定。

### 3. Reachability, stabilizability, and actuator limits

**English.** Controllability asks whether all states can be reached. Stabilizability is weaker: every uncontrollable mode must already be stable. Thus `A=diag(−1,2)`, `B=[1,0]ᵀ` is not controllable, but it is not stabilizable either because the unstable `+2` mode is unreachable. In contrast, `A=diag(−1,−2)` with the same `B` is stabilizable. These linear tests assume unconstrained actuation; a reachable state under unbounded input may be infeasible under a real motor's voltage and current limits.[3][4]

**中文。** 可控性問所有狀態是否都可到達；可穩定性要求較弱，只要求不可控模態本身穩定。因此 `A=diag(−1,2)`、`B=[1,0]ᵀ` 不可控，也不可穩定，因為不穩定的 `+2` 模態無法控制。相反地，`A=diag(−1,−2)` 配相同 `B` 則可穩定。這些線性測試假設輸入不受限制；無限輸入下可到達的狀態，可能超出馬達電壓或電流限制。

### 4. Observer dynamics and separation

**English.** A Luenberger observer uses `x̂̇=Ax̂+Bu+L(y−Cx̂)`. With error `e=x−x̂`, `ė=(A−LC)e`; observability allows `L` to assign observer poles. If feedback uses `u=−Kx̂`, the combined linear closed-loop eigenvalues are those of `A−BK` and `A−LC`, so controller and observer can be designed separately under the standard model assumptions. Very fast observer poles can amplify measurement noise and create large correction signals; “five times faster” is a heuristic, not a theorem.[4]

**中文。** Luenberger 觀測器為 `x̂̇=Ax̂+Bu+L(y−Cx̂)`。令誤差 `e=x−x̂`，則 `ė=(A−LC)e`；若系統可觀，可配置觀測器極點。以 `u=−Kx̂` 回授時，在標準線性模型假設下，合併系統的特徵值由 `A−BK` 與 `A−LC` 的特徵值組成，因此兩部分可分開設計。觀測器極點設得很快會放大量測雜訊並造成大的修正訊號；「快五倍」是經驗法則，不是定理。[4]

### 5. LQR, estimation, and noise assumptions

**English.** LQR balances state penalty `Q` against input penalty `R`; its gain follows from the algebraic Riccati equation when a stabilizing solution exists. Kalman's 1960 paper derives an optimal linear filtering method and explicitly identifies its duality with the noise-free regulator problem.[2] The Kalman filter estimates states under a stochastic model with process and measurement-noise covariances. LQG combines an LQR controller with a Kalman estimator, but good nominal separation does not guarantee strong robustness to plant uncertainty. Stanford's treatment gives the continuous LQR objective and Riccati derivation.[5]

**中文。** LQR 在狀態懲罰 `Q` 與輸入懲罰 `R` 間取捨；存在穩定化解時，其增益由代數 Riccati 方程求得。Kalman 1960 年論文推導最佳線性濾波方法，並明確指出它與無雜訊調節器問題的對偶關係。[2] Kalman filter 依過程雜訊和量測雜訊協方差估測狀態。LQG 將 LQR 與 Kalman 估測器結合，但名義模型下的分離性不保證對植物不確定性有強健性。Stanford 講義列出連續 LQR 目標函數及 Riccati 推導。[5]

## 10SL — worked solutions with executable Python

Each cell is a complete Python 3 program using NumPy. Install once with `python3 -m pip install numpy`. Run each code block separately. Numerical rank checks use a tolerance appropriate to the scale of each example.

### 1. Solve a state-space initial-value problem

For `A=[[0,1],[-4,-3]]`, `x(0)=[1,0]`, the matrix exponential gives the unforced trajectory. The modal roots solve `s²+3s+4=0`, giving `−1.5±j√7/2 s⁻¹`.

```python
import numpy as np
from scipy.linalg import expm
A = np.array([[0., 1.], [-4., -3.]])
x0 = np.array([1., 0.])
for t in (0., 0.5, 1.):
    print(t, expm(A*t) @ x0)
print("poles:", np.linalg.eigvals(A))
```

**答案｜Answer:** All eigenvalues have negative real part. This equilibrium is asymptotically stable; the printed states decay toward zero. **中文：** 特徵值實部皆負，平衡點漸近穩定；列印狀態會趨近零。

### 2. Compute controllability rank

Use the double integrator `A=[[0,1],[0,0]]`, `B=[0,1]ᵀ`. The controllability matrix has rank 2.

```python
import numpy as np
A = np.array([[0., 1.], [0., 0.]])
B = np.array([[0.], [1.]])
C = np.hstack([np.linalg.matrix_power(A, k) @ B for k in range(2)])
print(C)
print("rank:", np.linalg.matrix_rank(C))
assert np.linalg.matrix_rank(C) == 2
```

**答案｜Answer:** `𝒞=[[0,1],[1,0]]`, rank 2; both position and velocity states are reachable. **中文：** `𝒞=[[0,1],[1,0]]`，秩為 2；位置與速度狀態均可到達。

### 3. Find the hidden unactuated mode

Set `A=diag(−1,2)` and `B=[1,0]ᵀ`. The second state has an unstable eigenvalue but no input path.

```python
import numpy as np
A = np.diag([-1., 2.])
B = np.array([[1.], [0.]])
Ctrb = np.hstack([np.linalg.matrix_power(A, k) @ B for k in range(2)])
print("controllability rank:", np.linalg.matrix_rank(Ctrb))
print("open-loop poles:", np.linalg.eigvals(A))
```

**答案｜Answer:** Rank is 1, not 2. The uncontrollable eigenvalue `+2` is unstable, so the pair is not stabilizable by state feedback. **中文：** 秩為 1，低於 2；不可控的 `+2` 特徵值不穩定，因此不能以狀態回授穩定整個系統。

### 4. Test observability from position-only sensing

For a spring-mass-damper mode with `A=[[0,1],[-4,-3]]`, the sensor measures position `C=[1,0]`.

```python
import numpy as np
A = np.array([[0., 1.], [-4., -3.]])
C = np.array([[1., 0.]])
Obs = np.vstack([C @ np.linalg.matrix_power(A, k) for k in range(2)])
print(Obs)
print("rank:", np.linalg.matrix_rank(Obs))
assert np.linalg.matrix_rank(Obs) == 2
```

**答案｜Answer:** `𝒪=[[1,0],[0,1]]`; position history reveals both states in the ideal continuous model. **中文：** `𝒪=[[1,0],[0,1]]`；理想連續模型中，位置歷史足以辨識兩個狀態。

### 5. Design pole-placement feedback by coefficient matching

For the double integrator with `u=−Kx`, choose desired poles `−2±j`. Their polynomial is `s²+4s+5`, so `K=[5,4]`.

```python
import numpy as np
A = np.array([[0., 1.], [0., 0.]])
B = np.array([[0.], [1.]])
K = np.array([[5., 4.]])
print("closed-loop poles:", np.linalg.eigvals(A - B @ K))
assert np.allclose(np.sort_complex(np.linalg.eigvals(A-B@K)),
                    np.sort_complex(np.array([-2+1j, -2-1j])))
```

**答案｜Answer:** `eig(A−BK)=−2±j`. This coefficient-matching design assumes full-state feedback and no actuator saturation. **中文：** 閉環極點為 `−2±j`；設計假設狀態全可量得且致動器未飽和。

### 6. Design an observer gain by dual pole placement

For the same oscillator and `C=[1,0]`, choose observer poles `−5,−6`. Let `L=[l₁,l₂]ᵀ`; matching the polynomial of `A−LC` gives `l₁=8`, `l₂=2`.

```python
import numpy as np
A = np.array([[0., 1.], [-4., -3.]])
C = np.array([[1., 0.]])
L = np.array([[8.], [2.]])
print("observer poles:", np.linalg.eigvals(A - L @ C))
assert np.allclose(np.sort(np.linalg.eigvals(A-L@C)), [-6., -5.])
```

**答案｜Answer:** The error poles are `−5` and `−6`. Faster convergence should be weighed against sensor-noise amplification. **中文：** 誤差極點為 `−5` 與 `−6`；加快收斂時仍要考慮感測雜訊放大。

### 7. Convert a continuous pole to its sampled equivalent

A continuous pole `s=−2 s⁻¹` sampled at `T=0.1 s` maps to `z=e^{sT}`.

```python
import math
s, T = -2.0, 0.1
z = math.exp(s*T)
print(f"z={z:.6f}")
assert 0.0 < z < 1.0
```

**答案｜Answer:** `z=0.818731`, inside the unit circle. **中文：** `z=0.818731`，位於單位圓內，因此對應離散模態穩定。

### 8. Calculate exact zero-order-hold matrices

For the double integrator and `T=0.1 s`, exact ZOH gives `A_d=[[1,T],[0,1]]`, `B_d=[T²/2,T]ᵀ`.

```python
import numpy as np
T = 0.1
Ad = np.array([[1., T], [0., 1.]])
Bd = np.array([[T*T/2], [T]])
print("Ad=\n", Ad)
print("Bd=\n", Bd)
assert np.allclose(Bd[:, 0], [0.005, 0.1])
```

**答案｜Answer:** The constant input acts on acceleration throughout the sample, producing `0.005 m` position increment per `1 m/s²` input and `0.1 m/s` velocity increment. **中文：** 每個取樣期間輸入持續作用於加速度；單位加速度輸入造成位置增量 `0.005 m`、速度增量 `0.1 m/s`。

### 9. Solve scalar discrete LQR Riccati equation

For `x[k+1]=0.9x[k]+u[k]`, `Q=1`, `R=1`, the scalar algebraic Riccati equation is `P=Q+A²P−(ABP)²/(R+B²P)`.

```python
import numpy as np
A, B, Q, R = 0.9, 1.0, 1.0, 1.0
P = 1.0
for _ in range(10000):
    Pn = Q + A*A*P - (A*B*P)**2/(R + B*B*P)
    if abs(Pn-P) < 1e-13:
        break
    P = Pn
K = (B*P*A)/(R+B*B*P)
print(f"P={P:.6f}, K={K:.6f}, closed pole={A-B*K:.6f}")
assert P > 0 and abs(A-B*K) < 1
```

**答案｜Answer:** Iteration converges to positive `P`; the resulting feedback has a closed-loop pole inside the unit circle. The convention is `u=−Kx`. **中文：** 迭代收斂至正 `P`；按 `u=−Kx` 慣例，閉環極點位於單位圓內。

### 10. Simulate a sensor-based gripper state estimate

Consider `x=[pressure, force]ᵀ`, `A=[[-1,1],[2,-3]] s⁻¹`, and pressure-only `C=[1,0]`. The observation matrix has rank 2 because pressure dynamics depend on force.

```python
import numpy as np
A = np.array([[-1., 1.], [2., -3.]])
C = np.array([[1., 0.]])
Obs = np.vstack([C, C @ A])
print("observability matrix=\n", Obs)
print("rank:", np.linalg.matrix_rank(Obs))
assert np.linalg.matrix_rank(Obs) == 2
```

**答案｜Answer:** In this illustrative model, pressure-only observation distinguishes both states over time. A real gripper needs an experimentally identified model; adding direct force sensing can improve noise tolerance and transient reconstruction. **中文：** 在此示例模型中，壓力隨時間的變化可區分兩個狀態。實際夾爪須以實驗辨識模型；直接加入力感測可提升抗雜訊能力及暫態重建品質。

## 5MR — five course-specific diagrams

### 1. From mechanical plant to state realization

```mermaid
flowchart LR
    M[Mass spring damper plant] --> E[Choose position and velocity states]
    E --> S[Build A B C D model]
    S --> T[Compute state transition matrix]
    T --> Y[Predict measured output]
```

### 2. Controllability and observability dual tests

```mermaid
flowchart TD
    P[Linear model A B C] --> C1[Form controllability matrix]
    P --> O1[Form observability matrix]
    C1 --> C2{Rank equals n?}
    O1 --> O2{Rank equals n?}
    C2 -->|Yes| A1[All modes reachable]
    C2 -->|No| A2[Inspect uncontrollable modes and stabilizability]
    O2 -->|Yes| A3[All states reconstructible]
    O2 -->|No| A4[Inspect sensor placement and unobservable modes]
```

### 3. Pole-placement feedback design loop

```mermaid
flowchart LR
    Spec[Transient and effort requirements] --> Poles[Choose desired poles]
    Poles --> Rank[Check controllability]
    Rank -->|Full rank| Gain[Compute K for u equals minus Kx]
    Rank -->|Deficient| Model[Revise actuator or target modes]
    Gain --> Sim[Simulate nonlinearities and limits]
    Sim --> Check{Performance and margins acceptable?}
    Check -->|No| Poles
    Check -->|Yes| Implement[Validate on hardware]
```

### 4. Observer-based robot feedback

```mermaid
sequenceDiagram
    participant Plant as Gripper plant
    participant Sensor as Pressure and force sensors
    participant Observer as State observer
    participant Controller as Feedback controller
    Plant->>Sensor: Sample pressure and fingertip force
    Sensor->>Observer: Deliver y[k]
    Observer->>Observer: Predict xhat and correct residual
    Observer->>Controller: Provide estimated state
    Controller->>Plant: Apply bounded actuator command
    Plant-->>Observer: Evolve to next sample
```

### 5. Continuous emulation versus direct discrete design

```mermaid
flowchart TD
    Plant[Continuous mechanical plant] --> Sample[Choose sampling period and hold]
    Sample --> Model[Compute Ad and Bd]
    Model --> Branch{Design route}
    Branch -->|Emulation| Cdesign[Design continuous controller]
    Cdesign --> Discretize[Discretize controller]
    Branch -->|Direct| Ddesign[Design from sampled model]
    Discretize --> Compare[Compare sampled closed-loop behavior]
    Ddesign --> Compare
    Compare --> Validate[Check delay noise saturation and tracking]
```

## Robotics case study: soft-gripper force regulation

Use two candidate state variables: chamber pressure deviation `p` in kPa and fingertip force deviation `f` in N. Use the input `v`, normalized valve command, and outputs `[p,f]` from the pressure and force sensors. A local identified model has the form `ẋ=Ax+Bv`, `y=Cx`; estimate its matrices from small perturbations around a fixed grasp. This case study is a proposed exercise, not a published parameter set.

The analysis should report eigenvalues, controllability and observability ranks, and singular values. Add a disturbance representing object compliance or leakage. Compare a controller designed for the nominal plant with one tested across the perturbed models. Enforce valve and pressure limits in simulation. Log setpoint tracking, peak force, settling time, integrated squared error, and maximum command. Compare continuous pole-placement emulated at the target sample period against direct discrete pole placement. If pressure and force sensor noise make the force estimate poor, adjust sensor placement or filtering rather than simply moving observer poles faster.

**Deliverable｜交付物:** one-page model definition with units and operating point; tested Python or equivalent simulation; rank and singular-value results; controller and observer gains; sample time and actuator constraints; plots for nominal and perturbed runs; a short engineering note that states which assumptions are unsupported by the measurements.

## Completion checklist

- [ ] Derive continuous state equations and verify units.
- [ ] Compute `Φ(t)=e^{At}` and classify continuous-time stability.
- [ ] Verify controllability, stabilizability, observability, and conditioning.
- [ ] Design pole-placement state feedback and observer; test saturation and noise.
- [ ] Derive zero-order-hold `A_d,B_d`; compare emulation and direct discrete design.
- [ ] Submit the soft-gripper case study with reproducible code, plots, assumptions, and measured units.

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering course descriptions"
[2]: https://www.cs.cmu.edu/~motionplanning/papers/sbp_papers/k/Kalman1960.pdf "Kalman 1960 A New Approach to Linear Filtering and Prediction Problems"
[3]: https://ocw.mit.edu/courses/6-241j-dynamic-systems-and-control-spring-2011/2f03f88e1a714f3ccdb0b7b3f05a2c55_MIT6_241JS11_chap24.pdf "MIT Dynamic Systems and Control Chapter 24 Observability"
[4]: https://ctms.engin.umich.edu/CTMS/index.php?example=Introduction&section=ControlStateSpace "University of Michigan Control Tutorials State-Space Methods"
[5]: https://ee363.stanford.edu/archive/lectures/clqr.pdf "Stanford EE363 Lecture 4 Continuous-Time Linear Quadratic Regulator"
