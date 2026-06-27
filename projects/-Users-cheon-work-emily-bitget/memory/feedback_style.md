---
name: feedback-style
description: 이 프로젝트에서 지켜야 할 작업 스타일 및 유저 피드백
metadata: 
  node_type: memory
  type: feedback
  originSessionId: d85944d9-798e-4905-8bf5-08867736a27c
---

## 코드 스타일

불필요한 인터페이스 추가 말 것
**Why:** "그냥 호출하면 되지 뭔 인터페이스냐?" — 직접 호출로 충분한 경우 인터페이스 남발 금지
**How to apply:** 새 인터페이스 추가 전 직접 타입 단언(type assertion)이나 직접 호출로 해결 가능한지 먼저 검토

## 커밋
- `config.yml`은 런타임에 봇이 수정하므로 커밋에서 제외
- `config_third.yml`, `core/`, `logs/`, `scripts/backtest/` 등 untracked 파일 커밋 금지
- 관련 파일만 `git add`로 선택적 스테이징

## 작업 방식
- 취소된 편집(사용자가 tool use 거부)은 재시도하지 말 것
- 도커 빌드 확인은 백그라운드로 실행 후 결과 기다릴 것
