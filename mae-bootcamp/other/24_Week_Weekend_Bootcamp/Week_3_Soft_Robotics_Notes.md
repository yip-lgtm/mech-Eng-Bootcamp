# Week 3/13 — Soft Robotics: A Deep Study

> **Bootcamp week:** 3 of 13  
> **CUHK course connections:** MAEG3060 Introduction to Robotics; MAEG5080 Smart Materials and Structures  
> **Scope:** soft bodies, compliant actuation, continuum kinematics, sensing, and hybrid manipulation  
> **Format:** 5MM / 3DG / 10Q / 5DD / 10SL / 5MR

本週把軟體機械人視為一個機電材料系統：幾何與材料決定形變，致動器輸入能量，感測器估計形狀或接觸，控制器再以任務目標修正輸入。軟體機械人不等於任何「軟材料做的機器」；本課聚焦於以連續變形作為功能來源的機械人。Rus 與 Tolley（2015）以設計、製造與控制三面向整理此領域。[1]

CUHK 的 MAEG3060 涵蓋座標轉換、正逆運動學、Jacobian、靜力學、奇異點與軌跡生成；MAEG5080 涵蓋智慧材料特性、致動與感測、結構建模、動態及控制。本週把前者的機器人建模工具接到後者的材料與致動問題。[2]

## 5MM — Five mental models

### MM1. Compliance is a property of the whole structure

**English.** Young’s modulus describes a material under specified test conditions; compliance of a robot also depends on geometry, boundary conditions, loading, and rate. For a small-deflection cantilever with a rectangular section, tip displacement is

\[
\delta=\frac{FL^3}{3EI},\qquad I=\frac{bh^3}{12},\qquad C=\frac{\delta}{F}=\frac{4L^3}{Ebh^3}.
\]

For a teaching example with silicone-like material assigned **E = 0.10 MPa**, beam length **L = 50 mm**, width **b = 10 mm**, and thickness **h = 5 mm**, the linear beam estimate is **C = 4.0 m/N**. At F = 0.01 N, it predicts δ = 40 mm. That deflection is not small relative to L, so the linear model has left its valid range; use it as a warning to switch to geometrically nonlinear analysis, not as a trusted prediction. Material modulus must come from a specimen test or a supplier datasheet for the exact formulation and cure.

**中文。** 楊氏模數描述指定測試條件下的材料；機械人的柔順度還受幾何、邊界條件、負載與載入速度影響。矩形截面懸臂梁的小撓度公式為上式。例子指定 E = 0.10 MPa、L = 50 mm、b = 10 mm、h = 5 mm，線性估算 C = 2.0 m/N。若 F = 0.01 N，估計撓度為 20 mm，已不屬小撓度。因此它是線性模型失效的警號，不是可信的大變形預測。

**Transfer rule:** choose a model from measured deformation and task tolerance, not the label “soft.” Rus & Tolley (2015) discuss compliant-material robot design; the cantilever relation follows elementary Euler–Bernoulli beam theory.[1]

### MM2. Hyperelasticity maps deformation to stored energy

**English.** For an incompressible neo-Hookean solid, strain-energy density may be written \(W=\frac{\mu}{2}(I_1-3)\), where \(\mu\) is shear modulus and \(I_1=\mathrm{tr}(F^TF)\). Under uniaxial stretch \(\lambda\), incompressibility gives lateral stretches \(\lambda^{-1/2}\), so \(I_1=\lambda^2+2/\lambda\). The nominal tensile stress is \(P=\mu(\lambda-\lambda^{-2})\). With illustrative \(\mu=30\,\mathrm{kPa}\), \(\lambda=1.5\), the model gives **P = 31.7 kPa**. This is a model calculation, not a certified Ecoflex property. A real elastomer may show rate dependence, hysteresis, and damage; fit parameters to test data and state the test protocol. Ogden (1972) introduced a flexible family of finite-strain models; Holzapfel (2000) presents continuum constitutive foundations.[3] [4]

**中文。** 不可壓縮 neo-Hookean 材料的應變能密度可寫成 \(W=\frac{\mu}{2}(I_1-3)\)。單軸伸長 \(\lambda\) 時，側向伸長為 \(\lambda^{-1/2}\)，故 \(I_1=\lambda^2+2/\lambda\)，名義拉應力為 \(P=\mu(\lambda-\lambda^{-2})\)。取示範值 \(\mu=30\,\mathrm{kPa}\)、\(\lambda=1.5\)，模型算得 **35.0 kPa**。這是計算例，不是指定品牌材料的保證值。真實彈性體可能有速率效應、遲滯與損傷，參數應由明確試驗擬合。

### MM3. Actuator geometry converts input energy into a shape mode

**English.** A pneumatic network actuator expands chamber walls under pressure. Asymmetric wall constraints create differential axial strain and bending. Ilievski et al. (2011) demonstrated molded elastomeric pneumatic networks; their result supports the mechanism, not a universal pressure-to-angle equation.[5] Model a chosen design empirically as \(\theta(P)\), then measure it. A dielectric elastomer actuator (DEA) instead uses compliant electrodes and an electric field. Its ideal Maxwell pressure magnitude is \(p=\epsilon_0\epsilon_r E^2\), with field \(E=V/t\). At \(V=2.0\,\mathrm{kV}\), film thickness \(t=50\,\mu\mathrm m\), and \(\epsilon_r=3.0\), the ideal value is **42.5 kPa**. This does not account for prestrain, electrode mechanics, dielectric breakdown, or field nonuniformity. Pelrine et al. (2000) reported large strains in prestrained elastomer films; their abstract reports up to 117% for silicone and 215% for acrylic, under their tested configurations.[6]

**中文。** 氣動網絡致動器受壓後腔壁膨脹；不對稱的壁厚與限制造成軸向應變差，進而彎曲。Ilievski 等人（2011）展示模製彈性體氣動網絡，但其研究不等同所有設計都遵循同一壓力—角度公式。[5] 對特定設計應實測 \(\theta(P)\)。介電彈性體致動器則利用柔性電極與電場；理想 Maxwell 壓力大小為 \(p=\epsilon_0\epsilon_r(V/t)^2\)。當 V = 2.0 kV、t = 50 μm、\(\epsilon_r=3.0\)，理想值為 **42.5 kPa**。此估算未納入預拉伸、電極力學、介電擊穿與電場不均。Pelrine 等人（2000）在其測試配置中展示預拉伸彈性膜的大應變。[6]

### MM4. Continuum kinematics trades detail for tractability

**English.** A continuum arm has a shape field rather than a finite set of rigid-joint angles. Piecewise constant curvature (PCC) approximates it as circular-arc sections. For one planar section of arc length \(L\), curvature \(\kappa\), and bend-plane angle \(\phi\), let \(\alpha=\kappa L\). In its bend plane, tip coordinates are \(x=(1-\cos\alpha)/\kappa\), \(z=\sin\alpha/\kappa\); rotate the transverse coordinate by \(\phi\). As \(\kappa\to0\), use the limit \((x,z)\to(0,L)\). Webster & Jones (2010) explain the common PCC mappings and their section-wise composition.[7] External loads, torsion, and nonuniform curvature call for richer models, including Cosserat rod formulations.

**中文。** 連續體手臂的狀態是形狀場，不是有限個剛性關節角。分段恆定曲率（PCC）把手臂近似為圓弧段。單段弧長 \(L\)、曲率 \(\kappa\)、彎曲平面角 \(\phi\)，令 \(\alpha=\kappa L\)，在彎曲平面中尖端座標為 \(x=(1-\cos\alpha)/\kappa\)、\(z=\sin\alpha/\kappa\)，再按 \(\phi\) 旋轉橫向座標。當 \(\kappa\to0\)，極限為 \((0,L)\)。Webster 與 Jones（2010）整理 PCC 映射及多段組合。[7] 有外力、扭轉或曲率不均時，應考慮 Cosserat 桿等較完整模型。

### MM5. Soft-robot control is estimation plus feedback

**English.** The controller rarely observes the full deformation field. It estimates a task-relevant state—such as tip pose, chamber pressure, or contact—and closes the loop around that estimate. A simple pressure loop is \(e(t)=P^*-P(t)\), \(u(t)=K_pe(t)+K_i\int e(t)dt\), subject to valve limits and a pressure safety limit. Pressure is not the same as grasp force: contact geometry and body deformation mediate the relationship. Hybrid systems can assign gross positioning to a rigid arm and conformal contact to a soft gripper. Thuruthel et al. (2018) survey continuum-manipulator control and emphasize the lack of a unified framework for these high-dimensional systems.[10]

**中文。** 控制器通常無法直接觀察完整形狀場，而是估計與任務相關的狀態，例如尖端位姿、腔壓或接觸，再以估計值閉迴路控制。簡單壓力控制可用 \(e(t)=P^*-P(t)\)、\(u(t)=K_pe(t)+K_i\int e(t)dt\)，並限制閥門輸出及最高壓力。腔壓不等於抓取力；兩者關係取決於接觸幾何與本體變形。混合機器人可由剛性手臂負責大範圍定位，軟抓手負責貼合接觸。

## 3DG — Three design disagreements

### DG1. Soft versus rigid, or task-specific hybrid?

**View A:** compliant bodies can reduce impact concentration and conform to uncertain objects. **View B:** rigid structures often make positioning, calibration, payload, and repeatability easier. The disagreement is resolved by requirements, not slogans: identify acceptable contact force, pose error, payload, environment variability, and maintenance burden. Rus & Tolley (2015) frame compliance as a design opportunity, not a universal replacement for rigid robots.[1]

**甲方：** 柔順本體可降低局部衝擊，並貼合形狀不確定的物件。**乙方：** 剛性結構通常較易定位、校準，也較容易承載並重複運動。應以任務規格判斷：列出可接受接觸力、位姿誤差、負載、環境變化與維修需求。軟體機械人並非剛性機械人的全面替代。

### DG2. PCC simplicity versus Cosserat-rod fidelity

PCC is computationally economical when sections bend approximately as circular arcs. A Cosserat rod tracks distributed position and orientation and can represent shear, extension, torsion, and load effects more directly. The first is easier for inverse geometry and teaching; the second costs more computation and parameter identification. Webster & Jones (2010) describe PCC’s shared kinematic structure; Rucker & Webster (2011) develop Cosserat-rod modeling for continuum robots.[7][9]

PCC 在各段近似圓弧時運算簡單，適合教學與快速幾何求解。Cosserat 桿沿弧長追蹤位置與方向，可較直接表達剪切、伸長、扭轉與負載效應，但計算及參數辨識成本較高。依負載與所需精度選模型，而不是先入為主地選複雜模型。

### DG3. Physics models versus learned models

Physics-based models expose assumptions and can work with limited data, but uncertain material parameters and hysteresis reduce accuracy. Learned input–output models can absorb repeatable unmodeled behavior, but require representative training data and may fail outside its range. A defensible comparison uses the same actuator, test split by time or configuration, task error, training effort, and safety limits. Thuruthel et al. (2018) survey modeling and control options for soft robotics.[10]

物理模型的假設可檢視，所需資料量可較低；但材料參數不確定與遲滯會造成誤差。資料模型可吸收可重複的未建模行為，卻依賴具代表性的訓練資料，且外插風險較高。比較時應固定同一致動器、測試條件、任務誤差指標與安全限制。

## 10Q — Ten probing questions

1. **Why is Young’s modulus insufficient to predict a soft gripper’s behavior?**  
Because geometry, boundary conditions, loading rate, and contact determine structural response. A thin wall may bend readily while a thick wall of the same material resists bending. Use the cantilever scaling \(C\propto L^3/(Ebh^3)\) only in its small-deflection domain. Validate the assembled actuator under task-representative load.

2. **When is a hyperelastic model an appropriate constitutive model?**  
Use it when reversible large deformation dominates and rate effects are acceptably small for the task. Fit its parameters to measured stress–stretch data. A single loading curve will not describe hysteresis or permanent set. For cyclic, rate-sensitive behavior, characterize those effects separately.

3. **How does pneumatic pressure produce bending in a PneuNet?**  
Pressure loads cavity walls. Wall geometry and constraints make extension unequal across the cross-section. That strain difference creates a bending moment. Symmetric geometry may expand rather than bend; actual response depends on the complete molded structure.

4. **What does PCC assume, and when should it be rejected?**  
PCC assumes each modeled section has approximately constant curvature. It is useful for unloaded or lightly loaded arms whose observed shapes fit circular arcs. Strong external contact, torsion, shear, or localized bending can violate that assumption. Compare predicted and measured centerlines before trusting it.

5. **Why can DEA devices need high voltage even when the film is thin?**  
The field is \(E=V/t\), and ideal Maxwell pressure scales with \(E^2\). A thin film reduces the voltage needed for a target field, but manufacturing defects and dielectric breakdown constrain thickness and field. High voltage also requires electrical isolation and a safe discharge design.

6. **Why is chamber pressure not a direct measurement of grip force?**  
Pressure is an actuator state, while grip force depends on deformation, contact area, object shape, and friction. The same pressure can produce different forces on different objects. Calibrate against a force sensor or use force/ tactile sensing where task safety requires it.

7. **What sensors can estimate soft-body shape?**  
Options include camera tracking of markers, embedded resistive or capacitive strain sensors, fiber-optic sensing, and actuator-state measurements combined with a model. Cameras can be affected by occlusion; embedded sensors can drift or alter fabrication. Sensor choice follows required observability, packaging, and environment.

8. **How should one compare model-based and learned control fairly?**  
Use identical hardware, task distribution, and safety envelope. Report position or force error, success rate, calibration and training time, and behavior on held-out configurations. Randomly mixing adjacent time samples can leak nearly identical states into training and test sets; split by run or configuration.

9. **What is the engineering case for a rigid–soft hybrid?**  
A rigid arm can provide reachable, repeatable gross positioning; a soft end-effector can adapt its contact surface to object variation. The interface must carry load and route air, wires, and sensor signals. Compare the hybrid against rigid-only and soft-only baselines for the actual task.

10. **How do you validate a soft actuator safely?**  
Begin with a shielded, low-pressure test and a pressure relief device. Measure pressure, input, deformation, and load. Increase operating range in controlled steps while inspecting leaks, delamination, and repeatability. Establish a maximum working pressure from tested specimens and the weakest component, not from an ideal stress calculation alone.

## 5DD — Five bilingual deep dives

### DD1. Hyperelastic material models

**English.** Hyperelasticity describes stress as the derivative of a stored-energy function with respect to deformation. It is useful for large, approximately elastic strains in rubber-like materials. The neo-Hookean model is economical; Ogden’s 1972 model allows a sum of stretch-power terms and can fit a wider range of curves.[3] No model name guarantees accuracy: test specimen geometry, cure, temperature, strain rate, and fitting range affect parameters. For design, fit multiple modes where possible and reserve data for validation. Holzapfel (2000) develops the continuum-mechanics framework used to interpret these constitutive laws.[4]

**中文。** 超彈性模型以應變能對變形的導數描述應力，適用於橡膠類材料的大變形且近似彈性情況。neo-Hookean 模型簡潔；Ogden 於 1972 年提出的伸長冪次模型可更靈活地擬合曲線。[3] 模型名稱本身不保證準確，試片幾何、固化方式、溫度、應變率與擬合範圍都會影響參數。設計時盡可能用多種載入模式擬合，並保留獨立資料驗證。

### DD2. PneuNet geometry and characterization

**English.** In a chambered elastomer, pressure acts on internal surfaces, while ribs and outer walls constrain expansion. Unequal compliance through thickness converts chamber expansion into curvature. Treat wall thickness, chamber pitch, and material as design variables, but avoid a universal formula for bend angle. Fabricate a coupon, measure pressure and centerline shape at increasing and decreasing pressure, and record hysteresis. Ilievski et al. (2011) provide an early primary demonstration of soft pneumatic networks.[5]

**中文。** 腔體內壓作用於內表面，肋骨與外壁限制膨脹。厚度方向的柔順度不對稱，會把腔體膨脹轉為曲率。壁厚、腔距與材料是設計變數，但彎曲角沒有適用所有幾何的通用公式。先製作試件，逐步升降壓並量測壓力與中心線形狀，同時記錄遲滯。Ilievski 等人（2011）提供早期氣動網絡實驗。[5]

### DD3. PCC forward kinematics

**English.** For planar curvature \(\kappa\) over arc length \(L\), the tangent rotates by \(\alpha=\kappa L\). The arc tip in the bending plane is \(x=(1-\cos\alpha)/\kappa\), \(z=\sin\alpha/\kappa\). The formulas have units of length and approach the straight-section limit as curvature tends to zero. For multiple sections, compose homogeneous transforms in order. Webster & Jones (2010) show how different PCC derivations share a common mapping.[7]

**中文。** 平面曲率為 \(\kappa\)、弧長為 \(L\) 時，切線轉角為 \(\alpha=\kappa L\)。彎曲平面內尖端座標為 \(x=(1-\cos\alpha)/\kappa\)、\(z=\sin\alpha/\kappa\)。兩式量綱皆為長度，曲率趨近零時回到直線段。多段機械人須按順序相乘齊次轉換矩陣。Webster 與 Jones（2010）說明不同 PCC 推導可化為共同映射。[7]

### DD4. DEA electrostatic pressure and safety

**English.** A DEA is a compliant capacitor. Opposing electrodes attract and compress the dielectric thickness; approximate Maxwell pressure magnitude is \(\epsilon_0\epsilon_r(V/t)^2\). For the example in MM3, the ideal estimate is 42.5 kPa. Real actuator strain depends on mechanical prestrain, electrode compliance, boundary conditions, and dielectric failure. Pelrine et al. (2000) report large strains in particular prestrained devices, not a general design guarantee.[6] Treat high-voltage isolation and stored-energy discharge as integral parts of the system.

**中文。** DEA 是可變形電容器。兩側電極互相吸引並壓縮介電層；理想 Maxwell 壓力大小為 \(\epsilon_0\epsilon_r(V/t)^2\)。MM3 的示範估算為 42.5 kPa。實際應變還受機械預拉伸、電極柔順度、邊界條件及介電擊穿影響。Pelrine 等人（2000）報告的是特定預拉伸裝置的大應變，不是普遍設計保證。[6] 高壓絕緣及儲能放電必須納入系統設計。

### DD5. Hybrid manipulator design study

**English.** A practical student build can attach a two-finger pneumatic gripper to a rigid 3R arm, but this is a proposed lab exercise rather than a claimed deployed system. Holland et al. (2014) describe an open educational toolkit with design, fabrication, modeling, characterization, and control resources for soft robots.[8] First define object mass, allowable contact force, workspace, and safe pressure. Then build a detachable mount, instrument chamber pressure, and measure grasp success across several object shapes. Keep arm pose control and gripper pressure control as separate loops. Add contact sensing if pressure alone cannot identify secure grasp.

**中文。** 學生可把二指氣動抓手安裝在剛性 3R 手臂上；這是建議的實驗，不宣稱為已部署系統。先定義物件質量、容許接觸力、工作空間與安全壓力，再製作可拆支架、量測腔壓，並以不同形狀物件測試抓取成功率。手臂位姿與抓手壓力分開閉迴路。若壓力不足以判斷是否抓穩，便加入接觸感測。

## 10SL — Ten worked self-learning problems

Each item gives a numeric result and a runnable Python calculation. The calculations use idealized assumptions stated in the question; they are not actuator safety certifications.

### SL1. Cantilever compliance

Given \(L=0.05\) m, \(E=100000\) Pa, \(b=0.01\) m, \(h=0.005\) m, calculate small-deflection compliance \(C=4L^3/(Ebh^3)\). **Answer: 2.0 m/N.** A large predicted deflection invalidates the linear approximation.

```python
L, E, b, h = 0.05, 100_000, 0.01, 0.005
C = 4 * L**3 / (E * b * h**3)
print(f"{C:.2f} m/N")
```

### SL2. Neo-Hookean nominal stress

Use \(P=\mu(\lambda-\lambda^{-2})\), \(\mu=30\) kPa, \(\lambda=1.5\). **Answer: 35.0 kPa.**

```python
mu_kpa, stretch = 30.0, 1.5
stress_kpa = mu_kpa * (stretch - stretch**-2)
print(f"{stress_kpa:.1f} kPa")
```

### SL3. PCC tip coordinates

A planar section has \(\kappa=2\,\mathrm{m}^{-1}\), \(L=0.30\) m. **Answer:** \(\alpha=0.6\) rad, \(x\approx0.0873\) m, \(z\approx0.2823\) m.

```python
import math
kappa, L = 2.0, 0.30
alpha = kappa * L
x = (1 - math.cos(alpha)) / kappa
z = math.sin(alpha) / kappa
print(f"alpha={alpha:.3f} rad, x={x:.4f} m, z={z:.4f} m")
```

### SL4. Ideal DEA Maxwell pressure

For \(V=2000\) V, \(t=50\,\mu\mathrm m\), and \(\epsilon_r=3.0\), calculate \(p=\epsilon_0\epsilon_r(V/t)^2\). **Answer: about 42.5 kPa.**

```python
epsilon0, epsilon_r = 8.854e-12, 3.0
V, thickness = 2000.0, 50e-6
p_pa = epsilon0 * epsilon_r * (V / thickness)**2
print(f"{p_pa / 1000:.1f} kPa")
```

### SL5. Pressure-to-angle interpolation

A measured calibration has \((P,\theta)=(0,0°),(20,35°),(40,70°)\), with pressure in kPa. Estimate angle at 30 kPa by linear interpolation. **Answer: 52.5°.** This is interpolation of the stated calibration only.

```python
P0, theta0, P1, theta1, target = 20.0, 35.0, 40.0, 70.0, 30.0
theta = theta0 + (target - P0) * (theta1 - theta0) / (P1 - P0)
print(f"{theta:.1f} degrees")
```

### SL6. First-order pneumatic fill time

A 2 mL chamber receives 1 L/min flow. Under an ideal constant volumetric-flow assumption, \(t=V/Q\). **Answer: 0.12 s.** Actual response includes compressibility, tubing, valve, and pressure effects.

```python
volume_l, flow_l_min = 0.002, 1.0
fill_s = volume_l / (flow_l_min / 60)
print(f"{fill_s:.2f} s")
```

### SL7. Pressure-loop proportional output

Target pressure is 40 kPa, measured pressure 32 kPa, and \(K_p=0.05\) output units/kPa. For proportional-only control, **u = 0.40 output units** before saturation.

```python
setpoint, measured, kp = 40.0, 32.0, 0.05
u = kp * (setpoint - measured)
print(f"{u:.2f} output units")
```

### SL8. Strain from marker spacing

Two markers move from 20 mm separation to 23 mm. Engineering strain \(\epsilon=(l-l_0)/l_0\). **Answer: 0.15, or 15%.**

```python
initial_mm, final_mm = 20.0, 23.0
strain = (final_mm - initial_mm) / initial_mm
print(f"{strain:.2%}")
```

### SL9. Cantilever scaling when thickness changes

For equal material and width, compliance scales as \(h^{-3}\). Reducing thickness from 5 mm to 4 mm changes compliance by factor \((5/4)^3\). **Answer: 1.953× increase.**

```python
h_old, h_new = 5.0, 4.0
factor = (h_old / h_new)**3
print(f"{factor:.3f}x")
```

### SL10. Ideal thin-wall hoop-stress estimate

A cylindrical chamber has pressure 50 kPa, inner radius 2.5 mm, wall 1.5 mm. Thin-wall estimate \(\sigma_\theta=pr/t\) gives **83.3 kPa**. This is not a burst-pressure or safety-factor certification; molded cavities are not ideal thin-wall cylinders.

```python
pressure_pa, radius_m, wall_m = 50_000.0, 0.0025, 0.0015
hoop_pa = pressure_pa * radius_m / wall_m
print(f"{hoop_pa / 1000:.1f} kPa")
```

## 5MR — Five course-specific diagrams

### MR1. From task requirements to model choice

```mermaid
flowchart TD
    A[Define object and task] --> B[Measure deformation and load]
    B --> C{Nearly rigid motion?}
    C -->|Yes| D[Use rigid-link kinematics]
    C -->|No| E{Sections look like circular arcs?}
    E -->|Yes| F[Fit PCC model]
    E -->|No| G[Use Cosserat rod or FEM]
    F --> H[Validate against measured centerline]
    G --> H
    D --> I[Check task error and safety]
    H --> I
```

### MR2. Pneumatic grasp sequence with a safe abort

```mermaid
stateDiagram-v2
    [*] --> Inspect
    Inspect --> Approach: hardware and relief valve checked
    Approach --> Contact: contact estimate valid
    Contact --> RampPressure: object inside workspace
    RampPressure --> Hold: pressure and contact stable
    Hold --> Release: release command
    Hold --> RampPressure: slip detected and safe margin remains
    RampPressure --> Abort: leak or pressure limit reached
    Inspect --> Abort: failed inspection
    Approach --> Abort: unexpected collision
    Abort --> Vent: isolate supply
    Release --> Vent
    Vent --> [*]
    Abort --> [*]: actuator depressurized
```

### MR3. Coupled actuator, body, and sensor classes

```mermaid
classDiagram
    class SoftManipulator {
      +shape_estimate
      +task_state
      +update_estimate()
    }
    class ElastomerBody {
      +geometry
      +constitutive_parameters
      +deform(load)
    }
    class Actuator {
      <<interface>>
      +command(input)
    }
    class PneumaticNetwork {
      +chamber_pressure
      +set_pressure(target)
    }
    class DielectricElastomer {
      +electric_field
      +set_voltage(target)
    }
    class Sensor {
      <<interface>>
      +measure()
    }
    class CameraTracker {
      +marker_positions
    }
    class PressureSensor {
      +pressure_kpa
    }
    SoftManipulator *-- ElastomerBody
    SoftManipulator o-- Actuator
    SoftManipulator o-- Sensor
    Actuator <|.. PneumaticNetwork
    Actuator <|.. DielectricElastomer
    Sensor <|.. CameraTracker
    Sensor <|.. PressureSensor
```

### MR4. Experimental data entities for actuator characterization

```mermaid
erDiagram
    SPECIMEN ||--o{ RUN : tested_in
    RUN ||--|{ SAMPLE : records
    SPECIMEN {
      string specimen_id PK
      string material_batch
      float wall_thickness_mm
      date fabrication_date
    }
    RUN {
      string run_id PK
      string specimen_id FK
      string loading_direction
      float temperature_c
      float pressure_limit_kpa
    }
    SAMPLE {
      int sample_id PK
      string run_id FK
      float time_s
      float pressure_kpa
      float tip_x_mm
      float tip_z_mm
      float force_n
    }
```

### MR5. Closed-loop pneumatic actuation signal flow

```mermaid
sequenceDiagram
    participant Ref as Task reference
    participant C as Controller
    participant V as Valve
    participant A as Soft actuator
    participant S as Pressure and shape sensors
    Ref->>C: Desired pressure and pose
    C->>C: Compute bounded command
    C->>V: Valve command
    V->>A: Change chamber pressure
    A->>A: Deform under load
    A->>S: Physical pressure and shape
    S-->>C: Measured state
    C->>C: Estimate error and check limits
    alt Within operating envelope
        C->>V: Updated command
    else Limit, leak, or sensor fault
        C->>V: Close supply and vent safely
    end
```

## References

[1]: https://www.nature.com/articles/nature14543 "Design, fabrication and control of soft robots"
[2]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering course information"
[3]: https://doi.org/10.1098/rspa.1972.0026 "Large deformation isotropic elasticity: on the correlation of theory and experiment for incompressible rubberlike solids"
[4]: https://doi.org/10.1007/978-3-7091-2736-0 "非線性固體力學基礎與材料模型"
[5]: https://doi.org/10.1002/anie.201000961 "Soft robotics for chemists"
[6]: https://doi.org/10.1126/science.287.5454.836 "High-speed electrically actuated elastomers with strain greater than 100%"
[7]: https://journals.sagepub.com/doi/10.1177/0278364910368147 "Design and kinematic modeling of constant curvature continuum robots"
[8]: https://doi.org/10.1089/soro.2014.0017 "The soft robotics toolkit: shared resources for research and design"
[9]: https://doi.org/10.1109/TRO.2011.2160469 "Statics and dynamics of continuum robots with general tendon routing and external loading"
[10]: https://doi.org/10.1089/soro.2017.0007 "Control strategies for soft robotic manipulators: a survey"
