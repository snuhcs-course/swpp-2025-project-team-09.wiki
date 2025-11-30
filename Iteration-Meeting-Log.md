# Iteration 1
## Kick-off meeting
1. 와이어프레임 초안 합의
- 유아가 캡처할 수 있도록 + 여러 장 아닌 한 장씩 캡처
    - 일부만 찍었을 경우 LLM이 맥락 이어주고, DB에 저장할 수 있도록
    - DB에 캡처 사진 저장
- (리안) 언어 선택창 추가
- 튜토리얼 - 추후 구현하기로

2. Iteration 1 개발 범위 결정 & 배분
    1. 프론트엔드 구현
        1. (유진) 와이어프레임 완성 (색상 X 도형의 크기, 위치 위주)
        2. 화면 구현
    2. 백엔드 구현
        1. 모델 결정 (OCR, 번역, TTS)
        2. 사진 하나만 가지고 OCR-번역-TTS까지 한 번에 되는지
    3. 목표
        1. 와이어프레임 화면 구현 시연
        2. OCR-번역-TTS Inference with one picture

## Midterm meeting
1. API 테스트 결과 공유
- OCR (신원)
    - 네이버 OCR로 이미지 전송, 응답 받는 과정 구현
    - 단어별로 좌표가 나옴.
    - 단락 단위로 문장을 읽어와서 텍스트로 저장하는 것까지 구현함
        - 좌표 값 하드 코딩 → 수정 필요
        - 유동적으로 바꿀 수 있도록 하면 인식률이 좋아질 것
    - latency 1초 내외
        - 캡쳐한 후 선택하는 과정 추가. 그 사이에 OCR request 보내놓기 (추가 기능)
    - parsing 로직 개선 (단락 묻기)

- Translation & TTS (리안, 태호)
    - OpenAI에서 제공하는 voice 중 defautl male, female 선택
    - 최적화는 완료. 아직 디버깅 필요 (리안)
    - 문장 단위로 쿼리를 보내다보니 latency 문제 발생 (태호)
        - 1페이지에 4~5초.
    - page wise vs sentence wise
        - page wise emotional이 좋음
        - sentence wise 오류 개선 예정 (리콜 받는 순서가 다름)
    - latency 가장 긴 경우 번역 + 감정 분석 + TTS에 15초. 비동기로 할 경우 60% 정도로 줄일 수 있음
    - 현재 파이프라인 → 번역은 한 번 만에 함 (영어로) → sentence 별로 sentiment analysis 비동기. TTS 비동기
        - translation 병렬화하면 개선될 수도 있음
        - 영어에서 sentiment가 더 좋다는 분석
        - 언어별로 sentiment 분석이 달라질 수도 있음
    - 이번 iteration에는 정상 작동 정도로 충분함

2. (유진) Wireframe 데모 시연
- 카메라 화면까지 구현된 상태

3. iteration 목표 재설정
- 이미지 → OCR → TTS 의 end-to-end 시연
- (유진) Wireframe 데모 완성

## Wrap-up meeting
1. iteration-1-feedback
- 코딩을 adhoc하게 함. 큰 틀을 잡고 개선 시도했으면 더 빨랐을 지도.
- 프로젝트 스케줄 시간을 너무 크게 잡았다
- 각 task를 빠듯하게 시작함. 너무 큰 단위로 task를 잡았음. 

2. demo 제출 일정 수립
- 유진: iteration-1-demo 브랜치에 app 데모 넣어줄 수 있는지? (10/4)
    - test 이미지 넣기 → 하나 폴더로 따로 만들기
    - loading page 추가
- 신원: API integration 완료 (10/4), iteration-1-demo 브랜치에 넣기 (10/4)
- 솔지: Class diagram (10/3), API integration test(10/4), readme 작성(10/5), 영상 촬영 (10/3), 제출 (10/5)
- 리안: 동화책 찾기(3권), 유저테스트(iter5) 조정하기, Langchaing 사용 업데이트 (10/4), readme 작성 (10/5)
- 태호: schedule sheet 마저 작성하기 (10/5)

***




# Iteration 2
## Kick-off meeting (10/06 18:00 ~ 18:59, ZOOM)
1. Iteration 1 review

* Metrics
   * TM: 1.16
   * Average PHM per iteration :1.37    
   * Load Factor: 1.50

* Iteration 1 완료 못한 task는 Iteration 2 태스크로 추가 
* final commit ID → 업데이트 부탁
* 전반적으로 task를 overestimate하는 경향이 있었음.
* Task의 단위가 크다는 피드백

<br><br>
2. Iteration 2 Goal Setting
가이드라인 상으로는 Feature Implementation 을 시작하는 iteration. iteration 3 부터는 Testing이 들어감
이번 iteraton에 코드 구현 완성이 목표

- Pair programming 본격적으로 시작
  - Pair 1: 김리안, 이신원
  - Pair 2: 김솔지, 한태호
  - 자율적으로 스케줄 조정. pair programming log 남기기 (언제, 어디서, 어떤 내용)

- 1주차: 10/06 ~ 10/12
  - 각자 퀴즈 1 준비 (2주차에 팀 프로젝트에 집중하기 위해)
  - skeleton code 작성 → 페어 2
      - 각 함수 definition, argument, return
      - 전체적인 flow
      - 한 사람, 또는 한 페어가 전담
  - http api specification 작성 → PM
  - diagram 수정 → PM
  - 아키텍쳐 결정 → 일단 이미지랑 오디오 로컬에 저장
  - 카메라 + 자동캡쳐 + 보정 → 페어 1
  - OCR 성능 개선 및 문단 클러스터링 → 페어 1

- 2주차: 10/13 ~ 10/19 -> task는 mid-iteration meeting에서 분담
  - skeleton에 따라 implementation + integration (백)
  - skeleton에 따라 implementation + integration (프론트)
  - api implementation (프론트-백)
  - api implementation (백 - AI)
  - code refactoring

<br><br>
3. 기타 논의 사항
- 각자 로컬에 .env 파일 업데이트
- commit message convention 숙지
- github wiki 읽어보기
- git LFS 권한 문제 문의하기

<br><br>
4. 다음 미팅 일정
- mid-iteration meeting → 10/13 월 6시
- iteration wrap-up meeting → 10/18(토) 밤


<br><br>
## Mid-Iteration meeting (10/13 18:00 ~ 18:54, ZOOM)

1. 진행 상황 공유
- 김리안
  - CameraActivity 수정. camera, scan, warp 가능
  - 테스트 유저 집단 변경으로 인한 지원 언어 변경: 베트남어 -> 중국어
  - 괴물들이 사는 나라, 프레드릭 중국어 데이터셋 확보 완료
  - 레퍼런스가 필요 없는 evaluation 기준 조사
  - profanity filtering 조사
- 김솔지
  - class diagram 업데이트
  - skeleton code (백) 작성
  - 이미지, 오디오 파일 django local 에 저장하자는 의견
  - POST 테스트 완료
- 손유진
  - REST API specification 작성 완료
    - User, Session, Progress, Page로 구분
    - 재사용 가능하도록 분리
  - FE Class Diagram
    - 솔지님이 작성하신 구조 + 플로우 + composition 관계 + Api 파일 + Retrofit singleton 명시
  - BE Class Diagram
    - 3가지 레이어: View(url), Entity, AI
- 이신원
  - OCR 문단 클러스터링 알고리즘 성능 개선 완료
  - Hyper parameter 테스트 후 설정 완료
- 한태호
  - FE 앞 부분 skeleton 작성 완료
  - 뒷 부분 플로우 구체화 필요 의견

<br><br>

2. 논의 사항

- 세션 시작 시 책 표지를 찍는 플로우 과정 추가
  - 이미지, 타이틀 세션 정보로 활용 가능
  - 보이스 설정할 때 제목을 미리 들어볼 수 있음
- 세선 종료 시 저장할 지 여부 선택하는 과정 추가
- finish activity에서 보여줄 항목: 몇 분, 몇 페이지, 몇 단어
  - 찍어놨던 표지에 motion을 추가해서 보여주자는 의견
- LangChain 사용
  - GPT 5o mini 사용하는 translation + TTS 과정에 사용
  - LangSmith로 추적 가능
- Coding Convention
  - kotlin, python 공식 문서 따르기
  - kotlin: 주로 PascalCase
  - python: 클래스는 PascalCase, 이외는 대부분 snake_case
- Conventional Commit Message 준수하기
- 브랜치, PR 정리
  - experiment 등 필요없는 브랜치 삭제
  - skeleton code 작성한 내용 PR 날리기
  - camera activity 수정한 브랜치 먼저 머지할 것
- TTS concat
  - 문장별로 생성된 오디오를 합치는데 상당한 시간 소요
  - 오디오를 순서대로 재생하는 방식 채택
- 파일 업로드 방식 조사 (솔지)
- 오디오 파일 포맷 조사 (리안)
- 목요일 조교님 랩 세션 준비
  - 이론 수업 끝나고 작성하기로
  - AWS 서버 세팅 도움 받기
- 각자 daily log, project schedule 업데이트

<br><br>

3. 2주차 계획: 10/13 ~ 10/19
- 본격적으로 페어 프로그래밍 시작
- 페어 1: 김리안 - 이신원
  - BE implementation, api implementation, langchain setup
- 페어 2: 김솔지 - 한태호
  - FE implementation, REST api between FE-BE implementation, code refactoring
- PM: 손유진
  - test case 작성
  - linter, github action setup
  - PR 관리 및 머지
  - 이슈 발생 시 투입
- 페어 프로그래밍 이외에도 시간되는 사람들끼리 자주 모이기
- Wrap-up meeting: 토요일 오후 8시


<br><br>
## Wrap-up meeting (10/18 21:00 ~ 21:49, ZOOM)

1. 진행 상황 공유
- PM: 손유진 (fix/frontend-activity-connection)
    - FE activity, component화
    - 오늘 안으로
- Pair 1: 김솔지 - 한태호 (feature/frontend-activity)
    - HTTP API 작성 + 테스트
    - landing - reading 완료.
    - 오늘 안으로
- Pair 2:김리안 - 이신원 (fix/backend)
    - API 구현 거의 완료. 오늘 안으로 bounding box 좌표 api 완료
    - backend-demo → (OCR, TTS) API 불러오고 받아오는 거 테스트 할 수 있는 파이썬 스크립트 포함하는 브랜치
    - frontend image compression 추가되면 백엔드 구현도 바뀔 수 있음

<br><br>

2. 해야 할 일

- 오늘 안으로 완료하기로 한 태스크 하기
- PM 데모 촬영
- document 정리 → 김리안
    - main branch readme
    - class figma (backend/frontend)
        - 프론트 → feature/front-activity
        - 백 → fix/backend
- project schedule sheet 정리
    - 작성 부탁



***

# Iteration 3
## Kick-off meeting 

- 수정 필요하다고 느낀 점
    - 기능
        - 프로그레스 바 표시가 안 됨. check_ocr은 주기적으로 호출하는 게 디자인 목적이었음.
        - 이미지 리사이즈
        - 바운딩박스 위치 + 글자 크기, 글자가 잘리는 문제
        - 오디오 플레이 버튼 위치 + 상태 보여주기
    - 기타
        - 전체적인 리팩토링
        - bounding box가 다소 비효율적인 형태로 오고 있음. 4개 꼭짓점의 x, t 좌표를 보내는 형태
        - fix/frontend-activity-connection 통합
        - 번역 쉬운 단어로 (immobilized)

PM (이신원)
- 바운딩 박스 – 이신원  
  (주변 그림 인식? 어느 방향에 띄울지 → 추후 논의가 필요함듯)
- 이미지 리사이즈  
  (사이즈 다운스케일링도 하면 좋을 듯)
- 중간 발표, 데모 계획  
  (녹화 – 구현한 기능 잘 보이게 flow, 영어 & 프레드릭 or 괴물들이 사는 나라)
- Api 영상도 녹화하기

pair1 – (김리안, 한태호) 구현
- 오디오 재생버튼 추가
- 이전 페이지로 자유롭게 이동할 수 있는 기능
- 표지 구현 (StartSessionActivity)
- Progress Bar 기능

pair2 – (김솔지, 유진)
- 테스팅
- 디자인 퀄리티 높이기
- 서버 웹서버 연결
- 번역 쉬운 단어로 (prompting)
- 중국어 기능 추가

10월 23일 TA 미팅 준비

- 앱 실행 flow 영상 및 백엔드 API 데모 시연
  - 오디오 재생버튼 추가된 버전으로 시연할 예정
  - Translated된 Text를 어디에 띄우는게 좋을지 조교님과 상의
  - 테스팅 결과도 ppt에 넣으면 좋을듯 (일부라도)

**중요: HDMI 포트 준비할것**

- 목요일 수업 끝나고 랩 사이 시간에 더 논의해보기.


10월 28 or 30일 중간발표 준비

데모 준비
- 동화책 처음부터 끝까지 reading하는 flow 보여주기
- 일단은 영어로
- Testing 관련 내용도 추가

발표 준비
- 팀 회의 시간에 리허설 진행

## Iteration 3 Mid

### 진행사항

- pair1 - 김리안, 한태호

ML kit dependency, 재생/정지 버튼, 번역된 텍스트 사이즈, loading bar, 번역된 텍스트 스티커처럼, loading 개선, loading activity에서 image compression(OCR 정확도, latency trade off)

- pair2 - 김솔지 손유진
    - 김솔지 : Front test - FE가 계속 수정중이어서
    - 손유진 : Backend test -
        - Backend 다시 배포하는게 번거로움
        - 배포용 브랜치를 만들기?

### 논의사항

1. Motivation 잘 설명하기
    1. 한국어를 못한다 ≠ 외국어를 잘한다
    2. 납득이 될만한 이유
    3. main 언어를 사용한 sub 언어 교육?
    4. 듣기는 잘하지만, 읽기를 잘 못하는 경우를 target
    5. 같은 교육환경 안에서 동화책 같이 읽기 - 시나리오 먼저 제시?

교육현장에 통합

1. 시나리오: 이중언어 학습교육

- 유치원에 대부분 한국어 동화책이 있고, 다문화 가정 아이들이 외국어를 접할 기회가 없고
    - → 한국어를 잘하고 외국어를 못하는 경우
- 외국어 학습용으로 앱을 사용 <이중언어 학습교육> (한국어 환경에서 외국언어 사용)
1. 시나리오 : 같은 교육환경 안에서 동화책 같이 읽기
    - 유치원에 대부분 한국어 동화책이 있고, 다문화 가정 아이들이 한국어를 못함
        - → 외국어를 좀 더 잘하고 한국어를 못하는 경우
    - main 언어를 사용한 sub 언어를 교육 할 수 있다.

- 한국어를 더 잘하는 아동 → 이중언어 학습에 사용.
- 외국어를 더 잘하는 아동 → 한국어 교육 현장에 통합.

1. 표지 구현을 이번 demo에?
    
    남성, 여성 목소리? 
    
    backend 기능 머지
    
    pair2가 표지 기능 구현 도와주기 - branch 만들기
    
    iter3 end까지
    
2. 중국어 데모는?
    
    이건 iter3 end까지
    

### Mid Presentation

- 데모 영상
    
    텍스트 스티커처럼 움직이기 / Translation 먼저 받아오는대로 보여주기
    
- 발표
    
    발표 전 미팅 : 발표 당일 오전에 미팅 (줌)

## Iteration 3 Wrap-up

### 진행사항

- pair1 - 김리안, 한태호 (cover page branch에 작업)
    
    cover page 구현 완료
    
    페이지 자유롭게 이동하는 버튼 구현 완료 + 이미지 따라서 페이지 이동 기능 구현
    
    toggle overlay : 찍을때마다 페이지 이미지가 들어가게 구현
    
    Cover page에서 title인식 실패시에 retry하도록 예외처리 
    
- pair2 - 김솔지 손유진
    
    pytest모듈 구현이랑 coverage확인 (Readme에 추가)
    
    디자인은 다음 이터때
    
    deploy
    

### Demo 계획

pair1에서 진행해주신내용 반영하여, iteration3 demo브랜치 파서 데모 만들기

데모는 ec2기반으로 돌아가도록 잘 합쳐보도록 하겠습니다. 

API 왔다갔다하는거 영상 or 사진 붙이기

Daily log

Docs에 API 바뀐것도 update해서 제출할것

MVVM리팩토링 한걸로 class diagram update

***

# Iteration 4
## Kick-off meeting (11/10 17:30 ~ 18:10, ZOOM)


1. Iteration 3 review

* Metrics
TM: 0.9
Average PHM per iteration :1.1
Load Factor: 1.05 (Good)!

- 수정 필요하다고 느낀 점 공유
    - 기능
        - 중국어 기능
        - 카메라 글자 없는 곳 찍었을 때 에러 핸들링
        - 번역 불확실성 줄이기 + 안전성 기능 추가(데이터셋 기반?)
        - previous reading(card box 형태 - 이전 reading data set)
        - finish reading 페이지 구현
            - 세션 끝에 저장 여부 결정
            - 세션 끝에 encouraging한 부분 추가
    - 기타
        - 코드 refactoring
        - UI 업데이트
        - frontend testing github action set up
        - 변경된 구현 사항에 맞춰서 documentation update

---

2. 목표 (Heuristic Evaluation 전과 후로 구분)
Heuristic Evaluation 전까지 (6일)
- PR 병합
    - Deployment, Testing/backend, Feature/cover page
    - frontend ui 작업에 필요
- UI 업데이트
- 중국어 기능 (1순위)
- previous reading(card box 형태 - 이전 reading data set) (2순위)
- finish reading 페이지 구현 (3순위)
    - 세션 끝에 저장 여부 결정
    - 세션 끝에 encouraging한 부분 추가

- PM (한태호)
    - PR 병합
    - CI 확인. 계속해서 빌드에서 에러 안 나는지 확인. 에러 확인.
    - Heuristic Evaluation 준비
- pair1 - (김리안, 김솔지) 구현
    - MVVM 형태로 변경
    - 중국어 기능
    - previous reading
- pair2 - (이신원, 손유진)
    - PR 병합
    - UI 업데이트


### Heuristic Evaluation 이후

- 카메라 글자 없는 곳 찍었을 때 에러 핸들링
- 번역 불확실성 줄이기 + 안전성 기능 추가(데이터셋 기반?)
- 코드 refactoring
- frontend testing github action set up
- 변경된 구현 사항에 맞춰서 documentation update

<br><br>
## Mid-Iteration meeting (11/10 18:00 ~ 19:00, ZOOM)
1. Pair Programming에서 완료한 것들 체크 (Schedule Sheet 작성 강조!)
- Pair 1: 김솔지 - 김리안
    - [x]  previous readings 재검토 및 실행 ← backend 확인
    - [x]  finish button 통해서만 나갈 수 있도록
    - [x]  세션에서 쉽게 나가지 못하도록
    - [x]  중국어 번역 검토
    - [x]  텍스트 박스 클립 문제 해결

- Pair 2: 손유진 - 이신원 - 한태호
    - [x]  Reading activity 컴포넌트 연결
    - [x]  왼쪽 사이드 패널 제일 위로
    - [x]  보이스 선택 아이콘 삭제
    - [x]  앱 이름, 아이콘 수정
    - [x]  커버 촬영 - 본문 촬영 페이지 지시 명확하게 (ml kit 중복도 해결)
    - [x]  텍스트 박스 UI 변경
    - [x]  Decide session / Content instruction
        - [x]  activity → MVVM 으로 리팩토링
    - [x]  배경색
    - [x]  inset (보라색 테마 끔찍해) 삭제
    - [x]  보이스 선택 내용 바꾸기 (조교님 피드백 반영)
    - [x]  전체 flow에서의 redo button 만들기(각 화면에서 뒤로가기 눌렀을 때 어떤 화면이 나오는 것이 좋을지에 대한 논의 필요?)
    - [x]  네비게이션 바 ui 자잘하게 오류 나는 거 (그림자!)
    - [x]  left panel ui 수정
    - [x]  인덱스 불일치 문제 해결

남아 있는 지점들 확인 
- [x]  Discard or save 부분 검토
- [ ]  previous readings 색 적용 (styles.xml에 정의되어 있음)
- [x]  previous readings 끝낼 때 decide save 스킵하도록
- [x]  Congratulations! 페이지 스탯 (신원)
- [ ]  코드 리팩토링

2. 앞으로 해야 할 TODO list 작성 
- ~~Audio play button 잘 안 나오는 경우 다수 발생 (tts 오류인지 체크 해야 할 듯?)~~
- bottom bar -> 버튼 옆에 스티커 기능으로 이동한 버튼의 원상 복구 기능 구현하기
    - 섞였을 경우 어떤 텍스트 박스가 어디에 위치하는지 사용자가 모를 수도 있음
- Latency 관련
    - Loading bar - 조금 스무스하게 쭉 나아가는 게 가능할까? (현재 앞에가 너무 빠르고 뒤에가 느리니)
    - UI 측면에서의 우회(본문 이미지 처리 시에는 단순한 로딩 화면 조금 interactive 혹은 더 informative/active 한 방향으로 수정?)
- 제목 찍는 activity 관련  수정 (~~제목 tts는 이제 할 필요 없고- 표지 화면으로 previosu reading 업데이트 하기~~) - (backend 수정도 필요하니 deploy 잊지 말고!)

3. Discussion
- 두 가지 이상의 텍스트 박스가 있을 때/ tts 받아오기 전에 스티커 기능을 움직였을 경우 받아오면 다시 원래 위치로 돌아가는 상황 (해결 할 것인지)
- 지금 신원이 구현해준 redo button android default로 제공하는 ui 사용하는 데/ xml 추가해서 테마 맞춰서 가는 게 맞을 듯?
    - Button → android.widget.Button으로 수정

4. Task 분배
- PM: 한태호
    - Design doc (figma로 이미지로 flow chart 그리기) / file md
    - 내부 데이터베이스 한 번 확인해야 할 듯?
    
- Pair 1: 김솔지 - 김리안
    - loading bar 비율/스텝/속도 자연스럽도록 조정
    - TTS 로딩 때 bounding box 자동으로 원래 위치로 돌아가는 문제 해결
    - TTS 오디오 제대로 나오는지 확인
        - tts 실행 중에 page traversal 하면 오디오 버튼 play 버튼 누르면 기존에 play 하던 거 나옴
    - 제목 NULL로 나오는 문제 해결
    - ML kit 스캔 삭제 시에 reading 하고 있는 경우 main Activity 말고 기존 reading으로 돌아가야 함
        - 고쳤던 기록 있음
    - Main Activity 내 레이아웃 (의도는 3열, 위 아래 마진 추가 필요)

- Pair 2: 손유진 - 이신원
    - Congratulations!에 보이는 스탯 (페이지, 단어 수, 시간) (신원)
        - 어떤 스탯을 보여줄 건지
        - previous readings에는 무엇을 보여줄지? → 시간만 다시 체크.
    - 제목이 잘못 설정되는 문제 → 알고리즘 수정 (신원) - 목요일까지 노력해봄..
    - Redo 팝업 UI 추가 (신원)
    - Bounding Box min_width 설정? (유진) → 해결
    - previous readings 관련 (유진)
        - 정렬 (최신 세션이 앞으로) (백엔드 구현) → 해결 (프론트 엔드)
        - 사진을 눌러도 플레이 되도록  → 해결
        - MM/DD 삭제하고 쓰레기 버튼 추가 → 해결
            - 실제 기능은 안 될 수도?

- 모두 → schedule sheet 업데이트
- 조교님 → 중간에 나갈 경우의 handling은 어떻게 할 것인지 (데이터 베이스에서 삭제?). previous readings의 역할이 무엇인가. 유저에게 어느정도의 자유도를 줄 것인가

## Iteration 4 Wrap-up (11.16 10:00 ~ 10:30)

Testing이 iteration4 메인 standard인 것 같아서 좀 집중하는 것이 좋을 것 같습니다

### 진행사항

- pair1 - 김솔지, 김리안
    
    pair1 브랜치에서 작업. test 코드 추가, factory 사용, ui 변경
        
- pair2 - 손유진, 이신원
    - 이신원
        - Congratulations!에 보이는 스탯 (페이지, 단어 수, 시간) (신원)
            - 어떤 스탯을 보여줄 건지
            - previous readings에는 무엇을 보여줄지? → 시간만 다시 체크.
            - 오늘중으로 버그 수정
        - 제목이 잘못 설정되는 문제 → 알고리즘 수정 (신원)
        - Redo 팝업 UI 추가 (신원)
- PM
    - 지금까지 변호한 로직에 대해 class diagram update
    - Detailed Digram 페이지 새로 만들어 놓음
    - Demo 자체는 Sqllite로 digram 바꿔놓음

### Demo 계획

일단 Demo 자체는 Sqllite로 하는 걸로
Daily log 작성 부탁(iteration4 부분부터 2주)
솔지- reloadSession이랑 reloadAllSession이랑 이거 둘다 있어야 해?

reloadAllSession은 지금  “””  “”” 로 처음 명세 부분 없음

신원 - 단어수 세고 congratulation에 띄우는 건 sessionReview 쪽에서 하는 게 맞지 않을까요? (지금 sessioninfo() 쪽으로 되어있는 듯)
→ 현재 sessionStats로 구현되어있음, sessionReview는 없애도 될듯

### For iteration5
- reference 찾아보기 (당연히 있을 것 같은 것들) - Main feature에 넣을 수 있을지도? (requirements & specifications)
    - 학습에 tts이 가져오는 효용성 같은거)
    - 피드백을 주면 더 좋은 학습 효과 난다.
    - 과거의 학습을 다시 읽으면 좋다는 이야기도? (previous readings 관련?)
- Desing patterns
    - (긴 api 분리)
- 긴 함수 모음
    - MainActivity: observeUserInfo (기능 너무 많은 듯?) - 70줄
    - VoiceSelectActivity: onCreate(100줄) - 표지 관련 이미지 업로드 아직 담당하고 있어서 수정필요?
    - FinishActivity: onCreate ⇒ Congratulations랑 분리해야할 듯
- 안 쓰는 API 정리 + flow 바뀐 것들 찌거기 제거
    - Cover 올릴 때 아직 제목 관련해서 tts 만드는 함수들 있음
    - User model에서 getSessions, deleteSession 안 쓰는 듯?
- 주석 영어 - 한국어 통일
- 표지 찍는 activity error 로직 어떻게 처리할 것인가? (기존에는 텍스트 추출 실패 시 다시 찍으라는 flow가 존재)
- 지금 decideSaveActivity unclick이 안된다. (그냥 한번 누르면 결정되는 과정)
- 지금 언어 연동이 온전하지 않음. (중국어로 되어있을 때 처음에 앱을 들어가면 아직 영어로 나오다가 번역에 가서야 중국어로 연동되는 문제)


# Iteration 5
## Kick-off meeting (11/17 18:00 ~ 19:00, ZOOM)
### 🎯 Iteration 5 Goals
- **User Study Design Patterns**
- **Pair 2 (손유진, 한태호)**: User Study Design Pattern Tasks
- **Pair 1 (김솔지, 이신원)**: Finalization Tasks
- **UAT 5개 완료**
- **Preliminary Main에 최신 working code 업데이트 PR 생성**
- **리안:** 태블릿 1대 확보
- **GitHub 브랜치 정리 (총 13개)**
  - `main`, `iter1`, `iter2`, `iter3`, `iter4`
  - `pair1`, `pair2`, `pair`, `programming`
  - `deployment`, `db-change`
  - `frontend`, `frontend-feature`, `ui`
  - `server`?

---

### 🗓 Schedule

#### **11월 19일 (수) — User Study**
- User Study 진행  
- 베트남어 지원 브랜치:
  - `feature/vietnamese` ← `iteration-4-demo` fork
  - 관련 커밋:  
    - c64659aaddd32d1be6b74660fb9a09ac4ac43682  
    - 94372449f19578263d5857da87b54dd1927c7f08

**언어 연동 남은 사항**
- 중국어 옵션에서 목소리 선택 시 영어로 “Welcome to StoryBridge” 읽음  
  → 중국어 환영 문구로 변경 필요
- `<유진>`: TTS 확인  
- `<신원>`: Congratulations 메시지 확인

---

#### **11월 20일 (목) — TA Session**
- User Study 결과 기반 **최종 Design Choice 발표**
- 현재 적용 Design Pattern 발표  
  - Factory  
  - Singleton

---

#### **11월 24일 (월) — TA Session**
- 번역 품질 개선 발표
- 개선된 Design Pattern 발표

---

## 🧹 Todos

### 🔧 Refactor
- **긴 함수 정리**
  - `MainActivity`: `observeUserInfo` (70줄) — 기능 분리 필요
  - `VoiceSelectActivity`: `onCreate` (100줄)  
  - `FinishActivity`: `onCreate` → `Congratulations` 화면 분리

- **안 쓰는 API/코드 삭제**
  - Cover 업로드 시 남아있는 제목 TTS 함수들 제거
  - `User` model: `getSessions`, `deleteSession` 미사용 → 제거 검토

- **주석 언어 통일 (영어 ↔ 한국어)**

---

### ✅ Finalize
- **표지 촬영 Activity 에러 처리**
  - 기존: 텍스트 추출 실패 → 다시 촬영  
  - 변경: 업로드 에러 메시지 그대로 출력

- **decideSaveActivity**
  - 클릭 비활성화 동작 안 됨  
  → 팝업 사용해 결정 과정 명확화

- **언어 연동 완전한 구현**

- **뒤로가기 여러 번 눌러야 종료되는 문제 해결**

- **앱 새 시작 시 기존 설정 언어가 반영되지 않음**
  - `<태호>`: 언어 연동 재구현

---

### 📌 Notes
- User Study 관련 태블릿 준비: 리안 담당
- GitHub 브랜치 재정리 필요 (13개 → 슬림화)

## Mid-Iteration meeting (11/24 18:00 ~ 18:30, ZOOM)
---

## 📌 회의 Agenda

### 1. Daily Stand-Up

#### 🟦 신원 — Backend Refactoring / Translation Score
- 번역 점수의 의미?
  - ground truth 부재 문제
  - 의역 고려
  - Translation Score: Pretrained BERT Model 사용
- 오늘까지 진행

#### 🟩 태호 — DB 작업
- 테스트 통과 확인
- 표지 등장 오류 확인
- Warning: voice selection function deprecation (고치던 중)
- 내일까지 완료 예정

#### 🟧 솔지
- BE/FE 주석 영어 통일 (refactor branch)
- FE 안 쓰는 API 정리 + BE 연동
- Toast Message 다국어 처리

#### 🟨 유진
- Profanity filtering
- BE logic 업데이트 → TTS module에서 translate 수행
- 번역 재요청 or 블러 처리 방식 논의

#### 🟥 리안
- UAT Sheet Draft 소개
- Design Pattern Draft 소개
- (Poster Draft 소개)

---

### 2. 버그 리스트
- 앱 시작 시 언어 선택 화면에서 Next 버튼을 누르지 않아도 자동으로 넘어감
- Image fetch failed: **404**
- Upload failed: **500**
- 에러 상태로 끝난 session이 자동 저장됨 (저장 조건 점검 필요)
- Save / Discard 즉시 선택됨  
  → Next에서 data 삭제 방식 적용
- 앱 종료 시 “Are you sure?” 팝업 필요  
  → Trashcan 버튼에서도 동일하게 적용
- 버튼 개선 필요  
  - “finish reading”  
  - “capture next page” (camera)
- 표지 업로드 타이밍 문제  
  → Voice selection 이후 자동 업로드 여부 논의

---

## 📅 앞으로의 일정

### 🎯 목표 스케줄
- **UAT → Bug Detection & Fix / UI Improvements (~11/27 목)**
- ~~Design Pattern → Code Refactoring (~11/30 일)~~
- **Poster → Further Research (~12/4 목)**
- **Design Pattern Report (~12/7 일)**

### 📊 Timeline
(회의 자료의 이미지 참고)

---

## ✅ Iteration 5 Mid Todos (Due: 11/23 일요일 자정)

Google Sheet:  
https://docs.google.com/spreadsheets/d/1WXgj9XG5TSIR2mZhFEKAGD-xCXvtuFroQ5Uu7OoWbpc/edit?gid=1408718676#gid=1408718676

- **P153~P164** → Branch: `refactor`
- **P165~P170** → Branch: `feature/translations`
- **P171~P172** → Branch: `db-change`, `deployment`

(회의 자료 속 이미지 참고)

---

## 📚 참고자료

### 🔧 Refactor — 긴 함수 정리 필요
- `MainActivity`: `observeUserInfo` (70줄) — 기능 과다
- `VoiceSelectActivity`: `onCreate` (100줄) — 표지 이미지 업로드 관련 수정 필요
- `FinishActivity`: `onCreate` → Congratulations 화면 분리 필요

### 🔧 Refactor — 불필요 코드 제거
- Cover 업로드 시 남은 제목 TTS 함수들 삭제 필요
- `User` model: `getSessions`, `deleteSession` 사용 여부 재확인

---

## 🌐 Reference-Free Translation Evaluation
- **BLEURT-QE**  
  https://github.com/google-research/bleurt
- **COMET-QE**  
  https://github.com/Unbabel/COMET#reference-free-evaluation

---

## 🚫 Profanity Filtering 참고
- https://github.com/snguyenthanh/better_profanity  
  → 영어만 지원 → 자체 단어 리스트 필요
- 금지어 단어 리스트  
  - https://github.com/censor-text/profanity-list

---
## Iteration 5 Wrap-up (11/28 21:00 ~ 21:30, ZOOM)
---

## 1. Daily Stand-up

### 🧑‍💻 태호 — *[refactor]*
- 리팩토링 작업 진행

### 🧑‍💻 신원 — *[fix/error-msg]*
- 에러 메시지 수정 및 다국어 지원 추가 (`strings.xml`)
- 테스트 예정

### 🧑‍💻 솔지 — *[refactor]*
- 백엔드 코드 push 완료
- FE/BE 리팩토링 작업 진행

### 🧑‍💻 유진 — *[fix/ui]*
- 텍스트 바운딩 박스 MAX_WIDTH를 뷰포트의 90%로 제한
- 로딩 인디케이터 위치 화면 안쪽으로 조정
- 오디오 재생 버튼을 바운딩 박스 우상단으로 이동

### 🧑‍🎨 리안
- 포스터 수정 작업 진행 중

---

## 2. Iteration 5 제출물 (Submission)

### 📄 문서 제출
- **요구사항 및 명세서** → `team9-iter5-reqspec.pdf`
- **디자인 문서** → `team9-iter5-design.pdf`
- **프로젝트 일정표** → `team9-iter5-schedule.xlsx`

### 📁 Github 제출 항목
- Daily Standup Meeting Log
- `iteration-5-demo` 브랜치
  - `demo/`
  - `readme`
- 기타 문서:
  - Iteration Meeting Log
  - Backend Class Diagram (Profanity Search 포함)

---

## 3. UAT 피드백 정리

### 🔎 구조 및 흐름
- User story 단위가 너무 작음 → 더 큰 단위로 묶을 필요 있음
- **Tutorial Page 제작 필요**
  - 5페이지 이내
  - 스크린샷 포함
  - 하나의 user story 흐름으로 구성

### 🎤 언어/보이스 플로우 개선
- **언어 선택 + 목소리 선택**을 하나의 흐름으로 통합

### 📸 Auto-capture 테스트 환경
- 아이들이 자연스럽게 사용할 수 있도록 분리된 환경 필요
  - 튜토리얼에서 보여주거나
  - 초반 흐름에서 자연스럽게 노출

### 📝 Reading Summary 개선
- 최소한의 핵심 키워드 추가
- 버블 터지는 UI로 키워드 전달

---

## 4. Bug Fix 상태

### 🐛 진행 중인 버그

| 버그 내용 | 담당 | 상태 |
|-----------|------|------|
| 글자 없는 사진 촬영 시 에러 처리 | 솔지 | 진행 중 |
| 바운딩 박스 및 재생 버튼 위치 오류 | 유진 | 진행 중 |
| 에러 메시지 업데이트 | 신원 | 진행 중 |
| image fetch failed: 404 | 신원 | 진행 중 |
| upload failed: 500 | 신원 | 진행 중 |
| save/discard 플로우 개선 (Next 버튼 제거) | 태호 | 진행 중 |
| Settings: “Back” → “Back to main” 문구 변경 | 태호 | 진행 중 |
| 언어 선택에서 Next 누르지 않아도 넘어가는 버그 | 태호 | 진행 중 |

### 🧹 해결된 버그
- Settings에서 언어 변경 잘 반영되지 않던 문제 — **해결**
- 에러 상태 세션이 자동 저장되는 문제 — **해결**
- 휴지통 버튼에서도 “Are you sure?” 팝업 뜨지 않던 문제 — **해결**

---

## 5. 기타 공유 사항

- 전체적인 UI/UX 일관성 점검 필요
- 언어 연동 문제 마지막 점검 필요
- Tutorial Page / Reading Summary 개선 방향 확정 예정

---
***


