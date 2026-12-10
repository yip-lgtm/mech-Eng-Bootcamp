# MAEG4999 Final Year Project II

**Phase 4 | Priority: 5/5 — implementation, integration, verification, reporting and defence**

MAEG4999 is the second part of the MAE research-component project. CUHK describes it as an independently conducted engineering project with research elements under an academic staff member’s supervision. The 2024–25 MAEG course list pairs it with MAEG4998 as the programme’s six-unit research component; confirm current assessment dates and submission rules with the department and supervisor, since this guide is a learning framework rather than the official course outline. [1] [2]

This guide takes a hybrid robotic arm with a soft gripper as a running example. Replace its illustrative thresholds with project-approved requirements before testing. The goal is to leave a traceable chain from need to requirement, experiment, result, limitation and claim.

## 5MM — five mental models

### 1. Claims are hypotheses with an evidence burden

A claim such as “the gripper reliably grasps a cup” is incomplete until the object, payload, approach, success criterion, number of trials and operating conditions are specified. For a binomial success outcome, estimate the success fraction as `p̂ = k/n`, where `k` is successful trials and `n` is total valid trials. If 19 of 20 trials succeed, `p̂ = 0.95`; that does not establish a 95% population reliability with high confidence. A two-sided 95% Wilson interval is approximately 0.76–0.99. Report the interval or the raw outcomes, not only the point estimate.

Karl Popper’s *The Logic of Scientific Discovery* (English edition 1959) frames empirical claims as exposed to possible refutation. In FYP practice, define failure conditions before collecting data, then preserve failed trials rather than silently excluding them. [3]

### 2. Verification and validation answer different questions

Verification asks whether the built product meets its stated specification; validation asks whether it serves the intended purpose. NASA defines verification as proof of compliance with specifications and validation as proof that a product accomplishes its intended purpose. A motor-current test can verify a current limit. A supervised user task can validate whether the complete arm can place an object where the operator needs it. [4]

Represent this separation with two predicates: `V_i = pass` when test evidence satisfies requirement `R_i`; `L_j = supported` when a representative use scenario satisfies stakeholder need `N_j`. A successful demo alone is neither a complete verification matrix nor evidence for every operating condition.

### 3. Uncertainty belongs in the result, not in the footnote

For repeated measurements `x₁,…,xₙ`, report the sample mean `x̄ = Σxᵢ/n` and sample standard deviation `s = sqrt(Σ(xᵢ−x̄)²/(n−1))`. Suppose five lift tests produce 0.48, 0.51, 0.49, 0.50 and 0.52 kg. The mean is 0.500 kg and sample standard deviation is 0.0158 kg. A stated payload limit of 0.50 kg is therefore not comfortably demonstrated by a mean alone; include the test setup, sensor uncertainty and pass rule.

William Edwards Deming’s *Out of the Crisis* (1986) emphasizes understanding variation in process data. For a student project, distinguish run-to-run variability from instrument resolution and systematic calibration error. [5]

### 4. Interfaces are where integration risk concentrates

An interface contract states signal or mechanical definition, units, valid range, timing, direction, connector, owner and fault behaviour. For a 50 Hz control loop, the nominal period is `T = 1/f = 1/50 = 0.020 s`. If perception occasionally takes 45 ms, the architecture must explicitly tolerate stale detections or reject them; merely averaging performance hides deadline misses. Track interface-level risks before full-system assembly.

### 5. Scope is a resource-allocation problem

Let each candidate feature `i` have expected evidence value `vᵢ`, implementation effort `tᵢ`, and risk `rᵢ`. Under remaining time `B`, select work that maximizes `Σvᵢxᵢ − λΣrᵢxᵢ`, subject to `Σtᵢxᵢ ≤ B`, with `xᵢ∈{0,1}`. For example, with 12 hours left, adding a new vision feature estimated at 10 hours and high integration risk may be inferior to spending 4 hours on repeatability tests and 5 hours on a recovery procedure. Freeze feature work when it threatens evidence quality, safety or submission readiness.

## 3DG — three defensible disagreements

### 1. Add capability or harden the existing system?

**Capability-first:** a new function may demonstrate a meaningful contribution and distinguish the research question. **Reliability-first:** additional features consume integration time and can undermine the core result. Decide by asking whether the new function tests the research hypothesis and whether it can be verified before the freeze date. A feature without an associated measurable claim is usually weak evidence.

### 2. Lead with metrics or with a live demonstration?

**Metrics-first:** repeated, controlled measurements enable comparison and expose variability. **Demonstration-first:** a complete use scenario can reveal system-level value that component metrics miss. Use both when feasible: demonstrate the representative task, then show the test protocol and quantitative results. NASA’s verification approaches include test, analysis, demonstration and inspection; method selection depends on the requirement. [4] [6]

### 3. How much failure belongs in the final report?

**Concise-success view:** a report should foreground the validated contribution and avoid letting incidental failures obscure it. **Failure-analysis view:** excluded failures can hide limits, bias and engineering learning. Report failures that affect the research question, safety, repeatability or interpretation. Separate a root-cause-supported diagnosis from a plausible hypothesis, and show corrective action with before/after evidence. Preserve raw logs even when a fault is outside the final claim.

## 10Q — questions for the supervisor review

1. What exact research question is answered by the finished prototype?
2. Which user need maps to each measurable “shall” requirement?
3. What test would falsify the central performance claim?
4. Which requirement is verified by test, analysis, demonstration or inspection, and why?
5. Do the reported uncertainty and sample size support the strength of the conclusion?
6. What happens when a sensor is disconnected, a grasp fails or an emergency stop is pressed?
7. Which interface has the tightest timing, force, voltage or tolerance budget?
8. Can another student reproduce the test from the archived procedure and configuration?
9. Which limitations materially bound the conclusion, and what data establish those limits?
10. What evidence should an examiner inspect first to judge the main contribution?

## 5DD — five concept dives

### DD1. Requirements and traceability

**English.** A requirement should be specific enough to test and should identify its source. NASA’s verification-matrix guidance says to include uniquely identified “shall” requirements and their source documents. For a gripper project, “The gripper shall retain a 0.30 kg test object for 10 s without visible slip in 9 of 10 trials” is testable when object geometry, approach, environment, and slip criterion are fixed. The numerical value is an example, not a CUHK course requirement. Link each requirement to one or more verification records and to the stakeholder need it serves. [6]

**中文。** 需求要寫到可測試，並標明來源。NASA 的驗證矩陣指引要求為每項「shall」需求配置唯一識別碼及來源文件。以軟夾爪為例：「夾爪須在 10 次試驗中至少 9 次，令 0.30 kg 標準物件維持 10 s 而沒有可見滑移」具備可測性，但前提是物件幾何、接近方式、環境及滑移判準均已固定。數值只屬示例，並非中大課程要求。每項需求都應連到驗證紀錄及其服務的使用者需要。[6]

### DD2. Experimental design and repeatability

**English.** A test protocol fixes independent variables, controlled conditions, measured outcomes and invalid-run rules. If the question is whether grip force changes with commanded pressure, randomize pressure order where practical and repeat each setting. For observations `xᵢ`, the standard error of the mean is `SEM = s/√n`; with `s = 0.04 N` and `n = 16`, `SEM = 0.01 N`. This quantifies random sampling variation, not calibration bias. Montgomery’s *Design and Analysis of Experiments* (9th ed., 2017) provides a standard treatment of experimental design and analysis. [7]

**中文。** 試驗程序須固定自變項、控制條件、量測結果及無效試驗規則。若研究夾持力是否隨指令壓力改變，可在可行時隨機安排壓力次序，並重複每個設定。量測的標準誤為 `SEM = s/√n`；若 `s = 0.04 N`、`n = 16`，則 `SEM = 0.01 N`。它描述抽樣造成的隨機變動，不包括校準偏差。Montgomery 的《Design and Analysis of Experiments》第 9 版（2017）系統整理了實驗設計與分析方法。[7]

### DD3. Verification versus validation

**English.** Verification compares a product with a specification; validation compares its behaviour with intended use and stakeholder expectations. A gripper may pass a force sensor acceptance test but fail to pick up a fragile object without damage. Record the requirement, method, acceptance threshold, configuration and result for verification. For validation, define a representative task and the user’s success criterion. The two evidence streams can overlap, but they are not interchangeable. [4]

**中文。** Verification（驗證）是將產品與規格比較；validation（確認）則檢查產品是否符合預期用途及持份者期望。夾爪即使通過力感測器的驗收測試，仍可能在抓取易碎物時造成損壞。驗證紀錄須列明需求、方法、合格門檻、系統配置及結果。確認則要定義具代表性的任務及使用者成功條件。兩種證據可以重疊，但不能互相取代。[4]

### DD4. Failure analysis and honest reporting

**English.** A fault log should capture time, build identifier, initial state, expected behaviour, observed behaviour, evidence, severity and recovery. Use a causal diagram or controlled reproduction to distinguish root cause from correlation. If a cable intermittently disconnects, a single successful rerun does not prove the cable was the cause; inspect the connector, reproduce the fault and document the correction. State whether the failure changes the scope of a claim. A transparent limitation is stronger than an unsupported claim of reliability.

**中文。** 故障紀錄應包括時間、版本識別、初始狀態、預期行為、實際行為、證據、嚴重程度及復原方式。應用因果圖或受控重現，區分根因與相關性。若線纜間歇斷線，單次重跑成功不能證明線纜就是根因；要檢查接頭、重現故障並記錄修正。報告亦須指出故障會否縮窄結論範圍。清楚交代限制，比沒有證據的可靠性宣稱更有力。

### DD5. Reproducibility and configuration control

**English.** A reproducible hardware result identifies the physical build, firmware and software revisions, calibration, test fixtures, environment, procedure, raw data and analysis version. Hash or version large files and retain an immutable copy of raw observations. Separate raw data from cleaned data, and record every exclusion with a reason. Pahl and Beitz’s *Engineering Design: A Systematic Approach* (3rd English edition, 2007) treats design as a structured process; configuration records make that process auditable after prototype changes. [8]

**中文。** 可重現的硬件結果要識別實物版本、韌體與軟件版本、校準狀態、測試夾具、環境、程序、原始數據及分析版本。大型檔案應以版本或雜湊值追蹤，原始量測則保留不可變副本。原始數據和清理後數據要分開；每次剔除數據都要記下原因。Pahl 與 Beitz 的《Engineering Design: A Systematic Approach》第三版英文版（2007）將設計視為有結構的流程；版本紀錄令原型改動後的流程仍可稽核。[8]

## 10SL — worked solutions and executable Python

Each example is an independent Python 3 program using only the standard library. Values are illustrative and must be replaced by approved project limits.

### SL1. Calculate lift margin

Given an illustrative required payload of 0.50 kg and measured lift of 0.62 kg, margin is `(measured − required)/required × 100% = 24%`. This margin says nothing about repeated reliability by itself.

```python
required_kg = 0.50
measured_kg = 0.62
margin_pct = (measured_kg - required_kg) / required_kg * 100
print(f"Payload margin: {margin_pct:.1f}%")
assert measured_kg >= required_kg
```

中文：計算示例載荷餘裕為 24.0%。單次達標不等於重複可靠。

### SL2. Summarize repeated trials

For five grasp durations in seconds, compute mean and sample standard deviation.

```python
from statistics import mean, stdev

times_s = [9.8, 10.1, 9.9, 10.0, 10.2]
print(f"mean={mean(times_s):.2f} s, sample_sd={stdev(times_s):.3f} s")
assert len(times_s) == 5
```

中文：`stdev` 使用樣本標準差分母 `n−1`；保留原始試驗值，避免只報平均數。

### SL3. Compute a 95% Wilson interval

For 19 successes in 20 trials, calculate a Wilson score interval using `z = 1.96`.

```python
from math import sqrt

k, n, z = 19, 20, 1.96
p = k / n
d = 1 + z * z / n
center = (p + z * z / (2 * n)) / d
half = z * sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / d
lo, hi = center - half, center + half
print(f"p_hat={p:.3f}; Wilson 95% CI=({lo:.3f}, {hi:.3f})")
assert 0 <= lo <= p <= hi <= 1
```

中文：區間寬表示 20 次試驗仍有抽樣不確定性；不得把樣本比例直接當成已知真實可靠度。

### SL4. Convert a sensor voltage to force

With an illustrative calibrated relation `F = 2.5V − 1.0 N`, a reading of 1.20 V gives 2.00 N.

```python
voltage_v = 1.20
slope_n_per_v = 2.5
zero_offset_n = -1.0
force_n = slope_n_per_v * voltage_v + zero_offset_n
print(f"Force: {force_n:.2f} N")
assert force_n >= 0
```

中文：係數必須來自校準數據；此處數字只展示單位一致的線性轉換。

### SL5. Estimate control-loop deadline misses

At 50 Hz, each cycle has 20 ms. Determine how many recorded execution times exceed it.

```python
period_ms = 1000 / 50
execution_ms = [12.0, 18.0, 21.0, 15.0, 23.0]
misses = sum(t > period_ms for t in execution_ms)
print(f"period={period_ms:.1f} ms; deadline misses={misses}/{len(execution_ms)}")
assert period_ms == 20
```

中文：平均執行時間不能掩蓋超時；需報告試驗條件、最大值及超時處理。

### SL6. Propagate independent measurement uncertainty

For `F = ma`, independent uncertainties give approximate relative uncertainty `uF/F = sqrt((um/m)^2 + (ua/a)^2)`.

```python
from math import sqrt

m, um = 0.30, 0.005  # kg
accel, ua = 2.0, 0.10  # m/s^2
force = m * accel
u_force = force * sqrt((um / m) ** 2 + (ua / accel) ** 2)
print(f"F={force:.3f} N; propagated standard uncertainty={u_force:.3f} N")
assert force > 0 and u_force > 0
```

中文：此一階公式假設量測誤差互相獨立且小；校準偏差需另外處理。

### SL7. Determine a pass fraction

A test plan sets an illustrative acceptance rule of at least 9 successes out of 10 valid runs.

```python
outcomes = [True, True, True, False, True, True, True, True, True, True]
successes = sum(outcomes)
required_successes = 9
print(f"successes={successes}/{len(outcomes)}; pass={successes >= required_successes}")
assert len(outcomes) == 10
```

中文：先定義有效試驗及失敗判準；不可因結果不理想才更改分母。

### SL8. Check a simple safety-stop response

Measure time from stop command to measured zero velocity. The example uses a 0.50 s threshold.

```python
stop_times_s = [0.31, 0.34, 0.29, 0.40]
limit_s = 0.50
worst_s = max(stop_times_s)
print(f"worst stop time={worst_s:.2f} s; pass={worst_s <= limit_s}")
assert worst_s <= limit_s
```

中文：示例門檻不是安全標準；須由風險評估與監督者批准，並使用安全測試程序。

### SL9. Rank risks with a transparent screening score

Use an illustrative `risk priority = likelihood × severity`, both scored 1–5. This is a prioritization aid, not a validated probability model.

```python
risks = {"pinch_point": (3, 5), "loose_wire": (2, 3), "camera_delay": (4, 2)}
ranked = sorted(risks.items(), key=lambda item: item[1][0] * item[1][1], reverse=True)
for name, (likelihood, severity) in ranked:
    print(f"{name}: score={likelihood * severity}")
assert ranked[0][0] == "pinch_point"
```

中文：分數排序後仍須由團隊檢查高嚴重度危害；低分不能取代安全控制。

### SL10. Generate a requirement-to-test coverage check

A requirement with no linked test or analysis is uncovered. The IDs and records below are examples.

```python
requirements = {"R-01", "R-02", "R-03"}
evidence = {"R-01": "T-01", "R-02": "A-02"}
uncovered = sorted(requirements - evidence.keys())
print("Uncovered requirements:", uncovered)
assert uncovered == ["R-03"]
```

中文：覆蓋檢查指出 R-03 尚無證據；完成相應測試或分析後再更新矩陣。

## 5MR — five project-specific Mermaid diagrams

### MR1. FYP evidence chain

```mermaid
flowchart TD
    Need[Stakeholder need] --> R[Requirement ID]
    R --> Method[Verification method]
    Method --> Record[Raw record and configuration]
    Record --> Result[Pass, fail, or inconclusive]
    Result --> Claim[Bounded report claim]
    Claim --> Defence[Examiner can trace evidence]
```

### MR2. Integration state machine

```mermaid
stateDiagram-v2
    [*] --> Safe
    Safe --> Homing: enable after checks
    Homing --> Ready: limits reached
    Ready --> Operating: task command
    Operating --> Ready: task complete
    Operating --> Fault: timeout or sensor fault
    Homing --> Fault: homing failure
    Ready --> EStop: emergency stop
    Operating --> EStop: emergency stop
    Fault --> Safe: isolate and inspect
    EStop --> Safe: reset after hazard check
```

### MR3. Test-data lifecycle

```mermaid
flowchart LR
    Config[Freeze build and calibration] --> Setup[Record fixture and environment]
    Setup --> Run[Execute protocol]
    Run --> Raw[Save raw data unchanged]
    Raw --> QC[Apply predeclared validity rules]
    QC --> Analyze[Run versioned analysis]
    Analyze --> Review[Peer-check calculation]
    Review --> Archive[Archive data, code, and result]
```

### MR4. Fault triage

```mermaid
flowchart TD
    Fault[Unexpected behaviour] --> Safe{Immediate hazard?}
    Safe -->|Yes| Stop[Stop and isolate energy]
    Safe -->|No| Log[Capture timestamp, state, and logs]
    Stop --> Log
    Log --> Repro{Reproducible under controlled setup?}
    Repro -->|No| Monitor[Record intermittent limit and monitor]
    Repro -->|Yes| Cause[Test candidate causes]
    Cause --> Fix[Apply one controlled change]
    Fix --> Retest[Repeat original test and regression tests]
    Retest --> Close[Document evidence and residual risk]
```

### MR5. Final defence structure

```mermaid
flowchart LR
    Problem[Need and research question] --> Method[Design and method]
    Method --> Build[Integrated system]
    Build --> Evidence[Quantitative results and demo]
    Evidence --> Limits[Failures and limitations]
    Limits --> Contribution[What the evidence supports]
    Contribution --> Questions[Examiner questions]
```

## FYP II execution and handover checklist

- [ ] Supervisor-approved research question, scope and success criteria are recorded.
- [ ] Each measurable requirement has an identifier, source, verification method and evidence link.
- [ ] Risk assessment and safe operating procedure are approved before energized testing.
- [ ] Hardware, software, calibration and test-fixture versions are frozen for final experiments.
- [ ] Raw data, scripts, plots and test logs are backed up and traceable to the reported results.
- [ ] Failed and invalid trials have recorded reasons; exclusions follow rules set before analysis.
- [ ] Results include units, sample counts, uncertainty and operating conditions.
- [ ] Demonstration has a timed script, safe recovery plan and fallback recording.
- [ ] Report conclusions do not exceed what the evidence supports; limitations and next steps are explicit.
- [ ] Final deliverables and defence arrangements match the current departmental instructions.

A useful handover layout is `report/`, `src/`, `cad/`, `data/raw/`, `data/processed/`, `tests/`, `calibration/`, `media/` and `README.md`. Include a short manifest that maps each requirement ID to its report section and evidence file. Follow the department’s required submission format if it differs.

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Department of Mechanical and Automation Engineering programme and course descriptions"
[2]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2024/07/MAEG_Course-List_20240724.pdf "CUHK MAEG Course List applicable for 2024-25"
[3]: https://www.routledge.com/The-Logic-of-Scientific-Discovery/Popper/p/book/9780415278447 "Karl Popper, The Logic of Scientific Discovery"
[4]: https://www.nasa.gov/reference/system-engineering-handbook-appendix/ "NASA Systems Engineering Handbook Appendix and glossary"
[5]: https://mitpress.mit.edu/9780262541152/out-of-the-crisis/ "W. Edwards Deming, Out of the Crisis"
[6]: https://www.nasa.gov/reference/appendix-d-requirements-verification-matrix/ "NASA Appendix D Requirements Verification Matrix"
[7]: https://www.wiley.com/en-us/Design+and+Analysis+of+Experiments%2C+9th+Edition-p-9781119492443 "Douglas C. Montgomery, Design and Analysis of Experiments, 9th edition"
[8]: https://link.springer.com/book/10.1007/978-1-84628-319-2 "Pahl, Beitz, Feldhusen and Grote, Engineering Design: A Systematic Approach"
