### 1. 랜딩 페이지
* “STORY BRIDGE” 라는 서비스 이름이 등장
<img width="200" alt="1-1  Landing Page" src="https://github.com/user-attachments/assets/2695bd50-eaa2-4102-bd74-0cf621d6b2cd" />

### 2. 언어 선택 페이지
* 모국어를 묻는 텍스트 등장
* 서비스가 지원하는 언어 버튼 등장. 클릭하면 메인 페이지로 이동
   * 현재는 영어, 베트남 지원
* 해당 화면은 앱을 처음 실행했을 경우에만 등장. 이후에는 설정에서 변경할 수 있음
<img width="200" alt="1-2  Language Selection Page" src="https://github.com/user-attachments/assets/9887c064-3efb-4069-bfaa-f7cffb47fdc6" />

### 3. 메인 페이지
* 상단 네비게이션 바
  * 왼쪽에 설정창으로 들어가는 버튼 존재
  * 기능이 추가됨에 따라 변경될 수 있음
* Previous Reaidngs 글자 아래 이전 학습했던 내역이 카드 형태로 존재
* 책 사진, 이름, 학습날짜가 제시됨. 플레이 버튼을 누르면 Reading page 화면으로 들어갈 수 있음
<img width="200" alt="2-1 Main Page (other desing)" src="https://github.com/user-attachments/assets/346d1056-1976-43fb-8f40-75e348296ded" />

### 4. 목소리 선택 페이지
* 언어 선택 페이지와 유사한 레이아웃
* 매 학습마다 선택 가능하도록
<img width="200" alt="3-1 Choose Voice" src="https://github.com/user-attachments/assets/3c97b269-fd12-4d4f-b576-1e695c660fad" />

### 5. 카메라 페이지
* 카메라 API와 연동하여 자동 캡쳐 + warping
* 아래 버튼 위치에 안내문이 제시
* 캡쳐가 끝나면 버튼이 “Go reading” 버튼으로 바뀜
<img width="200"  alt="3-2 Camera" src="https://github.com/user-attachments/assets/da370be9-63c9-4bf9-b727-64fe0d9b5882" />
<img width="200"  alt="3-3 Adjust Position   Angle" src="https://github.com/user-attachments/assets/b90be5a9-26fa-4459-81e1-2efc8d2ff3eb" />
<img width="200"  alt="3-4 Adjust Lighting-1" src="https://github.com/user-attachments/assets/8cf8088d-e77b-4420-ae89-684fd4f755d5" />
<img width="200"  alt="3-4 Adjust Lighting" src="https://github.com/user-attachments/assets/bd9dd78e-eb66-434c-92df-294f99d0f311" />
<img width="200"  alt="3-5 Capture" src="https://github.com/user-attachments/assets/11e1bee6-72ac-4e78-add0-2333a149a79e" />

### 6. 리딩 페이지
* 번역된 텍스트가 검은색 반투명 배경 위에 제시됨
* 텍스트 상자 우측 상단에 TTS 버튼. 비활성화 상태였다가 TTS가 로딩되면 활성화됨
* 페이지를 누르면 상단 네비게이션 바, 하단 네비게이션가 등장
  * 상단 네비게이션 → 메뉴 버튼, 나가기 버튼
  * 하단 네비게이션 → 새로운 캡쳐 시작 버튼. 누르면 카메라로 이동. 이전 캡쳐 내역이 있을 경우 이동할 수 있음
* 메뉴 버튼을 누르면 좌측에서 오버레이 형태로 이전 캡쳐 내역이 이미지 형태로 제시. 스크롤 가능
  * 이미지를 누르면 해당 페이지로 이동. 번역과 TTS 제공. 나머지 UI는 동일
<img width="200" alt="4-1 Loading" src="https://github.com/user-attachments/assets/c7e2af78-7bb8-4467-964c-228e1c68f5a9" />
<img width="200" alt="4-2 Reading Page" src="https://github.com/user-attachments/assets/2c1a3406-2091-4331-8b34-5182d7683958" />
<img width="200" alt="4-3 Reading Page + UI (Second Scan)" src="https://github.com/user-attachments/assets/530cee99-78b7-4acd-90fb-6eecbcd05907" />
<img width="200" alt="4-4 Menu Page" src="https://github.com/user-attachments/assets/540cc06f-266f-4c61-9984-4a31665482f8" />
<img width="200" alt="4-5 Reading Page + UI (Back to the First Scan)" src="https://github.com/user-attachments/assets/ccce4d5b-d152-411d-9dd4-1ea093fa7b7a" />

### 7. 종료 페이지
* 학습 종료 버튼을 누르면 이동
* 학습한 내용 요약, encouraging하는 수치를 보여줌
* 메인 페이지로 돌아가는 버튼이 추후 등장
<img width="200" alt="5-1 Finish" src="https://github.com/user-attachments/assets/11dd3f4a-343a-40e8-b1f7-34dc3345e06f" />
<img width="200"  alt="5-1 Finish - Main button" src="https://github.com/user-attachments/assets/722b3b75-ee29-4fe8-8536-123f2616f7a4" />

