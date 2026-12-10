# MAEG5060 Computational Intelligence

**Phase 4｜Integration & FYP｜Priority: ★★★**  
**用途 / Purpose:** 本頁是 24 週週末 Bootcamp 的課程指南，連結計算智慧方法與機械人、控制、自動化及製造專題；它不是 CUHK 官方教學大綱。 / This guide connects computational-intelligence methods to robotics, control, automation, and manufacturing projects; it is not the official CUHK syllabus.

CUHK MAE 將 MAEG5060 描述為計算智慧的概念、模型、方法與應用課程，列出 neural networks、support vector machines、fuzzy systems、simulated annealing、genetic algorithms，並涵蓋 control、robotics、automation、manufacturing、transportation。[1] 官方頁面沒有在此列出週次或學期安排，因此以下是自學路徑，不宣稱為課程週次。[1]

## 課程在 Bootcamp 的位置 / Where this fits

此課置於 Phase 4，重點是把前置控制、機械人與程式能力整合到 FYP。建議先熟悉 Python、機率與統計、線性代數、回授控制及感測器資料處理；把本指南成果接回 [24-Week Weekend Bootcamp](../README.md) 的 Phase 4 專題規劃。課程代碼 MAEG5060 與名稱 Computational Intelligence 維持 CUHK 官方寫法。[1]

完成本指南後，學習者應能：

1. 區分監督式學習、模糊推論及族群式最佳化各自在解決甚麼問題。
2. 設計驗證切分與基準線，避免把訓練誤差當成部署能力。
3. 用小型程式實作線性分類、模糊控制器、退火搜尋與遺傳搜尋。
4. 將模型置於有界、安全、可記錄的混合控制架構中。
5. 以可重現指標比較智慧方法與現有規則／PID 控制器。

## 5 Core Mental Models（5MM）

### 1. 表示法先於搜尋 / Representation precedes search

演算法只會在編碼所表達的解空間中搜尋。對二維參數 \(\theta=(K_p,K_d)\)，若搜尋盒為 \([0,4]\times[0,2]\)，解碼後超出範圍的基因必須修復或懲罰。遺傳演算法的適應度可寫成 \(J(\theta)=\frac{1}{N}\sum_{t=1}^N e_t^2+\lambda u_t^2\)。例如 4 個誤差為 \(0.2,0.1,0.3,0.2\)，平均平方誤差為 \(0.045\)，不是 0.8。Holland 於 1975 年系統化呈現自然與人工系統中的適應及遺傳演算法。[4]

### 2. 泛化靠未見資料檢查 / Generalisation is measured out of sample

訓練損失 \(L_{train}\) 只量度已用來調參的樣本。保留依時間或工況切分的驗證集，並以基準控制器對照。二元分類的 precision 是 \(TP/(TP+FP)\)，recall 是 \(TP/(TP+FN)\)；若漏掉碰撞風險更昂貴，單看 accuracy 會錯誤排序模型。Cortes 與 Vapnik 於 1995 年提出可處理不可分資料的 support-vector networks，將高維特徵空間中的間隔與泛化聯繫起來。[3]

### 3. 模型複雜度換取表達力 / Expressiveness costs data and assurance

單隱層網路 \(f(x)=W_2\sigma(W_1x+b_1)+b_2\) 可表示非線性映射；反向傳播沿損失梯度更新參數。Rumelhart、Hinton 與 Williams 於 1986 年展示以反向傳播學習內部表示。[2] 模型能擬合複雜關係，不表示它在分佈外輸入可靠；需另設範圍檢查與安全監督器。

### 4. 不確定性可由規則明示 / Fuzzy rules make graded decisions explicit

模糊隸屬度 \(\mu_A(x)\in[0,1]\) 表示元素對模糊集合的隸屬程度，不是隨機事件機率。Zadeh 於 1965 年提出 fuzzy sets。[5] 三角隸屬函數 \(\mathrm{tri}(x;a,b,c)=\max(\min((x-a)/(b-a),(c-x)/(c-b)),0)\)。當距離為 0.30 m，近距規則可有 \(\mu=0.5\)，令煞車輸出平滑介於「慢」與「停」之間。

### 5. 最佳化要算成本與約束 / Optimisation includes cost and constraints

模擬退火以 \(P(accept)=\exp(-\Delta J/T)\) 接受較差解，溫度 \(T\) 下降後接受機率降低。若 \(\Delta J=2\)、\(T=1\)，機率為 \(e^{-2}\approx0.1353\)。搜尋結果仍須滿足碰撞、致動器飽和及時間限制；低成本的不可行解不是好解。

## 3 Deep Dives（5DD）

### A. 泛化與 margin / Generalisation and margin

A support-vector classifier predicts \(\hat y=\mathrm{sign}(w^T\phi(x)+b)\). In the separable hard-margin case it minimises \(\frac12\lVert w\rVert^2\) subject to \(y_i(w^T\phi(x_i)+b)\ge1\). The margin is \(2/\lVert w\rVert\); a wider margin can improve generalisation, but kernel choice and data shift still matter. Cortes and Vapnik (1995) extended the support-vector network treatment to non-separable data.[3]

支援向量分類器預測 \(\hat y=\mathrm{sign}(w^T\phi(x)+b)\)。可分資料的硬間隔形式最小化 \(\frac12\lVert w\rVert^2\)，並要求每個樣本滿足 \(y_i(w^T\phi(x_i)+b)\ge1\)。間隔寬度為 \(2/\lVert w\rVert\)。較寬間隔可能有利泛化，但核函數選擇及資料分佈改變仍會影響結果。Cortes 與 Vapnik（1995）把支援向量網路推展至不可分資料。[3]

### B. 模糊控制與經典控制 / Fuzzy control and classical control

A fuzzy controller maps measured variables to actions through fuzzification, rule evaluation, aggregation, and defuzzification. For distance \(d\), use near-membership \(\mu_N(d)=\mathrm{clip}((0.50-d)/0.30,0,1)\), and command speed \(v=0.8(1-\mu_N)\) m/s. At \(d=0.35\) m, \(\mu_N=0.5\) and \(v=0.4\) m/s. This transparent rule is useful when operators can specify linguistic thresholds. A tuned PID may be simpler to analyse for a known plant; compare both against the same disturbances and actuator limits.

模糊控制器經由模糊化、規則評估、聚合及解模糊，把量測值映射成動作。對距離 \(d\)，定義近距隸屬度 \(\mu_N(d)=\mathrm{clip}((0.50-d)/0.30,0,1)\)，速度命令為 \(v=0.8(1-\mu_N)\) m/s。當 \(d=0.35\) m，\(\mu_N=0.5\)，故 \(v=0.4\) m/s。若操作人員能定義語言式閾值，此規則易於檢查。對已知被控體，整定 PID 可能較易分析；須在相同擾動和致動器限制下比較兩者。

### C. 演化搜尋與可重現性 / Evolutionary search and reproducibility

A genetic algorithm evaluates a population, selects parents, recombines and mutates encoded candidates, then repeats. The objective must penalise unsafe behaviour and report a validation score. Random seeds make a run repeatable but do not prove robustness; report results over multiple seeds and held-out scenarios. Holland’s 1975 book is a foundational account of adaptation in natural and artificial systems.[4]

遺傳演算法評估一群候選解，選擇親代、交叉與突變編碼，再反覆更新族群。目標函數須懲罰不安全行為，並另報驗證分數。固定隨機種子可重現單次執行，但不證明穩健性；應以多個種子及保留工況報告結果。Holland 1975 年著作是自然與人工系統適應的基礎論述之一。[4]

## 3 分歧點（3DG）

### 1. 可解釋的規則 vs 高容量網路

**A：** 模糊規則讓工程師直接檢查觸發條件，適合需求能被明確寫成規則、且資料不足以涵蓋罕見工況的子系統。Zadeh 的 fuzzy-set 表述提供部分隸屬的數學基礎。[5]  **B：** 神經網路可由資料學習複雜表示，適合高維感知；Rumelhart 等人 1986 年的反向傳播工作展示了內部表示學習。[2]  **裁決方式：** 固定安全限制與測試工況，比較性能、校準、可診斷性及維護成本，不以方法名稱決勝。

### 2. 離線訓練 vs 線上適應

**A：離線。** 部署前凍結模型，版本可追溯，較便於驗證與回退。  **B：線上。** 系統可追蹤磨耗或負載變化，但更新期間可能偏離已驗證行為。  **工程判準：** 先離線驗證；若線上更新不可避免，限制參數範圍、更新速率和允許狀態，提供 watchdog、停止條件及已驗證回退控制器。這是安全設計取捨，不是無條件採用在線學習。

### 3. 搜尋效率 vs 全域探索

**A：梯度法。** 可微目標下利用局部梯度，通常節省評估次數；但初值與局部極值會影響結果。  **B：演化／退火。** 可探索非凸或離散空間，代價是大量昂貴評估且沒有一般性的全域最優保證。  **裁決方式：** 先界定評估預算及可行域，再比較最佳驗證目標、跨種子變異及每次評估成本。

## 10 深度問題（10Q）

1. 分類資料時，為甚麼要先切分訓練集與測試集，再進行標準化？
2. 以 20 個測試樣本得到 18 個正確預測，accuracy 是多少？何時仍會誤導？
3. 在 SVM 中，margin、支援向量及正則化各自扮演甚麼角色？
4. 請為 0.35 m 的障礙距離計算上述模糊控制器的隸屬度與速度命令。
5. 若遺傳搜尋的每次模擬耗時 3 秒，族群 40 個、跑 25 代，忽略初始化需多少秒？
6. 為甚麼退火溫度下降時仍有機率接受較差解？
7. 用同一組資料調參又報測試分數，造成甚麼偏差？
8. 機械臂策略如何定義安全約束、目標函數與失敗代價？
9. 如何區分模糊隸屬度與事件機率？
10. 對倉庫避障 FYP，你會保留哪個安全監督器，並用何種基準與工況證明改進？

## 10 Worked Solutions（10SL）

以下單一 Python 3 標準函式庫程式逐題計算或檢查答案。它不依賴外部套件，可用 `python3` 執行。每一題都以可執行運算補上推理步驟。

```python
from math import exp

# 1. Train-only standardisation prevents test-set leakage.
train = [1.0, 2.0, 3.0]
test = [100.0]
mu = sum(train) / len(train)
variance = sum((x - mu) ** 2 for x in train) / len(train)
std = variance ** 0.5
assert round((test[0] - mu) / std, 3) == 120.025

# 2. Accuracy: 18 correct out of 20.
accuracy = 18 / 20
assert accuracy == 0.9
# With 19 negative and 1 positive, always-negative accuracy is also 0.95.

# 3. A linear SVM with w=(2,0) has margin width 2/||w|| = 1.
w_norm = (2**2 + 0**2) ** 0.5
margin = 2 / w_norm
assert margin == 1.0

# 4. Fuzzy near membership and speed at d=0.35 m.
d = 0.35
mu_near = max(0.0, min(1.0, (0.50 - d) / 0.30))
speed = 0.8 * (1 - mu_near)
assert round(mu_near, 3) == 0.5 and round(speed, 3) == 0.4

# 5. 40 candidates x 25 generations x 3 seconds per simulation.
seconds = 40 * 25 * 3
assert seconds == 3000

# 6. Simulated annealing accepts a worse move with exp(-delta/T).
acceptance = exp(-2 / 1)
assert round(acceptance, 4) == 0.1353

# 7. Reusing test data for tuning makes the reported score optimistic.
# Tiny demonstration: choose the larger of two noisy test scores.
noisy_scores = [0.80, 0.90]
selected = max(noisy_scores)
assert selected == 0.90  # selected score is no longer an untouched estimate

# 8. Safety-aware objective: tracking error plus effort and collision penalty.
tracking_error, effort, collision = 0.10, 0.20, 1
cost = tracking_error**2 + 0.05 * effort**2 + 1000 * collision
assert cost > 1000

# 9. Membership degree is graded set membership, not probability.
membership = 0.5
assert 0 <= membership <= 1
# No probability interpretation or sum-to-one condition is imposed.

# 10. Compare candidate to baseline on fixed scenarios; require no collisions.
baseline = {"success": 8, "trials": 10, "collisions": 0}
candidate = {"success": 9, "trials": 10, "collisions": 0}
assert candidate["success"] / candidate["trials"] > baseline["success"] / baseline["trials"]
assert candidate["collisions"] == 0
print("All 10 worked checks passed; fuzzy speed =", speed, "m/s")
```

**答案核對 / Answers:** (1) 只用訓練統計量可避免測試資訊滲漏；測試標準分數約為 120.025。 (2) 0.90；類別不平衡時高 accuracy 可掩蓋少數類失敗。 (3) margin 寬度為 1；支援向量決定邊界，正則化抑制過度複雜。 (4) \(\mu=0.5\)，速度 0.4 m/s。 (5) 3000 秒，即 50 分鐘。 (6) 約 0.1353。 (7) 以測試集選模型會令其不再是獨立估計。 (8) 碰撞罰則令失敗解成本超過 1000。 (9) 隸屬度不是機率分佈。 (10) 候選成功率 0.9，高於基準 0.8，且兩者零碰撞；仍需更多工況與重複試驗。

## 5 Mermaid 圖（5MR）

### 圖 1：方法選擇路徑 / Method selection

```mermaid
flowchart TD
    A[Define engineering objective] --> B{Labels available?}
    B -->|Yes| C{High-dimensional features?}
    C -->|Yes| D[Compare neural network and SVM]
    C -->|No; explicit rules useful| E[Fuzzy controller]
    B -->|No; tune parameters| F{Objective differentiable?}
    F -->|Yes| G[Gradient-based baseline]
    F -->|No or discrete| H[Genetic algorithm or annealing]
    D --> I[Validate against baseline and safety constraints]
    E --> I
    G --> I
    H --> I
```

### 圖 2：監督式學習資料流程 / Supervised learning pipeline

```mermaid
flowchart LR
    A[Raw sensor examples] --> B[Split by time or operating condition]
    B --> C[Fit preprocessing on train only]
    C --> D[Train model]
    D --> E[Select settings on validation set]
    E --> F[Freeze model and evaluate once on test set]
    F --> G[Report metrics and failure cases]
```

### 圖 3：模糊控制器 / Fuzzy control loop

```mermaid
flowchart LR
    A[Distance sensor d] --> B[Fuzzification: near / far]
    B --> C[Rules: near implies slow]
    C --> D[Aggregate rule outputs]
    D --> E[Defuzzify speed command]
    E --> F[Safety saturation and stop override]
    F --> G[Robot actuator]
    G --> A
```

### 圖 4：遺傳搜尋迴圈 / Genetic search loop

```mermaid
flowchart TD
    A[Encode bounded controller parameters] --> B[Evaluate population in simulator]
    B --> C[Penalise collision and constraint violation]
    C --> D{Stop budget reached?}
    D -->|No| E[Select parents]
    E --> F[Crossover and mutation]
    F --> B
    D -->|Yes| G[Validate best candidate on held-out scenarios]
    G --> H[Compare with baseline and archive seed]
```

### 圖 5：混合智慧控制與回退 / Hybrid intelligent control with fallback

```mermaid
stateDiagram-v2
    [*] --> ClassicalController
    ClassicalController --> LearnedProposal: valid sensor state
    LearnedProposal --> SafetyMonitor: propose bounded action
    SafetyMonitor --> LearnedProposal: within envelope
    SafetyMonitor --> Fallback: violation or timeout
    Fallback --> ClassicalController: safe state restored
    LearnedProposal --> ClassicalController: confidence low
    ClassicalController --> [*]: controlled stop
```

## FYP 實作交付物 / FYP deliverables

**問題設定：** 比較倉庫機械人避障的現有狀態機或 PID 基準，與一個計算智慧候選（模糊控制、SVM 感知／狀態分類，或遺傳演算法調參）。一次只改一項設計，避免無法歸因。

**可重現實驗：** 固定地圖、起終點、障礙物配置及感測器雜訊；訓練／搜尋情境與保留測試情境分離。每個候選記錄程式版本、參數、隨機種子和模擬條件。

**必交評估：** 至少報告任務成功率、碰撞次數、完成時間、路徑長度及致動器飽和比例。呈現每個情境的試驗數與分母，並和未改動基準比較。碰撞是硬性安全指標，不能被平均路徑時間抵銷。

**工程檢查：** 確認單位一致；速度用 m/s、距離用 m、時間用 s。測試感測器失效、超出訓練範圍及計算逾時。任何學習器只提出受限命令，獨立安全層可拒絕命令並回退至已驗證控制器。

## 本科閱讀路徑 / Reading path

1. 先讀 CUHK MAE 官方課程描述，確認 MAEG5060 範圍。[1]
2. 讀 Rumelhart、Hinton 與 Williams（1986），理解反向傳播學習內部表示的基本觀念。[2]
3. 讀 Cortes 與 Vapnik（1995），理解支援向量分類的間隔與不可分資料。[3]
4. 讀 Holland（1975），了解遺傳搜尋的表示、選擇及適應概念。[4]
5. 讀 Zadeh（1965），建立模糊集合的數學語義。[5]

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK MAE Mechanical and Automation Engineering course descriptions"
[2]: https://doi.org/10.1038/323533a0 "Rumelhart, Hinton, and Williams, Learning representations by back-propagating errors, 1986"
[3]: https://doi.org/10.1007/BF00994018 "Cortes and Vapnik, Support-Vector Networks, 1995"
[4]: https://mitpress.mit.edu/9780472084609/adaptation-in-natural-and-artificial-systems/ "Holland, Adaptation in Natural and Artificial Systems"
[5]: https://doi.org/10.1016/S0019-9958%2865%2990241-X "Zadeh, Fuzzy Sets, 1965"
