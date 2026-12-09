# PRD: Proactive Late-Delivery Alert and Targeted Coupon

**Author:** Hardik Kumar  |  **Data source:** Olist Brazilian E-Commerce dataset (my analysis, see `olist-ecommerce-analytics`)  |  **Status:** Draft (simulated business scenario)

## 1. Background
My Olist analysis (about 98K orders, Jan 2017 to Aug 2018) found:
- Late orders average a review score of 2.27, against 4.29 for on-time orders. Orders more than 7 days late score 1.70.
- Only 3.00% of customers (2,801 of 93,358) buy again.
- Repeat rate is 2.53% after a late first order and 3.03% after an on-time one (difference about 0.5 percentage points).

## 2. Problem statement
Customers whose orders arrive late are not told in advance, and they rate the experience very low (2.27 vs 4.29). They also repeat slightly less (2.53% vs 3.03%). Because repeat purchase is only 3% overall, the platform is paying to acquire customers who rarely return. About 6,400 customers had a late first order in the period. We need a way to warn them early and give them a reason to return, without spending more on coupons than the extra orders earn.

## 3. Goals and non-goals
**Goals**
1. Raise the average review score of late orders.
2. Raise the repeat rate of late-first customers (baseline 2.53%).
3. Keep coupon cost below the revenue from the extra repeat orders.

**Non-goals**
- Changing carriers or delivery routes.
- Rebuilding the app or the review system.
- A machine-learning delay model (possible phase 2).
- Coupons for all customers (the model shows this loses money).

## 4. Stakeholders
| Stakeholder | Interest | Involvement |
|---|---|---|
| Customer | Knowing the real arrival date | Receives alert and coupon |
| Logistics partner | Meeting delivery targets | Shares tracking data |
| Seller | Protecting ratings and sales | Informed of the rule |
| Customer support | Fewer angry tickets | Handles replies |
| Product manager | Repeat rate, review score | Owns feature and metrics |
| Finance | Coupon cost and margin | Approves coupon budget |
| Data/Engineering | Feasible delay rule | Builds alert pipeline |

## 5. Scope
**In scope:** delay flag rule, alert message (app/email), coupon for late-first customers, tracking dashboard.
**Out of scope:** carrier changes, refund policy, ML prediction, coupons for on-time customers.

## 6. User stories
| ID | As a... | I want... | So that... | Acceptance criteria |
|---|---|---|---|---|
| US1 | customer | an alert 2 days before a likely delay | I can plan around it | 1) Alert sent 2 days before the estimated date. 2) Shows the revised date. 3) Sent once per order. |
| US2 | customer | to see the revised delivery date in order tracking | I do not have to contact support | 1) Tracking page shows new date. 2) Old date shown struck through. 3) Updates within 1 hour of the flag. |
| US3 | customer | a coupon valid for 7 days after a late delivery | I feel the delay was acknowledged | 1) Coupon issued only to late orders. 2) Valid 7 days from delivery. 3) One coupon per customer. |
| US4 | customer | to opt out of delay alerts | I control notifications | 1) Opt-out setting exists. 2) Opted-out customers get no alerts. 3) Coupon still applies. |
| US5 | customer support agent | to see which orders were flagged as late | I can answer questions quickly | 1) Flag visible in the order view. 2) Alert text visible. 3) Coupon status visible. |
| US6 | product manager | a dashboard of repeat rate and review score for alerted vs non-alerted orders | I can judge whether the feature works | 1) Both metrics shown by week. 2) Control and treatment groups separated. 3) Refreshes daily. |
| US7 | finance analyst | a cap on total coupon spend | cost cannot exceed budget | 1) Budget cap configurable. 2) Coupons stop at the cap. 3) Weekly spend report. |
| US8 | data engineer | a simple rule to flag late-risk orders | the feature can launch fast | 1) Rule uses tracking status and estimated date. 2) Precision reviewed weekly. 3) Rule is documented. |
| US9 | seller | to be told when my order is flagged | I can fix the shipment | 1) Seller gets a notice. 2) Notice shows the order and the reason. 3) Alert to customer is not worded as seller fault. |
| US10 | analyst | the A/B test groups stored with each order | I can measure the effect | 1) Group stored per order. 2) Randomised 50/50. 3) Assignment cannot change later. |

## 7. Success metrics and guardrails
| Metric | Baseline | Target |
|---|---|---|
| Repeat rate, late-first customers | 2.53% | 3.5% (base case) |
| Avg review score, late orders | 2.27 | 2.7 or higher |
| Guardrail: coupon cost vs extra revenue | n/a | Net benefit above 0 |
| Guardrail: support tickets per 1,000 orders | to measure | No increase |

## 8. Assumptions and risks
**Assumptions**
- Alert effect is small, since the observed repeat gap is only 0.5 points (3.03% vs 2.53%).
- Coupon lift is an assumption to test. In `impact_model.xlsx` the base case is +1 point (net benefit about +943), the optimistic case is +2 points (net benefit about +9,675 in base-case settings). The result is very sensitive to this one number.
- Olist has no cost data, so revenue is not margin.

**Risks**
| Risk | Mitigation |
|---|---|
| False alarms | Start with a simple rule; review precision weekly |
| Coupon abuse | One per customer, 7-day expiry, budget cap |
| Support overload | FAQ and staged rollout |
| Seller pushback | Notify sellers; neutral wording |
| Correlation is not causation | Validate with the A/B test |

## 9. A/B test plan
- **Groups:** treatment (alert + coupon) vs control (nothing), randomised 50/50 among flagged orders.
- **Duration:** 4 to 6 weeks, or until the sample is large enough.
- **Primary metric:** 60-day repeat rate. **Secondary:** review score, coupon cost.
- **Decision rule:** launch if the repeat rate rises with p below 0.05 and net benefit is above 0.
- **Sample size:** to be calculated with an online calculator (baseline 2.53%, minimum detectable lift 1 point).

## 10. Open questions
1. What is the real coupon lift? (to be answered by the test)
2. How accurate can a simple delay rule be with the available tracking data?
3. Should on-time customers get a lighter retention message?
