# skill-go-coverage-generate - 아키텍처
최종 업데이트: 2026-12-13

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    Input[대상 패키지 인수] --> Discovery[단계 1: 소스 탐색]
    Discovery --> Analysis[단계 2: 커버리지 분석]
    Analysis --> Filter{커버리지 < 90%?}
    Filter -- 예 --> Generation[단계 3: 테이블 주도 테스트 생성]
    Filter -- 아니요 --> Report[커버리지 변화 보고서]
    Generation --> Validation[단계 4: 빌드 및 재측정]
    Validation --> Report
```

## 모듈: 탐색 및 커버리지 분석

선택적 `target` 인수를 해석하여 제외 대상 파일을 걸러낸 뒤 `go test`와 `go tool cover`로 파일 및 함수 단위 커버리지 격차를 계산합니다.

```mermaid
graph TB
    subgraph Discovery_Analysis[탐색 및 커버리지 분석]
        Target[target 해석, 기본 ./...] --> Find[find로 *.go 소스 탐색]
        Find --> Exclude[*_test.go / *.pb.go / vendor 제외]
        Exclude --> Profile[go test -coverprofile=coverage.out]
        Profile --> Parse[go tool cover -func=coverage.out]
        Parse --> LowCov[90% 미만 파일 및 함수 수집]
    end
    GoMod[Go 모듈 루트] --> Target
```

## 모듈: 테스트 생성 및 품질 검증

함수 시그니처와 기존 테스트를 검사하고 `CHANGELOG.md`의 파괴적 변경 사항을 대조한 뒤 테이블 주도 테스트를 작성하여 빌드와 커버리지 개선을 검증합니다.

```mermaid
graph TB
    subgraph Generation_Validation[테스트 생성 및 품질 검증]
        Inspect[go doc / grep으로 함수 시그니처 추출] --> CheckTest[기존 *_test.go 및 CHANGELOG.md 확인]
        CheckTest --> WriteTest[테이블 주도 테스트 케이스 생성]
        WriteTest --> Build[go build ./... 컴파일 검증]
        Build --> ReMeasure[go test 재실행 및 커버리지 차이 비교]
    end
    LowCov[저커버리지 목록] --> Inspect
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Agent as 에이전트 러너
    participant GoTool as Go 툴체인
    participant Repo as 대상 Go 프로젝트
    User->>Agent: /go-coverage-generate [target]
    Agent->>Repo: 비테스트 .go 소스 파일 탐색
    Agent->>GoTool: go test -coverprofile=coverage.out
    GoTool-->>Agent: coverage.out 및 함수별 지표
    Agent->>Repo: 저커버리지 소스 및 기존 *_test.go 읽기
    Agent->>Repo: 테이블 주도 테스트 작성 또는 업데이트
    Agent->>GoTool: go build ./... 및 커버리지 재측정
    GoTool-->>Agent: 검증 결과 및 커버리지 차이
    Agent-->>User: 전후 커버리지 변화 및 품질 게이트 보고
```
