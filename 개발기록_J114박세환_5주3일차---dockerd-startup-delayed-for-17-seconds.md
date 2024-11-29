# DinD 컨테이너에서 docker daemon이  실행되기까지 17초 걸리는 문제 해결 과정

## 문제 상황

사용자에게 할당되는 DinD 컨테이너의 docker daemon TCP 소켓은 외부 포트와 매핑이 된다.

컨테이너 실행 직후, 매핑된 외부 포트로 Docker API에 요청을 보내면 요청이 거부되었다는 응답이 온다. 17초가 지나면 매핑된 TCP 포트로 요청을 보낼 수 있게 된다.

## 문제 분석

컨테이너 생성 및 실행 시작까지는 오래 걸리지 않는다.

지연 요인으로 다음과 같은 가능성을 제시할 수 있다.

- Docker Daemon이 실행되기까지 오래 걸린다.
- Docker Daemon의 TCP 소켓 할당이 오래 걸린다.
- DinD 컨테이너 내-외부 포트 매핑이 오래 걸린다.

DinD 컨테이너 생성 직후, exec으로 docker cli를 실행했을 때 응답이 오는지 확인해봤다.

![image (18)](https://github.com/user-attachments/assets/fa577c7c-69d7-4155-8458-145bea572aee)


17초 뒤에 docker cli를 실행할 수 있었다. 

에러 메세지를 읽어보면, 컨테이너 실행 이후 17초 간 unix socket마저도 열리지 않았음을 알 수 있다. docker daemon이 실행되지 않았다고 추측할 수 있다.

docker daemon이 실행되기까지 17초가 걸린거라면, docker daemon이 남긴 로그에서 17초의 흔적을 찾을 수 있을지도 모른다는 생각에 로그를 찾아보았다.

- 로그 전문
    
    ```bash
    ubuntu@ip-172-31-4-1:~/web34-LearnDocker/sandbox$ sudo docker container logs 09
    cat: can't open '/proc/net/ip6_tables_names': No such file or directory
    cat: can't open '/proc/net/arp_tables_names': No such file or directory
    iptables v1.8.10 (nf_tables)
    time="2024-11-27T12:50:22.042882540Z" level=info msg="Starting up"
    time="2024-11-27T12:50:22.043430600Z" level=warning msg="Binding to IP address without --tlsverify is insecure and gives root access on this machine to everyone who has access to your network." host="tcp://0.0.0.0:2375"
    time="2024-11-27T12:50:22.043463463Z" level=warning msg="Binding to an IP address, even on localhost, can also give access to scripts run in a browser. Be safe out there!" host="tcp://0.0.0.0:2375"
    time="2024-11-27T12:50:22.043473173Z" level=warning msg="[DEPRECATION NOTICE] In future versions this will be a hard failure preventing the daemon from starting! Learn more at: https://docs.docker.com/go/api-security/" host="tcp://0.0.0.0:2375"
    time="2024-11-27T12:50:23.043668155Z" level=warning msg="Binding to an IP address without --tlsverify is deprecated. Startup is intentionally being slowed down to show this message" host="tcp://0.0.0.0:2375"
    time="2024-11-27T12:50:23.043708752Z" level=warning msg="Please consider generating tls certificates with client validation to prevent exposing unauthenticated root access to your network" host="tcp://0.0.0.0:2375"
    time="2024-11-27T12:50:23.043721847Z" level=warning msg="You can override this by explicitly specifying '--tls=false' or '--tlsverify=false'" host="tcp://0.0.0.0:2375"
    time="2024-11-27T12:50:23.043731451Z" level=warning msg="Support for listening on TCP without authentication or explicit intent to run without authentication will be removed in the next release" host="tcp://0.0.0.0:2375"
    time="2024-11-27T12:50:38.044882208Z" level=info msg="containerd not running, starting managed containerd"
    time="2024-11-27T12:50:38.062737458Z" level=info msg="started new containerd process" address=/var/run/docker/containerd/containerd.sock module=libcontainerd pid=60
    time="2024-11-27T12:50:38.070706264Z" level=info msg="starting containerd" revision=7f7fdf5fed64eb6a7caf99b3e12efcf9d60e311c version=v1.7.22
    time="2024-11-27T12:50:38.095301742Z" level=info msg="loading plugin \"io.containerd.event.v1.exchange\"..." type=io.containerd.event.v1
    time="2024-11-27T12:50:38.095447093Z" level=info msg="loading plugin \"io.containerd.internal.v1.opt\"..." type=io.containerd.internal.v1
    time="2024-11-27T12:50:38.096765227Z" level=info msg="loading plugin \"io.containerd.warning.v1.deprecations\"..." type=io.containerd.warning.v1
    time="2024-11-27T12:50:38.096895364Z" level=info msg="loading plugin \"io.containerd.snapshotter.v1.blockfile\"..." type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.097045870Z" level=info msg="skip loading plugin \"io.containerd.snapshotter.v1.blockfile\"..." error="no scratch file generator: skip plugin" type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.097063965Z" level=info msg="loading plugin \"io.containerd.snapshotter.v1.devmapper\"..." type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.097079955Z" level=info msg="skip loading plugin \"io.containerd.snapshotter.v1.devmapper\"..." error="devmapper not configured: skip plugin" type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.097090237Z" level=info msg="loading plugin \"io.containerd.snapshotter.v1.native\"..." type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.097168285Z" level=info msg="loading plugin \"io.containerd.snapshotter.v1.overlayfs\"..." type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.097428154Z" level=info msg="loading plugin \"io.containerd.snapshotter.v1.aufs\"..." type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.105476752Z" level=info msg="skip loading plugin \"io.containerd.snapshotter.v1.aufs\"..." error="aufs is not supported (modprobe aufs failed: exit status 1 \"ip: can't find device 'aufs'\\nmodprobe: can't change directory to '/lib/modules': No such file or directory\\n\"): skip plugin" type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.105735712Z" level=info msg="loading plugin \"io.containerd.snapshotter.v1.zfs\"..." type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.106030252Z" level=info msg="skip loading plugin \"io.containerd.snapshotter.v1.zfs\"..." error="path /var/lib/docker/containerd/daemon/io.containerd.snapshotter.v1.zfs must be a zfs filesystem to be used with the zfs snapshotter: skip plugin" type=io.containerd.snapshotter.v1
    time="2024-11-27T12:50:38.106175158Z" level=info msg="loading plugin \"io.containerd.content.v1.content\"..." type=io.containerd.content.v1
    time="2024-11-27T12:50:38.106370820Z" level=info msg="loading plugin \"io.containerd.metadata.v1.bolt\"..." type=io.containerd.metadata.v1
    time="2024-11-27T12:50:38.106542023Z" level=info msg="metadata content store policy set" policy=shared
    time="2024-11-27T12:50:38.116056165Z" level=info msg="loading plugin \"io.containerd.gc.v1.scheduler\"..." type=io.containerd.gc.v1
    time="2024-11-27T12:50:38.116191409Z" level=info msg="loading plugin \"io.containerd.differ.v1.walking\"..." type=io.containerd.differ.v1
    time="2024-11-27T12:50:38.116215166Z" level=info msg="loading plugin \"io.containerd.lease.v1.manager\"..." type=io.containerd.lease.v1
    time="2024-11-27T12:50:38.116371998Z" level=info msg="loading plugin \"io.containerd.streaming.v1.manager\"..." type=io.containerd.streaming.v1
    time="2024-11-27T12:50:38.116537029Z" level=info msg="loading plugin \"io.containerd.runtime.v1.linux\"..." type=io.containerd.runtime.v1
    time="2024-11-27T12:50:38.116927971Z" level=info msg="loading plugin \"io.containerd.monitor.v1.cgroups\"..." type=io.containerd.monitor.v1
    time="2024-11-27T12:50:38.117306421Z" level=info msg="loading plugin \"io.containerd.runtime.v2.task\"..." type=io.containerd.runtime.v2
    time="2024-11-27T12:50:38.117735369Z" level=info msg="loading plugin \"io.containerd.runtime.v2.shim\"..." type=io.containerd.runtime.v2
    time="2024-11-27T12:50:38.117910566Z" level=info msg="loading plugin \"io.containerd.sandbox.store.v1.local\"..." type=io.containerd.sandbox.store.v1
    time="2024-11-27T12:50:38.117942601Z" level=info msg="loading plugin \"io.containerd.sandbox.controller.v1.local\"..." type=io.containerd.sandbox.controller.v1
    time="2024-11-27T12:50:38.117957850Z" level=info msg="loading plugin \"io.containerd.service.v1.containers-service\"..." type=io.containerd.service.v1
    time="2024-11-27T12:50:38.117971780Z" level=info msg="loading plugin \"io.containerd.service.v1.content-service\"..." type=io.containerd.service.v1
    time="2024-11-27T12:50:38.118280940Z" level=info msg="loading plugin \"io.containerd.service.v1.diff-service\"..." type=io.containerd.service.v1
    time="2024-11-27T12:50:38.118301224Z" level=info msg="loading plugin \"io.containerd.service.v1.images-service\"..." type=io.containerd.service.v1
    time="2024-11-27T12:50:38.118565965Z" level=info msg="loading plugin \"io.containerd.service.v1.introspection-service\"..." type=io.containerd.service.v1
    time="2024-11-27T12:50:38.118741319Z" level=info msg="loading plugin \"io.containerd.service.v1.namespaces-service\"..." type=io.containerd.service.v1
    time="2024-11-27T12:50:38.118890163Z" level=info msg="loading plugin \"io.containerd.service.v1.snapshots-service\"..." type=io.containerd.service.v1
    time="2024-11-27T12:50:38.118911274Z" level=info msg="loading plugin \"io.containerd.service.v1.tasks-service\"..." type=io.containerd.service.v1
    time="2024-11-27T12:50:38.118948454Z" level=info msg="loading plugin \"io.containerd.grpc.v1.containers\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119166429Z" level=info msg="loading plugin \"io.containerd.grpc.v1.content\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119279393Z" level=info msg="loading plugin \"io.containerd.grpc.v1.diff\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119320457Z" level=info msg="loading plugin \"io.containerd.grpc.v1.events\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119346834Z" level=info msg="loading plugin \"io.containerd.grpc.v1.images\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119473264Z" level=info msg="loading plugin \"io.containerd.grpc.v1.introspection\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119664720Z" level=info msg="loading plugin \"io.containerd.grpc.v1.leases\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119688555Z" level=info msg="loading plugin \"io.containerd.grpc.v1.namespaces\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119715457Z" level=info msg="loading plugin \"io.containerd.grpc.v1.sandbox-controllers\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119734165Z" level=info msg="loading plugin \"io.containerd.grpc.v1.sandboxes\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.119943807Z" level=info msg="loading plugin \"io.containerd.grpc.v1.snapshots\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.120097268Z" level=info msg="loading plugin \"io.containerd.grpc.v1.streaming\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.120239392Z" level=info msg="loading plugin \"io.containerd.grpc.v1.tasks\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.120394157Z" level=info msg="loading plugin \"io.containerd.transfer.v1.local\"..." type=io.containerd.transfer.v1
    time="2024-11-27T12:50:38.120577268Z" level=info msg="loading plugin \"io.containerd.grpc.v1.transfer\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.120703122Z" level=info msg="loading plugin \"io.containerd.grpc.v1.version\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.120723956Z" level=info msg="loading plugin \"io.containerd.internal.v1.restart\"..." type=io.containerd.internal.v1
    time="2024-11-27T12:50:38.120960255Z" level=info msg="loading plugin \"io.containerd.tracing.processor.v1.otlp\"..." type=io.containerd.tracing.processor.v1
    time="2024-11-27T12:50:38.121015800Z" level=info msg="skip loading plugin \"io.containerd.tracing.processor.v1.otlp\"..." error="skip plugin: tracing endpoint not configured" type=io.containerd.tracing.processor.v1
    time="2024-11-27T12:50:38.121151504Z" level=info msg="loading plugin \"io.containerd.internal.v1.tracing\"..." type=io.containerd.internal.v1
    time="2024-11-27T12:50:38.121191980Z" level=info msg="skip loading plugin \"io.containerd.internal.v1.tracing\"..." error="skip plugin: tracing endpoint not configured" type=io.containerd.internal.v1
    time="2024-11-27T12:50:38.121202818Z" level=info msg="loading plugin \"io.containerd.grpc.v1.healthcheck\"..." type=io.containerd.grpc.v1
    time="2024-11-27T12:50:38.121218156Z" level=info msg="loading plugin \"io.containerd.nri.v1.nri\"..." type=io.containerd.nri.v1
    time="2024-11-27T12:50:38.121229127Z" level=info msg="NRI interface is disabled by configuration."
    time="2024-11-27T12:50:38.121482576Z" level=info msg=serving... address=/var/run/docker/containerd/containerd-debug.sock
    time="2024-11-27T12:50:38.121783556Z" level=info msg=serving... address=/var/run/docker/containerd/containerd.sock.ttrpc
    time="2024-11-27T12:50:38.122082878Z" level=info msg=serving... address=/var/run/docker/containerd/containerd.sock
    time="2024-11-27T12:50:38.122219102Z" level=info msg="containerd successfully booted in 0.053180s"
    time="2024-11-27T12:50:39.124690874Z" level=info msg="Loading containers: start."
    time="2024-11-27T12:50:39.345844157Z" level=info msg="Loading containers: done."
    time="2024-11-27T12:50:39.361035679Z" level=warning msg="[DEPRECATION NOTICE]: API is accessible on http://0.0.0.0:2375 without encryption.\n         Access to the remote API is equivalent to root access on the host. Refer\n         to the 'Docker daemon attack surface' section in the documentation for\n         more information: https://docs.docker.com/go/attack-surface/\nIn future versions this will be a hard failure preventing the daemon from starting! Learn more at: https://docs.docker.com/go/api-security/"
    time="2024-11-27T12:50:39.361202891Z" level=warning msg="WARNING: bridge-nf-call-iptables is disabled"
    time="2024-11-27T12:50:39.361219017Z" level=warning msg="WARNING: bridge-nf-call-ip6tables is disabled"
    time="2024-11-27T12:50:39.361239216Z" level=info msg="Docker daemon" commit=41ca978 containerd-snapshotter=false storage-driver=overlay2 version=27.3.1
    time="2024-11-27T12:50:39.361565185Z" level=info msg="Daemon has completed initialization"
    time="2024-11-27T12:50:39.416325933Z" level=info msg="API listen on /var/run/docker.sock"
    time="2024-11-27T12:50:39.417930674Z" level=info msg="API listen on [::]:2375"
    ```
   
![image (19)](https://github.com/user-attachments/assets/b8b57c19-530f-45c2-b928-9e8a6a898ece)
 


23초 04에 TLS 안쓴다고 경고 출력하고, 38초 04에 containerd 실행 시작한다. 15초 + 곁다리 실행 시간 포함해서 17초가 걸린다.

`time="2024-11-27T12:50:23.043668155Z" level=warning msg="Binding to an IP address without --tlsverify is deprecated. Startup is intentionally being slowed down to show this message" host="tcp://0.0.0.0:2375"` 

??? 의도적으로 startup을 늦춘다고?

## 해결 과정

### 자료 조사

자료 조사 결과, 다음과 같은 github issue를 찾았다.

- https://github.com/docker-library/docker/issues/294#issuecomment-778368639
- https://github.com/docker/for-linux/issues/1313

로그와 같은 내용을 언급한다. tls를 사용하지 않으면 의도적으로 실행을 늦춘다고 한다.

`--tls=false` 나 `--tlsverify=false` 옵션을 사용하면 문제가 사라진다는 내용을 로그와 위 이슈에서 공통적으로 확인, 적용해보기로 했다.

- 이슈 코멘트: https://github.com/docker/for-linux/issues/1313#issuecomment-951140476
- 에러 메세지: `time="2024-11-27T12:50:23.043721847Z" level=warning msg="You can override this by explicitly specifying '--tls=false' or '--tlsverify=false'" host="tcp://0.0.0.0:2375"`

### DinD 컨테이너 실행 시 —tls=false 전달하기

`--tls=false` 옵션이 어떤 옵션인지 알아야 어떻게 전달할 지 생각해 볼 수 있기 때문에, 이것부터 찾아봤다.

`--tls` 옵션은 dockerd에 전달되는 옵션으로, tls를 사용하지 않겠다는 의미이다.

![image (20)](https://github.com/user-attachments/assets/0b59c7b8-8e92-4f08-98ee-bd36527b9d6a)

- https://docs.docker.com/reference/cli/dockerd/

`docker:dind` 이미지 소스코드를 찾아보면, entrypoint로 [`d](http://dockerd-entrypoint.sh)ockerd-entrypoint.sh` 파일을 실행시킨다.

- https://github.com/docker-library/docker/blob/97331ed1dd7c07dd5aa852e01aa5deff5d2aed09/27/dind/Dockerfile#L102

`dockerd-entrypoint.sh` 는 dockerd를 실행시키는데, `$@`로 옵션을 부여할 여지를 주고 있었다.

- `set -- dockerd --host="$dockerSocket" --host=tcp://0.0.0.0:2375 "$@"`
- https://github.com/docker-library/docker/blob/97331ed1dd7c07dd5aa852e01aa5deff5d2aed09/27/dind/dockerd-entrypoint.sh#L131-L134

Entrypoint로 실행되는 스크립트에 인자를 넘기기 위해, Cmd를 사용할 수 있다는 것을 떠올렸다. Cmd는 Entrypoint에 명시된 명령어 이후로 인자를 제공하는 역할도 하기 때문이다.

그래서 Docker HTTP API Request Body에 Cmd를 추가하고, 서버를 실행시켜 대기시간이 줄었는지 확인해봤다.

```tsx
async createContainer() {
    const requestBody = {
        Image: 'dind',
        HostConfig: {
            Privileged: true,
            PortBindings: {
                '2375/tcp': [
                    {
                        HostPort: '0',
                        HostIp: '0.0.0.0',
                    },
                ],
            },
        },
        Env: ['DOCKER_TLS_CERTDIR='],
        Cmd: ['--tls=false'],
    };
    const { data } = await this.httpService.axiosRef.post(
        `${process.env.SANDBOX_URL}/containers/create`,
        requestBody
    );
    return data.Id;
}
```

## 결과


https://github.com/user-attachments/assets/ea4cd066-9774-46d4-b20d-6062f278951a



세션 할당 이후 17초 지연이 없어졌다.

## 결론

DinD 컨테이너 로그를 보고, 알려주는 대로 옵션을 적용하여 17초 지연을 없앴다.

문제는 해결되었지만, TLS 옵션을 적용하지 않는 것이 최선인지는 다시 생각해 볼 필요가 있다.

샌드박스 서버가 외부에 노출되지는 않지만, DinD가 보안 허점이 많다고 알려진 만큼, DinD 구조에 대한 학습을 진행한 뒤에 TLS가 도움이 될 지 알아봐야겠다.