# 🚀 Week 1 Kickoff — 24-Week IRE Bootcamp

> **Week 1 / 24 · Phase 1: Foundations · Focus: MAEG2020 Engineering Mechanics**
> **用途 / Purpose:** 本頁是 24 週週末 bootcamp 的開場與第一週執行計劃，不是 MAEG2020 的完整課程講義。 / This page launches the 24-week weekend bootcamp and specifies Week 1; it is not a complete MAEG2020 lecture note.

## 本週要完成甚麼 / Week 1 outcome

到週日結束時，你應能替一個靜止的平面剛體畫自由體圖，解出支承反力，並用力與力矩的殘差檢查答案。你亦會為 3R 機械臂定義座標系，記錄假設，為後續機器人學工作留下可重現的起點。

By Sunday, you should be able to draw a free-body diagram for a stationary planar rigid body, solve its support reactions, and check the answer using force and moment residuals. You will also define coordinate frames for a 3R arm and record assumptions as a reproducible starting point for later robotics work.

靜力學的平面剛體平衡條件是 \(\sum F_x=0\)、\(\sum F_y=0\) 及 \(\sum M_O=0\)。力合量為零仍不足以保證剛體平衡；力矩也必須為零。[1] MIT 的本科工程力學課程把靜力平衡、支承、桁架、樑與框架列為結構力學的核心內容。[2]

For planar rigid-body equilibrium, use \(\sum F_x=0\), \(\sum F_y=0\), and \(\sum M_O=0\). Zero resultant force alone does not ensure rigid-body equilibrium; the resultant moment must also vanish.[1] MIT’s undergraduate engineering mechanics course includes static equilibrium, supports, trusses, beams, and frames as core structural mechanics topics.[2]

## 週末安排 / Weekend plan

預留約 8–10 小時；時間可因工作與先備程度調整。先求清楚的受力模型，再增加題目數量。

| 時段 | 任務 | 可檢查的結果 |
|---|---|---|
| 週六上午 2 小時 | 重溫力向量、分解、力矩、支承反力；閱讀 MAEG2020 筆記中與靜力平衡相關的部分（若該筆記已在 repo）。 | 一頁符號表；每個量附 SI 單位。 |
| 週六上午 1 小時 | 練習畫自由體圖：先隔離物體，再列外力、作用點與力臂。 | 三張標有座標軸與方向的圖。 |
| 週六下午 2 小時 | 解下方樑反力例題，另做至少兩題平面平衡題。 | 手算解與獨立數值檢查。 |
| 週六下午 1 小時 | 選定小專題：3R 機械臂為預設；若沒有機械臂尺寸，可用明確標示的假設幾何。 | 問題定義、尺度與坐標慣例。 |
| 週日上午 2 小時 | 建立 3R 座標系草圖及參數表；不要把尚未說明的機械臂尺寸當成已知。 | 標明三個關節軸、基座與工具座標系。 |
| 週日下午 1 小時 | 跑 Python 平衡檢查，寫反思及下一週問題。 | 可重跑程式、短反思、已知阻礙。 |

若只有 5 小時，優先完成自由體圖、樑例題、程式殘差檢查及機械臂座標草圖。設備不是必要條件；紙筆或程式模型均可。

If only five hours are available, prioritize the free-body diagrams, beam example, residual check, and arm-frame sketch. Physical hardware is optional; paper and a computational model are sufficient.

## 本週的五個力學模型 / Five mechanics models

1. **隔離系統 / Isolate the system.** 平衡方程只對已選定的物體或系統列寫。切開連接處時，要以未知內力或支承反力取代被移除的環境作用。每個力都要有方向、作用點與單位。
2. **力是向量 / Force is a vector.** 在平面內，\(\mathbf F=F_x\mathbf i+F_y\mathbf j\)。若角度 \(\theta\) 從正 x 軸量起，則 \(F_x=F\cos\theta\)、\(F_y=F\sin\theta\)。例如 \(10\,\text{N}\) 以 \(30^\circ\) 向上作用，分量為 \((8.66,5.00)\,\text{N}\)。
3. **力矩取決於力臂 / Moment depends on the lever arm.** \(\mathbf M_O=\mathbf r\times\mathbf F\)；平面標量式為 \(M_O=xF_y-yF_x\)，單位是 N·m。相同大小的力，若作用線不同，轉動效果也不同。[1]
4. **平衡是三條獨立條件 / Equilibrium has three independent planar conditions.** \(\sum F_x=0\)、\(\sum F_y=0\)、\(\sum M_O=0\)。未知反力數量、幾何約束與方程數量必須相容；不相容時不能靠任意刪除方程得到答案。
5. **模型需要殘差驗證 / Validate the model with residuals.** 解完後回代全部平衡方程，檢查力殘差（N）及力矩殘差（N·m）。若結果只在四捨五入誤差內接近零，再核對方向、幾何、單位與支承模型。

## 算例：簡支樑上的集中載荷 / Worked example: point load on a simply supported beam

一根長 \(L=2.0\,\text{m}\) 的水平樑，左端 A 為銷支承，右端 B 為滾輪支承。向下集中力 \(P=300\,\text{N}\) 作用於距 A 點 \(a=0.8\,\text{m}\) 處。忽略樑重。求支承反力。

A horizontal beam of length \(L=2.0\,\text{m}\) has a pin at A and a roller at B. A downward point load \(P=300\,\text{N}\) acts \(a=0.8\,\text{m}\) from A. Neglect beam weight. Find the support reactions.

自由體圖包含 \(A_x,A_y,B_y\) 與向下的 \(P\)。取逆時針為正：

The free-body diagram contains \(A_x,A_y,B_y\) and downward \(P\). Take counter-clockwise moments as positive:

\[
\sum M_A=0: \quad 2.0B_y-300(0.8)=0 \Rightarrow B_y=120\,\text{N}.
\]
\[
\sum F_y=0: \quad A_y+B_y-300=0 \Rightarrow A_y=180\,\text{N}; \qquad \sum F_x=0 \Rightarrow A_x=0\,\text{N}.
\]

答案：\(A_x=0\,\text{N}\)、\(A_y=180\,\text{N}\)、\(B_y=120\,\text{N}\)。力矩檢查為 \(2(120)-0.8(300)=0\,\text{N·m}\)。反力合計 \(180+120=300\,\text{N}\)，與載荷平衡。這是靜定模型的平衡解；材料應力與撓度不在本週範圍。

Answer: \(A_x=0\,\text{N}\), \(A_y=180\,\text{N}\), and \(B_y=120\,\text{N}\). The moment check is \(2(120)-0.8(300)=0\,\text{N·m}\). The reactions sum to the applied \(300\,\text{N}\). This is an equilibrium solution for a statically determinate model; stress and deflection are outside this week’s scope.

## 練習與檢核 / Practice and checks

先自行作答，再對照檢核值。角度均從水平正向量起，力矩逆時針為正。

1. 一個平面物體受 \(6\,\text{N}\) 向右、\(8\,\text{N}\) 向上及一個未知力 \(\mathbf R\)。要使合力為零，求 \(R_x,R_y,|R|\)。**檢核：** \((-6,-8)\,\text{N}\)，\(|R|=10\,\text{N}\)。
2. 在距 O 點 \(0.40\,\text{m}\) 的水平位置施加向上 \(25\,\text{N}\) 力，求 O 點力矩。**檢核：** \(+10\,\text{N·m}\)。
3. 將樑例題的載荷移到距 A 點 \(1.2\,\text{m}\)，其餘不變。求兩個垂直反力。**檢核：** \(A_y=120\,\text{N}, B_y=180\,\text{N}\)。
4. 兩個大小均為 \(40\,\text{N}\) 的反向平行力，相距 \(0.25\,\text{m}\)，形成力偶。求力偶矩大小。**檢核：** \(10\,\text{N·m}\)；力偶不依賴取矩原點。
5. 用你選定的 3R 幾何，標示三個關節軸方向。解釋哪些外力可由靜力平衡求得，哪些資訊還需要連桿尺寸、質量、關節狀態或接觸條件。

Python 3 無需第三方套件即可核對算例；程式列出平衡殘差，並在精度範圍內斷言其為零：

```python
# Simply supported beam: L=2.0 m, P=300 N, a=0.8 m from A
L, P, a = 2.0, 300.0, 0.8
By = P * a / L
Ay = P - By
Ax = 0.0
force_x = Ax
force_y = Ay + By - P
moment_A = L * By - a * P
print(f"Ax={Ax:.1f} N, Ay={Ay:.1f} N, By={By:.1f} N")
print(f"residuals: Fx={force_x:.2e} N, Fy={force_y:.2e} N, MA={moment_A:.2e} N m")
assert abs(force_x) < 1e-12
assert abs(force_y) < 1e-12
assert abs(moment_A) < 1e-12
```

## 3R 機械臂選題 / 3R arm project option

**本週範圍：**畫一張機械臂側視或俯視草圖，標出基座、三個轉動關節軸、連桿長度符號 \(L_1,L_2,L_3\)，並定義基座座標系。建立簡表記錄座標系原點、軸方向、角度正向及尺寸來源。若尺寸是自行假設，明確標記為「示例假設」，不要冒充實機數據。

**This week:** sketch the arm in side or plan view. Mark the base, three revolute axes, symbolic link lengths \(L_1,L_2,L_3\), and a base frame. Record each frame origin, axis direction, positive angle direction, and source of dimensions. Label invented dimensions as example assumptions rather than measured hardware data.

Denavit–Hartenberg（D–H）參數可用四個參數描述相鄰連桿座標系的齊次轉換；旋轉關節的關節變數通常是 \(\theta_i\)，平移關節則通常是 \(d_i\)。不同合法座標指派可有不同中間參數，但在工具座標定義一致時，末端位姿應一致。[3] 本週只需畫座標系，不要求完成逆運動學或力矩控制。

Denavit–Hartenberg (D–H) parameters describe the homogeneous transform between adjacent link frames with four parameters. For a revolute joint, the variable is typically \(\theta_i\); for a prismatic joint, it is typically \(d_i\). Valid frame assignments may produce different intermediate parameters, while the end-effector pose remains the same when the tool frame is held fixed.[3] This week requires a frame sketch, not inverse kinematics or torque control.

## 交付物 / Deliverables

- 一份標有座標軸、外力、作用點與單位的自由體圖。
- 五道練習的解題步驟；至少一題附平衡殘差。
- 一張 3R 機械臂座標系草圖及參數／假設記錄。
- 已執行的 Python 檢核程式輸出。
- 約 150–250 字反思：哪個受力假設最影響答案？你如何驗證？下週要補甚麼資料？

- One free-body diagram with axes, external forces, points of application, and units.
- Worked steps for all five exercises; include an equilibrium residual for at least one.
- A 3R arm frame sketch with parameter and assumption notes.
- Output from the executed Python check.
- A 150–250 word reflection: Which force-model assumption most affects the answer? How did you validate it? What information should you obtain next week?

完成標準不是「100% 進度」，而是另一位同學能從你的圖與數字重建模型並重算結果。若未完成，記錄具體阻礙及下一步，不要把未做項目標成完成。

Completion means another learner can reconstruct and recalculate your model from the diagram and numbers. If an item remains incomplete, record the specific blocker and next action instead of marking it done.

## 24 週的位置 / Where Week 1 sits in the 24 weeks

本 bootcamp 的四階段是工作安排，不代表 CUHK 的正式學位課程表。CUHK MAE 官方課程介紹指出其 MSc 涵蓋機械與自動化工程的進階技術，尤其包括機器人、人工智能、先進製造／精密工程及能源系統。[4] 本計劃以基礎力學起步，再銜接機電、機器人與整合專題。

The four phases below are a bootcamp plan, not CUHK’s official degree timetable. CUHK MAE’s programme description identifies advanced mechanical and automation engineering topics, including robotics, AI, advanced fabrication/precision engineering, and energy systems.[4] This plan starts with mechanics and proceeds to mechatronics, robotics, and an integrated project.

| 週次 | 階段 | 方向 |
|---|---|---|
| 1–6 | Foundations | 工程力學、材料、熱力學、流體與相關基礎。 |
| 7–12 | Mechatronics | 感測、致動、控制、機械設計與製造。 |
| 13–18 | Robotics | 運動學、動力學、感知與機器人應用。 |
| 19–24 | Integration | 專題定義、原型／模擬、驗證、文件與作品集。 |

下一週預告：把靜力平衡延伸到單自由度剛體運動與旋轉慣量；先確認課程地圖或 week-plan 文件中的 Week 2 安排，再選用對應筆記。

Next week preview: extend static equilibrium to single-degree-of-freedom rigid-body motion and rotational inertia. Check the Week 2 entry in the course map or week-plan file before selecting the corresponding notes.

## 五張本週專屬圖 / Five Week 1 diagrams

### 1. 從問題到可檢驗模型 / From problem to testable model

```mermaid
flowchart TD
    A[描述物體與支承] --> B[選定系統邊界]
    B --> C[畫自由體圖]
    C --> D[標力與力臂]
    D --> E[寫三條平衡方程]
    E --> F[解未知反力]
    F --> G[回代檢查殘差]
    G --> H{殘差及單位合理？}
    H -->|是| I[記錄解與假設]
    H -->|否| C
```

### 2. 平面樑自由體圖 / Beam free-body diagram

```mermaid
graph LR
    A((A: pin)) ---|0.8 m| P[↓ 300 N]
    P ---|1.2 m| B((B: roller))
    A -.->|Ax, Ay| X[反力未知]
    B -.->|By| Y[反力未知]
```

### 3. 平衡方程的角色 / Role of equilibrium equations

```mermaid
flowchart LR
    F1[ΣFx = 0] --> R[平面剛體平衡]
    F2[ΣFy = 0] --> R
    M[ΣMA = 0] --> R
    R --> S[支承反力與載荷一致]
    S --> C[檢查另一取矩點及單位]
```

### 4. 3R 專題邊界 / 3R project boundary

```mermaid
flowchart TD
    G[機械臂幾何與支承] --> K[定義基座及關節軸]
    K --> D[記錄 L1 L2 L3 與角度正向]
    D --> W1[Week 1: 座標系草圖]
    W1 --> W2[後續: 正向運動學]
    W2 --> W3[後續: 載荷與關節力矩]
    A[假設尺寸] -->|清楚標示| D
```

### 5. 每週學習回饋 / Weekly learning feedback

```mermaid
stateDiagram-v2
    [*] --> 定義問題
    定義問題 --> 建立模型
    建立模型 --> 求解與檢查
    求解與檢查 --> 交付紀錄
    交付紀錄 --> 反思阻礙
    反思阻礙 --> 下週問題
    下週問題 --> [*]
```

## 參考資料 / References

[1]: https://pressbooks.bccampus.ca/introductorygeneralphysics1phys1107/chapter/9-1-the-first-condition-for-equilibrium/ "OpenStax, The First Condition for Equilibrium"
[2]: https://ocw.mit.edu/courses/1-050-solid-mechanics-fall-2004/ "MIT OpenCourseWare, Solid Mechanics, Fall 2004"
[3]: https://users.cs.duke.edu/~brd/Teaching/Bio/asmb/current/Papers/chap3-forward-kinematics.pdf "Lynch and Park, Modern Robotics, Forward Kinematics and the Denavit-Hartenberg Convention"
[4]: https://dev.cuhk-mae.hkrnd.com/msc-in-mae/ "CUHK MAE, MSc in Mechanical and Automation Engineering"
