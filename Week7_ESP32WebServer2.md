목차
=
- 정의
  - 1
  - 2

- 예제
  - LED
  - 온습도

<br>
<br>

예제
=
앞선 5주 차 강의에서 ESP32를 통해    
웹 페이지를 제공받을 수 있음을 배웠는데,   
해당 강의에서는 이와 같은 내용과 ESP32의 모듈을 활용해   
웹페이지와 모듈을 연결시키는 예제를 진행할 것이다.   

<br>

LED
-
LED 예제는 ESP32의 내장 LED를 제어하는   
웹페이지를 구현하는 활동이다.   

<br>

실행에 앞서, ESPAsyncWebSrv 라이브러리를 설치한다.   
![N스크린샷 2024-04-18 111331](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/e2d82f4a-5ee7-40ae-931d-7cdae82b0aa0)   

<br>
    
예제를 실행시키기 위한 코드는 다음과 같다.   
```
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

// Replace with your network credentials
const char* ssid = "WEBSERVER";
const char* password = "20240403";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {
}
```

<br>

지난 예제와 마찬가지로, 인터넷 설정이 필수적인데   
해당 예제의 인터넷 설정은 이전과 동일하다.    
[Week5_ESP32WebServer1](https://github.com/YooJeongJick/smartDevicePractice_2024/wiki/Week5_ESP32WebServer1) (예제 > 기본)      
```
const char* ssid = "WEBSERVER";
const char* password = "20240403";
```

<br>

이에 대한 실행 결과는 아래와 같다.    
![N스크린샷 2024-04-17 151319](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/9ac98841-a961-4b6f-849e-504706cdd9de)         

<br>

앞서 제공받은 IP를 브라우저 주소 입력창에 작성하면 된다.      
해당 예제에서는 크롬을 사용하였다.      
![NKakaoTalk_20240418_142515655](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/7caaa02c-ea79-4bae-a3da-84d310cf5dc4)   
![NKakaoTalk_20240418_142515655_01](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/1747df6e-cbc9-4318-ba5f-18d0b0b140ac)   
결과를 통해 알 수 있듯,  내장 LED의 상태에 따라 URL의 내용이 달라진다.

<br>

만약, 해당 예제 실행 시 오류가 발생한다면   
ESP32 버전을 다음과 같이 변경하여 해결할 수 있다.    
![N스크린샷 2024-04-18 111350](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/6b86e9a9-4793-47ec-b487-183c74bbe3d6)      

<br>
<br>

온습도
-
온습도 예제는 DH11 모듈의 데이터를  
웹페이지로 구현하는 활동이다.   
> DH11 모듈은 온도와 습도를 측정하기 위해 사용되는 디지털 센서이다.   

<br>

![NKakaoTalk_20240418_150343592](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/fac0ca51-7cdf-445f-932c-9ec71e2d00ef)
![N스크린샷 2024-04-18 111701](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/db43bada-5fc9-4352-8997-81ecb7b2c0cc)   
온습도 예제를 위한 준비물 및 회로 연결은 이러하고,   
실행에 앞서, ESPAsyncWebSrv 라이브러리를 설치한다.   