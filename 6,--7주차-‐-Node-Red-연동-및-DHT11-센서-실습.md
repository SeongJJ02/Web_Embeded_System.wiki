# 목차

* 설치과정
  * python3, pip 설치
  * DHT 실습 파이썬 코드 라이브러리 설치


* Node Red 연동과 DHT11 센서 실습과정


# 설치과정

## python3, pip 설치

```
sudo apt-get update
sudo apt-get upgrade
```

해당 리눅스 코드를 입력하여 라즈베리파이 운영체제를 설치 및 업그레이드 해준다.


![image](https://github.com/user-attachments/assets/ee9b0039-6be7-44f6-9acf-d19272bdd689)

```
python -v
```

해당 코드를 타이핑하면 라즈베리 파이 내의 파이썬 버전을 확인 할 수 있다.

만약 설치되어 있지 않다면 아래 코드를 타이핑해 설치 할 수 있다.

```
sudo apt-get install python3.8 python3-pip
sudo apt install build-essential python-dev python-openssl 
```

***

## DHT 실습 파이썬 코드 라이브러리 설치


```
git clone https://github.com/adafruit/Adafruit_Python_DHT.git
```

해당 코드를 입력하여 라이브러리를 설치해준다.

![image](https://github.com/user-attachments/assets/693716f1-0dd2-4a4e-9a98-38bef8e36a16)

### 파이썬 패키지 설치

위에서 설치한 라이브러리 폴더로 이동 코드

```
cd Adafruit_Python_DHT
```

파이썬 설치

```
sudo python setup.py install
```

```

sudo python setup.py install --force-pi
```

![image](https://github.com/user-attachments/assets/160f30b4-28c2-432e-9156-59b9813f9f0f)


***

해당 코드를 프롬프트 창에 입력하면 Adafruit DHT라이브러리가 설치 완료된다.

> 필자는 강제설치만 가능하다고 하여 뒤에 --force-pi 를 붙여 설치에 성공하였다.

다음은 아래 코드를 프롬프트 창에 입력해 libgpiod를 설치해준다.

```
sudo apt-get install -y libgpiod-dev
```

![image](https://github.com/user-attachments/assets/b7b6a92d-75ec-4cd5-9743-80351dfb3e37)

가상 환경 생성 및 활성화
```
python3 -m venv ~/dht11_env
```
```
source ~/dht11_env/bin/activate
```
라이브러리 설치
```
pip3 install adafruit-circuitpython-dht
```
![image](https://github.com/user-attachments/assets/b7b6a92d-75ec-4cd5-9743-80351dfb3e37)

![image](https://github.com/user-attachments/assets/b08f2860-41df-42a4-95e7-e9574713057f)


## 하드웨어 연결법

암암 케이블을 이용하여 아래 설명과 사진대로 연결해준다.

센서 VCC: 1번 핀 (3.3V)

센서 GND: 6번 핀 (Ground)

센서 DAT: 7번 핀 (GPIO 4)

![KakaoTalk_20241030_232512352](https://github.com/user-attachments/assets/928bd321-3216-40f4-a544-e2886a844bb9)

### 소프트웨어 구현

```
import time
import board
import adafruit_dht
dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))
time.sleep(2.0)
```

![image](https://github.com/user-attachments/assets/f4863627-9d51-4254-88b6-1ee20aefb733)

결과값이 다음과 같이 나타나게 된다.

![image](https://github.com/user-attachments/assets/0c3780fb-47df-4840-99a4-d2668a4811ad)


***

Node-RED 설치 및 설정
최신 Node.js와 Node-RED 설치


```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```

![image](https://github.com/user-attachments/assets/ef81d6b7-25f7-4be1-ac38-1ec13b8443e3)

다음과 같이 설치를 마치고

Node Red를 실행해준다.

![image](https://github.com/user-attachments/assets/e5505b07-5993-4fd9-a06a-7f7abb39de9a)


GPIO 제어 노드를 설치 해준다.

> pi-gpio 라이브러리 설치

```
cd ~/.node-red
```
```
npm install node-red-node-pi-gpio
```

![image](https://github.com/user-attachments/assets/3278705b-aafc-4862-aabc-65ee9156966a)


Node-RED 팔레트에서 iiot2k/node-red-gpiox 설치


![image](https://github.com/user-attachments/assets/b5b02bd7-4148-4f5b-b5a0-f1cef78ca1e6)


***

플로우 구성 및 테스트

> **(중요)** 하기 전에 반드시 dht11 팔레트를 다운로드 해야한다.

![image](https://github.com/user-attachments/assets/d44f6199-a57e-4cf4-a317-424122f8065d)


### 이번 내용에 사용될 회로도

![image](https://github.com/user-attachments/assets/3098b8b2-dcc7-4141-867d-a39cb151c7ac)

> 실물 완성작

![KakaoTalk_20241031_024656327](https://github.com/user-attachments/assets/c4abfa90-898f-4b20-bf19-2b47b8266260)


### Injection 노드 설정 (Boolean 타입, 0/1 신호)

> node-red에 1 눌렀을때

![image](https://github.com/user-attachments/assets/375db6ae-5d70-443e-93c1-1995c73d3f29)

> node-red에 0 눌렀을때

![image](https://github.com/user-attachments/assets/939fb809-c96b-46fb-8ad4-beeaf6470ccf)
