Welcome to the weaverse-backend wiki!

# Weaverse 바로가기

* [GitHub 저장소](https://github.com/orgs/weaverse-techtide/repositories)
* [프로젝트 소개 문서](https://github.com/weaverse-techtide/weaverse-backend/blob/main/README.md)

# Weaverse 소개
ICT 교육 프로그램을 제공하는 프로젝트입니다. Weaverse는 Weave + Universe의 합성어로
Weave는 여러 ICT 과목들이 서로 연결되어 하나의 완성된 교육과정을 만드는 특성을,
Universe는 플랫폼이 제공하는 다양한 학습 기회와 Resources를 상징하는 광범위하고 포괄적인 환경을 의미합니다. 
두 단어를 새롭게 조합하면 여러분이 강좌에서 배운 ICT 내용을 통해 프로젝트에서 새로운 것을 만들어낼 수 있기를 바랍니다. 

# Backend 기술 스택

## 백엔드(서버) 프레임워크 
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## 데이터베이스
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## API 개발
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## API 문서화
Swagger/OpenAPI (DRF-spectacular)
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## 인증 및 권한
- 비교(tradeoff): Token vs. Session
- 선택 이유(tradeoff가 있음에도)

## 테스팅
pytest (단위, 통합)
Factory Boy (테스트 데이터 생성하는 패키지 Faker 제공)
Coverage.py (코드 커버리지 측정)
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## 보안
django-cors-headers (CORS 관리)
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## 배포
Docker
Gunicorn (WSGI 서버)
Nginx (웹 서버 및 리버스 프록시)
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## 클라우드(파일 저장용)
AWS S3
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## CI/CD
GitHub Actions
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## 코드 품질
Black Formatter (코드 포매터)
isort (import 정렬)
Mypy (정적 타입 검사)
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## 환경 관리
python-dotenv (환경 변수 관리)
venv(가상환경)
requirements.txt
- 비교(tradeoff)
- 선택 이유(tradeoff가 있음에도)

## 기능 명세
### 3.1 사용자 관리 (User)
####  사용자 CRUD - 

### 3.2 과목 관리 (Course)
####  과목 CRUD

### 3.3 학습 진행 관리 (Learning Progress)
####  학습 진행 CRUD

### 3.4 미션 및 평가 (Mission and Assessment)
####  미션 CRUD

### 3.5 수료 인증 (Certification)
####  수료증 CRUD

### 3.6 결제 시스템 (Payment)
####  결제 CRUD

### 3.7 대시보드 및 통계 (Dashboard and Statistics)

### 3.8 시스템 관리 (System Management)
#### 설정 관리

### 3.9 알림 시스템 (Notification)
#### 알림 CRUD

## 버전 관리:
psycopg2는 오래된 버전으로, Python 2와 3을 모두 지원합니다.
psycopg는 최신 버전(psycopg 3)으로, Python 3.7+ 버전만 지원합니다.
