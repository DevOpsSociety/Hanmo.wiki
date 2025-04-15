# FE) 7주차 활동 사항


# BE) 7주차 활동 사항
## 1. 매칭 취소 기능
**✅ 매칭 대기 중인 사용자(status: PENDING)가 매칭 취소를 시도** <br>
**➡️ Redis 대기열에서 삭제** <br>
**➡️ DB에서 status: null, matchingType: null로 되돌림!**

<img width="865" alt="image" src="https://github.com/user-attachments/assets/04fab78a-bf32-4ea5-a440-a66fb271eebf" />




## 매칭 기능
<img width="570" alt="image" src="https://github.com/user-attachments/assets/18c01f79-fb7f-40a2-b222-1f1393459856" />



## 3. 예외 처리
### 3.1 매칭 조회 예외 처리

⬇️ 매칭 대기 중인 사용자 ⬇️


<img width="786" alt="image" src="https://github.com/user-attachments/assets/e7f4950b-afbc-494e-821d-ad4557ec3737" />

<br><br>⬇️ 매칭 시도하지 않은 사용자 ⬇️


<img width="636" alt="image" src="https://github.com/user-attachments/assets/c1bfbe76-0442-4cea-af2a-72c55843babe" />

