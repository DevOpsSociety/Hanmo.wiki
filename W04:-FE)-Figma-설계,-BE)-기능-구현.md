# Figma 설계

# 회원가입 기능 구현

# 댓글(게시물) 기능 구현

# 매칭 기능 구현
매칭 서비스는 1:1 및 2:2 매칭을 지원하며, Redis를 활용한 대기열 관리와 DB 저장을 통해 매칭을 진행함
<br>
1. 매칭 대기 등록<br>
사용자가 매칭을 신청하면, 해당 유저 정보를 Redis에 저장하고 userStatus를 "PENDING"으로 설정합니다.
* waitingOneToOneMatching(): 1:1 매칭 대기열 등록

* waitingTwoToTwoMatching(): 2:2 매칭 대기열 등록
<br>

2. 매칭 그룹 생성<br>
대기 중인 유저가 조건을 충족하면, 해당 유저들을 MatchingGroup DB에 저장하고 groupStatus를 "PENDING"으로 설정

* addUserToWaitingGroup(): 대기 유저를 매칭 그룹에 추가
<br>

3. 매칭 실행<br>
Redis에서 매칭 조건을 충족하는 유저들을 조회하고, 매칭 그룹을 생성한 후 userStatus와 groupStatus를 "MATCHED"로 업데이트

* matchSameGenderOneToOne(): 동성 1:1 매칭

* matchOppositeGenderTwoToTwo(): 이성 간 2:2 매칭
<br>

4. 매칭 완료 처리<br>
매칭이 성사되면, 매칭된 유저 정보를 Redis에서 제거하고 DB를 업데이트

* getOneToOneMatchingResponse(): 1:1 매칭 완료 처리

* getTwoToTwoMatchingGroup(): 2:2 매칭 완료 처리
<br>

5. 매칭 그룹 유지 및 삭제<br>
매칭이 완료된 그룹은 일정 시간이 지나면 DB에서 삭제

<br>

관련 Repository
* RedisWaitingRepository: Redis 대기열 관리

* MatchingGroupRepository, MatchingGroupCustomRepository: query dsl을 통해 조건에 맞춰 매칭 그룹 DB 관리
