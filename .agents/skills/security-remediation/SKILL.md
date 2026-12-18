---
name: security-remediation
description: Runbook for autonomously triaging and fixing npm audit vulnerabilities, failing Dependabot PRs (including major upgrades like vitest), CodeQL alerts, and zizmor GitHub Actions security findings in sakuragi-bot.
---

# Security Remediation Runbook

`sakuragi-bot` におけるセキュリティアラート・脆弱性・Dependabot PR 失敗を安全かつ決定論的に自動修復するための手順です。

## 1. 現状把握

以下を実行し、発生している問題をすべて洗い出す。

```bash
npm run security:lockfile
npm audit --audit-level=low
gh pr list --state open --label dependencies
```

## 2. 依存関係・脆弱性の修復手順

### パターン A: パッチ/マイナー更新で解決できる脆弱性
1. `npm audit` の出力から対象パッケージ（runtime か devDependency か）を確認する。
2. `npm update` または `package.json` のバージョン更新を行い、`--ignore-scripts` を付けて `package-lock.json` を再生成する。
   ```bash
   npm install --ignore-scripts
   ```
3. `package-lock.json` が `https://registry.npmjs.org/` のみを参照していることを `npm run security:lockfile` で検証する。

### パターン B: 相互依存パッケージのメジャー更新（例: `vitest` / `@vitest/coverage-v8`）
1. peerDependency を共有するパッケージ群は **必ず同時に** 同じメジャーバージョンへ更新する。
2. 更新後に `npm run build` / `npm test` / `npm run test:coverage` を実行し、破壊的変更（設定キーや型変更など）があれば `vitest.config.ts` や `tests/` を最小限の差分で追従させる。
3. 既存の Dependabot PR を置き換える場合は、PR 本文に `Closes #XX` ではなく関連 PR 番号を明記し、マージ後に不要な旧 PR をクローズできる状態にする。

## 3. CodeQL / zizmor 指摘の修復手順

- **CodeQL (`javascript-typescript`)**:
  - 入力検証（URL・日付・JSON パース）、正規表現 ReDoS、ログへの機密情報混入を確認し、最小限の変更で修正＋ユニットテストを追加する。
- **CodeQL (`actions`) / `zizmor`**:
  - 未ピン留めの `uses:` → 対象リリースタグの **フルコミット SHA** に置換し、末尾に `# vX.Y.Z` コメントを付ける。
  - `permissions` の過剰付与 → トップレベル `contents: read`、ジョブ単位で必要最小限のみ指定。
  - テンプレートインジェクション → `${{ ... }}` を `env:` に移し、シェル内では `"$VAR"` で参照する。
  - `actions/checkout` → `persist-credentials: false` を必ず指定する。

## 4. 最終検証（すべて必須）

PR 作成前に以下をすべて実行し、exit code 0 を確認する。

```bash
npm run security:lockfile
npm run security:audit
npm run build
npm test
npm run test:coverage
```

完了後、変更理由・検証結果・残存リスク（あれば）を日本語でまとめた PR を作成する。
