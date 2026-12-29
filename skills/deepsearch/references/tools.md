# Tool details

Scripts need Python 3.10+ and the standard library. External commands are optional except when a source format requires them. On Windows, read `python3` in the examples as `python`. Generated next-step commands use the platform name. Standard output and standard error are UTF-8.

## fetch.py

`scripts/fetch.py <sources_dir> <name> <url> [--no-fallback] [--wayback] [--origin <url|不明>] [--published <YYYY[-MM[-DD]]|不明>]` downloads into a temporary directory, validates the body, and moves only a passing file into `sources_dir`. `name` is a single filename. `--origin` is the primary URL a secondary source points at, or `不明`. `--published` is `YYYY`, `YYYY-MM`, `YYYY-MM-DD`, or `不明` (`unknown` is stored as `不明`). A bad value exits 2 before any connection. Both are recorded on the `fetch-log.jsonl` line only when set.

- PDF: save `.pdf` and `.txt`. Prefer pdfminer.six (or `pdf2txt.py`) over Xpdf `pdftotext`, which garbles CID fonts; if only Xpdf is present and the text looks garbled, `FAIL` without saving. `fetch-log.jsonl` `pdf_state` advances `binary_saved` → `text_available` → `page_index_available` (a `<name>.pages.json` index, not counted as an original). OCR an image-only PDF with `pdftoppm` and `tesseract`, at most 60 pages. Add installed `jpn` and `jpn_vert` to English, or use `DEEPSEARCH_OCR_LANG` (`chi_sim+eng`, `kor+eng`, `deu+eng`, `fra+eng`, `rus+eng`, `ara+eng`). Reject OCR below confidence 50 or OCR that missed a page, and name the missing command on `FAIL`.
- HTML: save `.md`. Pass saved HTML to [ax](https://github.com/yusukebe/ax) for conversion only when ax is installed; `fetch.py` performs the download. Resolve the encoding from a BOM, UTF-8, a declared charset, an HTML `lang` hint, then a generic fallback. Convert an internationalized domain to Punycode before the public-address check. Request the page once more with a non-browser User-Agent and keep a returned PDF when it meets the length floor. HAL returns HTML to a browser User-Agent and a PDF to another.
- YouTube: save captions as timestamped Markdown with `yt-dlp`, and do not save the video. Prefer Japanese and English manual captions, then a manual track in the spoken language, then automatic captions in that language. `DEEPSEARCH_YT_LANGS` (`zh-Hans,en`) overrides the preference order. `all` and `live_chat` are rejected. Cite a passage as `sources/video.md [12:34]`.
- PMC article pages come from Europe PMC full-text XML, one Markdown block per heading, paragraph, figure caption, and reference.
- Retry HTTP 429, 503, 504, and timeouts up to twice with jitter. Honor `Retry-After` only up to 15 seconds. Do not retry 400, 401, 403, or 404.
- Without `--no-fallback`, a failed URL that contains an explicit DOI or PMCID may be replaced by a DOI/PMCID-exact open copy from Europe PMC or OpenAlex (JATS XML, an OA PDF, or HTML). A failed `hal.science` record page may be replaced by its `/document` PDF. `fetch-log.jsonl` records `via` and `resolved_url`.
- `--wayback` is opt-in. Only after HTTP 404 or 410, fetch an Internet Archive copy with a 10-second limit and no retry. Record `via: wayback`, `resolved_url`, and `wayback_timestamp`. The copy may differ from the live page.
- Short HTML that is mostly images is `image_locked`, not a generic short `FAIL`. Record `fail_kind: image_locked`, `handoff: vision_required`, and `image_urls`. Pass it to `frontier.py record --outcome image_locked` once Gear 2 is active.
- `DEEPSEARCH_ALLOW_PRIVATE=1` drops the private-address check. `DEEPSEARCH_ALLOW_FAKE_IP=1` allows a hostname that resolves into `198.18.0.0/15` (Clash/Surge fake-ip), never an IP literal. The agent does not set either variable.
- `FAIL` covers 404, login, a challenge page (including Anubis wording), and text below the floor. The floor is 3,000 characters for a PDF and 1,000 for HTML. A PDF whose non-whitespace text is more than 30% Japanese, Chinese, or Hangul uses 1,000. An existing verified file with the same name is left in place. X returns `FAIL` without a download.
- Decode gzip bodies, including gzip sent as a text response, up to the byte limit. A broken gzip stream is `FAIL`.
- Name files `<author>-<year>-<short-title>`, or `arxiv-<id>-<short-title>`.

## ingest.py

`scripts/ingest.py <sources_dir> (--file <path> [--name <name>] [--url <url>] [--origin <url|不明>] [--published <date|不明>] | --inbox <dir>) [--short-ok] [--move-processed]`

Validate a local HTML, PDF, or text file the user saved in a browser, then move it into `sources/` and append `fetch-log.jsonl` with `"via": "user-browser"`. Read the original URL from a `saved from url=` comment or a `.meta.json` sidecar. `--origin` and `--published` match `fetch.py`; with `--file` they override `.meta.json`, and with `--inbox` they must live in each `.meta.json` instead of on the command line. `--short-ok` accepts a document that is genuinely short; the wall and challenge checks remain.

## Browser fallback

Before calling a canonical source unreachable, look for a lawful copy on an author, lab, university, or subject site, or an earlier technical report. Do not use sites that bypass payment.

1. A 403, or an HTML page of only a few dozen characters because the text is drawn by JavaScript: open it in a real browser such as Playwright and save the returned PDF or rendered text. Launch Playwright with the sandbox explicit: Python `p.chromium.launch(chromium_sandbox=True)`, JavaScript `chromium.launch({ chromiumSandbox: true })`. Playwright's default adds `--no-sandbox`. Adding `channel="chrome"` is optional when local Chrome is available. If a sandboxed launch fails, report the failure and switch to the user's browser. Do not add `--no-sandbox`, including when a CLI or MCP starts Playwright.
2. A “too short” `FAIL` may be a genuinely short document. Check the page count or rendered text. If it is short, save it with `ingest.py --short-ok` and mark the source row as a short document.
3. A Cloudflare or similar challenge that a headless browser also cannot pass: ask the user to open the URL, or use a browser tool that drives the user's own browser, then pass the destination URL back to `fetch.py` or the saved file to `ingest.py`.

Run the same checks `fetch.py` uses before placing a browser-saved file in `sources/`, and note the method in `fetch-log.jsonl`. Do not fetch local or private destinations in a browser either, and do not bypass challenges.

## chain.py

`scripts/chain.py find|refs|cites|author [--log <topic_dir> --round N]` queries OpenAlex. With `--log`, the listed works are appended to `queries.jsonl`.

`DEEPSEARCH_MAILTO`, when it is one address with no spaces, is added to the User-Agent so OpenAlex can place the request in its polite pool. Leave it unset to keep the anonymous agent string. The agent does not invent an address.

Use the anonymous daily allowance. Do not create an API key or register payment. A paper about a year old may return zero references and citations because indexing is behind; search the saved reference section and the web, and do not treat zero as absence. Check the year and title of a `find` candidate before using it. A name search prints other author candidates as `# 別の候補`; confirm affiliation and work count before accepting the first hit. Older author records may lack an ID or merge several people. Compare `chain.py author` with a publication list from the person's own page. Full-width punctuation is treated as a word break, and a single non-ASCII title longer than 12 characters is retried from its first 10 characters.

## scholar.py

`scripts/scholar.py search <query> [--db openalex,crossref,pubmed,s2,arxiv,jstage,cinii | --preset bio|neuro|humanities|ja|all] [--year-from YYYY] [--year-to YYYY] [--limit N] [--oa-only] [--topic <topic_dir>] [--log --round N [--route R1]]`

One paper's references, citations, and authors stay on `chain.py`. A keyword search across open databases, with deterministic dedup (normalized DOI or arXiv id, then PMID/PMCID/CRID, then a normalized title of at least 12 characters plus first-author surname and year), is `scholar.py`. Results append to `<topic_dir>/candidates.jsonl`. `--log` also appends each database query to `queries.jsonl`.

Optional environment variables, read only from the environment: `DEEPSEARCH_MAILTO` (Crossref, OpenAlex, PubMed polite pool), `DEEPSEARCH_OPENALEX_API_KEY`, `DEEPSEARCH_NCBI_API_KEY`, `DEEPSEARCH_S2_API_KEY`, `DEEPSEARCH_CINII_APPID`. A missing CiNii app id skips CiNii and continues with the others. One database's rate limit or outage does not stop the rest. Secret query parameters and `mailto=` / `email=` values are masked before they are logged.

J-STAGE raw XML is not written to disk. A commercial user applies to JST themselves.

`scholar.py catalog [--query TEXT] [--platforms] [--limit N] [--json]` searches the bundled library catalog (`references/db-catalog.json`, 426 entries) and, with `--platforms`, the publisher table. It does not connect. Contract coverage is not guaranteed. `scholar.py search-url --platform NAME --query TEXT` builds a search URL for the user's browser and does not open it. A database with no stable deep link returns `supported: false` and exit 3.

`--institution-profile FILE [--institution ID]`, or `DEEPSEARCH_INSTITUTION_PROFILE_FILE` and `DEEPSEARCH_INSTITUTION_ID`, limits catalog, route, and access results to that institution's databases. A manual-only platform stays manual-only. The profile may name a `proxy_template` with `{url_encoded}`.

## biblio.py

No network.

- `export <topic_dir> [--format bib|ris|both] [--scope saved|candidates]` writes `bibliography.bib` and `bibliography.ris` as UTF-8 with TeX and RIS tag injection neutralized. DOI and URL values are kept.
- `prisma <topic_dir>` writes `prisma-s.json` and `prisma-s.md` from `queries.jsonl`, `candidates.jsonl`, `fetch-log.jsonl`, and `sources/`, and checks that raw hits minus duplicates equal unique candidates.
- `queue <topic_dir> [--proxy-template URL]` writes unpaid or failed items to `paywall-queue.json` and `inbox/<stem>.meta.json` stubs. An existing `.meta.json` is kept unless `--overwrite-meta`. A proxy template (`DEEPSEARCH_PROXY_TEMPLATE` or `--proxy-template`) is recorded only in `paywall-queue.json`. Public files keep the canonical DOI URL. Each queue item records `route_type`, `platform_id`, and `manual_only`. A manual-only item gets no proxy URL.
- `route [--doi DOI] [--url URL] [--title TITLE] [--db NAME] [--topic-dir DIR] [--write-queue]` builds a fetch plan with no network. Steps run free OA (`fetch.py`), then official TDM (`access.py`), then the institutional browser (`access.py`), then a manual inbox save (`ingest.py`). Each step names the command and whether the user must opt in. `env_vars` shows presence only. An unsupported or refused destination exits 3 with `route_type: "unsupported"`.
- Official TDM covers Elsevier, Springer Nature, Wiley, and the Nature and Cell Press imprints. SAGE, IEEE, ACM, JSTOR, Web of Science, and Scopus use the institutional browser after the user opts in. Taylor & Francis, Oxford, Cambridge, ACS, and the named Japanese newspaper and medical databases are manual-only: OA fetch or a file the user saves. Index databases have no full text; resolve the DOI and run `route --doi`.

## access.py

Fail closed. With no approved `access-config.json`, `access.py` connects to nothing and exits 3.

The user, after reading the terms, runs `init-config <topic_dir> (--allow-tdm-api | --allow-browser-session) --i-accept-terms` and, for the browser path, `login`. The agent does not run either command. This is the same boundary as `DEEPSEARCH_ALLOW_PRIVATE`.

`fetch <topic_dir> (--doi DOI | --url URL | --from-queue) [--no-browser] [--max-items N]` then uses only the paths the user enabled:

- Official TDM APIs: Elsevier (`DEEPSEARCH_ELSEVIER_API_KEY`, optional `DEEPSEARCH_ELSEVIER_INSTTOKEN`), Springer Nature (`DEEPSEARCH_SPRINGER_OA_API_KEY` / `DEEPSEARCH_SPRINGER_TDM_API_KEY`), Wiley (`DEEPSEARCH_WILEY_TDM_TOKEN`). A one-page preview or an empty JATS body is not saved as the full text; the run tries the next path.
- A dedicated Playwright profile under the OS user state directory (`…/deepsearch/browser-profiles/<name>`), not the daily browser. Sandbox on, pipe transport, service workers blocked, no `--no-sandbox` and no remote debugging port. Every redirect hop is checked again. A CAPTCHA or an expired login stops the run (exit 3). Profiles stay out of the repository, the topic, `~/research`, and `.research`.

Saved files join `sources/` through the same checks as `fetch.py`. Playwright missing, no GUI, or no entitlement falls back to `biblio.py queue`, a file the user saves into `inbox/`, and `ingest.py --inbox --move-processed`. `status` prints whether settings exist, not secret values. `fetch` refuses TDM and institutional-browser retrieval for a manual-only publisher and leaves the item on the queue. If every queued item is manual-only, it exits 3. SAGE and Oxford AI-use warnings, and the IEEE note that the official API returns full text only for OA items, appear in `warnings`.

## report.py, digest.py, and watch.py

- `scripts/report.py <topic_dir> [--check] [--strict-paper-check]` verifies `extracts.json` and writes `report.html`. A cited paper shows `データ整合性` from `paper-checks.json`.
- `scripts/digest.py add <topic_dir> [--round N] [--by name]` appends search-hit JSON from stdin to `queries.jsonl`.
- `scripts/digest.py <topic_dir> [--check] [--strict-paper-check]` verifies every explanatory sentence and writes `digest.html`.
- `scripts/watch.py add|list|check` reads RSS and Atom, including gzip. It rejects a feed that declares DOCTYPE or ENTITY, and a feed URL that contains whitespace or control characters. It uses the same public http(s) check and connect-time IP pin as `fetch.py`.

`dashboard.py` is not bundled. One investigation does not need a cross-topic history page. The cross-topic shelf (`imogui`) is not bundled either; single-topic Gear 3 stays in this folder.

## Gear 2 and Gear 3 scripts

Gear 1 uses the scripts above. The rest are specified in [gear2.md](gear2.md) and [gear3.md](gear3.md). Match each script's `--help`.

| Script | Subcommands | Document |
|---|---|---|
| `corpus.py` | `rebuild`, `states` | gear2 |
| `jobs.py` | `init`, `commit`, `read`, `list` | gear2 |
| `frontier.py` | `init`, `next`, `lease`, `record`, `gen`, `thaw`, `entity`, `issue`, `escalate`, `probe`, `brief`, `seal-prediction` | gear2 |
| `adapter.py` | `init-config`, `status`, `resume`; `audit-external` | gear2, gear3 |
| `ledger.py` | `init`, `add-fact`, `tombstone-fact`, `add-derived`, `tombstone-derived`, `add-prediction`, `add-assumption`, `add-rival`, `verify` | gear3 |
| `article.py` | `check`, `compile` | gear3 |
| `experiment.py` | `approve`, `run-t0`, `run-t1`, `run-t2`, `verify` | gear3 |
| `audit.py` | `premise`, `pack`, `verify-pack`, `blind-generate`, `blind-grade`, `open-test`, `verdict` | gear3 |
| `view.py` | `build` | gear3 |
| `premises_watch.py` | `propose`, `approve`, `reject`, `pause`, `list`, `check`, `escalate`, `dismiss` | gear3 |
| `scholar.py` | `search`, `catalog`, `search-url` | gear2 |
| `biblio.py` | `export`, `prisma`, `queue`, `route` | gear2 |
| `access.py` | `status`, `fetch`; user-only `init-config`, `login`, `logout` | gear2 |
| `paper_check.py` | `check`, `status`, `verify-topic` | paper-check |

`_core.py` is a library, not a command: destination checks, origin normalization, quote verification, `sources/` hashes, and atomic writes. Exit 0 is success, 1 is a check or input failure, 2 is usage. Exit 3 from `frontier.py` or `adapter.py` is a rule refusal. `experiment.py` uses 3 for missing T1 approval and 4 for missing T2 isolation.
