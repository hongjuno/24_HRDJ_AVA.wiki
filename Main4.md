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




















