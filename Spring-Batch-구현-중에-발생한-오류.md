## 💥 문제
- BATCH를 실행하려는데 오류 발생과 함께 배치 작업이 실패했다.
- 오류 내용 : `Table 'xxx.BATCH_JOB_INSTANCE' doesn't exist` <br><br>
  <img src="https://github.com/user-attachments/assets/dbe88300-c1e5-4e70-8e8b-93f1aaaa7be1" width="70%">

<br>

<br>

## ❓ 원인
- BATCH를 실행시키기 위해서는 **Spring Batch 정보를 저장하는 몇가지 테이블이 필요**하다. 원래는 application.yml에 `spring.batch.jdbc.initalize-schema=always` 설정을 추가하면
자동으로 BATCH 테이블이 생성되었는데, **Spring Boot 3.X 버전부터는 자동으로 생성되지 않는다.**

<br>

## 💡 해결
- SpringBatch 라이브러리 내에 있는 **schema-[데이터 타입].sql**을 실행해서 Batch 관련 테이블을 수동으로 생성했다.
생성 후, 배치 작업이 정상적으로 실행되고 데이터베이스에 데이터 생성까지 완료되었다.
- <details>
  <summary>해결 과정</summary><br>
    <ul>
      <li>
        <div>
          <p>Batch 관련 테이블 수동 생성</p>
          <div style="flex justify-content-center">
            <img src="https://github.com/user-attachments/assets/fce44fbb-af28-45c6-9642-eebd3c6951c8" width="40%">
            <img src="https://github.com/user-attachments/assets/f2acfb9e-5951-4a33-ba48-dbdde912a9ab" width="40%">
          </div>
        </div>
      </li><br>
      <li>
        <div>
          <p>배치 작업 완료 결과</p>
          <img src="https://github.com/user-attachments/assets/a116dbe7-3a13-4ea1-9a31-f628f92ddff5" width="70%">
        </div>
      </li><br>
    </ul>
  </details>

<br>