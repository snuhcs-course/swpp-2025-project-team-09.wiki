# What we already wrote in-class

User Story 1:
As a 5-year-old Korean–Vietnamese child in a Korean kindergarten, I want my classroom’s Korean picture books to appear with Vietnamese text and an expressive read-aloud, so that I can follow the same books as my friends and grow my Korean and home-language skills together.

User Story 2:
As a parent, I hope my child feels proud when looking at the learning reports provided by the app and thinks, 'Wow, I've learned so much!' The reason is that I want my child to see their own growth and gain greater motivation.

# New User Stories & Acceptance Criteria

- **A multicultural child should be 5-year-old child in a Korean kindergarten**

### **[본 문서 요약]**

- 유저 스토리와 인수 조건을 바탕으로 한 테스트 케이스 도출 (총 54개)
    - **크게 See와 Tap으로 나누어서 관리**
        - **See:** 해당 UI 요소를 볼 수 있는지 👀
        - **Tap**: 해당 UI 요소를 누를 수 있는지  👇🏻
- **LP, LS, MP, VS, CM, RP, FN**의 7가지 테스트 케이스 유형 존재
    - 그외 케이스는 **[Test Case] 표**에서 확인 및 추가
    
    | **페이지** | **대표 케이스** |
    | --- | --- |
    | **LP (Landing Page, 랜딩 페이지)**   | 앱 로고 See |
    | **LS (Language Selection, 언어 선택 페이지)** | 영어, 베트남어 선택 버튼 See/Tap |
    | **MP (Main Page, 메인 페이지)** | 이전 읽기 목록 See, 재생 버튼 See/Tap |
    | **VS (Voice Selection, 목소리 선택 페이지)** | 여자/남자 목소리 선택 버튼 See/Tap |
    | **CM (Camera and Capture, 카메라 페이지)** | 정렬/조명 조건 충족시 자동 캡처 |
    | **LD (Loading Page, 로딩 페이지)** | 이미지 처리 중 로딩 화면 See |
    | **RP (Reading Page, 책 읽기 페이지)** | 번역 텍스트 박스 See/Tap, 추가 메뉴 See/Tap |
    | **FN (Finish Reading, 읽기 종료 페이지)** | 학습 리포트 See, MP 이동 버튼 See/Tap |

### **[추후 iter에서 추가할 부분 도출]**

- 권한 허용 팝업
- 앱 로딩 안 될 때 띄워줄 팝업 (네트워크, 서버, 리소스, 권한 문제)
- 이전 독서 리스트 들어갈 내용 결정 - 책 표지/제목/읽은 날짜/요약?
    - 아직 읽은 책 없을 때 보여줄 리스트 페이지 디자인 (No book 메시지 띄우는 등)
    - 책 관리 기능 (삭제, 필터링, 정렬)
- 세팅창 내용 결정 및 디자인
- 학습 리포트 보여주는 페이지 디자인

### **[Test Case]**

[KR_TC](https://www.notion.so/27d7d78baf2f81c596c1cb4faaa9c17b?pvs=21)

[EN_TC](https://www.notion.so/27d7d78baf2f81b79e0de4bebd1d7f1d?pvs=21)

### **[User story & Acceptance criteria]**

### **1-1. Landing Page**

- As a user (both multicultural child and their parents), I can **see the app logo** when the app launches, so that I recognize it is starting.
- **User Acceptance Criteria**
    1. **App launch shows logo**
        - **Given** that I open the app,
        - **When** the app is launching,
        - **Then** I should see the StoryBridge logo displayed on the screen,
        - **And** the logo should remain visible until the main page is ready to load.
    2. **App launch without logo (negative case)**
    
    **(1) No internet connection**
    
    - **Given** that I open the app without internet connection,
    - **When** the landing screen appears,
    - **Then** I should see an error message saying “No internet connection,”
    - **And** I should stay on the landing page or get a “Retry” option.
    
    **(2) Backend server not responding**
    
    - **Given** that I open the app with internet access,
    - **When** the app cannot reach the backend server,
    - **Then** I should see an error message saying “Server not responding,”
    - **And** I should be given the option to retry or continue in offline mode if available.
    
    **(3): Logo resource fails to load**
    
    - **Given** that I open the app,
    - **When** the logo image cannot be loaded,
    - **Then** I should see fallback text “StoryBridge” instead of the logo,
    - **And** the app should still proceed to the main page.

### **1-2. Language Selection Page**

- As a multicultural child, I can see the language selection buttons for English and Vietnamese, so that I know which languages I can choose from.
- As a multicultural child, I can choose my preferred language as English, so that I can read and listen to books in a language I understand.
- As a multicultural child, I can choose my preferred language as Vietnamese, so that I can read and listen to books in a language I understand.
- **User Acceptance Criteria**
    1. **Language selection buttons are visible**
        - **Given** that the app has launched,
        - **When** I am on the Language Selection Page,
        - **Then** I should see two buttons labeled “English” and “Vietnamese.”
    2. **English button is chosen**
        - **Given** that the Language Selection Page is displayed,
        - **When** I tap the “English” button,
        - **Then** the app should set my preferred language to English,
        - **And** I should be able to proceed with reading and listening in English.
    3.  **Vietnamese button is chosen**
        - **Given** that the Language Selection Page is displayed,
        - **When** I tap the “Vietnamese” button,
        - **Then** the app should set my preferred language to Vietnamese,
        - **And** I should be able to proceed with reading and listening in Vietnamese.

### **2-1 Main Page**

- **Book selection**
    - As a multicultural child, I can see my previous reading list, so that I can know what I have read before.
    - As a multicultural child, I can see the book covers in my previous reading list, so that I can easily recognize each book.
    - As a multicultural child, I can see the book titles in my previous reading list, so that I can identify the name of each book.
    - As a multicultural child, I can see the reading dates of the books in my previous reading list, so that I can recall when I read them.
    - As a multicultural child, I can tap the `Continue button` on one of the books in my reading list,
    - As a multicultural child, I can tap the `Continue button` on one of the books in my reading list, so that I can continue reading from where I left off.
    - **User Acceptance Criteria**
        1. **Previous reading list is visible**
            - **Given** that I am on the Main Page,
            - **When** I open the Book Selection section,
            - **Then** I should see my previous reading list.
        2. **Book covers are visible**
            - **Given** that my previous reading list is displayed,
            - **When** I look at the list,
            - **Then** I should see the cover image for each book.
        3. **Book titles are visible**
            - **Given** that my previous reading list is displayed,
            - **When** I look at the list,
            - **Then** I should see the title of each book.
        4. **Reading dates are visible**
            - **Given** that my previous reading list is displayed,
            - **When** I look at the list,
            - **Then** I should see the reading date for each book.
        5. **Continue button is visible**
            - **Given** that my previous reading list is displayed,
            - **When** I look at the list,
            - **Then** I should see a Continue button for each book.
        6. **Continue button works**
            - **Given** that my previous reading list is displayed,
            - **When** I tap the Continue button on one of the books,
            - **Then** the app should open that book,
            - **And** I should continue reading from where I left off.
- **Settings**
    - As a multicultural child, I can see the `Settings button` on the Main Page, so that I know I can change the app’s settings.
    - As a multicultural child, I can tap the `Settings button`, so that I can open the Settings Page and adjust preferences (e.g., language, voice).
    - **User Acceptance Criteria**
        1. **Settings button is visible**
            - **Given** that I am on the Main Page,
            - **When** I look at the screen,
            - **Then** I should see a Settings button.
        2. **Settings button works**
            - **Given** that I am on the Main Page,
            - **When** I tap the Settings button,
            - **Then** the app should navigate to the Settings Page,
            - **And** I should be able to adjust preferences such as language and voice.
- **Start New Reading button**
    - As a multicultural child, I can see the `Start New Reading button` on the Main Page, so that I know I can begin reading a new book.
    - As a multicultural child, I can tap the `Start New Reading button`, so that I can scan and read new books.
    - **User Acceptance Criteria**
        1. **Start New Reading button is visible**
            - **Given** that I am on the Main Page,
            - **When** I look at the screen,
            - **Then** I should see a Start New Reading button.
        2. **Start New Reading button works**
            - **Given** that I am on the Main Page,
            - **When** I tap the Start New Reading button,
            - **Then** the app should navigate to the Camera Page,
            - **And** I should be able to start scanning a new book.

### **3-1 Choose Voice**

- As a multicultural child, I can see the male voice option, so that I know I can listen to books with a male narrator.
- As a multicultural child, I can tap the male voice option, so that I can set the narration voice to male.
- As a multicultural child, I can see the female voice option, so that I know I can listen to books with a female narrator.
- As a multicultural child, I can tap the female voice option, so that I can set the narration voice to female.
- **User Acceptance Criteria**
    1. **Male voice option visible**
        - **Given** that I am on the Choose Voice Page,
        - **When** the page loads,
        - **Then** I should see the male voice option.
    2. **Male voice option selected**
        - **Given** that I am on the Choose Voice Page,
        - **When** I tap the male voice option,
        - **Then** the app should set the narration voice to male.
    3. **Female voice option visible**
        - **Given** that I am on the Choose Voice Page,
        - **When** the page loads,
        - **Then** I should see the female voice option.
    4. **Female voice option selected**
        - **Given** that I am on the Choose Voice Page,
        - **When** I tap the female voice option,
        - **Then** the app should set the narration voice to female.

### **3-2 Camera**

- As a multicultural child, I can open the camera view, so that I can see the book page I want to scan.
- As a multicultural child, I can see a guide that says "Fit the page to the screen," so that I can position the page correctly.
- **User Acceptance Criteria**
    1. **Camera view opens**
        - **Given** that I tapped Start New Reading,
        - **When** the Camera Page opens,
        - **Then** I should see the live camera preview.
    2. **Guide message for fitting page**
        - **Given** that I am on the Camera Page,
        - **When** the app detects the book is not aligned,
        - **Then** I should see a guide message “Fit the page to the screen.”

### **3-3 Adjust Position & Angle**

- As a multicultural child, I can see a guide that says “Adjust Camera Position" so that I can position the page correctly.
- **User Acceptance Criteria**
    1. **Guide message for position & angle**
        - **Given** that I am on the Camera Page,
        - **When** the app detects the book is tilted or not centered,
        - **Then** I should see a guide message “Adjust Camera Position.”

### **3-4 Adjust Lighting**

- As a multicultural child, I can see a guide that says “Too Dark" so that I can adjust the lighting around the book.
- As a multicultural child, I can see a guide that says “Too Bright" so that I can adjust the lighting around the book.
- **User Acceptance Criteria**
    1. **Lighting too dark**
        - **Given** that I am on the Camera Page,
        - **When** the app detects low brightness,
        - **Then** I should see a guide message “Too Dark.”
    2. **Lighting too bright**
        - **Given** that I am on the Camera Page,
        - **When** the app detects high brightness,
        - **Then** I should see a guide message “Too Bright.”

### **3-5 Capture**

- As a multicultural child, I can capture the page automatically without pressing a button, so that I can scan easily.
- As a multicultural child, I can see a `Go Reading button`, so that I know the page was captured successfully.
- As a multicultural child, I can tap a `Go Reading button`, so that I can proceed to the Loading Page.
- **User Acceptance Criteria**
    1. **Page is captured automatically**
        - **Given** that I am on the Camera Page,
        - **When** the app detects the page is properly aligned and well-lit,
        - **Then** the app should capture the page automatically without me pressing a button.
    2. **`Go Reading button` appears**
        - **Given** that a page has been successfully captured,
        - **When** the capture is complete,
        - **Then** I should see a `button Go Reading`,
        - **And** I should know the capture process was successful.
    3. **`Go Reading button` works**
        - **Given** that the “Go Reading” button is displayed,
        - **When** I tap the button,
        - **Then** the app should navigate to the Loading Page.

### **4-1 Loading**

- As a multicultural child, I can see a loading animation after capture, so that I know the app is processing my page.
- **User Acceptance Criteria**
    1. **Loading animation after capture**
        - **Given** that I have captured a page,
        - **When** the app is processing the scanned page (e.g., OCR, translation),
        - **Then** I should see a loading animation,
        - **And** I should know the app is working on my page.

### **4-2 Reading Page**

- As a multicultural child, I can see the page which I scanned, so that I can see the original Korean text.
- As a multicultural child, I can see the page which I scanned, so that I can see the illustration of the book.
- As a multicultural child, I can see the translated text box next to the Korean text box, so that I can understand the story in my language.
- As a multicultural child, I can tap the translated text box, so that I can listen to the books.
- As a multicultural child, I can tap the translated text box twice, so that I can stop listen to the books.
- **User Acceptance Criteria**
    1. **Original Korean text is visible**
        - **Given** that I am on the Reading Page,
        - **When** the scanned page is displayed,
        - **Then** I should see the original Korean text.
    2. **Illustration is visible**
        - **Given** that I am on the Reading Page,
        - **When** the scanned page is displayed,
        - **Then** I should see the illustration of the book.
    3. **Translated text box is visible**
        - **Given** that I am on the Reading Page,
        - **When** the translated text is displayed,
        - **Then** I should see the translated text box next to the Korean text box.
    4. **Tap translated text box once**
        - **Given** that I am on the Reading Page,
        - **When** I tap the translated text box once,
        - **Then** the app should start reading the translated text aloud.
    5. **Tap translated text box twice**
        - **Given** that I am on the Reading Page,
        - **When** I tap the translated text box twice,
        - **Then** the app should stop reading aloud.

### **4-2 Reading Page + UI (First scan)**

- As a multicultural child, I can tap the page which I scanned, so that I can see additional menus.
- As a multicultural child, I can see the `hamburger menu button`, so that I know I can open Menu Page.
- As a multicultural child, I can tap the `hamburger menu button`, so that I can open the previous pages side tab.
- As a multicultural child, I can see the `Finish Reading button`, so that I know I can end the session.
- As a multicultural child, I can tap the `Finish Reading button`, so that I can complete my current reading.
- As a multicultural child, I can see the `Start New Capture button`, so that I know I can add another page.
- As a multicultural child, I can tap the `Start New Capture button`, so that I can scan a new page.
- **User Acceptance Criteria**
    1. **Tap page to reveal menus**
        - **Given** that I am on the Reading Page,
        - **When** I tap the scanned page,
        - **Then** I should see additional menus.
    2. **Hamburger menu button visible**
        - **Given** that I tapped the page and menus are displayed,
        - **When** I look at the menu options,
        - **Then** I should see the hamburger menu button.
    3. **Hamburger menu button works**
        - **Given** that the hamburger menu button is visible,
        - **When** I tap the hamburger menu button,
        - **Then** the side tab of previous pages should open.
    4. **Finish Reading button visible**
        - **Given** that I tapped the page and menus are displayed,
        - **When** I look at the menu options,
        - **Then** I should see the Finish Reading button.
    5. **Finish Reading button works**
        - **Given** that the Finish Reading button is visible,
        - **When** I tap the Finish Reading button,
        - **Then** the reading session should be completed.
    6. **Start New Capture button visible**
        - **Given** that I tapped the page and menus are displayed,
        - **When** I look at the menu options,
        - **Then** I should see the Start New Capture button.
    7. **Start New Capture button works**
        - **Given** that the Start New Capture button is visible,
        - **When** I tap the Start New Capture button,
        - **Then** the app should navigate back to the Camera Page to scan a new page.

### **4-2 Reading Page + UI (Second scan)**

- As a multicultural child, I can see the `left arrow button`, so that I know I can read the previous page.
- As a multicultural child, I can tap the `left arrow button`, so that I can read the previous page.
- **User Acceptance Criteria**
    1. **Left arrow button visible**
        - **Given** that I am on the Reading Page with more than one scanned page,
        - **When** I look at the navigation controls,
        - **Then** I should see a left arrow button.
    2. **Left arrow button works**
        - **Given** that the left arrow button is visible,
        - **When** I tap the left arrow button,
        - **Then** the app should navigate to the previous page.

### **4-3 Menu Page**

- As a multicultural child, I can see the side tab of previous pages, so that I can choose the page I want to read.
- As a multicultural child, I can tap the page of side tab of previous pages, so that I can choose the page I want to read.
- As a multicultural child, I can see the `close button` of the side tab, so that I know I can go back to the reading.
- As a multicultural child, I can tap the `close button` of the side tab, so that I can go back to the reading.
- **User Acceptance Criteria**
    1. **Side tab visible**
        - **Given** that I opened the hamburger menu,
        - **When** the side tab is displayed,
        - **Then** I should see a list of previously scanned pages.
    2. **Tap page in side tab**
        - **Given** that the side tab of previous pages is visible,
        - **When** I tap one of the pages in the list,
        - **Then** the app should display the selected page in the Reading Page.
    3. **Close button visible**
        - **Given** that the side tab is open,
        - **When** I look at the side tab controls,
        - **Then** I should see a close button.
    4. **Close button works**
        - **Given** that the side tab is open,
        - **When** I tap the close button,
        - **Then** the side tab should close,
        - **And** the Reading Page should remain visible.

### **4-4 Reading Page + UI (Back to the First Scan)**

- As a multicultural child, I can see the `left arrow button`, so that I know I can read the previous page.
- As a multicultural child, I can tap the `left arrow button`, so that I can read the previous page.
- As a multicultural child, I can see the `right arrow button`, so that I know I can read the next page.
- As a multicultural child, I can tap the `right arrow button`, so that I can read the next page.
- **User Acceptance Criteria**
    1. **Left arrow button visible**
        - **Given** that I am on the Reading Page with more than one scanned page,
        - **When** I look at the navigation controls,
        - **Then** I should see a left arrow button.
    2. **Left arrow button works**
        - **Given** that the left arrow button is visible,
        - **When** I tap the left arrow button,
        - **Then** the app should navigate to the previous page.
    3. **Right arrow button visible**
        - **Given** that I am on the Reading Page with more than one scanned page,
        - **When** I look at the navigation controls,
        - **Then** I should see a right arrow button.
    4. **Right arrow button works**
        - **Given** that the right arrow button is visible,
        - **When** I tap the right arrow button,
        - **Then** the app should navigate to the next page.

### **5-1 Finish**

- As a multicultural child, I can see learning reports, so that I can check my reading progress.
- As a multicultural child, I can see badges I got, so that I feel rewarded for my reading.
- **User Acceptance Criteria**
    1. **Learning reports visible**
        - **Given** that I have finished a reading session,
        - **When** the Finish Page loads,
        - **Then** I should see a learning report showing my reading progress.
    2. **Badges visible**
        - **Given** that I have finished a reading session,
        - **When** the Finish Page loads,
        - **Then** I should see the badges I earned,
        - **And** I should feel rewarded for my reading.

### **5-2 Finish - Main Button**

- As a multicultural child, I can see the `Go Back to Main button`, so that I know I can go back to the Main Page after reading.
- As a multicultural child, I can tap the `Go Back to Main button`, so that I can go back to the Main Page after reading.
- **User Acceptance Criteria**
    1. **Go Back to Main button visible**
        - **Given** that I am on the Finish Page,
        - **When** I look at the screen,
        - **Then** I should see a button labeled “Go Back to Main.”
    2. **Go Back to Main button works**
        - **Given** that I am on the Finish Page,
        - **When** I tap the “Go Back to Main” button,
        - **Then** the app should navigate back to the Main Page.