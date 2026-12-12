최종 업데이트: 2026-12-13

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

***

<p align="center">
  <strong>AUTOMATE GO TEST COVERAGE TO 90%+!</strong>
</p>

<p align="center">
  <a href="https://github.com/agenvoy/skill-go-coverage-generate/releases"><img src="https://img.shields.io/github/v/tag/agenvoy/skill-go-coverage-generate?include_prereleases&style=for-the-badge" alt="Version"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-go-coverage-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong>
</p>

***

> 함수 단위 격차 분석, 테이블 주도 테스트 생성, 자동 검증을 갖춘 Go 테스트 커버리지 스킬

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)

## 기능

> `git clone https://github.com/agenvoy/skill-go-coverage-generate ~/.claude/skills/go-coverage-generate` · [문서](./doc.ko.md)

- **함수 단위 커버리지 분석** — Go 커버리지 프로파일링을 실행하고 함수별 지표를 파싱하여 90% 기준 미만인 파일과 함수를 정확히 찾아냅니다.
- **테이블 주도 테스트 생성** — 정상 흐름, nil 입력, 경계 조건, 오류 경로를 포괄하는 구조화된 테이블 주도 테스트를 작성합니다.
- **유연한 패키지 범위 지정** — 선택적 대상 경로를 받아 단일 패키지, 하위 트리 또는 전체 Go 모듈을 한 번에 분석합니다.
- **스마트 제외 및 품질 게이트** — 생성 코드, main 진입점, init 함수를 자동으로 건너뛰며 생성 후 빌드와 커버리지 개선 폭을 검증합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    A[대상 패키지 경로] --> B[단계 1: 소스 탐색]
    B --> C[단계 2: 커버리지 분석]
    C --> D[단계 3: 테스트 생성]
    D --> E[단계 4: 빌드 및 커버리지 검증]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)를 따릅니다.
