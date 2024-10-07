# 목차

* 전기 전자 이론
  * 전압과 전류
  * 옴의 법칙
  * 아날로그와 디지털신호
  * 직류(DC)와 교류(AC)
  * 직류(DC)와 교류(AC)의 차이 및 사용 이유

* GPIO

* 통신 프로토콜
  * SPI (Serial Peripheral Interface)
  * I2C (Inter-Integrated Circuit)
  * UART (Universal Asynchronous Receiver-Transmitter)
  * PCIe (Peripheral Component Interconnect Express)

* 라즈베리 파이 내의 Thonny(Python)앱 이용한 LED 실습

  * GPIO 사용 실습
  * LED Pull-up 저항 실습
  * LED Pull-down 저항 실습


***

# 전기 전자 이론

## 전압과 전류

![image](https://github.com/user-attachments/assets/abaf23ca-c81c-4af4-b41c-dfef7bf23541)

> **전압**: 전기를 공급하기 위해 사용되는 전기적 차이를 의미한 [단위: 볼트(V)]

> **전류**: 흐르는 전기의 양을 나타내고 전압에 의해 유도된다. [단위: 암페어(A)]

***

## 옴의 법칙

![KakaoTalk_20241002_225117866](https://github.com/user-attachments/assets/47b05423-6f4d-4a87-b3c8-9f5a50e7e4d1)

> 전압은 전류와 저항을 곱한 값이다. (전류가 증가하면 전압도 증가한다.)

> 전류는 저항과 반비례한다. (저항이 증가하면 전류가 감소한다.)

> 저항은 전압과 비례한다. (저항이 증가하면 전압도 증가한다.)

***

## 아날로그와 디지털신호

![KakaoTalk_20241002_225117866_02](https://github.com/user-attachments/assets/f1d7eb3c-7dc7-4d69-93e6-56512324f4b7)

> **아날로그 신호**: 연속적인 값으로 표현되는 신호이다. 시간에 따라 연속적으로 변화하며, **소리나 음악, 온도계** 등 실제 환경에서 얻은 데이터를 처리하는데 주로 사용된다.

![image](https://github.com/user-attachments/assets/32161e17-8f39-4470-8264-f2a8bd25e26f)


> **디지털 신호**: 이산적인 값으로 표현되는 신호이다. 시간에 따라 일정한 간격으로 값이 변화하며, **0과 1**로 구성된 비트(bit) 형태로 정보를 전달한다. 디지털 신호는 **컴퓨터, 휴대폰** 데이터를 처리하는데 사용된다.

![image](https://github.com/user-attachments/assets/104bb008-1172-4545-b3ca-10c3bdc3d29a)


***

## 직류(DC)와 교류(AC)

![image](https://github.com/user-attachments/assets/baae96c7-2b97-43ee-a46b-f986ad4bd343)

> **직류(Direct Current)**: 전압의 크기와 방향이 일정하게 유지되는 전류의 형태를 말한다. 우리가 일반적으로 사용하는 건전지 배터리가 해당하며. 라즈베리파이에서 사용하는 전류 또한 직류이다.

> **교류(Alternating Current)**: 시간에 따라 전압의 크기와 방향이 주기적으로 변하는 전류의 형태를 말한다. 가정에서 사용하는 전기가 교류이며 단상 220V 60Hz이다.



***

## 직류(DC)와 교류(AC)의 차이 및 사용 이유


### 직류(DC)와 교류(AC)의 차이는 전류가 흐르는 방식에 있다.

**직류(DC: Direct Current)**

* **흐름 방식**: 전류가 한 방향으로만 일정하게 흐른다.
* **전압 특성**: 일정한 전압을 유지한다다.
* **예시**: 배터리, 태양광 패널, 휴대폰 등.
* **사용 이유**: 직류는 일정한 전압과 전류가 필요할 때 사용된다. 예를 들어, 전자기기들은 안정된 전류 공급이 필요하기 때문에 주로 직류를 사용한다.

***

**교류(AC: Alternating Current)**

* **흐름 방식**: 전류가 일정한 주기로 방향을 바꿔가며 흐릅니다.
* **전압 특성**: 시간이 지남에 따라 전압이 주기적으로 변합니다.
* **예시**: 가정용 전기, 산업용 전기, 전력망.
* **사용 이유**: 교류는 장거리 전력 전송에 적합합니다. 교류는 전압을 쉽게 변환할 수 있어, 높은 전압으로 전송해 전력 손실을 줄이고, 사용 장소에서 낮은 전압으로 변환해 안전하게 사용할 수 있습니다.

> 결론적으로 **직류**는 `안정적이고 일정한 전압을 필요로 하는 장치에 적합`하고, **교류**는 `전력 전송 효율을 높이기 위해` 주로 사용된다.

***

# 통신 프로토콜

> Raspberry Pi는 다양한 통신 프로토콜을 지원하여 외부 장치와의 데이터 교환을 가능하게 한다.

## SPI (Serial Peripheral Interface)

**특징**: 마스터-슬레이브 방식의 동기식 통신

> **마스터-슬레이브**는 마스터로부터 한 번의 명령 송출에 의해 다수의 슬레이브를 독립적으로 제어하고 그들로부터의 요구정보를 독립적으로 액세스 할 수 있도록 하는 데이터 통신 제어 방법이다

**핀**: MOSI, MISO, SCK, CS

**속도**: MHz 단위의 빠른 데이터 전송

**활용**: 고해상도 디스플레이, SD 카드, DAC 등

## I2C (Inter-Integrated Circuit)

**특징**: 마스터-슬레이브 방식의 양방향 통신


**핀**: SDA (데이터), SCL (클럭)

**속도**: 기본 100kHz, 최대 3.4MHz

**활용**: 온도 센서, RTC, LCD 디스플레이 등

## UART (Universal Asynchronous Receiver-Transmitter)

**특징**: 비동기식 직렬 통신

**핀**: TX (전송), RX (수신)

**활용**: 시리얼 콘솔, GPS 모듈, 블루투스 모듈


## 요약 비교

| 특징          | **SPI**                | **I2C**                   | **UART**             |
|---------------|------------------------|---------------------------|----------------------|
| **통신 방식** | 동기식                  | 동기식                      | 비동기식              |
| **속도**      | 매우 빠름                | 상대적으로 느림               | 중간                 |
| **라인 수**   | 최소 4개                 | 2개                        | 2개                  |
| **멀티슬레이브**| 지원(SS 핀 추가 필요)     | 지원(주소 기반)              | 없음                 |
| **장점**      | 빠른 속도, 안정적         | 핀 절약, 다수 장치 연결 가능   | 간단한 연결, 양방향  |
| **단점**      | 많은 핀 소모              | 느린 속도                   | 긴 거리에서 노이즈 취약 |


## PCIe (Peripheral Component Interconnect Express)

> **PCIe (Peripheral Component Interconnect Express)** 은 컴퓨터의 메인보드와 그래픽카드, SSD, 네트워크 카드 같은 고속 장치들을 연결하는 고속 데이터 전송 인터페이스다.

| PCIe의 특징             | 설명                                                                 |
|------------------|----------------------------------------------------------------------|
| **고속 데이터 전송** | 최대 수십 기가바이트(Gbps)의 데이터 전송 속도를 제공                                |
| **확장성**        | 1~16개의 레인(lane) 사용 가능, 레인이 많을수록 전송 속도 향상                          |
| **직렬 통신 방식** | 직렬 데이터 전송을 통해 병렬 방식보다 빠르고 효율적인 데이터 처리                      |
| **양방향 전송**    | 데이터가 양방향으로 동시에 전송 가능 (Full-duplex 통신)                             |
| **전력 효율**     | 이전 인터페이스보다 전력 소모가 낮아 더 효율적                                           |
| **호환성**        | 최신 버전의 PCIe는 이전 버전과 하위 호환 가능                                             |
| **응용 분야**     | 고성능 그래픽카드, NVMe SSD, 네트워크 카드, 고속 주변기기 연결에 사용                   |


***

# GPIO

![image](https://github.com/user-attachments/assets/37e95c77-a152-417a-83ba-8fb0734dada8)


> GPIO는 Raspberry Pi의 핵심 기능으로, 다양한 전자 장치와의 상호작용을 가능하게 한다.

|GPIO의 특징               | 설명                                                                            |
|--------------------|--------------------------------------------------------------------------------------|
| **정의**           | 마이크로컨트롤러나 컴퓨터에서 다양한 장치와 상호작용할 수 있는 범용 입력/출력 핀       |
| **모드**           | 입력 모드(Input), 출력 모드(Output), 풀업/풀다운 설정 가능                             |
| **입력**           | 외부 신호를 받아들이는 역할 (버튼, 센서 등)                                            |
| **출력**           | 외부 장치에 신호를 보내는 역할 (LED, 모터 등)                                          |
| **전압 레벨**      | 보통 3.3V 또는 5V에서 동작, 저전압(Low)과 고전압(High) 상태를 가짐                      |
| **디지털 vs 아날로그**| 디지털 신호(0 또는 1)만 처리하지만, 일부 GPIO는 아날로그 값을 읽을 수 있는 기능 제공   |
| **풀업/풀다운 저항**| 핀이 떠 있는 상태를 방지하기 위해 내장된 저항으로 기본값 설정 가능 (풀업: High, 풀다운: Low) |
| **용도**           | 센서 읽기, LED 켜기/끄기, 버튼 입력 등 다양한 전자 장치 제어                             |
| **장점**           | 매우 유연하고, 다양한 전자 부품과 상호작용 가능                                        |
| **단점**           | 출력 전류가 제한적이므로 고전류 장치를 직접 구동하기 어렵고, 추가 회로가 필요할 수 있음   |

***

# 라즈베리 파이 내의 Thonny(Python)앱 이용한 LED 실습

## GPIO 사용 실습
  
`코드`

``` Python
from gpiozero import LED

led = LED(12)

while True:
    number_input = int(input("Enter 0 or 1: "))

    if number_input == 1:
        led.on()
        print('P1 on -> led1 on')
    if number_input == 0:
        led_off()
        print('P1 off -> led1 off')
```

## 실습사진

![image](https://github.com/user-attachments/assets/36cd0f65-0c2b-4296-bd70-68baa84a33aa)


## 실습영상



https://github.com/user-attachments/assets/66378c21-35dc-4e61-83a4-15f7e0d115d0




***

## LED Pull-up 저항 실습

`코드`

``` Python

from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21)
switch = Button(20)
pullup = LED(16)

while True:
    pullup.on()
    sleep(0.5)

    if switch.is_pressed:
        led.on()
        print("switch: on")
    else:
        led.off()
        print("switch: off")
```

## 실습사진

![image](https://github.com/user-attachments/assets/c946951e-a4b5-4298-91fb-4a7be7f0b4f6)


## 실습영상


https://github.com/user-attachments/assets/70362aa2-617d-4edd-ab2b-4fbc032ac47e




***

## LED Pull-down 저항 실습

`코드`

``` Python

from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21)
switch = Button(20)
pulldown = LED(16)

while True:
    pulldown.off()
    sleep(0.5)
    
    if switch.is_pressed:
        led.off()
        print("switch: off")
    else:
        led.on()
        print("switch: on")
```

## 실습사진

![image](https://github.com/user-attachments/assets/1a115baa-2f93-4804-90f9-08b9aa837a5c)


## 실습영상


https://github.com/user-attachments/assets/7fd9deb5-7e04-45d3-ba2a-8864557dec74




***
