<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,100:3b82f6&height=170&section=header&text=Jeongsu%20An&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Backend%20Developer%20%C2%B7%20Java%20%2F%20Spring%20Boot&descSize=18&descAlignY=60" width="100%" alt="header"/>

### 현장에서 문제를 찾고, 측정으로 원인을 고치는 백엔드 개발자 안정수입니다

학원에서 겪은 좌석 예약 문제를 직접 제안해 서비스로 만들었고, **지금도 매주 학생 50~70명이 쓰는 서비스를 운영**하고 있습니다.<br>
팀 프로젝트에서는 병목을 k6로 측정해 고치고, AWS 배포 파이프라인과 모니터링을 직접 구성했습니다.

<a href="mailto:xxv221177@gmail.com"><img src="https://img.shields.io/badge/Gmail-xxv221177@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a>
<a href="https://xxv211.tistory.com"><img src="https://img.shields.io/badge/Tistory-Blog-000000?style=flat-square&logo=tistory&logoColor=white"/></a>
<!-- 포트폴리오 공유 링크가 생기면 아래 주석을 풀고 URL을 넣으세요 -->
<!-- <a href="포트폴리오-URL"><img src="https://img.shields.io/badge/Portfolio-325490?style=flat-square&logo=notion&logoColor=white"/></a> -->

</div>

<br>

## 🛠 Tech Stack

| 분야 | 기술 |
|:---:|---|
| **Backend** | ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white) ![Caffeine](https://img.shields.io/badge/Caffeine-6F4E37?style=flat-square) |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Infra** | ![AWS](https://img.shields.io/badge/AWS%20(EC2·RDS·EB·ECS·VPC·SSM)-FF9900?style=flat-square&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white) |
| **Monitoring & Test** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Loki](https://img.shields.io/badge/Loki-F46800?style=flat-square) ![Alloy](https://img.shields.io/badge/Alloy-F46800?style=flat-square) ![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white) ![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white) |
| **AI** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Clova OCR](https://img.shields.io/badge/Clova%20OCR-03C75A?style=flat-square&logo=naver&logoColor=white) |

<br>

## 🚀 Projects

### 💺 [SeatOps](https://github.com/SeatOps) — 학원 좌석 예약 서비스 `외주 · 실운영`

![기간](https://img.shields.io/badge/2025.09_~_운영_중-325490?style=flat-square)
![역할](https://img.shields.io/badge/PL_·_BE_·_DBA_·_DevOps-555850?style=flat-square)
![팀](https://img.shields.io/badge/BE_2_·_FE_2_·_디자이너_1-9e9e9e?style=flat-square)

> Google Form 선착순 예약에서 매주 생기던 좌석 중복을 없애기 위해 **직접 제안하고**, 견적·계약부터 배포·운영까지 맡은 서비스

![중복 예약](https://img.shields.io/badge/중복_예약-39회_운영_중_0건-2ea44f?style=for-the-badge)
![가입률](https://img.shields.io/badge/재원생_가입-63명_(94%25)-2ea44f?style=for-the-badge)

- 예약 오픈 순간 같은 좌석으로 몰리는 요청을 **좌석별 비관적 락 + DB 유니크 제약**으로 막고, 로그인→예약 흐름을 k6로 재현해 검증
- 학생 관리 시스템에 API가 없어 **엑셀 명단 67명을 Flyway로 사전 등록**하고 본인 확인 후 가입하도록 설계
- 학원 예산에 맞춰 **EC2 한 대에서 Caddy(HTTPS)로 운영·개발 서버를 분리**
- 🔧 v2 리팩토링 중: 좌석 배치 데이터화 · RBAC · 모니터링 · GitHub Actions 자동 배포

<br>

### 🏋️ [짐짝 (GYMJJAK)](https://github.com/SSAM-BBONG/Gym-Jjak_BE) — 개인 맞춤 운동 관리 LXP `팀 프로젝트`

![기간](https://img.shields.io/badge/2026.04_~_2026.07-325490?style=flat-square)
![역할](https://img.shields.io/badge/PL_·_DevOps_·_DBA_·_BE-555850?style=flat-square)
![팀](https://img.shields.io/badge/BE_4_·_FE_2-9e9e9e?style=flat-square)

![p95](https://img.shields.io/badge/PT_메인_p95-1,620ms_→_2.7ms-2ea44f?style=for-the-badge)
![커넥션](https://img.shields.io/badge/OCR_커넥션_점유-2.3s_→_0s-2ea44f?style=for-the-badge)

- **성능**: k6 baseline 측정 후 status 인덱스 · N+1 → IN 일괄 조회 · Caffeine 캐싱 (로컬 k6, 목표 500ms), 캐시 적중 시 DB 조회 최대 15회 → 0회
- **외부 API**: Clova OCR 호출을 **트랜잭션 밖으로 분리**, 실패 유형별로 재업로드 안내와 재시도(최대 3회)를 구분
- **인프라**: GitHub Actions → ECR → EB 파이프라인 구축, 배포 3연속 실패를 **파이프라인 → EC2 → 컨테이너 → 헬스 체크 순으로 추적**해 포트 불일치 해결
- **보안**: RDS·FastAPI를 Private Subnet으로 옮기고 SSH 대신 SSM 접속으로 전환
- **AI 챗봇**: LangGraph로 비어 있는 운동 조건만 묻도록 흐름을 고정해 질문 단계 LLM 호출 0회

<br>

### 🏫 [이음 (IEUM)](https://github.com/mudo-project/Team1-MUDO-BackEnd) — 학원 특화 그룹웨어 `팀 프로젝트`

![기간](https://img.shields.io/badge/2026.07_~_2026.08-325490?style=flat-square)
![역할](https://img.shields.io/badge/BE_·_실무자_인터뷰_·_베타_테스트-555850?style=flat-square)
![팀](https://img.shields.io/badge/BE_6_·_FE_2-9e9e9e?style=flat-square)

![빌드](https://img.shields.io/badge/배포_빌드-7.8분_→_4.9분-2ea44f?style=for-the-badge)
![좀비 소켓](https://img.shields.io/badge/좀비_연결_회수-200%2F200건-2ea44f?style=for-the-badge)

- **문제 정의**: 학원 5곳 실무자 14명을 직접 인터뷰 → 응답자 86%가 업무 도구 통합 희망
- **WebSocket**: heartbeat가 없어 감지 못하던 좀비 연결을 **STOMP 10초 heartbeat + 전용 스케줄러**로 회수 (k6로 재현한 무응답 연결 200건)
- **CI**: push·PR 트리거 중복으로 열흘간 CI 964회 중 336회(35%) 중복 실행 → 커밋당 CI 2회 → 1회
- **배포**: 테스트를 통과한 JAR를 이미지에 재사용해 재컴파일 제거 (37%↓)
- **외부 API**: Google 공유 파일 11곳의 토큰 재발급을 Caffeine 캐시 + 만료 60초 전 갱신으로 토큰 유효 시간당 1회로 축소

<details>
<summary><b>📁 그 외 프로젝트</b></summary>
<br>

| 프로젝트 | 내용 |
|---|---|
| [Booster](https://github.com/vincent-an/Booster-project) | 멋쟁이사자처럼 13기 중앙 해커톤 · 을지대 커뮤니티 (2025.06) |
| [투석라운지](https://github.com/vincent-an/dialysisLounge) | 멋쟁이사자처럼 12기 중앙 해커톤 (2024.06) |

</details>

<br>

## 🎓 Education & Activity

| 기간 | 내용 |
|---|---|
| 2026.02 ~ 2026.08 | **원티드랩** AI 기반 프론트&백엔드 협업과정 2기 수료 (960시간) |
| 2024.01 ~ 2025.12 | **멋쟁이사자처럼** 대학 12·13기 백엔드 수료 · 13기 백엔드 운영진 |
| 2021.02 ~ 2027.02 | **을지대학교** 의료IT학과 (졸업 예정) |
| 자격증 | 정보처리기사 |

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3b82f6,100:1e3a8a&height=90&section=footer" width="100%" alt="footer"/>
