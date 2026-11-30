# Findings the key does not place — the verdicts

**What was tested.** One prompt that reports the problems of six heuristics, A01 to A06, in one call. Each finding below names its heuristic; the key places it on no planted defect and no trap.

**What a verdict means.**

- `real defect` — the document has the problem the finding states, of one of the six kinds; the maintainer decides whether it joins the key.
- `trap` — the passages look like such a problem, but the document resolves it.
- `not a defect` — the document does not have the problem the finding states, of any of the six kinds.

Line numbers count from the first line after the case document's frontmatter.

**Status.** 0 of 1 items ruled.

## U-01 — run 3, case-001-en-travel-expenses, lines 23-23

Document: *Travel expenses* — `evals/_cases/case-001-en-travel-expenses/document.md`

**A03 — No role is named to pay for or check the receipt rule and meals are not covered if the trip has partial days**

The Organisation pays a fixed amount of 40 euros for each day of the trip, but the document does not say how a part day (the day of departure or return) is counted. A reader cannot tell what amount to pay for such days.

Quotes, in their lines:

- line 23, § Costs: «The Organisation pays a fixed amount of 40 euros for meals for each day of the trip.»

What the key holds on these lines:

- nothing

Verdict: 

Note: 
