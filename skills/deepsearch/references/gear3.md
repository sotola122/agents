# Gear 3

Read this after Gear 2 promotes, or when a single-topic synthesis starts here.
The cross-topic shelf is not bundled. A hurried decision may use
`audit.py verdict --gear 2` and `view.py build --gear 2`. Search stays in
`gear2.md`. Saving originals stays in Gear 1 and Gear 2.

## Budget and gates

Ceiling: 15–60 originals, 45 minutes, 40 worker launches, 2 audit rounds. After
an automatic promotion, do not start new search workers except at most two
launches to close a high-priority `open-test`. Nine gates. Adding one retires
another.

| Gate | What it blocks | Command |
|---|---|---|
| `prediction_seal` | Counting a prediction derived from files already saved | `ledger.py add-prediction` |
| `premise_audit` | Skipping a primary refutation of the question’s premise | `audit.py premise` |
| `ledger_article_verify` | Quotes, numbers, or internal words that miss the ledger | `article.py check`, `ledger.py verify` |
| `rival_three_checks` | A rival section missing existence, an opposing fact, or a place outside the appendix | `article.py check` |
| `derived_numeric_grounding` | A number that is neither a quote nor a recomputed derivation | `ledger.py add-derived`, `article.py check` |
| `omission_limits` | An elided quote outside 30 lines, 120 characters, or the minimum fragment | `ledger.py add-fact` |
| `nonce_planted_audit` | A skipped, reused, or stale audit, or a missed planted error | `audit.py pack`, `verify-pack` |
| `blind_mcq_test` | Closing without a 4-question check | `audit.py blind-generate`, `blind-grade` |
| `four_state_closure` | A high-priority counter-check left outside the four states | `audit.py open-test`, `verdict` |

## Ledger and predictions

```bash
python3 "<skill_dir>/scripts/ledger.py" init <topic_dir> --question "<question>" --gear 3 --allowed-term "Python 3.12"
python3 "<skill_dir>/scripts/ledger.py" add-prediction <topic_dir> --claim "<prediction before reading>"
python3 "<skill_dir>/scripts/ledger.py" add-prediction <topic_dir> --claim "<explanation from a saved source>" --post-hoc
```

`--allowed-term` keeps phrases such as “Python 3.12” from being parsed as
numbers. If any original is already saved, the prediction is `post_hoc` even
without the flag, and it does not count as a hit. Seal before the first save,
then `resolve-prediction`, when a non-post-hoc prediction matters. IDs are `F`
fact, `D` derived, `P` prediction, `A` assumption, `R` rival, `X` experiment.
Never reuse an ID. Deletion is `status: tombstone`. `verify` rejects a falling
high-water mark and a tombstone that becomes live again.

## Premise audit

After round 1 of saving, if the request quote and at least one verified primary
`refutes` quote exist, show in section 1 of `article.md` that the premise fails.
`verdict` looks for a fact cite such as `[^F3]` there. An interactive run needs
`--approved`. A non-interactive run stamps the opening (`--non-interactive`).
The change-penalty waiver is true only when this fires at the end of round 1.

```bash
python3 "<skill_dir>/scripts/audit.py" premise <topic_dir> --quote "<premise in the request>" --refuting-fid F3 --round 1 --approved
```

## Facts and derivations

The core library matches `--text` to the file. `origin`, `published`, and
provenance come from `fetch-log.jsonl`. `--origin` only detects a disagreement
with that record. Elision is at most 30 lines and 120 characters, with a minimum
fragment (6 characters for Japanese, 3 words for spaced languages). A negation
inside the elision is warned.

```bash
python3 "<skill_dir>/scripts/ledger.py" add-fact <topic_dir> --file <file> --line 12 --end 14 --text "<quote>" --claim "<claim>"
python3 "<skill_dir>/scripts/ledger.py" tombstone-fact <topic_dir> --id F3 --reason "<why>"
python3 "<skill_dir>/scripts/ledger.py" add-derived <topic_dir> --expr "a / b" --inputs '{"a":{"fid":"F1","number":"2.5","unit":"GiB"},"b":{"fid":"F2","number":"4","unit":"GiB"}}' --round-digits 2 --label "<label>"
```

Do not put a numeric literal in `--expr` (`a * 2` is refused). Use fact numbers
and named constants (`GB` is 10^9, `GIB` is 2^30). Omitting a unit uses the unit
next to the number in the quote.

## Assumptions and rivals

A rival needs `--opposing-fid`. Then `ledger.py verify`.

```bash
python3 "<skill_dir>/scripts/ledger.py" add-assumption <topic_dir> --statement "<assumption>" --dependent-claim "<claim>" --evidence-fid F1 --refuting-fid F4
python3 "<skill_dir>/scripts/ledger.py" add-rival <topic_dir> --title "<title>" --target-claim "<claim>" --opposing-fid F5
python3 "<skill_dir>/scripts/ledger.py" verify <topic_dir>
```

## article.md

Standard Markdown. Cite facts as `[^F12]`. `compile` replaces IDs with reader
numbers. `check` is a hard error if any of these fail: raw HTML, SVG, or script;
a cite that is not a live fact; a `<!-- rival:R2 -->` … `<!-- /rival -->` block
missing existence, the opposing fact, or a place outside the appendix; a decimal
or unit number (including in tables and `chart`) that is not in a quote or a
recomputed derivation; an internal ID or mechanism word (`frontier.json`,
`audit-pack`, `ledger/`, `facts.jsonl`) outside code; a chart point whose value
disagrees with the quote or derivation; `ledger.verify_ledger`.

```json
{"type":"bar","title":"遅延の比較","series":[{"name":"計測","points":[{"label":"改修後","fid":"F1","value":42}]}]}
```

Pass paths inside `<topic_dir>`. A bare `article.md` is reread relative to the
topic only when the current directory would resolve outside it. `../` that
leaves the topic is refused.

```bash
python3 "<skill_dir>/scripts/article.py" check <topic_dir> --article <topic_dir>/article.md --json
python3 "<skill_dir>/scripts/article.py" compile <topic_dir> --article <topic_dir>/article.md --out <topic_dir>/article-compiled.json
```

## Experiments

Every record has `counts_as_independent_origin: false`. T0 evaluates a safe
expression with no approval. T1 runs another process after `approve`, with time
and output caps; it is not a security boundary. T2 runs only when an injected
adapter enforces OS or VM isolation. CLI `run-t2` always exits 4
(`capability_unavailable`) and does not silently fall back to T1. Numeric
literals in T1 and T2 code must come from a verified quote or an allowed
constant. Exit 3 is missing T1 approval, 4 is missing T2 isolation, 1 is a
check or run failure.

```bash
python3 "<skill_dir>/scripts/experiment.py" run-t0 <topic_dir> --expr "a * BITS_PER_BYTE" --inputs '{"a":{"fid":"F1","number":"2.5","unit":"GB"}}' --round-digits 1
python3 "<skill_dir>/scripts/experiment.py" approve <topic_dir> --by "<person>" --note "<note>"
python3 "<skill_dir>/scripts/experiment.py" run-t1 <topic_dir> --code-file calc.py --inputs '{"a":{"fid":"F1","number":"2.5","unit":"GB"}}' --timeout 10
python3 "<skill_dir>/scripts/experiment.py" verify <topic_dir>
```

## Audit pack

A different subagent or thread audits. `pack` adds a nonce, hashes, and a
numbered review copy with one or two planted errors. The real article and ledger
are not modified. Planted-error hashes stay in `audit-pack-secret.json`.

```bash
python3 "<skill_dir>/scripts/audit.py" pack <topic_dir> --article <topic_dir>/article.md
python3 "<skill_dir>/scripts/audit.py" verify-pack <topic_dir> --response-file audit-response.json --article <topic_dir>/article.md
```

```json
{"nonce":"<nonce>","bundle_hashes":{"...":"<from the pack>"},"assurance_tier":"subagent","detected_planted_ids":["L3"],"concerns":[{"id":"C1","summary":"one source only","resolution":"accepted","round":1}]}
```

Tiers are `self`, `subagent`, `adapter`, and `human`. Concerns end as
`resolved`, `rebutted`, `accepted`, or `unverifiable`. `open` blocks the
verdict; revise and pack again. The nonce does not stop a parent with the same
privileges from forging a pack, or a shared model blind spot. Say that limit in
the pack and the verdict.

## Blind check

Four questions: direction of the conclusion, conditions, main rival, and what
replaces the conclusion if it collapses. Gear 3 cannot close without a pass or
a recorded failure at the attempt cap. Pass is at least 3 of 4 and a correct
direction. Attempts are 1, then 2 and 3 only after a rewrite. The same article
cannot be regraded. Past the cap, mark 盲検不合格 and still emit output.

`blind-spec.json` has `q1_thesis`, `q2_conditions`, `q3_rival`, and
`q4_collapse`, each with `prompt`, `correct`, and exactly three `distractors`.
`blind-generate` writes `ledger/blind-quiz.json` (no answers) and
`ledger/blind-key.json`.

## Open tests

Priorities `high`, `medium`, `low` cannot be lowered later. States: `open`,
`resolved` (live `--resolved-fid`), `externally_blocked`, `budget_exhausted`.
High `open` blocks the verdict. `--dependent-claim` must match text in the
article or the ledger. `fetch_fail_urls` must be `FAIL` rows whose URL is also
`--target-url`. `search_attempts` needs two routes present in `queries.jsonl`.
`frontier_budget_exhausted` passes only when `frontier.json` is actually exhausted.

## Verdict

`audit.py verdict` recomputes from the article, ledger, experiments, open tests,
receipt, and blind check. It does not trust a saved status field.

- `PASS` (exit 0): nothing to disclose.
- `PASS_WITH_DISCLOSURE` (exit 0): assurance tier, externally blocked checks, unverified secondary sources, or claims with a single origin.
- `HARD_ERROR` (exit 1): a failed check, an untried high-priority test, an unproven external block, an open concern, a missing receipt, a nonce mismatch, a post-audit edit, a missed planted error, or a blind retry still available.

```bash
python3 "<skill_dir>/scripts/audit.py" verdict <topic_dir> --gear 3 --article <topic_dir>/article.md --json
```

## view.html

`view.py build` does not call a model. It refuses to overwrite `report.html`,
`digest.html`, or `insight.html`. Caps are 2 MiB uncompressed and 1,500 initial
DOM nodes; overflow goes to `view-audit.html` and is disclosed. Study view needs
`--include-study`. Quiz needs `--include-quiz`. Escape every string from the
article, ledger, or originals. Link only http(s).

## Optional external audit and premise watch

`audit-external` runs only after `init-config --allow-external-cli-audit`. It
sends the public part of `audit-pack.json` on stdin and fixes the tier at
`adapter`. Do not allow it for confidential or personal material. The command’s
resolved binary must match a PATH binary of the same name, and `--allowed-bin`
is a filename with no directory.

`premises_watch.py` does not edit `watch.tsv`. `propose` is silent until
`approve`. A notice requires both `--entity` and `--metric` in the title and
opening. `escalate` only after the core library matches a quote to a saved
primary file.
