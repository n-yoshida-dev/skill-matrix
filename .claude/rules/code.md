---
paths:
  - "backend/**"
  - "frontend/**"
---

# 計算・検査・棚上げのコード

- **理解度スコアの算出ロジックは純粋関数として分離する。** Go 側（`internal/domain`）は DB・HTTP・LLM クライアントを import しない。
  AI の出力（判定結果）は入力として受け取るだけにして、検証・集計・進捗率の計算は単体テスト可能に保つ。
  「今日」に依存する計算（鮮度・次にやること）は TypeScript 側の純粋関数に置き、DOM・ファイル読み込みを import しない（`SPEC.md` §5）
- **AI の出力を信用しきらない。** 形の検査（`internal/judgment`）と意味の検査（V1〜V8）を通し、
  想定外の項目 ID・範囲外レベルは弾いて `state.json` の `rejected` / `deferred` / `events[].violations` に残す。握りつぶし禁止
- ロジックを変更したら、対応する単体テストを同時に更新する
- **棚上げしたコード（`SPEC.md` §10 の一覧）は消さない。** テストを緑に保つための最小限の追随（型に 1 フィールド足す等）はしてよい。
  それ以上の手直しが要るなら、直さずに棚上げの範囲を見直す。Go 側の `Staleness` / `NextActions` 等は参照実装として残す（`SPEC.md` §5）
- **棚上げするコードは、使い続けるコードと同じ Go パッケージに置かない。** Go の import はパッケージ単位なので、同じパッケージにあると使わないつもりの依存まで付いてくる
  （PR #43 で `internal/llm` から形の検査を `internal/judgment` に切り出した。KNOWLEDGE.md 2026-09-26）
- **`backend/internal/store` を触る PR は、コミット前に手元でも DB テストを回す**（`docker compose up -d postgres` を立て、`TEST_DATABASE_URL` 付きで `go -C backend test ./internal/store/`。コマンドは HANDOFF.md §3）。
  Postgres が無いとこのテストは黙ってスキップされ、手元で全部通っても CI だけが落ちる（PR #41。KNOWLEDGE.md 2026-09-26）
