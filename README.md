# renovate-config

[![Validate Renovate Config](https://github.com/omega-takai/renovate-config/actions/workflows/validate.yml/badge.svg)](https://github.com/omega-takai/renovate-config/actions/workflows/validate.yml)

`omega-takai` 用の Renovate 共有プリセットです（Renovate v45系 / `config:best-practices` ベース）。

## プリセット一覧

| プリセット | 参照記法 | 役割 |
| :--- | :--- | :--- |
| `default.json` | `github>omega-takai/renovate-config` | Public リポジトリ向けの標準設定 |
| `app.json` | `github>omega-takai/renovate-config:app` | Web アプリ向けに本番依存も含め完全ピン留め（`:pinAllExceptPeerDependencies`） |
| `private-free.json` | `github>omega-takai/renovate-config:private-free` | GitHub Free の Private リポジトリ向けに `platformAutomerge: false` を上書き |

## 利用例

利用先リポジトリの `.github/renovate.jsonc` に以下を配置します。

### 1. Public リポジトリ標準

```jsonc
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>omega-takai/renovate-config"
  ]
}
```

### 2. Public Web アプリ（本番依存も完全ピン留め）

```jsonc
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>omega-takai/renovate-config",
    "github>omega-takai/renovate-config:app"
  ]
}
```

### 3. GitHub Free の Private リポジトリ

```jsonc
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>omega-takai/renovate-config",
    "github>omega-takai/renovate-config:private-free"
  ]
}
```

（Web アプリの場合は `"github>omega-takai/renovate-config:app"` もあわせて追加します。）

## 主な挙動（`default.json`）

- **ベース設定**: `config:best-practices`（Actions/Docker のダイジェスト固定、npm 3日待機、`:pinDevDependencies`、`:maintainLockFilesWeekly`、`:configMigration`、`abandonments:recommended`）
- **スケジュール・ノイズ制御**: `timezone: "Asia/Tokyo"`、週1回・土曜 0〜5時台（`* 0-5 * * 6`）、`prHourlyLimit: 2`、`prConcurrentLimit: 5`
- **セキュリティ**: 全体 `minimumReleaseAge: "3 days"`、`internalChecksFilter: "strict"`、`vulnerabilityAlerts.enabled: true`
- **承認制とグルーピング**: `major` 更新は Dependency Dashboard での手動承認制（`dependencyDashboardApproval: true`）。ESLint 関連パッケージは `eslint` グループへ集約
- **自動マージ**: `automergeType: "pr"`、`platformAutomerge: true`、週次 `lockFileMaintenance` 自動マージ。以下は `minimumReleaseAge: "7 days"` 経過後に自動マージ対象になります
  - `@types/**`（`minor` / `patch`）
  - `devDependencies`（`minor` / `patch`）
  - `1.0.0` 以上の依存（`minor` / `patch`）

## GitHub 側の前提設定と注意事項

1. **Mend Renovate App の導入**: 対象リポジトリへ [Mend Renovate](https://github.com/apps/renovate) をインストールしてください。
2. **セキュリティ機能の有効化**: リポジトリの Settings で **Dependency graph** と **Dependabot alerts** を有効化してください。
3. **Public / Pro 以上の自動マージ前提設定**: `platformAutomerge: true` を安全に使うため、以下を必ず設定してください。
   - **Allow auto-merge** および **Automatically delete head branches** を有効化
   - **Rulesets** で CI（型チェック・Lint・テスト等）の **Required Status Checks** を必須化
   - > **注意**: Required Status Checks が未設定のまま `platformAutomerge: true` を有効にすると、CI 失敗時でも自動マージされる恐れがあります。
4. **GitHub Free の Private リポジトリ**: GitHub ネイティブの Auto-merge と Rulesets が使えないため、必ず `github>omega-takai/renovate-config:private-free` を併用してください（Renovate 自身が CI 通過後にマージします）。

## 任意オプションの追記例

必要に応じて利用側の `.github/renovate.jsonc` に追記できます。

- **GHCR / Quay / ECR 等でリリース日時が返らず更新が保留される場合**:
  ```jsonc
  "packageRules": [
    {
      "matchDatasources": ["docker"],
      "minimumReleaseAgeBehaviour": "timestamp-optional"
    }
  ]
  ```
- **実験的セキュリティ機能（導入後に誤検知・PM互換性を確認推奨）**:
  ```jsonc
  "osvVulnerabilityAlerts": true,
  "minimumReleaseAgePackageManagerSync": true
  ```

## ローカル検証

```bash
npx --yes --package renovate@latest -- renovate-config-validator --strict default.json private-free.json app.json .github/renovate.jsonc
```

## LICENSE

MIT
