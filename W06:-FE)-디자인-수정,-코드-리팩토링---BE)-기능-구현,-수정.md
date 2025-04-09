# 6주차 WBS

<img src="https://github.com/user-attachments/assets/fd80179f-b28d-402c-ae36-e0e52278ce57" width="90%"> 

## 프론트 임시 배포 주소
* [프론트 vercel 주소](https://hanmo-front.vercel.app/landing)

## 백엔드 swagger 주소
* [hanmo-swagger](https://hanmo.store/api/swagger-ui/index.html#/)

## 웹/앱 작동 영상
https://github.com/user-attachments/assets/33f38fa1-ace8-4125-be11-abcb34ce6563

# FE) 6주차 활동 사항

## 1. 전반적으로 중복되는 코드 분리 

### 1.1 재사용성을 고려하지 않은 코드 분리
- 지난 주까지 기능 실행에 목적을 두고 개발을 진행하여 중복되는 코드 다수 존재.
- 유지보수 및 재사용성을 위해 중복되는 코드를 분리.
- 중복되는 스타일 속성, 여러 페이지에서 공통적으로 사용되는 에러 메시지 컴포넌트화

![image](https://github.com/user-attachments/assets/8cfcd115-1235-4629-99a3-8d9b53496aa7)

![image](https://github.com/user-attachments/assets/1afb17f6-8209-4b8e-889c-896d4d4e4f90)

- 하나의 코드 파일에 중복되는 로직과 여러 파일에서 공통적으로 적용되는 컴포넌트를 분리하여 코드의 가독성이 향상.
- 회원가입 페이지의 경우, 전체 코드의 약 20% 감소.

![스크린샷 2025-04-06 231930](https://github.com/user-attachments/assets/91d11359-2aa2-469f-bbad-389b76035736)

![스크린샷 2025-04-06 231935](https://github.com/user-attachments/assets/53270ed1-81b0-4a2a-a678-f41b3a1c0ff9)


## 2. 로그인 페이지 애니메이션 일부 적용
- Framer-Motion 일부 적용 (카카오, 토스 등 사용)

https://github.com/user-attachments/assets/d19dc90a-5c63-4543-8d0d-48de7197fa5e




## 3. 현재 사용하고 있는 라이브러리에 대한 고민
- 현재 프로젝트에 사용하고 있는 라이브러리가 적합한가?
- 전역 상태 라이브러리 : `Redux` 
- 스타일링 라이브러리 : `Tainwind css`
- 유효성 검증 라이브러리 : `react-hook-form + zod` 
- UI 피드백 라이브러리 : `Toaster`
- 애니메이션 라이브러리 : `Framer-Motion`

## 4. 디자인 일부 수정

https://github.com/user-attachments/assets/4138beb5-c8ac-43ee-abcc-af46b0984b34



## 5. 앞으로 해야할 일

### 5.1 전역 상태 관리 라이브러리 교체?
- `Redux` -> `Zustand`
- 현재 `Redux` 를 사용한 이유는 가장 많이 사용되고 관련 자료를 찾기 쉽다는 이유로 선택.
- 하지만 `Redux` 는 규모가 큰 프로젝트에 적합하고 초기 설정이나 진입 장벽이 높다는 단점 존재.
- `Zustand` 라이브러리는 사용하기 간편하고 프로젝트 성능에 미치는 영향이 매우 낮음.
- 토스, 당근마켓, 뱅크샐러드, 네이버 등 큰 기업에서도 Zustand 사용 중.

### 5.2 React-query (TanStack Query) 도입?
- 서버와 통신하여 관리가 되는 데이터를 관리하는 도구
- 로딩, 에러, 데이터 상태를 다 가지고 있어 별도로 상태 관리가 필요 X
- `REST API` 에 적합
- 클라이언트 상태 관리는 `Zustand`, 서버 데이터 상태 관리는 `React-Query` 로 분리하여 관리

### 5.3 다른 페이지 퍼블리싱 시작
- 매칭 결과 페이지 <br />
![스크린샷 2025-04-08 오후 8 48 54](https://github.com/user-attachments/assets/da2d59c4-c3b2-4681-8232-b389de99ca81)
![image](https://github.com/user-attachments/assets/a7e10953-8fe0-46ff-b122-97fd975daeb1)
<br />
좌측 14 pro max 우측 12 pro 기준.
<br />
휴대폰 크기 차이에 따른 반응형 고려하여 퍼블리싱 


### 5.4 코드 주석 추가
- 작성된 코드가 어떤 역할을 하는 코드인지 한눈에 알아볼 수 있도록 간략한 설명 주석 추가 예정

### 5.5 사용자 상태에 따른 주소 접근 제어
- 로그인 페이지의 경우, 로그인이 된 사용자는 접근이 불가능하도록 설정..






--------------------------------------------------------------


# BE) 6주차 활동 사항

## 1. 로그아웃 및 회원정보 관리

### 1.1 로그아웃 구현
- **구현 내용:** 로그아웃 기능을 구현했습니다.
- **동작 방식:**
  - `tempToken`을 보유한 상태에서 로그아웃 시도를 해야 합니다.
  - 로그아웃 시 해당 토큰을 삭제합니다.

### 1.2 회원가입 후 정보 삭제
- **구현 내용:** 회원가입 후 7일이 지난 회원의 모든 정보를 삭제하는 기능을 구현했습니다.
- **동작 방식:**
  - 매일 00:00에 실행됩니다.
  - 가입 후 7일이 경과한 사용자의 모든 정보가 삭제됩니다.

## 2. 기타 수정 사항

### 2.1 프론트엔드 배포 주소 (corsAdd)
- **설정 내용:** 프론트엔드 배포 주소에 `corsAdd`를 적용하였습니다.

### 2.2 학과 Enum 수정
- **수정 전:** `컴퓨터공학과`
- **수정 후:** `컴공`
- **변경 이유:** 닉네임 길이가 너무 길어 줄바꿈 되는 문제를 해결하기 위해 줄임말을 사용하게 되었습니다.

<img src="https://github.com/user-attachments/assets/e67a900f-d2a5-4ae5-a67e-19426734d9c6" width ="50%">

### 2.3 닉네임 변경 기능 개선
- **문제점:** 닉네임 변경 시 임시 토큰을 바로 삭제하면, 다음 페이지에서 닉네임을 불러올 수 없는 문제가 발생하였습니다.
- **대응 조치:**
  - 임시 토큰 삭제 코드를 주석 처리하였습니다.
  - 대신, `nickname_changed`라는 Boolean 타입의 컬럼을 추가하여
    - 0과 1로 상태를 관리합니다.
    - 상태가 1(변경 완료)인 경우에는 닉네임을 다시 변경할 수 없도록 처리하였습니다.


### 2.4 매칭 기능 코드 구조 개선 및 리팩토링 
* RedisUserDTO 클래스 생성

**⬇️ 기존 코드 ⬇️**


<img width="730" alt="image" src="https://github.com/user-attachments/assets/2899fe22-2d08-4f31-9df0-06273eb04988" />
<br><br>

* UserEntity가 여러 계층에 노출됨 (Controller, Service, Redis)
* 컨트롤러와 서비스는 같은 애플리케이션의 내부 계층이기 때문에 Entity를 그대로 넘겨도 문제 없이 작동하긴 함
* UserEntity의 구조를 바꿔야 할 일이 생기면 전체 흐름에 영향을 줌 (Controller, Service, Redis 등 다 수정해야 함)

<br><br>
**⬇️ 변경된 코드 ⬇️**


<img width="852" alt="image" src="https://github.com/user-attachments/assets/8bb3da68-0080-413c-87d0-28276c0b0f3f" />
<br><br>

* 사용자 인증은 UserEntity로 처리 
* 매칭 로직은 DTO(RedisUserDto)로 처리 (Redis 저장, 매칭 대기 등은 Entity에 종속되지 않게!)
* ✅ Entity와 비즈니스 로직의 결합을 최소화, 서비스 계층의 책임을 분리 => 구조 변경이나 확장 시에도 유연하게 대응 가능!


### 2.5 매칭 대기 유저 응답 방식 수정
* 기존에는 1:1 또는 2:2 매칭 시, 매칭할 유저 수가 부족하면 400 Bad Request와 함께 "매칭할 유저 수가 충분하지 않습니다." 메시지를 응답함
* 하지만 실제로는 DB에 Pending 상태로 매칭 요청이 정상적으로 저장됨
* => DB에 요청이 정상적으로 저장되었음에도 프론트 측에서는 실패로 인식하게 됨!
* ✅ 즉시 매칭이 불가능하더라도 요청 자체는 정상 처리되었기 때문에 200 OK로 응답


<img width="932" alt="image" src="https://github.com/user-attachments/assets/2e556198-4596-4f99-bb70-9568f10d3a43" />

<img width="1002" alt="image" src="https://github.com/user-attachments/assets/132207fd-fbf4-461b-87de-526ba2e8e832" />



### 2.6 토큰 오류 수정
* TempToken이 없을 때 매칭 시도 => 400 에러와 함께 유효하지 않은 토큰 메시지


<img width="483" alt="image" src="https://github.com/user-attachments/assets/9fa2cbdb-53b4-4eee-8f74-65bff54db576" />


## 3. 매칭 기능 구현 완료

### 🔐 공통: 토큰 검증

- authValidate.validateTempToken(tempToken)을 통해 로그인 유저 인증
    - 토큰이 유효하지 않으면 → TempTokenException 발생
    - 유저가 존재하지 않으면 → NotFoundException 발생

## ✅ 1:1 매칭 흐름

### 1. waitingOneToOneMatching(RedisUserDto userDto)

- Redis와 DB에 유저 상태를 `"PENDING"`으로 저장
- 유저의 조건 검사:
    - ❌ 이미 매칭된 경우 → `USER_ALREADY_MATCHED`
    - ❌ 2:2 매칭 신청한 경우 → `MATCHING_TYPE_CONFLICT`
    - ❌ 이미 매칭 대기 중인 경우 → `MATCHING_ALREADY_IN_PROGRESS`

### 2. matchSameGenderOneToOne(String tempToken)

- Redis에서 같은 성별 & 다른 학과 & 상태 `"PENDING"`인 유저를 필터링
- 조건에 맞는 유저가 없으면 → 빈 매칭 응답 반환
- 랜덤 유저 1명과 매칭
- Redis 대기열에서 제거
- 매칭 후 그룹 생성 및 상태 `"MATCHED"`로 변경
    - ❌ DB에 해당 유저가 없으면 → `MATCHING_NOT_FOUND_EXCEPTION`
    - ❌ 상대 유저가 이미 매칭된 상태면 → `USER_ALREADY_MATCHED`

### 3. createOneToOneMatchingGroup(List<UserEntity> users)

- MatchingGroup 생성 및 유저 상태/연결 저장
- 매칭 결과 DTO로 반환

## ✅ 2:2 매칭 흐름

### 1. waitingTwoToTwoMatching(RedisUserDto userDto)

- Redis와 DB에 유저 상태를 `"PENDING"`으로 저장
- 유저의 조건 검사:
    - ❌ 이미 매칭된 경우 → `USER_ALREADY_MATCHED`
    - ❌ 1:1 매칭 신청한 경우 → `MATCHING_TYPE_CONFLICT`
    - ❌ 이미 매칭 대기 중인 경우 → `MATCHING_ALREADY_IN_PROGRESS`

### 2. matchOppositeGenderTwoToTwo(String tempToken)

- Redis에서 상태 `"PENDING"`인 유저 중 필터링:
    - 자기 제외
    - 동성: 학과 관계 없음
    - 이성: 다른 학과만 허용
- 최소 3명이 없으면 → 빈 매칭 응답 반환
- 자기 포함 4명 구성 → 랜덤하게 3명 선택
- Redis 대기열에서 제거
- 각 유저를 DB에서 조회하여 상태 `"MATCHED"`로 변경
    - ❌ 유저가 존재하지 않으면 → `NotFoundException`
    - ❌ 상태가 `PENDING`이 아니면 → `USER_ALREADY_MATCHED`

### 3. createTwoToTwoMatchingGroup(List<UserEntity> users)

- MatchingGroup 생성 및 저장
- 유저 상태 업데이트
- 매칭 결과 DTO로 반환\

## 🔍 매칭 결과 조회

### getMatchingResult(String tempToken)

- 토큰으로 유저 인증 및 유저 조회
- 해당 유저의 MatchingGroup이 없으면 → `NotFoundException`
- 같은 그룹의 유저 정보를 리스트로 반환

<img width="667" alt="image" src="https://github.com/user-attachments/assets/f3a0f4b7-04be-413b-a8a3-50bef00e8705" />




## 4. 버그 대응 및 개선 사항
### 4.1  [1:1 매칭], [2:2 매칭] 자기 자신과 매칭되는 버그 수정
* 매칭 대기자 목록에서 본인을 제외하지 않으면, 본인이 본인과 매칭되는 상황 발생 가능

✅ 해결 방법
* filteredUsers 리스트 생성 시, 자기 자신을 제외
* 매칭 대상 3명을 subList()로 먼저 선택
* 이후 본인을 따로 추가하여 총 4명 구성 => matchedDtos.add(user.toRedisUserDto())


**⬇️ 1:1 매칭 ⬇️**

<img width="820" alt="image" src="https://github.com/user-attachments/assets/95265e0c-e283-486e-a6a6-136e74d924db" />



<br><br>

**⬇️ 2:2 매칭 ⬇️**

<img width="797" alt="image" src="https://github.com/user-attachments/assets/ce2f3cb7-febe-4197-be0d-f151112f3213" />



### 4.2 [2:2 매칭] 매칭 유저 수가 충분하지 않다고 뜸
✅ 해결 방법

* filteredUsers.size() < 3 조건을 통해 대기 중인 유저가 3명 미만일 경우에 예외를 발생시키도록 함
* 매칭을 시도하기 전에 충분한 유저가 존재하는지를 체크하여, 유저 수 부족으로 인한 예외 발생을 사전에 방지
* 유저를 선택할 때 matchedDtos 리스트에 자기 자신을 먼저 추가
* 이후에 랜덤으로 3명의 유저를 선택하여 matchedDtos에 추가

![image](https://github.com/user-attachments/assets/e55682a5-e721-41d8-8ac2-ca0bd1ae833a)


## 5. 추후 개발 계획
* 채팅 기능 추가
* 선호하는 상대 선택 옵션 (MBTI, 학과 등등)
* 챗봇 추가 (학교 근처 맛집 추천, 대화 주제 추천 등)
* [예정] 사용자 신고 기능 구현
* [예정] 어드민 페이지 개발


---

# ↩️ W05: Nginx-SSL 설명 보충

### 1. 도메인 구매 (가비아)
- 가비아에서 원하는 도메인 **`hanmo.store`**를 구매합니다.


### 2. 도메인 등록 및 DNS 관리 (라우터 & Route 53)
- 구매한 도메인을 **라우터에 등록**하여 AWS **Route 53**에서 관리할 수 있도록 설정합니다.
- Route 53에서 해당 도메인의 **NS(네임서버) 레코드** 등 **DNS 레코드**를 관리합니다.
<img src ="https://github.com/user-attachments/assets/cea4a2b1-d395-42ad-a371-4fb5c56a13d0" width="80%">



### 3. SSL 인증서 발급 (ZeroSSL)
- [ZeroSSL](https://zerossl.com)에 접속해 도메인 인증서를 요청합니다.
- 인증 방식으로 **DNS 인증**을 선택합니다.
- ZeroSSL이 제공하는 **DNS 레코드**를 **Route 53**(또는 가비아 DNS 관리 도구)에 추가합니다.
- DNS 레코드가 전파되면, ZeroSSL이 도메인 소유권을 확인하고 **SSL 인증서를 발급**합니다.

<img src="https://github.com/user-attachments/assets/3f46c9d9-b561-4ab2-a6cb-dae2b85077d6" width="70%">



### 4. Nginx 컨테이너 구성 (Docker)
- **Docker 환경**에서 **Nginx 컨테이너**를 실행합니다.
- `nginx.conf` 또는 별도 사이트 설정 파일에서 다음을 설정합니다:
  - **서버 블록 설정**: 도메인을 지정하고, **HTTP(80)** 및 **HTTPS(443)** 포트 설정
  - **SSL 인증서 적용**: 발급받은 **인증서(.crt)** 와 **개인키(.key)** 파일 경로 지정
  - 필요 시 **HTTP → HTTPS 리다이렉트** 설정
<img src="https://github.com/user-attachments/assets/cf30d0d7-8d49-4b19-b77e-3f2b5435bf3b" width ="70%">



### 5. 설정 적용 및 테스트
- Nginx 설정 적용:
  - 컨테이너 내에서 Nginx를 **재시작**하거나 설정을 **reload**합니다.
- 브라우저 또는 HTTP 클라이언트를 통해 도메인(예: `https://hanmo.store`) 접속 테스트
- HTTPS 연결이 정상 작동하는지 확인합니다.

## Nginx, SSL 구성 
<img src="https://github.com/user-attachments/assets/a949e646-112f-460b-a158-881891b004a4" width="50%">

## 서버 구성도 
<img src="https://github.com/user-attachments/assets/83e7dcdb-3fab-4f88-b0a1-697e0d268cf1" width="70%">
