# 3주차

## 자바 09
* 20장 데이터베이스 입출력
> JDBC Driver - JDBC 인터페이스를 구현한 것으로, DBMS마다 별도로 다운로드받아 사용
> DriverManager 클래스 - JDBC Driver를 관리하며 DB와 연결해서 Connection 구현 객체를 생성
> Connection 인터페이스 - Statement, PreparedStatement, CallableSatement 구현 객체를 생성하며, 트랜잭션 처리 및 DB 연결을 끊을 때 사용
> Statement 인터페이스 - SQL의 DDL 과 DML문 실행 시 사용
> PreparedStatement - SQL의 DDL, DML 문 실행 시 사용, 매개변수화된 SQL 문을 써 편리성과 보안성 유리
> CallableStatement - DB에 저장되어있는 프로시저와 함수를 호출할 때 사용 


> sql과 이클립스 연결, workbench
https://github.com/hongjuno/24_HRDJ_AVA/tree/main/day09


## 자바 10
> JDBC 드라이버 로딩, 데이터 베이스 연결
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day10/ConnectDB.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day10/ConnectDBTest.java


> 게시판 생성
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day10/Board.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day10/DataModel.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day10/BoardExample.java



## 안드로이드 스튜디오 01
1. 자바 개발도구설치 : JDKJAVA(JAVA SE)
2. 안드로이드 SDK 설치(JAVA EE)
3. 에뮬레이터 설치

Activity_main.xml : 앱의 레이아웃 즉 화명 구성을 담당하는 파일
MainActivity.java : xml에 배치된 위젯등릐 기능을 구현하는 파일

오버로딩 : 함수 이름은 동일하지만 매개변수 개수/타입이 다른 함수를 만드는 것
오버라이딩 : 상속에서 쓰이는 개념으로, 부모 클래스의 함수를 자식 클래스에서 재정의하여 사용하는 것
< /> : 태그

## 안드리오 스튜디오 02
Button 이벤트 발생 - 메세지 전송 또는 화면 전환 등 어떤 동작을 구현한다 -> 리스너
Listense라는 이름의 인터페이스를 제공
Button을 생성한 후에 onClickListener를 구현하고 각 이벤트 처리

  android:scaleType="fitXY" : 가로 세로 크기를 화면에 맞춘다
                    "center
함수 : 하나의 특별한 목적의 작업을 수행하기 위해 독립적으로 설계된 코드의 집합이다.
       함수로 구현된 기능은 여러 곳에서 호출되어 사용이 가능하다
메소드 : 객체의 기능을 구현하기 위한 클래스 내부에 구현되는 함수입니다.
         멤버 함수라고도 합니다.
         메서드를 구현하면 객체의 기능을 구현하는 것입니다.()


클래스 : 선언과 구현이 모두존재
인터페이스 : 선언만 존재, 추상 클래스로 사용

메소드(함수) 선언 : (public static void main(String[] args) {  })
                   스태틱 이후부터 선언
정의 : 어떠한 문제를 처리하기 위한 방법을 소스 코드로 묶어놓고 필요(호출)에 따라 동작하는 기능 정도로 생각할 수 있다
호출 


### 안드리오 스튜디오 03

new 연산자 : 객체를 생성해주는 역할
클래스 :  멤버 변수(필드)와 멤버 함수(메서드)로 구성
생성자 : 객체가 생성될 때 자동으로 호출되는 특수 목적의 멤버함수(메소드)로 객체의 초기화를 위해 사용된다.

4가지 상태 : 실행(active), 일시 정지(Pause), 정지(stop), 불실행(lnactive)
--> onCreate(), onStart(), onRestart(), onResume(), onPause(), onStop(), onDestrory()








