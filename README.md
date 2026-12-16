# 박세한 | Backend Engineer

**기업용 그룹웨어의 장애를 코드·로그·SQL로 추적하고, 반복되는 운영 문제를 줄입니다.**

[LinkedIn](https://www.linkedin.com/in/sehanpark99/) · [기술 블로그](https://jdhert.github.io/)

---

## 대표 프로젝트

### [CS-ChatBot ↗](https://github.com/jdhert/CS-ChatBot)

> **과거 장애 이력과 매뉴얼을 찾아 반복 문의에 답하는 운영 지원 챗봇**

- **문제:** 비슷한 문의가 들어올 때마다 기존 답변과 조치 이력을 다시 찾아야 했습니다.
- **기여:** 사내 지원 이력을 검색할 수 있는 챗봇을 직접 기획하고 배포했습니다.
- **설계:** 키워드 검색과 벡터 검색을 결합해 관련 이력과 문서를 찾도록 구성했습니다.

`Fastify` `PostgreSQL` `pgvector` `Hybrid RAG`

| 다른 프로젝트 | 설명 |
| :--- | :--- |
| [SceneHive](https://github.com/jdhert/SceneHive) | 영화 클럽 활동, 실시간 채팅, 리뷰를 모은 커뮤니티 |
| [Pet-Public](https://github.com/jdhert/Pet-Public) | 반려동물 보호자가 일상과 정보를 나누는 커뮤니티 |

## 실무 경험

**코비젼 · CS사업팀 | 2024.06–현재**

기업용 그룹웨어·전자결재·메일 시스템의 유지보수와 장애 대응을 담당합니다. 애플리케이션 로그, SQL, 서비스 설정을 함께 확인해 문제 범위를 좁히고, 변경 전후에 실제로 어떤 상태가 달라졌는지 검증합니다.

- **전자결재 데이터 정합성:** 완료 문서의 아카이브 누락 건에서 결재 프로세스·작업 항목·결재선 JSON의 연결 관계를 추적했습니다. 보정 SQL을 트랜잭션 안에서 실행해 대상 건수와 변경 결과를 대조한 뒤 롤백하여, 실제 데이터에 반영하지 않고 보정 절차를 검증했습니다.
- **Java 런타임 보안 업데이트:** JEUS 기반 개발 환경에서 WAS 버전은 유지한 채 Java 8 보안 업데이트를 적용했습니다. 서비스 설정의 JDK 경로와 실행 프로세스를 대조해 적용 상태를 점검했습니다.
- **Redis 보안 업데이트:** Linux 개발 환경에서 Redis 7.2.11을 7.2.17로 교체하고, systemd에서 새 버전의 프로세스가 정상 기동하는지 확인했습니다.

## 기술 및 자격

**Backend** · Java, Spring, MyBatis  
**Data & Operations** · MariaDB, SQL Server, Redis, Linux  
**자격** · 정보처리기사, SQLD, 리눅스마스터 2급
