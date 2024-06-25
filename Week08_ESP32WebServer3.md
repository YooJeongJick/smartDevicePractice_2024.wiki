목차
=
- 정의
  - 유동 IP
  - DDNS

- 온습도
- 포트포워딩
- OSI 7 계층

<br>
<br>

정의
=
유동 IP
-
**유동 IP**는 dynamic address 으로도 불리는데,   
이는 <u>변화하는 IP라는 뜻을</u> 담고 있다.   

<br>

예를 들어 각각의 컴퓨터가 지닌 IP가 있다고 할 때   
장기간 미사용 시, 통신사는 부여했던 IP 주소를 회수한다.   
회수한 IP는 새로운 가입자에게 다시 부여되며,   
기존의 컴퓨터가 다시 접속하면 새로운 IP를 부여한다.   

<br>

위와 같은 방식을 사용하는 이유는    
통신사가 지닌 IP는 한정적이기 때문인데,   
<u>일반적으로 사용되는 IP는 대부분 이에 속한다.</u>   

<br>
<br>

DDNS
-
하지만, 앞선 유동 IP를 이용할 시 접속 상의 문제가 발생할 수 있다.   
이는 도메인 주소와 IP 주소가 연결 되어 있지만,   
IP 주소가 바뀌어도 도메인은 기존 IP 주소와 연결되어 있기 때문이다.   

<br>

이를 방지하기 위해, <u>도메인과 IP를 지속적으로 동기화 시키는 것이</u> **DDNS**이다.   

<br>
<br>

온습도
=
앞선 7주 차 강의에서 DH11 모듈의 데이터를    
웹페이지로 구현해 보았는데,   
해당 강의에서는 이와 같은 내용을    
단순화 시킨 예제를 진행할 것이다.   

<br>

![NKakaoTalk_20240418_150343592](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/2e048857-53b7-4d40-bca4-816c3ad58279)
![N스크린샷 2024-04-18 111701](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/9e54e8f8-4428-4ab1-90ff-bdc397f3884e)   
온습도 예제를 위한 준비물 및 회로 연결은 이전과 같으며,   
예제를 실행시키기 위한 코드는 다음과 같다.   

<br>

```
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

const char* ssid = "WEBSERVER";
const char* password = "20240403";

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀
#define DHTTYPE DHT11    

// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
  }

  // ESP32 로컬 IP 주소 출력
  Serial.println(WiFi.localIP());

  // 루트(/) 웹 페이지 라우팅
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    String temperature = readDHTTemperature();
    String humidity = readDHTHumidity();
    String response = "온도 " + temperature + "\n습도 " + humidity;
    request->send(200, "text/plain; charset=utf-8", response);
  });

  // 서버 시작
  server.begin();
}

void loop(){
}
```
<br>

기존의 인터넷 설정 역시 동일하다.   
[Week05_ESP32WebServer1](https://github.com/YooJeongJick/smartDevicePractice_2024/wiki/Week05_ESP32WebServer1) (예제 > 기본)      
```
const char* ssid = "WEBSERVER";
const char* password = "20240403";
```

<br>

이에 대한 실행 결과는 아래와 같다.   
![N스크린샷 2024-04-19 210100](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/6396d87a-039f-4b22-a555-56b3612c7711)   

<br>

앞서 제공받은 IP를 브라우저 주소 입력창에 작성하면 된다.       
해당 예제에서는 크롬 브라우저를 사용하였다.   
![N스크린샷 2024-04-29 190547](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/4792aa67-3c3e-4ca2-9da6-da7b6fe451c1)   
단, 온습도 변화가 자동으로 적용되었던 지난 예제와는 달리   
이번 예제는 새로고침을 통해 직접 동기화를 시켜야 한다.   

<br>
<br>

포트포워딩
=
앞선 강의에서는 구현한 웹을 내부 인터넷으로만 구현했는데,   
이와 같은 로컬 서버를 외부 인터넷에 노출하는 다양한 방법이 있다.   
그중, 해당 실습에서는 포트포워딩을 구현해 볼 것이다.   
> 포트포워딩 구현은 사용하는 공유기 기종에 따른 차이가 있음에 유의해야 한다.   
해당 강의에서는 TP-Link 공유기를 사용하였다.

<br>

우선 브라우저를 통해 192.168.0.1 주소에 접속한다.   
이는 공유기의 기본 IP 주소를 의미한다.   

<br>

주소에 따라 접속하였으면 로그인을 진행한다.   
TP-Link 장치의 기본 사용자 이름 및 암호는    
admin이기 때문에, 이를 입력하여 로그인했다.   
![N스크린샷 2024-04-30 193521](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/aaaa94d2-e2f8-4abc-a242-1bc270bf8fa1)   

<br>

로그인 완료 시, 다음과 같은 창으로 이동할 수 있다.   
![N스크린샷 2024-04-30 193643](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/9e7df791-abe0-4f8c-94c6-e6ea641b5670)   

<br>

이후 왼쪽 메뉴에서 포워딩 > 포트 포워딩을 선택한다.   
![N스크린샷 2024-04-30 193801](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/73427c03-b6b9-48fb-96fd-c570a063cb46)   

<br>

포트포워딩을 진행하기 위해선 현재 사용자의 IP를 알아야 하는데,   
cmd를 통해 IP를 찾는 방법은 다음과 같다.   
![N스크린샷 2024-04-30 193917](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/c7662ae6-28e1-414a-bd4c-4957b2c3a7b1)
![N스크린샷 2024-04-30 193928](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/735c6ad9-e417-4cb8-bef3-a172b10c65ef)   

<br>

위의 과정을 통해 찾은 내용을 IP 주소란에 입력하고,   
서비스 포트와 내부 포트란에는 각각 80을 입력한다.   
![N스크린샷 2024-04-30 194200](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/1bea7439-349b-4580-8452-372fd3a3f4c6)  

<br>
  
앞선 같은 과정을 거치던 중, 오류가 발생했다.   
![N스크린샷 2024-04-30 194611](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/2ffee9f7-f51e-4b59-9991-decf7cf0042e)   

<br> 

이는 왼쪽 메뉴에서 보안 > 원격 관리창에서    
웹 원격 접속 관리 포트를 변경하여 해결할 수 있다.   
해당 예제에서는 80 -> 8080로 변경했다.   
![N스크린샷 2024-04-30 194708](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/f4fe56f0-8756-4dcd-9b4c-6e75de7270ff)   

<br> 

이후 다시 포트포워딩을 설정하면, 정상적으로 수행되는 것을 볼 수 있다.   
![N스크린샷 2024-04-30 194752](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/4b5c1855-a23f-48ec-8028-1a42decadb68)   

<br>
<br>

OSI 7 계층
=
OSI 7 계층은 네트워크 통신 과정을    
7단계로 나눈 표준 모델을 의미한다.   

<br>

이와 같이 구분을 시도한 이유는   
과정을 단계별로 파악하기 위함이다.   
즉 네트워크의 이해 및 설계가 쉬워지고,   
오류를 쉽게 파악할 수 있다는 장점이 존재한다.   

<br>

***

<br>

OSI 7 계층의 각자 역할은 다음과 같다.   

<br>

<u>7계층 - 응용 계층 (Application Layer)</u>   
사용자로부터 정보를 입력받거나 전달하는 등   
사용자와 직접 상호 작용하는 유일한 계층이다.   
대표적으로, **HTTP** 프로토콜이 이에 속한다.   

<br>

<u>6계층 - 표현 계층 (Presentation Layer)</u>   
응용 계층이 데이터를 사용할 수 있도록   
변환, 암호화, 압축 등을 담당한다.   

<br>

<u>5계층 - 세션 계층 (Session Layer)</u>   
통신을 시작하고 종료하는 등   
네트워크의 연결을 관리한다.   

<br>

<u>4계층 - 전송 계층 (Transport Layer)</u>   
데이터를 **세그먼트** 단위로 분할하거나   
반대로 세그먼트를 다시 조립 한다.   
전송 속도를 제어하는 **흐름 제어** 및   
전송 여부를 확인하고 재전송하는      
**오류 제어**와 같은 역할도 담당한다.   
대표적으로, TCP 및 UDP 프로토콜이   
전송 계층 내에 소속되어 있다.   

<br>

<u>3계층 - 네트워크 계층 (Network Layer)</u>   
세그먼트를 **패킷** 단위로 분할하거나   
반대로 패킷을 다시 조립 한다.   
다른 네트워크 간 전송을 담당하며,   
데이터가 목적지에 도달하기 위해   
안전하고 빠른 경로를 찾는데,   
이를 **라우팅**이라고 부른다.   
또한, 논리적 주소인 **IP 주소**를 사용한다.   

<br>

<u>2계층 - 데이터 링크 계층 (DataLink Layer)</u>   
패킷을 **프레임** 단위로 분할하며,   
동일한 네트워크 간 전송을 담당한다.   
**흐름 제어** 및 **오류 제어**의 역할도 있으며,   
물리적 주소인 **MAC 주소**를 사용한다.   

<br>

<u>1계층 - 물리 계층 (DataLink Layer)</u>   
0과 1의 **비트** 단위를 사용하며,   
물리적 장치를 통해 데이터를 전송한다.   