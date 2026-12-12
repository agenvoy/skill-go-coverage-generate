最後更新：2026-12-13

> [!NOTE]
> 此 README 由 [SKILL](https://github.com/agenvoy/skill-readme-generate) 生成。

***

<p align="center">
  <strong>AUTOMATE GO TEST COVERAGE TO 90%+!</strong>
</p>

<p align="center">
  <a href="https://github.com/agenvoy/skill-go-coverage-generate/releases"><img src="https://img.shields.io/github/v/tag/agenvoy/skill-go-coverage-generate?include_prereleases&style=for-the-badge" alt="Version"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-go-coverage-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> · <strong>繁體中文</strong> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a>
</p>

***

> Go 測試覆蓋率技能，具備函式級缺口分析、表格驅動測試生成與自動驗證

## 目錄

- [功能特點](#功能特點)
- [架構](#架構)
- [授權](#授權)

## 功能特點

> `git clone https://github.com/agenvoy/skill-go-coverage-generate ~/.claude/skills/go-coverage-generate` · [完整文件](./doc.zh.md)

- **函式級覆蓋率分析** — 執行 Go 覆蓋率量測並解析各函式數據，精準定位低於 90% 門檻的檔案與函式。
- **表格驅動測試生成** — 自動撰寫表格驅動（Table-Driven）測試案例，涵蓋正常流程、空值輸入、邊界條件與錯誤路徑。
- **彈性套件範圍指定** — 支援傳入選填目標路徑，一次針對單一套件、子目錄群組或整個 Go 模組進行分析。
- **智慧排除與品質驗證** — 自動跳過生成檔、主進入點與初始化函式，並在生成後驗證編譯與覆蓋率提升幅度。

## 架構

> [完整架構](./architecture.zh.md)

```mermaid
graph TB
    A[目標套件參數] --> B[階段 1：原始碼探索]
    B --> C[階段 2：覆蓋率分析]
    C --> D[階段 3：測試生成]
    D --> E[階段 4：編譯與覆蓋率驗證]
```

## 授權

本專案採用 [MIT LICENSE](../LICENSE)。
