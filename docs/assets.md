# 配布する asset の補足

skill ごとの取り込み元・pin の経緯・有効化の注意をまとめます。導入と操作は [README](../README.md) を参照してください。

Anago はレビュー／ワークフロー skill を自リポジトリで管理する。このリポジトリでは CLI 委譲用 harness skill（`skills/pi`、`skills/codex`、`skills/claude`、`skills/cursor`、`skills/omp`）を管理する。
各 harness skill は単一の `SKILL.md` で CLI の起動、権限、workspace、入出力、検証、native session の再開を扱い、task prompt、review lens は同梱しない。
`big-bang`・`claude`・`cursor`・`codex`・`pi`・`omp` を配布するときは、共通の履歴管理を担う `harness-sessions` も有効にします。
履歴は対象 workspace 内の呼び出し元 harness directory に保存します（例: `.hermes/agent-sessions/cursor/`）。
同じ directory の `.gitignore` で `/agent-sessions/` を除外し、native session ID、決定事項、検証結果、次の作業を残します。
Big Bang の初回・継続待機は10分以上とし、タイムアウト後は状態を確認して待機継続・助言・中断を判断します。
`omp` は Oh My Pi CLI の実行・再開を扱います。既存環境では `agents on omp harness-sessions` を実行してから `agents` で配布します。

`design-docs` は設計判断と代替案の比較を含む日本語の設計文書を作成します。
ページ数は設計内容に応じて決め、ユーザーがページ数を指定した場合のみその指定に従います。シーケンス図やクラス図などの図はMermaidで記述します。
既存環境では `agents on harness-sessions design-docs` を実行してから `agents diff` / `agents` を実行します。

`deepsearch` は [MaryCache/imozuru](https://github.com/MaryCache/imozuru) の commit `d33a9d8b261293b6051ec74f135f6b726d58b1be`（2.3.3）を基にしたローカルスキルです。
直前の適応元 `30c3b59a076ce228f05aa3036809297422f23dee` から、gzip の展開、一時障害の再試行、DOI または PMCID が一致する公開版と HAL `/document` の取り直し、ハングルを含む PDF の下限、字幕の `DEEPSEARCH_YT_LANGS`、非分かち書き題名の引き直し、引用照合の NFC、言語の `lang` 属性、ブラウザ保存を取り込む `ingest.py` を足しています。手順の詳細は `references/tools.md`、`references/multilingual.md`、`references/output-formats.md`、`references/watch.md` に分け、調査の保存先は作業プロジェクト内の `.research/<topic>/` のままです。
取り込み済みの修正には、日本語を含む URL と W で始まる題名での停止回避、http(s) 以外と手元・内側の宛先の拒否、つなぐ直前の引き直しと IPv6 から IPv4 への短い待ち、PMC を Europe PMC の全文 XML から取ること、YouTube 自動字幕を動画の元の言語に限ること、和文・中文・ハングルが3割を超える PDF の下限 1,000 字、保存名と抜き書きパスの境界検査、検索結果の URL・本文・フィードを他人の入力として扱う検査、OCR の言語選択と低い確信度の拒否、止めたあとの詳細レポート（`digest.py`）、原文の改行を LF にそろえること、Markdown の箇条書きにまたがる抜き書きの照合、保存先に同名フォルダがあるときの拒否、`pdftotext` が無いときの pdfminer.six、数の直前の負号を落とした抜き書きの拒否、双方向制御文字をエスケープした保存名の検査、取得記録への時刻、Playwright で外のページを開くときの明示的なサンドボックス（起動できなければ `--no-sandbox` を足さずユーザーのブラウザへ切り替える）が含まれます。履歴を横断するダッシュボード（`dashboard.py`）は、調査1件の手順に使わないため同梱していません。
スキル本文・補足資料・コード内の説明は英語にし、調査結果・調査マップ・HTMLレポートは日本語で出力します。引用原文は保持し、日本語訳を添えます。
調査資料は作業プロジェクト内の `.research/<topic>/` に保存します。`/deepsearch <topic>` で原典をたどる調査、`/deepsearch watch <topic>` で登録したRSS/Atomの新着を確認できます。
資料取得・引用照合・更新確認・引用追跡のスクリプトとMITライセンスを同梱しています。
英語の手順と日本語の成果物へ改変して同梱しているため、`sources.toml` には登録しません。上流の更新は自動では取り込みません。
既存環境では `agents on deepsearch` を実行してから `agents diff` / `agents` を実行します。

`summary` は `/summary` で現在の会話を引き継ぎ用の要約にまとめ、新しいセッション・別 harness・分岐先の agent が作業を継続できるようにします（保存先は OS の一時ディレクトリ）。
長くなった orchestrator セッションのトークン消費を抑えるため、タスクの区切りで要約して新しいセッションに切り替えます。
有効にするには `agents on summary` を実行します。

Herdrの操作skillは公式リポジトリをcommit `fc0f99a5c54e40e60270c4f91c20ebaef03bb924`で固定して取り込みます。
`skills/herdr` の tree は直前の pin `e8d7d9705a7a2c89cef4dd42079379f05685af87` と同一です。進めた差分は、Copilot の作業状態と権限の検出、OSC 7501 の program status、pane の識別と状態です。待機時間の要件は変わりません。
このskillは`HERDR_ENV=1`のmanaged pane内だけで動作し、実際のcommand構文はinstalled `herdr` binaryのhelpを正とします。

unslopのskillは https://github.com/heydamir/unslop をcommit `8091f22aaf303843caf45528541f746b4767e3de`で固定して取り込みます。
vibecodedなUIを、製品に合う画面へ直すskillです。ライセンスは CC-BY-4.0 です。
直前の pin `620163eedb3529d9cd23a3994ed8d287d06f760d` から、韓国語・日本語・中国語の指針、ヘブライ語の書体と句読点、file stylesheet の snapshot、story server の MIME と壊れた URL・ディレクトリの拒否を取り込みます。
path は `skills/unslop`、配布先は `skills/unslop` です。SKILL.md の相対参照（agents/・references/・scripts/）をそのまま配布します。

ponytailのskillは公式リポジトリをcommit `ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10`（v5.3.3 の 4 commit 後）で固定して取り込みます。
6本（`ponytail`、`ponytail-review`、`ponytail-audit`、`ponytail-debt`、`ponytail-gain`、`ponytail-help`）を `sources.toml` に記載し、既定の有効化は `ponytail` と `ponytail-review` のみです。
6本の skill tree は直前の pin `96608e078b2d5ea607c5c3b8b5a54d1c1fba6846`（v5.3.3）と同一です。進めた差分は、取り込まない hook の stdin の UTF-8 decode と band import の修正、README の Braids です。

yomiyasuのskillは公式リポジトリをcommit `3979c750b5e1fe9892bd47bb354f0fb51d534ff2`（v3.4.1）で固定して取り込みます。
直前の pin `fbd4e420fb71a6ba90f475898cf611ccb6a08cb2`（v3.4.0）から、配布する差分は version、diff が再び出す時刻・負号・入れ子の主語・保証の候補、▲△ の読み、slide_comma の切り出しです。ファイルの追加と削除はなく、path は `skills/yomiyasu` のままです。
スキル本体は `skills/yomiyasu/` にあり、SKILL.md の相対参照（references/・scripts/・assets/）をそのまま配布します。
lint が Unicode 由来の絵文字表を埋め込んでいるため、skill ディレクトリ内の `LICENSE`（MIT）と `UNICODE-LICENSE.txt`（Unicode License V3。リポジトリルートと同一）も一緒に配布します。vendored の本文は編集しません。
frontmatter の `allowed-tools` は Claude Code 向けで、スクリプト経路に `${CLAUDE_SKILL_DIR}` を使います。Claude Code 以外ではこの変数は展開されないため、SKILL.md の指示どおりスキルディレクトリの絶対パスに置き換えて実行します。

mattpocock/skills は commit `3e16bfae7f8810fc16e49adce5e7fe0773c79762` で固定します。
直前の pin `58af1d77d729302e277e034758973e42561a63f8` から、登録済み skill で変わったのは次です。`ask-matt` と `implement` は ticket と spec を一緒に読みます。`implement-spec` はデバッグも subagent に任せ、draft PR の本文を書き直してから ready にします。`domain-modeling` と `setup-matt-pocock-skills` は bounded context を基準にします。`improve-codebase-architecture` は grilling と一緒に domain-modeling を読みます。`prototype` は手順を LOGIC.md と UI.md に任せます。`wayfinder` の prototype ticket は prototype skill に従います。`retro` は writing-for-agents を steering file の style guide として使います。`grilling` は探索中の subagent が戻るまで質問しません。`handoff` は書いた日時と、記述が古くなり得ることを先頭に書きます。`teach` は参照のない GLOSSARY-FORMAT.md を外します。`wizard` は dim が使えない端末でも動きます。未登録の in-progress `perfect-docs` と `chief-of-staff` は登録しません。`ask-matt` は `chief-of-staff` へ経路を持たないため、その skill は pin しません。
upstream は `resolving-merge-conflicts` を `daa01d8` で削除しました。archived のドキュメントは「後継 skill はない」と明記しているため、その path は再登録しません。
`d81f3a183412` で engineering に昇格した `implement-spec`、`pr`、`retro` を登録し、`ask-matt` が指す経路と揃えています。既定の有効化はいずれも `true` です。
domain 文書のファイル名は、外部 skill の指示上 `CONTEXT.md` / `CONTEXT-MAP.md` から `GLOSSARY.md` / `GLOSSARY-MAP.md` に変わっています。
