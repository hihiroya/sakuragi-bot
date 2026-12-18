# GEMINI.md

このリポジトリでは [AGENTS.md](./AGENTS.md) を共通の正本ルールとして運用しています。作業前に必ず `AGENTS.md` のセキュリティ不変条件と標準コマンドを確認・遵守してください。

## Antigravity / Gemini 向け運用方針

- すべてのコード変更・依存更新は、直接 `main` に push せずフィーチャーブランチを作成して PR で提案すること。
- 依存関係の更新・脆弱性対応・CI セキュリティチェック失敗時は `.agents/skills/security-remediation/SKILL.md` を参照し、決定論的チェック（`security:lockfile`, `security:audit`, `build`, `test`, `test:coverage`）がすべて通る状態まで自律的に検証すること。
- 回答・PR 説明・コミットメッセージの補足は日本語で簡潔かつ正確に記述すること。
