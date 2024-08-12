# 객체 지향 프로그래밍 기초
## 자바 01
* 1. 자바 환경설정
https://www.oracle.com/kr/java/technologies/downloads/#jdk22-windows
* 2. 이클립스 설치
https://www.eclipse.org/downloads/
* 3. 교수님 github
https://github.com/heegyun/HRD_Java
https://github.com/heegyun/24_HRD_JAVA(수업)
* 4. 프로그래머스, 코드업
https://programmers.co.kr/
https://codeup.kr/
* 5. d2폰트
https://github.com/naver/d2codingfont
1. 이클립스
>  자바 클래스 이름 = 대문자
>  method = 함수역할
>  폰트 변경 window - Preferenecs - font검색 - edit

2. 자바
대소문자 구분, 대문자 = 클래스, 소문자 = 객체

### 예제
> 1번째 예제 
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/Hello.java

>  2번째 예제(기본형 변수)
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/VarTest1.java

>  3번째 예제(변수 문제)
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/VarTest2.java

>  4번째 예제(연산)
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/VarTest3.java

>  5번째 예제(참조 변수 scanner 입력)
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/VarTest4.java

>  6번째 예제(scanner 문제)
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/VarTest5.java

>  7번째 예제(4칙연산 이용한 간단한 계산기
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/VarTest6.java


## 자바 02
1. 비교 연산자 : 동등(==,!=) 또는 크기(>,<,>=,=<)를 평가해서 boolean 타입인 true/false를 산출
                문자열을 비교할 때는 동등(==,!=)연산자를 대신하여 equals과 !equals를 사용

* 조건문과 반복문
1. 조건문(if문, switch문)
> if문 예제 
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/IfExam.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/IfExam2.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/IfExam3.java

> switch문 - 변수값에 따라 case를 실행

2. 반복문(for문, while문, do-while문) 
> for문 예제
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/ForExam1.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/ForExam2.java

> while문 예제
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/WhileExam1.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/WhileExam2.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/WhileExam3.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/WhileExam4.java

> continue문 예제
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/ConExam1.java

> Random 클래스 예제
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/RandomExam.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/RandomExam2.java

> 3,6,9게임
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/Game1.java


* 참조 타입
1. stack(지역 변수)
2. hip(주소)
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/RefType.java


## 자바 03

> 배열 예제
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/ArrayCreateByValueListExample.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/ArrayCreateByValueListExample2.java

> 열거(Enum) 타입, Calendar
- 데이터 중에는 몇가지 한정된 값을 갖는 경우가 있다. 예를들어 요일은 월, 화,수,목,금,토,일이라는 7개의 값 을 , 계절은 봄,여름,가을 ,겨울이라는 4개 값을 갖는다. 이와 같이 한정된 값을 갖는 타입을 열거 타입 이라고 한다.
public enum Week{ MONDAY,..}
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/Week.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/WeekExample.java

> while문과 Scanner의 nextLine() 메소드를 이용한 점수 분석 프로그램
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/Score1.java

* 6장 
> 객체는 속성(필드) 동작(메소드)으로 구성
> 객체 지향 프로그래밍(OPP) - 객체 객체들을 먼저 만들고, 이 객체들을 하나씩 조립해서 완성된 프로그래밍 기법
> 클래스로부터 객체를 생성하려면 객체 생성 연산자인 new가 필요

> 클래스 구성 멤버
1. 필드 : 객체의 데이터가 저장되는 곳
> 객체 모델링
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/Person.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/JobApp.java

2. 생성자 : 객체 생성 시 초기화 역할 담당

> car
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/Car.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/CarExample.java

3. 메소드 : 객체의 동작으로 호출 시 실행하는 블록
- 반환타입 있고, 매개변수 있는 메소드 : int a (int a, int b)
- 반환타입 있고, 매개변수 없는 메소드 : int a ()
- 반환타입 없고, 매개변수 있는 메소드 : void a (int a, int b)
- 반환타입 없고, 매개변수 없는 메소드 : void a ()
> 계산기
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/Calculator.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/CalculatorTest.java

>6장 13,14,15 문제(클래스)
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/Member.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/MemberService.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/MemberTest.java


## 자바 04
- 반환과 매개변수 별 특징 main
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/Main.java

- 구인직업 좝 펄쓴
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/Person.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/JobApp.java

- getter, setter carexam
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/CarExam.java


-은행 4개
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/Account.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/BankApplication.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/Account2.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/BankApplication2.java

> 7장
- 스마트폰 extend
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/Phone.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/SmartPhone.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/SmartPhoneExample.java

- tire,car
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/Tire.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/HankookTire.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/KumhoTire.java

- 게임
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day04/GameCharacterTest.java



 