# MineralManager

鉱物・化石コレクション管理アプリ。個人向け macOS デスクトップ版を起点とする初期方針を整理しました。技術選定・詳細設計はこれから行います。
オフライン利用を前提に、将来はクラウド同期・Web・iPhoneへ拡張する計画です。iPhone版も編集を含む標本管理の基本機能を備え、一括登録などの効率化機能はMac版を中心に検討します。
Windows・Androidなどへの将来の展開も妨げない設計方針です。

- [初期仕様と今後の検討事項](docs/specification.md)
- [質問・決定記録](docs/decisions.md)
- [既存実装の確認結果](docs/project-review.md)
- [初期版のたたき台（未承認）](docs/initial-release-proposal.md)
- [既存シートの項目と確認事項](docs/existing-data.md)
- [複数パーツの仕様と参考事例](docs/multipart-specimens.md)
- [メディア保存方針と容量対策](docs/media-storage.md)
- [技術構成・既存コード置換案（採用前）](docs/architecture-proposal.md)

以下は見直し前のひな形の説明です。セットアップ手順は未検証で、実装の大半はプレースホルダーです。

This repository contains a minimal scaffold for the MineralManager app.

## Setup

1. Install Node.js 20.
2. Run `npm install` (no external packages are included).
3. Generate the schema using `ts-node scripts/generate-schema.ts`.
4. Run tests with `npm test`.
5. Import CSV with `npm run import:csv`.
