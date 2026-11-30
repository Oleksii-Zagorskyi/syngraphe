# prompts/P03-read-document/prompt-06.md — 2026-11-30

Prompt version `439dff913344a554d80f8d3887622b50574bc1d460254e94795c021be3762996` · claude-sonnet-5-5 at effort `high` · 21 cases × 3 runs · the development set, scored as one report per case, against the key at commit dbf828d 2026-11-30

| Run | Recall | Precision | Wrong / budget | Accepted | Trap | Withheld | Unruled | Labelled right | Cost |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0.847 (50/59) | 1.0–1.0 | 0–0 / 4.2 | 0 | 0 | 0 | 0 | 0.96 | $0.7990 |
| 2 | 0.814 (48/59) | 1.0–1.0 | 0–0 / 4.2 | 0 | 0 | 0 | 0 | 0.958 | $0.6697 |
| 3 | 0.831 (49/59) | 0.98–1.0 | 0–1 / 4.2 | 0 | 0 | 0 | 1 | 0.959 | $0.6145 |

Recall by heuristic, reported beside the total and not a gate:

- run 1: A01 1.0, A02 0.67, A03 0.82, A04 1.0, A05 0.64, A06 1.0
- run 2: A01 0.91, A02 0.56, A03 0.91, A04 0.88, A05 0.64, A06 1.0
- run 3: A01 0.91, A02 0.56, A03 0.82, A04 1.0, A05 0.73, A06 1.0

Precision is a range while findings the key does not place wait on a ruling (`review*.md`); a finding matches any planted defect its quotes overlap, whatever heuristic it names; a trap or a withheld quote counts as wrong.
