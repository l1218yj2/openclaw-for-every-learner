# Openclaw for Every Learner

> 30분 루틴으로 캡처 → 맥락화 → 복습 → 공유를 닫아주는 학습자 전용 OS

- **Repo**: `github.com/l1218yj2/openclaw-for-every-learner`
- **Stack**: Openclaw runtime, Obsidian Vault (Dataview/Templater/Publish),
  Claude Tool API, Readwise, Discord/Notion integrations

![Vault Mock](./assets/openclaw-vault-mock.png)

## 목차

1. [왜 지금인가](#왜-지금인가)
2. [North Star Experience](#north-star-experience)
3. [제품 기둥](#제품-기둥)
4. [시스템 아키텍처](#시스템-아키텍처)
5. [시작하기](#시작하기)
6. [Obsidian Vault 규격](#obsidian-vault-규격)
7. [CLI 워크플로우](#cli-워크플로우)
8. [Signature Automations](#signature-automations)
9. [Roadmap](#roadmap)
10. [Hype Kit](#hype-kit)
11. [Metrics & Guardrails](#metrics--guardrails)
12. [Contributing](#contributing)

---

## 왜 지금인가

- **사용자 문제**: AI 요약과 캡처는 많지만, 학습 루틴으로 전환되지 않아
  노트가 썩어간다.
- **기술 모멘텀**: Obsidian Dataview/Templater, Claude Tool API,
  Readwise API 덕에 학습 그래프를 프로그래밍으로 제어할 수 있다.
- **소셜 증명**: openclaw + Obsidian 후기들이 Reddit/YouTube에서 바이럴.
  "모든 학습자용" 포지션이 비어 있다.
- **Local-first 선호**: 자기 지식 기반을 SaaS가 아닌 로컬 Vault로
  관리하려는 흐름이 강해졌다.

## North Star Experience

| 구간 | 액션                                                        | 시스템 반응                                                     |
| ---- | ----------------------------------------------------------- | --------------------------------------------------------------- |
| 0~5m | 브라우저/Kindle 하이라이트 3개 캡처                         | `openclaw ingest`가 `sources/*.md`와 Dataview 인박스를 채운다   |
| 5~15m| 시험일/목표 기반 Tutor Pass 실행                            | Claude Tool이 quiz + essay + action item을 `notes/tutor/`에 남김 |
| 15~25m | Canvas 템플릿에서 링크드 아웃라인, mastery 갱신            | `mastery_level` 자동 업데이트, 링크 추천                        |
| 25~30m | Discord/X/Notion에 streak 증거 공유                        | `shareables/` 템플릿이 미리보기를 렌더링, waitlist DM 발송      |

> 하루 30분 North Star 루틴을 복제하는 것이 모든 템플릿/자동화의 기준이다.

## 제품 기둥

1. **Personal Learning Lake** — Readwise/브라우저/캡처봇 입력을 정규화하고
   source fingerprint와 메타데이터를 Vault에 강제한다.
2. **Context-Aware Tutor** — Vault의 목표·에너지 상태를 기반으로 Claude Tool
   프롬프트를 표준화해 quiz/essay/action을 예약 생성한다.
3. **Feedback-Ready Vault** — Obsidian callout, Canvas, Publish 자산이
   즉시 공유 가능한 형태로 유지된다.
4. **Streak & Proof of Work** — 자동 로그가 Discord/Notion/Publish에서
   `before/after` 서사를 만들어 바이럴 연료를 공급한다.

## 시스템 아키텍처

```mermaid
flowchart LR
    subgraph Capture
        A[Browser Clips]
        B[Readwise / Kindle]
        C[Voice & Paper]
    end
    subgraph Openclaw Core
        I[Ingestion Workers]
        K[Knowledge Graph API]
        S[Scheduler]
        W[Workflow Orchestrator]
    end
    subgraph Obsidian
        V[Vault]
        D[Dataview]
        T[Templater Jobs]
        P[Publish / Canvas]
    end
    A & B & C --> I --> K --> V
    W -->|Tasks + Metrics| D
    T -->|Spaced Review Cards| V
    S -->|Review Slots| D
    V --> P
    W -->|Webhooks| DiscordBot
```

- **Openclaw Core**: 캡처 ingest, graph API, task scheduler, workflow engine.
- **Obsidian Layer**: 폴더 규칙, Dataview 대시보드, Canvas 템플릿, Publish.
- **Feedback Layer**: Discord bot, Notion DB, streak 대시보드, waitlist 자동화.

## 시작하기

### 1. 요구 사항

- macOS/Windows/Linux + Bun 1.1+
- Obsidian 1.5+ (Dataview, Templater, Canvas, Publish)
- Claude API 키, Readwise API 토큰
- Discord Bot 토큰(선택), Notion Integration (선택)

### 2. 설치

```bash
git clone https://github.com/l1218yj2/openclaw-for-every-learner.git
cd openclaw-for-every-learner
bun install
```

### 3. 환경 변수

```bash
cp .env.example .env
```

필수 값:

- `CLAUDE_API_KEY`
- `READWISE_TOKEN`
- `DISCORD_BOT_TOKEN` (옵션)
- `NOTION_SECRET` (옵션)
- `VAULT_PATH` (Obsidian Vault 절대 경로)

### 4. Vault 템플릿 설치

```bash
bun run setup:vault --vault $VAULT_PATH
```

이 명령은 `sources/`, `notes/`, `reviews/`, `shareables/` 폴더와
템플릿/Dataview 스니펫을 배포한다.

## Obsidian Vault 규격

```yaml
---
source: kindle | browse | capturebot
concept: spaced-recall
mastery_level: 2
review_interval: 4d
energy_state: evening
openclaw_task_id: ocw-8731
share_target: discord
---
```

- **Sources**: `sources/<yyyy>/<mm>/<slug>.md`
- **Notes**: `notes/<concept>/<title>.md`
- **Reviews**: `reviews/<week>-<topic>.md`
- **Shareables**: `shareables/<yyyymmdd>-ship-log.md`

### Dataview 스니펫

```dataview
TABLE concept, mastery_level, review_interval, share_target
FROM "notes"
WHERE mastery_level <= 2 OR share_target
GROUP BY dateformat(file.ctime, "yyyy-LL-dd")
```

- Capture→Ship 병목을 하루 단위로 시각화해 AMA/블로그에서 활용한다.
- Canvas 템플릿은 streak 차트, publish-ready 카드, Discord 챌린지 카드를
  한 번에 스냅샷으로 수집한다.

## CLI 워크플로우

```bash
# 1) Readwise ingest + frontmatter 생성
openclaw ingest --source readwise --limit 3 \
  --vault $VAULT_PATH --emit-frontmatter

# 2) Claude Tutor 예약 + streak 로그 추가
openclaw tutor schedule \
  --plan-path plans/week-23.yaml \
  --energy-state evening \
  --log shareables/ship-log.md

# 3) Publish-ready proof drop
openclaw ship shareables/ship-log.md --channels publish,discord,x
```

- 모든 CLI 명령은 `workflow.json`을 통해 mana runtime 노드를 호출한다.
- `--emit-frontmatter`, `--log` 플래그는 Dataview/streak/SNS 템플릿 사이에서
  데이터를 끌어다 쓰기 때문에 중복 입력이 없다.
- 튜토리얼/스트림에서는 위 시퀀스를 그대로 녹화, “버튼 두 번이면 끝”이라는
  경험을 각인시킨다.

## Signature Automations

| 모듈                   | 설명                                                                     |
| ---------------------- | ------------------------------------------------------------------------ |
| Capture Graph Sync     | Readwise/브라우저 입력을 정규화하고 `openclaw_task_id`를 발급            |
| Mastery Scheduler      | Dataview JS + Claude Tool로 mastery 2 이하 노트에 복습 카드 선제 생성     |
| Proof Automation       | streak 로그, Canvas 스크린샷, Publish 링크를 Discord/Notion으로 내보냄    |
| Creator Drop Pipeline  | `shareables/` 템플릿 → Publish + RSS + Zapier로 Vault Tour/Tutorial 배포  |

## Roadmap

| 주차 | 목표                    | 액션                                                             |
| ---- | ----------------------- | ---------------------------------------------------------------- |
| 1    | 포크 안정화             | Openclaw upstream sync, ingest 어댑터, Vault 스키마 고정         |
| 2    | Obsidian 프로토타입     | Dataview, 템플릿, Canvas/Publish 워크플로 구성                    |
| 3    | Tutor & Review Loop    | Claude Tool hook, spaced repetition 스케줄러                     |
| 4    | Viral-ready 베타        | Streak 대시보드, 후기 템플릿, waitlist/discord 자동화            |

각 주차 종료 시 streak 로그·스크린샷을 `.wizard/output/hype-kit/`에 저장해
후기 작성과 크리에이터 협업에 활용한다.

## Hype Kit

| 자산                    | 포맷                          | CTA/효과                                   |
| ----------------------- | ----------------------------- | ------------------------------------------ |
| Vault Loom Tour         | 4분 멀티캠 영상               | “템플릿 받기” → waitlist 폭증               |
| 24h Capture Dashboard   | Dataview + Canvas 스크린샷    | Reddit/Discord 밈 공유, AMA 유입           |
| Proof Streak Leaderboard| Discord Bot Embed             | 주간 챌린지, 인증샷 자동 수집              |
| Study Squad Field Guide | Notion/Markdown 패키지        | 스터디 리더 커뮤니티에 무료 배포, 포크 촉진 |
| Creator Collab Drops    | Publish + RSS + Zapier 워크플로 | 팬덤 채널 cross-post, FOMO 유발            |

- 모든 산출물을 `/hype-kit` 폴더에 버전 관리해 “같은 템플릿” 신뢰를 만든다.
- `scripts/generate-social.ts`는 X/Threads용 streak 그래프 템플릿을 자동 생성한다.
- Discord `@study-squad` 역할은 streak 7일 인증 시 자동 부여되어
  `#vault-tour-live` 데모로 연결된다.

## Metrics & Guardrails

- **핵심 지표**: D1/D7 retention(Obsidian cron job), Publish 링크 수,
  `mastery_level >= 3` 노트 수, streak 로그/Discord 상호작용, waitlist→활성 전환율
- **가드레일**:
  - 업스트림 추적: 주/월간 리베이스 + GitHub Actions 알림
  - 데이터 프라이버시: Vault 암호화 옵션, Publish redaction
  - AI 과의존: 템플릿에 “생각의 증거” 섹션을 포함해 사용자 입력 강제

## Contributing

1. `bun test`와 `bun check`를 반드시 통과시킨다.
2. Conventional Commits + 범위 규칙 준수(`feat:`, `fix:`, `docs:` 등).
3. 새로운 템플릿이나 phase/skill은 `.wizard` 샘플 출력과 `tests/` 케이스를
   함께 추가한다.
4. MCP/외부 연동 변경 시 README + docs 모두 업데이트한다.

---

# Deployment Checklist

- [ ] `.env`에 API 키 입력
- [ ] `bun run setup:vault` 실행
- [ ] `openclaw ingest --source readwise` 성공
- [ ] Dataview 대시보드 스크린샷 캡처
- [ ] Discord/Notion 통합 테스트
- [ ] Vault Loom Tour 녹화 및 hype-kit에 업로드

---

이 README를 `l1218yj2/openclaw-for-every-learner` 리포지토리의 루트에
배치하면, 모든 학습자 대상 OS 포크를 소개/배포하기 위한 허브가 완성됩니다.
