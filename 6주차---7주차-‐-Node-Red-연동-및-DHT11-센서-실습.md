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

![image](https://github.com/user-attachments/assets/160f30b4-28c2-432e-9156-59b9813f9f0f)


***


# Node Red 연동과 DHT11 센서 실습과정


