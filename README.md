# Retail Commercial Analytics

Applied analytics projects supporting commercial decisions across CRM targeting, sales growth diagnostics, marketing spend, and inventory replenishment.

---

## CRM

### [CRM Customer Intelligence & Campaign Effectiveness](%5BCRM%5D%20Customer%20Intelligence%20and%20Campaign%20Effectiveness.ipynb)
**Question:** How healthy is our customer base, and which segments respond best to campaigns?

**What we do:** Segment customers by value and activity, diagnose retention risks, and evaluate historical campaign response across segments.

**Methods:** RFM segmentation, customer cohort & campaign analysis

### [BOGO Offer Targeting](%5BCRM%5D%20Who%20Should%20Get%20the%20BOGO%20Offer%20to%20Maximize%20Incremental%20Profit%3F.ipynb)
**Question:** Who should receive a Buy-One-Get-One offer to maximize incremental profit?

**What we do:** Estimate how much the offer changes each customer's probability of buying, then compare targeting strategies by net profit.

**Methods:** Uplift modeling (CausalForestDML), CRM targeting rules

---

## Growth

### [Retail Sales Growth Drivers](%5BGrowth%5D%20What%20Really%20Drove%20Retail%20Sales%20Growth%3F.ipynb)
**Question:** What really drove the growth in retail sales?

**What we do:** Identify when sales shifted, separate transaction volume from basket size, and quantify the impact of promotions, holidays, and other drivers.

**Methods:** Trend analysis, regression, causal attribution (DoWhy)

---

## Marketing

### [Marketing Mix Modeling](%5BMarketing%5D%20Marketing%20Mix%20Modeling%20-%20LightweightMMM.ipynb)
**Question:** How should we allocate the media budget across channels?

**What we do:** Model how spend on each channel relates to sales over time, then simulate an optimized budget split.

**Methods:** Bayesian marketing mix modeling (LightweightMMM), budget optimization

### [Multi-Touch Attribution](%5BMarketing%5D%20Multi-Touch%20Attribution.ipynb)
**Question:** Which customer touchpoints deserve credit for a conversion?

**What we do:** Build customer journeys and compare how different rules and models distribute credit across channels.

**Methods:** Rule-based attribution, Shapley value, Markov chain

### [Comparing Causal Methods for Uplift](%5BMarketing%5D%20Which%20Causal%20Method%20Works%20Best%20for%20Measuring%20Uplift%3F.ipynb)
**Question:** Which method measures a campaign's incremental sales most accurately?

**What we do:** Simulate established products, new products, and irregular sales, then benchmark each method against the known true uplift.

**Methods:** Matching, difference-in-differences, X-Learner, DR-Learner

### [In-Store Media Effectiveness](%5BMarketing%5D%20Which%20In-Store%20Media%20Drives%20Sales%20Uplift%3F.ipynb)
**Question:** Which in-store media drives additional sales, and in which stores?

**What we do:** Compare media stores with matched control stores, weigh incremental revenue against media cost, and identify store traits linked to stronger lift.

**Methods:** Propensity score matching, regression

---

## Replenishment

### [Retail Demand Forecasting for Replenishment Planning](%5BReplenish%5D%20Predicting%20Retail%20Demand%20for%20Replenishment%20Planning.ipynb)
**Question:** How much inventory do we need to meet upcoming demand without overstocking?

**What we do:** Forecast retail demand across time horizons to support stock replenishment and reduce stockout risk.

**Methods:** Time series forecasting, demand modeling

---
*Work in progress: new analyses will be added.*
