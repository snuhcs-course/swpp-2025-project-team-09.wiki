# Project: StoryBridge
### **Table of Contents**
- [1. Document Revision History](#1-document-revision-history)
- [2. Project Abstract](#2-project-abstract)
- [3. Customer](#3-customer)
- [4. Competitive Landscape](#4-competitive-landscape)
- [5. Functional Requirements](#5-functional-requirements)
  - [5.1 Summary](#51-summary)
  - [5.2 Main Test Cases](#52-test-cases)
  - [5.3 User story & Acceptance criteria](#53-user-story--acceptance-criteria)
- [6. Non-functional Requirements](#6-non-functional-requirements)
- [7. User Interface Requirements](#7-user-interface-requirements)
  - [7.1 Figma Prototype](#71-figma-prototype)
  - [7.2 App Flow & UI Specification](#72-app-flow--ui-specification)


# 1. Document Revision History
|Version|Date|Description|
|---|---|---|
|Rev 1.0|2025-10-4|Initial version|
|Rev 1.1|2025-10-5|Pages Integration|
|Rev 1.2|2025-10-19|Update Test cases to align with new flow|
|Rev 1.2|2025-11-2|Minor revision on voice selection|

# 2. Project Abstract
**StoryBridge** is a software solution designed to ensure inclusive storytime for multicultural children who find Korean difficult to understand in Korean kindergartens. Recognizing that nearly all classroom books are exclusively in Korean, StoryBridge transforms physical Korean picture books into interactive, translated reading experiences in a child’s preferred non-Korean language. 

This intentional direction fosters linguistic and cognitive growth. A strong home-language foundation is critical for cognitive, linguistic, and socio-emotional development, often leading to comparable or superior literacy in the majority language. StoryBridge ensures multicultural children can access the same classroom books for better comprehension and engagement.

### Main Features

**Automatic Page Capture**: Utilizes the CameraX API with edge/blur detection for automatic, hands-free page capture, accommodating the difficulty children have holding a book and a device.

**OCR and Translation**: Naver OCR extracts text and bounding boxes for accurate placement of translated overlays near the original Korean text. GPT-3.5 handles the translation due to its multilingual strength.

**Emotional Text-to-Speech (TTS)**: The system employs a prompt-based approach using GPT-3.5 to infer dynamic emotional context from the translated text. This analysis generates fine-grained prompts (e.g., "whisper suspensefully") to vocalize the story with appropriate feeling, maximizing engagement.

## 3. Customer

| Category | Description |
|:---------:|--------------|
| **General Audience** | Families and educators seeking inclusive reading solutions for children from multicultural backgrounds in Korea. |
| **Primary Target Users** | Multicultural **kindergarten children (ages 5–7)** who find **Korean picture books difficult to understand**, along with their parents and **kindergarten teachers** who support bilingual learning. |
| **Specific Use Case** | StoryBridge is primarily used **in kindergarten classrooms** where Korean and multicultural children read together. When other students read Korean storybooks, StoryBridge enables multicultural children to follow the same book **in their native language with emotional narration**, helping them participate equally in shared reading sessions. |
| **Usage Goal** | To enhance comprehension, inclusion, and emotional connection through **real-time translation and expressive TTS**, bridging language gaps in early education environments. |

> In essence, StoryBridge promotes inclusive, bilingual storytelling environments that help multicultural children in Korea enjoy reading together with their peers.

## 4. Competitive Landscape

### 4.1 Identify Market Competitors
StoryBridge operates in the **“Phygital” (Physical + Digital) interactive children's book market**, where the main competitors focus on digital-only or fixed-content reading platforms.  
However, StoryBridge is designed specifically for **early education environments (kindergartens)** to support **inclusive bilingual reading sessions**.

| Competitor Type | Example | Description |
|-----------------|----------|-------------|
| **Digital Content Libraries** | Epic!, ReadingIQ, Vooks | Subscription-based access to curated digital eBooks and audiobooks. These platforms are designed for home use rather than group reading in classrooms. |
| **AR/XR Book Providers** | National Library for Children and Young Adults – *XR Book Play* | Offers pre-produced AR/XR books that require specific content and hardware, limiting accessibility for kindergartens. |
| **Enhanced Reading Apps** | Kindle, Apple Books | Digital reproductions of popular books with simple read-aloud features. Not optimized for educational or bilingual classroom settings. |

### 4.2 Feature Comparison

| Features | Epic! | XR Book Play | StoryBridge |
|-----------|:-----:|:-------------:|:------------:|
| Supports any physical Korean picture book | X | X | O |
| Emotionally expressive TTS (for young children) | X | X | O |
| Real-time multilingual translation | X | △ | O |
| Classroom-friendly use (no subscription or extra device) | X | X | O |
| Encourages shared physical reading in kindergarten | X | X | O |


### 4.3 Key Differentiation

| Differentiation Factor | StoryBridge’s Unique Feature | Competitors’ Limitation |
|------------------------|------------------------------|-------------------------|
| **Content Flexibility** | Works with *any* Korean physical picture book already available in kindergartens. | Requires purchasing new AR/XR-compatible or subscription-based digital books. |
| **Classroom Integration** | Enables multicultural and Korean children to read together in the same classroom through bilingual storytelling. | Designed mainly for individual, digital reading experiences. |
| **Emotional TTS** | Emotionally expressive narration designed for 5–7-year-old listeners, maintaining attention and empathy. | Monotone or mechanical voices lacking emotional engagement. |
| **Cost Efficiency** | No subscription or proprietary device needed — uses existing physical books and tablets. | Ongoing subscription fees or additional hardware required. |

> StoryBridge differentiates itself by transforming **any physical picture book** into an **interactive bilingual experience** suitable for **kindergarten classrooms**. 
>
> Unlike digital-only platforms with fixed content or costly subscriptions, StoryBridge promotes **inclusive, shared reading** between multicultural and Korean children — supporting early emotional and linguistic development in real educational settings.

# 5. Functional Requirements
## 5.1 Summary
* The user persona is a multicultural child who is a 5-year-old child in a Korean kindergarten.
* The total number of required test cases is 54.
  * Test Case Structure and Categorization
  * user stories are categorized into two main action types: **See** and **Tap**
    * **See:** The user should be able to see the specific UI element. 👀
    * **Tap**: The user should be able to tap/press the specific UI element, and the expected action should follow. 👇🏻

## 5.2 Main Test Cases

| **Page** | **Main Test Cases** |
|-----------|--------------------|
| **LP (Landing Page)** | App logo — *See* |
| **LS (Language Selection)** | English/Chinese selection buttons — *See / Tap* |
| **MP (Main Page)** | Previous reading list — *See*; Book covers — *See / Tap*; Discard button — *See / Tap*; Start New Reading button — *See / Tap* |
| **CI (Cover Instruction)** | Instruction text — *See*; Start button — *See / Tap* |
| **CC (Camera - Cover)** | Auto-capture when alignment/lighting conditions are met; Next button — *See / Tap* |
| **VS (Voice Selection)** | Female/Male voice selection buttons — *See / Tap* |
| **CNI (Content Instruction)** | Instruction text — *See*; Start button — *See / Tap* |
| **CCT (Camera - Content)** | Auto-capture when alignment/lighting conditions are met; Go Reading button — *See / Tap* |
| **LD (Loading Page)** | Loading screen while processing image — *See* |
| **RP (Reading Page)** | Translated text box — *See / Tap*; Additional menu — *See / Tap* |
| **FR (Finish - Report)** | Learning report — *See*; Next button — *See / Tap* |
| **SD (Save Decision)** | "Do you want to save this session?" — *See*; YES/NO buttons — *See / Tap* |
| **GM (Go Back to Main)** | Go Back to Main button — *See / Tap* |

* [Full Test Case Table](https://plump-link-8e8.notion.site/27d7d78baf2f81b79e0de4bebd1d7f1d?v=27d7d78baf2f814cbc15000c09d66651&source=copy_link)
  * Final User Acceptance Test Cases will be determined within those cases

## 5.3 User story & Acceptance criteria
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

- As a multicultural child, I can see the language selection buttons for English and Chinese, so that I know which languages I can choose from.
- As a multicultural child, I can choose my preferred language as English, so that I can read and listen to books in a language I understand.
- As a multicultural child, I can choose my preferred language as Chinese, so that I can read and listen to books in a language I understand.
- **User Acceptance Criteria**
    1. **Language selection buttons are visible**
        - **Given** that the app has launched,
        - **When** I am on the Language Selection Page,
        - **Then** I should see two buttons labeled “English” and “Chinese.”
    2. **English button is chosen**
        - **Given** that the Language Selection Page is displayed,
        - **When** I tap the “English” button,
        - **Then** the app should set my preferred language to English,
        - **And** I should be able to proceed with reading and listening in English.
    3.  **Chinese button is chosen**
        - **Given** that the Language Selection Page is displayed,
        - **When** I tap the “Chinese” button,
        - **Then** the app should set my preferred language to Chinese,
        - **And** I should be able to proceed with reading and listening in Chinese.

### **2-1 Main Page**

- **Book selection**
    - As a multicultural child, I can see my previous reading list, so that I can know what I have read before.
    - As a multicultural child, I can see the book covers in my previous reading list, so that I can easily recognize each book.
    - As a multicultural child, I can see the book titles in my previous reading list, so that I can identify the name of each book.
    - As a multicultural child, I can see the reading dates of the books in my previous reading list, so that I can recall when I read them.
    - As a multicultural child, I can tap on a book cover, so that I can continue reading from where I left off.
    - As a multicultural child, I can see the `Discard button` on each book in my reading list, so that I know I can remove previous reading sessions.
    - As a multicultural child, I can tap the `Discard button`, so that I can delete a previous reading session from my list.
    - **User Acceptance Criteria**
        1. **Previous reading list is visible**
            - **Given** that I am on the Main Page,
            - **When** I open the Book Selection section,
            - **Then** I should see my previous reading list,
            - **And** the most recently read books should appear first.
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
        5. **Book cover is tappable**
            - **Given** that my previous reading list is displayed,
            - **When** I tap on a book cover,
            - **Then** the app should open that book,
            - **And** I should continue reading from where I left off.
        6. **Discard button is visible**
            - **Given** that my previous reading list is displayed,
            - **When** I look at the list,
            - **Then** I should see a Discard button for each book.
        7. **Discard button works**
            - **Given** that my previous reading list is displayed,
            - **When** I tap the Discard button on one of the books,
            - **Then** that reading session should be removed from my previous reading list.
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

### **3-1 Cover Instruction**

- As a multicultural child, I can see the instruction "Take a photo of your book cover," so that I know what to do next.
- As a multicultural child, I can see the `Start button`, so that I know I can begin taking a photo.
- As a multicultural child, I can tap the `Start button`, so that I can proceed to the camera to take a photo of the book cover.
- **User Acceptance Criteria**
    1. **Cover instruction visible**
        - **Given** that I tapped the Start New Reading button on the Main Page,
        - **When** the Cover Instruction Page loads,
        - **Then** I should see the instruction "Take a photo of your book cover."
    2. **Start button visible**
        - **Given** that I am on the Cover Instruction Page,
        - **When** I look at the screen,
        - **Then** I should see a button labeled "Start!"
    3. **Start button works**
        - **Given** that I am on the Cover Instruction Page,
        - **When** I tap the "Start!" button,
        - **Then** the app should navigate to the Camera Page for taking a photo of the book cover.

### **3-2 Camera (Cover)**

- As a multicultural child, I can open the camera view, so that I can see the book cover I want to scan.
- As a multicultural child, I can see a guide that says "Fit the page to the screen," so that I can position the cover correctly.
- As a multicultural child, I can capture the cover automatically without pressing a button, so that I can scan easily.
- As a multicultural child, I can see a `Next button`, so that I know the cover was captured successfully.
- As a multicultural child, I can tap the `Next button`, so that I can proceed to the Voice Selection Page.
- **User Acceptance Criteria**
    1. **Camera view opens for cover**
        - **Given** that I tapped the Start button on the Cover Instruction Page,
        - **When** the Camera Page opens,
        - **Then** I should see the live camera preview.
    2. **Guide message for fitting cover**
        - **Given** that I am on the Camera Page for taking a photo of the book cover,
        - **When** the app detects the cover is not aligned,
        - **Then** I should see a guide message "Fit the page to the screen."
    3. **Cover is captured automatically**
        - **Given** that I am on the Camera Page for taking a photo of the book cover,
        - **When** the app detects the cover is properly aligned and well-lit,
        - **Then** the app should capture the cover automatically without me pressing a button.
    4. **Next button appears**
        - **Given** that the book cover has been successfully captured,
        - **When** the capture is complete,
        - **Then** I should see a "Next" button,
        - **And** I should know the capture process was successful.
    5. **Next button works**
        - **Given** that the "Next" button is displayed,
        - **When** I tap the button,
        - **Then** the app should navigate to the Voice Selection Page.

### **3-3 Voice Selection**

- As a multicultural child, I can see the male voice option, so that I know I can listen to books with a male narrator.
- As a multicultural child, I can tap the male voice option, so that I can set the narration voice to male.
- As a multicultural child, I can see the female voice option, so that I know I can listen to books with a female narrator.
- As a multicultural child, I can tap the female voice option, so that I can set the narration voice to female.
- **User Acceptance Criteria**
    1. **Male voice option visible**
        - **Given** that I have captured the book cover,
        - **When** the Voice Selection Page loads,
        - **Then** I should see the male voice option.
    2. **Male voice option selected**
        - **Given** that I am on the Voice Selection Page,
        - **When** I tap the male voice option,
        - **Then** the app should set the narration voice to male,
        - **And** I should proceed to the Content Instruction Page.
    3. **Female voice option visible**
        - **Given** that I have captured the book cover,
        - **When** the Voice Selection Page loads,
        - **Then** I should see the female voice option.
    4. **Female voice option selected**
        - **Given** that I am on the Voice Selection Page,
        - **When** I tap the female voice option,
        - **Then** the app should set the narration voice to female,
        - **And** I should proceed to the Content Instruction Page.

### **3-4 Content Instruction**

- As a multicultural child, I can see the instruction "Now take a photo of the page you are reading!," so that I know what to do next.
- As a multicultural child, I can see the `Start button`, so that I know I can begin taking a photo.
- As a multicultural child, I can tap the `Start button`, so that I can proceed to the camera to take a photo of the page.
- **User Acceptance Criteria**
    1. **Content instruction visible**
        - **Given** that I have selected a voice,
        - **When** the Content Instruction Page loads,
        - **Then** I should see the instruction "Now take a photo of the page you are reading!"
    2. **Start button visible**
        - **Given** that I am on the Content Instruction Page,
        - **When** I look at the screen,
        - **Then** I should see a button labeled "Start!"
    3. **Start button works**
        - **Given** that I am on the Content Instruction Page,
        - **When** I tap the "Start!" button,
        - **Then** the app should navigate to the Camera Page for taking a photo of the page.

### **3-5 Camera (Content) & Capture**

- As a multicultural child, I can open the camera view, so that I can see the page I want to scan.
- As a multicultural child, I can see a guide that says "Fit the page to the screen," so that I can position the page correctly.
- As a multicultural child, I can capture the page automatically without pressing a button, so that I can scan easily.
- As a multicultural child, I can see a `Go Reading button`, so that I know the page was captured successfully.
- As a multicultural child, I can tap the `Go Reading button`, so that I can proceed to the Loading Page.
- **User Acceptance Criteria**
    1. **Camera view opens for content**
        - **Given** that I tapped the Start button on the Content Instruction Page,
        - **When** the Camera Page opens,
        - **Then** I should see the live camera preview.
    2. **Guide message for fitting page**
        - **Given** that I am on the Camera Page for taking a photo of the page to read,
        - **When** the app detects the page is not aligned,
        - **Then** I should see a guide message "Fit the page to the screen."
    3. **Page is captured automatically**
        - **Given** that I am on the Camera Page for taking a photo of the page to read,
        - **When** the app detects the page is properly aligned and well-lit,
        - **Then** the app should capture the page automatically without me pressing a button.
    4. **Go Reading button appears**
        - **Given** that a page has been successfully captured,
        - **When** the capture is complete,
        - **Then** I should see a "Go Reading" button,
        - **And** I should know the capture process was successful.
    5. **Go Reading button works**
        - **Given** that the "Go Reading" button is displayed,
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

### **5-1 Finish (Report)**

- As a multicultural child, I can see learning reports, so that I can check my reading progress.
- As a multicultural child, I can see the `Next button`, so that I know I can proceed to the next step.
- As a multicultural child, I can tap the `Next button`, so that I can decide whether to save my reading session.
- **User Acceptance Criteria**
    1. **Learning reports visible**
        - **Given** that I have finished a reading session,
        - **When** the Finish Page loads,
        - **Then** I should see a learning report showing my reading progress (pages, word counts, minutes).
    2. **Next button visible**
        - **Given** that I am on the Finish Page,
        - **When** I look at the screen,
        - **Then** I should see a button labeled "Next."
    3. **Next button works**
        - **Given** that I am on the Finish Page,
        - **When** I tap the "Next" button,
        - **Then** the app should navigate to the Save Decision Page.

### **5-2 Save or Discard Decision**

- As a multicultural child, I can see the question "Do you want to save this session?", so that I know I can choose to save or discard my reading session.
- As a multicultural child, I can see the `YES button` and `NO button`, so that I know I can choose whether to save or discard.
- As a multicultural child, I can tap the `YES button`, so that I can save my reading session.
- As a multicultural child, I can tap the `NO button`, so that I can discard my reading session.
- **User Acceptance Criteria**
    1. **Save decision question visible**
        - **Given** that I tapped the "Next" button on the Finish Page,
        - **When** the Save Decision Page loads,
        - **Then** I should see the question "Do you want to save this session?"
    2. **YES and NO buttons visible**
        - **Given** that I am on the Save Decision Page,
        - **When** the page loads,
        - **Then** I should see both a "YES" button and a "NO" button.
    3. **YES button works**
        - **Given** that I am on the Save Decision Page,
        - **When** I tap the "YES" button,
        - **Then** my reading session should be saved,
        - **And** the "Go Back to Main" button should appear.
    4. **NO button works**
        - **Given** that I am on the Save Decision Page,
        - **When** I tap the "NO" button,
        - **Then** my reading session should be discarded,
        - **And** the "Go Back to Main" button should appear.

### **5-3 Go Back to Main**

- As a multicultural child, I can see the `Go Back to Main button` after making a save/discard decision, so that I know I can return to the Main Page.
- As a multicultural child, I can tap the `Go Back to Main button`, so that I can go back to the Main Page.
- **User Acceptance Criteria**
    1. **Go Back to Main button visible**
        - **Given** that I have tapped either "YES" or "NO" on the Save Decision Page,
        - **When** the decision is processed,
        - **Then** I should see a button labeled "Go Back to Main."
    2. **Go Back to Main button works**
        - **Given** that the "Go Back to Main" button is visible,
        - **When** I tap the "Go Back to Main" button,
        - **Then** the app should navigate back to the Main Page.

# 6. Non-functional Requirements
## **Performance and Response Latency**
- **Goal**: Minimize the time delay between a user capturing a page and the system delivering the interactive audio/visual experience.
- **Optimization**: Introduce parallel processing in the translation-emotion analysis-TTS (Text-to-Speech) pipeline. This will allow the system to initiate emotional analysis and TTS generation immediately after the translation output is received, significantly reducing the overall perceived response latency.
## **Security**
- **Goal**: Customers data will be encrypted when stored, and will not be accessible to third-parties without customers consent.

# 7. User Interface Requirements
## 7.1 Figma Prototype
### [Figma Design Page](https://www.figma.com/design/1K4tYXBMTXyl9ryiw0ypWV/%EC%99%80%EC%9D%B4%EC%96%B4%ED%94%84%EB%A0%88%EC%9E%84-%EC%B4%88%EC%95%88?node-id=21-12&p=f&t=Wi7fr4yikOwmhsYz-0)
<img width="564" height="706" alt="Figma Desing Page" src="https://github.com/user-attachments/assets/7ff6b0b0-f765-4334-b25b-6e1312303372" />

### [Figma Prototype](https://www.figma.com/proto/1K4tYXBMTXyl9ryiw0ypWV/%EC%99%80%EC%9D%B4%EC%96%B4%ED%94%84%EB%A0%88%EC%9E%84?node-id=117-6&p=f&t=ezZM7gR19YVBguUu-0&scaling=min-zoom&content-scaling=fixed&page-id=117%3A2&starting-point-node-id=117%3A4&show-proto-sidebar=1)
<img width="564" alt="2-1 Main Page" src="https://github.com/user-attachments/assets/f5dcda9b-60a0-416c-b945-f01e49682519" />

## 7.2 App Flow & UI Specification
### 1. Landing Page
* A service named "STORY BRIDGE" appears
* **handling of failure cases**: If there is no internet connection, the service will show pop-up alerting the user that an internet connection is required to proceed.
  * Failure cases will be handled in iteration 3 (TBD)
<img width="200" alt="1-1  Landing Page " src="https://github.com/user-attachments/assets/b5fd895e-2cae-42ae-aa50-3acde1c21e14" />

### 2. Language Selection Page
* A text prompt appears asking for the native language (or mother tongue).
  * Language buttons for the languages supported by the service appear. Tapping a button moves to the main page.
  * Currently supporting English and Chinese.
* This screen appears only when the app is launched for the first time. The language can be changed later in Settings.
<img width="200" alt="1-2  Language Selection Page-1" src="https://github.com/user-attachments/assets/1954f86b-dd09-4920-ba8b-ada375970410" />

### 3. Main Page
* Top Navigation Bar
   * A button to access the Settings screen is located on the right.
* Below the title "Previous Sessions," past learning records are displayed in a card format.
* The book cover image, title (name), and learning date are shown.
* Tapping a book cover allows you to continue reading from where you left off.
* Each book card has a Discard button (trash icon) to remove the reading session from the list.
* The most recently read books appear first.
* Start New Reading button at the bottom to begin a new reading session.
<img width="200" alt="2-1 Main Page" src="https://github.com/user-attachments/assets/e5cbadb7-674d-40f1-92d3-000aea3e6b1f" />

### 4. Cover Instruction Page
* Instruction text "Take a photo of your book cover" is displayed.
* A Start! button appears at the bottom.
* Tapping the Start! button navigates to the Camera Page for taking a photo of the book cover.
<img width="200" alt="3-1 Cover" src="https://github.com/user-attachments/assets/05572267-5249-4774-aada-b8e8fa80b0a4" />


### 5. Camera Page
* Used for both cover and content page capture.
* Automatic capture and warping in conjunction with the camera API.
* **handling of failure cases**: An instructional message is displayed in the position of the bottom button (e.g., "Fit the page to the screen").
* For cover capture: Once the capture is complete, a "Next" button appears.
* For content capture: Once the capture is complete, a "Go Reading" button appears.
<img width="200"  alt="3-2 Camera" src="https://github.com/user-attachments/assets/da370be9-63c9-4bf9-b727-64fe0d9b5882" />
<img width="200"  alt="3-3 Adjust Position   Angle" src="https://github.com/user-attachments/assets/b90be5a9-26fa-4459-81e1-2efc8d2ff3eb" />
<img width="200"  alt="3-4 Adjust Lighting-1" src="https://github.com/user-attachments/assets/8cf8088d-e77b-4420-ae89-684fd4f755d5" />
<img width="200"  alt="3-4 Adjust Lighting" src="https://github.com/user-attachments/assets/bd9dd78e-eb66-434c-92df-294f99d0f311" />
<img width="200"  alt="3-5 Capture" src="https://github.com/user-attachments/assets/11e1bee6-72ac-4e78-add0-2333a149a79e" />

### 6. Voice Selection Page
* Similar layout to Language Selection Page.
* User can choose their voice preference for every reading session.
* Male and Female voice options are displayed.
* Before selecting, the user can preview each voice reading the extracted book title aloud, helping them decide which tone they prefer.
* After selection, navigates to the Content Instruction Page.
<img width= "200" alt="3-3 Voice (confirmed)" src="https://github.com/user-attachments/assets/5b3de5e4-06e7-4600-9467-dea8399311e1" />

### 7. Content Instruction Page
* Instruction text "Now take a photo of the page you are reading!" is displayed.
* A Start! button appears at the bottom.
* Tapping the Start! button navigates to the Camera Page for taking a photo of the content page.
<img width="200" alt="3-1 Content" src="https://github.com/user-attachments/assets/a3762fb7-df89-4b3d-b164-376368c06adf" />

### 8. Loading Page
* A loading animation is displayed while the app processes the scanned page.
* OCR extraction, translation, and TTS preparation occur during this time.
<img width="200" alt="4-1 Loading" src="https://github.com/user-attachments/assets/6a2559ea-a916-4090-9489-0722bc6792f8" />

### 9. Reading Page
* The translated text is presented on a black, translucent background.
* A Text-to-Speech (TTS) button is located in the top-right corner of the text box. It is initially disabled and becomes active once the TTS function has loaded.
* Tapping the page reveals the top and bottom navigation bars.
  * Top Navigation Bar: Contains a Menu button and an Exit button.
  * Bottom Navigation Bar: Contains a Start New Capture button. Tapping this button moves to the camera screen. If there are previous capture records, a button or option to navigate to them will also be available (implicitly needed for navigation to past captures).
* Tapping the Menu button opens an overlay from the left, showing previous capture history as images. This section is scrollable.
  * Tapping an image navigates the user to that specific page. Translation and TTS are provided on this page, and the rest of the UI remains the same.
<img width="200" alt="4-2 Reading Page" src="https://github.com/user-attachments/assets/2c1a3406-2091-4331-8b34-5182d7683958" />
<img width="200" alt="4-3 Reading Page + UI (Second Scan)" src="https://github.com/user-attachments/assets/530cee99-78b7-4acd-90fb-6eecbcd05907" />
<img width="200" alt="4-4 Menu Page" src="https://github.com/user-attachments/assets/540cc06f-266f-4c61-9984-4a31665482f8" />
<img width="200" alt="4-5 Reading Page + UI (Back to the First Scan)" src="https://github.com/user-attachments/assets/ccce4d5b-d152-411d-9dd4-1ea093fa7b7a" />

<img width="200" alt="4-2 Reading (4)" src="https://github.com/user-attachments/assets/5e1107e5-d68c-4fc4-864e-3173e7526282" />
<img width="200" alt="4-2 Reading (3)" src="https://github.com/user-attachments/assets/9e1fc851-38ec-48d5-a67d-dc21260a31fb" />
<img width="200" alt="4-2 Reading (2)" src="https://github.com/user-attachments/assets/154a34d6-ff4e-438c-b545-63660ddddc14" />



### 10. Finish - Report
* Click the Finish Reading button to navigate to this page.
* A learning report is displayed showing reading progress (pages, word counts, minutes).
* Congratulations message "Congratulations! You achieved..." appears.
* A Next button appears at the bottom to proceed to the Save Decision Page.
<img width="200" alt="5-1 Finish" src="https://github.com/user-attachments/assets/11dd3f4a-343a-40e8-b1f7-34dc3345e06f" />

### 11. Save Decision Page
* Question "Do you want to save this session?" is displayed.
* Two buttons appear: YES and NO.
* Tapping YES saves the reading session to the previous reading list.
* Tapping NO discards the reading session.
* After making a decision, the Go Back to Main button appears at the bottom.
<img width="200"  alt="5-1 Finish - Main button" src="https://github.com/user-attachments/assets/722b3b75-ee29-4fe8-8536-123f2616f7a4" />