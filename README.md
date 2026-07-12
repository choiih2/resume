# 최일혁 (Choi Ilhyuk)

**보안 · 네트워크/시스템 · 취약점 분석**

공격을 직접 만들고 재현하며 원리를 이해하고, 그 이해를 방어와 검증으로 확장하는 것에 관심이 많습니다. 취약점을 "찾는 것"에서 그치지 않고 재현 가능한 실험·기록·방어까지 다루는 것을 지향합니다.

- **GitHub**: [github.com/choiih2](https://github.com/choiih2)
- **Email**: choiih22@gmail.com

---

## About

| | |
|---|---|
| **학력** | 경희대학교 컴퓨터공학과 (2020.03 ~ 2026.08) |
| **학점** | 3.42 / 4.3 |
| **관심 분야** | 네트워크 보안, AI 보안 |
| **자격증** | 정보처리기사 (2025.09), 정보보안산업기사 (2026.05) |
| **기타** | TOPCIT Level 3 (505점), 운전면허 2종 보통 |

---

## Skills

- **Languages**: Python, C++, PHP, SQL
- **Database**: MySQL, PostgreSQL
- **Security Tools**: IDA, Ghidra, Wireshark
- **Infra / Environment**: Docker, Kubernetes, Linux, Kali Linux, VirtualBox

---

## Projects

### 웹 취약점 자동 진단 퍼저 · *캡스톤디자인 (개인)*
`Python` `Docker` `SQLi` `XSS`

엔드포인트 탐색부터 취약점 판정·리포트 생성까지 자동화한 웹 보안 진단 도구.

- SQL Injection(error·boolean·time-based)과 반사형 XSS를 자동 탐지하도록 탐지 로직을 직접 구현
- 단일 실행에서 **20,923건의 요청을 39초(약 536 req/s)** 에 처리, **SQLi 18건 · XSS 9건, 총 27건** 검출
- 초기 오탐 문제를 응답 길이·시간·에러 패턴을 조합한 판정 로직으로 개선
- Docker로 PHP·MySQL 취약 환경을 구성해 재현 가능하도록 패키징

🔗 [github.com/choiih2/webfuzzer](https://github.com/choiih2/webfuzzer)

### LLM 이메일 에이전트 간접 프롬프트 인젝션 연구 · *졸업연구 (개인)*
`Python` `LLM Agent Security` `OWASP LLM01`

OpenClaw 기반 LLM 이메일 에이전트에서 이메일을 통한 간접 프롬프트 인젝션(IPI)이 실제 메일 발송으로 이어지는 조건을 실증 분석하고 방어를 구현.

- 인젝션 기법 3군(Overt/Social/Evasive)을 이메일 채널로 전달, 라운드 기반 ablation으로 실험 설계
- 실행 흐름을 가로채 단계별 로그를 계측(S0–S7)하고, 화이트리스트 기반 shim으로 허용되지 않은 발신을 차단
- 발화 조건·확률적 방어·세션 상태 가설 등 핵심 발견을 도출하고 논문·발표자료로 정리

🔗 [github.com/choiih2/llm-email-ipi](https://github.com/choiih2/llm-email-ipi)

### ChainGive — 블록체인 기반 기부 플랫폼 백엔드 · *팀 프로젝트 (4인)*
`TypeScript` `Express` `PostgreSQL · Prisma` `Solidity · Sepolia` `JWT`

온체인 투명성과 오프체인 편의성을 결합한 하이브리드 기부 플랫폼. **백엔드 담당.**

- 기부자·기관·관리자 3역할 JWT 인증·인가 체계 구현
- 온체인 트랜잭션 해시와 오프체인 기부 메타데이터를 매핑
- 회원·기관·캠페인·기부·관리자 도메인별 REST API 및 관리자 승인 흐름 구현

🔗 [github.com/choiih2/chaingive](https://github.com/choiih2/chaingive)

---

## Experience

- **네트워크 보안 실습** — Wireshark 트래픽 분석, Nmap 스캔, hping 기반 TCP SYN Flooding 재현 및 half-open 연결 패턴 분석
- **시스템 보안 실습** — 가상 환경에서 권한 상승(UID/GID 조작)과 로그인 셸 교체를 통한 지속성 확보 과정 재현
- **악성코드 리버싱** — 조건부 다단계 드로퍼를 Ghidra 정적 분석 + ANY.RUN 동적 분석으로 교차 검증, C2 통신·실행 흐름 추적 후 보고서 작성
- **시스템 해킹 워게임** — RTL·UAF·tcache·SSP 우회 등 메모리 취약점 익스플로잇 실습

---

*경희대학교 컴퓨터공학과 · 최일혁*