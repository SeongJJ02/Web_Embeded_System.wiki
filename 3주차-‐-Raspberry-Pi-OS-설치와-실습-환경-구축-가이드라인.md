# 목차

* Raspberry Pi OS 설치 및 실습 환경 구축 가이드

  * 모바일 핫스팟 설정

  * Putty 설정

  * VNC 설정



# Raspberry Pi OS 설치 및 실습 환경 구축 가이드

***

## 모바일 핫스팟 설정

첫째로 모바일 핫스팟을 설정해주어야 한다.

> 경로는 윈도우 하단바 검색 -> "모바일 핫스팟" 입력 -> "모바일 핫스팟" 켬 설정

![image](https://github.com/user-attachments/assets/4d807714-0718-4efb-861e-4ddd0d9ba354)


> 그 이후엔 하단에 있는 편집 버튼 클릭 -> 네트워크 이름을 키트 이름과 같게 바꾸기 -> 네트워크 암호 123456789로 설정 -> 네트워크 대역을 2.4로 맞추기

이 과정을 진행하면 다음 사진과 같이 잘 연결된걸 확인할 수 있다.

![image](https://github.com/user-attachments/assets/64770f47-d1a0-4ee9-938a-2c87e9f8e761)

이것으로 모바일 핫스팟 설정은 끝이다.

***

## Putty 설정

Putty를 다운로드 받아 실행한다.

![image](https://github.com/user-attachments/assets/bd76dbd6-b599-49cb-a1d5-aa672433c808)

> Putty를 실행한 모습이다.

 HostName에 모바일 핫스팟에 연결된 라즈베리파이의 IP 주소를 입력한다.

> 이후 open을 클릭해 실행해준다.

![image](https://github.com/user-attachments/assets/1ef9fce2-1367-416b-9f27-dbf91ca94f13)


> ID에 pi, PW에 raspberry를 입력한다.

![image](https://github.com/user-attachments/assets/0db96877-57e1-4d43-b2eb-b8b8511b62d1)

> 입력 후 이런 모습이 나타나게 된다. 이후 cmd 창에 sudo raspi-config를 입력한다.


![image](https://github.com/user-attachments/assets/bcf0dc99-00ec-48af-8a38-17c656a7e81b)

> 6번의 Advanced Option을 선택한다.

> A6의 Wayland를 선택한 후 X11을 선택해서 X11 설정을 한다.

## VNC 설정

![image](https://github.com/user-attachments/assets/618b463e-63eb-46fc-abbc-206e965e0e5e)

다시 처음으로 돌아와 다음 설명을 순차적으로 따라해보자.

> 3번의 Interface Options를 선택한다.

> VNC를 선택하고 Yes 버튼을 누른다.

> 돌아와서 2번 Display Options를 선택한다.

> VNC Resolution을 선택하여 원하는 화면비를 설정한다.

> Finish 버튼을 눌러서 설정을 완료하고 리부팅 후 Putty를 끈다.

> RealVNC Viewer를 다운로드 후 킨다.

![image](https://github.com/user-attachments/assets/7a7fe64d-95af-48be-a8c8-af9ac5acd73c)

첫 화면은 이러하다.


![image](https://github.com/user-attachments/assets/2d3bf0f3-29a9-484d-b82e-4a30fb57d0f7)

> 다음으로 File의 New Connection을 눌러 VNC Server에 모바일 핫스팟에 연결된 라즈베리파이의 IP 주소를 입력해준다.

> Name창에는 원하는 이름을 입력하고, OK 버튼을 누른다.

![image](https://github.com/user-attachments/assets/b0131e93-280f-4d30-bc48-747c3137c543)

설정은 이것으로 끝이다.

> 마지막으로 본인이 지은 이름의 아이콘을 클릭한다.

![image](https://github.com/user-attachments/assets/dc2b0967-3ecd-464d-b402-359fb53471f1)


> ID와 PW를 입력하고 OK를 눌러 로그인해주자.

![image](https://github.com/user-attachments/assets/c7fb1c96-20a8-4dac-bcab-1911778608b1)

> 접속이 된 모습이다

다음에 접속할 때는 별도의 Putty 설정 없이 RealVNC Viewer앱을 실행시켜 라즈베리파이에 접속이 가능하다.