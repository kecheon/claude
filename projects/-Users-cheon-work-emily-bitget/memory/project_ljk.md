---
name: project-ljk
description: "LJK trading bot — 브랜치 상태, 완료된 Phase, 주요 파일 위치"
metadata: 
  node_type: memory
  type: project
  originSessionId: d85944d9-798e-4905-8bf5-08867736a27c
---

## 브랜치 / 리포
- Repo: github.com:kecheon/bitget.git
- 작업 브랜치: `ljk` (main이 베이스)
- 워킹 디렉토리: `/Users/cheon/work/emily/bitget`

## 완료된 작업 (ljk 브랜치)

### Phase 1 — Telegram 알림
- TP/물타기/DefenseWall 체결 시 텔레그램 알림

### Phase 2 — 세션 퍼시스턴스
- `data/ljk_sessions/BTCUSDT_long.json` 형태로 State/Step/LastSize 저장
- 봇 재시작 후 세션 복원

### Phase 3 — 재시작 동기화 (SyncFromExchange)
- `strategies/ljk/sync.go`: 재시작 시 거래소 오픈 주문 조회 → ActiveOrders 재구성
- `strategy.Recoverable` 인터페이스
- 기존 포지션 있으면 cleanupOpenOrders 스킵

### 버그 수정
- `handleOrderUpdate`가 `ljkStrategy.OnOrderUpdate` 미호출 → 텔레그램 알림 안 옴 → 수정
- OKX 알고 주문 체결 시 신규 OrdId 발급 → double-index(AlgoId+ClientOID) 수정
- `RoleInitialEntry` 미인식 → "역할: Unknown" → `determineOrderRoleAndStep` 추가
- `CancelAllOpenOrders`에 InstType/InstId 누락 → OKX 51000 오류 → 수정

### 기능 추가
- **자동재진입 ON/OFF 토글**: 대시보드 버튼 → `toggle_reentry` WS 커맨드 → `LJKStrategy.autoReentryPaused`
- **매뉴얼 클로즈 주문 취소 개선**: `CancelOrdersNow` (선제적 취소) 추가
- **도커 커밋 해시 삽입**: `version.go` + ldflags + LABEL + `scripts/docker-build.sh`

## 핵심 파일
| 파일 | 역할 |
|------|------|
| `strategies/ljk/ljk_strategy.go` | 메인 state machine |
| `strategies/ljk/sync.go` | SyncFromExchange |
| `strategies/ljk/session.go` | 세션 저장/로드 |
| `beebot/backend.go` | WS 커맨드 핸들러 |
| `beebot/dragonBot.go` | 봇 초기화/이벤트 라우팅 |
| `repository/okx/exchange.go` | OKX API 구현 |
| `frontend/src/views/Dashboard.vue` | 대시보드 UI |
| `scripts/docker-build.sh` | 도커 빌드 스크립트 (arg: 태그명) |

## State Machine
`Idle → PreOrderPlaced → Opened → NormalAveraging/DefenseMode/TpPending/FailSafe → Closed → PreOrderPlaced`

## 도커 빌드
```bash
./scripts/docker-build.sh <이미지명:태그>
# 예: ./scripts/docker-build.sh dragonbot:v1.0.0
```

## 세션 파일 위치
- `data/ljk_sessions/` (gitignore, .gitkeep 있음)
- docker-compose.yml: `./data:/app/data` 볼륨 마운트

**Why:** 재시작 후 State/Step 복원을 위해 퍼시스턴스 필요
**How to apply:** 세션 관련 작업 시 loadSession/saveSession/SyncFromExchange 흐름 참고
