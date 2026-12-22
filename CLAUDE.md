# skill-matrix

ロードマップをマスタとして、学習ログを AI（Claude Code / ChatGPT）に読ませて理解度を判定させ、分野 × 詳細項目の理解度マトリクスと学習パスを
静的サイトで見せる自分専用のツール。データはリポジトリ内の JSON（`data/`）、検証は Go の CLI と CI。
**2026-09-23 に「公開する Web サービス」から絞り込んだ**（`logs/decisions.md`）。サーバ・DB・ログイン・非同期判定の実装は消さずに棚上げ中（`SPEC.md` §10）。

共通の決まり（始めに読む物・文書の役割・進め方・Git・個人情報）は `../CLAUDE.md`。自動で読まれる。ここには、このアプリだけの決まりを書く。

## 守ること

- **API キーをどこにも置かない。** v1 は Claude API を呼ばない（判定は Claude Code / ChatGPT のサブスクリプション内）。
  v2 でバックエンドを戻すときも、Claude API は必ずバックエンドから呼び、フロントエンドに `ANTHROPIC_API_KEY` を持たせない。
  `.env` はコミットせず `.env.example` だけ置く（棚上げ中の `backend/.env.example` はそのまま）
- **学習ログの本文をリポジトリに置かない。** 正本は `~/workspace/study`（Private）。判定は `evidenceRefs` で出どころを指すだけ（`SPEC.md` §3.3）。
  **判定（`data/judgments/`）と理解度（`data/state.json`）は実物をコミットする。** これは `../CLAUDE.md`「実データをコミットしない」の
  意図した例外で、条件は3つ：本文を置かない／`rationale` と `evidenceRefs` は技術的な事実だけ（所属先・企業名・人名・転職活動・人事評価を書かない）／
  Public にする直前に全件を目で読む（`SPEC.md` §9）。`backend/testdata/` は引き続きダミーだけ
- **`data/roadmap.json` の文字列（`verifyBy` / `outcome` / `goal` / `description`）にも同じ縛りを掛ける。** 所属先・企業名・人名・転職活動・人事評価を書かず、
  `verifyBy` は技術的な検証条件だけを書く（「面接想定で説明する」ではなく「ADR を見ずに設計理由とトレードオフを自分の言葉で説明できる」）。
  そうした文脈は study 側に置く（`logs/decisions.md` 2026-09-25「習熟度の正本を…移す」）
- **転職・面接の文脈と本人の名前を、コミット対象のファイル・コミットメッセージ・PR 本文（タイトルを含む）のどこにも書かない。** リポジトリは Public で（2026-09-27）、
  公開ビューの読み手は SNS・個人サイトから来た人や友人も含む。書く必要があるときは「本人」「人に見せる」「個人の文脈」と言い換える。
  例外は、禁止語を並べるルールの文（この節の上の行など）、公開ビューの読み手の 1 人としての「採用担当者」、
  GitHub のユーザー名（リポジトリの URL・Go のモジュールパス等。消せない）（`logs/decisions.md` 2026-09-27「公開向けの書き方」）
- **`data/judgments/` は追記のみ、`data/state.json` は手で編集しない**（`recalc` が書く）。習熟度・ロードマップ・判定の決まりは `.claude/rules/judgment-data.md`
- **棚上げしたコード（`SPEC.md` §10 の一覧）は消さない。** 計算・検査・棚上げ・DB テストの決まりは `.claude/rules/code.md`
- ファイルを Read・Edit・Write で触ると自動で読まれる。`judgment-data.md` は `data/`・`prompts/`・`backend/`・`frontend/src/`、`code.md` は `backend/`・`frontend/` を触ったとき。`sed` や CLI で書き換える前と、設計だけを話すときは、先に自分で読む

## 開発ダッシュボード

決まりは `.claude/rules/dashboard.md`（`dashboard/` と CI の定義を触るときに自動で読まれる）。`TODO.md` の見出し・`HANDOFF.md` の節名・CI のジョブ名を変えるときも先に読む。

## Claude Code の設定

このリポジトリ固有の部品：

| 種別 | 中身 | 出どころ |
|---|---|---|
| `pending-count.sh` | 未判定の学習ログの本数を起動時に提示（SessionStart。`skillmatrix pending --count`。`sources.local.json` が無ければ何も出さない） | このリポジトリ（`.claude/hooks/`） |
| `/judge-log` | 学習ログを判定して `data/judgments/` に 1 ファイル書く。`prompts/judge.md` を読ませる入口だけで、基準は書かない | このリポジトリ（`.claude/skills/judge-log/`） |
