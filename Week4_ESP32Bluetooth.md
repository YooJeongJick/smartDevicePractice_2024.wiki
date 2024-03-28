목차
=
- 블루투스
  - 정의
  - 예제

- RGB LED

<br>
<br>

블루투스
=
정의
-
ESP32는 이와 같은 블루투스 통신을 지원하는데,   
해당 예제에서는 블루투스 클래식 방식으로 스마트폰과 통신해 볼 것이다.  
 
<br>
<br>

예제
-
예제를 실행시키기 위한 코드는 다음과 같다.   
```
#include "BluetoothSerial.h"

const char *pin = "1234";

String device_name = "ESP32-BT-JUSTICE"; 
// 기기 이름, 자율적으로 설정 가능

BluetoothSerial SerialBT;


void setup() {

  Serial.begin(115200); 
  // Serial.begin(전송 속도); 
  SerialBT.begin("ESP32-BT-JUSTICE"); 
  // SerialBT.begin(앞서 작성한 기기 이름)

}

void loop() {

  if (Serial.available()) {
    SerialBT.write(Serial.read());

  }

  if (SerialBT.available()) {
    Serial.write(SerialBT.read());
  }

  delay(20);
}
```
<br>

코드를 실행하고 스마트폰의 블루투스 설정에 들어가면   
ESP32 기기가 추가된 것을 볼 수 있는데, 이를 다음과 같이 등록시켜주면 된다.   

<br>
<br>

RGB LED
=
RGB LED 예제는 ESP32에서    
RGB LED 모듈의 색상을 변경하는 활동이다.   

<br>

예제를 위한 준비물 및 회로 연결은 이러하고,   
작성해야 할 실행 코드는 다음과 같다.   
