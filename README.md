# TU Air - 항공권 예약 관리 시스템 ✈️

TU Air는 Python Flask 프레임워크를 기반으로 개발된 웹 기반 항공사 예약 및 관리 시스템입니다. 사용자는 항공권을 검색하고 예매할 수 있으며, 관리자는 운항 일정과 승무원 리소스를 효율적으로 관리할 수 있습니다.

## 📝 프로젝트 소개

이 프로젝트는 실제 항공사 운영 프로세스를 모델링하여 웹 애플리케이션으로 구현했습니다. 고객을 위한 예약 시스템부터, 항공사 직원을 위한 백오피스(관리자) 기능까지 포함하고 있습니다.

## ✨ 주요 기능

### 1. 사용자 (Passenger) 기능
* **회원 관리**: 로그인, 회원가입, 아이디/비밀번호 찾기
* **항공권 예매**:
    * 출발지/도착지 및 날짜 검색
    * 항공편 선택
    * 탑승객 정보 입력
    * **좌석 선택** (시각적 인터페이스 제공)
* **체크인 서비스**: 온라인 체크인 및 보딩패스 발급
* **마이 페이지**:
    * 예약 내역 조회 및 취소
    * 나의 정보 관리

### 2. 관리자 (Admin) 기능
* **대시보드**: 항공사 운영 현황 요약
* **운항 관리 (Flight Management)**: 항공편 일정 등록 및 수정
* **인사 관리 (HR Management)**: 파일럿(Pilot), 부기장(Co-Pilot), 승무원(Cabin Crew) 스케줄 및 인원 관리
* **정비 관리 (Maintenance)**: 항공기 정비 일정 대시보드

## 🛠 기술 스택 (Tech Stack)

* **Backend**: Python, Flask
* **Database**: SQLAlchemy (ORM), Alembic (Migration)
* **Frontend**: HTML5, CSS3, JavaScript
* **Template Engine**: Jinja2

## 📂 프로젝트 구조

```text
TU_Air/
├── alembic/                # 데이터베이스 마이그레이션 관리
├── tu_air/                 # 애플리케이션 메인 패키지
│   ├── admin/              # 관리자 기능 (HR, 운항 관리 등)
│   ├── auth/               # 인증 기능 (로그인, 가입)
│   ├── booking/            # 예약 프로세스
│   ├── checkin/            # 체크인 기능
│   ├── main/               # 메인 페이지 및 공통 기능
│   ├── mypage/             # 마이페이지
│   ├── reservation/        # 예약 상세 로직
│   ├── static/             # 정적 파일 (CSS, JS, Images)
│   ├── templates/          # HTML 템플릿
│   ├── models.py           # 데이터베이스 모델 정의
│   └── __init__.py         # 앱 팩토리
├── alembic.ini             # Alembic 설정 파일
└── run.py                  # 애플리케이션 실행 파일
