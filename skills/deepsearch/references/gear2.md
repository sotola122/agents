# Gear 2

Read this only after promotion from Gear 1, or when the request starts at Gear 2
(`frontier.py init --gear 2`). It selects branches, saves originals, and checks
saturation. Ledger, article, and audit stay in `gear3.md`.

## Budget and gates

Ceiling: 6–20 originals, 15 minutes, 20 worker launches. Four gates. Adding one
retires another.

| Gate | What it blocks | Command |
|---|---|---|
| `frontier_selection` | Choosing the next branch by a deterministic score | `frontier.py next` |
| `freshness_check` | A dated request that has not searched past the newest saved date | `frontier.py brief --emit-prompts --today` |
| `primary_source_preservation` | Counting a quote that is not a saved primary original | `corpus.py states`, `frontier.py record` |
| `saturation_probe` | Stopping on saturation without two independent probes | `frontier.py probe` |

## Start

After promotion, `frontier.json` already exists. Rebuild the index, then read states.

```bash
python3 "<skill_dir>/scripts/corpus.py" rebuild <topic_dir> --json
python3 "<skill_dir>/scripts/corpus.py" states <topic_dir> --json
python3 "<skill_dir>/scripts/frontier.py" init <topic_dir> --question "<question>" --gear 2 --issues-json '[{"id":"I1","question":"<claim>"}]' --roots-json '[{"node_id":"R1","route":"web","lang":"en","target_aspect":"overview"}]'
```

A from-scratch Gear 2 start uses the `init` line. Add `--insight-requested` when
the user asked for a synthesis, or `--no-auto-gear3` to stop at collection.

`states` reports `candidate`, `opened_unverified`, `fetch_attempted`, and
`saved_verified`. Only the core library may set the last two, from
`fetch-log.jsonl` and files in `sources/`. A worker’s claim of those states is
downgraded to `opened_unverified`. A secondary source whose primary URL is not
saved is `unverified_secondary`.

## One round

`lease` creates the attempt directory. Do not call `jobs.py init` first. `record`
must repeat the same `--job` and `--attempt` or it exits 3
(`lease_expired_or_mismatch`).

```bash
python3 "<skill_dir>/scripts/frontier.py" next <topic_dir> --limit 2 --json
python3 "<skill_dir>/scripts/frontier.py" brief <topic_dir> --emit-prompts --today 2026-12-08 --max-prompts 2
python3 "<skill_dir>/scripts/frontier.py" lease <topic_dir> --node <branch> --attempt <attempt_id> --job <job_id> --worker <name> --ttl 900
python3 "<skill_dir>/scripts/jobs.py" commit <topic_dir> <job_id> <attempt_id> --status committed --input result.jsonl
python3 "<skill_dir>/scripts/jobs.py" read <topic_dir> <job_id> <attempt_id> --json
python3 "<skill_dir>/scripts/fetch.py" <sources_dir> <name> <url> --origin <primary URL> --published <date>
python3 "<skill_dir>/scripts/frontier.py" record <topic_dir> --node <branch> --outcome grounded --input obs.json --job <job_id> --attempt <attempt_id>
python3 "<skill_dir>/scripts/frontier.py" record <topic_dir> --node <branch> --outcome no_hit --from-attempt <job_id> <attempt_id>
```

`--from-attempt` and `--input` are mutually exclusive. `record` releases the
lease; lease again before another write to that branch. `next` scores new
grounded origins (at most two, two points each) plus one point per discriminating
measurement, then ungrounded new origins, then `node_id` order. An unsearched
branch scores 1.0; a searched branch divides the main score by one plus its
attempt count. Prompts wrap outside context in `untrusted_search_context` with a
nonce. Reply JSONL needs `url`; `title`, `also`, `query`, `note`, and `url_state`
are optional. A committed attempt is immutable. Retry a failed attempt with the
same id or a new `attempt_id`. `jobs.py list --all` includes failures.

## What earns a point

Grounded means `saved_verified`, primary provenance, and a quote the core library
matched to the file. `record --input` reads only `hits`, `grounded`,
`measurements`, and `refutes`. Each item has `url`, `issue_id` (or
`prediction_id`), and `quote` (`file`, `line`, `end`, `text`). A measurement
also needs `series_key`.

```json
{"measurements":[{"url":"https://example.com/a","issue_id":"I1","series_key":"latency-ms","quote":{"file":"a.md","line":2,"text":"Latency dropped to 42 ms"}}]}
```

Seal a prediction before searching. Only a quote from a file saved after the seal
may cite that `prediction_id`.

```bash
python3 "<skill_dir>/scripts/frontier.py" seal-prediction <topic_dir> --claim "<prediction>" --issue I1
```

`frontier.py issue --id <claim> --status satisfied` requires at least one grounded origin.

## Three kinds of miss

`no_hit`, `irrelevant` (saved but not grounded), and `walled` (paywall, login, or outage). `image_locked` counts with `walled`. Two consecutive `no_hit` or `irrelevant` results pause the branch until `thaw`. `walled` and `image_locked` stay active and appear in `handoff`.

```bash
python3 "<skill_dir>/scripts/frontier.py" thaw <topic_dir> --reason "<why>" --term "<new term>"
python3 "<skill_dir>/scripts/frontier.py" thaw <topic_dir> --reason "<why>" --reformulation "<restated question>"
```

## New angles

`frontier.py gen` refuses, with exit 3, unless all of these hold: the parent
branch has a grounded origin; at most two children; at most 20% of the worker
budget (4 in Gear 2); the route, language, and aspect are new; the parent line
has a failure (the parent’s own failure if it has no child, otherwise a child
with failures and zero grounded hits).

```bash
python3 "<skill_dir>/scripts/frontier.py" gen <topic_dir> --parent <parent> --node <new> --route <route> --lang <lang> --aspect "<aspect>" --issue <claim>
```

## Names from a survey

Register them as `unverified` until saved or handed off for visual check. Saturation waits.

```bash
python3 "<skill_dir>/scripts/frontier.py" entity <topic_dir> --extract --source <survey file>
python3 "<skill_dir>/scripts/frontier.py" entity <topic_dir> --add --name "<name>" --source <file> --line 12
python3 "<skill_dir>/scripts/frontier.py" entity <topic_dir> --verify --name "<name>" --status verified --url <saved URL>
```

## Saturation probe

At most twice: when no claim is open, and at 80% of budget. The probe brief omits
the known list and uses two routes (default `web` and `official`).

```bash
python3 "<skill_dir>/scripts/frontier.py" brief <topic_dir> --emit-prompts --probe --route web --route official
python3 "<skill_dir>/scripts/frontier.py" probe <topic_dir> --input probe-result.jsonl --threshold 0.75
```

One route is `single_route` and is not a stop. A route with zero hits still counts
if named in `routes_checked`. Hold when hits are under 8, a survey entity is
unverified, a claim is open, the known rate is below 0.75, or only one route
replied. Write “11 of 14 known” in `log.md`.

## Extra fetch behavior

`--wayback` only after 404 or 410. PDF `pdf_state` and `.pages.json` are in
`tools.md`. `image_locked` goes to `record --outcome image_locked`. `chain.py
--log` normalizes alternate links the same way `fetch.py` does.

For a literature sweep, `scholar.py search --topic <topic_dir> --log --round <N> --route <R>`
writes deduplicated open-database candidates to `candidates.jsonl` and
`queries.jsonl`. `scholar.py catalog` and `biblio.py route` plan a fetch with
no network. After the open copies are saved, `biblio.py queue` writes the
paywalled remainder to `paywall-queue.json` and `inbox/*.meta.json`. The user
runs `access.py init-config --i-accept-terms` and `access.py login`. The agent
does not. `access.py fetch --from-queue` runs only after that opt-in, and it
refuses a manual-only publisher. What the contract does not cover stays for
the user to save into `inbox/`, then `ingest.py --inbox --move-processed`.
A paper used as evidence goes through `paper_check.py` ([paper-check.md](paper-check.md)).
Finish with `biblio.py export` and `biblio.py prisma`.

```bash
python3 "<skill_dir>/scripts/scholar.py" search "<query>" --preset all --topic <topic_dir> --log --round 1 --route R1
python3 "<skill_dir>/scripts/biblio.py" queue <topic_dir>
python3 "<skill_dir>/scripts/access.py" fetch <topic_dir> --from-queue --max-items 10
python3 "<skill_dir>/scripts/biblio.py" export <topic_dir> --format both --scope saved
python3 "<skill_dir>/scripts/biblio.py" prisma <topic_dir>
```

## Optional leasing

`adapter.py` is optional. Gear 2 still runs if it is absent. A lease lasts 15
minutes. `resume` returns an expired uncommitted lease without deleting files.

```bash
python3 "<skill_dir>/scripts/adapter.py" init-config <topic_dir> --max-parallel 4 --lease-seconds 900
python3 "<skill_dir>/scripts/adapter.py" status <topic_dir> --json
python3 "<skill_dir>/scripts/adapter.py" resume <topic_dir> --json
```

## Stop

Stop Gear 2 when open claims are zero and the probe is a stop candidate, at the
budget ceiling, or when the user asks for a synthesis. Automatic Gear 3 also
needs two independent primary origins and one of `--insight-requested`, a
verified refutation, or two measurement series. Return the seven Gear 1 items
plus the probe fraction, `handoff` URLs, and unverified survey names.
