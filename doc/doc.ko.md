# skill-go-coverage-generate - 문서
최종 업데이트: 2026-12-13

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- Go 툴체인(`go test`, `go tool cover`, `go doc`, `go build`)
- `go.mod`가 포함된 Go 프로젝트
- `SKILL.md` 스킬을 로드하는 AI 에이전트 런타임(Claude Code, Agenvoy 등)

## 설치

### 스킬 디렉터리에 클론

```bash
git clone https://github.com/agenvoy/skill-go-coverage-generate ~/.claude/skills/go-coverage-generate
```

## 사용 방법

### 기본 사용(전체 모듈)

Go 모듈 루트에서 스킬을 호출하면 기본적으로 `./...`를 스캔하고 커버리지 90% 미만 파일의 테스트를 생성합니다:

```text
/go-coverage-generate
```

### 고급 사용(패키지 범위 지정)

패키지 경로나 glob을 전달하여 분석 및 테스트 생성 범위를 좁힙니다:

```text
# 하위 패키지 트리 대상
/go-coverage-generate ./internal/service/...

# 단일 패키지 대상
/go-coverage-generate ./pkg/utils
```

### 검증 워크플로

테스트 생성 또는 업데이트 후 컴파일과 커버리지 재측정을 수행합니다:

```bash
# 전체 모듈 빌드 확인
go build ./...

# 대상 범위 커버리지 재측정
go test -coverprofile=coverage_new.out -covermode=atomic ./internal/service/...
go tool cover -func=coverage_new.out
```

## CLI 참조

### 구문

| 명령 | 구문 | 설명 |
|------|------|------|
| `/go-coverage-generate` | `/go-coverage-generate [target]` | Go 패키지 커버리지를 분석하고 ≥90% 기준에 맞춰 테스트 생성/업데이트 |

### 매개변수

| 매개변수 | 필수 | 기본값 | 설명 |
|----------|------|--------|------|
| `target` | 아니요 | `./...` | 대상 패키지 경로. 단일 패키지(`./pkg/utils`) 또는 재귀 glob(`./internal/service/...`) 지원 |

### 워크플로 단계

| 단계 | 작업 | 사용 명령 |
|------|------|-----------|
| 1. 탐색 | 대상 디렉터리 내 비테스트 Go 소스 파일 목록화 | `find "$TARGET_DIR" -name "*.go"` |
| 2. 분석 | 커버리지 프로파일 생성 및 `< 90%` 파일/함수 필터링 | `go test -coverprofile=coverage.out -covermode=atomic`, `go tool cover -func` |
| 3. 생성 | 기존 테스트 및 `CHANGELOG.md` 확인 후 테이블 주도 테스트 작성 | `go doc -all`, `grep -n "^func "` |
| 4. 검증 | 빌드 통과, 테스트 성공, 커버리지 개선 폭 확인 | `go build ./...`, `go test` |

### 제외 대상

| 패턴 | 사유 |
|------|------|
| `*_test.go` | 이미 테스트 파일 |
| `*.pb.go`, `*_generated.go` | 자동 생성 코드 |
| `vendor/`, `.git/` | 벤더 의존성 및 VCS 메타데이터 |
| `main.go` | 통합 테스트 범위 |
| `init()` 함수 | 단위 테스트로 직접 호출 불가 |
