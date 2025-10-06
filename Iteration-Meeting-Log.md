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
## Kick-off meeting (10/06)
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