---
name: hotel-rate-optimizer
description: Prepare and explain provisional hotel rate recommendations from normalized booking and inventory exports, with offline human review and approved-only CSV outputs.
---
# Hotel rate review

Use for daily rate guidance over an explicit date range. Give the assistant access to the whole repository, including shared resources and scripts.

Read `../../HOW_TO_USE_THIS_TOOLKIT.md` for the operating path, `../../REVIEW_WORKFLOW.md` for the current engine and `../../DATA_AND_PUBLISHING.md` for mappings and approved exports. The engine is `../../scripts/review_engine.py`; current input schemas are in `../../shared/schemas/`.

1. Confirm the property, timezone, currency, analysis timestamp, date range, room types, rate plans, guardrails and approval owner.
2. Import authorized exports with checked reusable mappings. Exclude guest/employee personal information and credentials. Require reservation, inventory, property and currency consistency. Competitor exports are optional, separate evidence.
3. Run `data_workflow.py analyze` on normalized imports, or `review_engine.py` on an assembled input. Preserve the original evidence and analysis.
4. Present a decision record for each recommendation alongside the summary and editable workbook/CSV. Keep the original analysis unchanged. Forecast confidence stays `provisional` or `insufficient`. Empirical sellout frequency is uncalibrated. Explain the configured rule and any guardrail that bounds the rate.
5. Record explicit human decisions in JSON and export approved rates using the documented commands. Transfer spreadsheet decisions explicitly.
6. Require separate authorization and verified destination mappings before operational action. The toolkit cannot write to live PMS systems. The standard CSV is not a verified PMS upload.

Low current occupancy alone must not justify a discount. Do not introduce undocumented multipliers, invent demand or market observations, or claim accuracy, optimal pricing or revenue uplift. Missing competitors do not lower model confidence. Record audit evidence using `../../shared/methodology/evidence-rules.md` and apply `../../shared/workflows/human-review.md`.

## Choose the proposed action

- **Increase** or **decrease** when the verified selling rate, material evidence and configured rules support a change. Explain why the amount is justified and why leaving the rate unchanged is less suitable.
- **Hold** when the selling rate is verified and the evidence supports leaving it unchanged. Explain why a change is unwarranted. An unchanged engine amount alone does not establish a hold.
- **Defer** when a material input must be verified before deciding. A stale or missing selling rate always requires defer. Mark the current selling rate as unverified, and give the reviewer a specific check. For a rate check, request a fresh authorized selling-rate export for the same property, stay date, room type and rate plan, with currency and observation time. Keep any configured reference separate. Leave the proposed rate and change amount or percentage blank. Exclude the row from approved-rate export and publication guidance until verification and a new review.

These actions belong in the decision record. The human decision values remain `approve`, `modify`, `reject` and `defer`. Record a hold as a no-change decision in the review notes. If the reviewer declines a proposed change in order to hold, use `reject` and explain why. Record a human decision to defer with `defer` and the check needed. Leave hold and defer out of rate exports. An approved rate requires an explicit human decision. Rate approval does not authorize publication.

## Decision record

Keep the record short and link it to the recommendation ID. Include:

- **Stay** — Property, stay date, room type and rate plan.
- **Observed selling rate** — Amount, currency, source and observation time with UTC offset. If unverified, state why. Label any previous observation as stale if it falls outside the freshness limit in the [review workflow](../../REVIEW_WORKFLOW.md).
- **Configured reference** — Label the configured default separately when relevant. It is a calculation input. A result based on it is for analysis only when the selling rate is unverified.
- **Proposed action and rate** — State increase, decrease, hold or defer. Give the rate when supported and explain why. Show the approved rate separately if an identified human has approved or modified the proposal. Otherwise, leave the approved rate blank.
- **Options compared** — Explain why hold was chosen or passed over. If the selling rate is unverified, state that hold cannot be assessed. Compare one other feasible option if the evidence supports it. Omit unsupported demand and financial estimates. Avoid implying more forecast precision than the evidence supports.
- **Evidence and gaps** — Cite the source and timing of the facts that matter, any provisional scenario and sample size used, applicable guardrails and any material gaps. Preserve the engine's confidence label.
- **What would change the decision** — Name the evidence to check and say how it could change the action or rate. For defer, specify what the reviewer needs to verify before rerunning the review.

### Fictional example

- **Stay** — Alder Ferry Inn, June 18, 2027, Queen, Flexible BAR.
- **Observed selling rate** — USD 160, from the hotel's published-rate export, June 15, 2027 at 08:00 −07:00.
- **Configured reference** — USD 150 default. The rule uses the verified USD 160 for this stay.
- **Proposed action and rate** — Increase to USD 176. The provisional scenario reached the configured compression trigger, so the rule applies the 10% increase within the USD 130–180 bounds. Approved rate is blank (pending review).
- **Options compared** — Holding at USD 160 leaves the rate unchanged despite the compression signal. A smaller increase to USD 168 stays within the guardrails and moves the rate less. The evidence does not show how guests would respond to either increase.
- **Evidence and gaps** — June 15, 08:00 −07:00 booking and inventory exports show 9 of 12 rooms booked. Three of five comparable-date pickup scenarios fill the room type, above the configured 50% trigger. Confidence is `provisional`. The sample is small and local event demand has not been verified.
- **What would change the decision** — Rerun after a fresh booking and inventory export. If cancellations bring the scenario frequency below the configured trigger, reassess whether to hold using the refreshed evidence and verified selling rate.
