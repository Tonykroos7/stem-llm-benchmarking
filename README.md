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

