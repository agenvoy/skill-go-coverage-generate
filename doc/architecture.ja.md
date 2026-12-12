# skill-go-coverage-generate - アーキテクチャ
最終更新：2026-12-13

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    Input[対象パッケージ引数] --> Discovery[フェーズ 1：ソース探索]
    Discovery --> Analysis[フェーズ 2：カバレッジ分析]
    Analysis --> Filter{カバレッジ < 90%?}
    Filter -- はい --> Generation[フェーズ 3：テーブル駆動テスト生成]
    Filter -- いいえ --> Report[カバレッジ差分レポート]
    Generation --> Validation[フェーズ 4：ビルド・再計測]
    Validation --> Report
```

## モジュール：探索とカバレッジ分析

オプションの `target` 引数を解決して非対象ファイルを除外し、`go test` と `go tool cover` でファイル・関数単位のカバレッジギャップを算出します。

```mermaid
graph TB
    subgraph Discovery_Analysis[探索とカバレッジ分析]
        Target[target 解決、既定 ./...] --> Find[find で *.go を列挙]
        Find --> Exclude[*_test.go / *.pb.go / vendor を除外]
        Exclude --> Profile[go test -coverprofile=coverage.out]
        Profile --> Parse[go tool cover -func=coverage.out]
        Parse --> LowCov[90% 未満のファイル・関数を抽出]
    end
    GoMod[Go モジュールルート] --> Target
```

## モジュール：テスト生成と品質検証

関数シグネチャと既存テストを確認し、`CHANGELOG.md` の破壊的変更と照合したうえでテーブル駆動テストを生成し、ビルドとカバレッジ改善を検証します。

```mermaid
graph TB
    subgraph Generation_Validation[テスト生成と品質検証]
        Inspect[go doc / grep で関数シグネチャ抽出] --> CheckTest[既存 *_test.go と CHANGELOG.md を確認]
        CheckTest --> WriteTest[テーブル駆動テストケースを生成]
        WriteTest --> Build[go build ./... でビルド確認]
        Build --> ReMeasure[go test を再実行しカバレッジ差分を比較]
    end
    LowCov[低カバレッジ一覧] --> Inspect
```

## データフロー

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant Agent as エージェント実行環境
    participant GoTool as Go ツールチェーン
    participant Repo as 対象 Go プロジェクト
    User->>Agent: /go-coverage-generate [target]
    Agent->>Repo: 非テスト .go ソースを探索
    Agent->>GoTool: go test -coverprofile=coverage.out
    GoTool-->>Agent: coverage.out と関数別メトリクス
    Agent->>Repo: 低カバレッジのソースと既存 *_test.go を読込
    Agent->>Repo: テーブル駆動テストを作成・更新
    Agent->>GoTool: go build ./... とカバレッジ再計測
    GoTool-->>Agent: 検証結果とカバレッジ差分
    Agent-->>User: 改善前後のカバレッジと品質ゲート結果を報告
```
