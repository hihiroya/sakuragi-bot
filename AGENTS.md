# AGENTS.md

`sakuragi-bot` の AI コーディングエージェント（Antigravity / Gemini 等）向けリポジトリ規約です。

## プロジェクト概要

Google Calendar の当日予定を取得し、Discord Webhook へ日次投稿する TypeScript (ESM / Node.js) 製 Bot です。
通常運用は `.github/workflows/daily-agenda.yml` で毎日自動実行されます。

- 構成詳細: `docs/architecture.md`
- 運用・セキュリティチェックリスト: `docs/operations.md`

## 標準コマンド（変更後は必ず全通過を確認）

```bash
npm run security:lockfile
npm run security:audit
npm run build
npm test
npm run test:coverage
```

## セキュリティ不変条件（絶対に違反しないこと）

1. **npm サプライチェーン保護を維持する**
   - `.npmrc` の `ignore-scripts=true`、`allow-git=none`、`allow-remote=none`、`allow-file=none`、`allow-directory=none` を緩めない。
   - `package.json` / `package-lock.json` に npm レジストリ（`https://registry.npmjs.org/`）以外の依存を追加しない（`npm run security:lockfile` で検証）。
   - `npm ci` / `npm install` 実行時は `--ignore-scripts` を維持する。
2. **シークレットとログ出力を厳格に扱う**
   - `config.json`、Google サービスアカウント JSON、Discord Webhook URL 等の実値をコミット・ログ出力・テストフィクスチャに絶対に含めない。
   - Discord Webhook URL のドメイン検証（`discord.com` / `discordapp.com`）および `allowed_mentions` 抑止を弱めない。
3. **GitHub Actions のハードニングを維持する**
   - すべての `uses:` は **フルコミット SHA ピン留め**（末尾に `# vX.Y.Z` コメント併記）にする。
   - ワークフローのトップレベルは `permissions: contents: read` を原則とし、書き込み権限が必要な場合は最小限のジョブ単位に限定する。
   - `actions/checkout` には必ず `persist-credentials: false` を設定する。
   - 公開リポジトリのため、**`pull_request_target` は使用しない**。
   - `${{ github.event.* }}` 等の外部入力を `run:` シェルスクリプトへ直接展開せず、必ず `env:` 経由で渡す。
   - ワークフロー変更時は `zizmor`（`.github/workflows/zizmor.yml`）の指摘がゼロになることを確認する。
4. **テストと設計の原則**
   - 外部 API（Google Calendar / Discord）や現在時刻に依存する処理は `src/dependencies.ts` の `DailyAgendaDependencies` 経由で差し替え可能に保つ。
   - ユニットテストはネットワークアクセスなしで完結させる。

## 自動セキュリティ対応

脆弱性検知（`npm audit` / Dependabot / CodeQL / `zizmor`）や Dependabot の失敗 PR を修復する場合は、`.agents/skills/security-remediation/SKILL.md` の手順に従ってください。
