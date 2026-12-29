# Deterministic paper-data checks

A paper used as evidence is not finished when a number appears in the text. Check the numbers that support the conclusion, and the official record, and show that status in the output.

`paper_check.py` judges only checks that a calculator, a byte string, and an official record would repeat the same way. It does not judge the author's intent. A failed check marks the cell or the paper record as outside the evidence set.

## Seven checks

`scripts/paper_check.py` uses the standard library. It reads published table files and bibliographic ids.

| Check | What it tests | When it fires |
|---|---|---|
| Open data | Whether a numeric table (CSV, TSV, XLSX, and similar) is present | Missing data is `公開データなし`, not an anomaly. It lowers the evidence grade. |
| Named RNG streams | Affine match to NumPy `PCG64` / `RandomState`, R, or MATLAB streams, and volatile random formulas in XLSX | At least 6 consecutive values, within the rounding and residual thresholds |
| Repeated fractional parts | Matching fractional parts of 4 or more digits across columns, including a constant integer shift | Trailing zeros and 3 or fewer fractional digits are ignored. The null probability must be below one in a million. |
| Midpoint and alternate-point interpolation | Midpoints of three repeated columns, and alternate-point means in a time series | Even time or index axes and low-precision data are excluded |
| Scaled copies | A column equal to `a + bX` of another column | At least 6 points and 5 distinct values, all within rounding |
| Context-free arithmetic | GRIM contradiction of an integer-sample mean, a probability outside its range, a composition ratio over 100% when `--composition-cols` names those columns, and a SHA-256 duplicate of another file | Ratios that can honestly exceed 100% are not judged |
| Audit feed and retraction | `--audit-feed` reads a prior audit JSON or JSONL. `--check-remote` asks Crossref and OpenAlex for a retraction or expression of concern | `unknown` is not recorded as `clear` |

If the external checker `mekiki` is installed, `paper_check.py` confirms its `scrutinize` and `paper` commands, then merges its results into `paper-checks.json`.

## Commands

By default `paper_check.py` makes no network request. `--check-remote` is the only path that queries Crossref or OpenAlex, so an unpublished identifier is not sent out unless that flag is set.

```bash
python3 "<skill_dir>/scripts/paper_check.py" check <topic_dir> --source <saved file> --doi <DOI> --data-file <table> [--grim "N=12,mean=3.42"] [--check-remote]
python3 "<skill_dir>/scripts/paper_check.py" check <topic_dir> --source <saved file> --doi <DOI> --no-open-data [--check-remote]
python3 "<skill_dir>/scripts/paper_check.py" status <topic_dir> --json
python3 "<skill_dir>/scripts/paper_check.py" verify-topic <topic_dir> --require-checked
```

## Status shown on the page

Results are stored in `<topic_dir>/paper-checks.json`. `report.py` and `digest.py` print one of these lines on a paper citation:

- `データ整合性: 未確認`
- `データ整合性: 公開データなし`
- `データ整合性: チェック通過（項目リスト）`
- `データ整合性: 異常あり（詳細）`

`チェック通過` means the deterministic checks that ran passed. It does not prove the paper's claim. `公開データなし` means the claim rests on the authors' reported values.

A paper marked `異常あり` cannot stay as current evidence. `report.py`, `digest.py`, and `ledger.py verify` exit 1 if that paper supports a `根拠あり` claim, a `digest.json` sentence, or an active `ledger/facts.jsonl` fact. Drop the claim, lower it to `一部のみ` or `根拠なし`, or tombstone the fact. `--strict-paper-check` also stops when a cited DOI has not been checked.
