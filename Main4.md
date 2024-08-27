* 4주차

## 안드로이드 04
* 액티비디 전환
> Intent 클래스 
// 인텐트 객체 생성
Intent intent = new Intent(FirstScreen.this, SecondScreen.class);
// 새로운 화면 생성 요청
startActivity(intent);

바로가기 : Intent.FLAG_ACTIVITY_CLEAR_UP6

데이터 전달 : putExtra("key", value)

> Application class 
- 모든 Activity들은 Application에 언제든 접근 가능
- 공통된 데이터를 여기에 저장
- android.app.Application Class를 상속받아서 사용한다,
- MyApplication myApplication = (MyApplication) getApplicationContext();
- onCreate(); onLowMemory(); onConfigurationChanged()


## 안드로이드 05
progressBar
불확정 모드 : 정확한 수치나 범위를 계산 못하는 경우
확정 모드 : 진행중인 상황을 정확히 수치로 표현되는 경우

쓰레드(thread) - 또 다른 하나의 실행 단위
프로세스 - 실행 프로그램
프로세스안에 쓰레드가 실행된다.
멀티 프로세스와 멀티 쓰레드의 차이는?
프로세스는 독립된 메모리 공간을 할당받는다.
쓰레드는 스택영역만 다르 공간으로 할당 받고 나머지 영역은 공유한다.

























