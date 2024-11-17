# VPC

![image (5)](https://github.com/user-attachments/assets/7daba7da-21dc-4f05-9425-d5ff8d4e2060)

# 서브넷

![image (6)](https://github.com/user-attachments/assets/31235f45-8a30-4a4a-94bb-e648fa311412)

![image (7)](https://github.com/user-attachments/assets/97c1d96b-aa8d-4571-a0ef-c46025af83e5)

# 라우팅 테이블

![image (8)](https://github.com/user-attachments/assets/7683d793-d544-4585-8e43-8ce5d5eeda7d)

![image (9)](https://github.com/user-attachments/assets/fea42f5c-cd3a-407c-98f6-82d73aca00a6)

# 보안그룹

Outbound는 전부 허용

![image (10)](https://github.com/user-attachments/assets/3f9fe254-fed4-4e19-b627-82019014a570)

![image (11)](https://github.com/user-attachments/assets/31ce4f90-8ca4-49ce-9632-0a3db6de2b41)

![image (12)](https://github.com/user-attachments/assets/7bb416af-3a9a-4d8a-a9ae-7db1c2342a47)

# ACL

설정하지 않음

# 서버

sandbox proxy는 공인 IP 할당

나머지는 불필요

## Network Interface

사설 IP는 자동생성하지 말고, 다음과 같이 설정합니다.

sandbox proxy에서 sandbox와 mysql 서버에 요청 보낼 때 사용해야 합니다. (`.env`에 넣어야 함)

- sandbox proxy
    - 10.0.0.8
- sandbox
    - 10.0.1.9
- mysql
    - 10.0.1.10

## 서브넷

- sandbox proxy
    - public
- sandbox
    - private
- mysql
    - private

## 질문

- sandbox와 mysql이 private subnet에 있으면 ssh로 어떻게 접속하나요?
    - bastion host
    - SSH jump host
    - 일시적으로 공인 IP 부여 + private routing table에 IGW 추가