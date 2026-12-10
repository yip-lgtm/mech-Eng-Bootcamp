# ENGG1110 Problem Solving By Programming

**Phase 1 | Priority: ★★★ | 三學分基礎課程**

ENGG1110 trains engineering students to turn a stated problem into a tested software model. CUHK describes the course around C programming, data representation, control flow, functions, arrays, structures, pointer basics, input/output, incremental development, divide-and-conquer, debugging, finite-state machines, modelling, simulation, verification, validation and performance analysis.[1] This bootcamp guide uses Python for runnable independent practice; Python examples do not replace the course's C-language outcomes. Confirm term-specific details with the course teacher.[1]

**學習目標 / Learning outcomes.** After this study, you should be able to (1) express specifications as inputs, outputs and constraints; (2) write structured programs with variables, expressions, branches, loops, functions and arrays/sequences; (3) model an engineering process and simulate it; (4) test expected and boundary cases; (5) diagnose defects systematically; and (6) explain basic data representation, structures, pointer risks and performance trade-offs. These align with CUHK's published outcomes to understand structural programming, solve engineering problems by programming and model systems against specification and performance goals.[1]

**Suggested route.** Work through the mental models, then the five bilingual deep dives. Attempt the ten questions before reading the solution sketches. Finish by submitting the project artifacts at the end. The official course page lists assessment components as essay test/exam 40%, lab reports 30%, project 20% and short-answer test/exam 10%; the live teaching-term outline remains authoritative.[1]

## 5MM — five mental models

### 1. Specification is an executable contract

For a sensor calibration routine, define input voltage `v` in volts, output temperature `T` in °C, admissible range, and a testable mapping. With a linear calibration, `T = 100v` gives `T=37.0 °C` at `v=0.370 V`. The equation alone is incomplete: specify the valid sensor interval and what happens outside it. A program is correct only relative to such stated conditions, not merely because it compiles.

### 2. Decompose until each step can be checked

For a 1-D finite-difference estimate, separate parsing, validation, calculation and reporting. The centred difference `f'(x) ≈ [f(x+h)-f(x-h)]/(2h)` estimates the derivative. For `f(x)=x²`, `x=3 m`, `h=0.1 m`, the estimate is `(3.1²-2.9²)/0.2 = 6 m`, matching the exact derivative `2x=6`. Small functions let us test the model independently from file or sensor input. Niklaus Wirth's 1971 paper formalized program development by stepwise refinement, a useful rationale for this staged decomposition.[5]

### 3. State changes are a model, not incidental syntax

A discrete heating model can be expressed as `T[k+1] = T[k] + rΔt`. For `T[0]=20 °C`, `r=0.5 °C/s`, and `Δt=2 s`, the next state is `21 °C`. State machines make allowed transitions explicit. This is useful for a robot controller: `IDLE → MOVING → OBSTACLE_STOP`, with an explicit reset condition rather than scattered Boolean flags.

### 4. Data structure determines the cost of a question

A list of `n` readings supports ordered traversal in `O(n)`; searching a Python list also takes `O(n)` in the general case. A dictionary maps unique keys to values and is designed for key lookup; average lookup is commonly `O(1)`, though worst-case behavior differs. Use a list for ordered samples and a dictionary for a calibration keyed by sensor ID. Python's documentation describes these containers and their operations.[2]

### 5. Verification, validation and measurement answer different questions

Verification asks whether implementation matches its specification; validation asks whether the model represents the real engineering problem well enough. A program can correctly compute `T[k+1]=T[k]+rΔt` yet poorly represent a heater with variable power. Then measure performance on representative data before optimizing. Knuth's 1974 paper discusses the cost and discipline of control-flow choices; his work is not a reason to ignore measured performance.[3]

## 3DG — three productive disagreements

### 1. Teach C first, or prototype in a higher-level language?

**C-first case:** ENGG1110 explicitly teaches C, including representation, arrays, structures and pointer basics. Direct work with types and memory clarifies what a program stores and what array boundaries mean.[1] **Prototype-first case:** a higher-level language reduces setup overhead and makes it easier to inspect a model while learning decomposition and tests; Python's official tutorial introduces control flow, functions, data structures, files and exceptions.[4] **Resolution:** do both for different purposes. Use Python here to make numerical examples immediately runnable, then translate one array/function exercise to C and test equivalent input-output behavior.

### 2. Is mutable state a necessary tool or a source of defects?

**Stateful case:** engineering simulation naturally updates state at each time step; a loop assigning `temperature = temperature + rate * dt` directly mirrors a recurrence. **Functional case:** pure functions with explicit inputs and outputs reduce hidden dependencies and make repeatable tests easier. The distinction is about where mutation lives, not whether a simulation has state. Keep the update in one small function and test the recurrence against known values.

### 3. Should optimization precede clarity when timing matters?

**Early-optimization case:** embedded or real-time work can have strict deadlines, memory limits and sampling intervals. An algorithm that misses a 10 ms cycle is not acceptable even if elegant. **Measure-first case:** premature low-level tuning can obscure defects and waste effort when the actual bottleneck is elsewhere. Knuth's paper is the historical primary source commonly associated with this discussion.[3] **Resolution:** first state the timing/memory budget; choose an algorithm that plausibly fits; benchmark realistic workloads; optimize the measured hotspot and rerun correctness tests.

## 10Q — questions for retrieval and transfer

1. **Specification:** For a function converting millimetres to metres, state its input, output, unit invariant and one invalid-input policy.
2. **Representation:** Why can two variables with equal printed values still have different types or storage representations? Give one C example.
3. **Control flow:** What invariant would prove that a loop summing `1..n` returns `n(n+1)/2`?
4. **Functions:** Why should a sensor-reading function not also update a motor unless that side effect is part of its contract?
5. **Arrays:** What index range is valid for an array of length 8, and what test exposes an off-by-one error?
6. **Data structure:** Given 500 sensor IDs and repeated lookup by ID, when is a dictionary preferable to scanning a list of pairs?
7. **Numerics:** For `x[k+1]=x[k]+vΔt`, what physical units must `vΔt` have? What happens if seconds are accidentally supplied as milliseconds?
8. **Debugging:** How would you isolate an intermittent error that appears only after several state transitions?
9. **Verification and validation:** Give one test that checks implementation against a formula and one experiment that checks whether the formula describes a real actuator.
10. **Performance:** If doubling input size makes runtime about four times larger, which complexity hypothesis is plausible, and what measurement would you run next?

## 5DD — five bilingual deep dives

### DD1. From word problem to contract

**English.** A specification makes assumptions visible. For a rectangular plate area `A = Lw`, define `L` and `w` in metres, require both to be non-negative, and return square metres. With `L=0.240 m` and `w=0.150 m`, `A=0.0360 m²`. Tests should cover an ordinary case, zero boundary and negative-input policy. In C, choose types and validation that represent the contract; in Python, raise `ValueError` for invalid dimensions.

**中文。** 規格要把假設寫清楚。矩形板面積為 `A=Lw`，長和闊以米為單位，並要求兩者非負，結果單位為平方米。若 `L=0.240 m`、`w=0.150 m`，則 `A=0.0360 m²`。測試要包括一般值、零邊界，以及負值政策。C 程式要選合適型別並驗證輸入；Python 可對非法尺寸拋出 `ValueError`。

### DD2. Incremental development and debugging

**English.** Build the smallest observable behavior first: read one value, compute one result, print it, then add validation and multiple-record handling. When output is wrong, form a falsifiable hypothesis and reduce the input to the smallest counterexample. For example, a sum that fails only for `n=0` points toward initialization or loop bounds. This mirrors scientific debugging: observe, predict, isolate, change one cause, and rerun regression tests. CUHK names incremental development and debugging among the course methods.[1] Dijkstra's 1972 Turing lecture also argued for disciplined reasoning about programming as a professional activity.[6]

**中文。** 先建立最小而可觀察的行為：讀一個值、計算一個結果、列印結果，再加入驗證及多筆資料處理。輸出錯誤時，提出可被推翻的假設，並把輸入縮小至最小反例。例如總和只在 `n=0` 失敗，通常應先查初始值或迴圈界限。調試可按觀察、預測、隔離、一次改一個原因、重跑回歸測試進行。CUHK 課程列出增量開發與調試方法。[1]

### DD3. Model, simulate, validate

**English.** A model is a deliberate approximation. For constant heating rate `r`, Euler's update `T[k+1]=T[k]+rΔt` has units °C on both sides when `r` is °C/s and `Δt` is s. If `r=0.5 °C/s`, `Δt=2 s`, and `T[0]=20 °C`, then `T[1]=21 °C`. Reducing `Δt` may improve a numerical approximation, but it cannot repair a physically wrong constant-rate assumption. Validate against measured temperatures and state the measurement conditions.

**中文。** 模型是有目的的近似。假設升溫速率固定為 `r`，Euler 更新式為 `T[k+1]=T[k]+rΔt`；若 `r` 的單位為 °C/s、`Δt` 為 s，等式兩側單位均為 °C。取 `r=0.5 °C/s`、`Δt=2 s`、`T[0]=20 °C`，得到 `T[1]=21 °C`。縮小時間步長或可改善數值近似，但不能修正錯誤的固定速率假設。要用實測溫度驗證模型，並記錄測量條件。

### DD4. Arrays, structures and pointer safety

**English.** Arrays store sequences of same-typed elements in C; a structure groups fields such as sensor ID, voltage and timestamp. A pointer holds an address, so dereferencing a null, uninitialized or out-of-lifetime pointer is unsafe. If an array has `N=8` elements, valid C indices are `0` through `7`; `a[8]` is out of bounds. Prefer a function contract that carries both pointer and length, and check indices before access. Python lists hide raw pointer arithmetic but still require valid indices and clear mutation ownership.

**中文。** C 陣列保存同型別元素序列；結構可把感測器編號、電壓與時間戳等欄位組合起來。指標保存位址，因此解參照空指標、未初始化指標或生命週期已結束的物件都不安全。若陣列有 `N=8` 個元素，有效索引是 `0` 至 `7`；`a[8]` 越界。函式介面應同時接收指標與長度，並在存取前檢查索引。Python list 隱藏原始指標運算，但仍須使用有效索引並清楚管理修改責任。

### DD5. Test evidence and runtime cost

**English.** A passing example shows only that one path worked. Use boundary tests, invariants and independent expected values. For a list membership scan, each of `n` elements may be checked, giving linear work `T(n)=an+b`; nested pair comparison may give `T(n)≈an²+bn+c`. Complexity predicts growth, while benchmarking measures a particular machine, interpreter and dataset. Python's documentation distinguishes data-structure behavior and provides timing utilities in its standard library tour.[2][4]

**中文。** 一個通過的例子只表示一條執行路徑成功。還要測邊界、維持不變量，並以獨立方法算出預期值。list 成員掃描最多檢查 `n` 個元素，工作量近似 `T(n)=an+b`；兩層逐對比較可能是 `T(n)≈an²+bn+c`。複雜度描述規模增長，基準測試則量度特定電腦、直譯器與資料集的時間。Python 官方文件介紹資料結構行為及標準庫計時工具。[2] [4]

## 10SL — worked solutions and runnable Python

Each example below is a standalone Python 3 snippet. Save a block as a `.py` file and run `python3 filename.py`. These reinforce problem-solving transfer; the course's primary language remains C.[1]

### 1. Convert millimetres to metres

`m = mm / 1000`. For `240 mm`, output is `0.24 m`.

```python

def mm_to_m(mm):
    if mm < 0:
        raise ValueError("length must be non-negative")
    return mm / 1000

assert mm_to_m(240) == 0.24
assert mm_to_m(0) == 0.0
print(f"{mm_to_m(240):.2f} m")
```

中文：轉換因子為 `1000 mm = 1 m`。負長度違反函式契約，因此明確拒絕。

### 2. Compute plate area with unit-aware inputs

For `240 mm × 150 mm`, area is `36,000 mm² = 0.036 m²`.

```python

def rectangle_area_m2(length_mm, width_mm):
    if length_mm < 0 or width_mm < 0:
        raise ValueError("dimensions must be non-negative")
    return (length_mm / 1000) * (width_mm / 1000)

area = rectangle_area_m2(240, 150)
assert abs(area - 0.036) < 1e-12
print(f"{area:.3f} m^2")
```

中文：先把每個邊長轉成米再相乘，避免把平方毫米誤當平方米。

### 3. Validate a range before calculating

Compute force from mass and acceleration: `F=ma`. For `m=0.30 kg`, `a=5.0 m/s²`, `F=1.50 N`.

```python

def force_newtons(mass_kg, acceleration_m_s2):
    if mass_kg < 0:
        raise ValueError("mass must be non-negative")
    return mass_kg * acceleration_m_s2

assert force_newtons(0.30, 5.0) == 1.5
try:
    force_newtons(-0.30, 5.0)
except ValueError:
    print("invalid mass rejected")
```

中文：輸入檢查先於計算。加速度可為負，表示方向；質量不可為負。

### 4. Accumulate samples and protect the empty case

Readings `20, 21, 22 °C` have mean `21 °C`.

```python

def mean(values):
    if not values:
        raise ValueError("at least one sample is required")
    return sum(values) / len(values)

assert mean([20, 21, 22]) == 21
print(mean([20, 21, 22]))
```

中文：空序列平均值未定義，所以採用明確例外，而不是除以零。

### 5. Search an ordered list

A linear search checks each item at most once. For 5 IDs, at most 5 comparisons are needed.

```python

def find_index(items, target):
    for index, item in enumerate(items):
        if item == target:
            return index
    return -1

assert find_index([31, 44, 52, 68, 79], 52) == 2
assert find_index([31, 44, 52], 99) == -1
print(find_index([31, 44, 52, 68, 79], 52))
```

中文：回傳 `-1` 表示找不到。時間成本隨項目數線性增加。

### 6. Count events with a dictionary

Count state labels in one pass: `n=6` events produce three `RUN` events and two `STOP` events.

```python

def count_events(events):
    counts = {}
    for event in events:
        counts[event] = counts.get(event, 0) + 1
    return counts

result = count_events(["RUN", "STOP", "RUN", "IDLE", "RUN", "STOP"])
assert result == {"RUN": 3, "STOP": 2, "IDLE": 1}
print(result)
```

中文：字典以狀態名稱作鍵，每讀一個事件便更新計數。

### 7. Euler-step a thermal model

With `T0=20 °C`, `r=0.5 °C/s`, `dt=2 s`, 3 steps yield `23 °C`.

```python

def simulate_temperature(initial_c, rate_c_per_s, dt_s, steps):
    if dt_s <= 0 or steps < 0:
        raise ValueError("dt must be positive and steps non-negative")
    values = [initial_c]
    for _ in range(steps):
        values.append(values[-1] + rate_c_per_s * dt_s)
    return values

values = simulate_temperature(20.0, 0.5, 2.0, 3)
assert values == [20.0, 21.0, 22.0, 23.0]
print(values)
```

中文：每步增量 `rΔt=1 °C`。此模型假設速率不隨溫度改變。

### 8. Model a finite-state controller

An obstacle event stops motion; reset returns to idle.

```python

def next_state(state, event):
    transitions = {
        ("IDLE", "start"): "MOVING",
        ("MOVING", "obstacle"): "STOPPED",
        ("STOPPED", "reset"): "IDLE",
    }
    return transitions.get((state, event), state)

state = "IDLE"
state = next_state(state, "start")
assert state == "MOVING"
state = next_state(state, "obstacle")
assert state == "STOPPED"
print(state)
```

中文：未列出的事件保持原狀態。真實控制器還要定義故障與超時轉移。

### 9. Validate a sensor calibration input

For `T=100v`, a 0.370 V measurement maps to 37.0 °C.

```python

def temperature_c(voltage_v, lower_v=0.0, upper_v=1.0):
    if not lower_v <= voltage_v <= upper_v:
        raise ValueError("voltage outside calibration range")
    return 100.0 * voltage_v

assert temperature_c(0.370) == 37.0
print(f"{temperature_c(0.370):.1f} C")
```

中文：線性式只在假定校準區間內使用；工程交付應以校準資料確認斜率與偏置。

### 10. Test a function against independent expected values

For `f(x)=x²`, centred differences at `x=3`, `h=0.1` give `6`.

```python

def derivative_central(f, x, h):
    if h <= 0:
        raise ValueError("step size must be positive")
    return (f(x + h) - f(x - h)) / (2 * h)

estimate = derivative_central(lambda x: x * x, 3.0, 0.1)
assert abs(estimate - 6.0) < 1e-10
print(f"{estimate:.6f}")
```

中文：精確導數 `2x` 在 `x=3` 等於 `6`，作為獨立測試基準。浮點數比較使用容差。

## 5MR — five ENGG1110-specific diagrams

### 1. Engineering specification to checked program

```mermaid
flowchart LR
    A[Engineering question] --> B[Inputs and units]
    B --> C[Constraints and assumptions]
    C --> D[Algorithm or model]
    D --> E[Implementation]
    E --> F[Boundary and expected-value tests]
    F --> G{Passes contract?}
    G -- No --> H[Minimize failing case and debug]
    H --> D
    G -- Yes --> I[Validate against physical evidence]
```

### 2. Incremental development loop

```mermaid
flowchart TD
    A[Choose one small behavior] --> B[Write a testable function]
    B --> C[Run known input]
    C --> D{Expected output?}
    D -- No --> E[State a defect hypothesis]
    E --> F[Inspect smallest counterexample]
    F --> B
    D -- Yes --> G[Add next behavior]
    G --> A
```

### 3. Thermal model state update

```mermaid
flowchart LR
    A[Read current temperature, rate and step size] --> B{dt > 0?}
    B -- No --> X[Reject input]
    B -- Yes --> C[deltaT = r times dt]
    C --> D[Next temperature = current plus deltaT]
    D --> E{More steps?}
    E -- Yes --> A
    E -- No --> F[Report trajectory with units]
```

### 4. Robot finite-state machine

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> MOVING: start command
    MOVING --> STOPPED: obstacle detected
    MOVING --> IDLE: stop command
    STOPPED --> IDLE: reset and clear
    STOPPED --> STOPPED: obstacle remains
```

### 5. Verification and validation evidence path

```mermaid
flowchart LR
    A[Requirement] --> B[Unit test and invariant]
    B --> C{Implementation matches requirement?}
    C -- No --> D[Fix code]
    D --> B
    C -- Yes --> E[Compare model with measured system]
    E --> F{Model fit for intended use?}
    F -- No --> G[Revise assumptions or model]
    G --> E
    F -- Yes --> H[Record evidence and limits]
```

## Project hand-in: calibrated thermal logger

Build a small program that accepts time-stamped temperature readings and a constant-rate model. Deliver a problem statement with units and valid ranges; a flowchart or state diagram; a C implementation demonstrating functions, arrays or structures, input/output and safe bounds; a Python reference implementation for comparison; test cases for empty input, one sample, expected trend and invalid values; a short verification/validation note; and runtime measurements for 100, 1,000 and 10,000 samples. Report measured values from your own run rather than claiming a universal speed. In the model, state explicitly whether the heater rate is assumed constant.

**Acceptance checks.** The program rejects malformed or out-of-range input without indexing outside an array. For `T0=20 °C`, `r=0.5 °C/s`, `Δt=2 s`, and 3 updates, expected output is `[20, 21, 22, 23] °C`. Tests can be rerun from a clean start. The report distinguishes a formula test from comparison against measured hardware.

## References

[1]: https://www.cse.cuhk.edu.hk/wp-content/uploads/academics/ug/Courses/ENGG1110.pdf "CUHK ENGG1110 Course Catalog Details"
[2]: https://docs.python.org/3/tutorial/datastructures.html "Python Tutorial Data Structures"
[3]: https://dl.acm.org/doi/10.1145/356635.356640 "Donald E. Knuth, Structured Programming with go to Statements, 1974"
[4]: https://docs.python.org/3/tutorial/index.html "The Python Tutorial"
[5]: https://dl.acm.org/doi/10.1145/362575.362577 "Niklaus Wirth, Program development by stepwise refinement, 1971"
[6]: https://www.cs.utexas.edu/~EWD/transcriptions/EWD03xx/EWD340.html "Edsger W. Dijkstra, The Humble Programmer, 1972"
