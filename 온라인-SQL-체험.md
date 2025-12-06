버전
<img width="640" height="174" alt="화면 캡처 2025-12-06 220000" src="https://github.com/user-attachments/assets/43b2148c-716a-4e07-8dbc-7d8ba9b13f2a" />
a1
<img width="2826" height="1526" alt="화면 캡처 2025-12-06 220816 png a1" src="https://github.com/user-attachments/assets/bba785d9-b4f6-40a3-9c67-3f7316c3f7f5" />
a2
<img width="2794" height="1358" alt="화면 캡처 2025-12-06 220903 a2" src="https://github.com/user-attachments/assets/b5ca78a8-eb0e-4f0d-8d91-842c1f73903d" />
b1
<img width="2862" height="1440" alt="화면 캡처 2025-12-06 221032 b1" src="https://github.com/user-attachments/assets/811b7bec-52bb-4f8e-9d7a-4f1f846b23ca" />
b2 
<img width="2786" height="1408" alt="화면 캡처 2025-12-06 222556 b2" src="https://github.com/user-attachments/assets/7d93e046-5ffe-4990-baac-913eef22ff55" />
b3
<img width="2788" height="1300" alt="화면 캡처 2025-12-06 222721 b3" src="https://github.com/user-attachments/assets/ff21a039-3a26-4721-8b9d-41d974ea1fbf" />
b4
<img width="2748" height="1290" alt="화면 캡처 2025-12-06 222811 b4" src="https://github.com/user-attachments/assets/07d1a2bd-a7c0-471c-bdf2-326a930b75cf" />


## 관계스키마와 속성
관계 스키마(Relation Schema) : 테이블 전체의 구조를 정의하는 설계도, 테이블 이름, 속성 이름, 데이터 타입, 제약 조건 등을 포함
속성: 속성은 관계 스키마를 이루는 개별적인 **열(column)**로, 테이블 안에서 각각의 데이터가 어떤 종류와 의미를 가지는바를 나타낸다.

## DROP 와 DELETE
DROP
테이블 자체를 통째로 삭제
구조 + 데이터 모두 사라짐
복구 불가 (특히 SQLite, MySQL)

DELETE
테이블 안의 데이터(행, 튜플)만 삭제
테이블 구조는 그대로 남아 있음
되돌릴 수도 있음(트랜잭션/ROLLBACK 가능)

