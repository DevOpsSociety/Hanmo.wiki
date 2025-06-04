# 페이지 흐름 정리
<img width="936" alt="image" src="https://github.com/user-attachments/assets/87e2a801-4da9-45f3-ae4c-36422f86f1be" />

# FE) 14주차 활동 사항

## 신고 모달 컴포넌트 추가

- 페이지마다 신고 내용 작성 가능한 모달 컴포넌트 추가
- 신고 내용 작성 후 제출 버튼 클릭 시,
- 작성자 닉네임, 작성 내용, 신고 내용을 백엔드 측으로 전송
- 페이지 별로 뒷 배경 색상이 다르게 보이는 현상 존재(추후 수정 예정)

![image](https://github.com/user-attachments/assets/86da39a0-f673-45ea-ab70-5413323956d4)
![image](https://github.com/user-attachments/assets/cd1f9303-b530-4379-9aff-aa264ed46cf6)


## 채팅 페이지 퍼블리싱 
- 상단 헤더 부분에 채팅방 유효 시간 표기(최대 유효 시간 : 24시간)
- 해당 페이지 입장 시, 스크롤 바가 자동으로 맨 아래로 이동


![image](https://github.com/user-attachments/assets/cd1660d2-548f-4e05-b3a7-b65816b20b05)


## PWA 기능 추가
- PWA(Progressive Web Apps) 
- 모바일 기기에서 네이티브 앱과 같은 경험을 제공하는 웹 
- 대표적인 예시로 인프런에서 PWA 기능을 도입하여 사용 중
- 전체 화면을 이용하므로, 사용자에 더 나은 UX 제공
- 코드 수정 후, 앱 재배포 불필요 -> 앱스토어 배포 심사 없이 즉시 배포/재배포 가능


![image](https://github.com/user-attachments/assets/f75a98a9-bb0d-4dbf-bfdc-a9804b728a44)


## 매칭선택 페이지 상세설정 추가 및 버튼 이미지 변경

<img width="200" alt="스크린샷 2025-06-03 오후 9 54 23" src="https://github.com/user-attachments/assets/d9991e97-e742-4eae-bd3d-0bcd4f634e48" />

<img width="200" alt="스크린샷 2025-06-03 오후 10 37 34" src="https://github.com/user-attachments/assets/a84718c7-c386-4e82-9cf5-6b7992207fce" />

<img width="200" alt="스크린샷 2025-06-03 오후 10 37 51" src="https://github.com/user-attachments/assets/2fb6ed6a-1d19-467f-932a-2fe9263a0607" />

<img width="200" alt="스크린샷 2025-06-03 오후 10 38 07" src="https://github.com/user-attachments/assets/6b8b03d6-4f27-4392-84e3-5136cfcb39f5" />


## 메인페이지 광고용 carousel 추가 
<img width="250" alt="스크린샷 2025-06-04 오전 10 30 50" src="https://github.com/user-attachments/assets/a8f97d83-0c7e-4250-b382-19e324f5cbfa" />


<img width="250" alt="스크린샷 2025-06-04 오전 10 31 01" src="https://github.com/user-attachments/assets/19ba26bb-289f-4b76-bcee-b2b208c67588" />

## 다음 주까지 계획
- 신고 api, 채팅 페이지 서버 연동
- 랜딩, 매칭 결과 페이지 디자인 수정




# BE) 14주차 활동 사항
## 학번 선호 기능 구현
* redis에 본인 학번 연도 4자리, 선호 학번 연도 4자리 저장
<img width="500" alt="image" src="https://github.com/user-attachments/assets/816a998e-bf9f-4790-bbc7-a9463658a2f9" />

<br>
<img width="700" alt="image" src="https://github.com/user-attachments/assets/ce78ab98-3e87-43d9-b1b6-f669f19cc848" />

<br>

### ✅ 매칭 상대 필터링 과정**
1. 기본 필터(자기 자신 제외, 학과 및 성별 고려, 상태 PENDING) 
2. MBTI 선호 필터
3. 학번 선호 필터


### ➡️ 학번(연도) 단일 선호 필터 (filterByStudentYear)

* 사용자가 선택한 선호 학번(myPreferredStudentYear)을 기준으로, 학번 차이가 ±1 이내인 후보만 필터링
* myPreferredStudentYear가 null이거나 2018보다 작으면 → “선호 없음”으로 간주 → 모든 후보 통과
* 그 외에는 candidate.getStudentYear()를 꺼내서 (candidateYear >= myPreferred -1) && (candidateYear <= myPreferred +1)인 경우만 통과


### ➡️ 학번 상호 선호 필터 (filterByMutualStudentYear)

* 상호로 학번 선호를 만족하는 후보만 남김
* 1차 필터: filterByStudentYear(myPreferredStudentYear, candidates) → “내가 선호하는 학번 범위”에 들어오는 후보만 남김
* 2차 필터: 남은 후보들 중에서, 각 후보가 가진 candidate.getPreferredStudentYear()를 꺼내서
* 후보가 “선호 학번을 지정하지 않았다면(null)” → 통과
* 후보가 지정한 학번(theirPreferredYear)이 null이 아니면, 내 학번(myStudentYear)이 (theirPreferredYear ±1 범위)에 들어오는지 검사 → 만족 시 통과

### 채팅 구현

* 백엔드 채팅 구현
![image](https://github.com/user-attachments/assets/4a548942-bc2c-4d68-8098-f14a08f70731)

## 한모 채팅 기능 정리

- 매칭이 완료되면 **즉시 채팅방을 생성**한다.  
- 채팅방은 **24 시간(1 일)** 동안만 유지된다.  
- 그 기간 안에 사용자가 **외부 연락 수단(인스타·카톡 등)을 교환**하도록 유도한다.  

---

### 1. 전체 흐름
1. **매칭 서비스**  
   - `match()` 성공 시 `MatchEvent` 발행  
2. **채팅 서비스**  
   - `MatchEventListener`가 **ChatRoom** 생성 후 Redis에 TTL 24 h 저장  
3. **클라이언트 접속**  
   - `/ws-chat` WebSocket(STOMP) 연결  
   - Handshake 단계에서 **JWT** 검증 → 방 참가 권한 확인  
   - 구독: `/topic/room.{roomId}`  
   - 송신: `/app/room.{roomId}`  
4. **메시지 전송**  
   - 서버가 Redis Pub/Sub에 발행  
   - 모든 인스턴스가 수신 후 구독자에게 브로드캐스트  
5. **만료 처리**  
   - Redis TTL 만료 시 `keyevent@* :expired` 이벤트 발생  
   - `RoomExpiredListener`가 종료 알림 전송 후 클라이언트 연결 종료 유도  
   - 자정 크론으로 매칭 데이터 초기화  

---

### 2. 세부 설계 포인트
- **1:1·2:2 구분**은 `memberIds` 길이로 판단  
- **재접속**: TTL 내 방 존재 시 최근 N개 메시지 로드  
- 24 h 한정 방이므로 **무한스크롤 미구현**  
- 다중 인스턴스 간 **Redis Pub/Sub**로 메시지 동기화  
- 예외  
  - 방 없음 → `CHAT_ROOM_NOT_FOUND`  
  - 권한 없음·기간 만료 → `CHAT_ROOM_EXPIRED`  

---

### 3. 구현 시 체크리스트
- 매칭 로직이 **`roomId`(UUID)** 반환하도록 수정  
- Redis 설정: `notify-keyspace-events Ex` 활성화  
- WebSocket 메시지 크기 **4 KB 이하** 제한  
- 모든 타임스탬프는 **서버 UTC** 기준 저장  
- 종료 시간 표기  

