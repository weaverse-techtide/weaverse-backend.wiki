## 고민와 문제 해결

### 코딩 정리
     View 선택

| **GenericAPIView** | | 
|---|--------------------|
| **기본 제공 기능** | `queryset`, `serializer_class`를 통한 데이터 처리 |
| **유연성** |  Mixin과 함께 사용하여 재사용 가능한 CRUD 작업 가능 |
| **사용 시기** | CRUD 작업이나 반복되는 로직을 간단하게 구현할 때 |
| **Mixin 사용 가능** |  다양한 Mixin과 함께 사용 가능 |

	1. serializers 사용에 대한 고민
	  - 다양한 데이터 정보를 직렬화, 역직렬화해 유지보수가 쉽다.
	  - 중복된 코딩 내용을 통일 시킬 필요가 있다.
	  - 일관성 있는 응답 내용을 한곳에 정리하는게 좋다.
	  - 유효성검사 도 serializer통해서 처리하는게 좋다.
	     의견: model를 통해 DB 접근하는 유효성 검사는 View에서 처리해주는게 맞다.
	     결론: 모델의 필드 타입에 맞는지, 필수 필드가 누락되지 않았는지 등을 확인도 필요하다. 단 복잡한 유효성검사가 필요한 경우는 View에서 직접 처리하자. 

	2. 기능이 점점 많아지면서 테스트를 어디까지 해야하는지 고민
	  - 앱별로 테스트 추가해서 정리하자
	  - 앱에 필요한 py 문서 별로 작성하자
	     의견: 종복된 테스트가 많아져서 고민이다

### 사용자 관리(acounts.app)
	 
	1. 사용자의 권한 결정 방법
	  - 모델: CustomUserManager
	  - 관리자가 영상관련 정보를 조회가능한다
	  - 학생은 영상관련 정보를 조회 할수 없다. 
	
	2. 커스텀유저 필요한 이유
	  - 모델: CustomUser
	    - 사용자 식별 ID VS Email
		- 필수 필드 결정
		- 일부 필드 삭제
	  

### 인증 기능(jwtauth.app)
	
	1. 인증 문제:
	  - 세션인증 VS 토큰 인증
	    마이크로서비스
	  - 토큰 인증 필요한 라이버리
	  - 토큰에 담은 필수 정보
	  - refresh 토큰 처리 방법
	    - 모델: BlacklistedToken
	  - 소셜 로그인
	    - 구글 로그인
		- 카카오 로그인
	
	2. 이슈: module 'jwt' has no attribute 'encode'
	    - 원인: jwt와 PyJWT 동시 설치시 오류 발생
	    - 해결: jwt와 PyJWT 삭제후 PyJWT 재설치

	
### 영상, 이미지(materials.app)

	모델1: Image
	이슈: 이미지 업로드 문제
	https://github.com/weaverse-techtide/weaverse-backend/issues/167

	모델2: Video
	모델3: VideoEventDate

	모델 관계 고민
	의견: 결제된 강의 영상만 영상 시청
	  유저  : Video = 1 : N 
	  Video : VideoEventDate = 1 : N
	의견: 권한 설정와 별개로 유저와 Video 는 각각 독립 적인 관계
	  - 유저  : VideoEventDate = 1 : N
	  - Video : VideoEventDate = 1 : N

	추가 - WatchHistory 모델 추가 고민
	  - 목적: 유저가 Video 모델와 VideoEventDate 관리하자.
	  - 의견: VideoEventDate와 WatchHistory의 역할이 겹친다.
	  - 의견: 유지보수상 이벤트 발생시 수정하는 일 더많이 생긴다.

### Course,Mission(courses.app)

	모델1: Curriculum
	모델2: Course
	모델3: Lecture
	모델4: Topic
	모델5: MultipleChoiceQuestion
	모델6: Assignment

### payment(payments.app)

	모델1: Cart
	모델2: CartItem
	모델3: Order
	- 오더에서 Video 재생 여부를 결정하자.
	모델4: OrderItem
	모델5: UserBillingAddress
	모델6: Payment
	- materials에 UserVideo모델 추가해서, 결제여부 시청 가능한 영상 조회 하자.