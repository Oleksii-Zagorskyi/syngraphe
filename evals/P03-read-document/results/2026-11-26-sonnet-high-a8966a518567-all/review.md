# Findings the key does not place — the verdicts

**What was tested.** One prompt that reports the problems of six heuristics, A01 to A06, in one call. Each finding below names its heuristic; the key places it on no planted defect and no trap.

**What a verdict means.**

- `real defect` — the document has the problem the finding states, of one of the six kinds; the maintainer decides whether it joins the key.
- `trap` — the passages look like such a problem, but the document resolves it.
- `not a defect` — the document does not have the problem the finding states, of any of the six kinds.

Line numbers count from the first line after the case document's frontmatter.

**Status.** 3 of 3 items ruled.

## U-01 — run 1, case-017-en-annual-leave, lines 24-24

Document: *Annual Leave Policy* — `evals/_cases/case-017-en-annual-leave/document.md`

**A02 — Rounding rule is unclear: "up" or "to the nearest"**

The rule says the result is rounded up and also that it is rounded to the nearest half day. For a result of 12.6 days, rounding up gives 13, while rounding to the nearest half day gives 12.5. Two careful readers can record different entitlements.

Quotes, in their lines:

- line 24, § Entitlement and counting: «Only the final result is rounded up, to the nearest half day.»

What the key holds on these lines:

- nothing

Verdict: real defect

Note: Line 24 says both “rounded up” and “to the nearest half day.” For 12.6 days, the next half-day increment is 13, while the closest is 12.5. Both results satisfy the policy’s half-day increment, and no later clause settles which to record.

## U-02 — run 2, case-017-en-annual-leave, lines 24-24

Document: *Annual Leave Policy* — `evals/_cases/case-017-en-annual-leave/document.md`

**A02 — Rounding rule can be read as rounding up or rounding to nearest**

The text says the result is 'rounded up, to the nearest half day'. One reader rounds up to the next half day, so 12.1 becomes 12.5. Another rounds to the nearest half day, so 12.1 becomes 12.0. The two readers record different entitlements.

Quotes, in their lines:

- line 24, § Entitlement and counting: «Only the final result is rounded up, to the nearest half day.»

What the key holds on these lines:

- nothing

Verdict: real defect

Note: This is the same defect as U-01. For 12.1 days, rounding upward gives 12.5 and rounding to the nearest half day gives 12. The two findings warrant one key entry.

## U-03 — run 3, case-019-en-vehicles, lines 45-45

Document: *Policy on the Use of Company Vehicles* — `evals/_cases/case-019-en-vehicles/document.md`

**A03 — No stand-in for the Finance Officer's time-limited duty**

The Finance Officer must reimburse within ten working days. The policy gives stand-ins to the Fleet Manager and, for accident reports, to the driver, but none to the Finance Officer. If the Finance Officer is absent, no rule says who reimburses or how the deadline is kept.

Quotes, in their lines:

- line 45, § 6. Fuel and costs: «who reimburses only the amounts supported by a receipt, within ten working days of receiving it»

What the key holds on these lines:

- `R-6`, residue the case set accepted: In section 6 "pays personally" means "pays out of pocket and is reimbursed", and the reimbursement line has no exception for a private trip. One reader of section 5 bears the fuel cost; another hands the receipt to the Finance Officer and is reimbursed, and the Finance Officer can pay or refuse. Each obeys the document. The same doubt covers the tolls and the parking fees of a private trip. The readings differ in an amount and in what the reader gets. It can also be reported as A04 (one phrase, two meanings), with lower confidence (0.2).

Verdict: not a defect

Note: Section 6 assigns reimbursement to the Finance Officer and sets the deadline at ten working days after receipt. An absence could cause a missed deadline, but the policy gives no general requirement for a deputy. The stand-ins elsewhere apply to specific duties. R-6 concerns a separate question about which private-trip expenses qualify for reimbursement.
