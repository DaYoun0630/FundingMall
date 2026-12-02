# FundingMall — 기부형 크라우드 펀딩 웹서비스

한성대학교 2024-2학기 데이터베이스설계 7조 팀 프로젝트입니다.
후원자는 프로젝트를 둘러보고 후원하고, 창작자는 프로젝트를 신청하고, 관리자는 신청과 민원을 처리하는 기부형 크라우드 펀딩 사이트를 만들었습니다.

## 주요 기능

| 사용자 | 기능 |
| --- | --- |
| 후원자 | 회원가입·로그인(JWT), 프로젝트 목록·상세 조회, 후원·결제, 마이페이지 |
| 창작자 | 프로젝트 신청·수정, 후원 현황 확인 |
| 관리자 | 프로젝트 신청 승인, 민원 목록·처리 상태 관리, 알림 |

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Backend | Java 8, Spring Boot 2.5, Spring Security, JWT |
| DB | MySQL, Spring Data JPA, MyBatis |
| Frontend | HTML, CSS, JavaScript |
| Build | Maven |

## 프로젝트 구조

```text
src/main/
├── java/com/project/funding/
│   ├── controller/   # REST API (회원, 프로젝트, 신청, 민원, 상태)
│   ├── service/      # 비즈니스 로직
│   ├── repository/   # JPA Repository
│   ├── model/        # 엔티티 (User, Projects, Order, Complaint ...)
│   ├── dto/ payload/ # 요청·응답 객체
│   └── config/       # 보안, 웹 설정
└── resources/
    ├── mappers/      # MyBatis 매퍼
    └── static/       # 화면 (html, css, js)
```

## 실행 방법

팀 공용 클라우드 MySQL 서버(`db_7`)에 연결해 개발했습니다.
DB 접속 정보는 코드에 넣지 않고 환경변수로 설정합니다.

```bash
export DB_URL=jdbc:mysql://localhost:3306/db_7
export DB_USERNAME=root
export DB_PASSWORD=비밀번호
./mvnw spring-boot:run
```
