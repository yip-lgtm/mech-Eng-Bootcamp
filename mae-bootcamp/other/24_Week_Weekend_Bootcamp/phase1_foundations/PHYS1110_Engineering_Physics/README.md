# PHYS1110 Engineering Physics: Mechanics and Thermodynamics

**Phase 1 foundations｜優先級：高**
**工程物理：力學及熱力學｜週末訓練營第一階段**

PHYS1110 is CUHK’s introductory calculus-based engineering physics course in mechanics and thermodynamics. Its published scope includes vectors, force and motion, free-body diagrams, work and energy, momentum and impulse, torque and rotation, equilibrium, gravitation, ideal fluids, oscillations, waves and sound, thermodynamics, and heat transfer. Engineering applications supplement those topics.[1]
PHYS1110 是中大以微積分為基礎的工程物理課程，主題為力學及熱力學。官方課程說明涵蓋向量、力與運動、隔離體圖、功與能量、動量與衝量、力矩與轉動、平衡、引力、理想流體、振動、波與聲音、熱力學及熱傳；課程亦以工程應用補充理論。[1]

This guide follows the official course scope. It does not treat electromagnetism or quantum physics as PHYS1110 core topics. The 24-week bootcamp places this document in Phase 1; use it as a course guide, problem set, and engineering-lab bridge rather than as a week-by-week timetable.
本指南跟從官方課程範圍，不把電磁學或量子物理列作 PHYS1110 核心內容。此文件位於 24 週訓練營的 Phase 1，供課程導讀、練習及工程實驗連結使用，並非逐週課表。

## Learning outcomes and study route｜學習成果與研習路徑

By the end, you should be able to translate a physical situation into a diagram and a mathematical model; solve translational and rotational motion with Newton’s laws, energy, and momentum; test static equilibrium; apply conservation laws to fluids and oscillators; connect wave speed, frequency, and wavelength; and use the first law of thermodynamics with an explicit sign convention.
完成研習後，應能把實際情境轉成示意圖及數學模型；以牛頓定律、能量和動量解平移與轉動問題；檢查靜力平衡；把守恆定律應用於流體與振子；連繫波速、頻率及波長；並按清晰的正負號約定運用熱力學第一定律。

Recommended sequence: vectors and units → forces and motion → work, energy, and momentum → torque, rotation, and equilibrium → gravitation and fluids → oscillation, waves, and sound → thermal physics and heat transfer. For each topic, first draw the system boundary, then state assumptions and signs, then calculate, then check units and limiting cases.
建議次序：向量與單位 → 力與運動 → 功、能量與動量 → 力矩、轉動與平衡 → 引力與流體 → 振動、波與聲音 → 熱物理與熱傳。每題先畫出系統邊界，再列假設和正負號，完成計算後檢查單位及極限情況。

## 5 mental models｜五個核心心智模型

### 1. Choose the system before choosing the law｜先定系統，再選定律

A free-body diagram shows external forces on the chosen object; internal forces occur in pairs within a multi-object system and do not appear as a net external force. Newton’s second law is \(\sum \vec F_{ext}=m\vec a_{CM}\) for a fixed-mass system. Newton published the three laws in *Principia* in 1687.[2] For a 0.30 kg cart pulled horizontally by 1.50 N on a frictionless track, \(a=F/m=5.00\;\mathrm{m\,s^{-2}}\). The answer has acceleration units, not velocity units.
隔離體圖只列所選物體受到的外力；若研究多物體系統，內力成對出現，不構成系統的淨外力。對固定質量系統，牛頓第二定律寫作 \(\sum \vec F_{ext}=m\vec a_{CM}\)。牛頓於 1687 年在《自然哲學的數學原理》刊出三大運動定律。[2] 0.30 kg 小車在無摩擦軌道上受 1.50 N 水平力，故 \(a=F/m=5.00\;\mathrm{m\,s^{-2}}\)。答案是加速度單位，不是速度單位。

### 2. Work transfers energy; energy bookkeeping ignores the path details｜功轉移能量；能量帳本不必逐段追蹤路徑

For constant force, \(W=\vec F\cdot\Delta\vec r\); in general, \(W=\int \vec F\cdot d\vec r\). The work–kinetic-energy theorem gives \(W_{net}=\Delta K\), where \(K=\tfrac12mv^2\). A 2.0 kg object accelerated from rest to 3.0 m/s gains \(9.0\;\mathrm J\) of kinetic energy. If only conservative forces act, \(K+U\) is constant; friction transfers mechanical energy into thermal energy rather than destroying total energy.
定力作功為 \(W=\vec F\cdot\Delta\vec r\)；一般情況則為 \(W=\int \vec F\cdot d\vec r\)。功與動能定理為 \(W_{net}=\Delta K\)，其中 \(K=\tfrac12mv^2\)。質量 2.0 kg 的物體由靜止加速至 3.0 m/s，動能增加 \(9.0\;\mathrm J\)。只有保守力作功時，\(K+U\) 守恆；摩擦把機械能轉成熱能，而非令總能量消失。

### 3. Momentum tracks interaction over time｜動量追蹤一段時間內的相互作用

Impulse is \(\vec J=\int\vec F\,dt=\Delta\vec p\), with \(\vec p=m\vec v\). For an isolated system, total momentum is conserved even when kinetic energy is not. A 0.20 kg trolley moving at 2.0 m/s sticks to a stationary 0.30 kg trolley: \(v_f=(0.20\times2.0)/(0.50)=0.80\;\mathrm{m\,s^{-1}}\). The collision loses kinetic energy to deformation, sound, and heat.
衝量為 \(\vec J=\int\vec F\,dt=\Delta\vec p\)，動量為 \(\vec p=m\vec v\)。孤立系統的總動量守恆，即使動能未必守恆。0.20 kg 小車以 2.0 m/s 撞上靜止的 0.30 kg 小車並黏合，則 \(v_f=(0.20\times2.0)/(0.50)=0.80\;\mathrm{m\,s^{-1}}\)。碰撞動能轉為形變、聲音和熱。

### 4. Torque and angular momentum describe rotation｜力矩與角動量描述轉動

For a rigid body about a fixed axis, \(\sum\tau=I\alpha\), \(L=I\omega\), and rotational kinetic energy is \(K_{rot}=\tfrac12I\omega^2\). A 0.20 m wrench acted on perpendicularly by 30 N gives \(\tau=6.0\;\mathrm{N\,m}\). The lever arm is the perpendicular distance to the force line, not always the tool’s full length. Static equilibrium requires both \(\sum\vec F=0\) and \(\sum\tau=0\).
對固定軸剛體，\(\sum\tau=I\alpha\)、\(L=I\omega\)，轉動動能為 \(K_{rot}=\tfrac12I\omega^2\)。30 N 的力垂直施於 0.20 m 扳手，產生 \(\tau=6.0\;\mathrm{N\,m}\)。力臂是力作用線至轉軸的垂直距離，不一定等於工具全長。靜力平衡須同時滿足 \(\sum\vec F=0\) 及 \(\sum\tau=0\)。

### 5. Conservation laws meet boundary conditions｜守恆定律必須配合邊界條件

For steady incompressible flow, \(A_1v_1=A_2v_2\); along a streamline for ideal flow, \(p+\tfrac12\rho v^2+\rho gh=constant\). For waves, \(v=f\lambda\). For thermal systems, with work \(W\) done by the system, \(\Delta U=Q-W\). These equations need stated conditions: a system boundary, steady flow, negligible viscosity, or a defined heat/work sign convention. A formula without its assumptions is not yet a physical model.
穩定不可壓縮流滿足 \(A_1v_1=A_2v_2\)；理想流體沿流線滿足 \(p+\tfrac12\rho v^2+\rho gh=constant\)。波動滿足 \(v=f\lambda\)。若 \(W\) 定義為系統對外作功，熱力學第一定律為 \(\Delta U=Q-W\)。這些方程須先說明條件，例如系統邊界、穩定流、忽略黏滯，或熱與功的正負號約定。未列假設的公式尚未構成完整物理模型。

## 3 productive disagreements｜三個有根據的觀點分歧

### 1. Force-first or energy-first solution?｜先用力，還是先用能量？

A Newtonian force analysis is strongest when the question asks for acceleration, contact forces, or time history. An energy analysis is shorter when only initial and final speeds or heights matter. Lagrange’s *Mécanique analytique* (1788) made generalized-coordinate and energy methods systematic; it did not make Newton’s laws obsolete. The disagreement is about the best representation for the task, not which conservation law is true. Choose force balance for local dynamics and energy for endpoint bookkeeping, then cross-check when both apply.[2][3]
若要找加速度、接觸力或完整時間歷程，牛頓力分析較直接。若只問初末速度或高度，能量法通常較短。拉格朗日於 1788 年出版《分析力學》，系統化廣義座標及能量方法，但並未令牛頓定律失效。分歧在於哪種表示法最適合題目，而非哪條守恆定律才成立。局部動力學用力平衡，端點能量帳本用能量法；兩者皆適用時可互相核對。[2][3]

### 2. Momentum or kinetic energy as the collision diagnostic?｜碰撞分析應看動量還是動能？

Momentum conservation follows from an isolated system’s negligible net external impulse. Kinetic-energy conservation requires an elastic collision and is not generally valid for impact. For two carts that stick together, momentum predicts their shared final velocity; kinetic energy predicts a larger speed and is therefore the wrong constraint. In laboratory work, decide isolation from impulse and classify elasticity from measured energy, rather than assuming both quantities are conserved.[4]
動量守恆的條件是系統所受淨外衝量可忽略。動能守恆則要求碰撞為彈性碰撞，撞擊時通常不成立。兩台小車黏合時，動量可求共同末速；若把動能也當守恆，會算出錯誤的較大速度。實驗上應以外衝量判斷隔離程度，再以量得的能量判斷彈性，不應預設兩者都守恆。[4]

### 3. Particle or continuum model for a fluid?｜流體用粒子模型還是連續介質模型？

Daniel Bernoulli published his fluid-motion studies in *Hydrodynamica* in 1738.[5] A continuum model assigns fields such as pressure and density at each position; it is efficient when the characteristic length greatly exceeds molecular spacing. A molecular model matters when rarefaction, shocks, or micro-scale effects invalidate local-equilibrium assumptions. Bernoulli’s ideal-flow relation is not a universal pressure rule: it assumes steady, incompressible, inviscid flow along a streamline, with no unaccounted pump or turbine work. The model choice should be checked against scale and flow conditions.[5]
丹尼爾・伯努利於 1738 年在《流體動力學》刊出流體運動研究。[5] 連續介質模型在每個位置定義壓力、密度等場量；當特徵長度遠大於分子間距時尤其有效。若稀薄效應、震波或微尺度效應破壞局部平衡假設，便須考慮分子模型。伯努利理想流方程不是普遍適用的壓力規則：它假設穩定、不可壓縮、無黏流體沿流線流動，且沒有未納入的泵或渦輪功。模型選擇應按尺度與流況檢查。[5]

## 10 questions for deep understanding｜十條深度問題

1. **Model choice｜模型選擇：** Which object or collection of objects is the system, and which forces cross its boundary? 你研究哪個物體或物體集合？哪些力跨越系統邊界？
2. **Newton’s law｜牛頓定律：** Why can a body move at constant velocity while its net force is zero? Why is acceleration, rather than velocity, proportional to net force? 淨力為零時物體為何仍可等速運動？為何淨力與加速度而非速度成正比？
3. **Energy｜能量：** When does friction invalidate mechanical-energy conservation, and where does the energy go? 何時摩擦會令機械能不守恆？能量轉移到哪裡？
4. **Impulse｜衝量：** How does extending collision time reduce average force for a fixed momentum change? 動量改變固定時，延長碰撞時間如何降低平均力？
5. **Rotation｜轉動：** Why can a force produce zero torque even when it is large? 大力為何仍可能產生零力矩？
6. **Equilibrium｜平衡：** Can an object have zero net force but nonzero net torque? Give a force-couple example. 物體可否淨力為零但淨力矩不為零？請舉力偶例子。
7. **Fluids｜流體：** What assumptions permit Bernoulli’s equation, and how would viscous losses alter a pressure prediction? 伯努利方程成立要哪些假設？黏滯損失如何改變壓力預測？
8. **Oscillation｜振動：** For a spring–mass oscillator, how do mass and stiffness change the natural frequency? 彈簧質量系統中，質量與剛度如何改變固有頻率？
9. **Waves｜波動：** If a wave enters a new medium and its speed changes, which of frequency and wavelength changes? 波進入新介質而波速改變時，頻率與波長何者改變？
10. **Thermodynamics｜熱力學：** For a cyclic process, why is \(\Delta U=0\) even though net heat and net work need not be zero? 循環過程為何 \(\Delta U=0\)，但淨熱量及淨功未必為零？

## 5 deep dives｜五個深度專題

### 1. Free-body diagrams and Newton’s second law｜隔離體圖與牛頓第二定律

**English.** Draw only forces exerted on the selected body. Resolve each force into axes chosen to simplify the constraints. For a block on an incline, the weight components are \(mg\sin\theta\) parallel to the plane and \(mg\cos\theta\) normal to it; with no acceleration normal to the plane, \(N=mg\cos\theta\). At \(m=4.0\;\mathrm{kg}\), \(\theta=30^\circ\), and \(g=9.81\;\mathrm{m\,s^{-2}}\), the downslope gravity component is \(19.6\;\mathrm N\), and the normal force is \(34.0\;\mathrm N\). Friction must be added only if the contact model requires it.
**中文。** 只畫所選物體受到的力，並選擇方便處理約束的座標軸。斜面上物體的重力分量為沿斜面 \(mg\sin\theta\) 及垂直斜面 \(mg\cos\theta\)；若垂直方向無加速度，\(N=mg\cos\theta\)。取 \(m=4.0\;\mathrm{kg}\)、\(\theta=30^\circ\)、\(g=9.81\;\mathrm{m\,s^{-2}}\)，沿斜面重力分量為 \(19.6\;\mathrm N\)，正向力為 \(34.0\;\mathrm N\)。只有接觸模型需要時才加入摩擦力。

### 2. Work–energy and momentum are complementary｜功能與動量互補

**English.** Work–energy relates net work to speed change without requiring elapsed time. Momentum and impulse resolve interactions over a time interval. A spring-launch cart can be solved by equating spring energy \(\tfrac12kx^2\) to translational kinetic energy if losses are negligible. During the catch or impact, impulse is the better tool because the force varies rapidly in time. A defensible solution states whether the system includes the spring, cart, or both.
**中文。** 功能定理把淨功連到速度改變，不必先求經過時間；動量與衝量則描述一段時間內的交互作用。若損失可忽略，彈簧推出小車可用 \(\tfrac12kx^2=\tfrac12mv^2\) 求速。抓取或碰撞期間的力快速變化，宜用衝量分析。完整解答須說明系統包含彈簧、小車，還是兩者。

### 3. Rotational equilibrium is a two-part test｜轉動平衡須通過兩項檢驗

**English.** A beam at rest must have zero net force and zero net torque. Taking moments about a support removes the unknown force at that support from the torque equation. For a uniform 2.0 m beam of weight 100 N supported at both ends, symmetry gives 50 N at each support. If a 200 N load is placed at the midpoint, the reactions become 150 N at each support; both force and moment sums are zero. The moment equation changes if the load is off-centre.
**中文。** 靜止樑須同時滿足淨力與淨力矩為零。以支點取矩，可令該支點的未知反作用力不出現在力矩方程中。均勻 2.0 m 樑重 100 N，由兩端支承時，每端反力為 50 N。若中央再加 200 N 載荷，每端反力變為 150 N，力與力矩總和均為零。載荷偏心時力矩方程亦隨之改變。

### 4. Oscillation and wave propagation｜振動與波傳

**English.** Simple harmonic motion satisfies \(\ddot x+\omega_0^2x=0\). For an ideal mass–spring system, \(\omega_0=\sqrt{k/m}\); for a small-angle simple pendulum, \(\omega_0=\sqrt{g/L}\). A string wave travels at \(v=\sqrt{T/\mu}\), while its frequency is set by the driver; then \(\lambda=v/f\). OpenStax presents the general relation \(v=f\lambda\) and distinguishes medium oscillation from wave propagation.[6] A 120 Hz tone in air at 343 m/s has wavelength \(2.86\;\mathrm m\).
**中文。** 簡諧運動滿足 \(\ddot x+\omega_0^2x=0\)。理想質量－彈簧系統有 \(\omega_0=\sqrt{k/m}\)；小角度單擺有 \(\omega_0=\sqrt{g/L}\)。弦波速為 \(v=\sqrt{T/\mu}\)，頻率由振源設定，故 \(\lambda=v/f\)。OpenStax 說明通用關係 \(v=f\lambda\)，並區分介質振動與波的傳播。[6] 聲速為 343 m/s 的空氣中，120 Hz 聲音波長為 \(2.86\;\mathrm m\)。

### 5. Heat transfer and the first law｜熱傳與熱力學第一定律

**English.** Define the system and use one sign convention throughout: heat entering is \(Q>0\), work done by the system is \(W>0\), so \(\Delta U=Q-W\). If a gas absorbs 500 J and does 180 J of work, \(\Delta U=320\;\mathrm J\). Conduction, convection, and radiation are distinct heat-transfer mechanisms; temperature difference drives heat transfer, while heat is energy crossing a system boundary. The first law is conservation of energy, not a statement that temperature always rises when heat enters.[7]
**中文。** 先定義系統，並全程使用同一套正負號：熱流入為 \(Q>0\)，系統對外作功為 \(W>0\)，故 \(\Delta U=Q-W\)。氣體吸收 500 J 熱並對外作 180 J 功，則 \(\Delta U=320\;\mathrm J\)。傳導、對流及輻射是不同熱傳機制；溫差驅動熱傳，而熱是跨越系統邊界的能量。第一定律表述能量守恆，並不表示熱流入必然令溫度上升。[7]

## 10 worked solutions with executable Python｜十題完整解答及可執行 Python

Run each code block with Python 3. Each prints the numerical result and checks a unit-aware physical relation using SI values. These are independent short calculations, not pseudocode.
每段程式均可用 Python 3 獨立執行。程式印出數值結果，並以 SI 數值檢查相應物理關係；內容不是偽程式碼。

### 1. Acceleration on a low-friction cart｜低摩擦小車的加速度

A 1.20 kg cart experiences a net horizontal force of 3.60 N. Find its acceleration. \(a=F/m=3.00\;\mathrm{m\,s^{-2}}\). 1.20 kg 小車受 3.60 N 淨水平力，求加速度：\(a=F/m=3.00\;\mathrm{m\,s^{-2}}\)。

```python
m, force = 1.20, 3.60
acceleration = force / m
assert abs(acceleration - 3.00) < 1e-12
print(f"a = {acceleration:.2f} m/s^2")
```

### 2. Work and speed｜功與速度

A constant 8.0 N force acts along 2.5 m on a 2.0 kg object initially at rest. Find final speed. \(W=20\;\mathrm J=\Delta K\), so \(v=\sqrt{2W/m}=4.47\;\mathrm{m\,s^{-1}}\). 8.0 N 定力沿位移 2.5 m 作用於靜止的 2.0 kg 物體，求末速。由 \(W=20\;\mathrm J=\Delta K\)，得 \(v=4.47\;\mathrm{m\,s^{-1}}\)。

```python
force, distance, mass = 8.0, 2.5, 2.0
work = force * distance
speed = (2 * work / mass) ** 0.5
assert abs(speed - (20.0) ** 0.5) < 1e-12
print(f"W = {work:.1f} J; v = {speed:.3f} m/s")
```

### 3. Perfectly inelastic collision｜完全非彈性碰撞

A 0.40 kg cart at 1.5 m/s catches a stationary 0.60 kg cart and sticks. Find final speed and kinetic-energy loss. Momentum gives 0.60 m/s; the loss is 0.27 J. 0.40 kg 小車以 1.5 m/s 撞上靜止的 0.60 kg 小車並黏合。動量守恆得末速 0.60 m/s，動能損失 0.27 J。

```python
m1, u1, m2, u2 = 0.40, 1.5, 0.60, 0.0
v = (m1 * u1 + m2 * u2) / (m1 + m2)
loss = 0.5*m1*u1**2 + 0.5*m2*u2**2 - 0.5*(m1+m2)*v**2
assert abs(v - 0.60) < 1e-12
assert abs(loss - 0.27) < 1e-12
print(f"v_final = {v:.2f} m/s; kinetic energy lost = {loss:.2f} J")
```

### 4. Torque from a wrench｜扳手力矩

A 25 N perpendicular force acts 0.18 m from the pivot. \(\tau=rF=4.5\;\mathrm{N\,m}\). 25 N 垂直力施於距轉軸 0.18 m 處，\(\tau=rF=4.5\;\mathrm{N\,m}\)。

```python
r, force = 0.18, 25.0
torque = r * force
assert abs(torque - 4.5) < 1e-12
print(f"torque = {torque:.1f} N m")
```

### 5. Static beam reaction｜靜力樑支承反力

A 3.0 m uniform beam weighs 120 N and carries a 180 N central load. Find the equal end reactions. Force balance gives 150 N each; moment balance about the left support verifies the result. 3.0 m 均勻樑重 120 N，中央載荷 180 N。兩端反力相等，各為 150 N；以左支點取矩可驗證。

```python
beam_weight, central_load, length = 120.0, 180.0, 3.0
reaction_right = (beam_weight*(length/2) + central_load*(length/2)) / length
reaction_left = beam_weight + central_load - reaction_right
assert abs(reaction_left - 150.0) < 1e-12
assert abs(reaction_right - 150.0) < 1e-12
print(f"left = {reaction_left:.1f} N; right = {reaction_right:.1f} N")
```

### 6. Gravitational potential energy｜重力位能

Lift a 5.0 kg component by 1.2 m near Earth, using \(g=9.81\;\mathrm{m\,s^{-2}}\). \(\Delta U=mgh=58.86\;\mathrm J\). 把 5.0 kg 零件在地球表面附近升高 1.2 m，取 \(g=9.81\;\mathrm{m\,s^{-2}}\)，則 \(\Delta U=58.86\;\mathrm J\)。

```python
mass, g, height = 5.0, 9.81, 1.2
energy = mass * g * height
assert abs(energy - 58.86) < 1e-10
print(f"delta_U = {energy:.2f} J")
```

### 7. Incompressible continuity｜不可壓縮流連續方程

Oil flows steadily through a pipe contraction from area 4.0 cm² at 0.50 m/s to area 1.0 cm². Find the smaller-section speed. \(A_1v_1=A_2v_2\) gives 2.0 m/s. 油穩定流經縮管，截面由 4.0 cm² 縮至 1.0 cm²，入口速率 0.50 m/s。由連續方程得窄處速率 2.0 m/s。

```python
area_in, speed_in, area_out = 4.0, 0.50, 1.0
speed_out = area_in * speed_in / area_out
assert abs(area_in*speed_in - area_out*speed_out) < 1e-12
print(f"v_out = {speed_out:.2f} m/s")
```

### 8. Spring oscillator frequency｜彈簧振子頻率

A 0.50 kg mass is attached to a 200 N/m spring. \(f=(2\pi)^{-1}\sqrt{k/m}=3.18\;\mathrm{Hz}\). 質量 0.50 kg 的物體接上剛度 200 N/m 彈簧，\(f=(2\pi)^{-1}\sqrt{k/m}=3.18\;\mathrm{Hz}\)。

```python
import math
mass, stiffness = 0.50, 200.0
frequency = math.sqrt(stiffness / mass) / (2 * math.pi)
assert abs(frequency - 3.1830988618) < 1e-9
print(f"f = {frequency:.3f} Hz")
```

### 9. Sound wavelength｜聲波波長

Sound travels at 343 m/s and has frequency 500 Hz. \(\lambda=v/f=0.686\;\mathrm m\). 聲速為 343 m/s，頻率為 500 Hz，則 \(\lambda=v/f=0.686\;\mathrm m\)。

```python
speed, frequency = 343.0, 500.0
wavelength = speed / frequency
assert abs(wavelength - 0.686) < 1e-12
print(f"wavelength = {wavelength:.3f} m")
```

### 10. First-law energy balance｜第一定律能量平衡

A gas receives 750 J of heat and does 290 J of work. Under the stated convention, \(\Delta U=Q-W=460\;\mathrm J\). 氣體吸收 750 J 熱並對外作 290 J 功。按本指南正負號約定，\(\Delta U=Q-W=460\;\mathrm J\)。

```python
heat_in, work_by_system = 750.0, 290.0
delta_u = heat_in - work_by_system
assert abs(delta_u - 460.0) < 1e-12
print(f"delta_U = {delta_u:.1f} J")
```

## 5 diagrams｜五張 PHYS1110 專屬圖

### 1. From system choice to force model｜由選系統到力模型

```mermaid
flowchart TD
    A[Choose the body or system<br/>選擇物體或系統] --> B[Draw boundary and axes<br/>畫邊界及座標軸]
    B --> C[Identify external forces<br/>列出外力]
    C --> D[Resolve components<br/>分解分量]
    D --> E[Apply sum F equals m a<br/>套用淨力等於質量乘加速度]
    E --> F[Check units and limiting case<br/>檢查單位及極限情況]
```

### 2. Cart impact and conserved momentum｜小車碰撞與動量守恆

```mermaid
sequenceDiagram
    participant C1 as Cart 1 小車一
    participant C2 as Cart 2 小車二
    participant S as System 系統
    C1->>S: Initial momentum m1u1 初動量
    C2->>S: Initial momentum m2u2 初動量
    S->>S: External impulse negligible 外衝量可忽略
    S->>C1: Shared final velocity v 共同末速
    S->>C2: Shared final velocity v 共同末速
```

### 3. Rotational equilibrium of a beam｜樑的轉動平衡

```mermaid
flowchart LR
    A[Loads and beam weight<br/>載荷及樑重] --> B[Choose pivot<br/>選支點]
    B --> C[Set sum torque to zero<br/>令力矩總和為零]
    C --> D[Solve support reactions<br/>求支承反力]
    D --> E[Check sum vertical force equals zero<br/>檢查垂直淨力為零]
```

### 4. Oscillator, medium, and travelling wave｜振子、介質與行進波

```mermaid
stateDiagram-v2
    [*] --> Equilibrium: x equals 0 平衡位置
    Equilibrium --> PositiveDisplacement: restoring force points back 回復力指向平衡
    PositiveDisplacement --> Equilibrium: acceleration reverses 加速度反向
    Equilibrium --> NegativeDisplacement: inertia carries mass past centre 慣性令物體越過中心
    NegativeDisplacement --> Equilibrium: restoring force reverses 回復力再度反向
    Equilibrium --> WavePropagation: oscillation drives neighbouring medium 振動帶動鄰近介質
    WavePropagation --> [*]: speed equals frequency times wavelength 波速等於頻率乘波長
```

### 5. Heat, work, and internal energy｜熱、功與內能

```mermaid
flowchart TD
    A[Define system and sign convention<br/>定義系統及正負號] --> B[Heat enters Q positive<br/>熱流入 Q 為正]
    A --> C[Work by system W positive<br/>系統對外作功 W 為正]
    B --> D[Delta U equals Q minus W<br/>內能改變等於 Q 減 W]
    C --> D
    D --> E[Check cycle: net delta U equals zero<br/>循環檢查：淨內能改變為零]
```

## Engineering practice and completion evidence｜工程實作與完成證據

Use a cart and motion sensor to compare measured acceleration with \(F/m\); report the force sensor’s zero offset, mass, uncertainty, and residual. Use a beam, known weights, and a ruler to test \(\sum\tau=0\); document pivot location and reaction-force estimates. Use a thermistor or temperature probe to compare heating and cooling curves, stating whether the measured quantity is temperature, heat-transfer rate, or an inferred energy. Use Python to plot raw data with units and fit parameters; retain the script and data file with the lab notes.
以小車及動作感測器比較實測加速度與 \(F/m\)，報告力感測器零點偏差、質量、不確定度及殘差。以樑、已知砝碼及尺測試 \(\sum\tau=0\)，記錄支點位置及反力估算。以熱敏電阻或溫度探頭比較加熱與冷卻曲線，說明量度的是溫度、熱傳率，還是推算能量。用 Python 繪製含單位的原始數據及擬合參數，並把程式與數據檔保存在實驗筆記旁。

For each problem set, submit a labelled diagram, system boundary, governing equation, substitution with units, numerical result with significant figures, and one physical reasonableness check. Mark each topic complete only after solving a fresh problem without copying the worked example.
每份問題集均須交有標示的圖、系統邊界、控制方程、帶單位代入、有效位數合理的數值答案，以及一項物理合理性檢查。須能獨立解答新題而非照抄例題，才可把該主題標記為完成。

## References

[1]: https://seem.se.cuhk.edu.hk/programme-details/course-details/phys1110/ "CUHK PHYS1110 course description"
[2]: https://www.britannica.com/science/Newtons-laws-of-motion "Newton’s laws of motion and Principia publication"
[3]: https://openstax.org/books/university-physics-volume-1/pages/7-3-work-energy-theorem "OpenStax University Physics Volume 1 work-energy theorem"
[4]: https://openstax.org/books/university-physics-volume-1/pages/9-1-linear-momentum "OpenStax University Physics Volume 1 linear momentum"
[5]: https://openstax.org/books/university-physics-volume-1/pages/14-6-bernoullis-equation "OpenStax University Physics Volume 1 Bernoulli equation"
[6]: https://openstax.org/books/university-physics-volume-1/pages/16-1-traveling-waves "OpenStax University Physics Volume 1 traveling waves"
[7]: https://openstax.org/books/university-physics-volume-2/pages/3-3-first-law-of-thermodynamics "OpenStax University Physics Volume 2 first law of thermodynamics"
