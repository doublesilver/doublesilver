<!-- ============ HERO ============ -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/hero-light.svg" width="100%" alt="Eunseok Lee 이은석 — Technical PM · Development Planning Lead @ INGSTORY">
</picture>

[ingstory.co.kr](https://www.ingstory.co.kr) · [korea5410@gmail.com](mailto:korea5410@gmail.com)

</div>

**아이엔지스토리(INGSTORY) 개발기획 총괄(Technical PM)입니다.** 상담 기록과 로그에서 고객의 문제를 찾아 정의하고, AI 에이전트로 만들어 운영 환경에 올린 뒤, 나아졌는지 수치로 확인합니다. 제 고객은 매장 점주와 상담팀, 운영팀입니다.

카드사 상담, 매장 서비스, 생산관리, CX를 거쳐 개발기획으로 왔습니다. 2023~2025년 이 회사에서 CX Manager로 일했고, 2026년 6월 개발기획 총괄로 다시 들어왔습니다.

**구현은 AI 에이전트(Claude Code)가 합니다.** 저는 고객의 문제를 정의하고, 설계를 결정하고, 합격 기준과 막아야 할 일을 정하고, 운영 배포를 승인합니다.

## 대표 사례

| 사례 | 문제와 한 일 | 달라진 것 |
| --- | --- | --- |
| **고객에게 직접 답하는 상담 AI** | 점주 문의의 원인을 찾으려면 사람이 로그와 DB, 매장 PC를 하나씩 뒤져야 했습니다. 사내 조사 봇에서 시작해 상담원이 확인하는 초안을 거쳐, 고객에게 직접 답하는 에이전트까지 넓혔습니다. 돈이 움직이는 일은 막고 사람에게 넘깁니다. | AI 응답 100건당 상담원이 고친 건수 **8.6건 → 5.0건**<br/>(2026년 12월) |
| **매장 키오스크 단계 배포** | 매장 키오스크 프로그램에서 스레드가 계속 쌓이는 결함을 소스와 실측으로 찾아 사무실에서 재현했습니다. 수정판은 한 대에서 먼저 확인하고 두 차례에 나눠 넓혔습니다. | 화면을 200번 바꾸는 시험에서 늘어난 스레드 **206개 → 0개**<br/>한 기기에서 화면 프로그램이 쓴 메모리 **842MB → 42MB**(적용 직후) |
| **운영 DB와 AWS 비용** | 배치 쿼리가 운영 DB 부하의 대부분을 차지했고, 실제 사용량보다 큰 서버에 비용이 나가고 있었습니다. 부하가 큰 쿼리를 실측으로 찾아 고치고, 결과가 같은지 대조하며 한 대씩 적용했습니다. AWS 비용은 AI 에이전트들이 자원별로 재고, 재지 않은 에이전트가 다시 계산한 뒤 사용량에 맞춰 줄였습니다. | DB 평균 부하 **−87%**<br/>월 AWS 비용 **약 −23%**<br/>(AWS 정가로 계산, 청구서 대조 전) |
| **플랫폼 재구축과 클라우드 이전** | 20년 넘게 운영된 구인구직 플랫폼 헤어99가 레거시 PHP와 단일 호스팅 서버에 묶여 있었습니다. Next.js로 다시 만들어 운영 사이트를 교체한 뒤, 약 399만 행을 MySQL에서 PostgreSQL로 옮기며 AWS로 이전했습니다. | 이전 중 쓰기 중단 **약 4분 20초**<br/>데이터와 업로드 파일이 양쪽에서 일치하는 것까지 확인 |
| **고객사 창고 PDA 시스템**<br/>(외주, 2026년 상반기) | 창고 직원이 이동하면서 상품을 확인하고 라벨까지 뽑을 수 있게, PDA와 윈도우 미니PC, NAS, 라벨 프린터를 잇는 시스템을 만들었습니다. 고객이 쓰던 프로그램은 바꾸지 않고 나란히 쓰는 구조로 설계했습니다. 직원용 사용 가이드와 인수인계 문서까지 썼습니다. | 만든 기능: 바코드를 찍으면 상품 정보와 사진이 나오고, 버튼 한 번으로 라벨 인쇄<br/>상품명과 라벨 양식 이름이 크게 다르면 **인쇄 차단** |

---

## Now @ INGSTORY

**(주)아이엔지스토리**는 공간 브랜드 개발과 인테리어, 무인운영을 함께 하는 회사입니다. 스터디카페 브랜드 **작심**, 유·무인 매장 통합관리 시스템 **픽코파트너스**(스터디카페·헬스장·태닝샵·무인창고·공유오피스·무인키즈카페·파티룸·F&B 등 업종별 프로그램), 미용업계 구인구직 플랫폼 **헤어99**를 운영합니다.

요구는 인터뷰로 좁혀 수용 기준(완료를 판단하는 조건)으로 적습니다. 새 기능은 끈 채 올리고, 적은 매장부터 넓히며, 반영할 때마다 30분을 지켜봅니다.

> **커밋 수는 참고용입니다.**[^commits] 2026-10-23까지 12,439건이고, 대부분 AI 에이전트가 작업 단위로 남긴 것입니다. 지식베이스와 업무원장 커밋 4,599건도 들어 있어, 제가 직접 쓴 코드의 양으로 보시면 안 됩니다.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/domains-dark.svg">
  <img src="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/domains-light.svg" width="100%" alt="8개 담당 영역 — CX 자동화, 매장 기기 배포와 운영, 픽코파트너스 플랫폼, 인프라·비용·운영, 헤어99, 업종별 SaaS, 사내 협업 플랫폼, AI 작업 체계와 지식베이스">
</picture>

</div>

카드를 누르면 영역별 성과가 펼쳐집니다. 커밋 수는 2026-10-23, 성과는 2026-12-28 기준이고, 성능 수치는 전후를 실제로 잰 값입니다.[^perf]

<details open>
<summary><b>1. CX 자동화</b> — 상담 AI 에이전트 · 자체 상담 플랫폼 · 문의 조사 봇 · <code>879 commits</code></summary>

<br/>

> 점주 문의에 직접 답하는 상담 AI를 운영에 올렸고, 외부 상담 솔루션을 대신할 자체 상담 플랫폼을 요구 정의부터 운영 전환까지 맡았습니다.

- **고객에게 직접 답하는 상담 AI 에이전트**: 사내 조사 봇, 상담원이 확인하고 보내는 초안, 고객에게 직접 답하는 에이전트 순으로 넓힘. 사내 지식을 검색해 근거로 삼고(RAG), 데이터와 매장 기기 상태를 조회해 답함. AI 응답 100건당 상담원이 고친 건수 **8.6건 → 5.0건**(2026년 12월)
- **해서는 안 되는 일부터 정한 안전장치**: 맡길 일과 막을 일을 먼저 나누고, 돈이 움직이는 일은 사람에게 넘김. 답을 막는 새 규칙은 최근 14일 실제 답변에 먼저 적용해, 올바른 답을 막지 않는 것을 확인하고 배포
- **자체 상담 플랫폼(고객 채팅창 · 상담원 화면 · 실시간 API)**: 요구 문답 **14라운드**로 수용 기준 **13개**를 적고, 약 한 달 뒤 상담팀이 쓰기 시작. 2026년 10월 모든 매장의 점주 관리자 화면에서 상담 창구를 교체
- **상담 이력 이관**: 최근 6개월 대화·메모·태그·상용구를 원본과 대조하며 옮기는 도구를 만들고, 진행 중이던 상담은 한 건씩 대조
- **문의 자동 조사 봇**: 과거 사례와 데이터를 조사해 사내 문의에 답함. 위험한 일은 **사람이 확인하도록** 코드로 막음. 평가셋 **85케이스**
- 상담원 받은편지함 응답 **0.85s → 0.10s** · 매장 기기 한 종류의 점검 조회 **90초 초과 → 1초 이내** · 상담원용 Windows 앱(서명된 자동 업데이트)

**Stack** `TypeScript` `Node.js` `React` `PostgreSQL` `WebSocket` `Electron` `Docker` `AWS ECS` `SQLite FTS5` `LLM API` `RAG`
**기간** 2026-07 → 진행 중

</details>

<details open>
<summary><b>2. 매장 기기 배포와 운영</b> — 전국 매장 PC · 키오스크 · <code>273 commits</code></summary>

<br/>

> 매장마다 PC 환경과 연결된 장치가 달라 같은 증상도 원인이 제각각입니다. 원인을 찾아 재현하고, 적은 매장부터 넓히고, 안 되면 되돌리는 배포 방식을 만들었습니다.

- **키오스크 스레드 누수 규명**: 스레드가 계속 쌓이는 결함을 소스와 실측으로 확인하고 사무실 PC에서 재현. 수정판은 한 대에서 먼저 확인한 뒤 두 차례에 나눠 넓힘. 화면을 200번 바꾸는 시험에서 스레드가 고치기 전에는 32개에서 238개로 늘었고, 고친 뒤에는 21개 그대로였음
- **새 키오스크 프로그램 단계 적용**: 사전 점검, 설치, 검증, 실패 시 자동 되돌림을 한 묶음으로 만들고, 사무실 시험을 거쳐 여러 매장에 단계적으로 적용
- **확대와 중단 판단**: 결함이 나오면 넓히기를 멈추고 이전 버전으로 되돌린 뒤 원인부터 확인
- **배포 대상 정리**: 매장 환경의 차이를 정리해 배포 순서를 고르는 근거로 사용
- **인터넷 없이 도는 시연용 키오스크**: 서버와 결제를 PC 안에서 흉내 내는 설치 파일을 만들어 영업팀에 전달
- **재입사 첫날** 매장 기기 프로그램 버전 현황판을 기획해 배포

**Stack** `Electron` `Fastify` `Next.js` `PostgreSQL` `WebSocket` `Python` `AWS`
**기간** 2026-06-22 → 진행 중

</details>

<details>
<summary><b>3. 픽코파트너스 플랫폼</b> — 유·무인 매장 통합관리 (관리자 · 회원앱 · 키오스크 · 결제) · <code>3,427 commits</code></summary>

<br/>

> 스터디카페·헬스 등 유·무인 매장을 운영하는 통합관리 플랫폼입니다. 관리자 시스템 이관, 회원앱 리뉴얼, 예약·결제 기능, 운영 DB 최적화를 총괄했습니다.

- **운영 DB 평균 부하 −87%**: 부하가 큰 배치 쿼리와 웹 조회를 실측으로 찾아, 별도 시험 환경에서 결과가 같은지 대조한 뒤 한 대씩 적용. 시험 환경에서 배치의 회원 조회가 읽는 행은 **767분의 1**, 회원 목록 쿼리는 매장당 평균 **3.53s → 0.11s**(읽기 복제본 측정)
- **레거시 PHP 관리자 → NestJS · Next.js 이관**: 구 화면 **313개**를 전수 대조해 빠진 기능을 찾고, 쓰이는 화면을 묶음별로 옮긴 뒤 **2026년 11월 운영 PHP 서버 종료**
- **회원앱 리뉴얼 출시(iOS · Android)**: 스토어 리뷰 **618건**을 분석해 과제를 정함. 첫 화면 폰트 **2.2MB → 130KB**, 대형 매장 좌석 배치도 **34.8s → 0.17s**(출시 전 저사양 조건 시험)
- **고정석·자유석 동시 이용(7개 시스템)**: 서버 4곳의 계산 결과 **4,824칸 대조 불일치 0**, 시스템별로 하나씩 배포
- **점주와 상담팀의 요구를 기능으로**: 상담팀 요구 13건과 점주 의견 7건을 골라 배포. 새 옵션은 꺼진 채로 내보내 다른 매장의 동작을 바꾸지 않음
- **스터디룸 묶음 예약·결제·환불**: DB 구조를 바꾸지 않고 기능 스위치로 단계 배포, 환불과 정산을 한 흐름으로 묶음
- 키오스크 광고 반영 **최악 26시간 → 83초** · 대형 매장 일괄 퇴실 화면 **319s → 1s**(배포 전 검수에서 찾아 고침)

**Stack** `NestJS` `Next.js` `React` `Vite` `Flutter` `Electron` `Node.js` `MySQL` `Redis` `MongoDB` `AWS` `Jest` `Vitest`
**기간** 2026-06 → 진행 중

</details>

<details>
<summary><b>4. 인프라 · 비용 · 운영</b> — AWS 비용 최적화 · 감시 · 배포 전 검사 · <code>여러 저장소에 나뉨</code></summary>

<br/>

> 클라우드 비용과 DB 부하를 줄이고, 감시와 경보, 잘못된 배포를 막는 장치를 갖췄습니다. 커밋은 각 서비스 저장소에 흩어져 있어 따로 세지 않았습니다.

- **AWS 월 비용 약 −23%**(AWS 정가로 계산한 값, 청구서 대조 전): AI 에이전트들이 자원별 사용량과 비용을 재고, 재지 않은 에이전트가 다시 계산해 잘못된 절감안을 걸러 냄. 쓰지 않는 자원을 지우고, 나머지 비용도 실제 사용량에 맞춰 낮춤
- **서버 정리**(위 23%에는 넣지 않음): 쓰임을 하나씩 확인해 필요한 기능만 AWS로 옮기고, 쓰지 않는 GCP 서버를 정리
- **결과 기준 감시와 경보**: 업무 결과를 기준으로 한 성공률 지표와 경보를 도입하고, 일부러 경보를 울려 **실제로 도착하는지까지** 확인
- **배포 게이트**: 검증하지 않은 커밋, 잘못된 브랜치, 직전 운영 버전이 빠진 배포를 거부. 주요 저장소에 PR 자동 검사 도입
- 인프라 코드화(Terraform · ECS) · 커밋 단계에서 비밀값을 걸러 내는 검사

**Stack** `AWS (EC2 · ECS · RDS/Aurora · CloudWatch)` `Terraform` `Jenkins` `GitLab CI` `Bitbucket Pipelines` `MySQL` `Bash`
**기간** 2026-06-22 → 진행 중

</details>

<details>
<summary><b>5. 헤어99</b> — 레거시 PHP 전면 재구축 · AWS·PostgreSQL 이전 · <code>656 commits</code></summary>

<br/>

> 20년 넘게 운영된 미용업계 구인구직 플랫폼 [hair99.co.kr](https://hair99.co.kr)을 새로 만들어 운영 사이트를 교체하고, 클라우드로 옮겼습니다.

- **레거시 PHP → Next.js · React · Prisma 전면 재구축**: 화면 **93** · API **171** · **4개 언어**로 운영 사이트를 교체
- **AWS(EC2 + RDS PostgreSQL) 이전과 MySQL → PostgreSQL 동시 전환**: 64개 표 약 **399만 행**을 옮기며 쓰기 중단 **약 4분 20초**, 데이터와 업로드 파일이 양쪽에서 일치하는 것까지 확인
- **회원 계정 이어 가기**: 기존 회원이 쓰던 계정으로 계속 이용할 수 있게 이관
- **레거시 정밀 분석**: PHP **4,276개** 파일을 AI 에이전트들이 나눠 분석해 빠진 기능 **60여 개**를 찾고, 행 수 대조와 이관 리허설을 진행
- **207개 화면·API 실측 점검** → 홈 첫 목록 **982ms → 368ms**. 이전 후 홈 첫 응답 **2.4MB → 141KB**, 회원 내보내기 메모리 **1.6GB → 30MB**
- 오픈 전 화면 **72개** 전수 점검과 전환·롤백 기준 문서화 · 결제대행사를 재배포 없이 **설정으로** 바꾸는 결제 계층 · 전자세금계산서·사업자 진위 확인 연동

**Stack** `Next.js` `React` `TypeScript` `Prisma` `PostgreSQL` `AWS EC2 · RDS · Lambda` `Bitbucket Pipelines` `Vitest` `Playwright`
**기간** 2026-06-30 → 2026-10-22

</details>

<details>
<summary><b>6. 업종별 SaaS</b> — 헬스 · 웰니스 · 좌석형 시설 CRM · 키오스크 · 회원앱 · <code>1,272 commits</code></summary>

<br/>

> 헬스장·웰니스·좌석형 시설용 회원관리·결제 SaaS 여러 브랜드를 기획부터 운영 배포, 양대 스토어 출시, AWS 이전, 공통 플랫폼 설계까지 맡았습니다.

- **헬스장 통합 플랫폼 신규 구축 · 운영 배포**: 점주 CRM·회원앱·키오스크를 운영에 배포하고 결제 단말을 연동
- **출시 준비**: AI 에이전트 작업 창 32개를 동시에 돌려 8월 초 **407건**이던 자동 테스트를 8월 14일까지 **773건**으로 늘림
- **회원앱 App Store · Google Play 출시**(Expo/React Native): 심사 반려 요인 **8종**을 제출 전에 미리 제거
- **웰니스 시설용 신규 서비스를 약 3주에 구축 · 운영 배포**, 결제 단말 플러그인 **첫 제출에 심사 통과**
- **공통 플랫폼 구조 결정(ADR)**: 라이브러리·스타터·인프라 3층. 이후 좌석·시간권 시설용 신규 서비스는 공통 코어를 바탕으로 핵심 기능을 구현해 인계
- **요구를 기준으로 바꾸기**: 정책 인터뷰 **36라운드**로 결정 28건과 수용 기준 65개를 확정
- **결제와 인프라**: 정기결제를 운영에 배포하고, 인프라를 AWS 컨테이너로 옮기며 배포 과정을 코드로 관리(Terraform)

**Stack** `Next.js` `NestJS` `Prisma` `PostgreSQL` `Expo / React Native` `Kotlin` `Capacitor` `Electron` `AWS ECS Fargate` `Terraform`
**기간** 2026-06-29 → 진행 중

</details>

<details>
<summary><b>7. 사내 협업 플랫폼</b> — 상용 메신저를 대신할 자체 메신저, 2026년 11월 전사 전환 · <code>1,118 commits</code></summary>

<br/>

> 오픈소스를 바탕으로 사내 메신저를 만들고 대화 이관, 데스크톱·모바일·웹 앱, 봇까지 갖춰 **2026년 11월 전사 전환**을 마쳤습니다.

- **4년치 대화와 첨부 이관**: 원본과 대조하며 옮김, 첨부 표시율 **97.7%**
- **기존 상용 메신저 기능 546개 전수 대조**: 공식 문서 기준으로 빠진 기능을 세고 **150개 작업 단위 · 11단계**로 쪼개 알림·예약 발송·활동함·캔버스 같은 핵심 기능을 채움
- **단계별 기능 확장**: 데스크톱·웹·서버에 걸쳐 릴리스 1~3을 2주 동안 차례로 운영에 반영
- **로그인 통합**: 기존 신원과 과거 대화를 이어 줌
- **Aurora PostgreSQL 전환**: 전환 전후 주요 표의 행 수가 일치하는 것을 확인. 복구 리허설은 따로 진행
- 데스크톱 앱 한국어판 빌드(2026년 11월 점검 기준, 문구가 나오는 6,116곳 중 **96.3%** 번역)와 화면에 영어가 남으면 빌드를 막는 검사 · 봇 프레임워크·SDK(시험 **436건**) · 웹 버전 개통(실브라우저 리허설 **14단계**) · 한국어 부분일치 검색

**Stack** `Rust` `TypeScript` `React` `Tauri` `Node.js` `Python` `PostgreSQL (Aurora)` `AWS ECS Fargate` `Playwright`
**기간** 2026-07 → 진행 중

</details>

<details>
<summary><b>8. AI 작업 체계 &amp; 지식베이스</b> — 멀티 에이전트 · 사내 MCP 서버 · 발견→조치 원장 · <code>4,599 commits</code></summary>

<br/>

> AI 에이전트 여러 개를 안전하게 지휘하고 검증하는 작업 체계를 만들어 매일 쓰고, 흩어져 있던 사내 환경을 실측해 지식베이스와 업무 원장으로 정리했습니다.

- **조율 에이전트 + 모델별 병렬 에이전트**: 조율 에이전트가 일을 나누고, 모델과 추론 수준이 다른 에이전트가 병렬로 구현하고, **구현하지 않은 에이전트가 검증**
- **병렬 작업 규약**: 에이전트 **9개**가 한 폴더에서 72개 파일을 동시에 고치고, 합친 상태에서 테스트 **1,987건** 통과
- **반박 검증**: 시스템 조사 항목 2,118개 중 **1,771개**를 실측으로 확인하고, 다른 에이전트의 반박 검증으로 조사 결과 **354개**를 바로잡음
- **사내 MCP 서버**: 업무용 MCP 서버를 만들고 역할별 권한, 호출 횟수 제한, 감사 기록을 갖춤
- **위험도별 권한**: 되돌릴 수 없는 명령은 실행 전 검사 규칙이 막고, 개발 작업의 운영 배포와 운영 DB 쓰기는 에이전트가 멈추고 사람 승인을 받음. 반복된 실수는 **규칙 한 줄로 코드화**
- **가짜 통과를 막는 검증 원칙**: "완료" 보고를 그대로 믿지 않고, 막아야 할 입력을 실제로 넣어 확인
- 자동 퇴근보고 **46일치**: 그날의 AI 작업 기록과 git 이력을 맞춰 보고 작성[^reports]

**Stack** `Claude Code (skills · hooks · subagents)` `MCP` `Python` `Node.js` `Bash` `Git`
**기간** 2026-06-22 → 진행 중

</details>

<details>
<summary><b>+. 브랜드 웹 · 작심 · 사내 도구</b> — 랜딩 · 지점 안내 · 계약관리 · 분석 보고서 · <code>215 commits</code></summary>

<br/>

- 신규 브랜드 원페이지 랜딩 **5종**을 같은 틀로 동시 제작, SEO/GEO 메타데이터·문의 접수 연동, 정식 도메인 **3곳** 동시 개통
- 제휴 지점 안내 웹 + 마케팅팀용 관리자 — 코드 수정·재배포 없이 엑셀로 일괄 갱신, Playwright e2e **19케이스**
- 비상주 사무실 계약관리 플랫폼 — 고객·지점·제휴사·운영자 **4개 역할** 포털, 자체 전자서명, 결제 이후 운영 자동화. 검수 에이전트 8개 병렬 전수검사 후 신규 계약 **8단계 → 3단계**
- 작심 브랜드 사이트 **3종** 리뉴얼 목업(하루) · 어드민 리디자인 목업 **41개 화면**(시연 시나리오 **23/23** 통과)
- 의사결정용 비포·애프터 분석 보고서 **10건** · 재입사 직후 본사 경영관리 ERP 프로토타입 **27화면, 3일**

**Stack** `Next.js` `React` `Supabase` `Vite` `Tailwind CSS` `Playwright` `Vercel` `AWS S3 · CloudFront · Lambda`

</details>

---

## Journey

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/timeline-dark.svg">
  <img src="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/timeline-light.svg" width="100%" alt="2026-06-22 재입사부터 2026-12-28까지의 주요 이정표">
</picture>

</div>

<details>
<summary><b>월별 상세 타임라인 펼치기</b> (Mermaid — 확대·이동 가능)</summary>

<br/>

```mermaid
timeline
    title INGSTORY · 2026-06 ~ 2026-12
    section 2026-06
        06-22 재입사 : 매장 기기 프로그램 버전 현황판 첫날 배포
        06-29 : 헬스장 CRM 설계 착수 : 비상주 오피스 랜딩
    section 2026-07
        07 초 : 본사 ERP 프로토타입 27화면 3일 : 헤어99 재구축 착수
        07 중순 : 레거시 PHP 4,276파일 병렬 분석
        07 하순 : 자동 퇴근보고 시작 : CX 문의 조사 봇 설계
    section 2026-08
        08 중순 : 헬스장 회원앱 출시 준비
        08-18 : 헤어99 새 사이트 운영 전환
        08 말 : 헬스장 회원앱 App Store와 Google Play 출시 : 키오스크 광고 반영 26시간에서 83초로
    section 2026-09
        09 초 : 픽코 회원앱 리뷰 618건 분석
        09 중순 : 사내 메신저 4년치 대화 이관 : 스터디룸 묶음 예약 : PR 자동 검사 도입
        09-29 : 자체 상담 플랫폼 첫 운영 배포 : 사내 메신저 릴리스 1
    section 2026-10
        10-06 : 운영 DB 평균 부하 87% 감소
        10-12 : 헤어99 AWS와 PostgreSQL 이전 완료 : 점주 상담 창구 교체 : 사내 메신저 릴리스 3과 웹 버전
        10 중순 : AWS 비용 실측 : 고정석과 자유석 7개 시스템 배포
    section 2026-11
        11 초중순 : 키오스크 스레드 누수 규명과 수정판 단계 배포
        11 중순 : 사내 메신저 전사 전환
        11 중하순 : 운영 PHP 서버 종료 : GCP 서버 정리
    section 2026-12
        12 초순 : 새 키오스크 프로그램 단계 적용
        12 중순 : 사내 MCP 서버 운영 시작 : 상담원이 고친 AI 응답 100건당 8.6건에서 5.0건
```

</details>

---

## By the Numbers

2026-10-23에 회사 저장소를 전수 집계한 값입니다.[^days] 그 뒤의 커밋은 다시 세지 않았습니다.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/stats-dark.svg">
  <img src="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/stats-light.svg" width="100%" alt="2026-10-23 기준 124 Days · 72 Repositories · 12,439 Commits · 98 Active Days · 8 Domains · 46 Daily Reports">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/skyline-dark.svg">
  <img src="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/skyline-light.svg" width="100%" alt="INGSTORY Commit Skyline — 2026-06-22부터 10-23까지 회사 저장소 일별 커밋, 최다일 2026-10-07 764건">
</picture>

</div>

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'xyChart': {'plotColorPalette': '#0077B6, #14B8A6', 'titleColor': '#0096C7'}}}}%%
xychart-beta
    title "INGSTORY 월별 커밋 (막대) · 누적 (선)"
    x-axis ["2026-06 *", "2026-07", "2026-08", "2026-09", "2026-10 *"]
    y-axis "Commits" 0 --> 13000
    bar [21, 648, 1586, 4009, 6175]
    line [21, 669, 2255, 6264, 12439]
```

<sub>\* 6월은 22일 재입사 이후 9일, 10월은 23일까지 집계했습니다. 출처: 회사 저장소 일별 커밋 집계 데이터([`scripts/data/commits_daily.json`](scripts/data/commits_daily.json)).</sub>

---

## How I Work

**일을 맡기기 전에 무엇이 통과하면 끝인지부터 적습니다.** 문제 정의와 설계 결정, 합격 기준은 제가 정합니다. 구현은 에이전트들이 나눠 하고, 구현하지 않은 에이전트가 막아야 할 입력을 직접 넣어 확인합니다. 저는 그 결과를 보고 운영 배포를 승인합니다.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/orchestra-dark.svg">
  <img src="https://raw.githubusercontent.com/doublesilver/doublesilver/main/assets/orchestra-light.svg" width="100%" alt="조율 에이전트 하나가 모델별 병렬 에이전트를 지휘하고, 독립 검증과 사람의 승인을 거쳐 배포하는 구조">
</picture>

</div>

하루를 닫을 때는 그날의 세션 로그와 git 이력을 교차 검증한 퇴근보고가 자동으로 나옵니다.

**기획할 때는 확인할 화면과 경로를 줄입니다.** 검수 비용은 대략 화면·상태·경로의 곱으로 늘어납니다. 그래서 요구 N개를 화면 N개로 만들지 않고, 빈·로딩·에러·권한 상태를 같은 패턴으로 묶고, 같은 일을 하는 경로를 하나로 줄입니다.

**원칙** — AI 에이전트가 매 작업에서 지키는 규칙입니다.

- **확인한 것만 말한다** — "됐다"는 직접 본 것만, 무엇으로 확인했는지 함께 적는다
- **실제로 막히는지 확인한다** — 차단 장치에는 막아야 할 입력을 직접 넣어 본다
- **운영 변경은 한 건씩** 한다
- **시크릿은 값이 아니라 위치·종류만** 다룬다
- **반복된 실수는 자동 검사로 만든다** — 명령을 실행하기 전에 걸리도록 규칙을 추가한다

**개발 작업에서 되돌릴 수 없는 일은 사람이 승인합니다.** 운영 배포와 운영 DB 쓰기, 강제 푸시는 에이전트가 멈추고 승인을 받습니다. main 강제 푸시나 운영 자원 삭제, 비밀정보 출력 같은 명령은 실행 전 검사 규칙이 자동으로 막습니다. 고객에게 답하는 상담 AI는 답할 수 있는 범위를 따로 정해 두었습니다.

---

## Tech Stack

맡은 제품과 개인 프로젝트에 쓰인 기술입니다. 회사 제품의 코드는 AI 에이전트가 작성합니다.

<div align="center">

**Languages**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=typescript,javascript,python,rust,kotlin,dart,php,bash&theme=dark&perline=8">
  <img src="https://skillicons.dev/icons?i=typescript,javascript,python,rust,kotlin,dart,php,bash&theme=light&perline=8" alt="TypeScript, JavaScript, Python, Rust, Kotlin, Dart, PHP, Bash">
</picture>

**Frontend · App · Kiosk**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind,flutter,electron,tauri&theme=dark&perline=7">
  <img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind,flutter,electron,tauri&theme=light&perline=7" alt="React, Next.js, Vite, Tailwind CSS, Flutter, Electron, Tauri">
</picture>

**Backend · Data**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=nodejs,nestjs,express,fastapi,prisma,postgres,mysql,mongodb,redis,sqlite,supabase&theme=dark&perline=11">
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,fastapi,prisma,postgres,mysql,mongodb,redis,sqlite,supabase&theme=light&perline=11" alt="Node.js, NestJS, Express, FastAPI, Prisma, PostgreSQL, MySQL, MongoDB, Redis, SQLite, Supabase">
</picture>

**Cloud · DevOps · Test**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=aws,terraform,docker,nginx,linux,gitlab,bitbucket,jenkins,githubactions,vercel,vitest,jest&theme=dark&perline=12">
  <img src="https://skillicons.dev/icons?i=aws,terraform,docker,nginx,linux,gitlab,bitbucket,jenkins,githubactions,vercel,vitest,jest&theme=light&perline=12" alt="AWS, Terraform, Docker, Nginx, Linux, GitLab, Bitbucket, Jenkins, GitHub Actions, Vercel, Vitest, Jest">
</picture>

**Also in production** — Expo · React Native · Capacitor · Fastify · Playwright · WebSocket · Aurora PostgreSQL

**AI / LLM** — Claude Code(조율 + 병렬 에이전트) · MCP(사내 서버 구축) · Anthropic Claude · OpenAI GPT · Google Gemini · Groq Llama-3 · LangChain

**Hosting (개인 프로젝트)** — Railway · Vercel

</div>

---

## Personal Projects

> 개인·사이드 프로젝트입니다(회사 업무와 무관). 대부분 재입사 전 작업이고, 프로젝트 9개(일부 운영 종료)와 업종별 데모 16개가 있습니다. 이때부터 AI 코딩 에이전트로 기획, 구현, 테스트, 배포를 짧은 주기로 돌려 왔습니다.

### Featured Work

<table>
<tr>
<td width="50%" valign="top">

#### [claude-superagent](https://github.com/doublesilver/claude-superagent)
**GitHub 이슈를 받아 PR로 답하는 코딩 에이전트**

공개된 연구용 에이전트 [dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)(MIT)을 Claude에서 돌도록 옮긴 시제품.
작업 폴더 밖 쓰기와 자격증명 읽기를 막고, 네트워크는 허용한 곳만 엶.

`TypeScript` · `Claude Code CLI` · `Claude Agent SDK` · `1,455 tests`

[저장소](https://github.com/doublesilver/claude-superagent)

</td>
<td width="50%" valign="top">

#### [Agora](https://github.com/doublesilver/agora)
**Multi-AI 토론 · Human-in-the-Loop**

Claude, GPT, Gemini가 차례로 토론하는 웹 앱.
사용자가 중간에 끼어들면 진행 중인 라운드만 멈추고, 그 의견에 맞춰 다음 라운드를 이어 감.

`Next.js 16` · `TypeScript strict` · `SSE` · `vitest 26`

[저장소](https://github.com/doublesilver/agora) · [설계 문서](https://github.com/doublesilver/agora/blob/main/ARCHITECTURE.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Biz-Retriever
**AI 입찰 공고 분석 · Raspberry Pi 자체 호스팅**

Gemini 2.5 Flash + LangChain RAG · Tailscale 개인 사설망.
9,572건 공고 수집 검증 · 95% coverage.

`FastAPI` · `Gemini 2.5` · `340+ tests`

저장소 비공개

</td>
<td width="50%" valign="top">

#### [Maintenance App](https://github.com/doublesilver/maintenance-app)
**AI 건물 유지보수 SaaS**

Groq Llama-3 분류 · Celery 비동기 큐 · S3 업로드 · JWT + RBAC.

`Next.js 14` · `FastAPI` · `Groq` · `Celery 5.4`

[서비스](https://maintenance-app-azure.vercel.app) · [저장소](https://github.com/doublesilver/maintenance-app)

</td>
</tr>
</table>

### Shipped Projects (9)

> 프로젝트 카드를 펼쳐 상세를 확인하세요.

<details>
<summary><b>1. claude-superagent</b> — GitHub 이슈를 받아 PR로 답하는 코딩 에이전트 (2026-12)</summary>

<br/>

> 공개된 연구용 에이전트 [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)(MIT)을 Claude에서 돌도록 옮긴 **시제품**입니다. 구현은 AI 에이전트로 했습니다.

- **격리**: 작업마다 저장소를 따로 복제해 쓰고, 작업 폴더 밖 쓰기와 자격증명 읽기를 막고, 네트워크는 허용한 곳만 엶
- **확인**: 실제 GitHub의 시험 저장소에서 이슈부터 PR과 답글까지 사람 개입 없이 도는 것을 두 번 확인. 상시 운영은 하지 않음
- **Quality**: 자동 테스트 **1,455건**
- **Tech**: TypeScript · Node.js · Claude Code CLI · Claude Agent SDK

**Repo**: [doublesilver/claude-superagent](https://github.com/doublesilver/claude-superagent)

</details>

<details>
<summary><b>2. Agora</b> — Multi-AI Debate with Human-in-the-Loop</summary>

<br/>

> **Claude · GPT · Gemini 직렬 라운드 토론** + 사용자 인터럽트가 라운드만 끊고 다음 라운드를 의견에 맞춰 재정렬. 단순 다중 호출과 달리 **인간이 토론에 참여**하는 패턴.

- **Pattern**: 2개 AbortController 분리 (`roundAbort` vs `sessionAbort`) · Node 20+ `AbortSignal.any` 합성
- **AI**: `@anthropic-ai/sdk` + `openai` + `@google/genai` · prompt caching (`cache_control` 2-block)
- **Security**: BYOK (sessionStorage only · 서버 미저장) · JSONL append-only logger · `scrub-check.sh`
- **Quality**: TypeScript strict 0 errors · **vitest 26 tests** · 9-scenario regression
- **Tech**: Next.js 16 (App Router) + Tailwind v4 · SSE token streaming · Docker standalone

**Repo**: [doublesilver/agora](https://github.com/doublesilver/agora) · **Docs**: [ARCHITECTURE](https://github.com/doublesilver/agora/blob/main/ARCHITECTURE.md)

</details>

<details>
<summary><b>3. 가기싫어</b> — 실시간 채팅 서비스</summary>

<br/>

> 개인 프로젝트로 기획·배포·운영한 실시간 채팅 서비스입니다. 구현에는 AI 에이전트를 활용했습니다.

</details>

<details>
<summary><b>4. Biz-Retriever</b> — AI 입찰 공고 분석 플랫폼</summary>

<br/>

> **Gemini 2.5 Flash + LangChain RAG** · Raspberry Pi 자체 호스팅 · Tailscale 개인 사설망

- **AI**: `google-generativeai 0.4.0` · `gemini-2.5-flash` · LangChain RAG · Prompt Engineering
- **Tech**: FastAPI `0.115.0` (Async) · SQLAlchemy `2.0.25` · taskiq-redis · psycopg2 · aiosqlite
- **DevOps**: Raspberry Pi + Tailscale · Prometheus + Grafana · HTTPS/SSL · Docker Compose
- **Quality**: **340+ tests** (97 test files) · **95% coverage** · 9,572건 공고 수집 검증

**Repo**: 비공개

</details>

<details>
<summary><b>5. Maintenance App</b> — AI 스마트 건물 유지보수 SaaS</summary>

<br/>

> **Groq Llama-3 분류** + Celery 비동기 큐 · 풀스택 SaaS

- **AI**: `groq 1.0.0` (Llama-3 분류) + `openai 1.59.7` · 민원 자동 분류 / 우선순위 산정
- **Architecture**: Celery `5.4.0` 비동기 큐 · Redis `5.2.1` 메시지 브로커
- **Tech**: Next.js 14 + Tailwind · FastAPI `0.115.6` · S3 이미지 업로드
- **Security**: JWT 인증 · RBAC · Rate Limiting

**Live**: [maintenance-app-azure.vercel.app](https://maintenance-app-azure.vercel.app) · **Repo**: [doublesilver/maintenance-app](https://github.com/doublesilver/maintenance-app)

</details>

<details>
<summary><b>6. 인터넷공룡</b> — 인터넷/TV 가입 비교 사이트</summary>

<br/>

> **Next.js 15 + React 19 + Supabase** · 통신사 요금제 비교 + 상담 신청

- **Tech**: Next.js 15 · React 19 · `@supabase/supabase-js` (DB + Auth) · Tailwind · Zod
- **Features**: 요금제 비교 · 가격 계산기 · 상담 신청 폼 · 미들웨어 기반 관리자
- **Quality**: **128 tests** (24 test files)

**Live**: [internetdinor.vercel.app](https://internetdinor.vercel.app) · **Repo**: [doublesilver/internet-dinor](https://github.com/doublesilver/internet-dinor)

</details>

<details>
<summary><b>7. Scan</b> — 물류창고 바코드 스캐너 (Android PDA)</summary>

<br/>

> PDA로 바코드를 찍으면 상품 정보와 사진이 나오고, 라벨까지 인쇄하는 창고용 앱과 서버입니다.

- **Mobile**: Kotlin Android · 바코드 스캔 · MVVM + Retrofit2
- **Web Editor**: 웹 기반 창고 도면 에디터 (셀·텍스트·테두리·영역 관리)
- **Backend**: FastAPI + aiosqlite · 윈도우 미니PC에서 실행
- **Label**: 상품명과 라벨 양식 이름의 단어를 견주어, 겹치는 비율이 낮으면 인쇄 거부
- **Quality**: **70 tests** (서버 62 · 앱 8)

**Repo**: 비공개(고객 산출물)

</details>

<details>
<summary><b>8. Knowledge Copilot</b> — AI 문서 질의/요약 RAG 플랫폼</summary>

<br/>

> **OpenAI Embedding + RAG 파이프라인** · Next.js 14 + FastAPI

- **AI**: OpenAI Embedding · RAG 검색·요약 파이프라인
- **Tech**: Next.js 14 · FastAPI + Python 3.12 · SQLite
- **Quality**: 38 tests (TS 14 + Python 24)

**Repo**: [doublesilver/knowledge-copilot](https://github.com/doublesilver/knowledge-copilot)

</details>

<details>
<summary><b>9. S Partners Landing</b> — 소상공인 정책자금 상담 랜딩</summary>

<br/>

> **모바일 우선 반응형** · FormSubmit 연동

- **Tech**: HTML5 · CSS3 · Vanilla JS · 신뢰감 중심 UI
- **Infra**: Vercel · FormSubmit 이메일 연동

**Live**: [s-partners.vercel.app](https://s-partners.vercel.app) · **Repo**: 비공개(고객 산출물)

</details>

### Demo Portfolio — 16개 업종별 데모

> 외주 상담 때 클라이언트에게 바로 보여 주던 업종별 맞춤 데모입니다. 소스: [doublesilver/demo-portfolio](https://github.com/doublesilver/demo-portfolio)

| 카테고리 | 데모 |
| --- | --- |
| **예약 / 매장** | [booking](https://doublesilver.github.io/demo-portfolio/booking/) · [cafe](https://doublesilver.github.io/demo-portfolio/cafe/) · [clinic](https://doublesilver.github.io/demo-portfolio/clinic/) · [studio](https://doublesilver.github.io/demo-portfolio/studio/) · [queue](https://doublesilver.github.io/demo-portfolio/queue/) |
| **커머스 / 유통** | [catalog](https://doublesilver.github.io/demo-portfolio/catalog/) · [inventory](https://doublesilver.github.io/demo-portfolio/inventory/) · [order](https://doublesilver.github.io/demo-portfolio/order/) |
| **업무 자동화** | [crm-lite](https://doublesilver.github.io/demo-portfolio/crm-lite/) · [hr](https://doublesilver.github.io/demo-portfolio/hr/) · [report-gen](https://doublesilver.github.io/demo-portfolio/report-gen/) · [receipt](https://doublesilver.github.io/demo-portfolio/receipt/) |
| **AI / 데이터** | [chatbot](https://doublesilver.github.io/demo-portfolio/chatbot/) · [review-ai](https://doublesilver.github.io/demo-portfolio/review-ai/) · [news-digest](https://doublesilver.github.io/demo-portfolio/news-digest/) |
| **전문직** | [lawfirm](https://doublesilver.github.io/demo-portfolio/lawfirm/) |

---

## GitHub Activity

> **아래 통계는 개인 GitHub 기여만 보여 줍니다.** 회사 작업은 사내 저장소에서 하기 때문에 GitHub에는 거의 잡히지 않습니다. 회사 활동은 위의 [By the Numbers](#by-the-numbers)에서 보세요.

<div align="center">

<img src="https://raw.githubusercontent.com/doublesilver/doublesilver/output/metrics-stats.svg" width="49%" alt="GitHub metrics overview">
<img src="https://raw.githubusercontent.com/doublesilver/doublesilver/output/metrics-languages.svg" width="49%" alt="Most used languages">

</div>

---

## Contact

<div align="center">

**문의**: [korea5410@gmail.com](mailto:korea5410@gmail.com)<br/>
**개인 프로젝트 라이브**: [Maintenance](https://maintenance-app-azure.vercel.app) · [인터넷공룡](https://internetdinor.vercel.app)

</div>

[^commits]: **회사 커밋 집계 정의** — 2026-06-22 ~ 10-23(KST), 사내 저장소 72개, 본인 계정 커밋, 병합 커밋 제외, SHA·제목 중복 제거, 개인 저장소 제외. 월별 6월 21 · 7월 648 · 8월 1,586 · 9월 4,009 · 10월 6,175(23일까지), 최다일 2026-10-07 764건. 대부분 AI 에이전트가 작업 단위로 남긴 커밋이며 지식베이스·업무원장 커밋 4,599건을 포함합니다. 출처: [`scripts/data/commits_daily.json`](scripts/data/commits_daily.json).
[^days]: 집계 일수 124일 = 2026-06-22(재입사)부터 2026-10-23까지 양끝 포함. 그중 커밋이 있는 날 98일.
[^reports]: 퇴근보고(일일 업무 보고) 46일치, 2026-07-29 ~ 10-22. 그날의 AI 작업 세션 기록과 git 이력을 교차 검증해 자동으로 작성합니다.
[^perf]: 성능·정합성 수치는 해당 작업의 전후 실측·대조 기록에서 옮겼습니다. AWS 비용은 AWS 정가로 계산한 값이고 청구서와는 아직 맞춰 보지 않았습니다.

<!-- Last Updated 자동 갱신: 2026-12-28 -->
