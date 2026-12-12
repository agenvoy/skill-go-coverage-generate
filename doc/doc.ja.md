# skill-go-coverage-generate - ドキュメント
最終更新：2026-12-13

> [README](./README.ja.md) に戻る

## 前提条件

- Go ツールチェーン（`go test`、`go tool cover`、`go doc`、`go build`）
- `go.mod` を含む Go プロジェクト
- `SKILL.md` スキルを読み込める AI エージェント環境（Claude Code、Agenvoy など）

## インストール

### スキルディレクトリへクローン

```bash
git clone https://github.com/agenvoy/skill-go-coverage-generate ~/.claude/skills/go-coverage-generate
```

## 使用方法

### 基本（モジュール全体）

Go モジュールのルートからスキルを呼び出すと、デフォルトで `./...` をスキャンし、カバレッジ 90% 未満のファイルにテストを生成します：

```text
/go-coverage-generate
```

### 応用（パッケージ範囲の指定）

パッケージパスまたは glob を指定して分析・生成範囲を絞り込みます：

```text
# パッケージサブツリーを対象にする
/go-coverage-generate ./internal/service/...

# 単一パッケージを対象にする
/go-coverage-generate ./pkg/utils
```

### 検証ワークフロー

テストの生成または更新後、コンパイルとカバレッジの再計測を行います：

```bash
# モジュール全体のビルドを確認
go build ./...

# 対象範囲のカバレッジを再計測
go test -coverprofile=coverage_new.out -covermode=atomic ./internal/service/...
go tool cover -func=coverage_new.out
```

## CLI リファレンス

### 構文

| コマンド | 構文 | 説明 |
|----------|------|------|
| `/go-coverage-generate` | `/go-coverage-generate [target]` | Go パッケージのカバレッジを分析し、90% 以上を目指してテストを生成・更新 |

### パラメータ

| パラメータ | 必須 | デフォルト | 説明 |
|------------|------|------------|------|
| `target` | いいえ | `./...` | 対象パッケージパス。単一パッケージ（`./pkg/utils`）または再帰 glob（`./internal/service/...`）に対応 |

### ワークフローフェーズ

| フェーズ | 処理内容 | 使用コマンド |
|----------|----------|--------------|
| 1. 探索 | 対象ディレクトリ配下の非テスト Go ソースファイルを列挙 | `find "$TARGET_DIR" -name "*.go"` |
| 2. 分析 | カバレッジプロファイルを生成し 90% 未満のファイル・関数を抽出 | `go test -coverprofile=coverage.out -covermode=atomic`、`go tool cover -func` |
| 3. 生成 | 既存テストと `CHANGELOG.md` を確認しテーブル駆動テストを作成 | `go doc -all`、`grep -n "^func "` |
| 4. 検証 | ビルド成功、テスト通過、カバレッジ改善幅を確認 | `go build ./...`、`go test` |

### 除外対象

| パターン | 理由 |
|----------|------|
| `*_test.go` | 既存のテストファイル |
| `*.pb.go`、`*_generated.go` | 自動生成コード |
| `vendor/`、`.git/` | ベンダー依存関係および VCS メタデータ |
| `main.go` | 結合テスト領域 |
| `init()` 関数 | 単体テストで直接呼び出し不可 |
