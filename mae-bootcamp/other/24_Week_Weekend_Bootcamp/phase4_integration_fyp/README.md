# Phase 4: Integration & FYP Prep (Week 19–24)

**Purpose / 用途:** a six-week phase map for integrating the bootcamp prototype and preparing a defensible final-year-project (FYP) proposal. This is a roadmap, not a replacement for course notes. Use it to decide what to build, test, document, and present each weekend.

**Phase outcome / 階段成果:** by the end of Week 24, demonstrate an integrated 3R arm, soft gripper, warehouse task and supervisory agent; show repeatable tests and a safety response; and publish a reproducible project portfolio with a scoped FYP concept.

CUHK lists **MAEG4998 Final Year Project I** and **MAEG4999 Final Year Project II** as separate Year 4 major-required courses. Its department description says both involve an independent engineering project with research elements under academic staff supervision. This roadmap prepares project habits; it does not claim to reproduce course assessment or replace supervisor guidance. [1] [2]

## Course map

| Course | Phase 4 use | Repository study folder |
|---|---|---|
| **MAEG4998** | Develop the research question, literature-grounded proposal, method and first feasibility evidence. | `MAEG4998_FYP_I/` |
| **MAEG4999** | Continue the project through implementation, evaluation and final communication. | `MAEG4999_FYP_II/` |
| MAEG4010 | Manufacturing-system context for the warehouse cell and automation interfaces. | `MAEG4010_Computer_Integrated_Manufacturing/` |
| MAEG4020 | FEA elective connection: justify model assumptions, boundary conditions and validation evidence. | `MAEG4020_FEA/` |
| MAEG5060 | Computational-intelligence elective connection: compare a learned or heuristic component with a transparent baseline. | `MAEG5060_Computational_Intelligence/` |
| MAEG5070 | Nonlinear-control elective connection: identify operating limits and compare feedback behaviour. | `MAEG5070_Nonlinear_Control/` |
| MAEG5110 | Optional quantum-control reading direction; outside the core prototype unless the project explicitly needs it. | `MAEG5110_Quantum_Control/` |
| ENGG5405 | Design rationale, concept selection and requirements traceability. | `ENGG5405_Theory_of_Engineering_Design/` |
| MAEG5090 | Robotics elective connection: coordination, planning or perception extension, selected only after the core demo is reliable. | `MAEG5090_Topics_in_Robotics/` |
| EEEN* / SEEM* | Optional energy or business/innovation breadth; choose based on project constraints and current offering. | `EEEN_Energy_Electives/`; `SEEM_Business_Electives/` |

Folder labels above preserve this repository's study structure. Check the current official course list and offering before treating an elective or code as available in a particular academic year. The CUHK curriculum source confirms the two FYP codes and Year 4 placement. [2]

## Six-week sequence

| Week | Engineering focus | Weekend work | Evidence to keep |
|---|---|---|---|
| **19 — Requirements & interfaces** | Turn the demo goal into measurable requirements. Freeze mechanical, electrical, software and operator interfaces. | Write a one-page concept of operations; assign owners to each subsystem; record units, frame conventions, voltage/current limits, message schemas and failure states. | Requirements-to-test matrix; interface-control sheet; risk list. |
| **20 — Subsystem readiness** | Establish independent baselines before integration. | Test 3R kinematics and repeatability; test gripper force/pressure sensing; test warehouse localization/task logic; test agent input/output and timeout behaviour. | Baseline logs, calibration notes, known-limit list. |
| **21 — Staged integration** | Integrate from components to the complete cell. | Connect arm and gripper first, then warehouse task interface, then supervisory agent. Use mocked components where needed; version each tested configuration. | Integration log; interface tests; tagged software snapshot. |
| **22 — Verification & validation** | Distinguish requirement compliance from usefulness in the task. | Verify each measurable requirement with a defined method and acceptance threshold. Validate the end-to-end pick, transport and placement scenario against the stated user need. Record failures and corrective actions. | Test protocol; raw data; pass/fail record; issue list. |
| **23 — FYP proposal & evidence** | Convert the most meaningful uncertainty into a researchable question. | Review relevant literature; compare at least one baseline with the proposed method; define variables, metrics, controls, resources, schedule and ethical/safety constraints. | Proposal outline; experiment matrix; feasibility result. |
| **24 — Demo & portfolio release** | Show the system, evidence and next research step coherently. | Rehearse live and recorded demos; deliver technical report, setup guide, bill of materials, diagrams, test results and a short FYP pitch. | Release tag; portfolio page; final demo; retrospective and next-term plan. |

The order follows systems-engineering practice: define stakeholder expectations and interfaces, integrate assemblies, then verify requirements and validate intended use. NASA's handbook treats integration, verification and validation as connected but distinct activities, and recommends planned evidence and discrepancy resolution. [3]

## Integration contract for the simulator

The target demonstrator comprises a **3R arm + soft gripper + warehouse task + supervisory agent**. It should complete a bounded pick-and-place task and expose enough state to diagnose a failure. The agent may recommend or sequence high-level actions. A deterministic state machine remains responsible for safety interlocks and actuator commands; a language model must not bypass limits or directly issue unvalidated motion.

Set acceptance thresholds before testing. Example starter thresholds below are project targets, not claims about a certified machine: complete 10 consecutive pick-place cycles without a dropped object; report task success, cycle time and intervention count; stop motion on emergency-stop input; reject commands outside the configured joint and pressure limits. Adjust thresholds to the hardware and document why they are suitable.

Use consistent units: joint angles in rad internally, lengths in m, force in N, pressure in kPa, time in s. Each interface message should include a timestamp, frame or reference convention, validity flag and fault code. Log sensor values and command values separately so plots distinguish observation from intent.

### Verification versus validation

**Verification asks “Did we build the subsystem to its stated requirement?”** For example, check whether measured gripper pressure remains below the configured limit. **Validation asks “Does the complete system perform the intended task in its operating context?”** For example, assess whether it reliably places the correct object into the requested warehouse bin. Keep a trace from requirement to procedure, raw evidence and result. [3]

### Practical test set

1. **Kinematics:** command a reachable Cartesian target and compare predicted and measured end-effector position. Record workspace and singular/near-singular cases.
2. **Gripper:** calibrate pressure or force against known loads. Test grasp success across the chosen object set and check for slip or crushing.
3. **Warehouse task:** run known start/goal pairs. Measure task success and cycle time, including localization and recovery failures.
4. **Agent boundary:** send valid, malformed, delayed and out-of-range requests. Confirm timeout, schema rejection and safe fallback.
5. **End-to-end:** repeat the complete scenario from reset. Record every intervention and do not discard failed trials.
6. **Safety:** demonstrate emergency stop, loss-of-communication response and restart procedure. This educational exercise is not a machinery safety certification or risk assessment.

## FYP topic: hybrid 3R arm, soft gripper and warehouse system

**Candidate question / 候選研究問題:** Under a fixed object set and workspace, does pressure-feedback grasp control improve successful pick-and-place rate or reduce object damage compared with a fixed-pressure baseline?

**Hypothesis / 假設:** pressure feedback will improve grasp success for objects with varied compliance when the sensor is calibrated and the feedback loop stays within its tested bandwidth. A fair comparison controls object set, initial pose, lighting, task route and trial count. Report failures as well as successes.

**Minimum viable study / 最低可行研究:** build a deterministic baseline first. Compare it with one pressure-feedback method. Use identical trials and report a confusion-free metric definition, such as `successes / valid attempts`, mean cycle time, and observed damage count. Plot per-object results and uncertainty; do not infer general performance from one demonstration.

**Extension gate / 延伸條件:** only after repeatable baseline data, consider multi-robot coordination or an LLM-based planner. Compare any learned/LLM component against a rule-based baseline on the same held-out task set. Evaluate task completion, unsafe-command rejection, latency and human interventions. Keep all motion execution behind the verified controller and limits.

**Portfolio links / 作品集連結:** connect prior geotechnical or soft-material experience to measurable material behaviour only where the link is technically testable—for example, characterize a soft fingertip's force–deformation response and use that data in grasp design. Do not claim that unrelated backgrounds establish a validated model.

## Small executable example: task success and Wilson interval

This pure-Python example summarizes binary trial outcomes and computes a 95% Wilson interval for the success proportion. It illustrates why a small demo should report uncertainty, not only a percentage. It is not a substitute for a task-specific statistical plan.

```python
from math import sqrt


def wilson_interval(successes: int, trials: int, z: float = 1.96):
    if trials <= 0 or not 0 <= successes <= trials:
        raise ValueError("Require trials > 0 and 0 <= successes <= trials")
    p = successes / trials
    denom = 1 + z * z / trials
    center = (p + z * z / (2 * trials)) / denom
    half = z * sqrt(p * (1 - p) / trials + z * z / (4 * trials * trials)) / denom
    return center - half, center + half


if __name__ == "__main__":
    results = [1, 1, 0, 1, 1, 1, 0, 1, 1, 1]  # 1 = successful cycle
    n = len(results)
    k = sum(results)
    low, high = wilson_interval(k, n)
    print(f"Success rate: {k}/{n} = {k / n:.1%}")
    print(f"95% Wilson interval: [{low:.3f}, {high:.3f}]")
```

Expected output: success rate `8/10 = 80.0%`; interval approximately `[0.490, 0.943]`. A wide interval is a reminder to collect more trials before making a strong comparative claim.

## Phase diagrams

### System boundary and information flow

```mermaid
flowchart LR
    O[Operator / 任務需求] --> A[Agent: task proposal]
    A --> G[Guard: schema, timeout, limits]
    G --> S[Deterministic state machine]
    S --> R[3R arm]
    S --> H[Soft gripper]
    R --> X[Warehouse task state]
    H --> X
    X --> S
    X --> L[Timestamped logs]
    G --> L
    E[Emergency stop] --> S
```

### Six-week evidence path

```mermaid
flowchart TD
    W19[W19 Requirements and interfaces] --> W20[W20 Subsystem baselines]
    W20 --> W21[W21 Staged integration]
    W21 --> W22[W22 Verification and validation]
    W22 --> D{Acceptance evidence complete?}
    D -- No --> F[Log discrepancy and corrective action]
    F --> W21
    D -- Yes --> W23[W23 FYP question and feasibility]
    W23 --> W24[W24 Demo and portfolio release]
```

### Requirement evidence chain

```mermaid
flowchart LR
    N[Stakeholder need] --> Q[Measurable requirement]
    Q --> P[Test procedure and threshold]
    P --> M[Raw measurement]
    M --> R[Pass, fail or inconclusive]
    R --> C[Corrective action / design decision]
    C --> Q
```

## Week 24 release checklist

- [ ] The demo has a stated operating boundary, setup steps and reset procedure.
- [ ] Requirements map to test procedures and retained raw evidence.
- [ ] The results report includes failures, valid-trial count and metric definitions.
- [ ] Agent outputs pass through validation and cannot bypass motion limits or emergency stop.
- [ ] Repository release identifies code, configuration and hardware revision used in the demo.
- [ ] The FYP pitch states a research question, baseline, comparison, measures, risks and feasible next milestone.
- [ ] Portfolio artifacts are understandable without access to undocumented local settings.

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering curriculum and course descriptions"
[2]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2023/10/MAEG-4-Year-Curriculum-2024-Entry.pdf "CUHK MAEG four-year curriculum for 2024 entry"
[3]: https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf "NASA Systems Engineering Handbook"
