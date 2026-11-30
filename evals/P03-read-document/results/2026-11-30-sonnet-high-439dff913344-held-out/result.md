# prompts/P03-read-document/prompt-06.md — 2026-11-30

Prompt version `439dff913344a554d80f8d3887622b50574bc1d460254e94795c021be3762996` · claude-sonnet-5-5 at effort `high` · 22 cases × 3 runs · the held-out set, scored as one report per case, against the key at commit dbf828d 2026-11-30

| Run | Recall | Precision | Wrong / budget | Accepted | Trap | Withheld | Unruled | Labelled right | Cost |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0.841 (53/63) | 0.981–1.0 | 0–1 / 4.4 | 0 | 0 | 0 | 1 | 0.962 | $0.9183 |
| 2 | 0.825 (52/63) | 0.981–1.0 | 0–1 / 4.4 | 0 | 0 | 0 | 1 | 0.981 | $0.7342 |
| 3 | 0.841 (53/63) | 0.964–0.982 | 1–2 / 4.4 | 0 | 1 | 0 | 1 | 0.962 | $0.7590 |

Recall by heuristic, reported beside the total and not a gate:

- run 1: A01 1.0, A02 0.6, A03 0.91, A04 0.7, A05 0.9, A06 0.92
- run 2: A01 1.0, A02 0.6, A03 0.91, A04 0.8, A05 0.8, A06 0.83
- run 3: A01 1.0, A02 0.6, A03 0.91, A04 0.8, A05 0.9, A06 0.83

Precision is a range while findings the key does not place wait on a ruling (`review*.md`); a finding matches any planted defect its quotes overlap, whatever heuristic it names; a trap or a withheld quote counts as wrong.
