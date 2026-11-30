# prompts/P03-read-document/prompt-05.md — 2026-11-30

Prompt version `a8966a518567d6d5cb78b7a9605659a9d141260247deb6f1370346e4810ba240` · claude-sonnet-5-5 at effort `high` · 22 cases × 3 runs · the held-out set, scored as one report per case, against the key at commit dbf828d 2026-11-30

| Run | Recall | Precision | Wrong / budget | Accepted | Trap | Withheld | Unruled | Labelled right | Cost |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0.857 (54/63) | 0.964–0.964 | 2–2 / 4.4 | 0 | 1 | 0 | 0 | 1.0 | $0.9205 |
| 2 | 0.873 (55/63) | 0.918–0.918 | 5–5 / 4.4 | 1 | 0 | 1 | 0 | 0.982 | $0.7652 |
| 3 | 0.825 (52/63) | 0.963–0.963 | 2–2 / 4.4 | 0 | 0 | 0 | 0 | 0.962 | $0.7482 |

Recall by heuristic, reported beside the total and not a gate:

- run 1: A01 1.0, A02 0.6, A03 1.0, A04 0.8, A05 0.9, A06 0.83
- run 2: A01 1.0, A02 0.6, A03 0.91, A04 0.9, A05 1.0, A06 0.83
- run 3: A01 1.0, A02 0.6, A03 0.91, A04 0.8, A05 1.0, A06 0.67

Precision is a range while findings the key does not place wait on a ruling (`review*.md`); a finding matches any planted defect its quotes overlap, whatever heuristic it names; a trap or a withheld quote counts as wrong.
