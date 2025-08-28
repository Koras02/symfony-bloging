# Symfony Tutorial 

## 1. 기본 이해 & 환경 세팅
 - Symfony란 무엇인가?
 - Symfony vs Laravel 비교 (Symfony를 선택한 이유)
 - 개발 환경 준비 (PHP, Composer, Symfony CLI, IDE 세팅)
 - 첫 프로젝트 생성 & 기본 실행 (`symfony new`, `symfony serve`)

 ---

 ## 2. 프로젝트 구조 파악
 - Symfony 디렉토리 구조 해석(config src, templates, public 등)
 - HTTP 요청/응답 흐름 (Front Controller 패턴)
 - Bundle & Component 개념 이해 
 - MVC 구조와 컨트롤러 기본 작성

 ---

 ## 3. 라우팅 & 컨트롤러
 - Symfony 라우팅 시스템 (Anntation, YAML, PHP 방식)
 - Controller 작성법 & Request/Response 객체 다루기
 - 라우터 파라미터와 URL 매핑
 - 라우터 디버깅(`bin/console debug:router`)

 ---

 ## 4. 템플릿 엔진 (Twig)
 - Twig 기본 문법 (변수 출력, if/for 문법)
 - 템플릿 상속 & 블록 구조
 - 공통 레이아웃 만들기 (header/footer)
 - 컨트롤러와 Twig 연결

 ---

 ## 5. 데이터베이스 & Doctrine ORM
 - Doctrine ORM 
 - 엔티티(Entity) 생성 및 매핑
 - 마이그레이션(`bin/console make:migration`)
 - CRUD 기본 예제 만들기
 - 관계 설정 (1:N, N:M)

 --- 

 ## 6. 폼(Form) & 유효성 검사
 - Symfony Form 컴포넌트
 - 입력값 처리 & 검증(Validation)
 - CSRF 토큰 이해 
 - Bootstrap 등 CSS 프레임워크 연동

 ---

 ## 7. 보안 & 인증
 - Security & Bundle 개념
 - 로그인 & 로그아웃 구현
 - 사용자 인증(User Provider)
 - 권한(Role)과 접근 제어
 - JWT/OAuth2 (API 인증)

 --- 

 ## 8. 서비스 & 의존성 주입(DI)
 - Symfony 서비스 컨테이너 이해
 - 의존성 주입(DI) 패턴
 - Custom Service 만들기
 - Event & Listner, Middleware 구조

---

## 9. 고급 기능
- API Platform 연동 (Restful API, GraphQL)
- 캐시(Cache), 세션(Session) 다루기
- 이벤트 디스패치(Event Dispatcher)
- 메일러(Mailer) 사용하기

---

## 10. 실전 프로젝트 
- 블로그 만들기 (게시판 + 회원가입/로그인)
- 간단한 쇼핑몰 (상품 등록 + 장바구니)
- API 서버 만들기 (React/Vue/Flutter와 연동)

---

