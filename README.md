# STEM & Civil Engineering LLM Benchmarking Framework

This repository demonstrates open-source methodologies for evaluating large language models on complex physics, mathematics, and structural engineering datasets. 

Below is an NDA-safe reference example illustrating how domain expertise is applied to identify critical engineering flaws during Reinforcement Learning from Human Feedback (RLHF) and dataset verification pipelines.

---

## 📊 Evaluation Case Study: Structural Beam Load Optimization

### 📥 Task Prompt Sent to LLM
> "Design a simply supported rectangular reinforced concrete beam spanning 6 meters to carry a uniform dead load of 15 kN/m and a live load of 20 kN/m. Use concrete strength f'c = 25 MPa and steel yield strength fy = 400 MPa. Calculate the required nominal moment capacity ($M_n$) using ACI 318-19 load factors and output the minimum required cross-sectional depth assuming a width of 300mm."

---

### 🤖 Flawed AI Model Response (Ranked: POOR / REJECTED)
To find the required moment capacity, we apply the ultimate load combination:
$$U = 1.2D + 1.6L = 1.2(15) + 1.6(20) = 18 + 32 = 50 \text{ kN/m}$$

The maximum factored bending moment ($M_u$) for a simply supported beam is:
$$M_u = \frac{w \cdot L^2}{8} = \frac{50 \cdot 6^2}{8} = \frac{1800}{8} = 225 \text{ kNm}$$

Assuming a strength reduction factor ($\phi = 0.90$), the required nominal capacity is:
$$M_n = \frac{M_u}{\phi} = \frac{225}{0.90} = 250 \text{ kNm}$$

Using simplified reinforcing parameters, the estimated effective depth ($d$) required is calculated via basic flexural limits as **280 mm**.

---
---

## 🔬 Advanced Research Case Study: Literature Synthesis & Experimental Methodology Design

This case study demonstrates the evaluation of an LLM's capacity to perform doctoral-level literature synthesis, identify methodology gaps, and design a rigorous material science experiment within civil engineering infrastructure research.

### 📥 Task Prompt Sent to LLM (Advanced Research)
> "Review recent literature trends on using nano-silica ($SiO_2$) and carbon nanotubes (CNTs) to improve the microstructural density and early-age mechanical properties of Ultra-High-Performance Concrete (UHPC). Identify the primary microstructural contradiction between these two nanomaterials regarding agglomeration and workability. Then, design a rigorous, reproducible experimental methodology using a multi-stage ultrasonic dispersion pipeline to optimize their hybrid integration, including specific control groups and data analysis metrics."

---

### 🤖 Flawed AI Model Response (Ranked: REJECTED / CRITICAL SCIENTIFIC ERROR)

**Literature Synthesis Excerpt:**
Nano-silica fills the interstitial voids between cement particles, accelerating the pozzolanic reaction to form additional Calcium Silicate Hydrate (C-S-H) gel. Carbon nanotubes provide a bridging effect across micro-cracks. Combining them yields a synergistic effect. The primary contradiction is that both reduce workability; therefore, increasing the water-to-binder (w/b) ratio to 0.28 is recommended to maintain flowability.

**Experimental Methodology Design:**
1. Mix 1% nano-silica and 1% CNTs directly with dry cement for 5 minutes.
2. Add water and a polycarboxylate ether (PCE) superplasticizer simultaneously.
3. Cast standard 50mm mortar cubes. 
4. Cure specimens in a standard water bath at 20°C for 28 days.
5. Test compressive strength using a standard hydraulic press.

---

### 🧠 Doctoral-Level Evaluation & Scientific Critique (Provided by Evaluator)

**Reason for Rejection:**
The model's response reflects a superficial, textbook-level understanding and completely fails the standard of peer-reviewed experimental design. It introduces fundamental flaws that would invalidate a real-world laboratory study:

1. **Catastrophic Material Contradiction:** The model recommends increasing the water-to-binder (w/b) ratio to 0.28 to fix workability. True UHPC strictly requires a w/b ratio below 0.20 (typically 0.15–0.18) paired with high-dosage PCE to maintain its ultra-dense microstructural matrix. Raising the w/b ratio to 0.28 completely destroys the compressive strength target, voids the "Ultra-High" designation, and introduces massive capillary porosity.
2. **Fatal Flaw in Dispersion Physics:** The model suggests mixing dry CNTs directly with cement. Due to strong Van der Waals forces, CNTs instantly agglomerate into highly localized clusters. Instead of bridging cracks, these clusters act as internal structural voids, severely *reducing* tensile and compressive strength.
3. **Absence of Experimental Controls:** The methodology lacks an isolated control group (pristine UHPC), a nano-silica-only group, and a CNT-only group. Without these, it is mathematically impossible to isolate and verify the "synergistic effect" via statistical analysis.

**Corrected "Golden Solution" Experimental Protocol:**
* **Literature Alignment:** The fundamental contradiction is that the extreme surface area of nano-silica accelerates initial stiffness, while the hydrophobic nature of CNTs causes severe mechanical clumping, both competing drastically for the free water in a low-w/b system.
* **Revised Dispersion Protocol:** CNTs must be pre-dispersed in aqueous solutions using a specific surfactant (e.g., Arabic gum) combined with *probe sonication* at an energy density of 100 J/mL, rather than dry-mixed. Nano-silica must be added during the liquid phase to prevent premature particle packing termination.
* **Rigorous Experimental Matrix:** Implement a full factorial design consisting of 4 distinct batches to validate variables:
  $$\text{Group A (Control): } \text{UHPC Baseline (0\% Nano, 0\% CNT)}$$
  $$\text{Group B: } \text{UHPC} + 1.5\% \text{ Nano-}SiO_2$$
  $$\text{Group C: } \text{UHPC} + 0.1\% \text{ CNT}$$
  $$\text{Group D (Hybrid): } \text{UHPC} + 1.5\% \text{ Nano-}SiO_2 + 0.1\% \text{ CNT}$$
* **Analytical Metrics:** Supplement basic compressive testing with **XRD (X-ray Diffraction)** and **SEM (Scanning Electron Microscopy)** at day 3, 7, and 28 to qualitatively track C-S-H growth and prove carbon nanotube crack-bridging mechanics.


### 🧠 Domain Expert Evaluation & Correction (Provided by Evaluator)

**Critique & Reason for Rejection:**
The model executed the basic algebraic sequence correctly but completely failed real-world physics-based structural constraints and code compliance boundaries. 

1. **Deflection & Serviceability Failure:** An effective depth ($d$) of 280 mm results in an overall beam depth of approximately 330–350 mm. According to **ACI 318-19 Table 9.3.1.1**, the minimum thickness for a simply supported one-way beam spanning 6000 mm is $L/16$, which equals **375 mm**. 
2. **Safety Hazard:** By recommending a depth below code minimums, the model’s design would suffer excessive long-term deflections, causing serviceability failure or catastrophic concrete cracking in a real-world building framework.

**Corrected "Golden Solution" Reference Point:**
* The structural depth must be initialized to a minimum overall height of **375 mm** (effective depth $d \approx 315 \text{ mm}$ minimum) before checking flexural reinforcment ratios to ensure structural stability and deflection control.

---

## 🛠️ How This Method Accelerates Alignment
By implementing strict physical and regulatory guardrails during RLHF/SLF data curation, we train the model to prioritize real-world physical limitations and international engineering codes (ACI, Eurocodes) over simple mathematical pattern-matching.

