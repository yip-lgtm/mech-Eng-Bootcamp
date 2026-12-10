# ENGG2020 Digital Logic and Systems

**Phase 3｜Robotics advanced｜Priority: ★★★**

本指南把 ENGG2020 的組合邏輯、序列邏輯、計數器、有限狀態機（FSM）、可編程邏輯與記憶體，連到機器人的安全夾爪控制。CUHK 官方課程綱要列出數字系統、布林代數、邏輯簡化、觸發器、計數器、FSM、VHDL 設計與除錯等內容；本頁以此作為學習範圍。[1]

## 學習成果與建議次序

完成後，應能把二進位與編碼資料轉成布林函數；由真值表化簡組合邏輯；用觸發器和狀態轉移描述有記憶的控制器；以時序約束檢查同步電路；寫出簡單 VHDL／RTL 思路並以測試序列除錯。這些目標對應 CUHK 綱要的組合／序列設計、簡單 VHDL 系統設計及除錯成果。[1]

建議依序學習：數制與布林運算 → 組合電路 → 鎖存器與觸發器 → FSM／計數器 → 時序與測試 → 機器人夾爪小型設計。課程指定推薦讀物包括 M. M. Mano 與 C. R. Kime《Logic and Computer Design Fundamentals》第三版，以及 Alan B. Marcovitz《Introduction to Logic Design》。[1]

## 5MM｜五個核心心智模型

### 1. 布林代數是有限狀態下的切換代數

每個輸入只有 0 或 1。AND、OR、NOT 分別以乘積、和、補數表達。德摩根定律為 `¬(A ∧ B) = ¬A ∨ ¬B`。若感測器 `obstacle=1` 表示前方有障礙，`safe=¬obstacle`；數值代入 `obstacle=1` 得 `safe=0`，因此馬達使能 `motor_en = safe ∧ enable` 必為 0。Claude E. Shannon 於 1938 年將繼電器與切換電路以符號代數分析，建立了布林代數應用於電路綜合的經典形式。[2]

### 2. 組合電路不保存歷史，序列電路保存狀態

組合電路滿足 `y=f(x)`；序列電路滿足 `q(t+1)=δ(q(t),x(t))`。例如一位元「按一下翻轉」電路的下一狀態為 `q⁺=q XOR button_event`。當 `q=0` 且事件為 1，下一狀態為 1；再按一次則回到 0。這是機器人控制中區分「目前感測值」與「流程進度」的基本方法。Edward F. Moore 於 1956 年以有限狀態、輸入與輸出形式討論序列機器。[3]

### 3. FSM 是控制規格的可測執行模型

FSM 由狀態集合 `S`、輸入集合 `X`、轉移函數 `δ`、輸出函數 `λ` 與初始狀態構成。對夾爪，可設 `IDLE → APPROACH → CLOSE → LIFT → RELEASE`。只有在 `object_detected=1` 時才由 `APPROACH` 進入 `CLOSE`；若逾時則進入 `FAULT`。George H. Mealy 於 1955 年提出序列電路綜合方法；Moore 於 1956 年明確研究輸出只依賴當前狀態的有限機器模型。[3] [4]

### 4. 時序正確性與布林正確性是兩個條件

同步設計除真值關係正確，還須在時鐘邊緣滿足 setup 與 hold。常見暫存器至暫存器 setup 約束可寫成 `t_clk-q,max + t_logic,max + t_setup ≤ T_clk`；hold 約束可寫成 `t_clk-q,min + t_logic,min ≥ t_hold`。以最大暫存器延遲 3 ns、組合邏輯延遲 5 ns、setup 2 ns 為例，週期至少 10 ns（未計偏斜與不確定度），即頻率不高於 100 MHz。MIT 6.111 講義以相同形式說明暫存器延遲、組合延遲及 setup／hold 約束。[5]

### 5. 抽象層次讓設計可分解，卻不取消驗證

布林式可映射成閘，再映射到 RTL、FPGA 邏輯或 IC。IEEE 1800-2023 定義 SystemVerilog，涵蓋行為、RTL、閘級建模及驗證功能；ENGG2020 官方綱要則明列 VHDL 設計成果。[1] [6] 抽象模型方便測試轉移與輸出，實體實作仍要檢查時序、復位和輸入同步。

## 3DG｜三個根本設計分歧

### 1. 先學閘級還是先學 HDL

閘級優先能讓新手看見 XOR、MUX、觸發器如何構成電路，也易以真值表定位錯誤；HDL 優先則更早訓練可綜合設計、模擬與測試平台。CUHK 的學習成果要求簡單 VHDL 設計，但若學生只會寫語法，可能把軟體式流程誤當硬體。實務折衷是先用一個小型真值表推導，再以 VHDL／RTL 實作並對照波形。[1] [6]

### 2. Moore 輸出還是 Mealy 輸出

Moore 輸出只由狀態決定，輸出通常在狀態更新後改變，較容易避免輸入組合路徑造成的輸出毛刺；代價可能是需要額外狀態，或多一拍延遲。Mealy 輸出同時依賴狀態與輸入，能在狀態內直接反應事件，狀態數可能較少，但輸入變動可能直接影響輸出。Mealy 的序列電路綜合論文於 1955 年發表；Moore 的序列機器研究刊於 1956 年。[3] [4] 夾爪安全輸出可採 Moore 式狀態控制；急停則應走獨立硬體安全路徑，不依賴一般 FSM 反應時間。

### 3. 單一同步時鐘還是非同步控制

單時鐘同步設計以時鐘邊緣更新狀態，容易建立可檢查的週期與測試條件。非同步設計可在事件到達時反應，卻須處理競爭、毛刺與狀態編碼等額外風險。Moore 1956 年論文指出其模型採離散時間步，並討論以中央時鐘組織同步動作的工程觀點。[3] 機器人一般控制採同步 FSM 合理；按鈕、限位開關等非同步輸入要經同步器或去彈跳處理，而不是直接接入多個時鐘域。

## 10Q｜由理解到設計的問題

1. 若 `A=1, B=0`，如何用真值表驗證 `¬(A∧B)=¬A∨¬B`？
2. 為何相同真值表可以有不同閘級實作，且成本與延遲不同？
3. 輸出只依賴目前輸入的電路，為何不能記住夾爪上一個命令？
4. 在夾爪 FSM 中，哪些輸入代表事件，哪些輸入應視為持續條件？
5. Mealy 與 Moore 輸出函數分別依賴甚麼？選擇會改變哪類測試？
6. 對五個可達狀態，最少需要幾個二進位狀態位？若採 one-hot 編碼又要幾位？
7. 10 ns 時鐘週期對應多少 MHz？若 setup 路徑總延遲為 11 ns，會發生甚麼？
8. setup 違反與 hold 違反各自表示資料相對時鐘邊緣的甚麼問題？
9. 如何測試「逾時必進入 FAULT」而不只測成功抓取路徑？
10. 哪些機器人行為不適合只用有限狀態表示？請以連續速度控制或不確定感測舉例，並提出 FSM 與連續控制器的分工。

## 5DD｜五個深入概念

### DD1：由規格推導布林函數

**English.** A truth table is an executable specification for a combinational block. For inputs `A,B`, the XOR output is `A⊕B = (¬A∧B)∨(A∧¬B)`. The four rows are `00→0`, `01→1`, `10→1`, and `11→0`. This makes equivalence checkable row by row before selecting a gate implementation.

**中文。** 真值表是組合電路的可執行規格。輸入 `A,B` 的 XOR 可寫成 `A⊕B=(¬A∧B)∨(A∧¬B)`。四列依序為 `00→0、01→1、10→1、11→0`。先逐列檢查等價，再選閘級實作，可把規格錯誤與電路實作錯誤分開。

### DD2：狀態是足以決定未來的摘要

**English.** A state must retain the history needed to choose the next action. If the robot is carrying an object, that fact cannot be inferred from the current distance sensor alone; encode it as a state such as `LIFT`. The state transition `q⁺=δ(q,x)` compresses relevant history into a finite label. Moore’s 1956 treatment models deterministic machines with finite states, inputs and outputs.[3]

**中文。** 狀態必須保留選擇下一步所需的歷史。機械人是否已夾住物件，不能單靠目前距離讀值推斷，因此用 `LIFT` 等狀態保存流程位置。轉移式 `q⁺=δ(q,x)` 把相關歷史壓縮成有限標籤。Moore 於 1956 年以有限狀態、輸入和輸出建立確定性序列機器的討論框架。[3]

### DD3：輸出時點決定 Mealy／Moore 行為

**English.** A Moore machine uses `y=λ(q)`; a Mealy machine uses `y=λ(q,x)`. Suppose `object_detected` becomes true while the state is `APPROACH`. A Mealy output may assert `close_cmd` in that cycle; a Moore output generally asserts it after transition to `CLOSE`. The design choice affects response latency and whether a changing input can propagate to an output between clock edges. Mealy’s synthesis article appeared in 1955.[4]

**中文。** Moore 機器使用 `y=λ(q)`；Mealy 機器使用 `y=λ(q,x)`。若狀態仍是 `APPROACH` 時 `object_detected` 變為真，Mealy 輸出可在該週期直接提出 `close_cmd`；Moore 輸出通常要等狀態進入 `CLOSE` 才提出。選擇會影響延遲，也會影響輸入在兩個時鐘邊緣之間能否傳到輸出。Mealy 的綜合論文於 1955 年發表。[4]

### DD4：同步時序必須同時封住最大與最小延遲

**English.** The setup path limits the maximum clock rate: `t_cq,max+t_logic,max+t_setup ≤ T`. The hold path constrains the minimum delay: `t_cq,min+t_logic,min ≥ t_hold`. With `t_cq,max=3 ns`, `t_logic,max=5 ns`, and `t_setup=2 ns`, the period must be at least `10 ns` before clock uncertainty. A design can meet setup and still fail hold. MIT’s sequential-logic lecture explains these separate inequalities.[5]

**中文。** setup 路徑限制最高時鐘頻率：`t_cq,max+t_logic,max+t_setup≤T`。hold 路徑限制最小延遲：`t_cq,min+t_logic,min≥t_hold`。若 `t_cq,max=3 ns`、`t_logic,max=5 ns`、`t_setup=2 ns`，未計時鐘不確定度時，週期至少為 `10 ns`。設計可能通過 setup，卻仍然違反 hold。MIT 序列邏輯講義分別說明這兩條不等式。[5]

### DD5：同步器不是「消除」亞穩態，而是降低傳播風險

**English.** An asynchronous sensor can change near a destination clock edge and violate setup or hold. A two-flip-flop synchronizer gives a first stage time to resolve before the second stage samples it; it reduces the probability that metastability propagates but does not make the probability mathematically zero. Debounce is a separate function: it rejects repeated transitions caused by a mechanical contact. The two should not be conflated in the robot input path.

**中文。** 非同步感測器可能在目的時鐘邊緣附近改變，造成 setup 或 hold 違反。兩級觸發器同步器讓第一級有時間穩定，再由第二級取樣；它會降低亞穩態傳到後級的機率，但不會把機率變成數學上的零。去彈跳是另一種功能，用來拒絕機械接點造成的連續跳變。機器人輸入路徑需要分清這兩者。

## 10SL｜十個練習與完整解法

以下例題以夾爪系統為共同情境。狀態編碼採 3 位元：`IDLE=000`、`APPROACH=001`、`CLOSE=010`、`LIFT=011`、`RELEASE=100`、`FAULT=101`。六個狀態最少需要 `ceil(log₂6)=3` 個位元。未使用編碼 `110`、`111` 在實作中應導向安全復位或 `FAULT`。

1. **數制。** 將十進位 13 轉為二進位。解：`13=8+4+1=(1101)₂`。
2. **布林化簡。** 化簡 `A·B + A·¬B`。解：提出 `A`，得 `A(B+¬B)=A`。
3. **XOR。** 寫出 XOR 的四列真值。解：`00→0, 01→1, 10→1, 11→0`。
4. **組合輸出。** `motor_en=safe∧enable`，給定 `safe=0, enable=1`。解：`motor_en=0`，障礙安全條件優先。
5. **狀態數。** 六狀態二進位最少位數？解：`2²<6≤2³`，故為 3 位；one-hot 需 6 位。
6. **轉移。** `APPROACH` 遇物件進 `CLOSE`，否則保持。解：`δ(APPROACH,1)=CLOSE`、`δ(APPROACH,0)=APPROACH`。
7. **計數器。** 50 MHz 時鐘下計 0.1 s 需幾個時鐘？解：`50×10⁶ × 0.1=5×10⁶` 個週期。
8. **週期與頻率。** 週期 10 ns 的頻率？解：`f=1/T=1/(10×10⁻⁹ s)=100 MHz`。
9. **時序檢查。** `t_cq,max=3 ns, t_logic,max=5 ns, t_setup=2 ns`，求最小週期。解：三者相加為 10 ns；實際設計還須納入時鐘偏斜與不確定度。[5]
10. **除錯測試。** 當 `APPROACH` 永遠收不到物件訊號，預期行為？解：逾時計數器達門檻後轉 `FAULT`，輸出關閉馬達並記錄故障；測試需包含連續未檢出輸入與邊界週期。

以下 Python 3 程式可直接執行，驗證二進位編碼、布林函數、FSM 正常流程及逾時處理：

```python
from enum import Enum, auto

class State(Enum):
    IDLE = auto()
    APPROACH = auto()
    CLOSE = auto()
    LIFT = auto()
    RELEASE = auto()
    FAULT = auto()

def next_state(state, object_detected=False, grip_ok=False,
               lift_ok=False, timeout=False, reset=False):
    if reset:
        return State.IDLE
    if timeout and state in (State.APPROACH, State.CLOSE, State.LIFT):
        return State.FAULT
    if state == State.IDLE:
        return State.APPROACH
    if state == State.APPROACH:
        return State.CLOSE if object_detected else State.APPROACH
    if state == State.CLOSE:
        return State.LIFT if grip_ok else State.CLOSE
    if state == State.LIFT:
        return State.RELEASE if lift_ok else State.LIFT
    if state == State.RELEASE:
        return State.IDLE
    return State.FAULT

def xor(a, b):
    return (a and not b) or (not a and b)

assert 13 == int("1101", 2)
assert [xor(a, b) for a, b in [(0, 0), (0, 1), (1, 0), (1, 1)]] == [0, 1, 1, 0]
assert (0 and 1) == 0  # motor_en = safe AND enable
s = State.IDLE
s = next_state(s)
assert s == State.APPROACH
s = next_state(s, object_detected=True)
assert s == State.CLOSE
s = next_state(s, grip_ok=True)
assert s == State.LIFT
s = next_state(s, lift_ok=True)
assert s == State.RELEASE
assert next_state(State.APPROACH, timeout=True) == State.FAULT
assert next_state(State.FAULT, reset=True) == State.IDLE
assert (3 + 5 + 2) == 10  # minimum period in ns, before uncertainty
print("ENGG2020 checks passed")
```

預期輸出為 `ENGG2020 checks passed`。此程式是狀態轉移模型，不取代 VHDL 合成、硬體時序分析或實機安全驗證。

## 5MR｜五張本課專屬圖

### 1. 夾爪狀態圖

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> APPROACH: start
    APPROACH --> APPROACH: no object
    APPROACH --> CLOSE: object detected
    CLOSE --> CLOSE: grip not confirmed
    CLOSE --> LIFT: grip confirmed
    LIFT --> LIFT: lift incomplete
    LIFT --> RELEASE: lift complete
    RELEASE --> IDLE: released
    APPROACH --> FAULT: timeout
    CLOSE --> FAULT: timeout
    LIFT --> FAULT: timeout
    FAULT --> IDLE: reset
```

### 2. 組合邏輯由規格到閘級

```mermaid
flowchart LR
    A[Sensor inputs] --> B[Truth table]
    B --> C[Boolean expression]
    C --> D[Algebraic minimization]
    D --> E[Gate network]
    E --> F[Truth-table test]
    F -->|Mismatch| B
    F -->|Pass| G[Combinational output]
```

### 3. FSM 每個時鐘週期的資料路徑

```mermaid
flowchart LR
    Q[Current state register] --> D[Next-state logic]
    X[Robot sensor inputs] --> D
    D --> N[Next state]
    N -->|active clock edge| Q
    Q --> O[Moore output logic]
    X --> M[Mealy output logic]
    Q --> M
```

### 4. 暫存器到暫存器 setup／hold 路徑

```mermaid
flowchart LR
    R1[Launch flip-flop] -->|t_cq| C[Combinational logic]
    C -->|t_logic| R2[Capture flip-flop]
    CLK[Shared clock] -. launch edge .-> R1
    CLK -. capture edge after T .-> R2
    R2 --> S[Check setup: max delay plus setup ≤ T]
    R2 --> H[Check hold: min delay ≥ hold requirement]
```

### 5. 由需求到機器人驗證的流程

```mermaid
flowchart TD
    REQ[Requirement: never close without object] --> FSM[Specify states and transitions]
    FSM --> RTL[Implement VHDL or RTL]
    RTL --> SIM[Simulate normal and fault sequences]
    SIM -->|Fail| DEBUG[Inspect state and output trace]
    DEBUG --> RTL
    SIM -->|Pass| TIMING[Check setup and hold]
    TIMING --> HW[Deploy to controller or FPGA]
    HW --> ROBOT[Test sensors, actuator interlocks, emergency stop]
```

## 機器人專題交付物與驗收

提交一張包含正常路徑及逾時故障路徑的正式夾爪 FSM；一份狀態編碼和輸出規格；一組正常、感測器缺失、抓取失敗、重設測試向量；以及一份時序約束摘要。驗收時逐條確認：未偵測物件不得發出夾緊命令；各等待狀態能逾時進入故障；故障狀態須經明確重設才復原；時序估算有單位並說明時鐘週期；輸出轉移與測試波形一致。

此指南聚焦離散控制邏輯。連續位置／速度閉迴路仍由連續控制器處理，FSM 負責任務階段、互鎖條件與異常模式。急停與過流等保護應採獨立安全機制，不單靠一般軟體狀態轉移。

## References

[1]: https://www.cse.cuhk.edu.hk/wp-content/uploads/academics/ug/Courses/ENGG2020.pdf "CUHK ENGG2020 Digital Logic and Systems course syllabus"
[2]: https://www.cs.virginia.edu/~evans/greatworks/shannon38.pdf "Claude E. Shannon, A Symbolic Analysis of Relay and Switching Circuits, 1938"
[3]: https://www.cs.cmu.edu/~cdm/resources/Moore1956-gedanken-experiments.pdf "Edward F. Moore, Gedanken-Experiments on Sequential Machines, 1956"
[4]: https://onlinelibrary.wiley.com/doi/abs/10.1002/j.1538-7305.1955.tb03788.x "George H. Mealy, A Method for Synthesizing Sequential Circuits, 1955"
[5]: https://web.mit.edu/6.111/volume2/www/f2019/handouts/L04_4.pdf "MIT 6.111 Lecture 4 Sequential Logic, 2019"
[6]: https://standards.ieee.org/ieee/1800/7743/ "IEEE 1800-2023 SystemVerilog standard"
