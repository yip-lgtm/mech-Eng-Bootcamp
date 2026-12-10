# MAEG2020 Engineering Mechanics

**Phase 1 · 基礎力學 · 優先級：最高**

本頁是 24-Week Weekend Bootcamp 的課程學習指南，不是 CUHK 的正式課程綱要或學分課程公告。它把工程力學整理成可供後續機械人學習使用的路徑：由受力圖與平衡，進入運動學、剛體動力學，再連到 3R 手臂。CUHK 機械與自動化工程系的官方網站可作為系所背景入口；公開課程材料則可參考 MIT 的 Engineering Dynamics 課程。[1] [2]

## 學完後能做甚麼 | Learning outcomes

完成本指南並做完練習後，你應能：

- 把工程問題轉成明確的粒子或剛體模型，選取慣性座標系並畫自由體圖。
- 用向量和力矩方程求解平面與基本三維靜力平衡，並檢查反力方向、單位及力矩平衡。
- 區分位置、速度、加速度及角運動量，使用相對運動與剛體平面運動關係。
- 針對適當問題選擇 Newton–Euler、功與能、衝量與動量方法，說明選擇理由。
- 把理想模型與實際機件區分，辨認摩擦、柔度、間隙或高速效應何時會改變結果。
- 將靜力學與運動學結果連到 3R 機械臂的連桿負載及關節力矩估算。

## 建議學習順序 | Study route

| 單元 | 內容 | 進入下一單元前的檢核 |
|---|---|---|
| 1 | 向量、單位、粒子平衡與自由體圖 | 對一個粒子建立兩個平面平衡方程 |
| 2 | 剛體力矩、支承反力、桁架與摩擦 | 由完整受力圖求出所有支承反力 |
| 3 | 質心、面積慣性矩與質量慣性矩 | 說明幾何軸改變時慣性矩如何改變 |
| 4 | 直線、曲線及相對運動學 | 從位置函數計算速度與加速度 |
| 5 | 粒子 Newton 第二定律、功與能、衝量動量 | 用兩種方法解一個簡單運動問題 |
| 6 | 剛體平面運動、角動量與剛體動力學 | 由質心運動與轉動方程求未知載荷 |
| 7 | 三維剛體概念、慣性張量與機械臂連結 | 解釋本指南模型適用範圍及假設 |

MIT OCW 的本科工程動力學材料將平面與空間剛體動力學、旋轉剛體方程及替代分析方法列入學習資源，可作為延伸教材。[2] [3]

## 5MM | 五個核心心智模型

### 1. 模型先行，方程其次 | Model before equations

把物件界定為粒子或剛體，先選系統邊界，再標出外力與外力矩。平面剛體靜力學使用 \(\sum F_x=0\)、\(\sum F_y=0\)、\(\sum M_O=0\)。若把內力錯當外力，或漏掉接觸力，方程再精確也解錯問題。牛頓《自然哲學的數學原理》於 1687 年首次出版，將運動定律系統化；第一定律的慣性觀念是選擇參考系與判斷外力的起點。[4]

**數值例：**一個質量 \(m=2.0\,\mathrm{kg}\) 的小車在水平面上靜止，重力取 \(g=9.81\,\mathrm{m/s^2}\)。垂直支持力為 \(N=mg=19.62\,\mathrm N\)，水平無外力時合力為零。若漏畫支持力，豎直方向就不可能平衡。

### 2. 平衡是零加速度的動力學 | Equilibrium is zero-acceleration dynamics

靜力平衡是 Newton–Euler 方程在加速度為零時的特例，而非另一套互不相干的物理。粒子使用 \(\sum \mathbf F=m\mathbf a_G\)；剛體平面運動另有 \(\sum M_G=I_G\alpha\)。當 \(\mathbf a_G=0\) 且 \(\alpha=0\)，合力、合力矩皆為零。Euler 1752 年發表的力學論文推展一般剛體運動及轉動方程。[5]

**數值例：**質量 \(m=0.30\,\mathrm{kg}\) 的滑塊以 \(a=5.0\,\mathrm{m/s^2}\) 加速，淨力為 \(F=ma=1.50\,\mathrm N\)。令 \(a=0\) 時，才回到淨力為零的平衡條件。

### 3. 幾何運動先描述，力學再解釋 | Describe motion before its cause

運動學回答位置、速度和加速度如何隨時間改變；動力學再把運動與力、質量及慣量連起來。直線運動的 \(v=\dot x\)、\(a=\dot v\)；定軸轉動的 \(\omega=\dot\theta\)、\(\alpha=\dot\omega\)。同一條軌跡可由不同控制力實現，但加速度與質量決定所需合力。

**數值例：**若 \(x(t)=0.20t^2\,\mathrm m\)，則 \(v=0.40t\,\mathrm{m/s}\)，\(a=0.40\,\mathrm{m/s^2}\)。對 \(m=3.0\,\mathrm{kg}\) 的理想粒子，沿軌跡的淨力是 \(1.20\,\mathrm N\)。

### 4. 方法要配合未知量 | Match the method to the unknowns

Newton–Euler 法保留力與反力資訊；功與能法常能消去約束反力；衝量與動量法適合短時碰撞或已知初末狀態。方法不是信仰之爭，而是由問題問甚麼、已知甚麼來選。Lagrange 的《分析力學》於 1788 年出版，呈現以分析方法表述力學的另一條成熟路徑。[6]

**數值例：**質量 \(2.0\,\mathrm{kg}\) 的物體由靜止下降 \(0.50\,\mathrm m\)，忽略阻力，能量法給 \(mgh=\frac12mv^2\)，故 \(v=\sqrt{2gh}=3.13\,\mathrm{m/s}\)。質量在此相消；若要算支承力，能量法本身不會直接提供答案。

### 5. 剛體是理想化，誤差由假設決定 | A rigid body is an idealization

剛體模型令任意兩點距離固定。真實連桿會彈性變形，軸承有摩擦，齒輪存在間隙；當負載、振動頻率或精度要求提高時，剛體模型可能不足。模型不是錯誤，而是需要與所問量及誤差容許度相稱。工程動力學課程亦把剛體旋轉的動力方程獨立成為進階分析主題。[2] [3]

**數值例：**長 \(L=0.30\,\mathrm m\)、截面慣性矩 \(I=1.0\times10^{-8}\,\mathrm{m^4}\)、楊氏模數 \(E=200\,\mathrm{GPa}\) 的鋼懸臂梁，在末端受 \(P=10\,\mathrm N\) 時，Euler–Bernoulli 小撓度估算 \(\delta=PL^3/(3EI)=4.5\times10^{-4}\,\mathrm m=0.45\,\mathrm{mm}\)。對毫米精度任務不能直接假定零變形。

## 3DG | 三個有根據的分析分歧

### 分歧一：Newton–Euler 還是能量方法先教？

**Newton–Euler 路徑：**從自由體圖和 \(\sum F=m a\) 出發，能清楚求支承力、接觸力及致動器負載，適合機械設計與力傳感器問題。**能量路徑：**用功、位能及動能直接連結狀態，對一維保守運動通常較短，且不必先求所有約束反力。MIT OCW 同時提供運動方程、轉動問題及 Lagrange 方程材料，反映兩種工具各有適用範圍。[2] [3] [6]

**本課取捨：**先用受力圖建立可檢查的力學模型，再在 10SL 練習用能量法核對速度。若目標量是關節力矩或支承反力，先用 Newton–Euler；若目標量是速度且約束功為零，能量法通常更直接。

### 分歧二：先熟悉平面問題，還是早期引入三維？

**平面優先：**讓初學者先掌握正負號、力矩臂和運動學，再加入三維向量及慣性張量。**三維早期：**機械人、航太及空間機構本來就是三維，提早使用座標變換可減少「平面公式就是全部力學」的誤解。MIT 的本科資源包含完整三維剛體方程與 Euler 方程，顯示三維是同一力學框架的延伸，而不是另一科。[3]

**本課取捨：**以平面問題建立可靠計算，再於 5DD-5 介紹三維慣性張量。3R 手臂的連桿靜力負載可先在平面算例處理，之後再擴展到空間姿態。

### 分歧三：計算工具應在手算前還是後？

**早用程式：**數值掃描可檢查參數變化，程式也方便重複驗證複雜幾何。**先手算：**手算能暴露方向、自由度和量綱錯誤，避免把程式輸出誤當物理證明。兩者真正的差別是程式承擔的是計算還是思考；MIT OCW 同時提供問題集與解答，仍要求學習者先建立解題推理。[2]

**本課取捨：**先在紙上畫受力圖並寫出符號方程，再用 Python 計算數值或掃描參數。每個程式練習都採用 SI 單位、明確輸入及一項獨立檢查。

## 10Q | 十個深度問題

1. 為甚麼同一剛體繞不同軸的轉動慣量不同？請從 \(I=\int r^2\,dm\) 解釋距離分布。
2. 哪些外力對選定點的力矩為零？選擇不同取矩點如何減少未知反力？
3. 若物體合力為零但合力矩不為零，它會怎樣運動？請用純力偶舉例。
4. 靜摩擦力何時對接觸點不作功？滾動輪心為何仍可獲得平移加速度？
5. 在甚麼條件下功與能法比 Newton–Euler 方程更快？能量法會漏掉哪些設計資訊？
6. 如何由位置函數推得速度、加速度，並檢查其方向是否符合幾何約束？
7. 剛體平面運動中，瞬時中心法在甚麼條件下可用？它為何不能取代所有加速度分析？
8. 慣性張量的非對角項代表甚麼耦合？何時可選主軸令乘積慣性為零？
9. 3R 手臂的軌跡規劃給出 \(q(t)\)、\(\dot q(t)\)、\(\ddot q(t)\) 後，哪些動力學量仍未由純運動學決定？
10. 對一條承受快速變化負載的長機械臂連桿，應如何判斷剛體模型是否足夠？

## 5DD | 五段深入理解

### 1. 自由體圖與模型邊界 | Free-body diagram and system boundary

**English.** A free-body diagram is a model of external interactions, not a sketch of every internal component. Isolate one body, replace supports by their allowed reaction components, and show gravity and applied loads. A planar pin has two reaction components; an ideal roller on a horizontal surface has one vertical reaction. The unknown reactions must match the support's permitted motion. Then apply \(\sum F_x=0\), \(\sum F_y=0\), and \(\sum M_O=0\). If the reactions imply that a unilateral contact must pull rather than push, the assumed contact state is inconsistent and must be reconsidered.

**中文。**自由體圖表示外部作用，不是把機件內部每一部分都畫出來。先隔離一個物體，再以支承容許的反力分量取代支承，並標出重力與外加載荷。平面鉸支承有兩個反力分量；水平面上的理想滾輪只有垂直反力。未知反力要符合支承容許的運動。接著列出三個平面平衡式。若單向接觸的計算結果要求接觸面「拉」住物體，便表示接觸假設不成立，需要重新判斷接觸狀態。

### 2. 力矩與取矩點 | Moment and choice of reference point

**English.** The moment of a force about point \(O\) is \(\mathbf M_O=\mathbf r_{O\to P}\times\mathbf F\). In a plane, its signed magnitude is \(M_O=F d_\perp\), where \(d_\perp\) is the perpendicular distance to the line of action. Choosing a point through which several unknown forces act can eliminate those unknowns from the moment equation. A couple has a free moment: its value is independent of the reference point. Always state the sign convention and use a perpendicular, not a slanted, distance.

**中文。**力對點 \(O\) 的力矩為位置向量與力的叉積。平面問題中，力矩大小等於力乘以作用線的垂直距離。若選擇數個未知反力交會的位置作取矩點，這些反力的力矩便為零，可以直接消去未知量。力偶矩與取矩點無關。計算前要說明正負號方向，並使用垂直力臂而非斜向距離。

**數值檢查：**若 \(F=40\,\mathrm N\)，垂直力臂 \(d=0.25\,\mathrm m\)，則 \(|M|=10\,\mathrm{N\,m}\)。

### 3. 剛體運動學 | Rigid-body kinematics

**English.** For two points \(A\) and \(B\) fixed in a rigid body, \(\mathbf v_B=\mathbf v_A+\boldsymbol\omega\times\mathbf r_{B/A}\). Differentiation gives \(\mathbf a_B=\mathbf a_A+\boldsymbol\alpha\times\mathbf r_{B/A}+\boldsymbol\omega\times(\boldsymbol\omega\times\mathbf r_{B/A})\). The last term is centripetal acceleration; it points toward the rotation centre for planar rotation. The equations constrain two points on one rigid body. They do not say that every point has the same velocity or acceleration.

**中文。**同一剛體上的兩點，其速度由參考點速度加上角速度叉乘兩點相對位置得到。加速度式另含切向項與向心項。平面定軸轉動時，向心加速度指向轉軸。這些公式描述同一剛體上兩點之間的關係，並不表示剛體各點速度或加速度相同。

**數值檢查：**半徑 \(r=0.20\,\mathrm m\) 的點以 \(\omega=3.0\,\mathrm{rad/s}\) 定速轉動，向心加速度大小為 \(\omega^2r=1.80\,\mathrm{m/s^2}\)。

### 4. 功、能與衝量 | Work, energy, and impulse

**English.** Work is \(U_{1\to2}=\int_1^2\mathbf F\cdot d\mathbf r\). For a particle, the work–energy relation is \(T_1+U_{1\to2}=T_2\); for conservative gravity, the same statement can be written using potential energy. Linear impulse is \(\int_{t_1}^{t_2}\sum\mathbf F\,dt=\mathbf p_2-\mathbf p_1\). Energy compresses motion between states; impulse resolves change over a time interval. A method that eliminates an unknown reaction may also hide that reaction's value, so the method must fit the requested output.

**中文。**功是力沿位移方向的積分；粒子的功與能關係把初末動能和外力功連起來。保守重力亦可改寫成位能變化。線衝量則等於動量改變。能量法濃縮兩個狀態之間的運動，衝量法描述一段時間內的動量變化。某方法雖能消去未知反力，也可能不會算出反力本身，因此要按題目要求選用。

**數值檢查：**質量 \(0.50\,\mathrm{kg}\) 的球速度由 \(2\) 增至 \(6\,\mathrm{m/s}\)，其動能增加 \(\frac12m(6^2-2^2)=8.0\,\mathrm J\)。

### 5. 慣性張量及連桿 | Inertia tensor and robot links

**English.** In three dimensions, angular momentum is generally \(\mathbf H_G=\mathbf I_G\boldsymbol\omega\), where \(\mathbf I_G\) is a tensor, not a single scalar. In body-fixed principal axes, the tensor is diagonal; in arbitrary axes, off-diagonal products of inertia couple components. Euler's 1752 work treats general rigid-body motion and the role of inertia products.[5] A robot link's mass distribution therefore affects joint torques even when its centre of mass is known. For a first planar static estimate, sum the gravitational moments about each joint; for acceleration and spatial motion, use the full rigid-body equations and the link inertia data.

**中文。**三維剛體的角動量一般寫成慣性張量乘角速度，而不是單一標量。若座標沿主慣性軸，慣性張量為對角矩陣；任意座標下的非對角乘積慣性會耦合不同方向的角運動。Euler 1752 年的研究處理一般剛體運動，也討論乘積慣性。[5] 因此即使已知機械臂連桿質心，質量分布仍會影響關節力矩。第一步可對各關節計算重力矩；遇到加速或空間運動時，則要納入剛體方程及連桿慣性資料。

## 10SL | 十個 worked solutions

以下程式各自可用 Python 3 執行，不依賴第三方套件。SI 單位貫穿計算。先用紙筆確認方程，再比較程式輸出。

### 1. 由質量求重力及支持力 | Weight and normal reaction

**題目 / Problem.** 質量 \(2.0\,\mathrm{kg}\) 的物體靜置在水平桌面。求重力及桌面的法向力。取 \(g=9.81\,\mathrm{m/s^2}\)。

**解答 / Solution.** 豎直平衡要求 \(N-mg=0\)。因此 \(W=19.62\,\mathrm N\)，且 \(N=19.62\,\mathrm N\)。檢查：垂直合力為零。

```python
m, g = 2.0, 9.81
weight = m * g
normal = weight
assert abs(normal - weight) < 1e-12
print(f"W={weight:.2f} N, N={normal:.2f} N")
```

### 2. 二力平衡粒子的分力 | Resolving particle forces

**題目 / Problem.** 一個粒子受 \(100\,\mathrm N\) 拉力，方向與水平正向成 \(30^\circ\)。另有水平向左的力及垂直向下的力。求令粒子平衡的兩力。

**解答 / Solution.** 拉力分量為 \((86.60,50.00)\,\mathrm N\)。因此需有 \(86.60\,\mathrm N\) 向左及 \(50.00\,\mathrm N\) 向下，合力為零。

```python
import math
T, theta = 100.0, math.radians(30.0)
fx, fy = T * math.cos(theta), T * math.sin(theta)
required_left, required_down = fx, fy
assert math.isclose(fx - required_left, 0.0, abs_tol=1e-12)
assert math.isclose(fy - required_down, 0.0, abs_tol=1e-12)
print(f"left={required_left:.2f} N, down={required_down:.2f} N")
```

### 3. 懸臂樑端力矩 | Cantilever end moment

**題目 / Problem.** 長 \(0.40\,\mathrm m\) 的水平樑末端受向下 \(25\,\mathrm N\) 力。求固定端的反力與反力矩。

**解答 / Solution.** 垂直力平衡給固定端反力 \(25\,\mathrm N\) 向上。以固定端取矩，外力矩為 \(25(0.40)=10.0\,\mathrm{N\,m}\) 順時針，故固定端提供 \(10.0\,\mathrm{N\,m}\) 逆時針反力矩。

```python
import math
P, L = 25.0, 0.40
support_vertical = P
support_moment = P * L
assert math.isclose(support_vertical - P, 0.0)
assert math.isclose(support_moment, 10.0)
print(f"R_y={support_vertical:.1f} N upward, M={support_moment:.1f} N m counterclockwise")
```

### 4. 簡支樑集中載荷 | Simply supported beam

**題目 / Problem.** 跨距 \(2.0\,\mathrm m\) 的簡支樑在距左支承 \(0.5\,\mathrm m\) 處受 \(600\,\mathrm N\) 向下載荷。求兩支承反力。

**解答 / Solution.** 對左端取矩：\(R_B(2.0)-600(0.5)=0\)，所以 \(R_B=150\,\mathrm N\)。豎直力平衡得 \(R_A=450\,\mathrm N\)。兩反力總和為載荷。

```python
import math
L, a, P = 2.0, 0.5, 600.0
RB = P * a / L
RA = P - RB
assert math.isclose(RA + RB, P)
assert math.isclose(RB * L, P * a)
print(f"RA={RA:.1f} N, RB={RB:.1f} N")
```

### 5. 摩擦與斜面滑塊 | Friction on an incline

**題目 / Problem.** \(5.0\,\mathrm{kg}\) 滑塊位於 \(30^\circ\) 斜面，靜摩擦係數為 \(0.40\)。判斷是否會滑動，並求若滑動時的加速度（採用同一數值作動摩擦係數的簡化假設）。

**解答 / Solution.** 沿斜面向下的重力分量是 \(mg\sin30^\circ=24.53\,\mathrm N\)；法向力 \(N=mg\cos30^\circ=42.48\,\mathrm N\)。最大摩擦 \(\mu N=16.99\,\mathrm N\)，小於下滑分力，故靜止不可能。簡化動摩擦模型給 \(a=g(\sin30^\circ-\mu\cos30^\circ)=1.51\,\mathrm{m/s^2}\) 向下。

```python
import math
m, g, mu = 5.0, 9.81, 0.40
theta = math.radians(30.0)
normal = m * g * math.cos(theta)
down_slope = m * g * math.sin(theta)
max_friction = mu * normal
acceleration = (down_slope - max_friction) / m
assert down_slope > max_friction
print(f"N={normal:.2f} N, friction_limit={max_friction:.2f} N, a={acceleration:.2f} m/s^2 downhill")
```

### 6. 由位置函數求速度和加速度 | Differentiate a trajectory

**題目 / Problem.** 質點位置為 \(x(t)=0.20t^2\,\mathrm m\)。求 \(t=3.0\,\mathrm s\) 時的位置、速度、加速度，以及質量 \(3.0\,\mathrm{kg}\) 所需淨力。

**解答 / Solution.** \(x=1.80\,\mathrm m\)、\(v=0.40t=1.20\,\mathrm{m/s}\)、\(a=0.40\,\mathrm{m/s^2}\)，故 \(F=ma=1.20\,\mathrm N\)。

```python
import math
t, m = 3.0, 3.0
x = 0.20 * t**2
v = 0.40 * t
a = 0.40
force = m * a
assert math.isclose(x, 1.8) and math.isclose(v, 1.2)
assert math.isclose(force, 1.2)
print(f"x={x:.2f} m, v={v:.2f} m/s, a={a:.2f} m/s^2, F={force:.2f} N")
```

### 7. 定加速度運動與反向檢查 | Constant-acceleration check

**題目 / Problem.** 車輛以 \(2.0\,\mathrm{m/s}\) 起步，在 \(4.0\,\mathrm s\) 內以 \(1.5\,\mathrm{m/s^2}\) 定加速度行駛。求末速與位移。

**解答 / Solution.** \(v=v_0+at=8.0\,\mathrm{m/s}\)；\(s=v_0t+\frac12at^2=20.0\,\mathrm m\)。反向檢查：平均速度 \((2+8)/2=5\,\mathrm{m/s}\)，乘以 \(4\,\mathrm s\) 仍得 \(20\,\mathrm m\)。

```python
import math
v0, a, t = 2.0, 1.5, 4.0
v = v0 + a * t
s = v0 * t + 0.5 * a * t**2
assert math.isclose(s, (v0 + v) * t / 2)
print(f"v={v:.1f} m/s, s={s:.1f} m")
```

### 8. 功與能求落體速度 | Speed from work and energy

**題目 / Problem.** \(2.0\,\mathrm{kg}\) 物體由靜止下降 \(0.80\,\mathrm m\)，忽略空氣阻力。求末速。

**解答 / Solution.** \(mgh=\frac12mv^2\)，質量相消，得 \(v=\sqrt{2gh}=3.96\,\mathrm{m/s}\)。此方法不求支承力，因題目只問速度。

```python
import math
g, h = 9.81, 0.80
speed = math.sqrt(2.0 * g * h)
assert math.isclose(0.5 * speed**2, g * h)
print(f"speed={speed:.2f} m/s")
```

### 9. 衝量與動量 | Impulse and momentum

**題目 / Problem.** \(0.20\,\mathrm{kg}\) 球以 \(10\,\mathrm{m/s}\) 向右飛來，球拍施加向左 \(6.0\,\mathrm{N}\) 恆力 \(0.10\,\mathrm s\)。求球的末速度，向右為正。

**解答 / Solution.** 衝量為 \(J=-0.60\,\mathrm{N\,s}\)。初動量 \(2.0\,\mathrm{kg\,m/s}\)，末動量 \(1.4\,\mathrm{kg\,m/s}\)，所以末速度為 \(7.0\,\mathrm{m/s}\) 向右。

```python
import math
m, v0, force, dt = 0.20, 10.0, -6.0, 0.10
impulse = force * dt
v1 = (m * v0 + impulse) / m
assert math.isclose(m * v1 - m * v0, impulse)
print(f"impulse={impulse:.2f} N s, v_final={v1:.1f} m/s")
```

### 10. 3R 手臂靜態重力矩 | Static gravity torque for a 3R arm

**題目 / Problem.** 平面 3R 手臂伸直水平。三段連桿長度均為 \(0.20\,\mathrm m\)，質量均為 \(1.0\,\mathrm{kg}\)，各連桿質心在自身中點。忽略末端負載及關節摩擦，求各關節平衡所需的重力補償力矩大小。

**解答 / Solution.** 各段質心相對基座的水平距離依次為 \(0.10\)、\(0.30\)、\(0.50\,\mathrm m\)。基座關節須平衡三段重力矩，\(\tau_1=9.81(0.10+0.30+0.50)=8.829\,\mathrm{N\,m}\)。第二關節承受後兩段，\(\tau_2=9.81(0.10+0.30)=3.924\,\mathrm{N\,m}\)。第三關節只承受第三段，\(\tau_3=9.81(0.10)=0.981\,\mathrm{N\,m}\)。實際符號取決於關節角正向；此處列出補償力矩大小。

```python
import math
lengths = [0.20, 0.20, 0.20]
masses = [1.0, 1.0, 1.0]
g = 9.81
centers_from_base = []
cumulative = 0.0
for length in lengths:
    centers_from_base.append(cumulative + length / 2.0)
    cumulative += length
torques = []
for joint in range(3):
    torques.append(sum(masses[i] * g * (centers_from_base[i] - sum(lengths[:joint]))
                       for i in range(joint, 3)))
expected = [8.829, 3.924, 0.981]
assert all(math.isclose(a, b, rel_tol=1e-12) for a, b in zip(torques, expected))
print("gravity compensation torques (N m):", [round(t, 3) for t in torques])
```

## 5MR | 五張本課專屬 Mermaid 圖

### 1. 解題選模流程 | Select a mechanics model

```mermaid
flowchart TD
    A[Define system boundary] --> B{Particle or rigid body?}
    B -->|Particle| C[Resolve external forces]
    B -->|Rigid body| D[Draw forces and couples]
    C --> E{Acceleration known?}
    D --> F{Static or moving?}
    E -->|No acceleration| G[Use particle equilibrium]
    E -->|Known acceleration| H[Use sum F equals m a]
    F -->|Static| I[Use sum F equals 0 and sum M equals 0]
    F -->|Moving| J[Use Newton Euler equations]
    G --> K[Check units and directions]
    H --> K
    I --> K
    J --> K
```

### 2. 靜力受力圖與平衡式 | From free-body diagram to equilibrium

```mermaid
flowchart LR
    A[Isolate one body] --> B[Replace supports with reactions]
    B --> C[Add weight and applied loads]
    C --> D[Choose axes and sign convention]
    D --> E[Write sum Fx equals 0]
    D --> F[Write sum Fy equals 0]
    D --> G[Choose moment point]
    G --> H[Write sum M equals 0]
    E --> I[Solve unknown reactions]
    F --> I
    H --> I
    I --> J[Verify force and moment residuals]
```

### 3. 運動學至動力學 | Kinematics to kinetics

```mermaid
flowchart TD
    A[Position as a function of time] --> B[Differentiate to velocity]
    B --> C[Differentiate to acceleration]
    C --> D{Particle or rigid body?}
    D -->|Particle| E[Net force equals mass times acceleration]
    D -->|Rigid body| F[Center of mass translation]
    F --> G[Rotation about center of mass]
    E --> H[Check initial conditions and units]
    G --> H
```

### 4. 三種分析方法的選擇 | Choosing among three methods

```mermaid
flowchart TD
    A[Identify the requested quantity] --> B{Need reactions or actuator loads?}
    B -->|Yes| C[Newton Euler with free-body diagrams]
    B -->|No| D{Compare two states in conservative motion?}
    D -->|Yes| E[Work energy method]
    D -->|No| F{Short impact or force over time?}
    F -->|Yes| G[Impulse momentum method]
    F -->|No| H[Use kinematics plus Newton Euler]
    C --> I[Cross-check with an independent relation]
    E --> I
    G --> I
    H --> I
```

### 5. 3R 手臂負載分析層級 | Three levels of 3R arm analysis

```mermaid
flowchart LR
    A[Joint angles q] --> B[Forward kinematics]
    B --> C[Link positions and centers of mass]
    C --> D[Static gravity moments]
    A --> E[Joint velocities and accelerations]
    E --> F[Rigid body inertias]
    F --> G[Dynamic inverse dynamics]
    D --> H[Compare predicted torques with actuator ratings]
    G --> H
    H --> I[Add flexibility or friction if error requires it]
```

## 3R 手臂銜接 | Link to the 3R arm

正向運動學給出各連桿姿態與質心位置。靜力分析把重力和末端載荷沿機構傳回關節，得到初步關節力矩。加速時再納入連桿質量慣量、角加速度與耦合項。幾何運動學只回答「如何運動」；它本身不會決定馬達扭矩。10SL-10 的水平伸臂算例是靜態基線，不代替含慣性、摩擦及結構柔度的完整模型。

## 本階段完成條件 | Phase 1 completion criteria

- [ ] 能獨立畫出粒子與剛體的完整自由體圖，並標清座標、方向及單位。
- [ ] 能解平面粒子與剛體平衡，並以力和力矩殘差檢查答案。
- [ ] 能由位置函數求速度與加速度，並分辨切向及向心加速度。
- [ ] 能解釋何時選 Newton–Euler、能量或衝量動量法。
- [ ] 已執行並理解 10SL 程式，能指出各自驗證哪一條方程。
- [ ] 已把 3R 手臂靜態重力矩與機構幾何連結；後續動力學再加入慣量。

## References

[1]: https://www.mae.cuhk.edu.hk/ "CUHK Department of Mechanical and Automation Engineering"
[2]: https://ocw.mit.edu/courses/2-003sc-engineering-dynamics-fall-2011/pages/finding-equations-of-motion-for-rigid-body-rotation/ "MIT OpenCourseWare Engineering Dynamics, Rigid Body Rotation"
[3]: https://ocw.mit.edu/courses/16-07-dynamics-fall-2009/resources/mit16_07f09_lec28/ "MIT OpenCourseWare Lecture L28, 3D Rigid Body Dynamics and Euler Equations"
[4]: https://www.loc.gov/item/2021667054/ "Library of Congress, Newton's Principia, first edition 1687"
[5]: https://scholarlycommons.pacific.edu/euler-works/177/ "Euler Archive, Découverte d'un nouveau principe de mécanique, published 1752"
[6]: https://library.si.edu/digital-library/book/meychaniqueanal00lagr "Smithsonian Libraries, Lagrange's Méchanique analitique, 1788"
