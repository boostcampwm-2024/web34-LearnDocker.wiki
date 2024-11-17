학습 시작 버튼을 누르면 사용자에게 세션을 부여함과 동시에 호스트 컨테이너를 할당해주어야 한다.

서브태스크

- 샌드박스 서버 구성
    - ubuntu에 docker 설치
    - dind 이미지 pull
    - docker.service에서 tcp 포트포워딩
- 학습 시작 API
- 세션 생성 가능 여부 조사
    - 세션 개수 10개 넘으면 에러
    - 세션 이미 존재하면 에러
        - 쿠키 있는지, 있다면 세션 테이블에 있는지, 세션 테이블에 있는 애가 만료되진 않았는지 검사
        - **사용자가 임의로 쿠키 지우고 다시 요청 보낼 수도 있으므로, 로그인 해서 사용자 정보를 같이 저장할 필요가 있음**
- 호스트 컨테이너 생성
- 세션 등록
- 세션 반환
- config 변수 .env로 이관
- 개발용 학습 종료 API
    - 컨테이너 삭제
    - 세션 삭제
    - 쿠키 초기화

# 사용자 세션 저장

## 저장 위치

### 대안

1. DBMS
    1. 성능을 고려하여 안쓰기로 했다.
2. Redis
    1. 오버 엔지니어링
3. 모듈로 직접 구현
    1. 키와 컨테이너 정보를 매핑해주는 객체로 저장하면 된다.
4. nestjs의 cache-store 사용
    1. nestjs 공식 문서에서 제시하는 방법으로, 신뢰할 만 함
    2. get, set만 하면 되므로 편리함
    3. 유지보수 불필요

### 결론

4번.

공식문서에서 제시하는 방법을 따라 설정했다.

https://docs.nestjs.com/techniques/caching

## 데이터 형식

- key
    - UUID (문자열)
        - v4
        - crypto.randomUUID
- value (객체)
    - host container ID
    - 시작 timestamp
    - 연장 여부

### UUID 버전

- 참고
    - https://docs.tosspayments.com/resources/glossary/uuid
    - https://en.wikipedia.org/wiki/Universally_unique_identifier
- 1, 2
    - 생성 당시 시각, MAC Addresss 기반 생성
    - 생성 시각을 맞출 수 있으며, 서버 MAC Address 노출됨
- 3, 5
    - namespace 기반으로 해싱하여 생성
    - namespace를 무엇으로 할 것이냐에 대한 문제가 있음
    - namespace 노출되면 동일한 uuid 생성 가능
- 4
    - 완전 랜덤, 유추 불가능
    - 103조개의 UUID 중 2개 골랐을 때 동일할 확률은 10억분의 1

# 호스트 컨테이너 포트 포워딩하는법

호스트 컨테이너에 명령을 내리는 2가지 방법이 있다.

1. docker api exec
    - exec로 `docker ps -a` 전달
    - exec할 컨테이너 ID만 알고 있으면 됨
    - 사용자 명령창에 출력값 전달하는 스토리에서 사용되는 방법
2. 호스트 컨테이너의 docker daemon 통신 포트를 포트포워딩해서 docker api로 명령 내리기
    - 호스트 컨테이너와 TCP 포트로 직접 요청과 응답을 주고받는 방법
    - 호스트 컨테이너에 포워딩된 샌드박스 서버의 포트번호만 알고 있으면 됨
    - `샌드박스IP주소:포트/image/json` 으로 `docker image ls` 를 수행할 수 있음
    - 시각화를 위한 컨테이너 환경 조회 API에서 사용되는 방법

### 1번 방법의 한계

시각화를 위해 호스트 컨테이너의 컨테이너 리스트, 이미지 리스트를 조회해야 한다.

exec를 사용하면 다음과 같이 출력된다. 파싱하기 귀찮아진다.

```markdown
CONTAINER ID   IMAGE                COMMAND                  CREATED          STATUS                     PORTS           NAMES
e416403eb29b   docker:27.3.1-dind   "dockerd-entrypoint.…"   19 seconds ago   Exited (1) 5 seconds ago                   priceless_mestorf
```

### 2번 방법의 한계

샌드박스 프록시 서버가 호스트 컨테이너를 생성할 때 샌드박스 서버에서 사용될 포트번호를 미리 알고 있어야 한다는 점이 문제가 된다.

컨테이너를 생성하는 명령은 샌드박스 프록시 서버에서 샌드박스 서버에 전달된다. 이 때, 새로 생성할 호스트 컨테이너로 향하게 될 포트번호를 알고 있어야 한다. 호스트 컨테이너 만들 때 해당 번호로 포트포워딩 시켜줘야 하니까.

그러나 샌드박스 서버에 어떤 포트번호를 사용할 수 있는지 샌드박스 프록시 서버는 알지 못한다.

어떤 포트번호가 남아있는지 모르더라도, 임의로 랜덤하게 넣어주면?

- 운 좋으면 할당된다.
- 운 나쁘면 에러 뜬다.(EADDRINUSE) 에러 뜨면 다른 포트번호 골라서 넣는다. 여기서도 운 좋으면 할당되고, 운 나쁘면 에러 뜬다. 반복.

위 방법은 서버가 예측 가능한 방향으로 동작하지 않으므로, 좋은 방법이 아니라고 판단된다.

위에 소개된 두 방법의 한계를 해결하는 방법을 고민해봤다.

### 대안 1

1번 방법의 한계를 해결하는 방법이다.

https://docs.docker.com/engine/cli/formatting/#json

`docker image ls --format json` 를 실행하면 다음과 같이 나온다.

```json
{
"Containers":"N/A",
"CreatedAt":"2024-09-20 18:21:55 +0000 UTC",
"CreatedSince":"7 weeks ago",
"Digest":"\u003cnone\u003e",
"ID":"40c09412d256",
"Repository":"docker",
"SharedSize":"N/A",
"Size":"372MB",
"Tag":"27.3.1-dind",
"UniqueSize":"N/A",
"VirtualSize":"372MB"
}
{"Containers":"N/A","CreatedAt":"2024-09-06 22:20:07 +0000 UTC","CreatedSince":"2 months ago","Digest":"\u003cnone\u003e","ID":"91ef0af61f39","Repository":"alpine","SharedSize":"N/A","Size":"7.8MB","Tag":"3.20.3","UniqueSize":"N/A","VirtualSize":"7.798MB"}
{"Containers":"N/A","CreatedAt":"2023-05-02 16:49:27 +0000 UTC","CreatedSince":"18 months ago","Digest":"\u003cnone\u003e","ID":"d2c94e258dcb","Repository":"hello-world","SharedSize":"N/A","Size":"13.3kB","Tag":"latest","UniqueSize":"N/A","VirtualSize":"13.26kB"}
```

샌드박스 프록시에서 위와 같은 응답을 받으면, 각 line에 대해 JSON.parse를 수행하고, 배열 안에 집어넣어야 한다. 깔끔하진 않지만, table 형식의 출력값을 파싱하는 것보단 낫다.

무엇보다, 호스트 컨테이너에 대해 포트포워딩을 해 줄 필요가 없다는 장점이 크다.

### 대안 2

2번 방법의 한계를 해결하는 방법이다.

샌드박스 서버에 컨테이너 생성용 HTTP API를 갖는 서버를 둔다.

샌드박스 서버 내부에서는 어떤 포트가 남는지 알 수 있기 때문에, 요청을 받으면 남는 포트번호를 하나 골라서 컨테이너 생성 && 포트 할당까지 수행해준다. 컨테이너 생성이 끝나면 샌드박스 서버는 프록시 서버에 응답으로 컨테이너 ID와 포트번호를 전달한다.

샌드박스 프록시 서버는 세션에 호스트 컨테이너 포트번호를 저장해두었다가, 해당 호스트 컨테이너에 직접 `/image/json` 이나 `/container/json` 요청을 보낼 수 있다.