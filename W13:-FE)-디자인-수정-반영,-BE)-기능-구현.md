# FE) 13주차 활동 사항
## 디자이너분과 협의 후 일부 페이지 디자인 수정 진행중
## 변경된 디자인 수정 반영 완료

### 회원가입 페이지
![스크린샷 2025-05-27 135555](https://github.com/user-attachments/assets/8c5f8fd0-d284-4806-85a6-90019d99cff0)
![스크린샷 2025-05-27 135618](https://github.com/user-attachments/assets/b7d60ff6-fce9-48fa-8a4f-c68a2939b8b5)

<hr>

### 로그인 페이지
![스크린샷 2025-05-27 135607](https://github.com/user-attachments/assets/ac987f36-428e-4b8e-a043-86f347938e37)

<hr>

### 랜덤 별명 생성 페이지

- 랜덤 별명 생성 페이지 총 2개
- 기존 페이지 중 두 번째 페이지만 수정 완료
- 첫 번째 페이지 약 90% 디자인 반영 중
- 아직 dev 브렌치 푸쉬 완료

- nickname(첫번째 별명) 페이지 (반응형 구현 완료, ipone 12 pro, ipone se, ipone 14 pro max 순서)
<br />
<img
  src="https://github.com/user-attachments/assets/1976c34b-9c6d-4f52-a05b-ab1b453299f5"
  width="200"
  style="width:auto;"
  alt="설명"
/>
<img
  src="https://github.com/user-attachments/assets/66be7f96-9198-4506-a7ab-c370a5583a95"
  width="200"
  style="width:auto;"
  alt="설명"
/>
<img
  src="https://github.com/user-attachments/assets/9fb7604f-83b5-4869-a4b1-18abf2f9256c"
  width="200"
  style="width:auto;"
  alt="설명"
/>

- changeNickname 페이지 (ipone 14 pro max,ipone se 순서)
<br />
<img
  src="https://github.com/user-attachments/assets/301855d6-1b2d-4a14-a8e1-b2ac56a55c4a"
  width="200"
  style="width:auto;"
  alt="iponese"
/>
<img
  src="https://github.com/user-attachments/assets/bd91315a-f915-4827-a7b5-0227423b8b19"
  width="200"
  alt="ipone14promax"
/>

# BE) 13주차 활동 사항
## 기능 구현

### 매칭 성사 시, 메시지 전송
<img width="850" alt="image" src="https://github.com/user-attachments/assets/e528b65c-c85f-42d9-ad98-53ceeb364451" />

<br>



### MBTI 선호


| 단계 | 설명 |
|------|------|
| 1. 사용자 정보 준비 | - 임시 토큰으로 사용자 인증<br>- 사용자 정보 추출 (성별, 학과, MBTI, 선호 MBTI) |
| 2. Redis 대기열 필터링 | - 자기 자신 제외<br>- 상태가 `PENDING`인 유저만<br>- 이성은 다른 학과일 때만 허용 |
| 3. 성별 분리 | - 동성 리스트 생성<br>- 이성 리스트 생성 |
| 4. 이성 MBTI 필터링 | - 나의 선호 MBTI 조건에 맞는 이성만 필터링<br>- 상호 선호 조건 만족하는 경우만 유효 |
| 5. 유효한 동성 유저 필터링 | - 이성과의 매칭 조건을 충족하는 동성 유저만 필터링<br>- 예: 내가 고른 이성과 MBTI가 맞는 동성만 남김 |
| 6. 매칭 가능 여부 체크 | - 동성 유저 ≥ 1명<br>- 이성 유저 ≥ 2명 |
| 7. 동성 1명 랜덤 선택 + 이성 재필터링 | - 동성 유저 1명 무작위 선택<br>- 그 동성 기준으로 이성 유저도 다시 MBTI 조건 필터링 |
| 8. 최종 매칭 | - 이성 리스트를 섞고 2명 선택<br>- 동성 1명 + 이성 2명 = 최종 매칭 |

## 채팅
- 매칭된 사용자끼리만 채팅 가능

## 매칭
- 매칭방은 하루(24시간) 지나면 완전히 초기화됨
- 매칭방 데이터, 대화 내용 등 모두 삭제
- 매칭 시 학번 선호도 고려

## 신고
- 사용자 신고 기능 제공


