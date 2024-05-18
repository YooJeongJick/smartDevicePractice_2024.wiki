목차
=
- Firebase
  - 정의
  - 설정

- 예제
  - LED
  - CDS
  - CLI

<br>
<br>

Firebase
=
정의
-
Firebase란 <u>모바일 및 웹 애플리케이션 개발을 지원하는   
일종의 서비스이며,</u> 구글이 이를 제공하고 있다.   

<br>

Firebase의 장점은 백엔드 부문을 구현한다는 것인데   
대표적인 기능으로는 **실시간 데이터베이스 제공**이 있다.   
또한 Firebase DB는 단순히 값을 저장할 뿐만 아니라   
**데이터 분석, 공유**와 같은 다양한 데이터 확장 기능을 제공한다.   

<br>

해당 예제에선 Firebase DB에 ESP32의 센서 값을 저장하여 활용해 볼 것이다.   

<br>
<br>

설정
-
예제 실행에 앞서, Firebase 프로젝트 생성이 필요한데,   
이를 위해 Firebase 공식 홈페이지에 접속해야 한다. (https://firebase.google.com/?hl=ko)    
프로젝트 추가 방법은 다음과 같다.   
![NKakaoTalk_20240518_171253027](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/5ac70704-b622-49ad-8ff1-fb4e4d7f28ea)   
![NKakaoTalk_20240518_171253027_01](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/97e718a3-97ce-4c58-80b0-d1332ebc82be)   
![NKakaoTalk_20240518_171253027_02](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/5ac37a87-758b-4a6f-b0d4-576515f553f8)   

<br>

프로젝트의 데이터베이스에도 추가적인 설정이 필요하다.   
이는 빌드 > Realtime Database 창 내에서 가능하며,   
구체적인 설정 방법은 다음과 같다.     
![NKakaoTalk_20240518_171253027_03](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/c72af931-2830-431c-bd05-b76732cc67de)   
![NKakaoTalk_20240518_171253027_04](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/201c3ab6-14c9-40cd-a4bb-a2b2d503c21c)   
![NKakaoTalk_20240518_171253027_05](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/4453c29f-e71b-4a8b-8afd-92296b4f1aee)   
![NKakaoTalk_20240518_171253027_06](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/2d894543-822c-4683-adc3-54263f0c9609)   

<br>

또한, 사용자 부분에서도 추가적인 설정이 필요하다.   
이는 빌드 → Authentication 창 내에서 가능하며,   
구체적인 설정 방법은 다음과 같다.     
![NKakaoTalk_20240518_171253027_07](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/477fdc44-dd12-4081-b926-b7ad33bbbf4f)   
![NKakaoTalk_20240518_171253027_08](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/b52192b9-10ea-4a3a-9dd5-97f3c91b35ed)   
![NKakaoTalk_20240518_171253027_09](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/321131b3-fe80-4d09-ae32-24c1adbe547d)   

