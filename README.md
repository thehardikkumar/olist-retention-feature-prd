# Olist Retention Feature PRD

A product requirements project built from my Olist e-commerce analysis. It proposes a proactive late-delivery alert and a targeted coupon to improve repeat purchase.

**Note:** simulated business scenario. All numbers come from my analysis in [olist-ecommerce-analytics](https://github.com/thehardikkumar/olist-ecommerce-analytics). Coupon lift is an assumption to be validated with an A/B test.

## Business impact (base case)
Late-first customers' repeat rate could rise from 2.53% to about 3.7%, with a positive net benefit; the result is very sensitive to the coupon lift assumption.

## Contents
- `docs/PRD.md`: full PRD (problem, stakeholders, scope, 10 user stories, metrics, A/B test plan, risks)
- `impact_model.xlsx`: impact model with 3 scenarios and sensitivity
- `diagrams/`: As-Is and To-Be process flows (coming)
- `wireframes/`: app screens (coming)

## Key insight
Late orders score 2.27 vs 4.29 on time, and only 3.00% of customers buy again. Late delivery lowers repeat only slightly (2.53% vs 3.03%), so the plan pairs an alert with a small targeted coupon and tests it before launch.
