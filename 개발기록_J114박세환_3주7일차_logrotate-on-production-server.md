# 로그 파일로 남기기

## 현재 상황

- NCP에 nestjs 웹 서버를 pm2로 배포 중
- nestjs에서 로깅 패키지로 winston을 사용 중
- 로그는 stdout으로 기록되는 중

## 문제 상황

- 배포 서버에 지속적으로 접속하여 stdout을 확인할 수 없으므로, 로그를 파일로 남겨야 함

## 방법 모색

### winston-daily-rotate-file

장점

- winston과 같이 사용하기 쉬움
- 에러 로그 별 세분화된 저장 로직을 짤 수 있음
    - e.g. error, warn, info, debug를 다른 파일에 저장하고, 형식도 달리 만들 수 있음
- winston config에 추가해주면 되기 때문에 rotate 설정 관리가 깔끔함

단점

- nestjs 서버에서 로그 파일 수정, 저장, 압축 등의 I/O 작업을 수행하므로 서버 성능을 저해하는 요소가 됨
- 로깅이 nestjs 서버에만 국한됨. 샌드박스 서버에서 로깅이 필요한 다른 프로세스를 띄우게 되면 로그를 찍고 저장해주는 별도의 로직을 추가해주어야 함.

### pm2 logrotate

장점

- pm2와 같이 사용하기 쉬움
- nestjs와 다른 프로세스에서 실행되므로 서버 성능에 영향을 덜 줌
- nestjs 서버 외에 다른 프로세스도 로그를 찍어야 한다면, pm2에서 로깅을 일원화하여 관리할 수 있음

단점

- pm2-logrotate에 대한 설정 값을 CLI로 주어야 함. 따라서, 이를 코드로 관리하려면 CLI 명령을 적은 shell script를 만들 필요가 있음.
- stdout, stderr 두 경우로만 에러를 구분할 수 있음

### 최종 선택

- winston-daily-rotate-file
- 설정 관리가 편하고 커스텀이 용이함
- 성능 향상이 필요할 때, 다른 프로세스에서 로깅을 추가해주어야 할 때 pm2-logrotate로 migration을 생각해볼 수 있음

## 시행착오

- log에 ANSI 제어문자 등장
    - winston transport 옵션에서 colors를 false로 두어 해결
    
    ![image (2)](https://github.com/user-attachments/assets/de46a898-33c5-4786-98b4-2cb694dfadcc)
    
- HTTP Request 로그 남기기
    - LoggingMiddleware 등록
    - https://docs.nestjs.com/middleware 참고
    
    ![image (3)](https://github.com/user-attachments/assets/7cb38728-470f-4dd0-a24e-a0d06a22926f)
    

## 결과

- 배포 환경에서 로그가 파일로 남는다!