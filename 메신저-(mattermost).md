2L은 커뮤케이션을 위해 mattermost를 메신저로 사용합니다.

웹브라우저와 어플리케이션 두 가지의 접근 방식이 가능합니다.

#### 웹

- [msg.2lfilm.com](https://msg.2lfilm.com)


#### 사용방법

멘션 찾기

중요메시지


#### 알림

채널 알림 끄기


새 메세지 알림 표시 깜빡이게 설정


#### 팀가입하기

- 참여하는 프로젝트의 팀 초대 메시지 전달
- [ + ] 버튼을 눌러 직접 팀에 가입 가능



VFX 팀 (기본 팀)
-

공지사항 채널
- 자동 가입

팀채널
- 생성 : R&D
- 팀원 초대, 관리 : 팀장


Project별 팀
-
- 생성, 초대, 관리 : PD
- PM, Supervisor, R&D 초대
- Scan Data, Shot Info 입력시 실장,팀장 초대
- 해당 프로젝트에 Assign된 아티스트 초대


알림
---

- Task, Shot Status 알림
 - 개인 메시지 (참조 대상 포함)

- Review 알림
 - 슈퍼바이저 개인 메시지 (담당 프로젝트 관련 메시지)


담당별 사용 방법
---
아티스트
- 팀과 진행 중인 프로젝트를 즐겨찾기 한다.
- 참여하고 있는 프로젝트에만 가입한다.
- 프로젝트 종료시 채널에서 나간다.

팀장
- 소속 팀원 관리
- 공지사항 전달

슈퍼바이저
- 프로젝트 채널 활용
- 리뷰 요청 확인
- 공지사항 (팀, 프로젝트) 전달

PM
- 프로젝트 채널 생성
- 공지사항 전달 (프로젝트)

R&D
- 메시지 이용 안내 및 이슈 처리
- 메시지 자동화
- Task, Program별 알림 전송
- Backup/Archive
- 채널 생성 권한 설정
- 메시지 서버 관리
- 메시지 툴 업데이트
- 등등

Backup/Archive
---
- 대화 데이터
- 전송 데이터 : 일정 기간 이후 삭제

Mattermost Webhook
---

- 공용계정을 만들어서 팀을 생성해야한다.

Webhook을 이용해 Gogs의 Repository별로 Mattermost 팀내 채널에 Event 알림을 보냅니다.
gogs/2l/rnd 이벤트 -> mattermost 팀 채널

- incoming webhook 추가하기
    1. mattermost에서 URL을 얻기 위해 등록합니다.
    1. 팀메뉴(main menu) > 통합기능 > incoming webhook > incoming webhook 추가하기
    2. 제목과 설명 그리고 등록을 원하는 채널을 선택 후 등록
    3. 등록된 webhook리스트에서 확인되는 URL을 gogos에 등록 (https://도메인/hooks/fqpodf32o32jh 형태)

- gogs에 webhook 등록하기
    1. mattermost에서 발급받은 URL을 gogs 레포지터리에 등록합니다.
    1. setting > webhooks > add webhooks > slack
    2. Payload URL란에 mattermost에서 발급받은 URL과 채널을 입력
    3. 나머지는 원하는데로 설정 후 등록
