> [Docker Registry 주소 프록시하기, 호스트 컨테이너 포트포워딩하기](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/%EA%B0%9C%EB%B0%9C%EA%B8%B0%EB%A1%9D_J114%EB%B0%95%EC%84%B8%ED%99%98_4%EC%A3%BC3%EC%9D%BC%EC%B0%A8-Docker-Registry-%EC%A3%BC%EC%86%8C-%ED%94%84%EB%A1%9D%EC%8B%9C%ED%95%98%EA%B8%B0,-%ED%98%B8%EC%8A%A4%ED%8A%B8-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%ED%8F%AC%ED%8A%B8%ED%8F%AC%EC%9B%8C%EB%94%A9%ED%95%98%EA%B8%B0) 페이지에서 이어집니다.

## 문제 상황

Docker Registry 주소 프록시하기 페이지에서 포트번호를 떼고 image pull/push 요청을 보내는데 성공했다.

그러나, 이는 같은 호스트 환경에서 테스트한 것으로, 우리 서비스와 같은 조건이라면 DinD 컨테이너 내부에서 private registry에 요청을 보낼 수 있어야 한다.

## 해결 방법

호스트 환경에 0.0.0.0:80으로 접속 가능한 private registry가 있다고 가정하자.

컨테이너 내부에서는 호스트 환경에 172.17.0.1로 접근 가능하다. (네트워크 설정이 기본 bridge일 때)

그렇다면, 172.17.0.1:80에 요청을 보내면 private registry에 접근할 수 있을 것이다.

172.17.0.1에 image pull 요청을 보내기 위해 취해야 할 조치가 2가지 있다.

1. /etc/hosts
    - `172.17.0.1 [learndocker.io](http://learndocker.io/)` 추가
        - hostname이 learndocker.io 이면 172.17.0.1로 요청을 보내라는 뜻
        - 주의) hostname에 `.`이 들어가야 함, 자세한 내용은  `Docker Registry 주소 프록시하기, 호스트 컨테이너 포트포워딩하기 페이지` 참고
2. /etc/docker/daemon.json
    - `{"insecure-registries": ["172.17.0.1", "learndocker.io"]}` 추가
        - HTTPS(443포트)로 요청을 보내지 않아도 됨
    - 수정 후 DinD 컨테이너 재시작 필요함

`docker pull learndocker.io/hello-world` 요청을 보내면 172.17.0.1:80으로 가고, 이는 호스트에서 0.0.0.0:80으로 실행중인 registry에 도달한다.