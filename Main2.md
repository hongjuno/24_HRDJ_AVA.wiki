#  2주차
## 자바 05
> 필드, 생성자, 메소드, extends, getter setter 복습
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/SchoolApp.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/Person.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/Teacter.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/Student.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/Staff.java


> 추상클래스 abstract 애니멀
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/AnimalTest.java


> 인터페이스 print
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/PrintText.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/Printable.java


> implement(인터페이스를 구현한 객체)
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/Main.java


> 매개변수의 다형성(매개변수 타입을 인터페이스로 선언하면 메소드 호출 시 다양한 구현 개체를 대입할 수 있음)드라이버테스트
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/DriverTest.java

> 8장 6번 애니멀
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/AnimalTest.java

> 8장 7번 dao
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/DaoExample.java


* 9장
> 정적 중첩 인터페이스, 익명 객체 button, 스윙
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day05/SwingTest.java


## 자바 06
> 실전 객체지향 프로그래밍 
https://github.com/hongjuno/24_HRDJ_AVA/tree/main/day06

> 예외처리 account, insuff
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day06_1/AccountExample.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day06_1/InsufficientException.java

> FileWriter
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day06_1/FileWirteExample.java

## 자바 07
### 18장 자바 입출력 
1. 스트림 이란
> Data source(File, Keyboard, 원격 컴퓨터) : 데이터의 근원(소스)
> Data Destination : 데이터가 최종적으로 도착하는 곳
> ex) System 클래스의 InputStream 클래스 변수 -> in -> PrintStream 클래스 변수 -> out/err

데이터 소스o===============================>o프로그램o====================>o 데이터 목적지
                    입력 스트림                           출력 스트림

https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day07/InputStreamTest.java

> 키보드로 입력받고 파일로 출력하는 ex
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day07/Fileout.java

> 파일 복사기능
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day07/FileCopyAndConsoleOut.java


> 파일 ex
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day07/FilesExample.java


2. 스트림의 특징
> FIFO구조
> 단 방향(읽는 스트림/쓰는 스트림 엄격히 구분)
> 스트림에 들어간 데이터가 처리되기 전에는 스트림을 사용하는 스레드는 블럭킹에 빠진다
> 유연한 구조 

3. 스트림의 구분
> 스트림에서 다루는 데이터가 무엇이냐에 따라 구분
1) 바이트기반 스트림(1바이트 단위로 데이터가 이동) - XXXOutputStream/InputStream

2) 캐릭터기반 스트림(2바이트 단위로 데이터가 이동) - XXXWriter/Reader 한글 등 텍스트 기반의 데이터를 세야 할때 씀

> 스트림안에 들어온 데이터를 그대로 내보내느냐, 아님 가공절차를 거친 뒤 내보내느냐
1) Node Steam : 노드 스트림만이 데이터 소스에 직접 연결이 가능하다.

2. Filer Steam : 데이터 소스에 직접 연결이 불가능하고, 데이터 소스에 직접 연결한 노드스트림을 가공하는 역할을 하는 스트림이다. 따라서 노드 스트림과 연결해서 써야 함



### 19장 네트워크
> 서버 : 서비스를 제공하는 프로그램
> 클라이언트 : 서비스를 요청하는 프로그램
> 먼저 클리이언트가 서비스를 요청하고 서버는 처리 결과를 응답으로 제공


> ip 주소 
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day07/InetAddressExample.java

> TCP           server, clinet
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day07/ServerExample.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day07/ClientExample.java

> EchoServer
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day07/EchoServer.java
https://github.com/hongjuno/24_HRDJ_AVA/blob/main/day07/EchoClient.java


### 14장 멀티 스레드
> 스레드 : 코드의 실행 흐름

> 메인 스레드
- main()메소드의 첫 코드부터 순차적으로 실행하며 메소드안의 마지막 코드를 실행하거나 return 문을 만나면 실행 조료
- 메인 스레드는 추가 작업 스레드들을 만들어서 실행시킬 수 있음
- 메인 스레드가 작업 스레드보다 먼저 종료되더라도 작업 스레드가 계속 실행중이라면 종료되지 않음

> 작업 스레드
- 멀티 스레드 프로그램을 개발 시 먼저 몇 개의 작업을 병렬로 실행할지 결정하고 각 작업 별로 스레드를 생성 


## 자바 08
> 서버, 클라이언트간의 대화    콘솔 두개


> 멀티 클라이언트 2개


### 15장 컬렉션
> 7번 문제 리스트 










