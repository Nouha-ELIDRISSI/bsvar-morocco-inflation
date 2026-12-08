# 🇲🇦 Drivers of Inflation in Morocco — Bayesian Structural VAR (BSVAR)

**Keywords:** `BSVAR` · `Inflation` · `Monetary Policy` · `Climate Shocks` · `Bayesian Econometrics` · `Gibbs Sampler` · `Sign Restrictions` · `Morocco`

---

## 📌 Project Overview

Conducted as part of my engineering curriculum at **INSEA** (*Applied Economics, Statistics & Big Data*), this project provides an econometric framework to quantify the structural drivers of inflation in Morocco between **2017 and 2026**.

The core objective is to disentangle inflation driven by **climate shocks** (water stress and severe droughts) from **demand shocks** and **monetary policy transmission**. To achieve robust causal identification without relying on restrictive recursive assumptions (Cholesky), the model implements a **Bayesian Structural Vector Autoregression (BSVAR)** identified via **sign restrictions**.

---

## 🔬 Methodology

* **Model Specification:** Bayesian $\text{VAR}(2)$ with a **Minnesota prior** to address over-parameterization and improve out-of-sample precision.
* **Variables (5-variable system):**
  1. **Precipitation** (Climate / Water stress proxy)
  2. **Consumer Price Index (CPI)** (Headline Inflation)
  3. **Interbank Weighted Average Rate (TMP)** (Monetary policy instrument)
  4. **Industrial Production Index (IPI)** (Real economic activity)
  5. **Real Effective Exchange Rate (REER)** (External competitiveness)
* **Sample:** Monthly data, **January 2017 – April 2026** ($T = 112$ observations).
* **Bayesian Inference:** **Gibbs Sampler** ($2,000$ posterior draws, with $500$ burn-in iterations discarded).
* **Identification Strategy:**
  * **Sign Restrictions (Uhlig, 2005):** Structural shocks (*Climate, Aggregate Demand, Monetary Policy, Aggregate Supply, Exchange Rate*) are identified by imposing theory-consistent directional signs on impulse responses.
  * **Block Exogeneity Constraint:** Precipitation is treated as strictly exogenous—climate variables do not respond contemporaneously to domestic macroeconomic shocks.
* **Key Outputs:** Impulse Response Functions (**IRFs**), Forecast Error Variance Decomposition (**FEVD**), and Historical Decomposition (**HD**).

---

## 📊 Key Findings

* **Dominance of Climate Shocks:** Climate disruptions account for approximately **25.5%** of the long-run forecast error variance of inflation in Morocco.
* **Limited Reach of Monetary Policy:** Pure monetary policy shocks explain only **~18.4%** of long-term inflation variance.
* **Transmission Lag:** A contractionary monetary shock (rate hike) significantly reduces inflation, but operates with a **4-to-6-month lag**.
* **Policy Implication:** Monetary tightening alone is insufficient to curb supply-driven, climate-induced inflation. Fiscal buffers (targeted subsidies, strategic reserves) and structural investments (water resilience) are required as complementary levers.

---

## 🛠️ Installation & Usage

```bash
git clone [https://github.com/nouha15/bsvar-morocco-inflation.git](https://github.com/nouha15/bsvar-morocco-inflation.git)
cd bsvar-morocco-inflation
