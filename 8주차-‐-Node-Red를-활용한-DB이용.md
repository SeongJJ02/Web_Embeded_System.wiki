# 목차

* MariaDB 서버 설정
  * 관리자 접속
  * 데이터베이스 및 테이블 생성
  * 사용자 권한 관리

* Node-Red를 활용한 DHT-11 실습
  * MySQL 노드 설치
  * 데이터베이스 연결 구성
  * 실습


## MariaDB 서버 설정

```
sudo apt-get install mariadb-server
```

`위 코드를 입력하여 Marina DB 다운로드`


```
sudo service mysql start
sudo service mysql status
```


`위 코드를 입력하여 mysql 서비스를 시작`


![image](https://github.com/user-attachments/assets/1eba2dcc-0fcc-4d1f-aeb7-50430a49096b)


### 관리자 접속

> 아래 코드를 입력하여 mysql의 root에 접속, Enter password: 가 출력되면 엔터를 눌러 무시하고 접속가능
```
sudo mysql -u root -p
```

> 그 후 아래 코드를 입력하여 데이터 베이스를 호출

```
show databases;
```

![image](https://github.com/user-attachments/assets/2da05686-e14c-4752-be80-12e6fb521615)

### 데이터베이스 및 테이블 생성

``` Python
-- 데이터베이스 생성
CREATE DATABASE raspi_dht11 
CHARACTER SET utf8 
COLLATE utf8_general_ci;

-- 테이블 생성
USE raspi_dht11;
CREATE TABLE collect_data_red2 (
    id INT AUTO_INCREMENT PRIMARY KEY,
    temp FLOAT,
    humi FLOAT,
    ftemp FLOAT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 사용자 권한 관리

``` Python
-- 사용자 생성 및 권한 설정
CREATE USER 'sj'@'localhost' IDENTIFIED BY 'banted';
GRANT ALL PRIVILEGES ON raspi_dht11.* TO 'sj'@'localhost';
FLUSH PRIVILEGES;
```

> 아래는 초기값이므로 이해가 안된다면 설정할때 무엇을 지칭하는지 이 코드를 통해 확인하기

```
create user 'username' identified by 'password';
```

## Node-Red를 활용한 DHT-11 실습

### MySQL 노드 설치

![image](https://github.com/user-attachments/assets/dcee7654-6ed5-47bf-88f7-192d69e3609f)

### 데이터베이스 연결 구성

>  아이디와 비밀번호는 위에서 설정한 본인의 값을 넣자.

![image](https://github.com/user-attachments/assets/0359b3e9-3cd8-4781-8d71-12ae2a88b56f)

# Node-Red를 활용한 DHT-11 실습

![image](https://github.com/user-attachments/assets/6cd73c04-10a3-4343-b8a8-f13915c75227)

## 실습결과


> 대시보드 보는 방법

우측 상단에 화살표를 클릭해준다.

![image](https://github.com/user-attachments/assets/bfeb4499-3346-4e01-93c9-a94b73b61884)

Dashboard를 클릭해준다.

![image](https://github.com/user-attachments/assets/4f09b70d-232e-4cb1-b6b5-2b802ae6d6dd)

### 결과

포트포워딩이 잘 된걸 확인 할 수 있다

<img src="https://github.com/user-attachments/assets/3ed1d793-8982-42d2-8871-af5bcb4f2440" width="700" height="500" />
