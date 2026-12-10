# MAEG2602 Engineering Practicum

**Phase 2 · Mechatronics and control · Priority: ★★**  
**課程定位 / Course role:** CUHK Mechanical and Automation Engineering lists MAEG2602 Engineering Practicum as a 1-unit major-required course. The department describes it as activities that develop employability by connecting workshops or seminars with knowledge and skills, including eligible industrial and professional workshops or seminars. This guide is a self-study companion, not an official syllabus or a claim about assessment rules. [1] [2]

**本指南成果 / By the end of this guide:** keep a traceable practice log, assess a work hazard before acting, convert observation into a technical explanation, communicate a concise handover, and transfer one practicum lesson to the bootcamp hybrid arm / soft-gripper project.

## 1. Five mental models (5MM) / 五個心智模型

### 1.1 Work is a constrained engineering problem / 工作是受限制的工程問題

An engineering task is not complete merely because the mechanism moves. Define the intended function, measurable acceptance condition, constraints, and evidence. ABET's 2025–26 engineering criteria describe design as an iterative process that meets needs and specifications under constraints, including safety, cost, schedule, maintainability, and interoperability. [3]

工程任務不能只以「機構會動」作完成標準。先說明功能、可量度的驗收條件、限制與證據。ABET 2025–26 工程準則把設計描述為在安全、成本、工期、可維護性及互通性等限制下，反覆形成符合需要與規格的方案。[3]

A practical task statement can be written as:

`Requirement: the arm must place a 0.20 kg test part within ±5 mm of the marked target in 10 consecutive trials, with the guarded workspace closed.`

If the placement error is `e_i = x_i - x_target`, report both bias and spread rather than one lucky result:

`mean(e) = (1/n) Σ e_i`, `s = sqrt[Σ(e_i - mean(e))²/(n - 1)]`.

For example, errors `2, 4, 3, 1, 5 mm` give mean error `3.0 mm` and sample standard deviation `sqrt(2.5) = 1.58 mm`. These are illustrative measurements, not a CUHK grading requirement.

可將任務寫成：「機械臂在防護區關閉時，連續十次把 0.20 kg 試件放到標記目標的 ±5 mm 範圍內。」若位置誤差 `e_i = x_i - x_target`，應同時報告偏差與離散程度。五次誤差 `2、4、3、1、5 mm` 的平均值是 `3.0 mm`，樣本標準差是 `1.58 mm`。這是示範數據，不是課程評分規定。

### 1.2 Observation needs a record / 觀察必須留下紀錄

Kolb's experiential learning model cycles through concrete experience, reflective observation, abstract conceptualisation, and active experimentation (Kolb, 1984). A log makes the transition inspectable: record what happened before explaining why it happened, then test the explanation in a later task. [4]

Kolb 的經驗學習模型包含具體經驗、反思觀察、抽象概念化及主動試驗（Kolb，1984）。工作紀錄讓學習過程可檢視：先記下事件，再解釋原因，最後在後續任務測試解釋。[4]

Use four fields for each observation: **event** (time, task, machine state), **evidence** (measurement, drawing, or permitted photo), **interpretation** (what mechanism may explain it), and **next test** (what would distinguish competing explanations). Separate direct evidence from inference. Do not record confidential client data or take photographs without permission.

每項觀察記下四欄：**事件**（時間、工作、設備狀態）、**證據**（量測、圖紙或獲准照片）、**解釋**（可能的作用機制）及**下一個測試**（如何分辨不同解釋）。要把直接證據和推論分開；未獲許可時不可拍攝或記錄機密資料。

### 1.3 Safe work starts with risk control / 安全工作由風險控制開始

Treat safety as part of the task specification, not a final checklist. ILO-OSH 2001 frames occupational safety and health as a management process involving policy, organisation, planning and implementation, evaluation, and action for improvement. [5] Stop and ask the responsible supervisor when the hazard, isolation state, or permitted procedure is unclear.

安全是任務規格的一部分，不是最後才勾選的清單。ILO-OSH 2001 將職業安全衛生視為管理流程，涵蓋政策、組織、規劃與執行、評估及改善行動。[5] 若危害、隔離狀態或獲准程序不清楚，先停止並詢問負責主管。

For a simple qualitative screen, rank likelihood `L` and consequence `C` from 1 to 5 and calculate `R = L × C`. A moving pinch point scored `L=3, C=4` yields `R=12`; this ranking helps prioritise discussion but is not a substitute for the site's approved risk-assessment method or legal duties. Prefer eliminating the hazard or engineering controls over relying only on warnings or personal protective equipment.

簡化的定性篩查可把可能性 `L` 和後果 `C` 各評為 1 至 5，再算 `R = L × C`。活動夾點若 `L=3、C=4`，則 `R=12`。此分數只用來排序討論，不能取代工作場所核准的風險評估方法或法定責任。應優先消除危害或採用工程控制，不要只依賴警告標示或個人防護裝備。

### 1.4 Handover is a technical interface / 交接是技術介面

A handover transfers state, not just files. Name the equipment and revision, current configuration, completed checks, unresolved fault, safe starting state, and next action. Schön's account of reflective practice emphasises thinking during action and reflecting after action; a good handover supports both the next operator's decision and later learning (Schön, 1983).

交接傳遞的是工作狀態，不只是檔案。交接須說明設備與版本、目前設定、已完成檢查、未解故障、安全初始狀態及下一步。Schön 對反思實踐的論述區分行動中的反思與行動後反思；清晰交接能支援接手者的判斷，也留下後續學習線索（Schön，1983）。

A useful handover has a reproducible claim: “At 14:20, controller firmware 1.4, speed limit 20%, guard closed: the gripper missed the 30 mm test coupon in 2/10 cycles. No collision occurred. Do not increase speed; inspect finger alignment with power isolated.” It states conditions, result, and safe next step without blaming an individual.

有效交接應包含可重現的說法：「14:20，控制器韌體 1.4、速度上限 20%、防護門關閉：夾爪在十個循環中兩次未夾到 30 mm 試片，沒有碰撞。不要提高速度；隔離電源後檢查指爪對齊。」這種寫法交代條件、結果與安全下一步，不把問題歸咎於個人。

### 1.5 Learning is participation plus technical judgement / 學習來自參與與工程判斷

Lave and Wenger (1991) describe learning as situated participation in a community of practice. In a practicum, progress from observation to bounded contribution: ask what authorises a task, demonstrate the safe procedure, perform only within permission, and request feedback on evidence. Participation does not mean acting beyond competence.

Lave 與 Wenger（1991）把學習描述為在實踐社群中的情境式參與。實習可由觀察逐步進至有界限的貢獻：先確認任務授權，示範安全程序，只做獲准範圍內的工作，再就證據請求回饋。參與並不代表超越自身能力行事。

ABET identifies communication, ethical and professional responsibility, teamwork, experimentation, and continuing learning among engineering student outcomes. These outcomes can be turned into observable behaviours: a readable log, a respectful escalation, a controlled test, and a documented response to feedback. [3]

ABET 將溝通、倫理與專業責任、團隊合作、實驗及持續學習列為工程學生成果。可把這些成果化為可觀察行為：易讀的紀錄、適時且尊重的升級通報、受控測試，以及對回饋的書面回應。[3]

## 2. Three genuine trade-offs (3DG) / 三項真實取捨

These are design choices for a practicum, not claims that named experts hold opposing positions. Choose based on the learning objective, risk, time, and evidence available.

以下是實習設計中的實際取捨，並非聲稱特定學者彼此對立。應按學習目標、風險、時間及可用證據作選擇。

### 2.1 Structured instruction vs. authentic exposure / 結構化指導與真實工作情境

**Structured route:** demonstrations, checklists, and staged permissions reduce uncertainty and help novices learn safe routines. **Authentic route:** observing live work exposes interruptions, trade-offs, and coordination that a classroom exercise may omit. A sound sequence is to explain and demonstrate first, then allow supervised practice inside a defined boundary. Kolb's cycle supports linking the experience with reflection and a next experiment; ILO-OSH supports planned, evaluated controls. [4] [5]

**結構化路線：**示範、檢查表和分級授權能降低不確定性，幫助初學者建立安全習慣。**真實情境路線：**觀察實際工作能看到課堂可能沒有的中斷、取捨與協作。較好的安排是先解說和示範，再在明確範圍內監督實作。Kolb 模型把經驗連到反思與下一次試驗；ILO-OSH 則要求規劃和評估控制措施。[4] [5]

### 2.2 Breadth vs. depth / 廣度與深度

**Breadth** helps a learner map roles, interfaces, and career interests. **Depth** allows repeated measurement, troubleshooting, and feedback on one technical process. A one-unit practicum is better documented as a small number of evidence-rich observations than as a long list of sites visited. Select one process for a deeper analysis, then record other exposures as context rather than claiming mastery.

**廣度**有助了解職務、介面與職涯方向。**深度**則容許重複量測、排故及針對單一技術流程接受回饋。對一學分實習而言，記錄少量而證據充分的觀察，通常勝過列出一長串參訪地點。挑一個流程深入分析，其他經驗作為背景，不要宣稱已精通。

### 2.3 Immediate throughput vs. deliberate learning / 即時產出與刻意學習

**Throughput first:** an operating team may need work completed with minimal interruption. **Learning first:** pausing to ask, measure, and reflect can prevent repeat errors and build transferable understanding. Agree a short question window with the supervisor, never interrupt a safety-critical operation, and capture questions for a later debrief. Assess the compromise by whether the work remains safe and whether the learner can explain the decision with evidence.

**先求產出：**運作中的團隊可能需要減少中斷、完成工作。**先求學習：**停下來提問、量測與反思，可能避免錯誤重演並建立可轉移理解。與主管約定簡短提問時段，不要打斷安全關鍵作業，並把問題留待稍後檢討。判斷取捨時，確認工作安全且學習者能以證據解釋決策。

## 3. Ten questions for deep understanding (10Q) / 十個深度問題

Answer with an observation, a technical explanation, and evidence. A strong response distinguishes what was seen from what was inferred.

回答時提出觀察、技術解釋與證據。好的答案會分清親眼所見與推論。

1. What output did the task need to produce, and how was acceptance measured? / 任務要產生甚麼結果？如何量度合格？
2. Which boundary condition or constraint changed the design or work sequence? / 哪項邊界條件或限制改變了設計或工作次序？
3. What hazard could cause the most severe harm, and what control reduced the risk at its source? / 哪項危害可能造成最嚴重傷害？哪項控制從源頭降低風險？
4. Which measurement would distinguish a sensor fault from mechanical misalignment? / 哪項量測可以分辨感測器故障與機械偏位？
5. What evidence supported the decision to stop, continue, or accept the result? / 甚麼證據支持停止、繼續或接受結果的決定？
6. How did the team preserve configuration and traceability between trials? / 團隊如何在測試間維持設定與追溯性？
7. What was the difference between a near miss, a fault, and a verified root cause in the event you observed? / 你觀察到的事件中，虛驚、故障與已驗證根因有何分別？
8. How did a handover change the next person's action or reduce uncertainty? / 交接如何改變接手者的行動或降低不確定性？
9. What feedback changed your explanation, test method, or communication? / 哪項回饋改變了你的解釋、測試方法或溝通方式？
10. Which practicum habit will you transfer to the hybrid arm / soft-gripper project, and what measurable test will show it helped? / 你會把哪項實習習慣帶到混合式機械臂／軟夾爪專案？用甚麼可量度測試證明它有用？

## 4. Five deep dives (5DD) / 五個深入主題

### 4.1 From task request to testable acceptance / 從工作要求到可測驗收

**English.** Rewrite a vague request such as “improve the gripper” as a function plus a measurable test. Define part geometry and mass, approach pose, cycle count, acceptable miss rate, and safety state. A test with ten cycles and zero misses estimates observed success as 100%, but it does not prove a zero failure probability. Record the sample size and test conditions. If the process is high consequence, seek the site's validation plan rather than inventing a threshold.

**中文。**把「改善夾爪」等含糊要求改寫為功能與可量度測試。定義工件形狀與質量、接近姿態、循環次數、容許漏抓率及安全狀態。十次測試零次失敗，只代表觀察成功率為 100%，不證明失敗機率為零。紀錄樣本數和測試條件。若失效後果嚴重，應依工作場所驗證計劃，不要自行訂定門檻。

### 4.2 Reflection that changes the next trial / 能改變下一次試驗的反思

**English.** Kolb's 1984 cycle is useful when treated as a working loop: experience, inspect evidence, form an explanation, and try a changed action. Reflection is not a diary of feelings alone. For example, if a pneumatic gripper slips only on oily coupons, compare surface condition while keeping pressure, jaw geometry, and approach speed fixed. Change one factor at a time when feasible; state confounders when it is not.

**中文。**Kolb 於 1984 年提出的循環，適合用作工作流程：經歷事件、檢視證據、建立解釋，再嘗試改變行動。反思不只是寫感受日記。例如氣動夾爪只在沾油試片上滑脫，可固定壓力、指爪形狀與接近速度，單獨比較表面狀態。可行時一次只改一個因素；否則要指出混雜因素。

### 4.3 Hazard control and the stop-work decision / 危害控制與停工決策

**English.** Describe the hazard chain: energy source, exposure path, person or asset exposed, possible harm, and control. For a robot cell, hazardous energy may include electrical supply, stored pneumatic pressure, gravity-loaded axes, and unexpected restart. Never infer that “off” means isolated. Follow the site's lockout or isolation procedure and the authorised person's instruction. A risk score can help prioritise, but it cannot make an unsafe action acceptable. [5]

**中文。**描述危害鏈：能量來源、暴露途徑、可能受影響的人或設備、傷害後果及控制措施。機械人工作單元的危險能量可能包括電源、儲存的氣壓、受重力負載的軸，以及意外重新啟動。不可把「關機」當成已隔離；遵守工作場所的上鎖／隔離程序和授權人員指示。風險分數可協助排序，但不能令不安全行動變得可接受。[5]

### 4.4 Communication as uncertainty reduction / 溝通用來降低不確定性

**English.** A concise technical message states context, observation, impact, action already taken, and the decision needed. Replace “the robot is broken” with “with recipe R3 and payload 0.20 kg, joint 4 exceeded the 2.0° position tolerance in 3/8 cycles; the guard remained closed; I stopped the sequence; may I run the approved zero-position check?” This format helps the recipient decide without guessing.

**中文。**精簡技術訊息應說明背景、觀察、影響、已採取行動及需要的決定。不要只說「機械人壞了」，可說：「使用配方 R3、負載 0.20 kg 時，J4 在八個循環中三次超過 2.0° 位置公差；防護門全程關閉；我已停止程序；可否執行核准的回零檢查？」這能讓收件人作決定，而不必猜測。

### 4.5 Feedback, competence, and scope / 回饋、能力與工作範圍

**English.** Schön (1983) describes reflective practice as professional thinking within and after action. Ask for feedback on a specific artefact: “Does this log provide enough evidence to reproduce the fault?” Then record the advice and what changed. Competence is task-specific and permission-dependent; a practicum learner should not bypass guarding, change machine parameters, sign off work, or handle restricted information without authorisation.

**中文。**Schön（1983）把反思實踐描述為專業人員在行動中及行動後思考。可針對具體成果請求回饋：「這份紀錄是否足以重現故障？」之後記下建議及改動。能力取決於任務和授權；實習生不可未獲許可便繞過防護、修改機器參數、簽核工作或處理受限制資料。

## 5. Ten worked solutions (10SL) / 十個示範解題

The numbers below are teaching examples. Replace them with authorised observations and the site's definitions. Code uses Python 3 and only the standard library.

以下數字只作教學示例。實際紀錄應使用獲准觀察及工作場所的定義。程式使用 Python 3 標準函式庫。

### 5.1 Summarise placement error / 計算位置誤差

Given five measured errors in millimetres, calculate mean and sample standard deviation. `s = sqrt(Σ(e_i - mean)²/(n-1))`.

已知五次位置誤差（毫米），計算平均值及樣本標準差。

```python
from math import sqrt
errors_mm = [2, 4, 3, 1, 5]
mean = sum(errors_mm) / len(errors_mm)
s = sqrt(sum((x - mean) ** 2 for x in errors_mm) / (len(errors_mm) - 1))
print(f"mean={mean:.2f} mm, sample_sd={s:.2f} mm")
```

Expected output: `mean=3.00 mm, sample_sd=1.58 mm`. Mean alone hides repeatability; report both values with units and sample size.

預期輸出為 `mean=3.00 mm, sample_sd=1.58 mm`。平均值本身看不到重複性；須連同單位和樣本數報告兩項數值。

### 5.2 Convert cycle time / 換算循環時間

A station completes 18 cycles in 7.5 minutes. Mean cycle time is `450 s / 18 = 25 s/cycle`.

工作站在 7.5 分鐘內完成 18 個循環，平均循環時間為 `450 s / 18 = 25 s/cycle`。

```python
elapsed_min, cycles = 7.5, 18
seconds_per_cycle = elapsed_min * 60 / cycles
print(f"{seconds_per_cycle:.1f} s/cycle")
```

Expected output: `25.0 s/cycle`. This average is not a capacity guarantee; downtime, variation, and quality losses are excluded.

預期輸出：`25.0 s/cycle`。此平均值不保證產能，因為未計停機、波動與品質損失。

### 5.3 Calculate observed yield / 計算觀察良率

If 47 of 50 inspected parts pass, observed yield is `47/50 × 100% = 94%`.

若抽查 50 件中 47 件合格，觀察良率為 `47/50 × 100% = 94%`。

```python
passed, inspected = 47, 50
yield_pct = 100 * passed / inspected
print(f"observed yield={yield_pct:.1f}%")
```

Expected output: `observed yield=94.0%`. State the inspection rule and sample; do not label a small sample as the long-run process capability.

預期輸出：`observed yield=94.0%`。須交代檢驗規則和樣本；不可把小樣本結果說成長期製程能力。

### 5.4 Prioritise a hazard for review / 排序危害以供檢討

Use a teaching screen `R=L×C`. A pinch hazard with `L=3` and `C=4` scores 12 on a 1–25 scale.

用教學篩查 `R=L×C`。夾點危害若 `L=3、C=4`，在 1 至 25 分尺度上得 12 分。

```python
likelihood, consequence = 3, 4
risk_score = likelihood * consequence
print(f"screening score={risk_score}/25")
```

Expected output: `screening score=12/25`. The score is not an authorisation to proceed and does not replace the site's risk process. [5]

預期輸出：`screening score=12/25`。分數不是准許開工的依據，也不可取代工作場所風險流程。[5]

### 5.5 Estimate a gear ratio / 計算齒輪比

A 12-tooth pinion drives a 36-tooth gear. Ideal speed ratio magnitude is `12/36 = 1/3`; if input speed is 900 rpm, output speed magnitude is 300 rpm. Direction reverses for an external gear pair.

12 齒小齒輪帶動 36 齒大齒輪，理想轉速比為 `12/36 = 1/3`。輸入轉速 900 rpm 時，輸出轉速大小為 300 rpm；外齒輪嚙合時旋轉方向相反。

```python
z_in, z_out, rpm_in = 12, 36, 900
rpm_out = rpm_in * z_in / z_out
print(f"output speed magnitude={rpm_out:.0f} rpm; external mesh reverses direction")
```

Expected output: `output speed magnitude=300 rpm; external mesh reverses direction`. Real losses, backlash, and compliance are omitted.

預期輸出如上；計算未包括實際損耗、齒隙與彈性變形。

### 5.6 Check a first-order sensor lag / 檢查一階感測器延遲

For a first-order response, `y(t)=1-exp(-t/τ)` after a unit step. At `t=0.30 s` and `τ=0.10 s`, response is approximately 0.950, or 95.0% of final value.

單位階躍輸入下，一階響應為 `y(t)=1-exp(-t/τ)`。若 `t=0.30 s、τ=0.10 s`，響應約為最終值的 0.950，即 95.0%。

```python
from math import exp
t, tau = 0.30, 0.10
fraction = 1 - exp(-t / tau)
print(f"response={fraction:.3f} ({fraction * 100:.1f}%)")
```

Expected output: `response=0.950 (95.0%)`. The model assumes a linear first-order system and a step input.

預期輸出：`response=0.950 (95.0%)`。此模型假設線性一階系統與階躍輸入。

### 5.7 Estimate electrical power / 估算電功率

For a 24 V load drawing 0.8 A, `P=VI=19.2 W`. The calculation does not establish that a circuit is safe to touch or modify.

24 V 負載若電流為 0.8 A，則 `P=VI=19.2 W`。此計算不能證明電路可安全觸碰或改動。

```python
voltage_v, current_a = 24.0, 0.8
power_w = voltage_v * current_a
print(f"power={power_w:.1f} W")
```

Expected output: `power=19.2 W`. Follow the approved isolation and measurement procedure before making electrical measurements.

預期輸出：`power=19.2 W`。量測電氣參數前，須遵從核准的隔離和量測程序。

### 5.8 Compare observed defect rates / 比較觀察缺陷率

Trial A finds 3 defects in 60 parts; trial B finds 1 in 50. Rates are 5.0% and 2.0%. This descriptive comparison does not by itself prove the process change caused the difference.

A 批 60 件中發現 3 件缺陷；B 批 50 件中發現 1 件，比例分別為 5.0% 和 2.0%。此描述性比較本身不能證明製程改動造成差異。

```python
for name, defects, total in [("A", 3, 60), ("B", 1, 50)]:
    print(f"{name}: {100 * defects / total:.1f}%")
```

Expected output: `A: 5.0%` then `B: 2.0%`. Preserve the defect definition and sampling conditions before interpreting the difference.

預期輸出依序為 `A: 5.0%` 和 `B: 2.0%`。解讀差異前，須保留缺陷定義與抽樣條件。

### 5.9 Quantify simple availability / 計算簡化可用率

For 114 minutes of planned run time with 6 minutes of downtime, availability is `(114-6)/114 = 94.7%` under this simplified definition.

計劃運行 114 分鐘、停機 6 分鐘，按此簡化定義，可用率為 `(114-6)/114 = 94.7%`。

```python
planned_min, downtime_min = 114, 6
availability = (planned_min - downtime_min) / planned_min
print(f"availability={availability:.1%}")
```

Expected output: `availability=94.7%`. Define which stops count as downtime; organisations may use different operational definitions.

預期輸出：`availability=94.7%`。須定義哪些停頓算作停機；不同機構可能採用不同操作定義。

### 5.10 Estimate a simple project risk priority / 計算簡化專案風險優先值

A delay has probability estimate `p=0.2` and impact `I=5` lost work-hours per occurrence. Expected loss is `pI=1.0 work-hour`. This is a planning estimate, not a safety risk assessment.

某延誤的估計發生機率 `p=0.2`，每次影響 `I=5` 工時，預期損失為 `pI=1.0` 工時。這是規劃估算，不是安全風險評估。

```python
probability, impact_hours = 0.2, 5
expected_loss_hours = probability * impact_hours
print(f"expected loss={expected_loss_hours:.1f} work-hours")
```

Expected output: `expected loss=1.0 work-hours`. State the basis for the probability estimate and update it when evidence changes.

預期輸出：`expected loss=1.0 work-hours`。交代機率估算依據，並在證據改變時更新估算。

## 6. Five practicum diagrams (5MR) / 五張實習專屬圖

### 6.1 Experience-to-learning cycle / 經驗轉化學習循環

```mermaid
flowchart LR
    A[Concrete task] --> B[Record evidence]
    B --> C[Reflect on result]
    C --> D[Explain mechanism]
    D --> E[Plan a safe next test]
    E --> F[Try with permission]
    F --> A
```

### 6.2 Safe task-start decision / 安全開工判斷

```mermaid
flowchart TD
    A[Task assigned] --> B{Scope and procedure clear?}
    B -- No --> C[Pause and ask supervisor]
    C --> B
    B -- Yes --> D[Identify energy and hazards]
    D --> E{Controls and authorisation confirmed?}
    E -- No --> F[Do not proceed; escalate]
    E -- Yes --> G[Perform only permitted work]
    G --> H[Record and report abnormal state]
```

### 6.3 Handover state packet / 交接狀態資料

```mermaid
flowchart LR
    A[Equipment and revision] --> P[Handover packet]
    B[Configuration and conditions] --> P
    C[Checks and evidence] --> P
    D[Open fault or uncertainty] --> P
    E[Safe state and next action] --> P
    P --> F[Receiver confirms understanding]
```

### 6.4 Troubleshooting evidence tree / 排故證據樹

```mermaid
flowchart TD
    A[Repeatable symptom] --> B[Freeze configuration]
    B --> C[Check sensor evidence]
    B --> D[Check mechanical alignment]
    C --> E{Signal plausible?}
    D --> F{Part and fixture aligned?}
    E -- No --> G[Escalate sensor path]
    E -- Yes --> H[Check control logic under approval]
    F -- No --> I[Escalate mechanical path]
    F -- Yes --> J[Compare timing and load]
    H --> K[Retest only with permission]
    I --> K
    J --> K
```

### 6.5 Practicum evidence mapped to hybrid project / 實習證據轉用至混合式專案

```mermaid
flowchart LR
    A[Workplace observation] --> B[Engineering lesson]
    B --> C[Project requirement]
    C --> D[Hybrid arm test]
    D --> E[Log result and deviation]
    E --> F[Revise checklist or design]
    F --> D
```

## 7. Transfer to the hybrid arm / soft-gripper build / 轉用到混合式機械臂與軟夾爪

Before each hardware session, define the test objective, part and payload, configuration revision, safe state, measurement method, and stop condition. During the run, change one approved factor at a time and log all deviations. After the run, state whether the result met the criterion and what evidence supports that judgement.

每次硬件測試前，定義測試目標、工件與負載、設定版本、安全狀態、量測方法及停止條件。測試時一次只改動一項獲准因素，並記錄所有偏差。測試後說明是否符合準則，以及判斷所依據的證據。

Suggested practicum-to-project transfer: apply a revision-controlled setup checklist to the arm, test grasp success across a stated set of object shapes, log missed grasps and recovery actions, and include a concise handover describing the safest known state. Do not transfer workplace procedures mechanically; obtain project-specific risk approval.

建議的實習轉用方式：為機械臂使用有版本控制的設定檢查表；在明確列出的物件形狀上測試抓取成功率；記錄漏抓及復原方式；並寫一份說明已知安全狀態的簡短交接。不要直接照搬工作場所程序；須取得專案本身的風險核准。

## 8. Learning evidence checklist / 學習證據清單

- [ ] Keep a dated log with task, context, evidence, interpretation, and next question. / 維持附日期紀錄，包含任務、背景、證據、解釋與後續問題。
- [ ] Record one technical measurement with units, conditions, and sample count. / 記錄一項技術量測及其單位、條件和樣本數。
- [ ] Identify a hazard, the control observed, and the authority for the procedure. / 指出一項危害、觀察到的控制措施及程序授權來源。
- [ ] Write one handover another person could act on safely. / 寫一份他人可據以安全行動的交接紀錄。
- [ ] Use feedback to change one explanation, test, or communication artefact. / 使用回饋改進一項解釋、測試或溝通成果。
- [ ] Apply one lesson to the hybrid arm / soft-gripper project and record its test result. / 把一項學習用於混合式機械臂／軟夾爪專案並記錄測試結果。

## References / 參考資料

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering programme and MAEG2602 description"
[2]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2024/07/MAEG_Course-List_20240724.pdf "CUHK MAEG course list applicable to students admitted in 2024-25"
[3]: https://www.abet.org/accreditation/accreditation-criteria/criteria-for-accrediting-engineering-programs-2025-2026/ "ABET Criteria for Accrediting Engineering Programs 2025-2026"
[4]: https://www.hee.nhs.uk/sites/default/files/documents/Kolb%20learning%20cycle.pdf "Kolb learning cycle summary and 1984 book citation"
[5]: https://www.ilo.org/node/91906 "ILO Guidelines on Occupational Safety and Health Management Systems ILO-OSH 2001"

**Works cited / 延伸文獻**

- Kolb, David A. 1984. *Experiential Learning: Experience as the Source of Learning and Development*. Prentice-Hall.
- Schön, Donald A. 1983. *The Reflective Practitioner: How Professionals Think in Action*. Basic Books.
- Lave, Jean, and Etienne Wenger. 1991. *Situated Learning: Legitimate Peripheral Participation*. Cambridge University Press.
