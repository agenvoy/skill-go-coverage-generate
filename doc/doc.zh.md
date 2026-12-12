# skill-go-coverage-generate - 技術文件
最後更新：2026-12-13

> 返回 [README](./README.zh.md)

## 前置需求

- Go 工具鏈（`go test`、`go tool cover`、`go doc`、`go build`）
- 含有 `go.mod` 的 Go 專案
- 支援載入 `SKILL.md` 技能目錄的 AI 代理環境（如 Claude Code、Agenvoy）

## 安裝

### 透過 Git 複製至技能目錄

```bash
git clone https://github.com/agenvoy/skill-go-coverage-generate ~/.claude/skills/go-coverage-generate
```

## 使用方式

### 基礎用法（全模組）

在 Go 模組根目錄呼叫技能，預設掃描 `./...` 並對所有覆蓋率低於 90% 的檔案生成測試：

```text
/go-coverage-generate
```

### 進階用法（指定套件範圍）

傳入套件路徑或 glob 以縮小分析與生成範圍：

```text
# 針對指定子目錄底下所有套件
/go-coverage-generate ./internal/service/...

# 僅針對單一套件
/go-coverage-generate ./pkg/utils
```

### 產出與驗證流程

執行後代理會依序完成探索、覆蓋率量測、測試撰寫與驗證，並在完成前確認：

```bash
# 驗證全模組編譯通過
go build ./...

# 重新量測目標範圍的覆蓋率
go test -coverprofile=coverage_new.out -covermode=atomic ./internal/service/...
go tool cover -func=coverage_new.out
```

## 命令列參考

### 呼叫語法

| 指令 | 語法 | 說明 |
|------|------|------|
| `/go-coverage-generate` | `/go-coverage-generate [target]` | 分析指定 Go 套件覆蓋率並生成或補齊測試至 ≥90% 門檻 |

### 參數

| 參數 | 必填 | 預設值 | 說明 |
|------|------|--------|------|
| `target` | 否 | `./...` | 目標套件路徑，支援單一套件（`./pkg/utils`）或遞迴 glob（`./internal/service/...`） |

### 工作流程階段

| 階段 | 動作 | 使用指令 |
|------|------|----------|
| 1. 探索 | 列出目標目錄下非測試 Go 原始檔 | `find "$TARGET_DIR" -name "*.go"` |
| 2. 覆蓋率分析 | 產出覆蓋率檔並篩選 `< 90%` 的檔案與函式 | `go test -coverprofile=coverage.out -covermode=atomic`、`go tool cover -func` |
| 3. 測試生成 | 讀取既有測試與 `CHANGELOG.md`，撰寫表格驅動測試 | `go doc -all`、`grep -n "^func "` |
| 4. 驗證 | 確認編譯、測試全綠與覆蓋率提升幅度 | `go build ./...`、`go test` |

### 排除項目

| 模式 | 排除原因 |
|------|----------|
| `*_test.go` | 已為測試檔案 |
| `*.pb.go`、`*_generated.go` | 自動生成的程式碼 |
| `vendor/`、`.git/` | 外部相依與版本控制目錄 |
| `main.go` | 屬於整合測試範疇 |
| `init()` 函式 | 無法直接以單元測試呼叫 |
