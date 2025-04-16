# FE) 7주차 활동 사항
## 1. 로그인 페이지 접근 제어
* 로그인 된 사용자는 `/login` 경로로 접속 시, `/main` 페이지로 리다이렉션
* localStorage 에 저장된 유저의 토큰 유효성 검사 후, 리다이렉션 진행

![image](https://github.com/user-attachments/assets/341c3180-35f2-4f35-af8c-a3e4a029f47d)

## 2. 회원 탈퇴 복원 페이지 추가
* 탈퇴한 회원이 다시 회원가입 페이지에 접근할 시, 아래의 문구를 클릭
* 복구 전용 api 를 이용하여 유저의 전화번호 인증을 통해 3일 이내 복원 가능

![image](https://github.com/user-attachments/assets/0c852d2f-2578-43b4-9b3e-455fc692e9e3)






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

