---
title: "NASA Psyche Rover Mobility Prototype"
summary: "Designed, analyzed, and built a four-tracked articulated mobility system for a NASA Psyche asteroid surface exploration concept prototype."
date_range: "Fall 2024"
order: 1
featured: false
tags:
  - Robotics
  - SOLIDWORKS
  - FEA Simulation
  - Mechanical Design
  - Rapid Prototyping
hero_image: "/assets/images/PlaceHolder.jpeg"
github: "https://github.com/sbarne342/[FILE_NAME]"
demo: "https://youtube.com/..."
---

## Project Context & Mission Objective

Asteroid **16 Psyche** is a metal-rich body orbiting in the asteroid belt between Mars and Jupiter, with NASA's Psyche spacecraft launching on October 13, 2023 atop a SpaceX Falcon Heavy to study it from orbit starting in 2029. Future surface exploration concepts would need to navigate terrain hypothesized to include rocky and metallic regions, uneven surfaces, and high-relief craters under a very low gravitational acceleration of roughly $0.144\text{ m/s}^2$.

Working as part of a four-person capstone team in **EGR 402: Professional Design Project II** (with industry sponsorship/guidance from Cassie Bowman and ASU), our objective was to research, design, analyze, and build a mobility system prototype capable of elevating a tracked explorer chassis for obstacle clearance and climbing slopes of at least **$20^\circ\text{–}30^\circ$**.

---

## Mechanical & Electrical Architecture

To save development time while establishing a reliable base platform, we started with a **Lynxmotion A4WD3 Tracked Rover Kit** ($6.8\text{ kg}$ base kit mass) and expanded the architecture to four tracked subassemblies mounted on an articulated leg-and-spring suspension.

### Structural & Suspension Subsystems
* **Four-Leg Articulated Suspension:** Modeled four hollow legs in **SOLIDWORKS** angled at **$55^\circ$** to raise the main chassis away from surface obstacles and potential terrain hazards.
* **Torsion Spring Suspension:** Selected **27 in-lb** and **40 in-lb** stainless steel torsion springs positioned between the base frame and legs to provide compliant suspension travel.
* **Bearings & Axles:** Used **1.125" ID ball bearings** at key joints—on non-motorized track wheels to keep alignment, on motor mounting plates to allow free rotation and surface adaptation, and at upper leg pivots to reduce sliding friction—paired with stainless steel pipe axles (**8"** pipes connecting track subassemblies to legs, and **14"** pipes connecting legs across the base frame).
* **Laser-Cut Mounts:** Designed custom mounting plates (including a $76.20\text{ mm} \times 220\text{ mm}$ hole-center layout with a $\varnothing 53.975\text{ mm}$ bearing bore and motor mount pattern) and laser-cut them from **1/4" plywood** at the Polytechnic Innovation Hub after finding steel machining too time- and skill-intensive for the schedule.

### Electrical & Drive Subsystem
* **Motor Driver & Actuators:** Configured a **Sabertooth Dual 12A Motor Driver** capable of handling up to eight motors on a shared signal to support expanding the drive configuration and planetary geared DC motors.
* **Control & Power:** Integrated a LiPo DC battery pack, **PPM receiver**, and **8-channel remote controller**, calibrating motor response and verifying electrical integration through iterative bench and assembly testing.

---

## Engineering Analysis & Simulation

Before and during hardware assembly, we used analytical mechanics and **SOLIDWORKS Simulation** to bound operating limits and evaluate spring behavior.

### Traction & Maximum Acceleration
Doubling the $6.8\text{ kg}$ kit mass to **$13.6\text{ kg}$** to account for added treads and custom hardware, we evaluated normal force and traction under Psyche gravity ($g = 0.144\text{ m/s}^2$) across four candidate friction coefficients ($\mu_1 = 1.5$, $\mu_2 = 0.6$, $\mu_3 = 1.0$, and $\mu_4 = 4.0$):

* **Flat-ground traction force ($0^\circ$ slope):** $F_f = \mu \cdot m \cdot g \cdot \cos\theta = 1.9584\text{ N} \cdot \mu$, yielding friction forces from **$1.175\text{ N}$** ($\mu = 0.6$) up to **$7.834\text{ N}$** ($\mu = 4.0$).
* **Maximum safe acceleration ($a_{\max} = F_f / m$):** Ranged from **$0.0864\text{ m/s}^2$** to **$0.567\text{ m/s}^2$**. Keeping acceleration bounded protects tread traction and reduces collision risk—especially critical given deep-space communication delays between Earth and Psyche that favor sequenced, deliberate commands over rapid maneuvers.

### Slope-Climbing Analysis
From a free-body diagram on an inclined plane of angle $\theta$, avoiding slip requires $\mu \cdot m \cdot g \cdot \cos\theta < m \cdot g \cdot \sin\theta$, or $\mu < \tan\theta$:

| Friction Coefficient ($\mu$)   | Surface Reference Case   | Max Slope Angle ($\theta$)   |
| :-----:   | :-----:   | :-----:   |
| $0.6$   | Rubber / concrete reference   | $30.96^\circ$   |
| $1.0$   | Solid / rubber lower bound   | $45.00^\circ$   |
| $1.5$   | Rough surface reference   | $56.31^\circ$   |
| $4.0$   | Solid / rubber upper bound   | $75.97^\circ$   |

Across every friction case, the theoretical incline limit exceeds our **$20^\circ\text{–}30^\circ$** target slope requirement.

### SOLIDWORKS Static Spring Simulations
We ran static displacement and von Mises stress studies in **SOLIDWORKS** on **27 in-lb** and **40 in-lb** stainless steel torsion springs (fixing one arm and applying load to simulate leg articulation):

* **27 in-lb Spring:** Predicted **$4.581\text{ in}$** maximum displacement with stress concentrated near the coil/arm transition.
* **40 in-lb Spring:** Predicted **$4.338\text{ in}$** maximum displacement with stress concentrated along the coil windings.

Both springs showed large deflections under load, and approximate material selection in simulation foreshadowed real-world compliance challenges once assembled under Earth's gravity.

---

## Fabrication, Testing & Challenges

### Manufacturing & Assembly Hurdles
* **3D Printing & Tolerances:** Initial ABS print quotes for full-length legs exceeded budget and size constraints, so we split the legs into two pieces and printed them in **PLA** using student printers—encountering print failures, printer queue bottlenecks, and tight fit tolerances that required sanding alignment pegs, bearing seats, and spring pockets.
* **Adhesives & Mounting Workarounds:** Spring pockets were too small for clamps during curing, so we drilled side holes and used zip ties while curing glue, and used a Dremel and drilled holes on side panels for axle and spring clearance. Early hot glue joints failed and were reinforced/reworked with stronger adhesives, and when the **27 in-lb** springs could not support the assembled weight upright on Earth, we mechanically screwed the legs to the side panels at a **$45^\circ$** angle to prepare for the showcase.
* **Axle Sizing:** Switched from misaligned PVC pipe trials to cut-to-fit stainless steel pipe axles for cleaner bearing fitment.

### Testing & Showcase Outcomes
* **Electrical & Mobility Results:** Bench and post-assembly electrical tests confirmed proper motor and controller operation, and the prototype achieved **forward and backward movement**, meeting two core mobility criteria and finishing **&#36;1,859.59 under its &#36;4,000 budget** (&#36;2,140.41 spent).
* **Limitations & Unmet Terrain Tests:** Because assembly and structural rework consumed schedule time leading up to the December Innovation Showcase, the rover operated at low speed with mechanically fastened legs and was **not tested on simulated rocky/cratered Psyche terrain** or low-gravity rigs.

---

## Key Engineering Takeaways

1. **Test under representative loads early:** A spring and joint design sized for $0.144\text{ m/s}^2$ Psyche gravity behaves drastically differently under $9.81\text{ m/s}^2$ Earth gravity—so prototype validation needs realistic load assumptions or gravity-offload fixtures earlier in the schedule.
2. **Design for manufacturability and tolerances:** Split 3D-printed parts need built-in dimensional clearances, mechanical fastening options (rather than relying solely on adhesives or clamps in tight spaces), and realistic contingency time for fabrication bottlenecks.
3. **Budget and schedule discipline:** Staying well under budget does not offset lost testing time if fabrication and rework run late—locking in materials and starting assembly earlier is essential before a showcase deadline.
