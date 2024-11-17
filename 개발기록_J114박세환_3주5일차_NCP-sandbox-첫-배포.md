# Sandbox 서버 & 이미지 만들기

> Sandbox 서버와 서버 이미지를 만드는 과정을 기록한 문서입니다. <br> 새로 서버 이미지를 만들어야 하는 상황에 참고하기 위해 본 문서를 작성합니다. <br> 서버를 만들어야 할 땐 만들어 둔 sandbox 이미지를 사용하세요.

> NCP의 `ubuntu-22.04-base` 이미지를 사용했습니다.

> VPC, 보안그룹 설정은 별도 페이지를 참고하세요.

> 서버 비밀번호는 passwd 명령어로 변경합니다.


1. 이미지를 생성할 서버 생성
    1. Ubuntu 22 버전의 이미지를 선택했습니다.
    2. 서버 스펙, VPC, Network Interface 등은 아무래도 좋습니다. 만든 이미지로 서버 생성할 때 따로 설정해줄 수 있기 때문입니다.
    3. 서버 초기 설정을 자동화하는 init script를 선택합니다.
        - `sandbox-init-script` 이름의 bash script를 등록해 두었습니다.
        - docker engine을 설치하고, dind 이미지를 다운로드받고, `/etc/systemd/system/docker.service` 파일에 `-H tcp://0.0.0.0:2375` 를 추가하여 2375번 포트로 docker API 요청을 보낼 수 있게 합니다.
        
        ```bash
        #!/bin/bash
        # 루트 권한으로 실행되므로 sudo는 생략합니다.
        
        for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do apt-get remove $pkg; done
        
        # Add Docker's official GPG key:
        apt-get update
        apt-get install ca-certificates curl -y
        install -m 0755 -d /etc/apt/keyrings
        curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
        chmod a+r /etc/apt/keyrings/docker.asc
        
        # Add the repository to Apt sources:
        echo \
          "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
          $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
          tee /etc/apt/sources.list.d/docker.list > /dev/null
        apt-get update
        
        apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
        
        apt-get install net-tools -y
        
        docker pull docker:dind
        
        cp /lib/systemd/system/docker.service /etc/systemd/system/docker.service
        
        sed -i 's|ExecStart=/usr/bin/dockerd|ExecStart=/usr/bin/dockerd -H tcp://0.0.0.0:2375|' /etc/systemd/system/docker.service
        
        systemctl daemon-reload
        systemctl restart docker
        ```
        
2. 생성한 서버에 환경 설정 진행
    1. (1-c 단계가 수행되면 자동으로 진행됩니다.)
    2. `docker -v` 로 docker가 설치되었는지, `netstat -lntp | grep docker` 로 2375번 포트가 열렸는지, `docker image ls` 로 dind 이미지가 존재하는지 확인합니다.
3. 서버에서 이미지 생성하기
    
    ![image (4)](https://github.com/user-attachments/assets/fb1598ca-81ad-4437-94ba-4ca3bc7819d0)
    
4. 이미지로 서버 생성하기
    1. `Server Image` 항목에 들어가면 이미지를 선택하여 서버를 생성할 수 있습니다.