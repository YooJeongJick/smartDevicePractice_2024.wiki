목차
=
- 예제 준비
- 디지털 출력
- 아날로그 출력
- 디지털 입력   
- 아날로그 입력

<br>
<br>

> _ESP32는 와이파이 및 블루투스를 사용할 수 있기에 IO의 범위가 넓은 편이다.   
그중 가장 중요한 것이 **GPIO**(General Purpose Input Output)인데,   
광범위하게 입출력 데이터를 주고받을 수 있는 통로를 의미한다.   
해당 예제에서는 이와 같은 통로에 장치들을 연결해 코드 내용을 적용시켜볼 것이다._   

<br>
<br>

예제 준비
=
즉, 이번 회차의 예제는 ESP32에 다양한 모듈을 연결시켜 진행하기 때문에      
회로 연결에 대한 기본적인 이해가 필수적이다.   

<br>

회로 연결 방법은 다음과 같이    
모듈의 SVG 위치와 ESP32의 SVG위치를 맞춰서   
점퍼케이블을 연결시켜주면 된다.   
![프레젠테이션1](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/e4f7e3a0-1018-4cb0-9b59-ab30226908cd)   

<br>

이와 함께, 예제 코드는 작성은 앞서 설치한 Arduino IDE에서 진행하면 된다.   
<https://github.com/YooJeongJick/smartDevicePractice_2024/wiki/Week2_ESP32SetUp>   

<br>
<br>

디지털 출력
=
디지털 출력 예제는 ESP32에서 디지털 출력을 사용해   
LED 모듈을 켜고 끄는 활동이다.

<br>

![슬라이드1](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/f6030b1f-3c83-4200-9250-151f78316321)
![슬라이드2](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/383e1183-6760-4aff-95f7-c91b12211636)   
> _**Acuator**(액추에이터)란 폭넓은 의미를 가지고 있지만,    
IT 분야에서는 입력된 신호에 의해 작동하는 기기를 의미한다.   
해당 예제에서 사용되는 **LED 모듈**이 이와 근접하다._
    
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

<br>
<br>

아날로그 출력
=
아날로그 출력 예제는 ESP32에서 아날로그 출력을 사용해   
LED 모듈을 켜고 끄는 활동이다.

<br>

아날로그 출력을 위한 준비물 및 회로 연결은 디지털 출력과 동일하고,     
예제를 실행시키기 위한 코드는 다음과 같다.   

<br>

```
const int ledPin = 4;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {

  // LED 밝기 증가
  for (int i = 0; i <= 255; i++) {
    analogWrite(ledPin, i);
    delay(15);
  }

  // LED 밝기 감소
    for (int i = 255; i >= 0; i--) {
    analogWrite(ledPin, i);
    delay(15);
  }
  
}
```
> _&nbsp;디지털 신호는 조명을 껐다 키는 단순 작업은 쉽지만,   
0과 1이라는 단적인 신호로 구성되어 있기 때문에   
조명의 밝기를 조정하는 정밀 작업에는 어려움이 있다.   
&nbsp;이러한 단점을 극복하기 위해 등장한 것이 PWM으로   
Pulse Width Modulation, 펄스 폭 변조이다. ESP32는 이와 같은 PWM 출력을 지원한다.     
PWM 출력 자체는 디지털이지만, 아날로그 신호처럼  밝기를 조절시킬 수 있다.      
&nbsp;즉, **해당 코드의 analogWrite 함수를 사용 시 PWM 방식으로 출력이 된다.**_

<br>

이에 대한 실행 결과는 아래와 같다  

<br>

![20240321_112320_1](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/2e1e0f26-6ff5-43ef-9db6-e51561e9db5e)

<br>
<br>

디지털 입력
=
디지털 입력 예제는 ESP32에서 디지털 입력을 받아      
LED 모듈을 켜고 끄는 활동이다.

<br>

![슬라이드3](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/8704e078-9513-42af-bd50-8a9bf0a14cb8)
![슬라이드4](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/f988bc4f-29aa-4663-aefe-1edf1303eacf)   
디지털 입력을 위한 준비물 및 회로 연결은 이러하고,     
예제를 실행시키기 위한 코드는 다음과 같다.

<br>

```
const int buttonPin = 33; // buttonPint 번호 설정
const int ledPin = 4; // ledPin 번호 설정
int buttonState = 0; // button 상태 확인을 위한 변수

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  
  // button 상태 확인
  buttonState = digitalRead(buttonPin);

  if (buttonState == LOW) { // LOW, 버튼이 눌림
    digitalWrite(ledPin, HIGH); // LED 켜짐
  } else {
    digitalWrite(ledPin, LOW); // LED 꺼짐
  }

}
```   
이에 대한 실행 결과는 아래와 같다  

<br>

![20240321_113953_1](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/bd60db70-65ad-48fe-b7ae-cf2cc5ea354f)

<br>
<br>

아날로그 입력
=
아날로그 입력 예제는 ESP32에서 아날로그 입력을 받아      
LED 모듈의 밝기를 조절하는 활동이다.   

<br>

![슬라이드5](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/1d5866fa-0740-45ae-98e5-3c9116250bb9)
![슬라이드6](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/389d2e06-0eb2-4ab0-af69-5a900c7c6523)     
아날로그 입력을 위한 준비물 및 회로 연결은 이러하고,     
예제를 실행시키기 위한 코드는 다음과 같다.   

<br>

```
const int potPin = 34;
const int ledPin = 4;
int potValue = 0; // 가변저항 값 확인을 위한 변수

void setup() {
  pinMode(potPin, INPUT);
  pinMode(ledPin, OUTPUT);
}

void loop() {

  // 가변저항 값 확인
  potValue = analogRead(potPin);

  analogWrite(ledPin, map(potValue, 0, 4095, 0, 255));
  delay(500);

}
```   
이에 대한 실행 결과는 아래와 같다  

<br>

![20240321_115050_1](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/2d6f0ffe-7182-45d5-9fa0-3640dc3dcf14)

