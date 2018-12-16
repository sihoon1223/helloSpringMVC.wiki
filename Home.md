Welcome to the helloSpringMVC wiki!

학점관리 시스템을 구현했습니다. Spring을 이용한 프로젝트입니다.
mvc 패턴을 적용하여 각각 패키지에 정리해두었습니다.

HomeController,LoginController,OfferController는 각각의 home, login화면 그리고 offer와 관련된 서비스나 클래스의 처리를 담당합니다.

DB와의 연동을 위해서 DAO 클래스로는 OfferDAO 클래스를 작성했습니다.
현재 레코드 개수를 조회하고, 레코드를 가져와 객체로 리턴받고,  레코드 삽입이 가능합니다.

model로는 Offer 클래스를 작성하였습니다.
수강년도, 학기, 과목코드, 과목이름, 타입, 학점으로 이루어진 모델입니다.

service로는 OfferService를 이용합니다.

전체적으로 프로그램은 1. 로그인화면( 인증포함) 2.홈화면(학기별 이수 학점 조회/수강신청/수강신청 조회 메뉴)
3. 학기별 이수 학점 조회 4. 클릭시 해당 학기의 학점을 자세히 조회 5. 수강신청 6. 수강신청한 교과목 조회로 이루어져있습니다.
