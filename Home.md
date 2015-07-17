Welcome to the studyflashcard-back wiki!

# 개발환경
윈도우7, 이클립스 mars, 스프링 4.1, hibernate 4.3, gradle(plugin)

# 개발초기
gradle을 통해 spring-boot의 spring-rest 예제를 github를 통해 받았다.
hibernate를 사용했는데, 
초기에 데이터베이스 제품군을 정하지 못 한 것도 있고, (mysql, oracle, postgresql 등)
특정 제품군에 종속되지 않으며, 클래스 어노테이션 정보를 이용해서 테이블을 자동으로 생성해 주는 옵션을 사용할 수 있다.

## gradle
 * hibernate를 추가
 * h2 데이터베이스 사용 (내장형DB로 스프링을 띄울 때 같이 띄움)
  
## 상수 매퍼객체로 enum 사용
데이터베이스에서 상태코드, 구분코드 등 어떤 상태를 저장하는 필드 등에서 상수를 사용하는 경우가 많은데, 이런 경우에 해당 코드들을 자바에서 관리하기가 꽤 어려웠다.
그래서 enum을 선언하여 entity에 직접 enum 멤버 변수를 선언하여 DB에 insert/select 등의 작업을 할 때 enum으로 연동되도록 hibernate의 UserType을 추가해 매핑을 손쉽게 한다.