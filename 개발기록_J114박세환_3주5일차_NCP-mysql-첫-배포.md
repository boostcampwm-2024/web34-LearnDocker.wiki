본 페이지는 MySQL 서버와 서버 이미지를 만드는 과정을 기록한 문서입니다.  
새로 서버 이미지를 만들어야 하는 상황에 참고하기 위해 본 문서를 작성합니다.
서버를 만들어야 할 땐 만들어 둔 mysql 이미지를 사용하세요.

NCP의 `ubuntu-22.04-base` 이미지를 사용했습니다.

VPC, 보안그룹 설정은 별도 페이지를 참고하세요.

서버 비밀번호는 passwd 명령어로 변경합니다.


# MySQL 설치

```bash
apt update

# Ver 8.0.39-0ubuntu0.22.04.1 for Linux on x86_64 설치됨
apt install mysql-server

# mysql 실행 확인
service mysql start
```

# mysql_secure_installation

```bash
mysql

mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '변경할비번';
mysql> exit;

mysql_secure_installation

# VALIDATE PASSWORD COMPONENT: Y
# levels of password validation policy: 0
# Remove anonymous users? Y
# Disallow root login remotely? Y
# Remove test database and access to it? Y
# Reload privilege tables now? Y

mysql

mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY '변경할비번';
mysql> exit;
```

# Sandbox Proxy 서버가 사용할 사용자 계정 생성하기

```bash
mysql -u root -p

mysql> create database DB이름;

mysql> create user '사용자'@'%' identified by '비번';

mysql> grant all privileges on DB이름.* to '사용자'@'%';

mysql> flush privileges;

mysql> exit;
```

# 모든 IP 주소에서 온 요청 받게 하기

초기 bind-address 값은 127.0.0.1 일 것임.

이는 로컬에서만 mysql 연결을 할 수 있다는 뜻.

0.0.0.0을 주어 서버 밖에서도 접속할 수 있게 해야 함.

```bash
vim /etc/mysql/mysql.conf.d/mysqld.cnf

# 다음과 같이 변경
# [mysqld]
# port = 3306
# bind-address = 0.0.0.0

service mysql restart
```

# 이미지 만들기

서버 세팅이 끝났습니다.

이 상태에서 이미지 생성하면 됩니다.

자세한 내용은 Sandbox 서버 & 이미지 만들기 페이지를 참고하세요.