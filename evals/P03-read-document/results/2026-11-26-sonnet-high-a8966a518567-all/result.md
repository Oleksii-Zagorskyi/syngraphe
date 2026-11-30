# prompts/P03-read-document/prompt-05.md — 2026-11-26

Prompt version `a8966a518567d6d5cb78b7a9605659a9d141260247deb6f1370346e4810ba240` · claude-sonnet-5-5 at effort `high` · 21 cases × 3 runs · the development set, scored as one report per case, against the key at commit 0bdd771 2026-11-26

| Run | Recall | Precision | Wrong / budget | Accepted | Trap | Withheld | Unruled | Labelled right | Cost |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0.746 (44/59) | 0.978–1.0 | 0–1 / 4.2 | 0 | 0 | 0 | 1 | 0.932 | $0.7819 |
| 2 | 0.881 (52/59) | 0.981–1.0 | 0–1 / 4.2 | 0 | 0 | 0 | 1 | 0.942 | $0.6545 |
| 3 | 0.864 (51/59) | 0.981–1.0 | 0–1 / 4.2 | 0 | 0 | 0 | 1 | 0.941 | $0.6486 |

Recall by heuristic, reported beside the total and not a gate:

- run 1: A01 1.0, A02 0.44, A03 0.64, A04 0.88, A05 0.73, A06 0.78
- run 2: A01 1.0, A02 0.67, A03 1.0, A04 0.88, A05 0.73, A06 1.0
- run 3: A01 1.0, A02 0.67, A03 0.91, A04 0.88, A05 0.73, A06 1.0

Precision is a range while findings the key does not place wait on a ruling (`review*.md`); a finding matches any planted defect its quotes overlap, whatever heuristic it names; a trap or a withheld quote counts as wrong.
