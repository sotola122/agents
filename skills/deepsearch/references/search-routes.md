# Search routes

Decide where an answer would live before choosing query words. Rewording a query
searches the same place again, counts copies of one primary source as separate
evidence, and misses newer material. Stopping rules are in `SKILL.md`. Fetch
details are in `tools.md`. Other languages are in `multilingual.md`.

## 1. Six places

| id | Question | Examples |
|---|---|---|
| R1 | Which section or appendix of a primary source holds the answer? | Paper appendix, official spec, repository README and docs |
| R2 | Where does a dated list live? | arXiv recent, Hugging Face papers and models, GitHub recency, release notes |
| R3 | Where do numbers, changelogs, and review discussion live? | Benchmark tables, leaderboards, CHANGELOG, pull-request threads |
| R4 | What does this community call it? | Glossaries, introductions, practitioner posts. Add the alias to `map.md` and search it |
| R5 | Where do people who measured a failure write? | Issues, reproduction reports, failure notes, forum threads |
| R6 | Which secondary source is only a name list? | Surveys, encyclopedias, awesome lists. Take names, then open the primary URL |

Pick routes closest to the claims. One round need not cover all six. A new
wording of the same place is the same route. A route changes only when the kind
of place changes. At most two workers run at once, on different routes for the
same claim. Overlap between those two counts toward saturation. Overlap between
workers on different claims does not. Record `route` as `R1`–`R6` on each
`digest.py add` entry.

## 2. Two levels and origin

Open the page. That is level 1. Follow its links, footnotes, appendix, changelog,
and issues one more step. That is level 2. Do not open level 3; add it under
次の手がかり.

For a secondary source, report the primary URL it relies on as `origin`, or
`不明`. Do not guess. Hit JSON accepts only `title`, `url`, and `also`. Put
`origin` and `published` in the prose “found” section, then pass them to
`fetch.py` or `ingest.py --file` as `--origin` and `--published`. With `--inbox`,
put them in each `.meta.json`. Combining those flags with `--inbox` is an error.
A flag wins over a disagreeing sidecar.

`report.py` prints 一次出典 under a quote. `不明` is shown as 一次出典: 不明.
The same URL as the page is omitted. A quote-level `origin` overrides the log.
`published` is not printed; the parent reads it from `fetch-log.jsonl` for
freshness. Copies of one primary URL are one lineage. Count lineages, not
copies. `不明` is not an independent lineage; list it separately.

## 3. Dead ends

```json
[{"query": "<query>", "route": "R5", "hits": [],
  "deadends": [{"where": "<place>", "query": "<query used there>", "note": "<what was absent>"}]}]
```

`where` is required. A bad `route` or `deadends` makes `digest.py add` exit 1
and save nothing. `digest.html` shows the route beside the query and lists
見つからなかった場所 at the end. Before the next round, copy `deadends` from
`queries.jsonl` into the worker prompt. Nothing does this automatically. A dead
end is “not found here with this query,” not a proof of absence. Login, paywall,
and 404 belong here too, with the reason in `note`.

## 4. Dated lists and freshness

On a “what’s current” question, treat names from memory as （未確認）. New names
come from an R2 dated list, not from memory. Before stopping, search dated venues
for items published after the newest saved date. Read `published` from
`fetch-log.jsonl`; otherwise read the date from the file. There is no script for
the newest date. If something new appears, fetch it and continue. If not, record
the date and the venue in `log.md` and then judge stopping. A year or year-month
counts from its first day. If every date is `不明`, use the start of the period
under study. Do this inside the round cap. If the cap is hit first, report the
check as not done. A historical question skips freshness.

## 5. Refutation, edge clues, disagreement

Before stopping, one worker searches once for a counterexample, a failed report,
or a critique on R3 or R5. If none appears, record the places as dead ends and
write in `log.md` that the searched range had no refutation. Keep a clue that
appears once in a footnote, issue, appendix, or changelog; add it under
次の手がかり as （未確認）. Do not drop it for a low count.

When two sources disagree, check in order: same `origin` (copy or version),
newer `published`, then whether the subject, setup, and measure match. If the
disagreement remains, put both in `extracts.json` `disagreements` with `who`.
Do not pick.

## 6. How a worker reports

Workers do not write files. The parent extracts the JSON and pipes it:

```bash
python3 "<skill_dir>/scripts/digest.py" add <topic_dir> --round <N> --by <worker>
```

A broken JSON saves nothing. Ask for JSON only and retry.

```text
目的: <question> (調査の論点: <id and text>)
担当するルート: <one or two of R1–R6>
既知: <terms, people, venues, sources already on map.md>
すでに探した場所と、無かったもの: <previous deadends>
掘り方: open the page; follow links, footnotes, appendix, changelog, and issues at most two levels; trace a secondary source to its primary URL.
禁止: do not write files; do not summarize; copy names and URLs exactly.
報告:
  ## 見つけた … title, author, year, URL, origin (primary URL or 不明), published (YYYY, YYYY-MM, YYYY-MM-DD, or 不明)
  ## 探したが無い
  ## 探していない
  ## 検索記録（JSON） … every hit, route, and deadends; empty hits is []
```

For freshness or refutation, replace 目的 with “sources published after <date>”
or “sources that contradict <conclusion>.” Keep the other fields.
