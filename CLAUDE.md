# CLAUDE.md — GeoHierarchy

## このリポジトリの目的
G7各国と中国・インド・韓国の行政区画と主要都市を、3つの階層で学ぶ地図アプリ（React + Vite + Leaflet、bun）。GitHub Pages で公開する。

## セッションの始め方・終え方
1. 最初に `docs/HANDOFF.md` を読む。設計上の決定事項は `docs/ROADMAP.md`、データの出典は `docs/DATA_SOURCES.md`。
2. 作業の終わりに `docs/HANDOFF.md` を更新し、設計上の決定は `docs/ROADMAP.md` に追記する。

## 判断の既定値
- データの選定は `docs/ROADMAP.md` の基準（R1・R2・R2′・R3）に従う。基準に当てはまらない例外は、理由を記して `data-src/fua-exclusions.json` などに残し、作業を続ける。
- 見た目の変更は、本人の過去の要望（境界線の視認性、シンプルでわかりやすいデザイン）を優先する。
- 本人に確認するのは、公開・デプロイ、ライセンスや帰属表示に関わる判断、対象国の追加・削除のとき。

## 作業の原則
- 変更後は `bun run lint`、`bun run validate`、`bun run test`、`bun run build` を通す。
- 統計値には出典 ID・基準日を付ける。一次資料で照合していない値は、その旨を `via` に明記する。
