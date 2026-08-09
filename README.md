# Coupon Incrementality of a Store-Wide Event (ITT + DiD + PSM)

**Question.** How much of the retailer's coupon discount spend drove genuinely new sales, versus subsidizing purchases loyal shoppers would have made anyway?

**Headline finding.** A store-wide coupon event (Campaign 13) drove **+$58.94** in incremental spend per treated household (95% CI +$32.46 to +$86.93, bootstrap), roughly **$14,853** total across 252 treated households. The coupon outlay behind it was only about $458, so the story here is incrementality, not waste.

**Method.** Intent-to-treat difference-in-differences: treatment is defined as *receiving* Campaign 13, not redeeming it, which avoids selecting on the shoppers most inclined to buy. Each treated household is compared against a matched control built by propensity-score matching on pre-period behavior; balance held after matching (pre-period spend gap closed from ~$182 to ~$1). Parallel trends held, and a placebo DiD on the pre-period alone came in at +$2.64 (near zero), the main defense of the design. Windows: 7 weeks pre, 7 weeks during; n = 500 (252 treated, 248 control).

**The reframe.** The original thesis was that a meaningful share of coupon discount was wasted on demand that would have happened anyway. The data disproved it. Campaign 13 covered ~97% of products, making it a store-wide event rather than targeted couponing, and total coupon cost was small to begin with. Of the ~$458 in discount, about **$361** subsidized existing demand, reported as two distinct, never-merged bands:

- Statistical (sampling) band: $315 to $405
- Sensitivity (targeting-assumption) band: $361 to $409

The point is not that waste was large; it is that there was very little discount to waste, and the event itself moved real money.

**Limitations.** Because 97% of products were covered, this measures event-level incrementality, not the effect of any single coupon (disclosed, not hidden). The control pool was small: 277 eligible controls before matching, 248 retained after requiring presence in both periods. About half the measured effect comes from a decline in the control group rather than a rise in treatment; the placebo DiD (+$2.64) shows the groups moved together pre-event, so the divergence begins at the event, not before. Segment-level differences were directional only (117-household demographic subset), not run as a matched DiD.

**Recommendation.** The measurable lever was the store-wide event, not coupon targeting; coupon spend was too small to be a meaningful waste-reduction opportunity. Effort is better spent measuring and scaling the event effect than trimming coupon discount waste. A controlled test that varies event discount depth would isolate whether the lift scales.

---

### Stack
DuckDB + Python/pandas (analysis) · Power BI (dashboard)

### Data
Dunnhumby "The Complete Journey" (US grocery, 2,500 households, 2 years). Not included in this repo due to size and licensing. Available at: https://www.dunnhumby.com/source-files/ or on Kaggle.

### Contents
- `Coupon_analysis.ipynb` — full analysis (cleaning, matching, DiD, placebo, waste bridge)
- `dashboard/` — Power BI dashboard screenshots
- `pbi_exports/` — CSV extracts feeding the dashboard

---

### Dashboard

**Headline results**

![Dashboard hero page](dashboard/hero.png)

**Parallel-trends check (credibility anchor)**

![Weekly treated vs control trends](dashboard/trends.png)
