## 💥 문제
- Docker로 데이터베이스를 실행하려는데 오류 발생과 함께 정상적으로 작동하지 않았다.
- 오류 내용 : `Cannot start Docker Compose application. Reason: compose [start] exit status 1. Container tasty-track-mysql Starting Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:3306 -> 0.0.0.0:0: listen tcp 0.0.0.0:3306: bind: Only one usage of each socket address (protocol/network address/port) is normally permitted.` <br><br>
  <img src="https://github.com/user-attachments/assets/63f2d01f-67db-44f2-a2d0-dcd59eaab72c" width="70%">

<br>

## ❓ 원인
- 설정한 3306 **포트번호가 이미 사용중**이어서 발생한 오류였다.

<br>

## 💡 해결
- 3306 포트번호를 **사용중인 자원을 종료**하고, 도커를 **재실행**했다.
이후 Docker 기반의 MySQL 데이터베이스가 정상적으로 실행되었다.
- <details>
  <summary>해결 과정</summary><br>
    <ul>
      <li>
        <div>
          <p>PowerShell 관리자 모드로 실행 후 명령어 입력</p>
          <p>1. <b>netstat -ano | findstr :3306</b> (3306 포트번호 사용중인 자원 조회)</p>
          <p>2. <b>taskkill /f /pid {사용중인 번호}</b> (3306 포트번호 사용하고 있는 자원 종료)</p>
          <p>3. <b>docker-compose -f docker-compose.yml up</b> (도커를 실행하는 명령어)</p>
          <div style="flex justify-content-center">
            <img src="https://github.com/user-attachments/assets/848f9229-637c-4671-b5c2-4b9c2075d244" width="60%">
            <img src="https://github.com/user-attachments/assets/ce3ff917-ccc2-406a-835a-8aee346ef05b" width="60%">
          </div>
        </div>
      </li><br>
  </details>

<br>