# BACKLOG

앞으로 읽거나 볼 책·영상·문서 후보 목록. 학습·정리 완료 시 이 목록에서 삭제.

## AI · 에이전트

[video] [**AI Engineer — 1,000 Claude Agents Formalized Fermat's Last Theorem (Lance Martin, Anthropic)**](https://www.youtube.com/watch?v=wrfbI5eyLAI) (2026.11.25)

- 복잡한 오케스트레이션 하네스 없이 Git과 SQL DB만으로 1,000개 Claude 에이전트가 30시간 동안 페르마의 마지막 정리 증명을 Lean으로 형식화한 실험 소개
- 리더 에이전트가 작업 분배 테이블과 검증 기록을 스스로 설계·운영하며 협업한 과정 공유
- 모델 성능 향상에 따른 에이전트 메모리 설계 변화와 오프라인 정리(dreaming) 전략 논의
- 추천 이유: [Lex Fridman #507](/video/lex-fridman-507-claude-code-and-future-of-programming.md)에서 언급된 최소 하네스·멀티 에이전트·Lean 형식 검증이 대규모 실제 실험에서 어떻게 작동하는지 확인

[video] [**Lex Fridman Podcast #508 — Bruce Schneier: AI Breaking Cryptography, Encryption, Security, Hacking, Spying & Privacy**](https://www.youtube.com/watch?v=NljjYWP_4g0) (2026.12.31)

- 암호학·보안 전문가 브루스 슈나이어가 다루는 AI 시대의 사이버보안, 취약점 탐색, 공격·방어 역학 변화
- 현대 암호 체계와 AI의 관계, 대규모 IT 장애, 국가 감시·해킹 도구, 프라이버시 문제 등 보안 전반 논의
- 기술적 보안을 넘어 사회적 신뢰와 제도적 대응 관점까지 폭넓게 조망
- 추천 이유: 개발 생산성 관점([Lex Fridman #507](/video/lex-fridman-507-claude-code-and-future-of-programming.md))과 달리 보안·암호·공수 균형이라는 다른 축의 시각 확보

[video] [**The Pragmatic Engineer — Building Codex with Tibo Sottiaux**](https://www.youtube.com/watch?v=sLSTM9znQNs) (2026.09.09)

- OpenAI Codex 엔지니어링 리드 Tibo Sottiaux와의 인터뷰로 Codex의 설계·확장 과정과 내부 활용 방식 공유
- Rust 기반 에이전트 하네스 구조, 모델 발전에 따른 하네스 공진화 및 불필요한 우회 코드 제거 철학 설명
- 코드 리뷰·리팩터링·장시간 백그라운드 에이전트 등 개발 수명주기 변화와 멀티 프로바이더·오픈소스 전략 논의
- 추천 이유: [Lex Fridman #507](/video/lex-fridman-507-claude-code-and-future-of-programming.md)과 겹치는 담론이 많아, OpenAI Codex의 Rust 하네스·멀티 프로바이더 설계 비교가 필요할 때 선택

[video] [**Lex Fridman Podcast #501 — DHH: Future of Programming, AI, Agentic Engineering, Vibe Coding & Linux**](https://www.youtube.com/watch?v=NYFGCESmikA) (2026.08.26)

- Ruby on Rails 창시자이자 37signals CTO인 DHH가 AI 기반 개발·에이전틱 엔지니어링·바이브 코딩에 대한 관점 변화 공유
- AI가 오픈소스 생태계, 코드 이해, 개발자의 역할과 장인정신에 미치는 영향 논의
- 자체 리눅스 배포판(Omarchy) 구축 경험과 기술·프로그래밍 문화 전반에 대한 생각 포함
- 추천 이유: AI 랩 엔지니어([Lex Fridman #507](/video/lex-fridman-507-claude-code-and-future-of-programming.md))가 아닌 전통 웹·오픈소스 진영 리더가 에이전트 시대를 받아들이는 관점 비교

[video] [**Lex Fridman Podcast #503 — AI Crisis in Math: Navier-Stokes, Riemann Hypothesis & Complexity Theory**](https://www.youtube.com/watch?v=ZAzWPE9CItg) (2026.10.26)

- 수학자·이론컴퓨터과학자 3인(Ankur Moitra, Steven Brunton, Alex Kontorovich)이 참여해 AI가 수학계에 일으킨 변화와 충격 논의
- 나비에-스토크스 방정식, 리만 가설 관련 문제, 복잡도 이론 등 난제 영역에서의 AI 활용 사례와 한계 검토
- Lean 등 형식 증명 도구를 통한 대규모 AI 생성 증명 검증 문제와 수학자의 역할 변화 토론
- 추천 이유: 소프트웨어 개발을 넘어 수학·형식 검증(Lean) 영역에서 AI가 일으키는 파급력 파악

## 소프트웨어 설계 · 시스템 사고

[book] **A Philosophy of Software Design** (2nd Edition) (John Ousterhout, 미번역)

- 출간일: 원서 1판 2018.04 · 2판 2021.07 (Yaknyam Press)
- 소프트웨어 설계의 핵심을 복잡성(complexity)의 원인과 완화 방법으로 정리한 약 200쪽 분량의 설계서
- 깊은 모듈(deep module), 정보 은닉, 추상화 계층 분리, 예외 처리 단순화, 주석·네이밍 등 설계 원칙 제시
- 2판에서는 중요도 판단 챕터와 *Clean Code*의 설계 관점과의 비교 내용 추가
- 추천 이유: 기존에 읽은 [클린 아키텍처](/book/clean-architecture/README.md)·[Tidy First?](/book/tidy-first/README.md) 등과 대비되는 설계 철학(깊은 모듈) 비교

[book] **ESG와 세상을 읽는 시스템 법칙** (*Thinking in Systems*, Donella H. Meadows)

- 출간일: 원서 2008 / 번역본 2022.07 (세종서적)
- 복잡한 시스템의 작동 원리를 재고(stock), 유량(flow), 피드백 루프, 지연(delay)이라는 기본 구조로 풀어낸 시스템 사고 고전
- 시스템이 예상 밖의 행동이나 실패 함정에 빠지는 구조적 패턴(시스템 원형) 분석
- 시스템에 변화를 일으킬 때 효과가 큰 개입 지점(레버리지 포인트) 분류
- 추천 이유: 아키텍처·성능·조직 문제를 피드백 루프와 레버리지 포인트라는 하나의 프레임으로 연결

## 조직 · 엔지니어링 성과

[book] **팀 토폴로지** (*Team Topologies*, Matthew Skelton · Manuel Pais)

- 출간일: 원서 1판 2019.09 · 2판 2025.09 / 번역본(1판) 2021.01 (에이콘출판사)
- 콘웨이의 법칙과 팀 인지 부하(cognitive load) 관점에서 소프트웨어 아키텍처와 조직 구조를 함께 설계하는 방법론
- 4가지 기본 팀 유형(스트림 정렬, 플랫폼, 조력, 복잡한 하위시스템)과 3가지 상호작용 모드(협업, XaaS, 촉진) 제시
- 2판에서는 신규 사례 연구, 인지 부하 심화 모델, AI 시대 조직 진화 내용 보강 (현재 2판은 원서만 존재)
- 추천 이유: 기존에 읽은 [Building Microservices](/book/building-microservices-2e/README.md)와 조직론([re:Work](/document/rework-understand-team-effectiveness.md) 등) 사이를 아키텍처-팀 구조 설계로 연결

[book] **디지털 트랜스포메이션 엔진** (*Accelerate*, Nicole Forsgren · Jez Humble · Gene Kim)

- 출간일: 원서 2018.03 / 번역본 2020.04 (에이콘출판사)
- 4년간의 State of DevOps 조사 데이터를 바탕으로 고성과 기술 조직의 특성을 규명한 실증 연구서 (DORA 메트릭의 토대)
- 소프트웨어 전달 성과(배포 빈도, 리드 타임, 복구 시간, 변경 실패율)에 영향을 미치는 아키텍처·기술·프로세스·문화 역량 분석
- 후반부에서 설문 설계와 통계 검증 등 연구 방법론의 과학적 근거 별도 정리
- 추천 이유: 기존에 정리한 [DORA 메트릭](/document/dora-metrics.md)의 실증적·통계적 근거와 조직 역량 간 인과관계 확인
