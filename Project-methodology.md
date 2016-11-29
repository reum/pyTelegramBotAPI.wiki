## 1. 일정

프로젝트의 일정은 다음과 같다: 
<img width="860" alt="table" src="https://cloud.githubusercontent.com/assets/20029012/20705965/6c17fc8c-b668-11e6-9936-cd64ed83eb10.png">


#### 계획수립
 - 주제 및 기능 선정
 - 기능 우선순위 선정
 - 역할분담

#### 분석
 - pyTelegramBotAPI 테스트를 통한 분석

#### 개발 및 테스트
 - 각자 맡은 기능의 메소드 구현 (메소드 구현에 필요한 내용 학습)
 - test.py로 테스트
 - API를 활용한 예제 봇 제작 (server.py)

#### 테스트 및 보완
 - 마지막으로 테스트하고 버그 fix


## 2. 역할분담

기능별 역할분담은 다음과 같이 했다:

1. 스터디룸 리스트 출력 기능 - 조승현
2. 정보보안 뉴스 피드 기능 - 이아름
3. CVE 검색 기능 - 김남준
4. 학술정보원 도서 검색 기능 - 김남준
5. 세종사회봉사 확인 기능 - 현성원
6. "우산 챙기렴" 기능 - 임다은
7. Easteregg - 현성원

## 3. 수행 방법

- 프로젝트 수행을 위해 dev라는 branch를 생성하고, dev에서 각 기능에 대한 "dev-<기능명>"식의 sub-branch에서 개발 진행.
- 기능구현이 완료되면 test.py를 사용하여 코드 테스트를 하고, 아무 이상 없으면 dev branch에 pull-request를 한다. 코드리뷰를 하고 이상이 없으면 merge한다.
<img width="774" alt="comments" src="https://cloud.githubusercontent.com/assets/20029012/20706139/23f92dee-b669-11e6-86ce-2c4af3ec75e5.png">
- 모든 기능구현이 완료되면 dev branch에서 API를 활용한 테스트봇(BeemoBot) 코드 server.py를 작성한다.
- server.py가 완성되면 모든 기능을 테스트하고 dev branch에서 master branch로 pull-request를 한다.
- Final merge를 하고 프로젝트를 종료한다.

## 4. 수행 과정 요약
### 여기에 항목 이름 쓰고
이렇게 내용 작성

git branch <그림>