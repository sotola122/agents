# Gear 1

Short exploration: two parallel search workers, evidence-based stopping, originals
saved without summaries, and a mechanical quote check. Use with
`search-routes.md`, `output-formats.md`, and `multilingual.md`.

## Search workers

The parent launches up to two read-only web-search workers (Claude Code `Agent`,
Codex `spawn_agent`, or the host’s equivalent). Prefer a lightweight model.
Gear 1 allows 4 worker launches in total, usually two in round 0 and two in
round 1. Tell a generic web-capable worker not to write files and not to
summarize. Only an environment with no subagent launch falls back to the parent
running the same briefs in sequence.

## 0. Question and claims

Write `map.md` with 3–6 claims. At least one repeats a condition from the
request. At least half cannot be answered without reading an original (“how
large is the effect,” “where does it fail”). The first claim is where this
field’s knowledge gathers (venues and languages). A “how do practitioners do
this” question includes whether a canonical source exists. If the question
changes, edit `map.md` and record why in `log.md`.

## 1. Round 0

Two workers, different routes from `search-routes.md`. Default languages are
English and Japanese unless the field’s language is already evidenced; then
follow `multilingual.md`. Record each route on `digest.py add`. Ask for terms,
people, venues, and canonical sources, each marked 見つけた / 探したが無い /
探していない. Open pages, two levels deep, with `origin` and `published`, and
return `deadends`. Pipe the JSON unchanged:

```bash
python3 "<skill_dir>/scripts/digest.py" add <topic_dir> --round <N> --by <worker>
```

Transfer the report into `map.md`. Until `fetch.py` saves a file, mark the row
**（未確認）**.

## 2. Follow

| Move | Paper | Practitioner post | Tool |
|---|---|---|---|
| Backward | References | In-article links | `chain.py refs`, grep |
| Forward | Citations, most cited first | Posts that cite it | `chain.py cites`, a worker |
| Author | Other papers | Zenn, Qiita, note, YouTube | `chain.py author`, a worker |
| Venue | Core journal or conference | Tag, Discord, Reddit, awesome list | a worker |
| Nearby | Same issue or list | Related posts, playlist | a worker |
| Reword | New terms on `map.md` | Community nicknames | a worker |

1. `chain.py find --log <topic_dir> --round <N>` before DOI `refs` or `cites`. A paper under about a year old with zero indexed citations is filled from the saved reference list or a worker.
2. When two directions are plausible, search both. Do not collapse early.
3. Save with `fetch.py`. Only `OK` is added to `map.md`. `FAIL` goes to `log.md` with the URL. Look for a lawful author or lab copy. Do not use paywall bypasses.
4. Pass `--origin` and `--published` for a secondary source. Copies of one primary URL are one lineage.
5. For 403, JS-rendered pages, and challenges, save through a browser and `ingest.py`. Login and 404 stay failed. A genuinely short document uses `ingest.py --short-ok` after checking length.
6. Playwright launches with the sandbox explicit (`chromium_sandbox=True` or `chromiumSandbox: true`). If that launch fails, say so and use the user’s browser. Do not add `--no-sandbox`.
7. Copy the previous round’s `deadends` into the next brief.
8. Confirm a saved `.txt` or `.md` with grep before attaching a line to a claim. Do not write a conclusion during search.

## 3. Stop

Wait for every worker. If you must proceed, stop the ones still running and say so in `log.md`. Round 0 builds the map. Round 1 saves originals and follows at least once. Do not stop before round 1 finishes. A round with no saved page that bears on a claim is a miss: it counts as a round and does not count as saturation.

Stop when any of these is true, and write the reason in `log.md`:

1. Every claim has `file:line` and a short quote.
2. At least 70% of candidates from a second route are already known, including files the parent fetched, and almost no new terms appear. Record numerator and denominator. Two workers on different hypotheses do not count.
3. The Gear 1 ceiling is hit (4 workers or 3 minutes). Record open claims. Offer Gear 2 if the question needs more depth.
4. Remaining originals are login-only or paid, and free copies are exhausted. A free page behind a bot wall is a request for the user to save it and `ingest.py` to import it.
5. The user-stated time or round limit is hit. Record coverage and the saturation fraction.

In round 1, assign one worker to look for a source that contradicts the emerging conclusion. Freshness for a “current” question promotes to Gear 2.

## 4. Hand off

Stop leftover workers and record that in `log.md`. Then build `extracts.json` and `digest.json` per `output-formats.md` and run `report.py` and `digest.py`. Each sentence needs a quote. Copy automatic-caption errors as they are.

Return only:

1. Which stop condition fired.
2. For each claim, `sources/<file>` and one or two lines.
3. What could not be retrieved, including paid canonical sources.
4. Paths to `digest.html` and `report.html` first, then two to four originals worth reading, one line each.
5. Important login or paid URLs, one line each. Do not create accounts.
6. Process problems: tool failures, workers acting outside the brief.
7. One question, 「感覚と合った？」, and append the reply verbatim to `log.md`.

## map.md

Keep this section order. Append to a section; do not reorder it. The short 題 is for the report title, at most 20 characters. Do not add a reading-aid field; this bundle has no cross-topic dashboard.

```markdown
# map: <topic>

問い: <one or two lines>
題: <short title>
最初の検索語: <first query>

## 調査の論点
- [ ] <claim> — <file:line once attached; then [x]>

## 用語
- <term> (<Japanese name>) — <URL or sources/ file>

## 人
- <name> (<affiliation>) — <representative work>

## 媒体
- <venue> — <URL>

## 原文（sources/）
| 論文・資料 | ファイル | 元の URL | どこから来たか（周・動き） |
|---|---|---|---|

## 次の手がかり
- <not yet followed> — <why it might matter>
```

One work per row. An unsaved worker hit stays （未確認）. Do not score trust. Prefix the title cell with one mark: 〔論文〕, 〔本人〕, 〔観察〕, 〔まとめ〕, or 〔公式〕. Optional notes: 作例あり, 測定あり, AI 補助, 宣伝あり, （未読）, 自動字幕.
