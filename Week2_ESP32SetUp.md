목차
=
- 아두이노 IDE 설치
- CP210x 드라이버 설치
- ESP32 설정
- 내부 LED 점멸 실습(Blink 실습)   

<br>
<br>

아두이노 IDE 설치
=
아두이노 IDE는 다음 사이트에서 설치할 수 있다.   
https://www.arduino.cc/en/software   
![NWeek2_111206](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/199001e1-7537-4720-9753-7a126c7978cd)   
![NWeek2_111217](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/879100bf-15e8-4390-beea-db95ae7660e4)   
![NWeek2_111241](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/e1563624-3b34-4c56-9a7a-f5f9b93cad28)   
설치 과정에서는 계속해서 다음 버튼을 누른다.

<br>
<br>

CP210x 드라이버 설치
=
CP210x 드라이버는 다음 사이트에 접속한 후, DOWNLOADS 탭에 들어가면 설치할 수 있다.   
https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers  
![NWeek2_195232](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/aee739cf-6a5f-4e6d-a402-455248d49d72)   
해당 사이트에서 파일을 설치하면, 설치 파일의 압축을 풀어준다.

<br>
<br>

ESP32 설정
=
설치한 아두이노 IDE를 열고, 왼쪽 위에 위치한 File > Preferences… 창을 클릭한다.   
![NWeek2_195903](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/8c4b90e2-b842-4a17-b561-560f023c935b)   

<br>

그러면 설정 창이 생성되는데, 아래 쪽 Additional boards manager URLs 칸에 다음과 같은 링크를 작성한다.   
`https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json`   
![NWeek2_200015](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/d0c00ef2-72d3-4744-8e19-ee7898008d50)   

<br>

이후 왼쪽 옆에 보드매니저 아이콘을 선택하고, esp32를 검색해서 설치한다.   
<U>※ 설치에 오랜 시간이 걸림</U>   

<br>

설치가 완료되었다면, ESP32와 컴퓨터를 USB 케이블로 연결하고, 장치 관리자에 접속한다.   
(장치 관리자의 단축키는 윈도우 + X 클릭 후 M)   

<br>

해당 장치 관리자에서 다음과 같은 과정을 거친다.   
`기타 장치 > CP210x 포트 > (마우스 오른쪽 클릭)드라이버 업데이트 > 내 컴퓨터에서 드라이버 찾아보기`   

<br>

이후 컴퓨터에서 드라이버 찾아보기 창이 뜨는데,   
찾아보기를 통해 <U>CP210x 압축 파일을 해제한 위치를 가져와야 한다.</U>   

<br>

다시 아두이노 IDE를 열고,   
왼쪽 위에 위치한 ▼ > Select other board and port… 창을 클릭한다.   
![Week2_210841](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/14b4714c-fb4b-4fa8-990b-bfbdffd873a9)   

<br>

그러면 다음과 같은 창이 뜨는데, DOIT ESP32 DEVKIT V1 보드와 케이블의 포트 위치를 선택한다.   
![NWeek2_211028](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/2df54f71-a6f3-415b-b9f8-a66e8f3ba3da)   
<U>※ 포트의 위치는 장치 관리자 > 포트 > …CP210x…(포트 위치)</U>   

<br>
<br>

내부 LED 점멸 실습(Blink 실습)
=
아두이노 IDE에서 왼쪽 위에 위치한 File > Examples > 01.Basics > Blink 창을 클릭한다.   
![N스크린샷 2024-03-15 192118](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/85658beb-b219-4b41-b051-7c529b81d8ec)   

<br>

이후, 생성된 예제 창에서 왼쪽 위에 있는 화살표 아이콘을 클릭하면 Blink 예제가 실행된다.   
![N스크린샷 2024-03-15 212415](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/c8a057cf-cd21-4eb4-987b-2cf20f780c0a)   
![20240315_192028_1](https://github.com/YooJeongJick/smartDevicePractice_2024/assets/145202997/566235b2-6400-44f5-954c-06d07d4d3ce8)

