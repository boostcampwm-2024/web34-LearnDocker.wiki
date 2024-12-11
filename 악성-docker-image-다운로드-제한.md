## 문제 상황 (1)

사용자가 외부에서 악성 코드가 담긴 이미지를 다운로드받아 컨테이너 내부에서 마음대로 실행시킬 수 있다.

## 해결 과정 (1)

외부 네트워크로의 요청/응답을 차단한다.

도커 서버를 private subnet에 두면 inbound/outbound 트래픽을 전부 막을 수 있다.

## 문제 상황 (2)

사용자가 이미지를 다운로드받는 `docker pull hello` 명령어를 입력했을 때, 외부 네트워크가 차단되어 있어서 도커 허브로부터 이미지를 받지 못한다.

## 해결 과정 (2)

먼저, docker container를 생성할 때 미리 학습에 필요한 이미지를 컨테이너 내부에 넣어 두는 방법을 생각해봤다.

이 방법으로 이미지를 공급할 수 있지만, 사용자가 네트워크에서 다운로드받는 출력을 보지 못한다는 단점이 존재한다.

그래서, 사용자의 학습 경험을 증진시키는 차원에서, 내부 네트워크로 접근 가능한 사설 레지스트리 서버를 두기로 했다.

학습에 필요한 이미지를 레지스트리 서버에 넣어 두면, 사용자가 자유자재로 레지스트리 서버를 통해 이미지를 다운로드받고, 네트워크에서 다운로드 받는다는 것을 CLI 출력으로 확인할 수 있다.

다만, 사용자가 registry의 주소를 이미지 이름 앞에 붙여주어야 한다는 불편함이 존재한다. 예를 들어, `docker pull hello`는 기본적으로 도커 허브로부터 이미지를 다운로드받는데, 도커 허브가 아닌 사설 레지스트리(127.0.0.1)에서 받는 경우엔 `docker pull 127.0.0.1/hello`를 입력해야 한다.

위 문제를 보완하기 위해, IP 주소를 도메인 이름으로 바꾸어 주면 입력하기 더 편할 것으로 판단하였고, OS의 host 파일을 수정하여 특정 도메인에 대한 요청을 사설 레지스트리 서버의 IP 주소로 보내도록 만들었다.

![image](https://github.com/user-attachments/assets/e3c606a7-1caf-4ea6-95f3-558ece0d366d)


## 결과

- 외부 네트워크와의 통신을 막아 악의적 사용을 방지하였다.
- 이미지를 다운로드받는 사용자 학습 경험을 위해 사설 레지스트리 서버를 두었다.
- OS의 host 파일을 수정하여 레지스트리 서버에 도메인 이름을 붙여주었다.

## 관련 개발 기록

### 회의록
- [24.11.11](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/%5B2024%E2%80%9011%E2%80%9011%5D-%ED%8C%80-%ED%9A%8C%EC%9D%98#docker-image%EB%A5%BC-docker-hub%EC%97%90%EC%84%9C-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B2%8C-%EB%90%9C%EB%8B%A4%EB%A9%B4-%EC%9D%B8%ED%84%B0%EB%84%B7%EC%97%90-%EC%A0%91%EC%86%8D%ED%95%B4%EC%95%BC-%ED%95%98%EB%8A%94%EB%8D%B0-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%B2%98%EB%A6%AC%ED%95%B4%EC%95%BC-%ED%95%A0%EA%B9%8C)
- [24.11.12](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/%5B2024%E2%80%9011%E2%80%9012%5D-%ED%8C%80-%ED%9A%8C%EC%9D%98#%EB%8F%84%EC%BB%A4-registry-%EA%B4%80%EB%A0%A8)
- [24.11.19](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/%5B4%EC%A3%BC%EC%B0%A8%5D-%ED%8C%80-%ED%9A%8C%EC%9D%98%282024%E2%80%9011%E2%80%9019%29)

### 개인 개발 기록
- [NCP VPC 서브넷 보안그룹 설정](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/%EA%B0%9C%EB%B0%9C%EA%B8%B0%EB%A1%9D_J114%EB%B0%95%EC%84%B8%ED%99%98_3%EC%A3%BC5%EC%9D%BC%EC%B0%A8_NCP-VPC-%EC%84%9C%EB%B8%8C%EB%84%B7-%EB%B3%B4%EC%95%88%EA%B7%B8%EB%A3%B9-%EC%84%A4%EC%A0%95)
- [DinD 컨테이너 안에서 Docker Registry 주소 프록시하기](https://github.com/boostcampwm-2024/web34-LearnDocker/wiki/%EA%B0%9C%EB%B0%9C%EA%B8%B0%EB%A1%9D_J114%EB%B0%95%EC%84%B8%ED%99%98_4%EC%A3%BC4%EC%9D%BC%EC%B0%A8-DinD-%EB%82%B4%EB%B6%80%EC%97%90%EC%84%9C-%ED%98%B8%EC%8A%A4%ED%8A%B8%EC%9D%98-Private-Registry%EC%97%90-%ED%8F%AC%ED%8A%B8%EB%B2%88%ED%98%B8-%EC%97%86%EC%9D%B4-%EC%A0%91%EA%B7%BC%ED%95%98%EA%B8%B0)
