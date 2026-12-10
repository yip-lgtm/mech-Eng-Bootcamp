# MAEG4998 Final Year Project I

**Phase 4 · Research component · CUHK Mechanical and Automation Engineering**

MAEG4998 is the first of the two research-component courses in the CUHK MAE programme. The department describes it as an independent engineering project with research elements, carried out under academic staff supervision. This guide turns that brief into an assessable semester-one workflow: define a question, establish evidence, choose a method, de-risk the work, and leave a testable handover for MAEG4999. The official 2026–27 course list pairs MAEG4998 with MAEG4999 and lists the research component as 6 units in total; confirm your cohort's handbook and supervisor's assessment instructions before treating any suggested deliverable here as a formal course requirement. [1] [2]

**案例贯穿全篇 / Running case:** a 3R arm carrying a compliant soft gripper to pick warehouse parcels. The values below are instructional design assumptions, not measured performance or official course specifications.

## What FYP I should establish

By the end of FYP I, a project should have a bounded engineering question, a reasoned account of prior work, traceable requirements, a selected design or experimental method, a risk-aware plan, and preliminary evidence that the next-stage work is feasible. A proposal is not proof that the system works. It is a reasoned, falsifiable plan for finding out.

Use a one-sentence research question with an object, condition, outcome, and comparison. Example: “For parcels of 0.20–0.50 kg, does a compliant two-finger gripper reduce peak contact force relative to a rigid parallel-jaw gripper while maintaining at least 95% successful picks over 40 trials?” The measurable outcomes are pick success rate and peak contact force; the comparison is the rigid gripper. The 95% threshold and 40 trials are proposed targets, to be justified by pilot data and supervisor feedback.

### FYP I work products

1. **Problem definition:** context, users, boundary, research question, and explicit exclusions.
2. **Evidence map:** databases and search terms, inclusion rules, synthesis by method and finding, unresolved gap, and full references. PRISMA 2020 is a reporting guideline for systematic reviews, not a substitute for engineering judgment or a requirement that every undergraduate literature review be systematic. [3]
3. **Requirements and success measures:** each requirement has an identifier, rationale, unit, verification method, and source.
4. **Concept selection:** at least two credible concepts compared against the same criteria, including safety, cost, time, integration effort, and evidence needed.
5. **Risk and test plan:** top uncertainties, mitigation owner, trigger, contingency, apparatus, variables, controls, and data handling.
6. **Milestone handover:** dated plan, decision log, preliminary calculations or simulations, and a concise list of work that MAEG4999 can start immediately.

## 1. Five mental models (5MM)

### MM1 — A research question is an interface contract

A useful question connects a claimed contribution to an observable measurement. In the gripper case, “gentler handling” is not yet testable. “Peak contact force at or below 12 N while picking 0.20–0.50 kg parcels” has a metric, unit, and operating range. NASA distinguishes product verification against design requirements from validation against intended use and stakeholder expectations. Keep both: verify the 12 N limit with a calibrated load cell, then validate that the chosen parcels are actually handled reliably in the intended task. [4]

**Model:** requirement → metric → method → evidence. If any arrow is missing, the claim cannot be audited.

### MM2 — A literature review is a comparison, not a catalogue

Organize sources around decisions: rigid versus compliant contact, underactuated versus independently actuated fingers, force sensing versus vision-only feedback. Extract each study's task, hardware, test conditions, measure, result, and limitation. Compare evidence only when conditions are comparable. A review protocol should preserve databases, dates, exact search strings, screening decisions, and exclusions; Page, McKenzie, Bossuyt and colleagues' 2021 PRISMA update has 27 items across seven sections for reporting systematic reviews. [3]

### MM3 — Reduce the riskiest uncertainty before polishing the system

A beautiful CAD assembly does not resolve whether the gripper can hold the target parcel. Estimate likelihood and consequence, then test the uncertainty with the lowest-cost discriminating experiment. ISO 12100:2010 gives machinery designers principles for risk assessment and risk reduction; it is a reference framework, not a substitute for the project's lab rules or a formal safety assessment. [5]

**Illustrative risk score:** severity 4/5 × likelihood 3/5 = 12/25. This is a prioritization score, not a probability or an ISO-mandated formula. If a guarded 5 N bench test can disprove the suction assumption in one afternoon, run it before buying the full robot.

### MM4 — Design decisions need traceable evidence

Assign IDs such as `REQ-03`, `TEST-03`, and `RISK-02`. A statement like “the gripper is safe” is not a requirement. “During bench testing, the exposed finger force shall remain below 12 N at the specified sensor location” can be tested if the threshold, location, and procedure are defined. Record the source of each requirement and link every success claim to a result file, code version, and test condition. NASA's systems-engineering guidance uses requirements flowdown and traceability to connect system requirements to verification activities. [4]

### MM5 — A semester plan is a sequence of decisions with exits

Plan around evidence gates rather than optimistic task completion. Each gate says what is learned and what happens if the result is negative. Example: by week 4, choose a parcel set and contact-force measurement method; if the load cell is unavailable, use a documented calibrated spring gauge or revise the scope with the supervisor. A failed pilot that rules out a concept is still a useful result when its method and decision consequence are recorded.

## 2. Three defensible disagreements (3DG)

### DG1 — Novel research question or reliable engineering demonstration?

**Research-first:** isolate one mechanism and test a publishable or generalizable claim; lower integration breadth, higher uncertainty about whether the hypothesis holds. **Demonstration-first:** deliver an end-to-end working system; higher chance of a visible prototype, but weaker causal evidence if several changes are made at once. Pahl and Beitz's systematic design approach emphasizes clarifying the task and evaluating solutions; it supports disciplined concept work without dictating whether novelty or integration should dominate a particular project. [6]

**Resolution rule:** choose research-first when a specific unresolved mechanism can be tested within the available semester. Choose demonstration-first when the contribution is a verified integration result and interface behavior can be measured. State which claim the project will defend.

### DG2 — Simulate first or build hardware early?

**Simulation-first:** tests geometry, kinematics, and control assumptions cheaply and repeatably. It cannot reveal unmodelled compliance, friction, cable routing, sensor noise, or assembly tolerance. **Hardware-early:** exposes integration failures and measurement problems, but early builds can consume budget before the research question is stable.

**Resolution rule:** use the cheapest test that distinguishes competing hypotheses. Simulate workspace and collision constraints; build a low-cost finger coupon to measure contact force and slip; delay the full arm until interfaces and metrics are credible.

### DG3 — Deep component contribution or broad system integration?

**Depth:** fewer subsystems permit controlled experiments and precise attribution. **Breadth:** a complete warehouse cycle demonstrates that sensing, planning, manipulation, and recovery interact. But an integrated success rate alone may conceal the subsystem causing failures.

**Resolution rule:** maintain one primary claim and one system-level demonstration. For this case, compare gripper contact behavior under controlled conditions as the primary claim, then run an end-to-end pick sequence as a secondary integration test.

## 3. Ten questions for the proposal review (10Q)

1. Which user need or engineering limitation makes this question worth answering?
2. What exact operating conditions are in scope, and what is excluded?
3. Which published result is the closest baseline, and are its test conditions comparable?
4. What observation would falsify the central hypothesis?
5. Which requirements are measurable, and which are preferences that still need a decision?
6. What is the minimum apparatus that can produce evidence for the primary claim?
7. How will repeated trials, parcel variability, calibration, and failed picks be recorded?
8. Which safety hazard or technical uncertainty could invalidate the plan first?
9. If the preferred concept fails by the mid-semester gate, what alternative still yields a defensible result?
10. Can another student reproduce the result from the protocol, source files, data dictionary, and versioned code?

## 4. Five deep dives (5DD)

### DD1 — Convert broad interest into a falsifiable question

**English.** Start with a context, not a technology label. “Soft robotics” names a field; it does not specify a problem. Define the task and operating envelope, then identify the unknown relationship that matters. For a gripper, vary one design factor such as finger compliance and measure outcomes such as peak force, slip, and pick success. A hypothesis should predict a direction or threshold. For example, “At matched parcel mass and approach speed, the compliant finger will lower median peak contact force without reducing pick success below 95%.” The claim becomes testable only after parcel geometry, speed, sensor location, sample count, and success definition are fixed.

**中文。** 先界定任務情境，不要把技術領域名稱當成研究問題。「軟體機械人」只指出研究範圍，尚未說明要解決甚麼。為夾爪設定操作範圍，再找出關鍵未知關係。可改變手指順應性，量度峰值接觸力、滑移與抓取成功率。假設必須預測方向或門檻，例如「在包裹質量與接近速度相同時，順應手指會降低接觸力中位數，同時成功率不低於 95%」。固定包裹幾何、速度、感測器位置、樣本數與成功定義後，主張才可被檢驗。

### DD2 — Synthesize sources and identify a gap

**English.** Build a claim-evidence matrix instead of writing one paragraph per paper. Record the design, task, comparator, measurement, result, and limitation. A “gap” is not merely a topic with few papers. It is a decision-relevant uncertainty that prior evidence leaves unresolved. For instance, soft gripper papers may report successful grasps on varied objects but use different payloads and success criteria; that prevents a direct conclusion about force reduction at a fixed success rate. State the gap narrowly, then design a comparison that closes it. If the review is systematic, report its search and selection transparently using the relevant PRISMA 2020 items; the guideline was developed primarily for reviews of health interventions, so adapt only reporting practices that fit the engineering question. [3]

**中文。** 建立「主張—證據」矩陣，不要每篇論文各寫一段摘要。記錄設計、任務、比較基準、量測、結果與限制。「研究缺口」不是文獻較少的主題，而是既有證據仍未解決、會影響工程決策的不確定性。例如不同軟夾爪研究使用不同負載與成功定義，即使都報告成功抓取，也不能直接證明在相同成功率下接觸力較低。先精確描述缺口，再設計能回答它的比較。若採系統性回顧，依 PRISMA 2020 適用項目透明報告搜尋及篩選；該指南主要為健康介入回顧而設，工程研究只採用合適的報告做法。 [3]

### DD3 — Turn needs into requirements and test evidence

**English.** Separate stakeholder expectations from engineering requirements. “Easy to use” is an expectation; “one operator can initiate a guarded pick cycle in no more than three deliberate actions” is a candidate requirement that needs user validation. Each requirement should have a unique ID, rationale, unit where relevant, acceptance threshold, verification method, and result record. Verification asks whether the artifact conforms to its specification; validation asks whether the verified artifact serves the intended use. NASA defines these as distinct processes. [4] Use a traceability matrix so a late design change reveals which tests and claims must be repeated.

**中文。** 把利害關係人的期望與工程需求分開。「容易使用」是期望；「操作員以不多於三個明確步驟啟動有防護的抓取循環」則是候選需求，仍要由使用者驗證。每項需求有唯一編號、理由、適用單位、驗收門檻、驗證方法與結果紀錄。Verification（符合性驗證）檢查成品是否符合規格；Validation（用途確認）檢查已驗證成品是否滿足預定用途。NASA 將兩者界定為不同流程。 [4] 需求追溯矩陣能在設計變更時指出必須重做哪些測試與主張。

### DD4 — Plan experiments that distinguish explanations

**English.** A measurement is useful only when it discriminates among plausible explanations. If a parcel slips, possible causes include insufficient normal force, low surface friction, poor finger alignment, or an overly fast lift. Log the variables needed to tell them apart. Keep payload, surface, approach speed, and lift profile controlled while comparing gripper designs. Repeat trials in a randomized order to reduce drift effects. Report the number of trials, failures, exclusions, calibration method, and uncertainty; do not report only the best run. For a binary success outcome, report the numerator and denominator (for example, 38/40 = 95%) and define success before collecting data.

**中文。** 只有當量測能區分不同可能原因時，資料才有用。包裹滑落可能由法向力不足、表面摩擦低、手指未對準或提升過快造成。紀錄能分辨這些原因的變數。比較夾爪時，控制負載、表面、接近速度與提升曲線。以隨機順序重複試驗，降低時間漂移的影響。報告試驗次數、失敗、排除規則、校正方法與不確定度，不可只報最佳一次。二元成功結果應同時報分子與分母，例如 38/40 = 95%，並在收集資料前定義成功。

### DD5 — Manage safety, ethics, and project risk

**English.** Identify hazards from the whole task, including pinch points, unexpected motion, stored pneumatic energy, dropped payloads, electrical faults, and data privacy if cameras capture people. Specify who may be exposed, how exposure is prevented, and how emergency stop and restart are controlled. ISO 12100:2010 provides general principles for machinery risk assessment and risk reduction; project teams must also follow local laboratory procedures and supervisor instructions. [5] For every high-priority technical risk, name an early experiment, a decision date, an owner, and a fallback scope. Record adverse events and protocol changes rather than quietly changing the procedure.

**中文。** 從整個作業辨識危害，包括夾點、非預期運動、氣動儲能、負載掉落、電氣故障；若攝影機拍到人員，也要考慮資料私隱。說明可能暴露者、避免暴露的方法，以及急停與重新啟動控制。ISO 12100:2010 提供機械風險評估及降低風險的一般原則；團隊仍須遵從實驗室程序與導師指示。 [5] 每項高優先技術風險都要指定早期試驗、決策日期、負責人及備援範圍。記錄不良事件與程序變更，不要默默改動方法。

## 5. Ten worked solutions with runnable Python (10SL)

Each cell is standalone Python 3 using only the standard library. Run a cell with `python3 -c '...'` or copy its code into a `.py` file. The illustrative inputs demonstrate planning logic; they are not validated project results.

### SL1 — Requirement metric: torque and power

A 0.40 kg parcel held 0.25 m from the wrist creates static torque approximately `m g r`. With `g = 9.81 m/s²`, the load torque is 0.981 N·m before arm mass, acceleration, and safety factors. At 0.30 rad/s, ideal mechanical power is 0.2943 W. This is a lower-bound calculation, not motor sizing.

```python
m_kg, g, r_m, omega = 0.40, 9.81, 0.25, 0.30
torque_nm = m_kg * g * r_m
power_w = torque_nm * omega
print(f"torque={torque_nm:.3f} N m; ideal power={power_w:.3f} W")
```

### SL2 — Convert trials to success rate

If 38 of 40 picks succeed, the observed success rate is 95%. A proposal should also define failure categories and report the denominator.

```python
successes, trials = 38, 40
rate = successes / trials
print(f"{successes}/{trials} = {100*rate:.1f}%")
```

### SL3 — Estimate a mean and sample standard deviation

These five force values in newtons are a toy pilot set. The sample standard deviation uses `n−1` in the denominator and describes observed spread; it is not sensor uncertainty.

```python
import statistics
forces_n = [9.8, 10.4, 9.9, 10.7, 10.2]
print(f"mean={statistics.mean(forces_n):.2f} N; sample SD={statistics.stdev(forces_n):.2f} N")
```

### SL4 — Rank risks without claiming probabilities

Use a 1–5 severity and likelihood rubric defined by the team. Multiplication gives a transparent priority score only; document the rubric and do not call the score a probability.

```python
risks = {"pinch exposure": (5, 2), "parcel slip": (3, 4), "sensor delay": (2, 3)}
for name, (severity, likelihood) in sorted(risks.items(), key=lambda x: x[1][0]*x[1][1], reverse=True):
    print(f"{name}: score={severity*likelihood}/25")
```

### SL5 — Compute a milestone critical path

Durations are workdays; dependencies are shown in the code. The longest dependency chain sets the minimum schedule under these simplified assumptions.

```python
days = {"scope": 3, "literature": 8, "requirements": 4, "pilot": 5}
pred = {"scope": [], "literature": ["scope"], "requirements": ["scope"], "pilot": ["requirements"]}
finish = {}
for task in days:
    finish[task] = days[task] + max((finish[p] for p in pred[task]), default=0)
print(f"project minimum={max(finish.values())} workdays; finishes={finish}")
```

### SL6 — Size a simple grasp friction requirement

For a symmetric two-contact pinch, ideal total normal force is at least `mg/μ`; here a factor of 2 is applied. This ignores geometry, dynamic acceleration, contact compliance, and uneven load sharing, so it is a screening calculation only.

```python
m_kg, mu, safety_factor, g = 0.40, 0.50, 2.0, 9.81
normal_total_n = safety_factor * m_kg * g / mu
print(f"minimum total normal force estimate={normal_total_n:.2f} N")
```

### SL7 — Calculate a contact-force threshold comparison

A pilot mean of 10.2 N against a proposed 12 N threshold passes this simple mean check. Individual peaks can still exceed the threshold, so define whether acceptance applies to every trial or a percentile.

```python
forces_n = [9.8, 10.4, 9.9, 10.7, 10.2]
limit_n = 12.0
print(f"mean={sum(forces_n)/len(forces_n):.2f} N; mean under limit={sum(forces_n)/len(forces_n) <= limit_n}")
```

### SL8 — Quantify measurement resolution

A 0–50 N sensor digitized by a 12-bit ADC has nominal step size `50/4095 = 0.0122 N` if the whole input range maps to the code range. Real accuracy also depends on sensor calibration, noise, mounting, and electronics.

```python
full_scale_n, bits = 50.0, 12
step_n = full_scale_n / (2**bits - 1)
print(f"nominal ADC step={step_n:.4f} N")
```

### SL9 — Estimate a paired mean difference

Matched trials reduce variation from parcel-to-parcel differences. The example computes compliant-minus-rigid force; negative values favor lower force with the compliant design.

```python
rigid = [12.0, 11.4, 12.7, 11.8]
soft  = [10.9, 10.8, 11.2, 10.7]
diff = [s-r for s, r in zip(soft, rigid)]
print(f"paired mean difference={sum(diff)/len(diff):.2f} N (soft - rigid)")
```

### SL10 — Calculate a simple confidence interval for a pick rate

This Wilson interval is more informative than reporting a percentage alone for modest sample sizes. At 38/40, its approximate 95% interval is broad; more trials may be needed to support a precise reliability claim.

```python
import math
n, k, z = 40, 38, 1.96
p = k / n
den = 1 + z*z/n
center = (p + z*z/(2*n)) / den
half = z * math.sqrt(p*(1-p)/n + z*z/(4*n*n)) / den
print(f"rate={p:.3f}; Wilson 95% CI=({center-half:.3f}, {center+half:.3f})")
```

## 6. Five project-specific diagrams (5MR)

### MR1 — Question-to-evidence chain

```mermaid
flowchart LR
    N[Warehouse handling need] --> Q[Research question]
    Q --> H[Directional hypothesis]
    H --> M[Metrics: force, slip, pick success]
    M --> P[Controlled paired test]
    P --> D[Raw data + calibration record]
    D --> C[Analysis and uncertainty]
    C --> R[Claim bounded by evidence]
    R -->|gap remains| Q
```

### MR2 — Semester decision gates

```mermaid
gantt
    title MAEG4998 FYP I planning example
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Define
    Scope and question       :a1, 2027-01-11, 14d
    Requirements and metrics :a2, after a1, 14d
    section Evidence
    Literature synthesis     :b1, 2027-01-18, 28d
    Concept comparison       :b2, after a2, 14d
    section De-risk
    Bench pilot              :c1, after b2, 14d
    Review and revise        :milestone, c2, after c1, 0d
    section Handover
    Method and FYP II plan   :d1, after c2, 14d
```

Dates are an example schedule, not the university's academic calendar. Replace them with the current term dates and supervisor-agreed milestones.

### MR3 — Requirements to verification trace

```mermaid
graph TD
    Need[Need: handle parcels gently] --> R1[REQ-01: payload range 0.20-0.50 kg]
    Need --> R2[REQ-02: peak contact force <= 12 N]
    R1 --> T1[TEST-01: calibrated mass pick test]
    R2 --> T2[TEST-02: load-cell force test]
    T1 --> E1[Evidence: trial log + video]
    T2 --> E2[Evidence: calibration + force trace]
    E1 --> V[Validation: warehouse task scenario]
    E2 --> V
```

### MR4 — Risk-triggered prototype path

```mermaid
flowchart TD
    A[State key assumption] --> B[Rank severity and likelihood]
    B --> C{Can a low-cost test falsify it?}
    C -->|Yes| D[Run guarded bench pilot]
    C -->|No| E[Build smallest safe test rig]
    D --> F{Evidence supports assumption?}
    E --> F
    F -->|Yes| G[Proceed to integrated prototype]
    F -->|No| H[Use fallback concept or narrow scope]
    G --> I[Record decision and residual risk]
    H --> I
```

### MR5 — FYP I to FYP II handover state machine

```mermaid
stateDiagram-v2
    [*] --> Scoped
    Scoped --> EvidenceMapped: question and search protocol approved
    EvidenceMapped --> RequirementsBaselined: metrics and acceptance rules set
    RequirementsBaselined --> PilotReady: hazards controlled and apparatus checked
    PilotReady --> PilotRun: protocol frozen
    PilotRun --> DecisionReview: data and deviations recorded
    DecisionReview --> FYP2Ready: viable method and procurement plan
    DecisionReview --> Rescope: assumption rejected or risk unacceptable
    Rescope --> RequirementsBaselined: supervisor agrees revised scope
    FYP2Ready --> [*]
```

## Final proposal and handover checklist

- The question specifies task, conditions, outcomes, and comparator.
- The literature synthesis compares methods and evidence rather than listing abstracts.
- Each success criterion has units, threshold, test method, and evidence location.
- At least one alternative concept and a fallback path are documented.
- The risk register covers hazards, technical feasibility, schedule, procurement, and data integrity.
- The pilot protocol names controlled variables, sample count, randomization or pairing, calibration, and failure definitions.
- The plan distinguishes verification from validation and links requirements to tests. [4]
- Code, CAD, raw data, analysis, and decisions are versioned or backed up with a reproducible directory structure.
- FYP I conclusions state what the evidence supports and what remains to be tested in MAEG4999.

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering programme and course descriptions"
[2]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2026/07/MAEG_Course-List_20260710.pdf "CUHK MAEG Course List applicable for students admitted in 2026–27"
[3]: https://www.bmj.com/content/372/bmj.n71 "Page et al., The PRISMA 2020 statement, BMJ, 2021"
[4]: https://www.nasa.gov/reference/system-engineering-handbook-appendix/ "NASA Systems Engineering Handbook appendix: verification, validation, and requirements"
[5]: https://www.evs.ee/en/iso-12100-2010 "EVS catalogue: ISO 12100:2010 Safety of machinery"
[6]: https://link.springer.com/book/10.1007/978-1-4471-3581-4 "Pahl and Beitz, Engineering Design: A Systematic Approach, second edition"
