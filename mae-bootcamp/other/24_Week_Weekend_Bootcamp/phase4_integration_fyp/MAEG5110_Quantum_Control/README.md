# MAEG5110 Quantum Control and Quantum Information

**Phase 4 | Priority: ★★ | Course guide / 課程指南**  
**Why it belongs here:** A specialist, long-horizon extension of mechatronics. It connects control theory with quantum dynamics, sensing and information; it is not a method for the current robot hardware.

## Course purpose and learning outcomes

CUHK describes MAEG5110 as an introduction to quantum information science covering basic quantum mechanics, entanglement and measurement, modeling and control of quantum systems, quantum error correction, quantum communication and quantum information theory. The official course list confirms the code and title **MAEG5110 Quantum Control and Quantum Information**. [1] [2]

After this guide, a learner should be able to represent qubit states and measurements; calculate simple gate and measurement outcomes; write closed- and open-system dynamics; distinguish kinematic reachability from dynamical controllability; test a small control model with Lie closure; explain a basic repetition code; and identify which ideas transfer to engineering practice.

Suggested route: study 5MM, then 5DD and 10SL, and use 10Q to check understanding. The five diagrams are concept maps. This elective is Phase 4 context, not a prerequisite for the bootcamp robot build.

## 5MM — five mental models

### 1. A state is a ray or density operator, not a classical probability list

A normalized pure state is $|\psi\rangle=\alpha|0\rangle+\beta|1\rangle$, with $|\alpha|^2+|\beta|^2=1$. A global phase changes no measurement statistics, so pure states are rays. For $|+\rangle=(|0\rangle+|1\rangle)/\sqrt2$, measuring $Z$ gives each outcome with probability $1/2$. Its density operator is $\rho=|+\rangle\langle+|=\tfrac12\begin{bmatrix}1&1\\1&1\end{bmatrix}$. The off-diagonal entries encode coherence and distinguish this state from the mixed state $I/2$. / 純態以向量表示，但整體相位不可觀測；密度矩陣同時描述純態與混態。$|+\rangle$ 與 $I/2$ 的 $Z$ 測量機率相同，卻有不同的相干項。 [3]

### 2. Measurement is a probabilistic state update

For projectors $P_m$, the Born rule is $p(m)=\mathrm{Tr}(P_m\rho)$ and, when $p(m)>0$, the conditional state is $\rho_m=P_m\rho P_m/p(m)$. For $|+\rangle$ and a $Z$ measurement, $p(0)=p(1)=1/2$; outcome 0 leaves $|0\rangle$. Measurement is both an information channel and a state update, not simply the reading of a pre-existing classical bit. / 投影測量以 Born 定律給出結果機率，並依結果更新狀態，因此後續控制也會改變。 [3]

### 3. Hamiltonian control generates reachable unitary motion

For a closed system, $\dot U(t)=-iH(t)U(t)/\hbar$, with $H(t)=H_0+\sum_k u_k(t)H_k$. If $H=\hbar\Omega X/2$ and $t=\pi/\Omega$, then $U=e^{-i\pi X/2}=-iX$, a bit flip up to a global phase. Inputs select trajectories; available Hamiltonians constrain which trajectories exist. / 封閉系統的控制訊號調節 Hamiltonian，生成可達的酉演化；漂移項和控制項共同限制軌跡。

### 4. Controllability is a Lie-algebra reachability question

For a finite-dimensional closed system, generate a Lie algebra from skew-Hermitian operators $-iH_k/\hbar$ by taking linear combinations and commutators. For a qubit with independent $X$ and $Z$ controls, $[X,Z]=-2iY$ supplies the third Pauli direction. With unrestricted signed controls, this generates the full $su(2)$ action up to global phase. This conclusion is about the stated model; it does not remove limits from bounded amplitude, bandwidth, drift uncertainty or decoherence. [4] / Lie 代數描述模型容許的可達酉運動；控制限制和環境雜訊仍須另行處理。

### 5. Open-system control must budget for information loss

A Markovian open system can be modeled by $\dot\rho=-i[H,\rho]/\hbar+\sum_j\gamma_j(L_j\rho L_j^\dagger-\tfrac12\{L_j^\dagger L_j,\rho\})$. For dephasing with $L=Z$ and coefficient $\gamma/2$, coherence decays as $\rho_{01}(t)=e^{-\gamma t}\rho_{01}(0)$. At $\gamma=0.2\,\mathrm{s}^{-1}$ and $t=5\,\mathrm{s}$, the factor is $e^{-1}\approx0.368$. A unitary pulse can redirect a state but cannot generally recover information irreversibly lost to an unobserved environment. [5] / Markov 開放系統可用 Lindblad 生成元建模；退相干會衰減相干項，控制設計必須納入此損失。

## 3DG — three consequential disagreements

### 1. What does controllability mean?

**View A:** Complete unitary controllability is a clean target: every unitary on the Hilbert space should be reachable. **View B:** State-transfer or observable controllability may better match an engineering task; requiring every unitary can overstate the need. Schirmer, Pullen and Solomon (2003) distinguish complete, density-matrix and pure-state controllability. The resolution is to specify the task, state space and admissible controls before claiming a system is controllable. [4]

### 2. Is open-loop pulse design or measurement feedback preferable?

**View A:** Calibrated open-loop pulses avoid measurement back-action, detector latency and feedback overhead. **View B:** Closed-loop methods can adapt to drift and use measurement information; Schirmer et al. discuss settings in which feedback has advantages, particularly when dissipation limits open-loop reachability. Neither wins universally. Compare bandwidth, observability, noise, latency and objective for the platform. [4]

### 3. Which application should engineers prioritize: computation, communication or sensing?

**View A:** Computation and error correction offer a programmable platform and motivate quantum control. **View B:** A sensing task may use a narrower quantum advantage without a large fault-tolerant computer. CUHK’s course description includes computation-adjacent information, communication and correction topics but does not rank application readiness. Compare application-specific resources and validation requirements rather than assuming a universal timeline. [1] [3]

## 10Q — questions that test understanding

1. For $|\psi\rangle=\sqrt{3/4}|0\rangle+e^{i\phi}\sqrt{1/4}|1\rangle$, what are the $Z$ probabilities, and which outcomes can depend on $\phi$?
2. Verify $\mathrm{Tr}(\rho)=1$ and $\rho^2=\rho$ for a pure qubit. Why does $I/2$ fail the second test?
3. If $|+\rangle$ is measured in the $Z$ basis and gives 1, what is the conditional state and the probability of next measuring 0 in the same basis?
4. Show that $(|00\rangle+|11\rangle)/\sqrt2$ cannot factor into single-qubit states. Find its reduced states.
5. Why can one unitary not clone both $|0\rangle|0\rangle\mapsto|0\rangle|0\rangle$ and $|+\rangle|0\rangle\mapsto|+\rangle|+\rangle$? [6]
6. For $H(t)=\hbar[\Delta Z+u(t)X]/2$, identify drift and actuator terms. What changes if $u(t)$ is amplitude-bounded?
7. Calculate $[X,Z]$. Which Pauli direction is generated, and what does this imply for a qubit with $X$ and $Z$ controls?
8. For pure dephasing at rate $\gamma$, find coherence after $t=1/\gamma$. Why are computational-basis populations unchanged?
9. Give one condition under which measurement feedback could help and one cost that may make it worse than open-loop control.
10. Which transferable skill matters most to a mechanical/automation engineer: state-space modeling, optimization, estimation or feedback design? Name a plausible quantum-sensing interface and one gap before calling it a robot upgrade.

## 5DD — five deep dives

### DD1. Superposition, mixtures and density operators

**English.** A state vector contains amplitudes, not classical ignorance probabilities. Relative phase appears through interference: $|+\rangle$ and $|-\rangle=(|0\rangle-|1\rangle)/\sqrt2$ both give uniform $Z$ outcomes, but an $X$ measurement distinguishes them. The matrix $|+\rangle\langle+|$ has off-diagonal entries $+1/2$; the equal mixture of $|0\rangle$ and $|1\rangle$ is $I/2$, with zero off-diagonal entries. Nielsen and Chuang (2010 anniversary edition) use density operators as a common language for quantum information. [3]

**中文。** 態向量的振幅不是經典的未知機率。相對相位會透過干涉顯現：$|+\rangle$ 和 $|-\rangle$ 在 $Z$ 測量都各有一半機率，但 $X$ 測量能區分兩者。$|+\rangle\langle+|$ 的非對角元素為 $+1/2$；$|0\rangle$ 與 $|1\rangle$ 的等機率混合態則是非對角元素為零的 $I/2$。密度矩陣因此把相干與經典混合分開。

### DD2. Entanglement is correlation not reducible to local states

**English.** For $|\Phi^+\rangle=(|00\rangle+|11\rangle)/\sqrt2$, tracing out either qubit gives $\rho_A=\rho_B=I/2$, although the pair is pure. Computational-basis measurements are perfectly correlated. The Schmidt decomposition shows that a bipartite pure state is entangled exactly when more than one Schmidt coefficient is nonzero. Entanglement supports communication and error correction but does not permit faster-than-light signaling. [3]

**中文。** 對 $|\Phi^+\rangle$，對其中一個 qubit 做偏跡，另一個的局部態是 $I/2$；整體仍是純態。計算基底測量的結果完全相關。Schmidt 分解指出，雙體純態有多於一個非零 Schmidt 係數時便是糾纏態。糾纏可用於通訊與糾錯，但不能超光速傳訊。

### DD3. Measurement turns quantum states into classical records

**English.** A projective measurement uses orthogonal projectors $P_m$ with $\sum_mP_m=I$. The Born probability is $p(m)=\mathrm{Tr}(P_m\rho)$. An unconditioned, non-selective measurement maps $\rho$ to $\sum_mP_m\rho P_m$, removing coherence between measured eigenspaces. General instruments use Kraus operators $M_m$ satisfying $\sum_mM_m^\dagger M_m=I$. The measurement basis is part of sensing and control design. [3]

**中文。** 投影測量以互相正交的 $P_m$ 表示，且 $\sum_mP_m=I$。Born 機率為 $p(m)=\mathrm{Tr}(P_m\rho)$；若不保留單次結果，非選擇性測量會把態映射成 $\sum_mP_m\rho P_m$，消除不同本徵子空間間的相干。Kraus 算子 $M_m$ 可描述更一般的測量，並滿足 $\sum_mM_m^\dagger M_m=I$。量測基底是感測和控制設計的一部分。

### DD4. The control system is bilinear in state and input

**English.** Schrödinger dynamics with $H=H_0+\sum_ku_kH_k$ is linear in the state vector but bilinear in state and control. For a density operator, $\dot\rho=-i[H_0,\rho]/\hbar+\sum_ku_k(-i[H_k,\rho]/\hbar)$. Actuators and reachable sets remain useful classical ideas, but quantum states lie on a constrained complex space and measurement changes them. Schirmer, Pullen and Solomon (2003) connect Hamiltonian structure to reachable motion. [4]

**中文。** 當 $H=H_0+\sum_ku_kH_k$ 時，Schrödinger 方程對態向量線性，卻同時依賴狀態和輸入，呈雙線性形式。密度矩陣方程可寫成漂移項加各控制輸入乘以交換子項。致動器和可達集合等經典概念仍有用途，但量子態位於受約束的複數空間，測量也會改變狀態。Lie 代數把 Hamiltonian 結構和可達運動連結起來。

### DD5. Open-system dynamics and error correction

**English.** Environmental coupling produces relaxation or dephasing. Under Markov and time-homogeneous assumptions, a completely positive trace-preserving semigroup has a Lindblad generator. Jump operators describe channels such as amplitude damping or dephasing. Quantum error correction does not copy an unknown state: it encodes logical information across physical qubits and measures syndromes that reveal error type without directly measuring the logical state. The three-qubit bit-flip code corrects one $X$ error, but not arbitrary single-qubit errors. [5] [3]

**中文。** 與環境耦合會造成能量弛豫或退相干。在 Markov 與時間齊次假設下，完全正且保跡的半群可用 Lindblad 生成元描述。跳躍算子對應振幅阻尼或退相干等通道。量子糾錯不是複製未知態，而是把邏輯資訊編碼到多個實體 qubit，再量測 syndrome 辨認錯誤類型，同時避免直接量測邏輯態。三-qubit bit-flip code 能更正一個 $X$ 錯誤，但不能更正任意單 qubit 錯誤。

## 10SL — worked solutions with executable Python

Each snippet is standalone Python 3. Snippets using NumPy require `python3 -m pip install numpy`; the library is used only for matrix arithmetic.

### SL1. Born probabilities

For $|\psi\rangle=\sqrt{3/4}|0\rangle+i\sqrt{1/4}|1\rangle$, probabilities are $3/4$ and $1/4$. Phase does not affect a $Z$ measurement. / $Z$ 測量機率為 $3/4$ 與 $1/4$；相位不改變此基底機率。

```python
import math
alpha, beta = math.sqrt(3/4), 1j * math.sqrt(1/4)
p0, p1 = abs(alpha)**2, abs(beta)**2
assert abs(p0 + p1 - 1) < 1e-12
print(p0, p1)  # 0.75 0.25
```

### SL2. Density-matrix purity

For $|+\rangle$, $\rho=\frac12[[1,1],[1,1]]$ and $\mathrm{Tr}(\rho^2)=1$. The equal mixture $I/2$ has purity $1/2$. / 純態 purity 為 1；完全混合 qubit 的 purity 為 $1/2$。

```python
import numpy as np
plus = np.array([1, 1], dtype=complex) / np.sqrt(2)
rho = np.outer(plus, plus.conj())
mixed = np.eye(2, dtype=complex) / 2
assert np.allclose(np.trace(rho), 1)
assert np.allclose(np.trace(rho @ rho), 1)
assert np.allclose(np.trace(mixed @ mixed), 0.5)
print(rho)
```

### SL3. Projective measurement update

Measuring $|+\rangle$ in $Z$ gives $p(0)=p(1)=1/2$. Given result 1, the updated state is $|1\rangle$. / 得到結果 1 後，狀態成為 $|1\rangle$。

```python
import numpy as np
psi = np.array([1, 1], dtype=complex) / np.sqrt(2)
P0, P1 = np.diag([1, 0]), np.diag([0, 1])
p0 = np.vdot(psi, P0 @ psi).real
p1 = np.vdot(psi, P1 @ psi).real
post1 = P1 @ psi / np.sqrt(p1)
assert np.allclose([p0, p1], [0.5, 0.5])
assert np.allclose(post1, [0, 1])
print(p0, p1, post1)
```

### SL4. Bell-state correlations

$|\Phi^+\rangle$ gives 00 or 11, each with probability $1/2$; its reduced state is $I/2$. / Bell 態兩個局部約化態均為完全混合態。

```python
import numpy as np
bell = np.array([1, 0, 0, 1], dtype=complex) / np.sqrt(2)
probs = np.abs(bell)**2
assert np.allclose(probs, [0.5, 0, 0, 0.5])
M = bell.reshape(2, 2)
rho_a = M @ M.conj().T
assert np.allclose(rho_a, np.eye(2) / 2)
print(probs, rho_a)
```

### SL5. No-cloning by inner-product preservation

A unitary preserves inner products. The input overlap between $|0\rangle|0\rangle$ and $|+\rangle|0\rangle$ is $1/\sqrt2$; the proposed cloned outputs overlap by $1/2$. They cannot both be outputs of one unitary. Wootters and Zurek published this result in 1982. [6] / 輸入與輸出內積不同，故不存在同一酉算子完成這兩種複製。

```python
import math
input_overlap = 1 / math.sqrt(2)
cloned_output_overlap = 1 / 2
assert not math.isclose(input_overlap, cloned_output_overlap)
print(input_overlap, cloned_output_overlap)
```

### SL6. A $\pi$ pulse around $X$

For $H=\hbar\Omega X/2$ and $t=\pi/\Omega$, $U=\exp(-i\pi X/2)=-iX$. Ignoring global phase, $|0\rangle$ becomes $|1\rangle$. / 脈衝實現 bit flip，整體相位不影響物理結果。

```python
import numpy as np
from math import pi
X = np.array([[0, 1], [1, 0]], dtype=complex)
U = np.cos(pi/2) * np.eye(2) - 1j * np.sin(pi/2) * X
out = U @ np.array([1, 0], dtype=complex)
assert np.allclose(out, [0, -1j])
print(out)
```

### SL7. Lie closure for two control axes

Pauli matrices satisfy $[X,Z]=-2iY$. Independent $X$ and $Z$ Hamiltonian directions therefore generate $Y$, completing the three-dimensional $su(2)$ algebra. / 交換子補出第三個 Pauli 方向。

```python
import numpy as np
X = np.array([[0, 1], [1, 0]], dtype=complex)
Y = np.array([[0, -1j], [1j, 0]], dtype=complex)
Z = np.array([[1, 0], [0, -1]], dtype=complex)
comm = X @ Z - Z @ X
assert np.allclose(comm, -2j * Y)
print(comm)
```

### SL8. Exponential dephasing

For $\rho_{01}(t)=e^{-\gamma t}\rho_{01}(0)$, at $t=1/\gamma$ coherence is $e^{-1}$ of its initial value. If $\gamma=0.2\,\mathrm{s}^{-1}$, this is 5 s. / 一個時間常數後剩下約 0.368 的初始相干。

```python
import math
gamma = 0.2  # s^-1
t = 1 / gamma
factor = math.exp(-gamma * t)
assert abs(factor - math.exp(-1)) < 1e-12
print(t, factor)  # 5.0, 0.367879...
```

### SL9. Three-qubit repetition-code syndrome

For a single flip $X_2$ on qubit 2, checks $Z_1Z_2$ and $Z_2Z_3$ return $(-1,-1)$. The syndrome identifies the location without reading the logical bit. / syndrome 定位 bit flip，而非讀出邏輯值。

```python
import numpy as np
I = np.eye(2, dtype=complex)
Z = np.diag([1, -1]).astype(complex)
X = np.array([[0, 1], [1, 0]], dtype=complex)
kron = np.kron
checks = [kron(kron(Z, Z), I), kron(kron(I, Z), Z)]
zero = np.array([1, 0], dtype=complex)
logical0 = kron(kron(zero, zero), zero)
error_state = kron(kron(I, X), I) @ logical0
syndrome = [round(np.vdot(error_state, C @ error_state).real) for C in checks]
assert syndrome == [-1, -1]
print(syndrome)
```

### SL10. Bloch-vector purity

For $\rho=(I+\mathbf r\cdot\boldsymbol\sigma)/2$, $\mathrm{Tr}(\rho^2)=(1+|\mathbf r|^2)/2$. Pure states have $|\mathbf r|=1$; the maximally mixed state has $|\mathbf r|=0$. / Bloch 球面代表純 qubit，球心代表完全混合態。

```python
import numpy as np
r = np.array([0.6, 0.0, 0.8])
purity = (1 + np.dot(r, r)) / 2
assert abs(np.linalg.norm(r) - 1) < 1e-12
assert abs(purity - 1) < 1e-12
r_mixed = np.zeros(3)
assert (1 + np.dot(r_mixed, r_mixed)) / 2 == 0.5
print(purity)
```

## 5MR — five course-specific diagrams

### MR1. State representation and measurement update

```mermaid
flowchart LR
  A[Prepare state rho / 制備量子態] --> B[Choose observable and basis / 選擇可觀測量與基底]
  B --> C[Born probabilities: p_m = Tr P_m rho]
  C --> D[Record outcome m / 記錄結果]
  D --> E[Conditional update: rho_m = P_m rho P_m / p_m]
  E --> F[Next control or measurement / 下一步控制或量測]
```

### MR2. Hamiltonian control and reachable set

```mermaid
flowchart TD
  A[Drift H0 / 漂移 Hamiltonian] --> C[H = H0 + sum u_k H_k]
  B[Control Hamiltonians Hk / 控制 Hamiltonian] --> C
  D[Admissible waveforms u_kt / 可用控制波形] --> C
  C --> E[Propagator U with derivative dU/dt = -i H U / hbar]
  E --> F[Reachable subgroup G from Lie closure]
  F --> G[Target test: state transfer or unitary / 目標可達性]
```

### MR3. Closed versus open-system model

```mermaid
flowchart LR
  A[Initial rho] --> B[Hamiltonian commutator term]
  C[Environment and channels L_j] --> D[Dissipator with jump operators and rates]
  B --> E[Master equation for rho]
  D --> E
  E --> F[Predicted state and observables]
  F --> G[Pulse design, measurement, or feedback]
```

### MR4. Lie-algebra test for a controlled qubit

```mermaid
flowchart TD
  A[Specify H0 and control Hk] --> B[Convert to skew-Hermitian generators]
  B --> C[Compute commutators]
  C --> D{New independent directions?}
  D -- Yes --> C
  D -- No --> E[Compare closure with su2 or u2]
  E --> F[State scope: closed model, bounds, target]
```

### MR5. Bit-flip error-correction cycle

```mermaid
sequenceDiagram
  participant L as Logical qubit
  participant P as Physical qubits
  participant S as Syndrome ancillas
  participant R as Recovery controller
  L->>P: Encode alpha|0>+beta|1> as alpha|000>+beta|111>
  P->>P: Possible single X error
  P->>S: Measure parity checks Z1Z2 and Z2Z3
  S-->>R: Return syndrome without logical readout
  R->>P: Apply identified X correction
```

## Link to the Phase 4 hybrid-system project

Quantum control is not a direct controller for the bootcamp robot. Transferable engineering practices include explicit state-space modeling, reachability analysis, estimation with noisy measurements, constrained input design and separating model assumptions from hardware limits. A future sensing connection would need a specified transducer, interface electronics, calibration plan, operating environment and evidence of improvement over a classical sensor. Treat quantum sensing as research context, not a promised performance upgrade.

## Completion checks

- [ ] Explain coherent superposition versus classical mixture.
- [ ] Calculate a projective measurement and conditional state update.
- [ ] State what Lie-algebra controllability proves and its model limits.
- [ ] Compare open-loop and feedback control for a specified noise and measurement model.
- [ ] Work through the three-qubit bit-flip syndrome and state its correction limit.
- [ ] Connect one quantum-control idea to Phase 4 without claiming direct hardware applicability.

## References

[1]: https://www4.mae.cuhk.edu.hk/msc-in-mae/ "CUHK MAE MSc course descriptions"
[2]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2024/07/MAEG_Course-List_20240724.pdf "CUHK MAEG course list applicable for 2024-25"
[3]: https://doi.org/10.1017/CBO9780511976667 "Nielsen and Chuang, Quantum Computation and Quantum Information"
[4]: https://arxiv.org/abs/quant-ph/0302121 "Schirmer, Pullen and Solomon, Controllability of Quantum Systems"
[5]: https://doi.org/10.1007/BF01608499 "Lindblad, On the generators of quantum dynamical semigroups"
[6]: https://doi.org/10.1038/299802a0 "Wootters and Zurek, A single quantum cannot be cloned"
