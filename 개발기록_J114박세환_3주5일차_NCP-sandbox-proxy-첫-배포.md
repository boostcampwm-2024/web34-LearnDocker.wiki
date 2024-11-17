본 페이지는 Sandbox Proxy 서버를 만드는 과정을 기록한 문서입니다.
(이미지는 나중에 만들어 두겠습니다)

NCP의 `ubuntu-22.04-base` 이미지를 사용했습니다.

VPC, 보안그룹 설정은 별도 페이지를 참고하세요.

서버 비밀번호는 passwd 명령어로 변경합니다.

# node, pnpm, pm2 설치

```bash
apt update

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash

source ~/.bashrc

nvm install --lts=iron

npm install -g pnpm

npm install -g pm2
```

# SSH 설정

## 로컬 환경에서 서버로 공개키 전송하기

```bash
# SSH keypair 생성
ssh-keygen -t rsa -b 4096 -f ~/.ssh/keyfile

# 서버로 공개키 전송 및 서버 측 ~/.ssh/authorized_keys에 공개키 추가
ssh-copy-id -i ~/.ssh/keyfile.pub root@[서버 IP 주소]
```

## 서버에서 SSH Key와 비밀번호 모두 사용하도록 조치하기

```bash
vim /etc/ssh/sshd_config

# 다음 항목 추가
AuthenticationMethods "publickey,password"
PubkeyAuthentication yes
PasswordAuthentication yes

# sshd 재시작
service ssh restart
```

# Git 설정

## SSH key 생성

```
ssh-keygen -t rsa -b 4096 -f ~/.ssh/github-deploy
```

## Deploy key 등록

https://github.com/boostcampwm-2024/web34-LearnDocker/settings/keys

`~/.ssh/github-deploy.pub` 파일 내용을 붙여넣어 deploy key를 만든다.

## SSH config 작성

`~/.ssh/config`

```bash
Host github.com
        HostName github.com
        User git
        IdentityFile ~/.ssh/github-deploy
        IdentitiesOnly yes
        Port 22
```

## Git Clone

```bash
git clone git@github.com:boostcampwm-2024/web34-LearnDocker.git
```

# 서버 프로세스 시작

```bash
cd web34-LearnDocker/

git checkout main

pnpm i

cd frontend && pnpm build

cd ../backend && pm2 start --name nest pnpm -- start
```