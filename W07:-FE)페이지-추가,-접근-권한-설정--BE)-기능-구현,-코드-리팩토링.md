# FE) 7주차 활동 사항
## 1. 로그인 페이지 접근 제어
* 로그인 된 사용자는 `/login` 경로로 접속 시, `/main` 페이지로 리다이렉션
* localStorage 에 저장된 유저의 토큰 유효성 검사 후, 리다이렉션 진행

![image](https://github.com/user-attachments/assets/341c3180-35f2-4f35-af8c-a3e4a029f47d)

## 2. 회원 탈퇴 복원 페이지 추가
* 탈퇴한 회원이 다시 회원가입 페이지에 접근할 시, 아래의 문구를 클릭
* 복구 전용 api 를 이용하여 유저의 전화번호 인증을 통해 3일 이내 복원 가능

![image](https://github.com/user-attachments/assets/0c852d2f-2578-43b4-9b3e-455fc692e9e3)

## 3. 매칭 페이지 API 연동 데이터 렌더링 구현
* 1:1 매칭 및 2:2 매칭 페이지에서 백엔드 API 연동
* 응답받은 유저 데이터를 리스트 형태로 저장
* 매칭된 유저들의 닉네임을 페이지에 표시하도록 렌더링 처리 
<img width="392" alt="10 44 23" src="https://github.com/user-attachments/assets/0376647b-7ece-4f44-b532-00946c557032" />


## 4.폰트 적용 방식 변경 (module.css → global.css)
* 일부 페이지에서 첫 방문 시 폰트가 적용되지 않는 문제 발생
* font-face 선언이 CSS module에서 제대로 작동하지 않는 이슈로 인해 global.css로 통합 적용
* 브라우저 캐싱 및 스타일 우선순위 문제 해결을 위한 구조 개선

## 5. 매칭 상태에 따른 접근 제어 처리
* 이미 매칭된 사용자 혹은 매칭 진행 중인 사용자가 다시 매칭 버튼 클릭 시, 뒤로가기 처리
* next.js의 기능 중 하나인 useRouter(), router.back()을 활용하여 불필요한 매칭 요청 방지
<img width="444" alt="대기등록이 완료됐습니다!" src="https://github.com/user-attachments/assets/57db3997-820a-4be7-8c89-6d0360faa34d" />
<img width="447" alt="이미 매칭이 진행중입니다" src="https://github.com/user-attachments/assets/210de990-754f-4a1e-8543-0bf7b89661e8" />
<img width="446" alt="매칭상대가 없어요!" src="https://github.com/user-attachments/assets/478615c1-653f-4e6c-a74d-4145dec16665" />
<img width="455" alt="사용자를 찾을 수 없습니다" src="https://github.com/user-attachments/assets/1b37fcec-3194-4df8-9e03-b140a6802963" />

## 6. 공통 헤더 레이아웃 수정
* 헤더와 본문 콘텐츠가 겹치는 UI 문제 수정
* 공통 레이아웃 상에서 헤더의 정렬 및 배치 방식 개선
<img width="250" alt="헤더문제" src="https://github.com/user-attachments/assets/3b28795c-4a1d-4a0e-b31f-34cf3d133df9" />
<img width="250" alt="10 25 17" src="https://github.com/user-attachments/assets/0882cbd0-9bfb-4bc4-b8d7-6fba520b615c" />
<img width="250" alt="10 25 29" src="https://github.com/user-attachments/assets/df328c01-4317-4b33-9f6b-9e4fcc7c26f4" />




# BE) 7주차 활동 사항
## 1. 매칭 취소 기능
**✅ 매칭 대기 중인 사용자(status: PENDING)가 매칭 취소를 시도** <br>
**➡️ Redis 대기열에서 삭제** <br>
**➡️ DB에서 status: null, matchingType: null로 되돌림!**

<img width="865" alt="image" src="https://github.com/user-attachments/assets/04fab78a-bf32-4ea5-a440-a66fb271eebf" />




## 매칭 기능 플로우 차트
<img width="1003" alt="image" src="https://github.com/user-attachments/assets/8572b98e-5eda-42da-a952-763d52dc5ef9" />



## 3. 예외 처리
### 3.1 매칭 조회 예외 처리

⬇️ 매칭 대기 중인 사용자 ⬇️


<img width="786" alt="image" src="https://github.com/user-attachments/assets/e7f4950b-afbc-494e-821d-ad4557ec3737" />

<br><br>⬇️ 매칭 시도하지 않은 사용자 ⬇️


<img width="636" alt="image" src="https://github.com/user-attachments/assets/c1bfbe76-0442-4cea-af2a-72c55843babe" />

