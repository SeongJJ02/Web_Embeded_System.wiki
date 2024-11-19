# 목차

* 카메라 실습
  * Node-RED에서 USB 카메라 사용을 위한 패키지 및 fswebcam 설치
  * 노드 설치 후 설정
  * node-red flow
  * 결과 화면
# 카메라 실습

## Node-RED에서 USB 카메라 사용을 위한 패키지 및 fswebcam 설치

먼저 USB 카메라 연동 npm 패키지 설치한다.

```
npm install node-red-contrib-usbcamera
```

다음은 fswebcam 을 설치한다.

> fswebcam란 Node-RED와 USB 카메라를 연동해 이미지를 캡처하기 위한 도구이다.

```
sudo apt install fswebcam
```

Node-RED를 실행한 후 아래의 팔레트들을 ‘install’ 한다.

위에서 ‘usbcamera’ 패키지를 설치한 방법처럼 설치할 수 도 있다.

다음 나오는 사진을 따라 노드를 설치하고 설정해주자.

***

* node-red-contrib-usbcamera 

![image](https://github.com/user-attachments/assets/e138fbf1-233d-4092-acab-6a3fd9bdcae2)

![image](https://github.com/user-attachments/assets/5dfa80ba-afa8-41fb-8bc4-3f07e0071f44)

> ‘File Mode’를 ‘Buffer’ 로 설정

![image](https://github.com/user-attachments/assets/5f202758-5172-42f5-b832-51d7ebed2fb9)


***

* node-red-contrib-image-output

![image](https://github.com/user-attachments/assets/d266ddb7-af66-4de1-acc9-17d94a27ec08)

![image](https://github.com/user-attachments/assets/694cac51-fd9e-4203-92d3-a68e65c6bc78)

***

* node-red-node-base64

![image](https://github.com/user-attachments/assets/ff16a93d-903d-4059-9622-d4066c1f3dcc)

![image](https://github.com/user-attachments/assets/0a101b72-c3be-45b6-b92a-159ca6e9b353)
 
> usbcamera에서 buffer로 입력받은 값을 base64로 변환하게 설정한다.

![image](https://github.com/user-attachments/assets/853702e6-8f55-4f4a-b349-8e44ce0e3b18)


***

* 템플릿 노드를 사용해 HTML 코드 생성

![image](https://github.com/user-attachments/assets/0d9bd2fb-3338-4ebe-a77a-8291debaaf8f)

Base64로 변환된 이미지를 HTML 이미지 태그로 표시하기 위해 템플릿 노드를 사용해 HTML 코드를 생성해준다.

![image](https://github.com/user-attachments/assets/d45977ad-f8b2-4d9e-93e9-5dbf63cad1aa)


```
<img src="data:image/jpeg;base64,{{payload}}" alt="Image" style="max-width: 100%;">
```

{{payload}}를 사용하여 Base64로 인코딩된 이미지를 HTML 이미지 태그의 src 속성에 삽입한다.

템플릿 노드를 사용하여 위에서 생성한 HTML 코드가 웹페이지에 렌더링 되도록 한다.

![image](https://github.com/user-attachments/assets/370bfc81-33d1-4660-a792-34b90a8b2486)

![image](https://github.com/user-attachments/assets/971ff810-1d88-4669-92e7-cd5cb067cef7)


## node-red flow

![image](https://github.com/user-attachments/assets/af62edce-8de4-4cd7-872d-a7ec4de69549)

## 노드 설명

![image](https://github.com/user-attachments/assets/ed0bfa13-0a56-422c-9be9-1b2c4054738e)

## 결과 화면

내 라즈베리 파이 기기 문제인지 저번부터 UI 접속이 안된다. (무한로딩) 해결되는대로 수정할 예정이다

![image](https://github.com/user-attachments/assets/8d4c4e7a-9797-444e-8805-92db661192af)







