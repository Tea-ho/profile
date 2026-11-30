# TeO's portfolio

제약 생산 현장을 알고, 품질 시스템(LIMS)을 만들고, AI를 현업에 붙여 운영하는 개발자 김태호입니다.

- [소개](#소개)
- [기술](#기술)
- [회사 프로젝트](#회사-프로젝트)
- [개인 프로젝트](#개인-프로젝트)
- [연락처](#연락처)

<br>

## 소개

<img width="150" height="180" alt="hoky" src="https://github.com/user-attachments/assets/93502609-aa3a-4035-a912-3fb313516f6e" />

### 경력

| 기간 | 회사 | 역할 |
|---|---|---|
| 2023.06 ~ 현재 | 인터페이스정보기술 | 기술개발본부 대리 · 제약·식품 LIMS 웹 개발 |
| 2018.10 ~ 2022.10 | 일성아이에스 (舊 일성신약) | 생산기획팀 주임 · 제약 생산관리 (GMP) |

- 생산관리 4년 동안 위수탁, 생산계획, 입출고 일정을 맡으며 MES·ERP·LIMS·WMS를 실무에서 사용했습니다.
- 현장 업무를 시스템으로 옮기는 일을 직접 하고 싶어 개발자로 전환했습니다.

### 학력 · 교육

- 국민대학교 식품영양학과 졸업 (2011.03 ~ 2018.02)
- 이젠컴퓨터아카데미 Java Full Stack 과정 800시간 (2022.12 ~ 2023.05)
- 멘티 활동 (2023.11 ~ 2024.05): 개발 서적 회독과 소규모 프로젝트
  - 컴퓨터 구조 및 운영체제, 객체지향 사고 프로세스, 객체지향의 사실과 오해, 오브젝트, 좋은 코드/나쁜 코드, 읽기 좋은 코드가 좋은 코드다, 도메인 주도 개발 시작하기
- 멘토 활동 (2024.06 ~ 2024.11): 웹 프로그래밍 수강생 팀 프로젝트(Ecommerce Web) 1건 멘토링

### 자격증

| 분야 | 자격증 |
|---|---|
| IT | 정보처리기사, 정보처리산업기사, 네트워크관리사2급, e-test Professional |
| 생산 · 안전 | 산업안전기사 |
| 물류 · 유통 | 물류관리사, 유통관리사2급 |
| 위생 · 품질 | 위생사 |

<br>

## 기술

| 분야 | 기술 |
|---|---|
| Backend | Java, Spring Boot, Spring MVC, eGovFrame, MyBatis, JPA |
| Database | Oracle, MS SQL, MySQL, PostgreSQL, Liquibase |
| Frontend | JavaScript, TypeScript, React, JSP, jQuery, AUIGrid, SpreadJS |
| AI | Python, LangChain, Claude, Ollama, Whisper, MCP |
| 도구 | Git, Gitea, SVN, Gradle, Maven, IntelliJ IDEA, Cursor |
| Cloud · DevOps | GCP (GKE, Cloud Run, Cloud SQL, Compute Engine, IAM, Monitoring), Docker, Terraform, GitHub Actions CI/CD, Cloudflare Workers/Pages |

<br>

## 회사 프로젝트

### 1. 한독 LIMS 웹 전환 (.NET → Java)

품질시험실 정보관리 시스템(LIMS)을 .NET에서 Java 웹으로 옮기는 프로젝트입니다.

- **기간:** 2026.01 ~ 진행 중
- **기술:** Java 11, Spring Boot, eGovFrame 4.3, MyBatis, Liquibase, MS SQL, JSP, JavaScript (ES6 Module), AUIGrid

**담당 업무**
- 품질시험 전 과정을 Java로 이식: 의뢰 → 지시 → 검체채취 → 접수 → 배정 → 결과입력 → 중간검토 → 결과승인
- 시험 단계 이동 규칙 구현 (반려, 재시험 차수, 취소, 강제종료)과 공통 결재선 자동 선택·전자서명 적용
- 안정성 시험 계획서·보고서 재설계, 주기별 시험 자동 생성 스케줄러
- 검체 원장 재설계 (입고, 출고, 반납, 사용, 폐기, 검체관리대장)
- 품목·규격서 버전 관리와 자동 개정 (승인과 시행 분리, 시행일자 자동 조정)
- DDD/CQRS 계층 구조 적용 (조회와 변경 분리, 도메인 규칙을 Policy로 분리), Liquibase로 스키마 관리
- Gitea PR 기반 협업

![한독 LIMS 화면](images/handok-main.png)

---

### 2. 한국바이오켐제약 LIMS

제약사 품질시험실 정보관리 시스템을 새로 구축했습니다.

- **기간:** 2024.01 ~ 2025.12 (2년)
- **기술:** Java 11, Spring Framework, MyBatis, Quartz, Oracle (PL/SQL, Job Scheduler), JavaScript, SpreadJS, AUIGrid, Apache POI, Logback

**담당 업무**
- 메인 프론트엔드·백엔드 개발과 배포
- Oracle DB 설계, MyBatis 매핑 주도, 초기 환경 세팅과 형상관리(SVN) 리딩
- ERP와 품목, 거래처, 사용자, 시험의뢰 데이터 자동 동기화
- 동기화 일부를 Oracle 예약 작업으로도 실행하게 만들어 장애에 대비한 이중화
- 안정성 시험 자동 실행, 장비 주기점검 스케줄러 (Quartz)
- 시험 결과와 시험일지를 엑셀 양식에 자동으로 채우는 기능
- 오류 로그 발생 시 실시간 이메일 알림 (직접 만든 Universal Logger 적용)

![한국바이오켐제약 LIMS 화면](https://github.com/user-attachments/assets/a5acbeb1-16ac-4902-8514-0b8160bf4367)

---

### 3. 신세계백화점 LIMS

- **기간:** 2023.10 ~ 2024.03
- **기술:** Java 8, Spring Boot, MyBatis, Oracle, SpreadJS, AUIGrid, CubeOne, FindBugs

**담당 업무**
- 대용량 엑셀 일괄 등록·내보내기 개선과 데이터 검증 로직
- CubeOne으로 개인정보·민감 데이터 컬럼 암호화 적용
- REST API 설계와 트랜잭션 관리, FindBugs로 코드 품질 관리

![신세계백화점 LIMS 화면](https://github.com/user-attachments/assets/06ec55d8-a488-4ec6-850f-2ca6183b8be7)

---

### 4. DTNC LIMS

- **기간:** 2023.07 ~ 2023.12
- **기술:** Java 8, Spring Boot, MyBatis, Oracle, SpreadJS, AUIGrid

**담당 업무**
- 사용자별 권한과 권한에 따른 메뉴 접근 제어 추가
- REST API 설계와 트랜잭션 관리

![DTNC LIMS 화면](https://github.com/user-attachments/assets/be4c6ca3-81a1-405e-aa9e-a1177d813b21)

<br>

## 개인 프로젝트

### 1. [Gloria: 마케팅 업무 자동화 데스크톱 앱](https://gloria.ai.kr/)

블로그·SNS·커머스 마케팅 반복 업무를 자동화 봇으로 옮겨, 하나의 데스크톱 앱에서 구독형으로 제공하는 서비스입니다. 지인 사업장의 실제 요구에서 시작했고, 지금도 실제 업무에 쓰이고 있습니다.

- **기간:** 2026.05 ~ 진행 중 (2인 팀, 주 개발)
- **기술:** Tauri 2, React, TypeScript, Tailwind CSS, Node.js, Playwright, SQLite, Cloudflare Workers/Pages, pnpm 모노레포, GitHub Actions

**담당 업무**
- 봇 실행 이력과 작업 기록을 사용자별로 남기는 기능, 관리자 도구 (로그 보기, 백업, 라이선스 해제)
- 봇 실행 결과를 다음 봇으로 넘기는 워크플로우와 노드 편집 화면 (react-flow)
- 결과 보고서·업로드 양식 엑셀 입출력 공통화 (한글 열 이름, 입력 안내 시트)
- 오래 걸리는 봇의 진행률 표시와 실행 취소
- 랜딩 페이지 (gloria.ai.kr): 봇 목록 검색, 대표 이미지와 로고

**개발 방식**
- 요구사항을 명세서로 먼저 정리한 뒤 구현
- 봇마다 독립 패키지로 나누고, 봇 목록은 한 곳(manifest)에서만 관리
- PR 기반 협업: 기능 브랜치 → CI 통과 → 병합, 주요 브랜치 직접 반영 차단

---

### 2. Meeting AI: 회의 녹음 AI 보고서

회의 녹음을 PC 안에서 글로 옮기고, 요약·결정 사항·할 일을 근거 녹음 구간과 함께 보고서로 만들어 노션에 등록합니다. 실제 업무 회의에 쓰고 있습니다.

- **기간:** 2026.10 ~ 진행 중
- **기술:** Python 3.12, OpenVINO, faster-whisper, Claude, Notion API

**주요 기능**
- 녹음 → 전사 → 보고서 → 노션 등록까지 자동 처리 (폴더에 녹음을 넣으면 시작)
- 보고서 모든 항목에 근거 녹음 구간 표시, 근거 없는 항목은 쓰지 않음
- 직접 쓴 회의 메모를 기준으로 삼고 녹음으로 맥락 보충
- 조직별로 용어 사전, 보고서 양식, 전달처 분리
- 음성은 PC 안에서만 처리하고, 보고서 단계에서만 텍스트를 Claude에 전달

**성과**
- 2시간 녹음 전사 26분 (외장 그래픽카드 없는 PC)
- 보고서 1건당 AI 비용 약 $0.02~0.03
- 멀리서 한 발언이 빠지는 문제, 같은 문장이 최대 37회 반복되는 문제를 해당 구간만 다시 전사해 해결

---

### 3. GMP 문서 RAG 챗봇

완제의약품 GMP 가이던스 문서만 근거로 답하는 챗봇입니다.

- **기간:** 2026.03 ~ 진행 중
- **기술:** Python, LangChain, Ollama, FAISS, Gradio

**주요 기능**
- 임베딩과 LLM을 모두 로컬에서 실행 (외부 API 호출 없음)
- 벡터 검색과 키워드 검색을 함께 사용
- 답변마다 근거 페이지 표시, 인용 페이지에 없는 숫자가 나오면 '확인 필요' 표시
- 그래픽 메모리 4GB 장비에서 동작

---

### 4. [Universal Logger (Java)](https://github.com/Tea-ho/universal-logger-java)

여러 애플리케이션에서 같이 쓰는 SLF4J 기반 로깅 라이브러리입니다.

- **기간:** 2025.06 ~ 2025.09
- **기술:** Java 8/11, SLF4J, Logback, Jackson, SnakeYAML, Apache HttpClient, JavaMail, Gradle Shadow

**주요 기능**
- 로그를 DB (MySQL, Oracle, MS SQL, PostgreSQL, H2), Webhook, 이메일로 전송
- YAML 설정, 메시지 필터, SQL 쿼리 자동 기록
- Spring Boot 자동 설정 지원 (`@EnableUniversalLogger`)
- 한국바이오켐제약 LIMS에 적용해 오류 로그 실시간 이메일 알림에 사용

---

### 5. [Coremax Web](http://www.coremaxtech.com/)

기업 홈페이지 (프리랜서)

- **기간:** 2025.03 ~ 2025.04
- **기술:** Java 8, Spring Framework 4.3, MyBatis, MySQL, JSP, jQuery, Summernote

**주요 기능**
- 회사 소개, 사업·솔루션 안내 페이지
- 공지사항, 채용, 보도자료 게시판 (검색, 페이징)
- 자료실 파일 업로드·다운로드, 비밀번호 보호 Q&A와 이메일 자동 발송
- 관리자 로그인과 권한 관리

<br>

## 연락처

- 이메일: hokeng92@naver.com
- GitHub: https://github.com/Tea-ho
