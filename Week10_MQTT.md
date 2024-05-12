목차
=
- MQTT
- 초음파센서
- 능동부저

<br>
<br>

MQTT
=
<u>MQTT는 프로토콜의 한 종류로,   
(Message Queuing Telemetry Transport)의 약자이다.</u>   

<br>

웹 데이터를 전송하는 HTTP와는 달리,   
**짧은 메시지**를 전송하는 것에 특화되어 있기에 빠르다.   
또한 **낮은 대역폭**을 대상으로 하며 **지속적인 연결**을 지향하기에,   
느리고 품질이 낮은 네트워크에서도 안정적인 전송이 가능하다.   

<br>

MQTT의 이와 같은 특징으로 인하여    
소량의 측정 데이터를 주기적으로 받는 IoT 분야에서 주로 사용된다.   

<br>

그러나 MQTT는 브로커라 정의되는 **중계장치**가 있어야 하는데,   
이는 브로커 서비스를 제공하는 회사를 통해 사용할 수 있다.   
해당 강의에서는 MQTT Broker Mosquitto 서비스를 이용하였다.   

<br>
<br>

초음파센서
=
초음파 센서는 거리를 측정하는 센서로, 대상에 보낸 초음파가    
반사되어 돌아오는 시간을 측정함으로써 작동한다.   
해당 예제에서는 초음파 센서를  ESP32에 연결하고,   
MQTT 프로토콜을 활용해 측정값을 확인할 것이다.   

<br>

![KakaoTalk_20240512_095155013](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/0db10fee-8c83-4166-b7ab-0609717c420d)
![KakaoTalk_20240512_094654312](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/eda4368f-5846-4d1e-88de-8f5b291b92fc)   
준비물 및 회로 연결은 이와 동일하다.   
실행에 앞서, 초음파센서의 작동 확인을 위해 다음 코드를 작성한다.   

<br>

```
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

<br>

이에 대한 실행 결과는 아래와 같다.   
![스크린샷 2024-05-11 144114](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/7f5d7d09-718f-415e-8402-847ae6586ffd)      

<br>

본격적으로 예제를 실행시키기 전에,   
PubSubClient by Nick O’Leary 라이브러리를 설치한다.


