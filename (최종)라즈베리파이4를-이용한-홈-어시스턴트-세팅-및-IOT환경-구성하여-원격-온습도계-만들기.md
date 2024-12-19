# 목차

* 개요 및 배경지식
* 


# 개요 및 배경지식

## Home Assistant

![image](https://github.com/user-attachments/assets/0fa1d335-88f5-4ffe-8258-06d80c36f7f6)


Home Assistant는 로컬화된 스마트 홈 허브를 위한 오픈 소스 운영 체제이다. 

기본적으로 IFTTT나 삼성 Smart Things처럼 작동하지만, 데이터를 인터넷으로 보낼 필요가 없다. 

즉, 데이터를 완벽하게 제어하고, 스마트 기기에서 인터넷 트래픽 양을 제한하고, 보안을 강화할 수 있다. 

Home Assistant를 사용하면 이러한 모든 것과 함께 다른 스마트 홈 시스템을 압도하는 복잡한 스크립트와 자동화를 만들 수도 있다.

![image](https://github.com/user-attachments/assets/39f3a2ca-480a-4241-bd76-430a1cba6421)

1400개 이상의 기기를 지원한다는 것은 거의 모든 유형의 스마트 홈 기기가 Hue, Lifx, Google Home, Alexa, Ecobee, Z-Wave, WeMo, IKEA Trådfri와 같은 소비자 제품에서 작동할 가능성이 높으며, **Python**이나 **MQTT**와 같은 것을 사용하는 수많은 DIY 기기에서도 작동할 수 있다는 것을 의미한다.

ESP8266 또는 ESP32를 사용하는 대부분의 IOT 프로젝트는 Adafruit.io에 연결하는 것만큼 쉽게 이 시스템에 연결할 수 있다.

### 본인은 **Hass.io**를 사용하여 Raspberry Pi에 Home Assistant 서버를 설정하는 방법을 안내 할 것이다.

***

## Home Assistant를 선택한 이유

스마트 홈 허브를 사용한 이유에는 여러 가지가 있지만, 가장 큰 이유는 보안, 데이터 저장, 네트워크 트래픽과 관련이 있다.

다음은 원격 액세스를 허용하는 로컬 허브를 사용하는 동일한 네트워크의 예다.

다음은 허브가 없는 일반적인 스마트 홈의 네트워크 맵이다.

![image](https://github.com/user-attachments/assets/dfe62ea2-0ea7-4c66-ba3f-28c57a4865e9)

다음은 원격 액세스를 허용하는 로컬 허브를 사용하는 동일한 네트워크의 예다.

![image](https://github.com/user-attachments/assets/2cbfe8ae-17f7-4feb-a6bc-97c919271b28)

스마트 홈 허브는 인터넷 데이터 사용량을 줄일 뿐만 아니라 기기를 제어하기 위해 여러 앱을 설치할 필요도 없애준다. 

API가 다른 API와 통신하도록 하는 API와 차원이 다른 호환성을 보여준다.

***

## Raspberry Pi와 Home Assistant 연동

Home Assistant 페이지에서 Hass.io의 최신 디스크 이미지를 다운로드하여 설치해준다. 

이 프로젝트에서는 Raspberry Pi 4를 사용할 것이므로 만약 다른 Pi 버전을 사용하려면 다운로드 페이지에서 선택하면 된다.

https://www.home-assistant.io/installation

***

![image](https://github.com/user-attachments/assets/a6bc5c5d-45d8-47c3-be47-03563d39e821)


연결되면 사용자 계정을 만들라는 메시지가 표시된다.

이는 Smart Home Hub의 관리 계정으로 사용되므로 로그인에 사용하는 정보를 기억해 두어야 한다.

비밀번호 복구 시스템은 없으니 잊을 것 같으면 기록하는걸 추천한다.

![image](https://github.com/user-attachments/assets/8446bbb8-3cd9-416f-b0d7-1c2008050033)


회원가입을 하고 모든 옵션을 본인에게 맞게 설정 한 뒤 들어가면 Home Assistant를 사용하여 기기들을 제어할 수 있다.

왼쪽에는 맵 보기, 로그북, 기록, Hass.io, 구성, 일부 개발자 도구를 볼 수 있는 메뉴가 표시된다.

## MQTT 설정

### Mosquitto Broker 설치

![image](https://github.com/user-attachments/assets/a92b3766-4f5c-4382-9135-4065bb9caf3e)

메뉴 에서 Hass.io를 클릭한다.

![image](https://github.com/user-attachments/assets/05dedb11-ad55-43b7-a361-0f724eb21274)

ADD-ON STORE 로 이동

![image](https://github.com/user-attachments/assets/ed9b6141-999c-42ad-8d3e-735a7eb4a5ce)

ADD-ON STORE 에서  Mosquitto 브로커를 클릭하여 설치한다.

![image](https://github.com/user-attachments/assets/df2f498b-fea4-4616-8011-7662823341c4)

다음 텍스트를 구성 텍스트 상자에 추가합니다.

``` Json
        {
  "logins": [
    {
      "username": "yourMQTT",
      "password": "yourMQTTpass"
    }
  ],
  "anonymous": false,
  "customize": {
    "active": false,
    "folder": "mosquitto"
  },
  "certfile": "fullchain.pem",
  "keyfile": "privkey.pem",
  "quiet_logs": true
}
  
```

MQTT 브로커에 연결하는데 사용하고 싶은 이름으로 사용자 이름과 비밀번호를 변경한다 .

새로운 설정을 저장하고 START를 눌러 새 MQTT 브로커를 시작한다.

![image](https://github.com/user-attachments/assets/b1357196-019c-41d9-a7ab-87771720d612)

Configuration를 클릭하고 Integrations 선택한다.

설정을 기다리는 장치 목록이 표시됩니다.

이 목록에 MQTT가 보이면 CONFIGURE를 클릭합니다 . MQTT 가 목록에 없으면  Configuration  -> General  -> RESTART 로 이동합니다 . 다시 연결되면 Integrations로 돌아가면 MQTT가 거기에 있을 것입니다.
  