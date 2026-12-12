最終更新：2026-12-13

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

***

<p align="center">
  <strong>AUTOMATE GO TEST COVERAGE TO 90%+!</strong>
</p>

<p align="center">
  <a href="https://github.com/agenvoy/skill-go-coverage-generate/releases"><img src="https://img.shields.io/github/v/tag/agenvoy/skill-go-coverage-generate?include_prereleases&style=for-the-badge" alt="Version"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-go-coverage-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a>
</p>

***

> 関数単位のギャップ分析、テーブル駆動テスト生成、自動検証を備えた Go テストカバレッジスキル

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)

## 機能

> `git clone https://github.com/agenvoy/skill-go-coverage-generate ~/.claude/skills/go-coverage-generate` · [ドキュメント](./doc.ja.md)

- **関数単位のカバレッジ分析** — Go のカバレッジ計測を実行して関数ごとの数値を解析し、90% 未満のファイルと関数を特定します。
- **テーブル駆動テスト生成** — 正常系、nil 入力、境界条件、エラーパスを網羅するテーブル駆動テストを自動生成します。
- **柔軟なパッケージ範囲指定** — オプションのターゲットパスにより、単一パッケージ、サブツリー、またはモジュール全体を一括で分析できます。
- **スマート除外と品質ゲート** — 生成コードや main エントリーポイント、init 関数を自動除外し、生成後にビルドとカバレッジ改善を検証します。

## アーキテクチャ

> [完全なアーキテクチャ](./architecture.ja.md)

```mermaid
graph TB
    A[対象パッケージパス] --> B[フェーズ 1：ソース探索]
    B --> C[フェーズ 2：カバレッジ分析]
    C --> D[フェーズ 3：テスト生成]
    D --> E[フェーズ 4：ビルド・カバレッジ検証]
```

## ライセンス

本プロジェクトは [MIT LICENSE](../LICENSE) の下で公開されています。
