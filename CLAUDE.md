@AGENTS.md

<!-- 決まりの正本は AGENTS.md（どの会社の AI も読む）。この下は Claude Code だけの決まり。無ければ何も書かない -->

# skill-matrix

<!-- 上の見出しは消さない。開発ダッシュボード（dashboard/update.mjs）が、このファイルの先頭の見出しからアプリ名を取る -->

## Claude Code だけの決まり

- PR の作成からマージまでは `apps-workflow:pr-flow`、引き継ぎは `apps-workflow:handoff`、判断の記録は `/decide` を使う
- 新しい画面を作る・大きく作り替えるときは、先に `frontend-design` を呼ぶ。画面を変えた PR は `apps-workflow:look` の「B 毎回の点検」を通す
- 見せ方や仕組みの方向が 2 つ以上あり、好みか設計判断が要るときは、`apps-workflow:compete`（複数の AI に案を作らせて比べる）を 1 行で提案し、OK をもらってから始める
- アプリを初めて公開する前・危なさが「高」の PR・ユーザーが「レビューして」と言ったときは、スキル `ask-other-ai` の「アプリのレビュー」のとおりに、ほかの会社の AI にもレビューさせる
- Codex は `apps-workflow` の `codex-run.sh` を通して呼び、`codex exec` を直接組み立てない
- ファイルの変更は Edit / Write で行う（シェルでの書き換えは auto モードの審査に止められることがある）
- `.claude/rules/` は、ファイルを Read・Edit・Write で触ると自動で読まれる。`judgment-data.md` は `data/`・`prompts/`・`backend/`・`frontend/src/`、`code.md` は `backend/`・`frontend/`、`dashboard.md` は `dashboard/` と CI の定義を触ったとき。`sed` や CLI で書き換える前と、設計だけを話すときは、先に自分で読む

## このリポジトリ固有の部品

| 種別 | 中身 | 出どころ |
|---|---|---|
| `pending-count.sh` | 未判定の学習ログの本数を起動時に提示（SessionStart。`skillmatrix pending --count`。`sources.local.json` が無ければ何も出さない） | このリポジトリ（`.claude/hooks/`） |
| `/judge-log` | 学習ログを判定して `data/judgments/` に 1 ファイル書く。`prompts/judge.md` を読ませる入口だけで、基準は書かない | このリポジトリ（`.claude/skills/judge-log/`） |
