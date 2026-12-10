# BMEG3420 Medical Robotics

**Phase 3 | Priority: ★★★ | Weekend Bootcamp course guide**

Medical robotics joins mechanism design, sensing, control, imaging, clinical workflow and device risk management. This guide treats the surgeon as the responsible operator and evaluates autonomy as a bounded, testable function. The FDA describes US robotically assisted surgical (RAS) systems as systems directly controlled by surgeons; the device does not perform surgery without direct human control.[1]

## Learning outcomes | 學習成果

By the end, learners should be able to:

1. Model a master–slave surgical manipulator and identify the patient-side, imaging and surgeon-side coordinate frames. / 建立主從式手術機械人模型，辨認病人端、影像端與醫生端座標系。
2. Compute motion scaling, Cartesian error, Jacobian-based velocity and a simple force limit. / 計算運動縮放、笛卡兒誤差、Jacobian 速度與簡單力限制。
3. Compare teleoperation, shared control and supervised autonomy using task-specific evidence. / 依任務證據比較遙操作、共享控制與監督式自主。
4. Translate a hazard into a risk control and verification test using ISO 14971 terminology. / 用 ISO 14971 詞彙把危害轉成風險控制與驗證測試。
5. Propose a staged bench-to-clinical validation plan and state its limits. / 提出由台架至臨床的分階段驗證計劃並交代限制。

## 5MM | Five mental models

### 1. A surgical robot is a complete control loop

**Model:** surgeon command → master device → mapping/control → slave instrument → patient/tissue → camera or sensor → surgeon. A failure anywhere in that loop can defeat an otherwise accurate arm. The FDA lists console, bedside cart/arms and supporting hardware/software among typical RAS components.[1]

**Motion scaling example:** for translational scale factor \(s=0.20\), master displacement \(\Delta x_m=12\,\mathrm{mm}\) gives slave displacement \(\Delta x_s=s\Delta x_m=2.4\,\mathrm{mm}\). The reduction can improve fine positioning, but it does not by itself guarantee safe contact force.

**核心模型：**手術機械人是完整控制迴路。醫生命令經主端、控制映射和從端器械作用於組織，再由影像或感測回饋。任何一環失效都可能破壞整體安全。以比例 \(s=0.20\) 為例，主端移動 12 mm，從端移動 2.4 mm。縮小位移不等於限制接觸力。

### 2. Coordinate registration is a safety function

A point must be transformed between image, patient, robot-base and tool frames. For homogeneous transforms, \({}^{A}T_C={}^{A}T_B{}^{B}T_C\). A 2 mm registration error plus 1 mm tool calibration error can produce as much as 3 mm worst-case aligned error; if independent and zero-mean, root-sum-square is \(\sqrt{2^2+1^2}=2.24\,\mathrm{mm}\). The error budget must be compared with the clinical task tolerance, not with a generic robot repeatability number.

**座標配準是安全功能：**影像、病人、機械人基座與工具座標須正確轉換。若影像配準誤差 2 mm、工具校正誤差 1 mm，最壞同向總誤差為 3 mm；若假設獨立零均值，均方根為 2.24 mm。應與手術任務容許誤差比較。

### 3. Tissue interaction is uncertain and force matters

A position command does not determine tissue force when tissue stiffness, contact geometry and motion vary. A local linear approximation is \(F=k\delta\). For \(k=0.8\,\mathrm{N/mm}\) and deformation \(\delta=1.5\,\mathrm{mm}\), estimated force is 1.2 N. This is an illustrative model, not a universal safe tissue threshold; actual limits depend on anatomy, tool and procedure. Force sensing also has bias, bandwidth and sterilization constraints.

**組織互動不確定，力不可忽略：**組織剛度、接觸幾何和移動會改變力。局部線性模型 \(F=k\delta\) 中，若 \(k=0.8\,\mathrm{N/mm}\)、變形 1.5 mm，估計力為 1.2 N。這只作教學估算，並非通用安全閾值；容許值須依組織、器械和手術而定。

### 4. Autonomy is task-bounded, not a single label

Fiorini, Goldberg, Liu and Taylor (2022) distinguish functions such as generating, selecting, executing and monitoring an option. A system can automate one function while leaving the surgeon in control of the rest. Their review describes current surgical robots principally as teleoperated and places supervised task autonomy as a research direction.[2] Define the task, permitted state range, stop condition and human takeover before assigning an autonomy label.

**自主程度須按任務界定：**Fiorini、Goldberg、Liu 與 Taylor（2022）以提出、選擇、執行和監察選項等功能分析自主性。系統可以自動化其中一項，而其餘仍由醫生控制。先說明任務、容許狀態、停止條件及接管方式，才有意義談自主等級。[2]

### 5. Safety is lifecycle evidence, not a feature claim

ISO 14971:2019 defines a lifecycle process for identifying hazards, estimating/evaluating risks, controlling them and monitoring control effectiveness; ISO says the 2019 edition was confirmed in 2025 and remains current.[3] FDA teaching material defines risk as the combination of probability of harm and severity, and distinguishes hazard, hazardous situation and harm.[4] A low-risk claim requires evidence for intended use, foreseeable misuse, normal operation and fault conditions.

**安全是全生命週期證據：**ISO 14971:2019 規定醫療器材的風險識別、估算、評價、控制及監察流程；ISO 網頁記載此版本於 2025 年確認仍有效。[3] FDA 教材把風險說明為傷害發生機率與嚴重程度的組合，並區分危害、危險情境和傷害。[4]

## 3DG | Three consequential disagreements

### 1. More autonomy versus explicit human control

**Case for bounded autonomy:** Saeidi et al. (2018, published 2019) tested confidence-based shared control on porcine fat samples. Their specific pattern-cutting experiment reported 6.4% improved cutting accuracy and operator work time reduced to 44% of manual control.[5] It supports that task-specific collaboration can help in that setup, not a general clinical outcome claim.

**Case for surgeon-led operation:** FDA states RAS devices are controlled and moved by the surgeon and do not perform surgery without direct human control.[1] Fiorini et al. note that reliable task specification, situational awareness and safe execution become harder as autonomy rises.[2]

**Resolution:** automate only a bounded subtask with measurable confidence, a clear stop state and validated takeover; compare against the human-only baseline on the same task. The evidence gap is clinical generalization, not whether a laboratory demonstration can be made.

**爭點一：**有限自主可能減少重複工作；但實驗室的組織切割結果不能直接推廣成臨床成效。採用前要界定子任務、信心閾值、停止狀態和接管測試。

### 2. Rigid precision versus compliant interaction

Rigid instruments can transmit commanded motion predictably and support constrained trajectories. Compliant or continuum tools can conform to curved anatomy and reduce geometric constraint, but may be harder to model, actuate and sense. Neither material category is automatically safer: the comparison must include reachable force, tool stiffness, failure mode, sterilization and procedure-specific geometry.

**爭點二：**剛性工具有利於可預測運動與限制軌跡；柔順工具較能適應彎曲解剖，但建模、驅動和感測較難。安全性取決於力、失效模式、消毒方式及手術幾何，而非「軟」或「硬」的標籤。

### 3. General platform versus procedure-specific design

A reusable platform can share imaging, control and service infrastructure across tasks. A procedure-specific system can optimize access, instrument geometry and workflow for one indication. The trade is breadth and lifecycle complexity versus narrower optimization and potential duplication. FDA authorization is for defined intended uses; it does not establish that a platform is suitable for every procedure.[1]

**爭點三：**通用平台可共用影像、控制與維護；專用系統可針對手術通道和器械幾何最佳化。前者增加跨任務整合負擔，後者可能重複建置。監管許可對應特定預期用途，不能推作所有手術皆適用。[1]

## 10Q | Questions from fundamentals to design review

1. Which coordinate frames are needed to map a surgeon’s hand motion to an instrument tip? / 主手動作映射至器械尖端需要哪些座標系？
2. If motion scale is 0.15 and the master moves 8 mm, what is the nominal slave displacement? / 比例為 0.15、主端移動 8 mm，從端名義位移是多少？
3. Why can accurate position control still produce unsafe tissue loading? / 為何位置控制準確仍可能造成不安全組織負荷？
4. What calibration data are needed to bound image-to-tool targeting error? / 要界定影像至工具的定位誤差，需要哪些校正資料？
5. When does a virtual fixture constrain motion, and how should the user override it? / 虛擬約束何時限制運動，使用者如何覆寫？
6. How should sensor dropout change control mode and alarm behavior? / 感測器失訊時，控制模式及警報應如何改變？
7. What evidence distinguishes teleoperation, shared control and supervised autonomy in an actual task? / 在具體任務中，甚麼證據可分辨遙操作、共享控制與監督式自主？
8. How do hazard, hazardous situation and harm differ in an instrument breakage scenario? / 器械斷裂案例中的危害、危險情境和傷害有何分別？
9. What bench, simulated-use and clinical evidence would support a new intended use? / 何種台架、模擬使用及臨床證據可支持新預期用途？
10. Which design principles transfer to a warehouse soft gripper, and which clinical controls do not? / 哪些設計原則可轉用至倉庫柔性夾爪，哪些臨床控制不可照搬？

## 5DD | Five deep dives

### DD1 — Teleoperation and motion scaling

**English.** A master–slave system maps operator motion to the patient-side instrument. In a simple isotropic mapping, \(\mathbf{x}_s=s\mathbf{x}_m\), where \(s\) is dimensionless. If the operator moves 8 mm and \(s=0.15\), the tool moves 1.2 mm. Real systems also require coordinate transforms, workspace limits, clutching and collision management. Motion scaling reduces displacement; it does not reduce applied force unless force is separately sensed or constrained.

**中文。**主從系統把操作者動作映射至病人端器械。簡化等向模型為 \(\mathbf{x}_s=s\mathbf{x}_m\)，其中比例 \(s\) 無單位。主端移動 8 mm、\(s=0.15\)，工具移動 1.2 mm。實際系統還需座標轉換、工作空間限制、離合控制和碰撞管理。縮放位移不會自動降低作用力。

### DD2 — Registration and error propagation

**English.** Image guidance is useful only when the image, patient and robot frames are registered. For a small-angle rotation error \(\theta\), a point at distance \(r\) incurs lateral error approximately \(e_\theta=r\theta\) with \(\theta\) in radians. At \(r=100\,\mathrm{mm}\), \(\theta=1^\circ=0.01745\,\mathrm{rad}\), the lateral error is about 1.75 mm. Calibration and registration error therefore consume a task’s targeting tolerance before the robot moves.

**中文。**影像導引必須先把影像、病人和機械人座標配準。小角度旋轉誤差 \(\theta\) 下，距離 \(r\) 處的橫向誤差約為 \(e_\theta=r\theta\)，角度以弧度計。若 \(r=100\,\mathrm{mm}\)、\(\theta=1^\circ=0.01745\,\mathrm{rad}\)，誤差約 1.75 mm。因此機械人尚未移動，配準與校正已消耗定位公差。

### DD3 — Force, impedance and safe contact

**English.** A basic Cartesian impedance controller can be written \(\mathbf{F}=K(\mathbf{x}_d-\mathbf{x})+D(\dot{\mathbf{x}}_d-\dot{\mathbf{x}})\). Here \(K\) has units N/m and \(D\) has units N·s/m. Setting gains is not enough: sensor latency, saturation, tissue motion and tool compliance affect the resulting contact. A verification plan should test expected and fault conditions with a surrogate, then justify tissue-specific limits from appropriate evidence.

**中文。**基本笛卡兒阻抗控制可寫成 \(\mathbf{F}=K(\mathbf{x}_d-\mathbf{x})+D(\dot{\mathbf{x}}_d-\dot{\mathbf{x}})\)。\(K\) 單位為 N/m，\(D\) 為 N·s/m。只設定增益不足以保證安全；感測延遲、飽和、組織移動和器械柔順性都會影響接觸。驗證須涵蓋預期及故障狀態，並用適當證據支持特定組織的力限制。

### DD4 — Shared control and confidence

**English.** A common allocation model is \(u(t)=\alpha(t)u_h(t)+[1-\alpha(t)]u_r(t)\), with \(0\leq\alpha\leq1\). Saeidi et al. used confidence-based allocation for a 2-D electrocautery pattern-cutting task under partial visual occlusion.[5] Their reported 6.4% accuracy improvement and 44% work-time result apply to those experiments on porcine fat samples. Confidence estimation must be calibrated to failure probability; a high score alone is not a safety argument.

**中文。**常見控制分配式為 \(u(t)=\alpha(t)u_h(t)+[1-\alpha(t)]u_r(t)\)，且 \(0\leq\alpha\leq1\)。Saeidi 等人把信心式控制分配用於部分視覺遮擋下的二維電燒切割任務。[5] 其準確度提升 6.4%、操作時間降至 44% 的數據只適用於豬脂肪樣本實驗。信心值須校準至失敗機率；高分本身不是安全證據。

### DD5 — Risk management and intended use

**English.** A hazard is a potential source of harm; a hazardous situation is the circumstance in which a person is exposed; harm is injury or damage. For example, unintended arm motion is a hazard, an instrument contacting tissue outside the planned region is a hazardous situation, and tissue laceration is harm. ISO 14971:2019 requires a lifecycle risk-management process but does not prescribe one universal acceptable-risk number.[3][4] The manufacturer defines objective acceptability criteria for the device and intended use.

**中文。**危害是潛在傷害來源；危險情境是人員暴露於危害的狀況；傷害是身體損害。例如，機械臂非預期移動是危害，器械在計劃區域外接觸組織是危險情境，組織撕裂是傷害。ISO 14971:2019 規定生命週期風險管理流程，但沒有給所有器材通用的可接受風險數字。[3][4] 製造商須按器材和預期用途建立客觀準則。

## 10SL | Worked solutions and executable Python

Each example has a compact calculation or design answer. The final block is executable with Python 3 and checks several numeric results without third-party packages.

### SL1 — Motion scaling

Given \(s=0.15\), \(\Delta x_m=8\,\mathrm{mm}\): \(\Delta x_s=1.2\,\mathrm{mm}\). The inverse mapping would amplify master motion by \(1/s\); it must not be applied outside the designed control direction.

### SL2 — Angular registration error

At \(r=100\,\mathrm{mm}\), a 1° rotation error gives \(e\approx100(\pi/180)=1.745\,\mathrm{mm}\). Use radians in the small-angle equation.

### SL3 — Error budget

For independent standard uncertainties \(\sigma_r=2\,\mathrm{mm}\), \(\sigma_c=1\,\mathrm{mm}\), \(\sigma_t=0.5\,\mathrm{mm}\), combined uncertainty is \(\sigma=\sqrt{2^2+1^2+0.5^2}=2.291\,\mathrm{mm}\). This RSS model is not a worst-case bound.

### SL4 — Tissue spring estimate

For \(k=0.8\,\mathrm{N/mm}\), \(\delta=1.5\,\mathrm{mm}\), \(F=k\delta=1.2\,\mathrm{N}\). Treat it as a local approximation, not a clinical limit.

### SL5 — Jacobian velocity

For planar two-link arm, \(x=l_1\cos q_1+l_2\cos(q_1+q_2)\), \(y=l_1\sin q_1+l_2\sin(q_1+q_2)\). At \(l_1=l_2=0.1\,\mathrm m\), \(q_1=0\), \(q_2=90^\circ\), \(\dot q_1=0.1\), \(\dot q_2=0.2\,\mathrm{rad/s}\), \(\dot x=-0.03\,\mathrm{m/s}\), \(\dot y=0.01\,\mathrm{m/s}\).

### SL6 — Shared-control allocation

With \(u_h=4\), \(u_r=1\), \(\alpha=0.6\), command \(u=0.6(4)+0.4(1)=2.8\) in the common command units. Saturation and rate limits must be applied to the final command.

### SL7 — Virtual fixture

For a one-dimensional safe interval \([0,10]\,\mathrm{mm}\), a proposed position 12 mm exceeds the boundary by 2 mm. A simple projection returns 10 mm. Real fixtures need uncertainty margins, escape paths and explicit override behavior.

### SL8 — Latency distance

At tool speed 20 mm/s and sensing/control delay 0.05 s, uncorrected travel during delay is \(d=v\tau=1.0\,\mathrm{mm}\). This is a lower-order estimate; acceleration and network jitter add error.

### SL9 — Risk arithmetic

For a teaching risk model with event probability 0.002 per procedure and severity score 5, product score is 0.01. It is not an ISO-mandated risk metric and cannot replace documented acceptability criteria, control assessment or benefit-risk reasoning.[3][4]

### SL10 — Verification sample size

If zero failures occur in \(n\) independent trials, the approximate 95% upper confidence bound on failure probability is \(3/n\) (rule of three). With 300 trials this is about 0.01, or 1%. Independence and representative test conditions are assumptions; bench tests do not establish clinical performance.

```python
"""BMEG3420 numerical checks; run with python3."""
from math import pi, sqrt

# SL1: motion scaling
assert abs(0.15 * 8.0 - 1.2) < 1e-12
# SL2: angular registration error in millimetres
assert abs(100.0 * pi / 180.0 - 1.7453292519943295) < 1e-9
# SL3: independent RSS uncertainty
assert abs(sqrt(2.0**2 + 1.0**2 + 0.5**2) - 2.29128784747792) < 1e-12
# SL4: local spring estimate in newtons
assert abs(0.8 * 1.5 - 1.2) < 1e-12
# SL5: planar arm velocity, q1=0, q2=pi/2
l1 = l2 = 0.1
q1, q2, dq1, dq2 = 0.0, pi / 2, 0.1, 0.2
xdot = -l1 * (dq1 + dq2)
ydot = l1 * dq1
assert abs(xdot - (-0.03)) < 1e-12
assert abs(ydot - 0.01) < 1e-12
# SL6: shared-control blend
assert abs((0.6 * 4.0 + 0.4 * 1.0) - 2.8) < 1e-12
# SL7: projection onto a safe interval
assert min(10.0, max(0.0, 12.0)) == 10.0
# SL8: delay travel
assert abs(20.0 * 0.05 - 1.0) < 1e-12
# SL10: rule-of-three bound
assert abs(3.0 / 300.0 - 0.01) < 1e-12
print("BMEG3420 checks passed")
```

### Python worked example note

SL5 uses the Jacobian
\[
J=\begin{bmatrix}-l_1\sin q_1-l_2\sin(q_1+q_2)&-l_2\sin(q_1+q_2)\\l_1\cos q_1+l_2\cos(q_1+q_2)&l_2\cos(q_1+q_2)\end{bmatrix}.
\]
At the stated configuration, \(J=[[-0.1,-0.1],[0.1,0]]\,\mathrm{m/rad}\), so multiplying by \([0.1,0.2]^T\,\mathrm{rad/s}\) gives \([-0.03,0.01]^T\,\mathrm{m/s}\). The example code intentionally verifies this explicit result.

## 5MR | Five course-specific diagrams

### 1. Teleoperation feedback loop

```mermaid
flowchart LR
  Surgeon[Surgeon command] --> Master[Master console]
  Master --> Map[Scaling and frame mapping]
  Map --> Safety[Limits and interlocks]
  Safety --> Slave[Patient-side instrument]
  Slave --> Tissue[Tissue interaction]
  Tissue --> Camera[Endoscope and sensors]
  Camera --> Surgeon
  Fault[Fault monitor] --> Safety
  Fault --> Alarm[Alarm and safe stop]
```

### 2. Registration chain and error sources

```mermaid
flowchart LR
  Image[Image frame] --> Reg[Image-to-patient registration]
  Patient[Patient frame] --> Reg
  Reg --> Robot[Robot-base transform]
  Robot --> Tool[Tool calibration]
  Tool --> Target[Instrument tip target]
  E1[Segmentation error] -. contributes .-> Target
  E2[Registration error] -. contributes .-> Target
  E3[Tool calibration error] -. contributes .-> Target
```

### 3. Hazard-to-risk-control trace

```mermaid
flowchart TD
  Hazard[Hazard: unintended arm motion] --> Sequence[Sequence: encoder fault and stale command]
  Sequence --> Situation[Hazardous situation: tool enters unintended tissue region]
  Situation --> Harm[Harm: tissue injury]
  Control1[Independent motion limit] --> Test1[Fault injection test]
  Control2[Stale-command watchdog] --> Test2[Latency and dropout test]
  Test1 --> Residual[Residual risk review]
  Test2 --> Residual
  Residual --> Monitor[Post-production monitoring]
```

### 4. Shared control with human takeover

```mermaid
stateDiagram-v2
  [*] --> Manual
  Manual --> Shared: confidence estimate valid
  Shared --> Manual: operator requests takeover
  Shared --> SafeStop: sensor confidence below threshold
  Shared --> SupervisedTask: task and workspace verified
  SupervisedTask --> Shared: task complete or deviation
  SupervisedTask --> SafeStop: limit or watchdog trip
  SafeStop --> Manual: clinician confirms recovery
  Manual --> [*]: procedure ends
```

### 5. Verification pathway

```mermaid
flowchart LR
  Req[Clinical task and intended use] --> Hazard[Hazard analysis]
  Hazard --> Bench[Bench verification]
  Bench --> Sim[Simulated-use validation]
  Sim --> Clinical[Clinical evidence as required]
  Clinical --> Review[Regulatory and risk review]
  Review --> Release[Controlled release]
  Release --> PMS[Post-market monitoring]
  PMS --> Hazard
```

## Course practice and deliverables | 練習與交付

Complete one small teleoperation analysis using the equations above. Draw the coordinate frames for image, patient, robot base and tool. Calculate a 95% measurement uncertainty or a stated worst-case bound, and compare it with an explicitly chosen task tolerance.

Create a one-page hazard trace for unintended motion or loss of visualization. Identify the hazard, sequence of events, hazardous situation, harm, control, verification test and residual-risk review. Use ISO 14971 vocabulary and state the assumed intended use.[3][4]

For a shared-control proposal, define the task, human input, robot input, allocation variable, confidence source, fallback state and takeover test. Do not infer patient benefit from a bench result. Saeidi et al.'s 2018 conference study, published in 2019, is a useful bounded example rather than proof of clinical effectiveness.[5]

**Hybrid-system transfer:** force limiting, confidence-aware assistance, watchdogs and explicit safe states transfer to the warehouse soft gripper. Patient-specific risk classification, sterile barriers, clinical intended use and surgical credentialing do not transfer unchanged.

## Source-based study links

The FDA’s computer-assisted surgery page defines RAS use and human control, summarizes intended-use limitations, and discusses training and safety reporting.[1] ISO 14971:2019 supplies the medical-device lifecycle risk-management framework.[3] IEC identifies IEC 80601-2-77 for robotically assisted surgical equipment and systems; use the applicable edition and jurisdictional requirements in a real design review.[6]

Fiorini et al. (2022) provide a technical and ethical review of autonomy functions and supervised surgical tasks.[2] Saeidi et al. (2018; published 2019) report confidence-based shared control experiments on tissue samples.[5] Rivero-Moreno et al. (2023) survey robotic surgery literature and system evolution; its broad review is context rather than primary clinical evidence.[7]

## References

[1]: https://www.fda.gov/medical-devices/surgery-devices/computer-assisted-surgical-systems "FDA Computer-Assisted Surgical Systems"
[2]: https://pmc.ncbi.nlm.nih.gov/articles/PMC7613181/ "Fiorini, Goldberg, Liu and Taylor, Concepts and Trends in Autonomy for Robot-Assisted Surgery, 2022"
[3]: https://www.iso.org/standard/72704.html "ISO 14971:2019 Medical devices — Application of risk management to medical devices"
[4]: https://www.fda.gov/media/163912/download "FDA Risk Basics for Medical Devices"
[5]: https://pmc.ncbi.nlm.nih.gov/articles/PMC6716799/ "Saeidi et al., A Confidence-Based Shared Control Strategy for STAR, 2018"
[6]: https://www.iec.ch/blog/standards-and-conformity-assessment-safety-and-performance-robots "IEC Standards and conformity assessment for robot safety and performance"
[7]: https://pmc.ncbi.nlm.nih.gov/articles/PMC10445506/ "Rivero-Moreno et al., Robotic Surgery: A Comprehensive Review, 2023"
