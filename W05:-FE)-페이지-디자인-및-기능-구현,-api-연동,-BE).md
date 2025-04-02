# 프론트 임시 배포 주소
* [프론트 임시 배포 vercel 주소](https://hanmo-front-git-lee-leegyeonghwans-projects.vercel.app/landing)

# 백엔드 swagger 주소
* [hanmo-swagger](https://hanmo.store/api/swagger-ui/index.html#/)

# 회원가입, 로그인, 회원탈퇴
![image](https://github.com/user-attachments/assets/3f9d9fb5-7c98-4c92-a244-600acb229e48)
* 모든 페이지에 유효성 검사를 적용하여 유효 값이 아닌 경우 경고 알림 표시
* Toast 기능을 통해 화면 하단에 버튼을 클릭 시, 진행 결과 표시

# 랜딩페이지, 메인페이지, 매칭선택페이지, 별명 생성 페이지 
![image](https://github.com/user-attachments/assets/dd263b20-9c1c-4e01-87bc-a68bb75bdbbe)
* temptoken을 헤더에 포함하여 인증된 사용자만 API를 호출할 수 있도록 처리
* localStorage를 활용하여 닉네임을 저장
* 프로필 조회 api 활용하여 사용자 닉네임 호출
* 별명 변경 api 활용(axios.put)하여 사용자 닉네임 변경 (변경 후 바로 화면에 반영 안되는 오류가 있어 수정중입니다.) 

### 추가사항
* module.css 를 사용하여 스타일링 적용
* Next.js의 Link, Image 등의 컴포넌트를 활용하여 최적화된 네비게이션 및 이미지 처리


# 시연 영상
* 직접 보여드릴게요 😁

***

## 매칭 기능 구현 중 에러 발생


<img width="1353" alt="image" src="https://github.com/user-attachments/assets/8635d428-3e31-4efb-ac0d-4f965488a466" />

**🚨 RedisWaitingRepository가 Bean으로 등록되지 않는 에러 발생 ‼️**<br><br>

[RedisWaitingRepository Class] <br>

    private final RedisTemplate<String, UserEntity> redisTemplate;



[RedisWaitingRepository Class]

    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory 
    connectionFactory) {
         // 코드
       }

**=> 타입 불일치 문제!** <br>

    public RedisTemplate<String, UserEntity> 
    redisUserTemplate(RedisConnectionFactory connectionFactory) {
        // 코드
      }


타입에 맞게 추가하여 에러 해결!! 👍