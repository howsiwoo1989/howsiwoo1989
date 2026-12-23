<div align="center">

### 안녕하세요, 우현진입니다

**Technical PM · AX Builder**

12년차 웹 프론트엔드 · UI 경력

</div>

12년간 웹 프론트엔드와 UI를 만들어 왔습니다. 지금은 그 경험을 발판으로 **문제 정의 → 프로세스 설계 → PRD → 빠른 프로토타이핑 → 정량 성과 검증**을 한 흐름으로 주도합니다. 화면을 만드는 데서 끝내지 않고, 이 일을 왜 자동화해야 하는지를 먼저 묻고 LLM·자동화 기술을 골라 실제로 동작하는 도구로 증명하는 일을 하고 있습니다. 현재 게임덱스 웹서비스팀에서 Nuxt 기반 웹 서비스 프론트엔드를 맡고 있습니다.

## Core Focus

- **비즈니스 문제 정의 · 프로세스 설계** — AS-IS/TO-BE 흐름을 그리고, 무엇을 자동화하고 무엇을 남길지 정리해 PRD로 합의합니다.
- **AI/AX 업무 자동화 기획 · 프로토타이핑** — LLM · Codex로 직접 POC를 빠르게 만들어 보고, UI/FE 관점으로 직접 검수합니다
- **웹 서비스 구조 설계 · 협업 리딩** — Nuxt · Vue · React · TypeScript로 화면 구조와 상태 흐름을 설계하고, 기획·디자인·백엔드와 맞춰 일정을 계획합니다.

## Featured Project

### AX Workhub · `Live Demo`
`Nuxt` `TypeScript` `Jira` `AI Evaluation`

반복적인 Jira 업무보고, 팀원별 리소스 관리, 프로젝트 현황 취합을 한곳에서 자동화하는 업무 허브입니다.
문제 정의와 PRD, 화면 설계, 오프라인 AI 평가(사실 보존 132/132 · 100%, p95 1.83초) 및 보안·인수인계 정책 설계까지 직접 진행했으며, 사내 데이터 보호를 위해 데모는 규칙 기반(Mock)으로 동작하도록 구성했습니다.

[Live Demo](https://ax-workhub-tau.vercel.app) · [GitHub](https://github.com/howsiwoo1989/ax-workhub)

### Enterprise Knowledge MCP
`TypeScript` `MCP Server` `stdio` `Node.js` `Knowledge Graph`

IT 프로젝트 관리·QA 지식(기획서·요구사항·이슈·TC)을 그래프로 연결해 조회하는 **읽기 전용 TypeScript stdio MCP Server** 포트폴리오입니다.
완전 합성 데이터(노드 36개 · 관계 48개)를 사용하며, 외부 LLM·외부 시스템 연결 없이 결정론적 그래프 탐색으로 핵심 Tool 4개(검색 · 영향 분석 · 누락 탐지 · 근거 추적)를 제공합니다. 테스트 47개와 정답 17개 동등 비교로 동작을 검증했습니다.

[GitHub](https://github.com/howsiwoo1989/enterprise-knowledge-mcp)

### AI Routing Decision Board · `Live Demo`
`Next.js` `TypeScript` `LLM Eval` `FinOps`

모든 AI 요청에 가장 비싼 모델을 써야 하는지 **비용·지연·정확도·실패의 심각도**를 같은 조건에서 비교하는 FinOps / Eval 의사결정 콘솔입니다.
완전 합성 `synthetic-v1.0`(40건)과 OpenAI 로컬 1회 실측 `real-eval-v1.0`(`gpt-4o-mini` / `gpt-4o`, 40건 × 2개 모델 **80/80 성공**, 예시 단가 기준 약 $0.057)을 전환해 비교하며, 실측에서 하이브리드 라우팅의 **비용 48.94% 절감 · 규칙 채점 정확도 82.5% · 거절 실패 6→2건**을 확인했습니다. 다만 1회 측정·예시 단가·규칙 기반 자동 채점이라는 한계와 합성 데이터 기반 기술 PoC라는 점을 함께 명시했습니다(공개 앱은 정적 JSON 표시로 방문자 API 호출 0회).

**거버넌스·HITL 샌드박스** [`/governance`](https://ai-routing-decision-board.vercel.app/governance): 합성 요청 → PII 마스킹 → 정책 라우팅 → 출처 검증·사람 승인 → 마스킹 감사 로그 5단계와 HITL 승인 대기함을 체험합니다(원문 미저장·실제 발송 없음).

[Live Demo](https://ai-routing-decision-board.vercel.app) · [GitHub](https://github.com/howsiwoo1989/ai-routing-decision-board)

### InsightClip (News Clipping Automation) · `Live Demo`
`Next.js` `TypeScript` `Cheerio` `Readability` `Browser Print PDF`

비개발자 실무자가 매일 1시간 이상 소요하던 뉴스 클리핑 → A4 PDF 작성 반복 업무를 하루 만에 자동화한 포트폴리오 데모입니다.
기존 PDF 양식을 100% 동일하게 유지하기 위해 서버리스 PDF 생성 대신 `window.print()`와 `@media print` 방식으로 설계해 소요 시간을 **60분+ → 10분 이내**로 단축하도록 구현했습니다(외부 공개용으로 샘플 데이터 모드로 구성).

[Live Demo](https://news-clipping-demo.vercel.app) · [GitHub](https://github.com/howsiwoo1989/news-clipping-demo)

## Tech Stack

**Frontend**

![Nuxt.js](https://img.shields.io/badge/Nuxt.js-00DC82?style=flat-square&logo=nuxt&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=flat-square&logo=sass&logoColor=white)

**PM · AX · Collaboration**

![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=flat-square&logo=confluence&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
