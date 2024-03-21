목차
=
- 회로 연결
- 코드 입력
-
- 디지털 출력


<br>
<br>

디지털 출력
=
디지털 출력 예제는 ESP32에서 디지털 출력을 사용해   
LED 모듈을 켜고 끄는 활동이다.

<br>

![슬라이드1](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/bcd30613-aca5-45fd-9da1-edc8e44c1cdc)
![슬라이드2](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/e3c3b2b5-4b01-4345-80a6-5f6a0f0bae49)   
디지털 출력을 위한 준비물 및 회로 연결은 이러하고,     
예제를 실행시키기 위한 코드는 다음과 같다.

<br>

```
const int ledPin = 4; // ledPin 번호 설정

// 리셋 및 보드 전원 공급 시 한 번 실행 
void setup() {
  pinMode(ledPin, OUTPUT);
}

// 전원이 꺼질 때까지 계속해서 실행 
void loop() { 

  digitalWrite(ledPin, HIGH); // HiGH, LED 켜짐  
  delay(1000); // 1초 기다리기                     
  digitalWrite(ledPin, LOW); // LOW, LED 꺼짐 
  delay(1000); // 1초 기다리기
  
}
```   
이에 대한 실행 결과는 아래와 같다  

<br>

![20240321_111505_1](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/b9593f59-788a-4ec9-8ecf-7300a7ec722c)
