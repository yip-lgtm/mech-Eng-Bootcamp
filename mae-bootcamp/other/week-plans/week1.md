# Week 1 Plan - Embodied Robot Intelligence

**Track:** Mech-Eng / CUHK MAE self-study  
**Week:** 1  
**Plan dates:** 2026-05-15 to 2026-05-21  
**Theme:** embodied intelligence, perception–action feedback, and a warehouse-robot demo

> This file is the Week 1 activity plan and completion record. It is not a replacement for a course textbook or the MAE course index.

## Learning outcomes

By the end of this week, the learner can:

1. Explain how a robot’s body, sensors, actuators, controller, and environment jointly shape its behaviour. [2]
2. Trace a perception–action feedback loop and identify where sensing delay, noisy measurements, or actuator limits can change the result.
3. Compare a sense–plan–act pipeline with Brooks’s behaviour-layered approach, stating one benefit and one limitation of each. [1]
4. Implement and test a small reactive controller for a differential-drive warehouse robot using SI units.
5. Demonstrate one safe response to an obstacle and explain what the demo does not establish about real-robot safety.

## Week plan and completion record

| Day | Study and build activity | Evidence to keep | Status |
|---|---|---|---|
| Fri 15 May | Read the Stanford CS223A course description and this plan’s two core sources. Draw the robot–environment boundary: what is measured, estimated, commanded, and physically changed? [1][3] | One-page concept sketch; three cited notes | Completed |
| Sat 16 May | Study the perception–action loop. Write a short example for a warehouse robot approaching a pallet: observation → decision → wheel command → changed view. | Annotated loop diagram; one failure case | Completed |
| Sun 17 May | Compare centralized planning and layered reactive control. Use Brooks (1985) for the original layered-control proposal; distinguish the MIT memo date from the 1986 journal citation commonly used for the article. [1] | 150–250-word bilingual comparison | Completed |
| Mon 18 May | Implement the differential-drive kinematic update and a reactive obstacle rule in Python. Use the numerical case below and state the assumptions. | Runnable script and terminal output | Completed |
| Tue 19 May | Build or inspect the Gary warehouse-robot demo. Identify its visible input, state/decision, and output; do not infer unshown sensors or autonomy. | Demo link plus three observations | Completed |
| Wed 20 May | Test the controller against clear, left-blocked, right-blocked, and both-sides-blocked cases. Record how the selected turn changes. | Four-case test table | Completed |
| Thu 21 May | Submit the learning note, code, demo link, and one limitation. Check links and rerun the code. | Week 1 completion bundle | Completed |

## Core models for this week

### 1. Embodiment changes what control must solve

A robot’s morphology and material properties constrain and enable the behaviours it can produce. A wheeled base cannot step over a pallet; wheel spacing and traction affect how it turns and whether its commanded motion is achieved. Pfeifer and Bongard present embodiment as a relationship between body, environment, and intelligence, not as an abstract controller operating independently of a body. [2]

### 2. Perception is part of a feedback loop

The controller acts on measurements, not on the world directly. A useful cycle is

\[
\text{measure } y_k \;\to\; \text{estimate state } \hat{x}_k \;\to\; \text{choose } u_k \;\to\; \text{plant evolves } x_{k+1}.
\]

For a warehouse robot, a range reading can trigger a turn, and that turn changes the next range reading. The next observation is therefore partly caused by the robot’s previous action.

### 3. Differential-drive motion links commands to body motion

Let the left and right wheel linear speeds be \(v_L\) and \(v_R\), with wheel separation \(b\). Under ideal rolling without slip,

\[
v = \frac{v_R+v_L}{2}, \qquad \omega = \frac{v_R-v_L}{b},
\]

where \(v\) is forward speed in m/s and \(\omega\) is yaw rate in rad/s. For a short step \(\Delta t\), a first-order update is

\[
x_{k+1}=x_k+v\cos\theta_k\Delta t,\quad
y_{k+1}=y_k+v\sin\theta_k\Delta t,\quad\n\theta_{k+1}=\theta_k+\omega\Delta t.
\]

Example: with \(b=0.40\,\mathrm{m}\), \(v_L=0.20\,\mathrm{m/s}\), and \(v_R=0.30\,\mathrm{m/s}\), the ideal model gives \(v=0.25\,\mathrm{m/s}\) and \(\omega=0.25\,\mathrm{rad/s}\). Over \(0.10\,\mathrm{s}\), the first-order forward displacement at \(\theta=0\) is \(0.025\,\mathrm{m}\), and yaw increases by \(0.025\,\mathrm{rad}\). Real wheels may slip, so encoder-based prediction can differ from actual motion.

### 4. Layered behaviours trade global optimality for responsiveness

Brooks’s MIT AI Memo 864 (September 1985) describes asynchronous behavioural layers, where a higher layer can suppress a lower layer’s output while the lower layer continues running. The paper motivates task-achieving behaviours as an alternative to a purely functional decomposition. This is a design option for responsive robots, not evidence that layered control always outperforms planning. [1]

### 5. A demo is evidence about the tested setup, not every deployment

A simulation or browser demo can show that a particular rule produces a visible response under its inputs. It cannot, by itself, establish reliable obstacle detection, braking distance, safe human interaction, or performance on a physical robot. State the tested conditions with the result.

## Three useful design disagreements

### Centralized sense–plan–act vs. layered reactive control

A centralized pipeline can make explicit maps and plans, which helps when global goals and constraints matter. Brooks’s layered alternative emphasizes ongoing task behaviours and responsiveness to changing local conditions. The practical disagreement is where to place complexity: in a world model and planner, or in multiple interacting behaviours. A hybrid can plan routes while retaining a fast local collision response. [1]

### Rich world model vs. action-oriented sensing

A rich map can support route planning and explainability, but building and maintaining it costs computation and can amplify localization errors. An action-oriented controller can use a local range cue directly to avoid an obstacle, but it may fail to make progress in a maze or distinguish a temporary blockage from a dead end. Choose based on task requirements, not on a claim that one representation is universally superior. [1][2]

### Fixed morphology vs. adaptable morphology

A fixed wheelbase and sensor placement simplify calibration and modelling. A body that changes shape or compliance can adapt to terrain and contact, but introduces more states and control interactions. Pfeifer and Bongard’s account motivates treating morphology as part of the intelligent system; it does not remove the need to measure and test the resulting mechanics. [2]

## Worked controller: local obstacle response

The following model uses three idealized range readings in metres: left, front, and right. If the front is blocked, turn toward the side with more clearance. If both sides are blocked, stop. The thresholds and speeds are teaching values, not certified safety limits.

With `front = 0.35 m`, `left = 0.80 m`, `right = 0.45 m`, and a stop threshold of `0.50 m`, the robot selects a left turn. With wheel separation `0.40 m` and yaw rate `0.50 rad/s`, the ideal wheel speeds are `v_L = 0.15 m/s` and `v_R = 0.35 m/s` for forward speed `0.25 m/s`.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Command:
    left_mps: float
    right_mps: float
    reason: str


def reactive_command(left_m: float, front_m: float, right_m: float,
                     stop_m: float = 0.50,
                     forward_mps: float = 0.25,
                     yaw_rps: float = 0.50,
                     wheelbase_m: float = 0.40) -> Command:
    """Return ideal differential-drive wheel speeds for one range scan."""
    if min(left_m, front_m, right_m, stop_m, wheelbase_m) < 0:
        raise ValueError("Distances and wheelbase must be non-negative")
    if wheelbase_m == 0 or stop_m == 0:
        raise ValueError("wheelbase_m and stop_m must be positive")

    if front_m >= stop_m:
        return Command(forward_mps, forward_mps, "front clear: advance")
    if left_m < stop_m and right_m < stop_m:
        return Command(0.0, 0.0, "front and both sides blocked: stop")

    turn = 1.0 if left_m >= right_m else -1.0
    v_left = forward_mps - turn * yaw_rps * wheelbase_m / 2
    v_right = forward_mps + turn * yaw_rps * wheelbase_m / 2
    side = "left" if turn > 0 else "right"
    return Command(v_left, v_right, f"front blocked: turn {side}")


if __name__ == "__main__":
    cases = {
        "clear": (0.80, 0.80, 0.80),
        "left blocked": (0.30, 0.35, 0.80),
        "right blocked": (0.80, 0.35, 0.30),
        "all blocked": (0.30, 0.35, 0.40),
    }
    for name, scan in cases.items():
        result = reactive_command(*scan)
        print(f"{name}: L={result.left_mps:.2f} m/s, "
              f"R={result.right_mps:.2f} m/s; {result.reason}")
```

Expected output:

```text
clear: L=0.25 m/s, R=0.25 m/s; front clear: advance
left blocked: L=0.35 m/s, R=0.15 m/s; front blocked: turn right
right blocked: L=0.15 m/s, R=0.35 m/s; front blocked: turn left
all blocked: L=0.00 m/s, R=0.00 m/s; front and both sides blocked: stop
```

The sign convention follows \(\omega=(v_R-v_L)/b\): left turn means positive yaw and a faster right wheel. This rule has no memory, map, braking-distance model, sensor-fault detection, or guarantee against collision. Those omissions are useful test questions, not hidden capabilities.

## Practice and submission

1. **Trace one loop.** For a robot that sees a pallet at 0.35 m, write one line each for measurement, selected command, resulting motion, and next measurement. Give the answer in English and Chinese.
2. **Check the kinematics.** Calculate \(v\) and \(\omega\) for \(v_L=0.10\,\mathrm{m/s}\), \(v_R=0.30\,\mathrm{m/s}\), \(b=0.50\,\mathrm{m}\). **Answer:** \(v=0.20\,\mathrm{m/s}\), \(\omega=0.40\,\mathrm{rad/s}\).
3. **Find the limitation.** If the front sensor reports 0.60 m while the left and right report 0.10 m, what does this implementation do? **Answer:** advances because the front-clear test runs first. Explain why a front-only rule can be unsafe near side obstacles.
4. **Change one assumption.** Add a maximum wheel speed of 0.30 m/s or a sensor timeout policy. Show one test that fails before your change and passes afterward.
5. **Inspect the demo.** Open the linked demo page and report only what can be directly observed. Label any inference as an inference.

**Week 1 deliverables:** bilingual loop sketch; concise A/B design comparison; runnable Python file or notebook; four-case output; Gary demo URL with three observations; one named limitation and one proposed next test.

## 本週中英對照

| English | 中文重點 |
|---|---|
| Embodied intelligence | 具身智能：智能行為由身體、控制器與環境互動共同形成。 |
| Perception–action loop | 感知—行動閉環：感測結果影響動作，動作再改變下一次觀察。 |
| Differential drive | 差速驅動：左右輪速度差決定理想偏航角速度。 |
| Layered reactive control | 分層反應式控制：多個行為層持續運作，高優先層可抑制低層輸出。 |
| Model limitation | 模型限制：模擬命令不等同真實輪胎運動，也不代表安全認證。 |

**交付物：**中英雙語閉環圖、簡短的控制架構比較、可執行 Python 程式與四組測試輸出、Gary demo 連結及三項可觀察記錄，以及一項限制和下一個測試建議。

## Week 1 diagrams

### System boundary: the embodied robot

```mermaid
flowchart LR
    E[Environment: aisle, pallet, people] --> S[Range sensors and encoders]
    S --> X[State estimate or local readings]
    X --> C[Controller]
    C --> A[Motor commands]
    A --> B[Wheels and robot body]
    B --> E
    B --> S
```

### Closed perception–action loop

```mermaid
sequenceDiagram
    participant W as Warehouse
    participant S as Sensors
    participant C as Controller
    participant M as Motors
    S->>C: Range scan and wheel odometry
    C->>C: Select advance, turn, or stop
    C->>M: Left/right wheel speeds
    M->>W: Robot moves and changes viewpoint
    W-->>S: New scene produces next measurements
```

### Daily learning and build sequence

```mermaid
gantt
    title Week 1 study and build sequence
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Understand
    Course source and system boundary :done, a1, 2026-05-15, 1d
    Perception-action loop             :done, a2, 2026-05-16, 1d
    Compare control architectures      :done, a3, 2026-05-17, 1d
    section Build and test
    Differential-drive Python model   :done, b1, 2026-05-18, 1d
    Inspect warehouse robot demo      :done, b2, 2026-05-19, 1d
    Four-condition test and write-up  :done, b3, 2026-05-20, 2d
```

### Reactive controller state flow

```mermaid
stateDiagram-v2
    [*] --> ReadScan
    ReadScan --> Advance: front distance >= threshold
    ReadScan --> CheckSides: front distance < threshold
    CheckSides --> Stop: both sides < threshold
    CheckSides --> TurnLeft: left clearance >= right clearance
    CheckSides --> TurnRight: right clearance > left clearance
    Advance --> ReadScan
    TurnLeft --> ReadScan
    TurnRight --> ReadScan
    Stop --> ReadScan: next scan
```

### Plan–build–test evidence path

```mermaid
flowchart TD
    Q[Learning outcomes] --> R[Read and cite sources]
    R --> M[Write model and assumptions]
    M --> I[Implement wheel command rule]
    I --> T{Four input cases pass?}
    T -->|No| D[Diagnose rule or test]
    D --> I
    T -->|Yes| V[Inspect demo and state limits]
    V --> O[Submit code, evidence, and reflection]
```

## Resources

- [Stanford CS223A / ME320: Introduction to Robotics](https://web.stanford.edu/class/cs223a/) — official course page describes physics-based design, modelling, and control, with kinematics, dynamics, and vision-based control. This week uses it as a foundations reference, not as a claim that the week covers the full course. [3]
- [Rodney A. Brooks, MIT AI Memo 864, *A Robust Layered Control System for a Mobile Robot*](https://people.csail.mit.edu/brooks/papers/AIM-864.pdf) — original 1985 memo, including the abstract and control architecture discussion. [1]
- [Rolf Pfeifer and Josh Bongard, *How the Body Shapes the Way We Think*](https://mitpress.mit.edu/9780262537421/how-the-body-shapes-the-way-we-think/) — MIT Press book published October 27, 2006. [2]
- [Week 1 Gary warehouse-robot demo page](../demos/index.html) — repository-local demo entry point retained from the original plan; the previously published GitHub Pages URL currently returns HTTP 404.

## References

[1]: https://people.csail.mit.edu/brooks/papers/AIM-864.pdf "Rodney A. Brooks, A Robust Layered Control System for a Mobile Robot, MIT AI Memo 864"
[2]: https://mitpress.mit.edu/9780262537421/how-the-body-shapes-the-way-we-think/ "Rolf Pfeifer and Josh Bongard, How the Body Shapes the Way We Think"
[3]: https://web.stanford.edu/class/cs223a/ "Stanford CS223A Introduction to Robotics course page"
