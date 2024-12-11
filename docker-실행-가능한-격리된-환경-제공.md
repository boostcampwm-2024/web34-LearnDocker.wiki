## 문제 상황
사용자에게 Docker CLI를 사용할 수 있으며 다른 사용자들과 격리된 샌드박스 환경을 제공해야 했다.

## 해결 과정
### 격리된 환경 제공하기

격리된 환경을 제공하기 위해 가상 머신과 컨테이너 기술을 비교해봤다.

가상머신은 Guest OS까지 가상화시킴으로써, 더 높은 성능과 용량을 요구한다.

반면에, Docker 컨테이너를 사용하면 가상머신보다 저렴한 비용으로 가상화 환경을 구축할 수 있다. 그뿐만 아니라, Docker API를 외부에 노출시킴으로써 외부에서 컨테이너를 조회하고 조작할 수 있다.

이러한 이점에 따라, 서비스의 목적을 달성하기 위해 Docker를 사용해보기로 했다.

### 컨테이너 내부에서 Docker CLI 사용할 수 있게 만들기

격리된 환경으로서 Docker 컨테이너를 사용자에게 제공하면, 사용자는 해당 컨테이너 내부에서 Docker CLI를 사용할 수 있어야 한다.

즉, 사용자에게 할당되는 컨테이너도 Docker 엔진으로 만들고, 컨테이너 내부에서도 사용자가 Docker 엔진을 사용할 수 있어야 한다.

이러한 요구사항을 만족시키려면, 컨테이너 내부에도 도커가 설치되어 있어야 할 것 같다는 생각을 했고, 컨테이너 내부에서 도커 엔진에 접근하는 방법을 찾아보았다.

![image](https://github.com/user-attachments/assets/ac323881-4700-4ad4-911e-3c6e8868cd53)

#### DinD
- Docker in Docker
- 표현 그대로 Docker 컨테이너 내부에 Docker를 설치하여 사용하는 형태
- 컨테이너 별로 독립적인 docker engine을 갖기에, 사용자별로 Docker 이미지나 컨테이너를 격리시켜 관리할 수 있음
- privileged 옵션을 사용해야 해서, 호스트 파일시스템에 접근 가능해지는 보안 문제가 있음


#### DooD
- Docker out of Docker
- 컨테이너 내부에는 Docker CLI만 설치하고, Docker Daemon에 붙는 socket은 볼륨 마운트로 호스트의 socket을 공유하여 사용함
- 컨테이너 내부에서 Docker CLI를 사용하면, 호스트의 Docker Daemon이 실행되므로 사용자에 할당된 컨테이너와, 사용자가 컨테이너 내부에서 생성한 컨테이너가 동등한 레벨에 위치하게 됨
- DinD보다 제한된 권한을 가짐


DooD를 사용하면 사용자별로 Docker element(image, container)를 구분하여 관리할 수 없게 된다. 

예를 들어, A 사용자가 할당받은 컨테이너에서 a 컨테이너를 실행시켰다고 하자. 다른 사용자 B는 `docker ps` 명령을 입력했을 때, 본인이 생성하지 않은 컨테이너 a를 조회할 수 있게 되는 것이다. 이는 사용자 모두가 하나의 docker daemon을 사용하고 있기 때문에 발생하는 문제이다.

위 문제를 피하기 위해, DinD를 사용하기로 결정했다. 대신, DinD를 선택함으로써 발생되는 보안 문제는 실행 가능한 명령어를 제한시킴으로써 보완하기로 했다.

### 외부에서 Docker 명령 실행시키기

Docker Daemon은 기본적으로 UNIX socket을 통해 Docker engine API 요청을 받는다. UNIX 소켓 말고도 TCP 소켓을 열어둘 수 있다.

TCP 소켓을 열면 HTTP 요청을 보낼 수 있으며, HTTP API 목록은 [여기](https://docs.docker.com/reference/api/engine/version/v1.47/)에 문서화되어 있다.

호스트 Docker Daemon에 TCP 소켓을 열고, DinD 컨테이너의 Docker Daemon에 TCP 소켓을 열면 각각의 Daemon에 요청을 보낼 수 있음을 테스트하여 확인했다.

**DinD 컨테이너 생성 시퀀스 다이어그램)**
![image](https://github.com/user-attachments/assets/f5966984-d49f-4033-b405-916183977242)

**Host Dockerd를 향한 DinD 컨테이너 생성 요청 과정)**
![image](https://github.com/user-attachments/assets/379c05e5-bfe5-4511-8a10-93e86fda5bd1)


**DinD 컨테이너를 향한 Docker API 요청 과정)**
![image](https://github.com/user-attachments/assets/bb190753-d300-4363-8a02-eebd0352039e)


## 결과

- 사용자가 격리된 환경에서 Docker를 실행할 수 있게 되었다.
- 다른 사용자의 Docker 실행 결과에 영향을 받지 않게 되었다.

## 관련 개발 기록

### 회의록
- [DinD vs. DooD 회의록](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/docker-%EC%8B%A4%ED%96%89-%EA%B0%80%EB%8A%A5%ED%95%9C-%EA%B2%A9%EB%A6%AC%EB%90%9C-%ED%99%98%EA%B2%BD-%EC%A0%9C%EA%B3%B5)

### 개인 개발 일지
- [[1주 3일차 ‐ J278 홍규선] 개발 일지(dind 프로토타입)](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/%5B1%EC%A3%BC-3%EC%9D%BC%EC%B0%A8-%E2%80%90-J278-%ED%99%8D%EA%B7%9C%EC%84%A0%5D-%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A7%80%28dind-%ED%94%84%EB%A1%9C%ED%86%A0%ED%83%80%EC%9E%85%29)
- [[1주 3일차 ‐ J034 김두종] 개발 일지](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/%5B1%EC%A3%BC-3%EC%9D%BC%EC%B0%A8-%E2%80%90-J034-%EA%B9%80%EB%91%90%EC%A2%85%5D-%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A7%80)
- [[4주 3일차 - J114 박세환] 호스트 컨테이너 포트포워딩하기](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/%EA%B0%9C%EB%B0%9C%EA%B8%B0%EB%A1%9D_J114%EB%B0%95%EC%84%B8%ED%99%98_4%EC%A3%BC3%EC%9D%BC%EC%B0%A8-Docker-Registry-%EC%A3%BC%EC%86%8C-%ED%94%84%EB%A1%9D%EC%8B%9C%ED%95%98%EA%B8%B0,-%ED%98%B8%EC%8A%A4%ED%8A%B8-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%ED%8F%AC%ED%8A%B8%ED%8F%AC%EC%9B%8C%EB%94%A9%ED%95%98%EA%B8%B0#%ED%98%B8%EC%8A%A4%ED%8A%B8-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%ED%8F%AC%ED%8A%B8%ED%8F%AC%EC%9B%8C%EB%94%A9%ED%95%98%EA%B8%B0)