# skill-go-coverage-generate - 架構
最後更新：2026-12-13

> 返回 [README](./README.zh.md)

## 概覽

```mermaid
graph TB
    Input[呼叫參數 target] --> Discovery[階段 1：原始碼探索]
    Discovery --> Analysis[階段 2：覆蓋率分析]
    Analysis --> Filter{覆蓋率 < 90%?}
    Filter -- 是 --> Generation[階段 3：表格驅動測試生成]
    Filter -- 否 --> Report[輸出覆蓋率報告]
    Generation --> Validation[階段 4：編譯與重新量測]
    Validation --> Report
```

## 模組：探索與覆蓋率分析

解析 `target` 參數，排除非目標檔案後透過 `go test` 與 `go tool cover` 計算各檔案與函式的覆蓋率缺口。

```mermaid
graph TB
    subgraph Discovery_Analysis[探索與覆蓋率分析]
        Target[解析 target，預設 ./... ] --> Find[find 篩選 *.go]
        Find --> Exclude[排除 *_test.go / *.pb.go / vendor]
        Exclude --> Profile[go test -coverprofile=coverage.out]
        Profile --> Parse[go tool cover -func=coverage.out]
        Parse --> LowCov[彙總 < 90% 的檔案與未覆蓋函式]
    end
    GoMod[Go 模組根目錄] --> Target
```

## 模組：測試生成與品質驗證

分析低覆蓋率檔案的函式簽章與既有測試，對照 `CHANGELOG.md` 破壞性變更後生成表格驅動測試並驗證編譯與覆蓋率變化。

```mermaid
graph TB
    subgraph Generation_Validation[測試生成與品質驗證]
        Inspect[go doc / grep 擷取函式簽章] --> CheckTest[檢查既有 *_test.go 與 CHANGELOG.md]
        CheckTest --> WriteTest[生成表格驅動測試案例]
        WriteTest --> Build[go build ./... 編譯檢查]
        Build --> ReMeasure[重跑 go test 比較覆蓋率差異]
    end
    LowCov[低覆蓋率清單] --> Inspect
```

## 資料流

```mermaid
sequenceDiagram
    participant User as 使用者
    participant Agent as 代理執行器
    participant GoTool as Go 工具鏈
    participant Repo as 目標 Go 專案
    User->>Agent: /go-coverage-generate [target]
    Agent->>Repo: 探索非測試 .go 檔案
    Agent->>GoTool: go test -coverprofile=coverage.out
    GoTool-->>Agent: coverage.out 與各函式覆蓋率
    Agent->>Repo: 讀取低覆蓋率原始碼與既有 *_test.go
    Agent->>Repo: 寫入或更新表格驅動測試
    Agent->>GoTool: go build ./... 與重新量測覆蓋率
    GoTool-->>Agent: 驗證結果與前後覆蓋率差異
    Agent-->>User: 回報覆蓋率變化與品質門檻結果
```
