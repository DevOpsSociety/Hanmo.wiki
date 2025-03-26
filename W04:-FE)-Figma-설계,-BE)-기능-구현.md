# Figma 설계
✔️ **피그마 주소:** https://www.figma.com/design/coLvBC7Iqj5uJgUjZAOUcY/%ED%95%9C%EB%AA%A8?node-id=0-1&p=f&t=9r375kUlWQvtUMaY-0 <br /><br /><br />
![image](https://github.com/user-attachments/assets/6e022090-84db-44c2-bfa2-5e1699de90df)
![image](https://github.com/user-attachments/assets/69fc90ec-abf0-46fd-9bd7-f3950a25ce83)
![image](https://github.com/user-attachments/assets/37b5c6b7-d6df-4d54-bbe2-ead14c85d858)

✔️ **UI 주요 요소**<br>
* 매칭 신청 버튼: 1:1 또는 2:2 매칭을 신청할 수 있음

* 대기 상태 표시: "매칭 대기 중…" (로딩 애니메이션 추가 가능)

* 매칭 결과 표시: 상대방 닉네임, 인스타그램 ID 등 정보 표시

* 취소 버튼: 매칭 대기 중 취소 가능


<br>

✔️ **폰트** : yoon 초록우산어린이 만세, NEXON Lv1 (무료폰트)

![image](https://github.com/user-attachments/assets/acbfb164-cb4f-4808-b2c3-045038c688e6) <br /><br>


✔️ **메인컬러** : #04447c <br />
서브컬러 : #203546 / #135fa0 / #5095d2 / #9eccf3 / #203546 / #000000 <br />
* ☑️ 한세대학교 주 색상을 활용했습니다. <br><br>

![image](https://github.com/user-attachments/assets/e9afdb2a-9f44-42cb-81ba-9dd7a254a0d2) <br /><br>


✔️ **대표캐릭터** : (이름미정) <br />
컨셉: 두부 <br />
⬇️ 초안 <br />
![image](https://github.com/user-attachments/assets/b13186dd-9af7-4692-a0b3-b833bc24ee37) <br />
☑️ 변경된 이유 : 너무 단순하게 느껴져 좀 더 개성과 디테일을 추가하여 성의있게 보이도록 수정 <br />

⬇️ 수정된 캐릭터 변경안 <br />
![image](https://github.com/user-attachments/assets/a73cd150-2df0-4222-9428-798bcb1e04f3) <br />
* **두부**컨셉에 더욱 부합하도록 캐릭터를 변경하였으며, **다양한 표정을 추가**하여 활용할 예정입니다. <br />
* 캐릭터의 **색상**과 **디테일요소**는 아직 수정중에 있습니다. <br />

## Server구성도 초안
![image](https://github.com/user-attachments/assets/baee50db-7995-4a7f-ac4c-e6fb01a97572)

## 1. 회원가입 기능

- **SMS 인증 검증 (RedisSmsRepository)**
  - 클라이언트가 입력한 전화번호와 SMS 인증 코드를 확인
  - Redis에 저장된 **인증 플래그**를 통해 SMS 인증 완료 여부를 검증
    - 인증 플래그는 `PREFIX_SMS_KEY`와 `VERIFIED_SUFFIX`를 사용하여 관리

- **사용자 등록 및 닉네임 설정**
  - 요청 DTO를 기반으로 `UserEntity` 생성
  - 중복 없는 랜덤 닉네임을 부여
  - **유효한 임시 토큰이 있는 경우에만** 회원가입 시 닉네임 1회 변경 가능

- **임시 토큰 발급 및 저장 (RedisTempRepository)**
  - UUID를 사용하여 임시 토큰(TempToken) 생성
  - 생성된 임시 토큰을 전화번호와 매핑하여 Redis에 저장
    - 저장 시, `TEMP_TOKEN_PREFIX`와 `TEMP_TOKEN_LOOKUP_PREFIX`를 사용
    - TTL은 5분으로 설정

- **최종 처리**
  - SMS 인증 완료 후, RedisSmsRepository를 통해 인증 플래그 삭제
  - 사용자 정보를 데이터베이스에 저장
  - 임시 토큰을 포함한 응답 DTO를 클라이언트에게 반환
    - 응답 시, 임시 토큰은 응답 헤더나 응답 본문에 포함 가능

## 2. 로그인 / 회원 삭제 기능

- **간편 로그인 (전화번호 + 학번 제공)**
  - 클라이언트가 전화번호와 학번을 함께 제출하면 간편 로그인 진행
  - 로그인 성공 시, 로그인 토큰을 발급 (TTL 1시간)
    - 로그인 토큰도 Redis나 JWT 등으로 관리할 수 있음

- **회원 삭제 (전화번호만 제공)**
  - 클라이언트가 전화번호만 제출하는 경우, 해당 전화번호를 가진 회원 계정을 삭제
  - 회원 삭제 시, 해당 사용자가 작성한 게시글 등 관련 데이터도 함께 삭제 처리


## Redis 활용 정리

- **RedisSmsRepository**
  - SMS 인증 코드 생성: `SMS_CODE_PREFIX + code` 키 사용, TTL 5분
  - SMS 인증 플래그 관리: `PREFIX_SMS_KEY`와 `VERIFIED_SUFFIX` 사용, TTL 5분
  - 인증 완료 후, 인증 플래그 삭제

- **RedisTempRepository**
  - 임시 토큰(TempToken) 관리
  - 전화번호와 임시 토큰을 매핑하여 저장
    - 전화번호 키: `TEMP_TOKEN_PREFIX + phoneNumber`
    - 토큰 조회 키: `TEMP_TOKEN_LOOKUP_PREFIX + token`
  - TTL은 5분으로 설정

# 댓글(게시물) 기능 구현
댓글 기능은 개발자에게 한 마디, 과팅 리뷰 등 자유롭게 작성하는 서비스 이다.

1️⃣ 게시글 작성<br>
로그인으로 인증된 사용자가 맞는지 토큰 값을 검증하고 게시글에 내용 작성

* creatPost() 게시글 작성

2️⃣ 게시글 조회<br>
사용자가 게시글 페이지에 들어가게되면 최신순으로 정렬하여 한 페이지당 5개의 게시글을 보여준다.

* getPosts() 게시글 최신순 조회 (페이지 네이션)

3️⃣ 게시글 수정<br>
게시글을 수정할 때 게시글의 사용자가 맞는지 토큰을 검증하고 게시글 내용 수정

* updatePost() 게시글 수정

4️⃣ 게시글 삭제<br>
게시글을 삭제할 때 게시글의 사용자가 맞는지 토큰을 검증하고 게시글 삭제
사용자가 탈퇴한다면 그 사용자가 작성한 게시글도 다 삭제 처리 됨.

* deletePost() 게시글 삭제

# 매칭 기능 구현
✅ 매칭 서비스는 동성 1:1 및 이성 2:2 매칭을 지원하며, Redis를 활용한 대기열 관리와 DB 저장을 통해 매칭을 진행함
<br><br>

1️⃣ 매칭 대기 등록<br>
사용자가 매칭을 신청하면, 해당 유저 정보를 Redis에 저장하고 userStatus를 "PENDING"으로 설정합니다.
* waitingOneToOneMatching(): 1:1 매칭 대기열 등록

* waitingTwoToTwoMatching(): 2:2 매칭 대기열 등록
<br>

2️⃣ 매칭 그룹 생성<br>
대기 중인 유저가 조건을 충족하면, 해당 유저들을 MatchingGroup DB에 저장하고 groupStatus를 "PENDING"으로 설정

* addUserToWaitingGroup(): 대기 유저를 매칭 그룹에 추가
<br>

3️⃣ 매칭 실행<br>
Redis에서 매칭 조건을 충족하는 유저들을 조회하고, 매칭 그룹을 생성한 후 userStatus와 groupStatus를 "MATCHED"로 업데이트

* matchSameGenderOneToOne(): 동성 1:1 매칭

* matchOppositeGenderTwoToTwo(): 이성 간 2:2 매칭 
<br>

4️⃣ 매칭 완료 처리<br>
매칭이 성사되면, 매칭된 유저 정보를 Redis에서 제거하고 DB를 업데이트

* getOneToOneMatchingResponse(): 1:1 매칭 완료 처리

* getTwoToTwoMatchingGroup(): 2:2 매칭 완료 처리
<br>

5️⃣ 매칭 그룹 유지 및 삭제<br>
매칭이 완료된 그룹은 일정 시간이 지나면 DB에서 삭제

<br>

☑️ 관련 Repository
* RedisWaitingRepository: Redis 대기열 관리

* MatchingGroupRepository, MatchingGroupCustomRepository: query dsl을 통해 조건에 맞춰 매칭 그룹 DB 관리

<br>

☑️ 추가 보완 사항
* 이성 2:2 매칭 시, 동성끼리는 같은 학과 가능 + 이성끼리는 다른 학과
* 학과 고려해서 로직을 짤 것!
