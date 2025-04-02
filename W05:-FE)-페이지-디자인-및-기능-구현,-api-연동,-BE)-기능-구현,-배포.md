# 개발 진행 상황 (04/02 기준)
<img width="788" alt="image" src="https://github.com/user-attachments/assets/3108f83a-ed2a-435c-8257-689b8fcdb2ce" />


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


https://github.com/user-attachments/assets/6293d86b-450c-46a5-8c46-85df926cfa03


![image](https://github.com/user-attachments/assets/2a7137f8-a054-456f-9268-1be7c6775683)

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

# Nginx, Proxy, WebHook Option (BE

## 1. SSL 인증서 및 Nginx 설정
- ZeroSSL을 이용해 SSL 인증서를 발급받아 HTTPS 연결을 구성
- Nginx를 리버스 프록시로 설정하여 외부 요청을 내부의 Jenkins 서버로 전달

## 2. Jenkins Pipeline 및 Generic Webhook Trigger 설정
- Jenkins에 Generic Webhook Trigger 플러그인을 설치하여 GitHub의 푸시 이벤트 시 자동 빌드가 트리거되도록 구성
- Pipeline은 저장소 클론, Docker 이미지 빌드, 기존 컨테이너 제거 후 새 컨테이너 실행 등의 단계를 포함

## 3. GitHub Webhook 및 API 인증 구성
- GitHub 저장소의 Webhook을 설정하여 푸시 이벤트 발생 시 JSON Payload가 Jenkins로 전달되도록 구성
- Jenkins 사용자 ID와 API 토큰을 포함한 인증 정보를 Webhook URL에 삽입하여 401 인증 오류 문제 해결

## 4. 자동 배포
- 코드 푸시 시 Jenkins Pipeline이 자동으로 실행되어 Docker를 통해 최신 이미지로 서버가 업데이트됨

## 5. 매칭 서비스 및 부가 기능 구현 완료
- 매칭 서비스의 주요 기능이 거의 완성됨 (매칭, 메시지, 한마디, 댓글 기능 등 포함)
- 개발자에게 한마디 및 댓글 기능도 모두 구현되어 완료된 상태

## 6. 이후 개발 계획
- 채팅 기능 추가
- 사용자 신고 기능 구현
- 어드민 페이지 개발
- 과팅 및 친구 만나기 후, 만남 장소 근처의 밥집 및 술집 추천 기능 개발

