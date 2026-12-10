# EEEN* Energy Electives

**Phase 4 · Integration / FYP | Priority: ★★**  
**用途 / Purpose:** 本頁是能源相關電機選修的跨領域索引與自學地圖，不是單一課程講義。它協助 MAE 學生依專題需要選擇電力系統、電力電子、儲能或能源轉換主題。課程開設、先修及學分以 CUHK 當年官方課程頁為準；以下列出的課程皆為 CUHK ELEG 課程，不宣稱是 MAE 必修或本系選修。

Energy topics matter to mobile robots, off-grid demonstrations, electrified mechanisms and sustainable automation. For a fixed-base arm, start with power budgeting, motor-drive losses and thermal limits. For a mobile or remote system, add storage sizing, charging, safety and lifecycle questions.

## 選修定位與核實課程 / Course map

先由「系統問題」而非課名開始：若要理解供電網與機電能量轉換，從 ELEG3601 入手；若要設計轉換器、充電器或再生制動介面，先修 ELEG3207，並按需求再看 ELEG4215；若研究太陽能或低碳發電，ELEG5753 是研究生課程，須先核實資格。官方課程內容會更新，請以每學年課程手冊及系網頁為準。[1] [3] [4]

- **ELEG3601 Introduction to Electric Power Systems (3 units)**：電力系統、電能轉換、電路、電機及電力裝置互連；官方頁列有先修條件。[1]
- **ELEG3207 Introduction to Power Electronics (3 units)**：AC–DC、DC–DC、DC–AC、AC–AC 開關式轉換器及其控制，應用包括 EV 充電與清潔能源發電；官方頁列有先修條件。[1]
- **ELEG4215 Power Converter Circuits**：Power Converter Circuits。2025–26 官方課程清單採用 ELEG4215 代碼；選課時以當年官方課程清單為準。[4]
- **ELEG5753 Solar Cells and Beyond for Low-carbon Energy**：CUHK EE 研究生課程，涵蓋太陽能電池原理及相關低碳能源技術；它不是本科 MAE 學生可自動修讀的選項，須查核當年規定。[3]

### 選擇路徑 / Choose by project need

| 專題需求 / Need | 優先閱讀 / Start with | 做出來的判斷 / Decision to make |
|---|---|---|
| 固定底座機械臂的電源與熱設計 / Fixed-base arm power and thermal design | ELEG3207 的轉換器概念；搭配馬達驅動器資料表 | 電池／電源額定值、峰值功率、轉換損耗與散熱是否足夠 |
| AMR、外勤機器人或離網展示 / AMR, field robot or off-grid demo | ELEG3601，再讀儲能與電池安全資料 | 負載時序、續航、充電窗口、備援及能量餘量 |
| 再生制動或直流母線 / Regenerative braking or DC bus | ELEG3207；追查驅動器能否回灌及母線限制 | 回收能量實際流向、母線過壓保護、電池充電接受能力 |
| 太陽能供電 / Solar-powered system | ELEG5753 的公開課程範圍及光伏元件資料 | 日照與負載錯配時需多大儲能或可調負載 |

## 五個核心模型 / Five mental models

1. **能量守恆，能量品質不同 / Conservation and quality.** 能量平衡可寫為 \(E_{in}=E_{useful}+E_{loss}+\Delta E_{stored}\)。火用（exergy）表示在指定環境下可轉成有用功的最大量；能源數量相同，不代表可用功相同。這讓電、熱與燃料不能只按焦耳直接互換。
2. **功率與能量是兩個尺寸 / Power is not energy.** \(E=P t\)。一個 48 V、20 Ah 電池的名義能量為 \(48\times20=960\,Wh\)；若負載平均 120 W，理想續航是 \(960/120=8\,h\)。實際續航需扣除轉換損失、不可用容量、溫度與老化影響。電池容量（Wh）不能單獨保證瞬間功率（W）。
3. **效率沿轉換鏈相乘 / Conversion efficiencies multiply.** 電池至機械輸出的效率若依序為 0.95、0.90、0.85，整體為 \(0.95\times0.90\times0.85=0.727\)，即約 72.7%。逐級效率相加會錯估能量損失。
4. **儲能把時序問題搬到另一時刻 / Storage shifts energy in time.** 儲能可平衡供給與需求，但不會創造能量。NLR 的 2025 公用級電池基準採用往返效率 85%，其定義是有用輸出能量除以有用輸入能量；此基準屬特定系統假設，不可直接套作小型機器人電池規格。[5]
5. **技術比較必須固定功能單位 / Compare by functional service.** 比較電池、燃料電池或電網供電時，先指定同一服務，例如「提供 1 kWh 可用直流電」或「完成一個 8 小時任務」。計入轉換設備、燃料／充電來源、壽命、安全與維修，否則比較基準不一致。燃料電池將燃料化學能直接轉成電能，並需持續補充燃料與氧化劑；淨效率還受燃料利用率及輔助設備影響。[6]

## 三個值得保留的分歧 / Three real design disagreements

### 1. 集中式供電或分散式微電網？ / Central grid or distributed microgrid?
集中式電網能共享多種發電與備援資源；分散式系統可在特定負載與場址提高自主供電能力。判斷點不是口號式的「效率」或「韌性」，而是同一負載曲線下的建置成本、停電持續時間、燃料與維修可達性，以及併網規則。對機器人 FYP，若只做室內固定機械臂，微電網分析可能超出必要範圍；若做偏遠巡檢平台，失電後果會改變設計優先次序。

### 2. 電池、燃料電池或混合供能？ / Battery, fuel cell or hybrid?
電池適合可反覆充電、能提供高瞬時功率的工作循環；燃料電池可在燃料補給條件成立時長時間輸出，但需要燃料供應、氣體處理與安全設計。混合系統可讓電池承受峰值、另一能源延長續航，代價是多一套轉換器、控制、熱管理與故障模式。依 NETL 手冊，燃料電池雖為直接電化學轉換，實際系統效率仍低於理想效率，並須計入燃料利用與系統部件。[6]

### 3. 是否把能源工程納入固定式機械手臂課程？ / How much energy engineering belongs in a fixed-arm curriculum?
最小實用範圍是功率預算、驅動器效率、電源額定值與熱限制；這些直接影響固定式機械臂。電網調度、燃料供應鏈或完整生命週期分析，只有在研究問題涉及能源來源、移動性或環境主張時才有足夠價值。分歧核心是課程時間有限時，應優先教通用設計檢核，還是完整能源系統視角。

## 十題檢核理解 / Ten questions

1. 一台機器人平均用電 120 W，預定運行 6 h，理想需要多少 Wh？加入 25% 能量餘量後是多少？
2. 48 V、20 Ah 電池的名義能量是多少？為何不能據此承諾 8 h 續航？
3. 0.95、0.90、0.85 三級轉換效率的總效率是多少？若輸入 500 W，末端可用功率約多少？
4. 電池「能量容量」與「最大放電功率」各用什麼單位？為何兩者都需核對？
5. 若馬達回生 80 Wh，而電池、逆變器與控制策略合計只可回收其中 70%，實際回到電池多少 Wh？
6. NLR 2025 ATB 的 85% 往返效率代表什麼？為何不應直接當作任意小型電池組效率？[5]
7. 何種負載曲線與補給條件會使燃料電池加電池混合系統比單一電池更值得研究？
8. 電池管理系統至少應量測哪些量，才能檢查過流、過溫與荷電狀態？
9. 對倉庫 AMR 比較兩種供能方案時，應用什麼共同功能單位？
10. 你的 FYP 是固定式混合機械臂還是移動平台？列出三個直接相關的能源設計變數，以及一項目前可排除的能源議題，並說明理由。

## 五個深入探討 / Five deep dives

### A. 從負載曲線推電池容量 / Size a battery from a duty cycle
**English.** Size from energy over time, then check power separately. For a 6 h mission averaging 120 W, demand is \(720\,Wh\). With a 25% design reserve, target usable energy is \(720\times1.25=900\,Wh\). If only 80% of nameplate energy is allowed for the operating window and the conversion path is 90% efficient, required nameplate energy is \(900/(0.80\times0.90)=1250\,Wh\). This is an illustrative calculation, not a cell selection; peak current, voltage sag, temperature, aging and protection limits still need component data.

**中文。** 電池先按任務能量估算，再獨立檢查峰值功率。6 小時、平均 120 W 的任務需要 \(720\,Wh\)。加入 25% 設計餘量後，可用能量目標為 900 Wh。若只使用標稱能量的 80%，且轉換鏈效率為 90%，標稱容量需求約為 \(1250\,Wh\)。這只是估算例，不是電芯選型；仍要核對峰值電流、電壓下降、溫度、老化及保護限制。

### B. 分清 W、Wh 與續航 / Distinguish W, Wh and runtime
**English.** Watt (W) is a rate of energy transfer; watt-hour (Wh) is energy. At a constant 120 W, a 960 Wh nominal battery gives 8 h only under ideal assumptions. An efficiency factor \(\eta=0.90\) and usable fraction \(f=0.80\) yield \(t=960\times0.80\times0.90/120=5.76\,h\). The factors must be measured or justified for the actual system.

**中文。** 瓦特（W）是能量傳輸速率；瓦時（Wh）是能量。960 Wh 電池帶 120 W 負載，只有在理想情況才是 8 小時。若效率 \(\eta=0.90\)、可用比例 \(f=0.80\)，則 \(t=960\times0.80\times0.90/120=5.76\,h\)。這兩個比例須依實際系統量測或有依據地選取。

### C. 效率鏈與熱負荷 / Efficiency chain and heat
**English.** If a 500 W electrical input passes through stages of 95%, 90% and 85% efficiency, mechanical output is \(500(0.95)(0.90)(0.85)=363.4\,W\). The difference, 136.6 W, becomes losses across components and must be located before assigning cooling requirements. A system-level efficiency does not identify which device gets hot.

**中文。** 500 W 輸入依序通過效率為 95%、90%、85% 的級段，機械輸出為約 363.4 W。其餘 136.6 W 成為各元件損耗，必須找出損耗位置才能設計散熱。系統總效率本身不會指出哪個元件最熱。

### D. 回生制動的能量收支 / Regenerative-braking balance
**English.** A drive recovers 80 Wh mechanically. If the combined electrical conversion and battery acceptance efficiency is 70%, stored energy is \(80\times0.70=56\,Wh\). If the battery is full, too cold, or charge-limited, the actual recovery can be lower; the drive must provide a safe dissipation or braking path.

**中文。** 驅動系統機械端回收 80 Wh，若電氣轉換與電池接受效率合計為 70%，實際儲存約 56 Wh。電池接近滿電、溫度過低或充電受限時，回收量會更低；驅動器仍須有安全的耗散或制動途徑。

### E. 燃料電池的系統邊界 / Fuel-cell system boundary
**English.** NETL’s seventh-edition handbook explains that a fuel cell converts fuel chemical energy electrochemically and requires continuous reactant replenishment. It distinguishes the cell stack from balance-of-plant equipment. A robot comparison therefore needs a boundary that includes fuel storage, regulators, air supply, thermal management and power conditioning, not only the stack’s cell voltage.[6]

**中文。** NETL 第七版手冊指出，燃料電池以電化學方式轉換燃料化學能，並須持續補充反應物。手冊亦區分電池堆與輔助系統。因此，機器人方案比較須把燃料儲存、調壓、供氣、熱管理及電力調節納入邊界，不能只比較電池堆電壓。[6]

## 十項學習／專題交付物 / Ten learning and project outputs

1. **負載清單 / Load inventory：** 列出各電氣負載的標稱電壓、連續功率、峰值功率與任務占空比，並標記資料來源。
2. **任務能量預算 / Mission energy budget：** 以 Wh 計算各階段能耗，說明轉換效率與備用比例。
3. **電池額定值檢查 / Battery rating check：** 同時核對 Wh、連續／峰值 W、電壓範圍與允許電流。
4. **轉換鏈圖 / Conversion-chain diagram：** 標出電池、保護、DC/DC、逆變器、馬達及機械負載，標記量測點。
5. **損耗與溫升試驗 / Loss and temperature test：** 在一個明確工作循環下記錄電壓、電流、輸入／輸出功率及關鍵元件溫度。
6. **回生制動檢核 / Regeneration check：** 寫明能量回流路徑、母線上限、電池接受條件及失效時的制動方式。
7. **儲能假設表 / Storage assumptions：** 記錄可用容量比例、往返效率、溫度範圍與老化假設；不可把公用級基準直接替代產品資料。[5]
8. **安全檢核表 / Safety checklist：** 依實際化學體系及製造商資料檢查過流、過壓、欠壓、短路、溫度與隔離要求。
9. **替代方案比較 / Alternative comparison：** 對電池、燃料電池或外部供電採同一功能單位，清楚列出系統邊界與補給條件。
10. **FYP 決策紀錄 / FYP decision note：** 用一頁說明哪些能源課題直接影響研究問題、採用哪些可追溯數據、哪些課題暫不納入及理由。

## 五張系統圖 / Five system diagrams

### 1. 任務能量預算 / Mission energy budget
```mermaid
flowchart LR
    A[任務剖面 / Mission profile] --> B[負載功率與時間 / Load power and time]
    B --> C[積分能量 / Integrate energy]
    C --> D[效率與可用容量 / Efficiency and usable fraction]
    D --> E[加入設計餘量 / Add reserve]
    E --> F[標稱容量需求 / Nameplate energy target]
    F --> G{峰值功率合格? / Peak power passes?}
    G -- 否 / No --> H[重新選電池或並聯配置 / Resize pack]
    G -- 是 / Yes --> I[核對電壓與保護 / Verify voltage and protection]
```

### 2. 機器人供電轉換鏈 / Robot power-conversion chain
```mermaid
flowchart LR
    BAT[電池 / Battery] --> PROT[保護與接觸器 / Protection and contactor]
    PROT --> BUS[直流母線 / DC bus]
    BUS --> DC[DC-DC 轉換器 / DC-DC converter]
    BUS --> INV[逆變器 / Inverter]
    INV --> MOT[馬達 / Motor]
    MOT --> LOAD[機械負載 / Mechanical load]
    LOAD -. 回生能量 / Regeneration .-> INV
    INV -. 回流受限 / Return path limits .-> BUS
    BUS --> MEAS[電壓與電流量測 / Voltage and current sensing]
```

### 3. 電池與燃料電池混合供能 / Battery–fuel-cell hybrid supply
```mermaid
flowchart LR
    H2[燃料儲存 / Fuel storage] --> FC[燃料電池堆 / Fuel-cell stack]
    FC --> FCDC[堆側 DC/DC / Stack DC/DC]
    FCDC --> BUS[直流母線 / DC bus]
    PACK[電池組 / Battery pack] --> BDC[雙向 DC/DC / Bidirectional DC/DC]
    BDC <--> BUS
    BUS --> PEAK[峰值負載 / Peak load]
    FC -->|穩態供能 / Sustained supply| BUS
    CTRL[能量管理控制 / Energy management] --> FCDC
    CTRL --> BDC
```

### 4. 儲能往返效率邊界 / Storage round-trip boundary
```mermaid
flowchart LR
    GRID[充電輸入 / Charge input] --> CHG[充電器與變換器 / Charger and conversion]
    CHG --> CELL[電池儲能 / Stored in battery]
    CELL --> DIS[放電與變換器 / Discharge and conversion]
    DIS --> OUT[有用輸出 / Useful output]
    CHG -. 充電損耗 / Charge losses .-> LOSS[熱與輔助耗能 / Heat and auxiliaries]
    DIS -. 放電損耗 / Discharge losses .-> LOSS
    OUT --> RTE[往返效率 = 輸出能量 ÷ 輸入能量 / RTE = output ÷ input]
```

### 5. FYP 能源決策流程 / FYP energy decision flow
```mermaid
flowchart TD
    Q[研究問題需要能源分析嗎? / Does the question need energy analysis?] -->|否 / No| SCOPE[記錄排除理由 / Record scope exclusion]
    Q -->|是 / Yes| MOB[系統是否移動或離網? / Mobile or off-grid?]
    MOB -->|否 / No| FIX[核對電源、驅動器與熱限制 / Check supply, drive and thermal limits]
    MOB -->|是 / Yes| DUTY[建立任務與負載曲線 / Build duty and load profile]
    DUTY --> STORE[比較容量、功率與補能方式 / Compare energy, power and replenishment]
    FIX --> TEST[量測並更新假設 / Measure and update assumptions]
    STORE --> TEST
    TEST --> SAFE[核對保護與故障模式 / Verify protection and failure modes]
    SAFE --> DEC[形成可追溯設計決策 / Document traceable design decision]
```

## 可執行小型容量計算 / Runnable sizing example

以下 Python 例子依 6 小時任務、平均 120 W、25% 餘量、80% 可用容量比例與 90% 轉換效率計算標稱容量。它輸出標稱 Wh，不代替峰值功率、電池安全或產品資料表核對。

```python
mission_hours = 6.0
average_load_w = 120.0
reserve_fraction = 0.25
usable_fraction = 0.80
conversion_efficiency = 0.90

mission_energy_wh = mission_hours * average_load_w
usable_target_wh = mission_energy_wh * (1.0 + reserve_fraction)
nameplate_wh = usable_target_wh / (usable_fraction * conversion_efficiency)

print(f"Mission energy: {mission_energy_wh:.1f} Wh")
print(f"Usable target with reserve: {usable_target_wh:.1f} Wh")
print(f"Required nameplate energy: {nameplate_wh:.1f} Wh")
```

預期輸出 / Expected output：`720.0 Wh`、`900.0 Wh`、`1250.0 Wh`。

## 與 24 週專題的連結 / Link to the 24-week project

此索引屬 Phase 4 integration/FYP 的補充路徑，不新增或改動原有週次安排。若現有專題仍是固定底座混合機械臂，優先完成負載表、供電鏈及熱測試；只有在加入移動底盤、長時間離網運作、回生制動或能源來源比較時，才擴展到續航與儲能設計。所有容量估算都要回到實際工作循環與元件規格。

This page supplements Phase 4 integration/FYP and does not assign new bootcamp weeks. For a fixed-base hybrid arm, prioritize the load inventory, power path and thermal test. Extend into endurance and storage sizing when the project adds a mobile base, long off-grid operation, regenerative braking or an energy-source comparison.

## 完成狀態 / Status

- [ ] 以專題問題選定相關路徑 / Select a path from the project question.
- [ ] 建立負載與任務能量預算 / Build the load inventory and mission budget.
- [ ] 核對電池或供電裝置的功率與安全限制 / Check power and safety limits.
- [ ] 完成至少一項量測並更新效率假設 / Measure at least one operating case and update assumptions.
- [ ] 將分析結果納入 FYP 設計紀錄 / Record decisions in the FYP design log.

## References

[1]: https://www.ee.cuhk.edu.hk/en-gb/undergraduate_programme.asp "CUHK Electronic Engineering Undergraduate Programme and Course Descriptions"
[3]: https://www.ee.cuhk.edu.hk/en-gb/curriculum/msc-programme/course-list/eleg5753-solar-cells-and-beyond-for-low-carbon-energy.asp "CUHK ELEG5753 Solar Cells and Beyond for Low-carbon Energy"
[4]: https://www.ee.cuhk.edu.hk/images/content/curriculum/undergraduate_programme/course_list/ELEGN_ENG_25.pdf "CUHK Electronic Engineering Course List for 2025-26 Admission Cohort"
[5]: https://atb.nlr.gov/electricity/2025/utility-scale_battery_storage "National Laboratory of the Rockies 2025 Annual Technology Baseline: Utility-Scale Battery Storage"
[6]: https://www.netl.doe.gov/sites/default/files/netl-file/FCHandbook7.pdf "U.S. Department of Energy NETL Fuel Cell Handbook, Seventh Edition"
