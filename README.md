<div align="center">

# 손경락 · SON KYEONGRAK

**AI & Frontend Engineer**

직접 겪은 불편을 서비스로 만들고, 실제 사용자가 쓰는 순간까지 책임집니다.

### [portfoliobyson.netlify.app](https://portfoliobyson.netlify.app)

[![Email](https://img.shields.io/badge/business9498@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:business9498@gmail.com)

</div>

## About

- **AI 코딩 도구(Claude Code)로 빠르게 만들고**, 무엇을 만들지와 결과가 맞는지는 직접 판단합니다.
- 만든 것은 끝까지 내놓습니다. 혼자 만든 웹 서비스는 **약 4,500명**이 썼고, 앱 **3개를 Google Play에 정식 출시**했습니다(팀 프로젝트 1개 포함).
- 출시 뒤에는 직접 매일 쓰고 데이터를 보며 계속 고칩니다.
- 지금은 **SK SKALA 4기 AI 서비스 개발 과정**에서 현업 멘토링 팀 프로젝트의 백엔드 파트 리드로, LLM이 쓴 보고서를 근거로 검증하는 서비스를 만들고 있습니다.

## Featured Projects

<table>
<tr>
<td width="72" align="center" valign="top"><img src="https://portfoliobyson.netlify.app/images/classpick.png" width="56" alt="ClassPick"></td>
<td>

### ClassPick · 수강신청 연습 시뮬레이터
`개인` `1인 기획·개발·배포·운영` · 2026.02 —

로그인 대기, 흰 화면, 보안문자, 과목 마감까지 실제 수강신청 흐름을 그대로 재현한 웹 시뮬레이터. 모두가 같은 조건으로 기록을 겨루는 랭킹 도전 모드.

> 🏅 **누적 사용자 약 4,500명**(광고비 0원) · **평균 참여 시간 1분 → 4분 52초** · 이벤트 약 9.3만 건 · 에브리타임 스크랩 1,800개

- GA 이벤트로 체험 버튼까지 가지 않고 떠나는 흐름을 찾아, 버튼을 위로 옮기고 체험 후 설정을 자동 복원
- 과목마다 다른 마감 시각을 두고 남은 과목을 다시 예약하는 타이머로 실전처럼 하나씩 마감
- 기록은 기기 시간이 아닌 Firestore 서버 시각과 보안 규칙으로 측정해 조작 차단

`React 19` `Vite` `Firebase` `Google Analytics` `Playwright` · [서비스](https://classpick.netlify.app/) · [GitHub](https://github.com/ganglike248/classPick)

</td>
</tr>
<tr>
<td width="72" align="center" valign="top"><img src="https://raw.githubusercontent.com/ganglike248/pinTodo/main/store/icon-512.png" width="56" alt="PinTodo"></td>
<td>

### PinTodo · 완료할 때까지 사라지지 않는 할 일 알림
`개인` `1인 기획·출시·홍보` `AI로 개발` · 2026.10 — 운영 중

고정 알림까지 밀어서 지워지는 최신 안드로이드에서, 무심코 지운 알림과 함께 할 일을 잊던 불편을 직접 풀려고 만든 앱. 밀어서 지워도 다시 뜨고, [완료]를 눌러야만 사라집니다. 광고·로그인·서버 없이 모든 기능 무료.

> 🏅 **첫 버전부터 약 7주 만에 Google Play 정식 출시**(비공개 테스트 통과) · 출시 전 21번 업데이트 · 인스타그램 게시물 12개·릴스 2편

- 구현은 Claude Code에 맡기고, 매일 직접 쓰며 불편을 찾아 고칠 방향을 정하는 데 집중
- 직접 쓰다 발견한 문제 해결: Android 16에서 2주 넘게 고정한 할 일이 사라짐, 삼성 기기에서 위젯 갱신 누락
- 실수에 대비해 넣은 '되돌리기' 알림이 오히려 알림을 늘려 제거. 기능보다 '완료해야만 사라짐'이라는 핵심을 우선

`Kotlin` `Jetpack Compose` `AlarmManager` `RemoteViews 위젯` `JUnit` · [Google Play](https://play.google.com/store/apps/details?id=com.pintodo) · [GitHub](https://github.com/ganglike248/pinTodo)

</td>
</tr>
<tr>
<td width="72" align="center" valign="top"><img src="https://portfoliobyson.netlify.app/images/twogether.png" width="56" alt="우리두리"></td>
<td>

### 우리두리 · 커플 일정·추억·여행 공유 앱
`개인` `1인 기획·개발·배포` · 2025.01 — 운영 중

둘이 쓰려고 만든 커플 캘린더를 매일 직접 쓰며 키운 커플 라이프 앱. 공유 캘린더, 기념일 D-day, 추억 타임라인, 여행 플래너, 우리 지도, 봉인 편지함.

> 🏅 **Google Play 정식 출시** · **웹(PWA) · Android · iOS 3개 플랫폼** · 출시 뒤에도 매일 쓰며 v1.2.15까지 개편(커밋 346개)

- 기획부터 Firebase 서버리스 백엔드, 네이티브 앱 빌드, 스토어 출시까지 혼자 담당
- 실사용 피드백으로 일차별 일정과 예산을 함께 관리하는 여행 기능 추가
- 출시 뒤 개편에서는 새 기능보다, 매일 쓰며 막히던 기존 화면(여행 탭·캘린더)의 불편을 먼저 해결
- AI 보안 감사로 찾은, 초대 코드 없이 다른 커플에 합류할 수 있던 구멍을 서버 검증으로 차단

`React 19` `Capacitor 8` `Firebase` `Cloud Functions` `FCM` · [서비스](https://twogether-206fb.web.app/) · [GitHub](https://github.com/ganglike248/Twogether)

</td>
</tr>
<tr>
<td width="72" align="center" valign="top"><img src="https://portfoliobyson.netlify.app/images/memme.png" width="56" alt="MEMME"></td>
<td>

### MEMME · 생각나면 그냥 던지는 메모 앱
`팀 6인` `프론트엔드 핵심 개발 · Android 배포` · 2026.02 — 2026.08

메신저에 말하듯 빠르게 기록하고, 나중에 보드와 노트로 정리하는 메모 앱.

> 🏅 **Google Play · App Store 정식 출시** · **팀 프론트엔드 커밋의 84%(289개)** 작성

- React Native 하나의 코드로 두 스토어에 출시, 본인은 Android 빌드·배포 담당
- 타임라인, 보드·노트 정리, 통합 검색, 다른 앱에서 공유한 링크를 모으는 인박스 등 핵심 화면 개발
- 앱을 다시 켜면 로그인이 풀리던 문제를 공통 인증 계층으로 해결

`React Native` `TypeScript` `React Navigation` `Kotlin 네이티브 모듈` · [소개](https://memme-landing.kro.kr/) · [App Store](https://apps.apple.com/kr/app/memme/id6782914456) · [Google Play](https://play.google.com/store/apps/details?id=com.memme) · [GitHub](https://github.com/MemoryMe-offical/MEMME-FE)

</td>
</tr>
<tr>
<td width="72" align="center" valign="top"><img src="https://portfoliobyson.netlify.app/images/moneychat.png" width="56" alt="MoneyChat"></td>
<td>

### MoneyChat · 대화로 기록하는 AI 가계부
`개인` `1인 풀스택` · 2024.09 — 2026.10

"점심 8000"처럼 말하듯 입력하면 AI가 항목·카테고리·금액을 정리하고 소비 피드백을 주는 가계부 챗봇.

> 🏅 **생성형 AI 활용 사례 공모전 최우수상**(전체 2위) · **연합 페스티발 AI·DX 부문 우수상** · 2024.12 배포 뒤 v2.0.0까지 개편

- 프론트엔드부터 서버, LLM 연동까지 혼자 개발
- 조회 질문은 AI 대신 앱이 실제 데이터로 답하게 바꿔 금액을 지어내는 문제 차단
- 소비 분석에는 원본 대신 월간 집계만 보내 비용과 개인정보 노출 감소

`React` `Node.js` `Express` `OpenAI API` `Firebase` `PWA` · [서비스](https://moneychat-3155a.web.app/) · [GitHub](https://github.com/ganglike248/MoneyChat)

</td>
</tr>
<tr>
<td width="72" align="center" valign="top">🤖</td>
<td>

### AI 투자 평가 에이전트 · AI 반도체 스타트업 평가 멀티 에이전트
`SK SKALA 4기 팀` `시장성·경쟁사·투자 판단 에이전트 · Supervisor 확장` · 2026.09 — 2026.10

AI 반도체 스타트업 20개사의 문서와 시장 보고서를 RAG로 검색해 100점 만점으로 채점하고, 투자 보고서까지 만드는 LangGraph 멀티 에이전트.

> 🏅 **20개사 자동 평가** · **검색 정확도 MRR 0.923**(단일 모델보다 높음) · 보고서 품질 검사 11개 항목 통과

- LLM은 점수와 근거만 제안하고 계산·판정은 코드가 하도록 나눠, 최대 12점 흔들리던 채점을 3회 중앙값으로 안정화
- 근거가 부족하면 다시 조사시키고, 보고서 품질(근거·중립성·편향)이 미달이면 재작성하는 Supervisor
- 검색 API 한도 초과가 '자료 없음'으로 기록되던 문제를 실행 로그에서 찾아 오류와 자료 부족을 구분

`Python` `LangGraph` `RAG (FAISS)` `OpenAI API` · [GitHub](https://github.com/SKALA-ULSAN-4-3/AI-RAG)

</td>
</tr>
</table>

<details>
<summary><b>More Projects</b></summary>
<br>

| 프로젝트 | 내용 | 성과 | 기간 |
|---|---|---|---|
| [새로고침(F5)](https://github.com/ganglike248/Reload_F5) | 폐기물 수거부터 업사이클링 판매까지 잇는 자원 순환 플랫폼. 웹 쇼핑·장바구니·결제·수거 신청 담당 | **캡스톤디자인 우수상 · 학회 논문 은상 · 코드 인사이트 챌린지 우수상** | 2024.09 — 2025.06 · 팀 4인 |
| [동아리 출석 관리](https://github.com/ganglike248/likelion_att) | 멋쟁이사자처럼 운영 도구. 학교 대표로 시작해 프론트엔드 전체 담당 | **45명 · 9개월 실사용**, 세션 출석 체크 **5분 → 2분** | 2025.03 — 2025.12 · 팀 2인 |
| [쉼표(Comma)](https://github.com/ganglike248/comma) | 문장마다 감정을 색으로 칠하는 AI 일기 앱. 감정 하이라이트 에디터와 AI 피드백 화면 담당 | 2주 해커톤 안에 **데모 완성** | 2025.08 — 2025.09 · 해커톤 4인 |
| [우리동네 영양사](https://github.com/ganglike248/Nutrihood) | AI 식단 도시락 주간 구독 웹. 첫 팀 프로젝트에서 식단 선택부터 결제까지 주문 흐름 담당 | 1년 뒤 같은 코드를 **직접 리메이크** | 2024.07 — 2024.08 · 해커톤 5인 |
| [ESS 배터리 수명 예측](https://github.com/ganglike248/ess-battery-project) | 초기 100사이클 데이터로 550사이클을 못 버틸 셀을 미리 골라내는 모델 | 기준선 재보정 시 **정확도 0.44 → 0.90** | 2026.10 · SKALA 개인 |
| [SKALA Weather](https://skala-vue-smoky.vercel.app) | 위치 기반 실시간 날씨 대시보드. 교재 실습을 실제 날씨 API 기반으로 확장 | 하루 만에 **Vercel 배포**, 과정에서 발표 | 2026.08 · SKALA 개인 |

</details>

## Tech Stack

| 분야 | 기술 |
|---|---|
| Frontend · App | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| AI | ![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![RAG](https://img.shields.io/badge/RAG_(FAISS)-0467DF?style=flat-square) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) |
| Backend · Infra | ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) ![Cloud Functions](https://img.shields.io/badge/Cloud_Functions-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) |
| Analytics | ![Google Analytics](https://img.shields.io/badge/Google_Analytics-E37400?style=flat-square&logo=googleanalytics&logoColor=white) ![Firebase Analytics](https://img.shields.io/badge/Firebase_Analytics-FFCA28?style=flat-square&logo=firebase&logoColor=black) |

## Awards & Activities

**수상 13회** 중 주요 수상

- 2026.02 · 생성형 AI 활용 사례 공모전 **최우수상** — MoneyChat, 전체 2위
- 2025.11 · 지역혁신 인재양성 연합 페스티발 **우수상** — MoneyChat, AI·DX 부문
- 2025.11 · 코드 인사이트 챌린지 **우수상** — 새로고침(F5), PT 부문
- 2025.06 · 캡스톤디자인 작품 발표회 **우수상** — 새로고침(F5)
- 2025.06 · 한국정보기술학회 하계 학술대회 **은상** — 자원 재활용 플랫폼 논문
- 2024.11 · 한국정보기술학회 추계 학술대회 **동상** — 표절 탐지 성능 비교 논문

**교육 · 활동**

- 2026.07 — 2026.12 · **SK SKALA 4기** AI 서비스 개발 과정
- 2024.03 — 2025.12 · **멋쟁이사자처럼 대학** — 부원으로 시작해 13기 계명대 학교 대표로 45명 운영·교육 총괄
- 2025.04 — 2025.07 · **코드클럽 SW교육기부단** — 초등학생 약 100명 블록 코딩 교육, 커리큘럼 기획

<div align="center">
<br>

**더 자세한 이야기는 [포트폴리오 사이트](https://portfoliobyson.netlify.app)에서 볼 수 있습니다.**

</div>
