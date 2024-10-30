# Test 할 구조

![image](https://github.com/user-attachments/assets/53e12d3d-a7a0-497f-8a40-902005b886f6)

위의 구조에 따라 오늘 테스트 구축해 볼 부분은 `Docker Cloud` 안에 Docker in Docker(Dind)가 독립적으로 돌아가고, 해당 Container에 API요청이 잘 보내지고 응답을 받는지를 Test해볼 것이다.

## 시도 1

- 그냥 `docker` 이미지를 활용해 container를 실행하였다.

명령: `docker run --privileged docker` 

위의 명령을 통해 Host Docker내부에 Docker container를 1개 실행시켰다. 이제 해당 container에 API요청을 보내면 된다.

API요청을 보내기 위해서는 `2376` 포트 번호로 요청을 전달하면 된다. 하지만, 해당 container는 host docker와 port mapping이 되지 않았기 때문에 host docker내부에서 해당 컨테이너에 접근할 수 있는 방법이 없다.

따라서, 포트 포워딩을 해줄 필요가 있다.

## 시도 2

- 포트 매핑을 이용해 내부 docker container에 접근할 수 있도록 설정하며 실행한다.

명령: `docker run --privileged -p 2376:2376 docker` 

이렇게 실행하게 되면, Host Docker는 OS에 `2376` 포트 번호를 열고, 해당 포트번호로 들어온 요청에 대해서는 내부 docker container의 `2376`포트 번호로 전달된다.

내부 docker container의 2376포트에는 REST API의 요청을 자동으로 listen하고 있기 때문에 요청이 자동으로 받아들여질 수 있다.

### 결과

- `실패`
- 2376 포트 번호는 Docker에서 기본적으로 HTTPS를 통해서만 접속할 수 있도록 제한한 포트 번호였다. 따라서, HTTPS로 접속을 하던지 아니면 HTTP로 접근이 가능하도록 설정하던지 해야한다.
- Postman의 요청 결과 응답은 `Client sent an HTTP request to an HTTPS server` 이런 메시지가 전달된다.

## 시도 3

- `요청을 HTTPS로 승격` OR `HTTP로 요청 보낼 수 있도록 설정`

해당 문제를 찾아보니, HTTPS의 경우 PostMan으로 `http://` 형식으로 요청을 보내면, socker hang up에러가 뜬다. 요청이 잘못된 것이며, 해당 문제는 인증서가 없기 때문으로 예상되었다.

따라서, HTTP로 Docker API에 요청을 보낼 수 있도록 설정하는 방법을 택하였다.

- Docker Desktop을 활용했기 때문에 **설정의 General에 들어가 exposed 0.0.0.0 2375를 체크**해주어야 한다.

명령: `docker run --privileged -p 2375:2375 docker`

위의 설정은 기본적으로 Docker에서는 2376포트 번호는 HTTPS만 허용되는 요청 listening포트이고, 2375는 HTTP도 허용되는 요청 listening포트이다. 따라서, 2375포트에서 listening할 수 있도록 설정을 해주어야 한다.

### 결과

- `실패`
- 알고보니, Docker Desktop의 설정을 저렇게 해주면, 2375:2375로 내부 container와 mapping하여도 Host Docker의 2375포트에서 요청을 인터셉트 했다… 결국 라우팅 되지 않고, 요청에 대해 바로 응답되는 꼴이 되는 것이었다.

### 고민

위의 문제를 겪고 고민이 들었다. Host Docker에서 매핑 된 포트에서 요청받았을 때 이렇게 라우팅 될 수 없다면 라우팅 해줄 수 있는 `리버스 프록시 서버`  혹은 `NginX` 를 활용해야 하는가? 계속 고민해보았다. 

하지만, 한 가지 간과한 사실이 있다. `docker run -p hostPort:containerPort` 이렇게 설정하게 되면, hostPort로 지정한 Port에 대해서 OS단에서 열고, 해당 포트에서 listening하는 구조이다. 현재의 문제를 살펴보면 Port Mapping된 대로 `라우팅` 의 역할만 해야하는데 `2375` 포트에서 API응답을 우선적으로 하기 때문에 제 기능을 발휘할 수 없는 문제였다.

결론적으로 hostPort를 2375가 아닌 다른 Port로 새로 여는 방법으로 한다면, Container별로 Host OS의 Port번호를 열고 매핑시킬 수 있는 형태이다!

## 시도 4

위의 고민에 대한 결과로 포트 매핑을 다른 방식으로 하였다.

명령: `docker run --privileged -p 2378:2375 --name dind docker` 

이후, 2378 포트로 postman을 통해 요청을 보냈다.

### 결과

- `실패`
- 내부 docker container에서도 2375 포트를 활성화 해줄 필요가 있었다.

### 해결방안

- 내부 docker container에서 2375포트를 활성화한다.

## 시도 5

내부 docker container에서 2375 포트를 활성화 하기 위해서는 Host Docker에서 내부 Docker Container를 실행할 때 명령어를 통해 충분히 가능하다.

명령: `docker run —privileged -p 2378:2375 —name dind docker -H tcp://0.0.0.0:2375`

### 결과

- `반 성공`
- 위의 명령을 통해 실행하고 postman으로 요청을 보내면 응답은 잘 온다.
- [`http://127.0.0.1:2378/images/json`](http://127.0.0.1:2378/images/json) 해당 요청을 보냈다.
- 하지만, exec명령을 통해 **내부 docker container에서는 docker명령을 사용할 수 없었다**.
    - Docker Daemon이 실행되지 않았다는 에러 메시지가 발생했다..

![image](https://github.com/user-attachments/assets/88e82a98-b2cd-4dfb-b01e-973adb25fec9)

### 해결방안

- 알고보니 docker라는 이미지가 dind가 아니었던 것이다. dind를 사용하기 위해서는 docker:dind이미지를 활용해야 했다.

## 시도 6

docker in docker이미지를 활용하여 다시 명령을 실행하였다.

명령: `docker run --privileged -p 2378:2375 --name dind docker:dind -H tcp://0.0.0.0:2375` 

### 결과

- `실패`
- 어찌 된 일인지 내부 Docker Container의 2375 포트를 활성화해도 인증서가 없어서 그런지 `socket hang up` 이라는 오류가 떴다..
- Docker Desktop의 경우 expose 0.0.0.0:2375를 하게 되면, 인증서가 없어도 되는 설정까지 해주나보다..

### 해결 방안

- `-e DOCKER_TLS_CERTDIR="”` 명령을 실행할 때 환경변수 설정을 위한 해당 옵션을 줘서 함께 실행한다.

## 시도 7

위의 해결방안을 가지고 시도해 보았다.

명령: `docker run --privileged -p 2378:2375 -e DOCKER_TLS_CERTDIR="" --name dind docker:dind -H tcp://0.0.0.0:2375` 

### 결과

- `성공`
- postman으로 요청을 보냈을 때 요청은 정말 잘 가고, exec를 통해 docker명령을 실행해도 잘 동작 했다!

내부 Container에서 mysql이미지를 다운받고, `http://127.0.0.1:2378/images/json` 로 요청을 보냈을 때 받은 응답이다!

![image](https://github.com/user-attachments/assets/dfa614b2-17e5-4141-96f4-636c6e24fd1c)

# 오늘의 결과

- 위의 구조가 충분히 가능하다는 것을 알았다.
- Middle Server에서 Client를 조작하기 위해서는 Host docker의 2375 혹은 2376포트와의 상호작용을 하면 된다.
- Client와 Container를 매핑하기 위해서는 Port번호를 활용하면 될 것이다!

## 정리 글

[[[Docker] REST API를 통해 Docker에 원격 요청 보내기](https://ykstudylog.tistory.com/26)](https://ykstudylog.tistory.com/26)