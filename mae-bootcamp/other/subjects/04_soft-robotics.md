# 04 Soft Robotics

**文件用途 / Purpose:** 12 週自學路線與資源索引，不是 CUHK 正式課程大綱。讀者由基本材料力學與 Python 起步，最後完成一個安全、可量測的軟體夾爪原型或等效模擬。 / A 12-week self-study roadmap and resource index, not an official CUHK syllabus. Learners start with basic mechanics and Python and finish a safe, measurable soft-gripper prototype or equivalent simulation.

## 學習成果 / Learning outcomes

完成路線後，學習者應能：

1. 解釋剛性機械手臂與軟體／連續體機器人在順應性、可建模性及接觸任務上的取捨。 / Explain trade-offs among compliance, modelability, and contact tasks.
2. 由壓差和有效面積估算氣動致動器的理想推力，並指出該估算的失效原因。 / Estimate ideal pneumatic actuator force from pressure and effective area, and identify why the estimate can fail.
3. 用曲率描述彎曲致動器，將長度、曲率、轉角互相換算。 / Describe a bending actuator by curvature and convert among length, curvature, and angle.
4. 設計簡單實驗，量度輸入壓力、彎曲角度與重複性。 / Design a simple experiment measuring input pressure, bend angle, and repeatability.
5. 建立基本控制迴路並記錄感測、延遲、遲滯或洩漏造成的偏差。 / Build a basic feedback loop and record errors caused by sensing, delay, hysteresis, or leakage.

## 路線圖 / 12-week roadmap

每週建議投入 4–6 小時。先完成桌面計算和低壓測試，再選擇實體製作。勿把下列週次視為院系學分或正式課程週次。 / Plan for 4–6 hours weekly. Complete desk calculations and low-pressure tests before fabrication. These weeks are not official departmental course weeks or credit-bearing instruction.

| Week | 主題與雙語術語 | 工作與可檢查成果 |
|---|---|---|
| 1 | 軟體機器人範疇；compliance 順應性、continuum body 連續體本體 | 閱讀 Rus & Tolley 2015 綜述摘要與 Harvard Toolkit 首頁。寫 150 字中英問題定義：你的目標物件、接觸風險及成功指標。 |
| 2 | 材料與大變形；elastomer 彈性體、hyperelastic 超彈性 | 量度三種矽膠或替代材料的質量、厚度和拉伸標距；記錄測試方式與安全資料。用應變 \(\epsilon=\Delta L/L_0\) 計算一次伸長率。 |
| 3 | 氣動致動器；pneumatic actuation 氣動致動 | 比較無拘束膨脹和纖維／布層限制膨脹。畫出腔體、受限面及預期彎曲方向。 |
| 4 | 幾何設計；constant-curvature model 定曲率模型 | 對長度 \(L=0.12\,\mathrm{m}\)、彎曲角 \(\theta=\pi/3\) 算曲率及外側弧長；說明定曲率假設。 |
| 5 | 製程與失效；molding 模具成型、bonding 黏合 | 以 Harvard Toolkit 的 fiber-reinforced actuator 流程作設計參考。交一頁製作流程圖和失效模式清單。 |
| 6 | 壓力、力與安全；gauge pressure 表壓 | 用 \(F_{ideal}=\Delta P A\) 算理想力。選定壓力源、調壓器、管線和洩壓方式；低壓水柱或受控氣源實測。 |
| 7 | 感測；proprioception 本體感測 | 以相機追蹤標記點作基線；測試電阻式彎曲感測器或簡單角度量測。交感測校正散點圖。 |
| 8 | 靜態模型與辨識；system identification 系統辨識 | 在至少五個壓力點升壓、降壓各量三次。比較線性擬合和升降壓曲線，標出遲滯。 |
| 9 | 開迴路控制；feedforward 前饋 | 建立壓力至角度查表或一次線性擬合。以未參與擬合的壓力點驗證預測誤差。 |
| 10 | 閉迴路控制；feedback 回授 | 以比例控制追蹤目標角度；限制輸出壓力，記錄超越量、穩定時間與穩態誤差。 |
| 11 | 接觸抓取；soft gripper 軟體夾爪 | 測試三種形狀／脆弱度不同的物件。記錄抓取成功率及損傷觀察，不宣稱超出樣本的通用性。 |
| 12 | 整合、驗證與簡報；design review 設計審查 | 提交 README、CAD／草圖、材料清單、測試 CSV、程式、失效分析、影片或模擬截圖及 5 分鐘簡報。 |

## 每週進度紀錄 / Weekly log

複製此表作為個人追蹤。日期由學習者填寫；狀態以未開始、進行中或完成記錄。 / Copy this table for personal tracking. Add your own dates and record status as not started, in progress, or complete.

| Week | Date | Status | Evidence / Notes |
|---|---|---|---|
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |
| 4 |  |  |  |
| 5 |  |  |  |
| 6 |  |  |  |
| 7 |  |  |  |
| 8 |  |  |  |
| 9 |  |  |  |
| 10 |  |  |  |
| 11 |  |  |  |
| 12 |  |  |  |

## 核心模型與數值例 / Core models and worked values

### 1. 有效面積估算致動力 / Ideal force estimate

對壓力差作用在有效面積上的簡化模型：

\[
F_{ideal}=\Delta P A.
\]

若表壓 \(\Delta P=30\,\mathrm{kPa}=30{,}000\,\mathrm{Pa}\)，有效面積 \(A=2.0\,\mathrm{cm^2}=2.0\times10^{-4}\,\mathrm{m^2}\)，則 \(F_{ideal}=6.0\,\mathrm{N}\)。這是理想化軸向力估算，不是保證輸出力。腔室幾何、膜材張力、端部拘束、摩擦及彎曲都會改變實際力。Harvard Biodesign Lab 說明其流體致動器可透過嵌入纖維等柔性材料，實現收縮、伸長、彎曲或扭轉；因此本式要配合實測，而不能代替本構或幾何模型。[1] [2]

### 2. 定曲率彎曲幾何 / Constant-curvature geometry

對長度固定、中心線為圓弧的單段致動器：

\[
\kappa=\frac{\theta}{L},\qquad R=\frac{1}{\kappa}=\frac{L}{\theta},\qquad \Delta L_{outer}=r\theta.
\]

取 \(L=0.12\,\mathrm{m}\)、\(\theta=60^\circ=1.0472\,\mathrm{rad}\)，得 \(\kappa=8.73\,\mathrm{m^{-1}}\)，中心線半徑 \(R=0.1146\,\mathrm{m}\)。若外側表面距中性軸 \(r=8\,\mathrm{mm}=0.008\,\mathrm{m}\)，則外側弧長差 \(\Delta L_{outer}=8.38\,\mathrm{mm}\)。這是幾何運動學近似；非均勻曲率、剪切、扭轉或接觸時應改用更完整的連續體模型。[3]

### 3. 軟材料試片的工程應變 / Engineering strain

\[
\epsilon=\frac{L-L_0}{L_0}.
\]

標距 \(L_0=25\,\mathrm{mm}\) 拉至 \(L=30\,\mathrm{mm}\)，工程應變為 \(0.20\)，即 20%。大變形彈性體的工程應變不等同真應變，也不足以描述其應力—應變關係；本課先用它整理測量結果，材料建模需另行學習超彈性本構。

## 重要觀點分歧 / Three design tensions

1. **順應性 vs 精確定位 / Compliance vs precise positioning.** Rus 與 Tolley（2015）指出柔軟本體帶來自然的環境適應性，但軟體機器人具有不同於剛性連桿機構的設計、製造與控制挑戰。[2] 軟體夾爪適合不規則、易損物件；若任務要求可重複的絕對位置與高剛度，則須評估感測補償、拘束結構，或採用剛柔混合機構。
2. **低維幾何模型 vs 高保真連續體模型 / Reduced geometry vs continuum mechanics.** 定曲率模型簡潔，適合入門尺寸估算與控制；Cosserat 桿或有限元素模型可描述更豐富變形，但校正和計算成本較高。Alessi 等人（2024）綜述桿模型在連續體與軟體機器人建模和控制中的適用方法，也指出模型選擇牽涉精度與計算效率。[3]
3. **模型式控制 vs 資料驅動控制 / Model-based vs data-driven control.** 解析模型可解釋參數如何影響動作，但材料遲滯、接觸與製程差異會造成模型誤差；資料驅動映射容易由實驗校正，卻只在已測條件附近可靠。建議以模型定義基線，再以留出資料測試辨識模型；不要把訓練資料上的擬合誤差當成泛化能力。

## 設計任務 / Design brief

設計一個單段氣動彎曲致動器，能以受控壓力讓柔性指狀構件包覆一個輕質物件。若沒有安全設備或製作條件，可用 Python 定曲率模擬替代實體建造。

交付物包括：

- 中英雙語需求陳述，含目標物件、成功條件和測試限制。
- 帶尺寸的剖面草圖，標示腔體、受限層、材料及壓力接口。
- 至少五個輸入壓力點的角度量測資料；升壓與降壓分開記錄。
- 一張壓力—角度圖、一次模型擬合，以及在保留測試點上的誤差。
- 安全檢查與故障紀錄，包括過壓、接頭脫落、破裂和夾傷風險。
- 結論只涵蓋實際測試過的壓力範圍、物件和樣本數。

## 10 個深度問題 / Questions

1. 軟體機器人的「軟」應以材料模數、結構順應性，還是任務中的接觸行為定義？
2. 為何 \(F=\Delta P A\) 對腔體致動器通常只是理想估算？請列出兩個力學因素。
3. 定曲率假設何時有用？出現哪些變形時會失準？
4. 若固定 \(L\) 並將彎曲角由 \(30^\circ\) 增至 \(60^\circ\)，曲率改變多少倍？
5. 為何相同壓力在升壓與降壓過程可能產生不同角度？如何設計實驗量化差異？
6. 只有末端相機量測時，哪些內部形狀資訊無法直接觀察？可加入何種感測？
7. 以壓力作為控制輸入時，閥、管路和腔體容積如何影響響應時間？
8. 軟夾爪面對易碎物件時，順應性如何減少局部接觸壓力？還有哪些因素仍會造成損壞？
9. 模型式控制和資料驅動控制各自依賴哪些校正資料或假設？如何公平比較？
10. 你會用哪些量化指標證明原型「成功」？如何避免只挑成功案例報告？

## 可執行 Python 練習 / Runnable Python exercise

此程式計算前述理想力、定曲率和外側弧長差，並輸出不同角度下的曲率。只使用 Python 標準函式庫。 / This program calculates the ideal force, constant curvature, and outer-arc length difference from the examples above. It uses only the Python standard library.

```python
from math import pi

pressure_pa = 30_000.0
area_m2 = 2.0e-4
length_m = 0.12
radius_from_neutral_axis_m = 0.008

force_n = pressure_pa * area_m2
print(f"Ideal force: {force_n:.2f} N")

for angle_deg in (30.0, 60.0, 90.0):
    angle_rad = angle_deg * pi / 180.0
    curvature_per_m = angle_rad / length_m
    centerline_radius_m = 1.0 / curvature_per_m
    outer_arc_difference_m = radius_from_neutral_axis_m * angle_rad
    print(
        f"angle={angle_deg:.0f} deg, "
        f"curvature={curvature_per_m:.2f} 1/m, "
        f"centerline_radius={centerline_radius_m:.4f} m, "
        f"outer_arc_difference={outer_arc_difference_m * 1000:.2f} mm"
    )
```

預期結果首行為 `Ideal force: 6.00 N`。60° 時曲率約 `8.73 1/m`，外側弧長差約 `8.38 mm`。

## 五張課程路線圖 / Five subject-specific diagrams

### 1. 學習概念地圖 / Concept map

```mermaid
mindmap
  root((Soft robotics))
    Mechanics
      Large deformation
      Compliance
      Constant curvature
      Cosserat rods
    Actuation
      Pneumatic chambers
      Fiber constraints
      Tendons
    Materials and fabrication
      Elastomers
      Molding
      Bonding
    Sensing and control
      Shape sensing
      Calibration
      Feedback
    Validation
      Pressure-angle data
      Hysteresis
      Grasp trials
```

### 2. 致動方式選擇 / Actuation selection

```mermaid
flowchart TD
    A[Define task and environment] --> B{Need distributed soft contact?}
    B -->|Yes| C{Can supply safe fluid pressure?}
    C -->|Yes| D[Pneumatic elastomer actuator]
    C -->|No| E{Need remote tendon drive?}
    E -->|Yes| F[Tendon-driven continuum body]
    E -->|No| G[Compare compliant electromagnetic or thermal drive]
    B -->|No| H[Compare rigid or hybrid mechanism]
    D --> I[Measure force, angle, leakage]
    F --> J[Measure tendon travel and shape]
    G --> K[Measure temperature and response]
    H --> L[Compare task-level performance]
```

### 3. 原型驗證流程 / Prototype validation flow

```mermaid
flowchart LR
    A[Specify object and success metric] --> B[Sketch actuator and constraints]
    B --> C[Estimate force and curvature]
    C --> D[Build or simulate]
    D --> E[Run low-risk calibration]
    E --> F{Data repeatable?}
    F -->|No| G[Inspect leaks, bonds, sensing]
    G --> D
    F -->|Yes| H[Hold out test points]
    H --> I[Report error and failure cases]
```

### 4. 量測品質迴圈 / Measurement quality loop

```mermaid
stateDiagram-v2
    [*] --> Setup
    Setup --> ZeroSensors
    ZeroSensors --> ApplyPressure
    ApplyPressure --> RecordShape
    RecordShape --> VentAndRepeat
    VentAndRepeat --> CheckRepeatability
    CheckRepeatability --> ApplyPressure: repeat trial
    CheckRepeatability --> Recalibrate: drift or hysteresis unreported
    Recalibrate --> ZeroSensors
    CheckRepeatability --> SaveDataset: acceptance criteria met
    SaveDataset --> [*]
```

### 5. 夾爪系統元件 / Gripper system components

```mermaid
classDiagram
    class PressureSource {
      +setPressure(p)
      +vent()
    }
    class SoftActuator {
      +geometry
      +material
      +bend(angle)
    }
    class Sensor {
      +measureAngle()
      +calibrate()
    }
    class Controller {
      +targetAngle
      +update()
      +limitPressure()
    }
    class TestObject {
      +mass
      +shape
      +fragility
    }
    PressureSource --> SoftActuator : fluid line
    SoftActuator --> Sensor : deformation
    Sensor --> Controller : measured angle
    Controller --> PressureSource : command
    SoftActuator --> TestObject : compliant contact
```

## 資源索引 / Resource index

1. [Harvard Soft Robotics Toolkit](https://softroboticstoolkit.com/) — 設計、製作、建模、表徵及控制資源；Harvard Biodesign Lab 的介紹頁說明 Toolkit 收錄致動器、感測器、控制及可下載設計文件。[1]
2. [Harvard Biodesign Lab: Soft Robotics](https://biodesign.seas.harvard.edu/soft-robotics) — 多材料流體致動器的研究介紹，包括模具製作和壓力流體輸入。[4]
3. [Rus and Tolley, “Design, fabrication and control of soft robots,” Nature, 2015](https://doi.org/10.1038/nature14543) — 軟體機器人設計、製作與控制的綜述。卷 521，頁 467–475，線上發表日為 2015-05-27。[2]
4. [Alessi et al., “Rod models in continuum and soft robot control: a review,” arXiv:2407.05886, 2024](https://arxiv.org/abs/2407.05886) — 連續體與軟體機器人的桿模型及控制回顧；適合完成定曲率入門後延伸閱讀。[3]
5. [Georgia Tech Chen–Mazumdar Lab: Continuum and Soft Robotics](https://sites.gatech.edu/chen-mazumdar/continuum-robotics/) — 研究範疇包含柔性機構、致動架構、形狀感測與醫療機器人應用。[5]

## References

[1]: https://biodesign.seas.harvard.edu/soft-robotics-toolkit-0 "The Soft Robotics Toolkit, Harvard Biodesign Lab"
[2]: https://www.nature.com/articles/nature14543 "Design, fabrication and control of soft robots"
[3]: https://arxiv.org/abs/2407.05886 "Rod models in continuum and soft robot control: a review"
[4]: https://biodesign.seas.harvard.edu/soft-robotics "Soft Robotics, Harvard Biodesign Lab"
[5]: https://sites.gatech.edu/chen-mazumdar/continuum-robotics/ "Continuum and Soft Robotics, Georgia Tech"
