# 목차

* 개요 및 배경지식
* Node-Red 를 이용한 실습

* 차선책 (샤오미 Mi Home)
 * 실습결과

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

![KakaoTalk_20241225_162416111_01](https://github.com/user-attachments/assets/96e146fa-2a26-4982-9220-690f09f1f952)


다음은 원격 액세스를 허용하는 로컬 허브를 사용하는 동일한 네트워크의 예다.

![KakaoTalk_20241225_162416111](https://github.com/user-attachments/assets/36350e09-f432-4d3d-9d56-d8d669656c01)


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

이 목록에 MQTT가 보이면 CONFIGURE를 클릭한다. 

MQTT 가 목록에 없으면  Configuration  -> General  -> RESTART 로 이동한다.

다시 연결되면 Integrations로 돌아간다 그럼 MQTT가 거기에 있을 것이다.
  
![image](https://github.com/user-attachments/assets/5d3ce975-da32-4f77-a47e-f78aa0a040f5)

SUBMIT을 눌러준다.

![image](https://github.com/user-attachments/assets/40568b83-316e-4186-8ebb-445a2be8a341)

FINISH를 눌러준다.

![image](https://github.com/user-attachments/assets/a4e107d9-88d3-4c4e-bf8c-08f400921fa4)

이제 Home Assistant 서버에 연결된 자체 MQTT 서버가 생긴다. 

모든 MQTT 클라이언트에서 Home Assistant IP 주소를 호스트로 사용하고 설정한 MQTT 사용자 이름과 비밀번호를 사용하여 피드와 상호 작용할 수 있다.

![image](https://github.com/user-attachments/assets/74616e44-5b65-4120-9058-32a6f3f32404)

이 기능은 MQTT 포트를 사용하여 인터넷 트래픽을 Home Assistant IP 주소로 가리키는 포트 포워딩을 사용하지 않는 한 로컬 네트워크 내에서만 작동한다.

***
## Configurator

이 Interactions 도구를 사용하여 설정할 수 있지만 MQTT를 사용하는 것과 같은 다른 장치는 Configuration.YAML 파일에서 설정해야 한다.

![image](https://github.com/user-attachments/assets/0036a2ea-3eae-44e7-9b41-6a968fb6e76e)

ADD-ON STORE에서 Configurator를 찾아 클릭한 뒤 설치링크를 클릭한다.

설치가 완료되면 start 클릭하고 

사이드바에 표시 옵션을 켜려면 클릭한다.

![image](https://github.com/user-attachments/assets/316adac0-7a65-49e4-922a-47ec34ee15f8)

이제 OPEN WEB UI 링크를 클릭하거나 왼쪽에 있는 구성기 메뉴 옵션을 통해 파일 시스템에 액세스할 수 있다.

## Configurator 사용

![image](https://github.com/user-attachments/assets/8fb58b28-c214-462d-9c76-f627ad1f5f1e)


Configurator 패널 에서  왼쪽 상단에 있는 폴더 아이콘을 클릭한다.

이렇게 하면 config/ 디렉토리 의 파일 목록이 표시된다 .

configuration.yaml 파일을 클릭해서 연다.



``` Json
# Configure a default setup of Home Assistant (frontend, api, etc)
default_config:

# Uncomment this if you are using SSL/TLS, running in Docker container, etc.
# http:
#   base_url: example.duckdns.org:8123

# Text to speech
tts:
  - platform: google_translate

sensor:
  # Weather prediction
  - platform: yr
  - platform: mqtt
    name: "Light Sensor"
    state_topic: "house/lux"
    unit_of_measurement: 'Lux'
    icon: mdi:brightness-6
  - platform: mqtt
    name: "Door Sensor"
    state_topic: "house/door"
    icon: mdi:door
  
fan:
  - platform: mqtt
    name: "Fan"
    state_topic: "house/fan"
    command_topic: "house/fan"
    speed_state_topic: "house/fan/speed"
    speed_command_topic: "house/fan/speed"
    qos: 0
    payload_on: "ON"
    payload_off: "OFF"
    payload_low_speed: "low"
    payload_medium_speed: "medium"
    payload_high_speed: "high"
    speeds:
      - low
      - medium
      - high
 
light:
  - platform: mqtt
    name: "Light 1"
    state_topic: "house/led/one"
    command_topic: "house/led/one"
    brightness_state_topic: "house/led/one/brightness"
    brightness_command_topic: "house/led/one/brightness"
    rgb_state_topic: "house/led/one/color"
    rgb_command_topic: "house/led/one/color"
    on_command_type: first
    state_value_template: "{{ value_json.state }}"
    brightness_value_template: "{{ value_json.brightness }}"
    rgb_value_template: "{{ value_json.rgb | join(',') }}"
    qos: 0
    payload_on: "ON"
    payload_off: "OFF"
    optimistic: false
 
lock:
  - platform: mqtt
    name: Frontdoor
    state_topic: "house/lock"
    command_topic: "house/lock"
    payload_lock: "LOCK"
    payload_unlock: "UNLOCK"
    optimistic: true
    qos: 1
    #retain: true
    value_template: '{{ value.x }}'

group: !include groups.yaml
automation: !include automations.yaml
script: !include scripts.yaml
```

> 참고: 만약 저장되지 않은 변경 사항 이라는 제목의 팝업이 나타나면 파일 닫기 옵션을 클릭한다 .

## Node-Red 사용

![image](https://github.com/user-attachments/assets/1021be3f-e5e7-4398-b8ca-91c452432d28)


Hass.io ADD-ON STORE 에서 아래로 스크롤하여 Node-Red를 찾아 클릭한다.

순서를 통해 설명하겠다.

1. 설치 링크를 클릭한 .

2. 설치가 완료되면 구성 섹션 으로 스크롤한다 .

3. 민감한 데이터를 암호화하는 데 사용되는 credential_secret 을 설정한다 . 이것은 단지 비밀번호일 뿐이며, 보조 위치에 저장해야 한다.

![image](https://github.com/user-attachments/assets/4186752c-89fe-48fb-9e9e-830330c6e1d1)


4. 다음으로 ssl 과 require_ssl을 false 로  설정한다 .

> 참고: SSL을 추가할 수 있다. 자세한 내용은 설명서를 참조 [하세요](https://github.com/hassio-addons/addon-node-red/blob/v4.0.7/README.md) .

5. 저장 링크를 클릭한다.

6. 이제 위로 스크롤하여 시작 링크를 클릭한다.

![image](https://github.com/user-attachments/assets/f3df89c0-f282-4644-bd0c-16bd34f3842b)


7. 시작하는 데 몇 분 정도 걸릴 수 있지만 페이지 하단의 로그를 확인하면 Node-RED가 언제 실행되고 있는지 확인할 수 있다.

8. 원하는 경우 사이드바에 표시를 켠다.

완료되면 이제 OPEN WEB UI 링크나 Node-RED 메뉴 링크를 클릭하여 Node-RED를 열 수 있다.

## Node-RED MQTT 클라이언트 설정 (오류발생)

![image](https://github.com/user-attachments/assets/e91ea841-a0a6-4c31-b725-9971bbdd9e17)

이 과정에서 디버깅이 안되는 상황이 벌어져 라즈베리 파이 보드 교체와 SD카드 재설치까지 진행하였지만 실패하였다.

후에 이유를 알아보니 이전에는 라즈베리 파이와 기기만으로 연결이 가능했지만 지금은 전용 어댑터가 있어야 한다는 걸 알았다.

![image](https://github.com/user-attachments/assets/8138844d-819d-43d5-8a30-c8d327f62f80)

필요한 부품의 사진이다.

# 차선책 (샤오미 Mi Home)

차선책으로 다른 방식들을 찾아보니 샤오미 Mi Home이라는 어플을 사용한 방식을 찾게되었다.

순서대로 설정법을 적어나가겠다.

## 라즈베리파이에 Docker 설치

아래 명령어를 통해 Docker 설치 스크립트를 받는다.

```
wget get.docker.com -O get-docker.sh
sudo bash get-docker.sh
```

도커가 잘 실행되고 있는지 확인해본다.

```
pi@raspberrypi:/docker/mi-connector $ ps -aux | grep docker
root      1565 31.4  8.7 1007824 83356 ?       Ssl  02:58   4:25 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
pi        3854  0.0  0.0   7348   424 pts/0    S+   03:12   0:00 grep --color=auto docker
pi@raspberrypi:/docker/mi-connector $ 
```
## Mi-Connector 설치

Mi-Connector 도커 이미지를 다운로드 받아 실행한다.

```
sudo mkdir /docker
sudo mkdir /docker/mi-connector
sudo chown -R pi:pi /docker
sudo docker pull fison67/mi-connector:latest
sudo docker run -d --restart=always -v /docker/mi-connector:/config --name=mi-connector --net=host -e TZ=Asia/Seoul fison67/mi-connector:latest
```

그리고 데이터베이스도 설치한다.

```
sudo docker pull jsurf/rpi-mariadb
sudo docker run -d --restart=always --name mariadb -e MYSQL_ROOT_PASSWORD=password -e TZ=Asia/Seoul -p 33006:3306 -d jsurf/rpi-mariadb
```

이제 도커가 잘 실행되고 있는지 확인해본다.

```
pi@raspberrypi:/docker/mi-connector $ sudo docker ps -a
CONTAINER ID   IMAGE                             COMMAND                  CREATED         STATUS             PORTS                     NAMES
577bcbabe8c7   fison67/mi-connector:latest       "/bin/sh -c 'npm sta…"   4 minutes ago   Up 4 minutes                                 mi-connector
9f0de0bd959c   jsurf/rpi-mariadb  
```
## Mi-Connector 설정

설치가 완료되었으면 [http://라즈베리파이주소:30000](http://xn--oi2bn5b1zdb4g8pihnc51a407c:30000/) 으로 접속해본다.

먼저 'Settings > Settings'로 가서 'DB Settings' 항목에서 Resigter 버튼을 누른후 'Settings > Logs'에서 "DB is connected" 로그가 정상적으로 찍히는지 확인해야 한다.

그리고 'Home > Dashboard' 에서 Xiaomi Devices에 기기가 등록이 된다면 성공

등록이 안된다면 'Manage Device > Search Device'를 통해 기기가 검색이 되는지 확인한다. 

기기가 검색이 된다면 토큰만 추출한다면 수동으로 등록을 할 수 있다.

## 토큰 추출 방법

스마트폰에 아래 버전의 미홈을 설치하고 '/Smarthome/logs/plug_DeviceManager' 폴더로 이동.
해당 폴더에 txt 파일이 있으며 파일을 잘 살펴보면 token을 확인할 수 있다.

## 샤오미 기기 수동 등록

토큰 추출이 완료되었으면 다시 [http://라즈베리파이주소:30000](http://xn--oi2bn5b1zdb4g8pihnc51a407c:30000/) 로 접속한다.

'Manage Device > Device Search'에서 나오는 IP를 기억한다.

그리고 'Manage Device > Device List'에서 Add 버튼을 눌러 기기별 IP 및 토큰을 입력하면 됩니다. 이후 'Manage Device > Add Device[ST]'를 누르면 Smartthings에 기기가 등록이 됩니다.

***

# 실습결과 

<img src="https://github.com/user-attachments/assets/138e33cc-7ccf-493b-beab-7de5a777ba4d" width="450" height="900" />

<img src="https://github.com/user-attachments/assets/673e0d36-5a61-4e65-a267-350d5a7a68e3" width="450" height="900" />

<img src="https://github.com/user-attachments/assets/d8d2ce69-1402-483e-95a0-5ffbb828dedc" width="450" height="900" />

## 결과화면

<img src="https://github.com/user-attachments/assets/0f7336ab-6c3c-4fdb-8ba6-bff467710c84" width="450" height="900" />

<img src="https://github.com/user-attachments/assets/0457b2fa-e9d1-4af3-a88f-2dfe5bf73a61" width="450" height="400" />

이후 밖에 나가 휴대폰으로 앱에서 온습도값을 확인해봤을때 정상적으로 앱과 온습도계가 연동되어 값이 나타나는걸 확인할 수 있다.




