# Docker Registry 주소 프록시하기

## 현재 상황

사용자가 도커 이미지를 pull 받는 시나리오를 충족시키기 위해 레지스트리로의 네트워크 연결을 허용해야 한다. 그러나 docker hub나 출처를 신뢰할 수 없는 개인 레지스트리에서 이미지를 다운로드할 수 있게 되면 샌드박스 서버에서 악의적인 코드를 실행할 수 있게 되므로, 서비스 이용에 필요한 이미지만 받을 수 있어야 한다.

정해진 이미지만 받게 하기 위해서, 프라이빗 서브넷에서만 접근 가능한 사설 레지스트리 서버를 띄우고, 필요한 이미지만 업로드하여 pull 받을 수 있게 할 예정이다.

## 문제 상황

`docker pull hello-world` 명령을 내리면, 이미지를 다운로드받는 주소는 기본적으로 docker.io로 인식된다. 다른 레지스트리에서 다운로드받게 하려면 `docker pull <registry-url>/hello-world` 를 입력해야 한다. 따라서, 사용자가 이미지를 다운로드받으려면 사설 레지스트리 서버의 주소를 이미지 이름 앞에 붙여야 하는 수고가 발생한다.

레지스트리 주소를 입력하지 않아도 우리 서비스의 사설 레지스트리 주소로 요청을 보내게 하는 docker 옵션은 없다. Docker CLI 소스코드나 Docker Daemon 소스코드를 고치지 않는 한 불가능하다.(코드를 읽어봐야 알겠지만)

현실적인 대안은 레지스트리 주소까지 사용자가 입력하게 하되, 주소를 짧게 가져가서 사용자가 입력하기 최대한 편하게 만드는 것이다.

## 시행 착오

### `localhost/hello-world` 가능하게 만들기

[https://hub.docker.com/_/registry를](https://hub.docker.com/_/registry%EB%A5%BC) 참고하여 localhost:5000에 레지스트리 서버를 띄웠다.

/etc/docker/daemon.json에 debug=true 옵션을 주고 journalctl로 로그를 확인해 봤더니, pull 시 `https://localhost:5000` 로 요청을 보내고, 다시 `http://localhost:5000` 로 요청을 보내는 것을 확인했다. localhost (127.0.0.0/8)는 기본적으로 insecure-registries 목록에 포함되므로 http 연결을 시도하는 것으로 추정된다.

`localhost:5000/hello-world` 는 너무 길다. 적어도 포트만이라도 작성하지 않아도 되도록, 레지스트리 서버를 HTTP well-known port인 80번 포트에 띄워봤다.

```bash
docker run -d -p 80:5000 --restart always --name registry registry:2
```

`docker pull localhost/hello-world` 성공! 

### `learndocker.com/hello-world` 가능하게 만들기

localhost도 좋지만, 서버의 정보를 노출하는 것이 우려되어 다른 이름을 사용하고 싶었다.

nginx를 사용하여, learndocker.com:80으로 http 요청이 들어오면 localhost:5000번으로 프록시하도록 만들었다.

ubuntu 22버전에 apt로 nginx를 설치했으며, localhost:5000에 hello-world 이미지를 갖는 레지스트리가 실행되고 있다.

nginx 설정)

```bash
vim /etc/nginx/sites-available/learndocker.com

# 다음과 같이 입력
#server {
#    listen 80;
#    server_name learndocker.com;
#
#    location / {
#        proxy_pass http://localhost:5000;
#        proxy_set_header Host $host;
#        proxy_set_header X-Real-IP $remote_addr;
#        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
#    }
#}

ln -s /etc/nginx/sites-available/learndocker.com /etc/nginx/sites-enabled

# nginx 설정 괜찮은지 확인
nginx -t

systemctl restart nginx
```

/etc/hosts 설정)

```bash
127.0.0.1 localhost
127.0.0.1 learndocker.com
```

`docker pull leanrdocker.com/hello-world` 성공!

### `learndocker/hello-world` 가능하게 만들기

결론) 이건 해결 못했다.

learndocker.com과 같은 방식으로 설정하고, learndocker에도 요청을 보내봤다.

`curl http://learndocker/v2/;`를 실행하면 요청이 localhost:5000으로 잘 간다.

하지만, docker pull learndocker/hello-world는 요청이 안간다.

journalctl로 로그를 확인해보니, docker.io로 요청을 보내되, query parameter로 `fromImage=learndocker/hello-world` 를 주고 있었다.

이 이슈에 대한 Claude의 답변:

<details>
<summary>Click Me!</summary>

아하! 이런 동작의 차이가 나는 이유를 설명드릴게요:

1. Docker CLI와 curl의 도메인 처리 방식이 다릅니다:
- curl: 도메인 이름을 그대로 사용해 DNS 조회/hosts 파일 참조
- Docker CLI: 도메인 이름에 대해 추가적인 처리를 함
  - 도메인에 '.'이 없으면 자동으로 docker.io를 붙임
  - 예: `learndocker/hello-world` → `docker.io/learndocker/hello-world`
  - 반면 `learndocker.com/hello-world`는 그대로 사용

2. 따라서:
```nginx
# 이렇게 하면
server_name learndocker;
# Docker는 docker.io/learndocker/...로 해석해버림

# 이렇게 해야
server_name learndocker.com;
# Docker가 learndocker.com/...로 그대로 사용
```

그래서:
- curl은 learndocker도 잘 동작
- 하지만 Docker는 .com 같은 TLD가 있는 완전한 도메인이 필요
- 이는 Docker의 registry 주소 해석 규칙 때문입니다

이제 이해가 되시나요? 😊

</details>

정확한 이유는 CLI 소스코드를 봐야 알 것 같다.

# 호스트 컨테이너 포트포워딩하기

## 현재 상황

호스트 컨테이너에서 도커 명령을 실행시키기 위해, 호스트 컨테이너 ID를 URL parameter로 하여 exec API를 요청, 명령을 실행시킨다.

예를 들면, 호스트 컨테이너에서 실행되는 컨테이너 정보나 이미지 정보를 가져오기 위해서, exec API로 `docker ps -a` 를 전달, 출력값(stdout, stderr)를 가공하여 원하는 데이터를 얻고 있다.

Docker API에는 컨테이너 리스트 조회, 이미지 inspect 등의 API도 존재하지만, 이는 호스트 컨테이너 내부의 docker daemon과 연결되는 TCP 포트에 전달되어야 한다. 그렇게 하려면 호스트 컨테이너 내부의 TCP 포트와 호스트 컨테이너 외부의 포트를 바인딩해주어야 하는데, 샌드박스 서버 외부에서는 샌드박스 서버에 할당 가능한 포트를 모르기 때문에, 샌드박스 프록시 서버에서 호스트 컨테이너를 생성할 때 컨테이너 외부로 포워딩할 포트번호를 지정하지 못하는 문제가 있었다.

이를 해결하기 위해 샌드박스 서버에 컨테이너 생성만을 담당하는 HTTP API를 둘 수 있으나, 개발 일정의 한계로 추가 구현은 하지 않기로 결정했다.

차선책으로, 호스트 컨테이너 내부에서 docker 환경 조회가 필요한 경우, ID로 타겟팅한 컨테이너에 exec API를 전달, docker CLI를 직접 실행하는 방식을 취하게 되었다.

## 문제 상황

### 출력값 파싱

exec API를 사용하면 터미널에 찍히는 출력값이 그대로 문자열로 전달된다.

출력 문자열에서 원하는 데이터만 뽑아내기 위해 추가 구현이 필요하다.

### stderr 처리

- stderr가 필요한 이유
    - 없는 명령어를 입력했을 때, 터미널에 stdout과 stderr가 같이 나오는 경우가 있다. 사용자가 이를 온전히 보게 하려면 stderr도 같이 전달해야 한다.
- stderr가 문제가 되는 경우
    - 시각화와 채점 등, exec 출력값을 파싱할 때 stdout과 stderr가 정해진 형태로 오는 것이 아니므로 개발자가 가능한 모든 경우를 파악하여 문자열을 파싱할 책임이 있다.
    - 출력값을 예상하기 어렵고, 원하는 데이터를 얻기 위한 파싱 작업의 난이도가 증가한다.

## 새로운 아이디어

컨테이너 생성 시 Host PortBindings 옵션으로 포트를 지정하여 포트포워딩을 시켜줄 수 있다. 포트 옵션에 빈 문자열을 주면 무작위 포트가 할당되는 것을 알게 되었다. (nodejs에서 소켓 프로그래밍을 할 때, 포트 번호로 0을 주면 가용한 포트번호가 무작위로 할당되는 것을 보고 찾아보았음)

```tsx
    async createContainer() {
        const requestBody = {
            Image: 'docker:dind',
            HostConfig: {
                Privileged: true,
                PortBindings: {
                    '2375/tcp': [{ HostPort: '', HostIp: '0.0.0.0' }],
                },
            },
            ExposedPorts: {
                '2375/tcp': {},
                '2376/tcp': {},
            },
            Env: ['DOCKER_TLS_CERTDIR='],
        };
        const { data } = await this.httpService.axiosRef.post(
            `${process.env.SANDBOX_URL}/containers/create`,
            requestBody
        );
        return data.Id;
    }
```

코드 설명)

- Privileged: dind 컨테이너 실행을 위해 필요한 옵션
- PortBindings: 내부 TCP 2375 포트와 외부 무작위 TCP 포트를 바인딩한다는 의미
- ExposedPorts: 뭔지 잘 모르겠다. 제거해도 동작할 것 같은데, 확인이 필요하다.
- Env: TLS 인증서 위치. 우리는 HTTPS를 사용하지 않기 때문에 필요 없음
    - DOCKER_TLS_CERTDIR을 아예 주지 않으면 TLS를 사용하는 것으로 간주하므로, 빈 값을 넣어야 한다.
    - https://github.com/docker-library/docker/blob/97331ed1dd7c07dd5aa852e01aa5deff5d2aed09/27/dind/dockerd-entrypoint.sh

위 함수를 실행시키면 DinD 컨테이너가 실행된다. 반환된 id로 `docker inspect` 명령을 exec API로 날려 포트 번호를 알아낼 수 있고, 포트 번호를 세션에 저장해 두었다가 시각화 API, 채점 API를 구현할 때 해당 호스트 컨테이너의 daemon으로 직접 API를 날려 깔끔한 데이터를 받을 수 있다.

### 장점

포트번호로 바로 Docker API를 날릴 수 있다. 결과가 JSON 형식으로 온다는 것을 보장할 수 있으며, Docker API Docs를 통해 어떤 속성이 존재하는지도 알 수 있다.

Dockerode 적용을 고려해볼 수 있다. axios를 사용하는 것보다 로직 구현, 예외 처리에 용이하다.

### 단점

컨테이너 실행 직후에 포트번호를 알아내기 위해 inspect 명령을 exec API에 태워 전달해야 한다.