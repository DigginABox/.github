# DigginABox 팀 협업 규칙 (Lightweight)

## 1. Git 브랜치 & 커밋
- 기본 브랜치: `main` (안정 상태 유지)
- 작업 브랜치: `feat/<기능명>`, `fix/<버그명>`, `docs/<문서명>`
- 커밋 접두어:
  - `feat:` 새 기능 추가
  - `fix:` 버그 수정
  - `docs:` 문서/이미지 정리
  - `chore:` 설정/빌드/의존성 변경

## 2. 로컬 개발 포트 (`Gaslighting` 프로젝트)
| 서비스 | 포트 | 비고 |
|---|---|---|
| `Gaslighting-Ops` Frontend | `5173` | Vite 개발 서버 |
| `Gaslighting-Ops` Backend | `4000` | Express API / WebSocket / Swagger (`/docs`) |
| `Gaslighting-GameServer` | `5000` | 실시간 게임 서버 (예정) |
| PostgreSQL (`Ops` DB) | `5432` | Docker Compose |
