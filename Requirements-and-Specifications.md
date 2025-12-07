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
|Rev 1.2|2025-11-16|Update Test cases and User story & Acception Criterion to align with new flow, update UI implementations|
|Rev 1.3|2025-11-30|Update App FLow & UI Specification|
|Rev 1.3|2025-12-7|Update Functional Requirements, App Flow & UI Specification|

# 2. Project Abstract
**StoryBridge** is a software solution designed to ensure inclusive storytime for multicultural children who find Korean difficult to understand in Korean kindergartens. Recognizing that nearly all classroom books are exclusively in Korean, StoryBridge transforms physical Korean picture books into interactive, translated reading experiences in a child’s preferred non-Korean language. 

This intentional direction fosters linguistic and cognitive growth. A strong home-language foundation is critical for cognitive, linguistic, and socio-emotional development, often leading to comparable or superior literacy in the majority language. StoryBridge ensures multicultural children can access the same classroom books for better comprehension and engagement.

### Main Features

**1. Intelligent Camera Capture**
- Automatic, hands-free page detection and capture to support children who struggle to hold both a book and device  
- Retake capability for quality assurance
- Visual feedback during processing

**2. Multilingual Translation**
- Naver OCR extracts Korean text and bounding box data for accurate placement of overlays  
- GPT-4o-mini provides contextually accurate, multilingual translations (English, Chinese, Vietnamese)  
- Child-friendly language adaptation for easy comprehension
- Translation overlay rendered near original text using extracted bounding boxes

**3. Emotionally Expressive Text-to-Speech (TTS)**
- GPT-4o-mini infers emotional context (e.g., “whisper suspensefully”) from translated text to guide voice delivery  
- Sentiment-aware narration for engaging storytelling
- Multiple voice options (male/female) with preview before reading
- High-quality audio output and individual text segment playback  

**4. Interactive Reading Experience**
- Page-by-page navigation
- Movable translation bounding boxes
- Individual audio segment playback
- Multi-page session support
- Visual reading progress

**5. Story Library**
- Automatic session saving
- Cover image storage
- Session metadata (title, translated title, timestamps)
- Easy access to past stories

**6. Reading Analytics**
- Total pages read tracking
- Total words read counting
- Reading time measurement
- Story keyword extraction
- Visual summary presentation

**7. Onboarding & Preferences**
- Interactive tutorial (10 screens)
- Language selection (initial and changeable)
- Voice preference selection
- Settings management
- Child-friendly UI/UX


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
* The total number of required test cases is 77.

## 5.2 Main Test Cases

This section outlines the comprehensive test scenarios for each screen in the StoryBridge application, derived directly from User Acceptance Testing (UAT) documentation. Each screen's test cases align with the requirements and user stories defined in Section 5.3.

### Testing Approach

All test cases follow the **Given/When/Then** format:
- **Given** - Initial state or precondition
- **When** - User action or event
- **Then** - Expected result or outcome

Test cases are categorized as:
- **Positive** - Expected behavior (happy path)
- **Negative** - Error handling and validation

---

## Screen-by-Screen Test Cases

### Language Selection (LS)

**Purpose:** Initial app setup and language preference

**Total Test Cases:** 5

#### Positive Test Cases

1. **Selecting Reading Preferences**
   - **Given:** User opens the app for the first time
   - **When:** Tap "Vietnamese(Tiếng Việt)" button
   - **Then:** The button changes color

2. **Selecting Reading Preferences**
   - **Given:** User opens the app for the first time
   - **When:** Tap "Chinese(汉语)" button
   - **Then:** The button changes color

3. **Selecting Reading Preferences**
   - **Given:** User opens the app for the first time
   - **When:** Tap "English" button
   - **Then:** The button changes color

4. **Viewing Tutorial**
   - **Given:** User taps "English" button
   - **When:** Tap “Start!” button from the language selection page
   - **Then:** Tutorial page appears

#### Negative Test Cases

1. **Selecting Reading Preferences**
   - **Given:** User opens the app for the first time
   - **When:** Tap "Start"' button without selecting a language 
   - **Then:** See toast message "Please select a language first"

---

### Tutorial Pages

**Purpose:** First-time user onboarding

**Total Test Cases:** 9

#### Positive Test Cases

1. **Viewing Tutorial**
   - **Given:** User taps "English" button
   - **When:** Tap “Start!” button from the language selection page
   - **Then:** Tutorial page appears

2. **Viewing Tutorial**
   - **Given:** "Click "Start Reading!"..." tutorial page is open
   - **When:** Tap "Next" button
   - **Then:** "Take a photo of your book!" tutorial page appears

3. **Viewing Tutorial**
   - **Given:** "Take a photo of your book!" tutorial page is open
   - **When:** Tap "Next" button
   - **Then:** "Select the voice you'd like to hear" tutorial page appears

4. **Viewing Tutorial**
   - **Given:** "Select the voice you'd like to hear" tutorial page is open
   - **When:** Tap "Next" button
   - **Then:** "You can move around the text boxes" tutorial page appears

5. **Viewing Tutorial**
   - **Given:** "You can move around the text boxes" tutorial page is open
   - **When:** Tap "Next" button
   - **Then:** "Click the headphones..." tutorial page appears

6. **Viewing Tutorial**
   - **Given:** "Click the headphones..." tutorial page is open
   - **When:** Tap "Next" button
   - **Then:** "Click arrow buttons..." tutorial page appears

7. **Viewing Tutorial**
   - **Given:** "Click arrow buttons..." tutorial page is open
   - **When:** Tap "Next" button
   - **Then:** "Click "Add New Page"..." tutorial page appears

8. **Viewing Tutorial**
   - **Given:** "Click "Add New Page"..." tutorial page is open
   - **When:** Tap "Next" button
   - **Then:** "Click "Finish Reading"..." tutorial page appears

9. **Viewing Tutorial**
   - **Given:** "Click "Finish Reading"..." tutorial page is open
   - **When:** Tap  "Let's Start!" button
   - **Then:** Main page appears

---

### Main Page (MP)

**Purpose:** Story library and navigation hub

**Total Test Cases:** 10

#### Positive Test Cases

1. **Viewing Tutorial**
   - **Given:** "Click "Finish Reading"..." tutorial page is open
   - **When:** Tap  "Let's Start!" button
   - **Then:** Main page appears

2. **Selecting Reading Preferences**
   - **Given:** User is on the main page
   - **When:** Tap "Start New Reading" button
   - **Then:** Voice selection page appears

3. **Understanding and Revisiting Stories**
   - **Given:** "Do you want to save this session" page is open
   - **When:** Select "Save"  button and tap "Go back to Main" button
   - **Then:** "Session saved!" toggle appears and the main page opens

4. **Understanding and Revisiting Stories**
   - **Given:** "Do you want to save this session" page is open
   - **When:** Select "Save"  button and tap "Go back to Main" button
   - **Then:** The main page shows the newly saved session

5. **Understanding and Revisiting Stories**
   - **Given:** The main page shows the newly saved session
   - **When:** Tap the book cover
   - **Then:** Loading page appears and then the reading page opens

6. **Interacting with Reading Summary**
   - **Given:** "Do you want to save this session" page is open
   - **When:** Tap "Save" button and "Go back to Main" button
   - **Then:** "Session saved!" toggle appears and the main page opens

7. **Understanding and Revisiting Stories**
   - **Given:** Main page is open
   - **When:** Tap trash can icon
   - **Then:** "Delete this?" pop-up appears

8. **Understanding and Revisiting Stories**
   - **Given:** "Delete this?" pop-up appears
   - **When:** Tap "Cancel" button
   - **Then:** Main page appears

9. **Understanding and Revisiting Stories**
   - **Given:** "Delete this?" pop-up appears
   - **When:** Tap "Delete" button
   - **Then:** Main page appears and the reading session is deleted

#### Negative Test Cases

1. **Auto-capturing Pages with Camera**
   - **Given:** "Too blurry!" box appears
   - **When:** Tap "Cancel" button
   - **Then:** Main page appears

---

### Settings

**Purpose:** Language preference management

**Total Test Cases:** 7

#### Positive Test Cases

1. **Selecting Reading Preferences**
   - **Given:** User taps the settings icon
   - **When:** Tap "Vietnamese" button
   - **Then:** "Back to main" button changes to Vietnamese

2. **Selecting Reading Preferences**
   - **Given:** User taps the settings icon
   - **When:** Tap "Chinese" button
   - **Then:** "Back to main" button changes to Chinese

3. **Selecting Reading Preferences**
   - **Given:** User taps the settings icon
   - **When:** Tap "English" button
   - **Then:** "Back to main" button changes to English

4. **Selecting Reading Preferences**
   - **Given:** User taps the settings icon
   - **When:** Tap "Vietnamese" button then "Back to main" button
   - **Then:** The main page is in Vietnamese

5. **Selecting Reading Preferences**
   - **Given:** User taps the settings icon
   - **When:** Tap "Chinese" button then "Back to main" button
   - **Then:** The main page is in Chinese

6. **Selecting Reading Preferences**
   - **Given:** User taps the settings icon
   - **When:** Tap "English" button then "Back to main" button
   - **Then:** The main page is in English

7. **Selecting Reading Preferences**
   - **Given:** User taps the settings icon
   - **When:** Tap "Back to main" button
   - **Then:** Main page appears

---

### Voice Selection (VS)

**Purpose:** Narrator voice preference

**Total Test Cases:** 7

#### Positive Test Cases

1. **Selecting Reading Preferences**
   - **Given:** User is on the main page
   - **When:** Tap "Start New Reading" button
   - **Then:** Voice selection page appears

2. **Selecting Reading Preferences**
   - **Given:** Voice selection page is open
   - **When:** Tap "Man" button
   - **Then:** "Welcome to StoryBridge" audio is played in male voice

3. **Selecting Reading Preferences**
   - **Given:** Voice selection page is open
   - **When:** Tap "Woman" button
   - **Then:** "Welcome to StoryBridge" audio is played in female voice

4. **Selecting Reading Preferences**
   - **Given:** Voice selection page is open
   - **When:** Tap "Man" button then the "Woman" button while the audio is still playing
   - **Then:** Man's voice is stopped, woman's voice starts

5. **Selecting Reading Preferences**
   - **Given:** Voice selection page is open
   - **When:** Tap "Woman" button then the "Man" button while the audio is still playing
   - **Then:** Woman's voice is stopped, man's voice starts

6. **Selecting Reading Preferences**
   - **Given:** Voice selection page is open
   - **When:** Tap "Next" button after choosing voice
   - **Then:** "Take a photo of your book cover" page appears

#### Negative Test Cases

1. **Selecting Reading Preferences**
   - **Given:** Voice selection page is open
   - **When:** Tap "Next" button without choosing voice
   - **Then:** “Please select a voice” toggle appears

---

### Camera Pages

**Purpose:** Image capture for cover and content pages

**Total Test Cases:** 12

#### Positive Test Cases

1. **Auto-capturing Pages with Camera**
   - **Given:** "Take a photo of your book cover" page is open
   - **When:** Tap "Start!" button
   - **Then:** Camera mode opens

2. **Auto-capturing Pages with Camera**
   - **Given:** "Too blurry!" box appears
   - **When:** Tap "Try Again" button
   - **Then:** Camera mode opens

3. **Auto-capturing Pages with Camera**
   - **Given:** Camera mode is open
   - **When:** Aim camera at a book cover
   - **Then:** Book cover is auto-captured

4. **Auto-capturing Pages with Camera**
   - **Given:** "Now, take photos of the book pages" page is open
   - **When:** Tap "Start!" button
   - **Then:** Camera mode opens

5. **Auto-capturing Pages with Camera**
   - **Given:** Top and bottom navigation bars are shown
   - **When:** Tap "Add New Page"
   - **Then:** Camera mode opens

6. **Auto-capturing Pages with Camera**
   - **Given:** Camera mode is open
   - **When:** Aim camera at a book page
   - **Then:** Book page is auto-captured

7. **Understanding and Revisiting Stories**
   - **Given:** Top and bottom navigation bars are shown
   - **When:** Tap "Add New Page"
   - **Then:** Camera mode opens

8. **Understanding and Revisiting Stories**
   - **Given:** Camera mode is opened
   - **When:** Aim camera at a book page with swear words
   - **Then:** Book page is auto-captured

9. **Understanding and Revisiting Stories**
   - **Given:** Top and bottom navigation bars are shown
   - **When:** Tap "Add New Page"
   - **Then:** Camera mode opens

10. **Understanding and Revisiting Stories**
   - **Given:** Camera mode is opened
   - **When:** Aim camera at a book page
   - **Then:** Book page is auto-captured

#### Negative Test Cases

1. **Auto-capturing Pages with Camera**
   - **Given:** Camera mode is open
   - **When:** Take a photo of a wordless scene (not a book cover)
   - **Then:** Loading page appears then the "Too blurry!" box appears

2. **Auto-capturing Pages with Camera**
   - **Given:** Camera mode is opened
   - **When:** Take a photo of a wordless scene (not a book page)
   - **Then:** Loading page appears then the added page appears

---

### Reading Page (RP)

**Purpose:** Interactive story reading experience

**Total Test Cases:** 12

#### Positive Test Cases

1. **Auto-capturing Pages with Camera**
   - **Given:** Reading page is open
   - **When:** Tap on the screen 
   - **Then:** Top and bottom navigation bars appear

2. **Understanding and Revisiting Stories**
   - **Given:** Reading page is open, and audio button is shown
   - **When:** Tap audio button once
   - **Then:** Audio plays

3. **Understanding and Revisiting Stories**
   - **Given:** Reading page is open, and audio plays
   - **When:** Tap audio button again
   - **Then:** Audio stops

4. **Understanding and Revisiting Stories**
   - **Given:** Reading page is open
   - **When:** Tap and drag the text box
   - **Then:** Text box moves

5. **Interacting with Reading Summary**
   - **Given:** Congratulations page is open
   - **When:** Tap on first card
   - **Then:** The card shows the Korean translation

6. **Interacting with Reading Summary**
   - **Given:** Congratulations page is open
   - **When:** Tap on second card
   - **Then:** The card shows the Korean translation

7. **Interacting with Reading Summary**
   - **Given:** Congratulations page is open
   - **When:** Tap on third card
   - **Then:** The card shows the Korean translation, "Next" button appears

8. **Understanding and Revisiting Stories**
   - **Given:** The main page shows the newly saved session
   - **When:** Tap the book cover
   - **Then:** Loading page appears and then the reading page opens

9. **Understanding and Revisiting Stories**
   - **Given:** Reading page is open
   - **When:** Tap on the screen 
   - **Then:** Top and bottom navigation bars appear

10. **Interacting with Reading Summary**
   - **Given:** Congratulations page is open
   - **When:** Tap on first card
   - **Then:** The card shows the Korean translation

11. **Interacting with Reading Summary**
   - **Given:** Congratulations page is open
   - **When:** Tap on second card
   - **Then:** The card shows the Korean translation

12. **Interacting with Reading Summary**
   - **Given:** Congratulations page is open
   - **When:** Tap on third card
   - **Then:** The card shows the Korean translation, "Next" button appears

---

### Summary Page (FR)

**Purpose:** Reading completion and statistics

**Total Test Cases:** 4

#### Positive Test Cases

1. **Viewing Tutorial**
   - **Given:** "Click "Add New Page"..." tutorial page is open
   - **When:** Tap "Next" button
   - **Then:** "Click "Finish Reading"..." tutorial page appears

2. **Viewing Tutorial**
   - **Given:** "Click "Finish Reading"..." tutorial page is open
   - **When:** Tap  "Let's Start!" button
   - **Then:** Main page appears

3. **Understanding and Revisiting Stories**
   - **Given:** Top and bottom navigation bars are shown
   - **When:** Tap "Finish Reading"
   - **Then:** Congratulations page appears

4. **Understanding and Revisiting Stories**
   - **Given:** Top and bottom navigation bars are shown
   - **When:** Tap "Finish Reading"
   - **Then:** Congratulations page appears

---

## Complete User Flow Test Paths

Based on UAT test cases, the following user flows are tested:

### 1. First-Time User Complete Flow
```
Language Selection → Tutorial (7 screens) → Main Page → 
Voice Selection → Camera (Cover) → Camera (Content) → 
Reading Page → Summary → Save Decision → Main Page
```

**Test Coverage:** 
- Language selection validation (1 negative, 4 positive)
- Tutorial navigation (9 sequential tests)
- Voice selection with preview (2 negative, 5 positive)
- Camera auto-capture and retake (12 tests)
- Reading page interactions (12 tests)
- Summary display and navigation (4 tests)

---

### 2. Returning User - Resume Reading Flow
```
Main Page → (Select saved story) → Reading Page → Continue/Finish → Summary → Main Page
```

**Test Coverage:**
- Library access and display (3 tests)
- Session resumption (2 tests)
- Reading continuation (included in 12 reading page tests)

---

### 3. Settings Change Flow
```
Main Page → Settings → Language Selection → Apply → Main Page (UI updated)
```

**Test Coverage:**
- Settings access (1 test)
- Language change (6 tests)
- UI language update verification (3 tests)

---

### 4. Multi-Page Reading Session Flow
```
Voice Selection → Camera (Cover) → Camera (Page 1) → Reading Page → 
Add New Page → Camera (Page 2) → Reading Page → ... → 
Finish Reading → Summary → Save
```

**Test Coverage:**
- Cover page capture (4 tests)
- Content page capture (8 tests)
- Page navigation (6 tests within reading page tests)
- Multi-page session handling (implicit in flow tests)

---

## Test Coverage Statistics

### By Screen

| Screen | Positive Tests | Negative Tests | Total |
|--------|----------------|----------------|-------|
| Language Selection (LS) | 4 | 1 | 5 |
| Tutorial Pages | 9 | 0 | 9 |
| Main Page (MP) | 9 | 1 | 10 |
| Settings | 7 | 0 | 7 |
| Voice Selection (VS) | 6 | 1 | 7 |
| Camera Pages | 10 | 2 | 12 |
| Reading Page (RP) | 12 | 0 | 12 |
| Summary Page (FR) | 4 | 0 | 4 |
| **TOTAL** | **61** | **5** | **66** |

### By Requirement

| Requirement | Test Cases |
|-------------|------------|
| Understanding and Revisiting Stories | 23 |
| Selecting Reading Preferences | 18 |
| Interacting with Reading Summary | 15 |
| Auto-capturing Pages with Camera | 12 |
| Viewing Tutorial | 9 |

**Total Requirements Tested:** 5
**Total Test Cases:** 77

---

## Testing Methodology

### Visual Verification
- Element visibility and correct rendering
- Layout and alignment across different screen sizes
- Language-specific text display (Korean, English, Chinese, Vietnamese)
- Image and icon display quality
- Animation and transition smoothness

### Interaction Testing
- Button and touch target functionality
- Touch responsiveness and feedback
- State changes after user actions
- Multi-touch gestures (drag for bounding boxes)
- Audio playback controls

### Flow Validation
- Screen-to-screen transitions
- Data persistence across navigation
- Back button and navigation handling
- Error state recovery
- Session state management

### Localization Testing
- UI text translation accuracy
- Language-specific formatting
- Voice option labels (Uncle/Aunt, 先生/女士, Chú/Cô)
- Right-to-left layout (if applicable)
- Cultural appropriateness

### Edge Cases & Error Handling
- Network connectivity issues
- OCR failures (no text detected)
- Camera permission denial
- Missing user selections
- Session interruptions
- Low storage scenarios
- Concurrent session handling

---

## Platform-Specific Test Considerations

### Android Testing Requirements

**Device Compatibility:**
- Minimum SDK version support
- Screen size variations (phones, tablets)
- Screen resolution differences
- Aspect ratio handling

**System Integration:**
- Camera permission requests
- Storage access permissions
- Network state detection
- Background/foreground transitions
- Back button behavior
- Home button behavior

**Performance:**
- App startup time
- Screen transition latency
- Image processing time
- TTS generation responsiveness
- Memory usage monitoring
- Battery consumption

---

## Test Data Requirements

### Sample Content
- **Books:** Various genres, languages, text densities
- **Cover Pages:** Different fonts, layouts, colors, orientations
- **Content Pages:** Text-heavy, image-heavy, mixed layouts
- **Languages:** Korean, English, Chinese, Vietnamese source texts

### User Scenarios
- First-time users (no saved data)
- Returning users (with saved sessions)
- Multi-session users (large library)
- Users switching languages frequently

### Network Conditions
- Stable high-speed connection
- Slow/unstable connection
- Intermittent connectivity
- Offline mode (cached content)

### Device Configurations
- Various Android versions (minimum to latest)
- Different manufacturers (Samsung, Google, etc.)
- Different screen sizes (small phone to tablet)
- Different camera qualities

---

## Test Execution Notes

### Prerequisites
1. App installed with all necessary permissions granted
2. Stable internet connection for first-time setup
3. Sample books available for capture
4. Test account/device registered

### Test Environment
- **Platform:** Android (version specified in test plan)
- **Device:** [Device model as specified in UAT]
- **Network:** WiFi/4G/5G as specified
- **Date:** [Test execution date]

### Pass/Fail Criteria
- **Pass:** Test behaves exactly as specified in acceptance criteria
- **Fail:** Any deviation from expected behavior
- **Blocked:** Test cannot be executed due to dependencies
- **Not Applicable:** Test not relevant for current build/configuration

---

## Alignment with UAT Documentation

This section is derived from and aligns with:
- **UAT Document:** UAT_-_Team09-4.xlsx
- **Total UAT Test Cases:** 77
- **Section 5.3:** User Story & Acceptance Criteria (detailed test specifications)

All test cases documented here are traceable to:
1. User Stories (Section 5.3)
2. Functional Requirements (Section 5.2 - Functional Requirements subsection)
3. UAT Test Cases (spreadsheet)

**Traceability Matrix:**
```
User Story → Functional Requirement → Screen Test Cases → UAT Test Case
```

---

**Note:** This test case documentation provides comprehensive coverage of all user-facing screens and flows in the StoryBridge application. For detailed Given/When/Then specifications of each test case, refer to Section 5.3 User Story & Acceptance Criteria.

## 5.3 User Story & Acceptance Criteria

### Persona

**Min-ji**, a 5-year-old Korean-Vietnamese child living in Seoul who wants to maintain her Vietnamese language skills and cultural connection while also learning Chinese, so that she can communicate with her grandmother in Vietnam and enjoy stories in multiple languages.

---

### 1. Viewing Tutorial

**User Story:**

As a first-time user, I want to view a quick tutorial, so that I can understand how to use the app's core features.

**Acceptance Criteria:**

1. **Tutorial Initiation**
   - Given user taps "English" button from language selection
   - When user taps "Start!" button
   - Then tutorial page appears

2. **Tutorial Navigation**
   - Given tutorial page is displayed
   - When user taps "Next" button on each tutorial screen
   - Then next tutorial page appears in sequence:
     - "Click 'Start Reading!'..." → "Take a photo of your book!"
     - "Take a photo of your book!" → "Select the voice you'd like to hear"
     - "Select the voice you'd like to hear" → "You can move around the text boxes"
     - "You can move around the text boxes" → "Click the headphones..."
     - "Click the headphones..." → "Click arrow buttons..."
     - "Click arrow buttons..." → "Click 'Add New Page'..."
     - "Click 'Add New Page'..." → "Click 'Finish Reading'..."
     - "Click 'Finish Reading'..." → "Tap the balloons..."
     - "Tap the balloons..." → "Tap the word cards..."


3. **Tutorial Completion**
   - Given "Click 'Tap the word cards..." tutorial page is displayed
   - When user taps "Let's Start!" button
   - Then main page appears

---

### 2. Auto-capturing Pages with Camera

**User Story:**

As a young reader, I want the camera to automatically capture storybook pages, so that I can stay focused on listening without needing to take photos manually.

**Acceptance Criteria:**

1. **Camera Access**
   - Given user is on voice selection page and selected a voice
   - When user taps "Next" button
   - Then camera page appears with camera preview

2. **Auto-Capture Functionality**
   - Given camera page is open with camera preview
   - When user holds the camera steady over a book page
   - Then the camera automatically captures the page when conditions are met

3. **Retake Capability**
   - Given a page has been captured
   - When user taps "Retake" button
   - Then camera preview appears again allowing a new capture

4. **Image Confirmation**
   - Given page is captured
   - When auto-capture completes
   - Then captured image is displayed for user confirmation

5. **Processing Indication**
   - Given captured image is confirmed
   - When image is being processed
   - Then loading indicator appears with processing status

6. **Error Handling - No Text Detected**
   - Given user captures an image
   - When OCR detects no text on the page
   - Then error message "No text detected. Please retake the photo." appears

7. **Error Handling - Network Issues**
   - Given user captures an image
   - When network connection fails during processing
   - Then appropriate error message appears with retry option

---

### 3. Selecting Reading Preferences

**User Story:**

As a young, multicultural reader, I want to customize my reading experience by choosing my preferred reading language (English/Chinese/Vietnamese) and selecting a narrator voice (e.g., male or female voices), so that I can enjoy stories in a language I'm learning and listen in a voice that feels comfortable to me.

**Acceptance Criteria:**

1. **Initial Language Selection**
   - Given user opens the app for the first time
   - When user taps on a language button ("Vietnamese", "Chinese", or "English")
   - Then the button changes color to indicate selection

2. **Language Selection Validation**
   - Given user has not selected any language
   - When user taps "Start!" button
   - Then toast message "Please select a language" appears

3. **Voice Selection**
   - Given voice selection page is open
   - When user taps "Man" or "Woman" button
   - Then "Welcome to StoryBridge" audio sample plays in selected voice

4. **Voice Selection Validation**
   - Given voice selection page is open
   - When user taps "Next" without choosing a voice
   - Then "Please select a voice" toast message appears

5. **Language Change from Settings**
   - Given user is on main page
   - When user taps settings icon, selects new language, and taps "Back to main"
   - Then main page UI changes to selected language (Vietnamese/Chinese/English)

6. **Settings Navigation**
   - Given user is in settings
   - When user taps "Back to main" button
   - Then user returns to main page

7. **Voice Preview for Each Option**
   - Given voice selection page is displayed
   - When user taps each voice option (Man/Woman)
   - Then corresponding audio preview plays for that voice

---

### 4. Understanding and Revisiting Stories

**User Story:**

As a young language learner and reader, I want to listen to emotionally expressive TTS, view translations, and save completed stories to my library, so that I can better understand and connect with the story and easily revisit my favorite tales without recapturing pages.

**Acceptance Criteria:**

1. **Reading Page Display**
   - Given image has been processed successfully
   - When user proceeds from camera page
   - Then reading page appears with captured image and translation overlay

2. **Translation Visibility**
   - Given reading page is displayed
   - When page loads
   - Then translated text appears in bounding boxes over original text

3. **Audio Playback**
   - Given reading page is displayed with translations
   - When user taps headphone icon
   - Then TTS audio plays for the current page with emotional expression

4. **Bounding Box Interaction**
   - Given reading page is displayed
   - When user taps on a text bounding box
   - Then audio for that specific text segment plays

5. **Bounding Box Movement**
   - Given reading page has bounding boxes
   - When user drags a bounding box
   - Then the box moves to the new position

6. **Page Navigation - Next**
   - Given user is on a reading page
   - When user taps right arrow button
   - Then next page appears (if available) or "Add New Page" option appears

7. **Page Navigation - Previous**
   - Given user is on a reading page (not the first page)
   - When user taps left arrow button
   - Then previous page appears

8. **Adding New Pages**
   - Given user is on the last captured page
   - When user taps "Add New Page" button
   - Then camera page appears to capture the next page

9. **Story Library - Session Saving**
   - Given user completes a reading session
   - When user taps "Finish Reading"
   - Then story is saved to user's library with session details

10. **Story Library - Access**
    - Given user has saved stories in library
    - When user accesses library from main page
    - Then list of saved stories appears with cover images and titles

11. **Story Library - Resume Reading**
    - Given user has a saved story in library
    - When user selects a story from library
    - Then story opens at the exact page where user left off

12. **Audio Quality**
    - Given TTS audio is playing
    - When audio plays
    - Then voice quality is clear and emotional expression matches text sentiment

13. **Translation Accuracy**
    - Given page has been processed
    - When translations are displayed
    - Then translated text accurately represents original text meaning

14. **Multi-page Session**
    - Given user has captured multiple pages
    - When navigating between pages
    - Then each page retains its translation and audio data

---

### 5. Interacting with Reading Summary

**User Story:**

As a young reader, I want to interact with a fun summary screen that shows my reading statistics (pages, words, time) and keywords from the story, so that I feel encouraged and can understand what I've learned.

**Acceptance Criteria:**

1. **Accessing Summary**
   - Given user is on a reading page
   - When user taps "Finish Reading" button
   - Then summary page appears

2. **Reading Statistics Display**
   - Given summary page is displayed
   - When page loads
   - Then displays:
     - Total pages read
     - Total words read
     - Total time spent reading

3. **Keyword Display**
   - Given summary page is displayed
   - When page loads
   - Then story keywords are displayed in an engaging visual format

4. **Story Title Display**
   - Given summary page is displayed
   - When page loads
   - Then story title (both original and translated) appears

5. **Visual Engagement**
   - Given summary page is displayed
   - When page loads
   - Then summary uses child-friendly, colorful, and engaging visual design

6. **Return to Main**
   - Given user is on summary page
   - When user taps "Back to Main" or "Home" button
   - Then user returns to main page

7. **Summary Persistence**
   - Given user has completed a reading session
   - When user views story from library
   - Then can access previously generated summary

8. **Celebration/Encouragement**
   - Given summary page is displayed
   - When reading statistics are shown
   - Then encouraging message or visual celebration appears for achievement

---

## Testing Summary

**Total User Stories:** 5  
**Total Acceptance Criteria:** 77 test cases

### Test Coverage by Requirement:
- Viewing Tutorial: 9 test cases
- Auto-capturing Pages with Camera: 12 test cases
- Selecting Reading Preferences: 18 test cases
- Understanding and Revisiting Stories: 23 test cases
- Interacting with Reading Summary: 15 test cases

**Note:** All acceptance criteria are derived from the User Acceptance Testing (UAT) document and represent actual test cases that have been defined for the application.

# 6. Non-functional Requirements
## **Performance and Response Latency**
- **Goal**: Minimize the time delay between a user capturing a page and the system delivering the interactive audio/visual experience.
- **Optimization**: Introduce parallel processing in the translation-emotion analysis-TTS (Text-to-Speech) pipeline. This will allow the system to initiate emotional analysis and TTS generation immediately after the translation output is received, significantly reducing the overall perceived response latency.
## **Security**
- **Goal**: Customers data will be encrypted when stored, and will not be accessible to third-parties without customers consent.

# 7. User Interface Requirements
## 7.1 Figma Prototype
### [Figma Design Page](https://www.figma.com/design/1K4tYXBMTXyl9ryiw0ypWV/%EC%99%80%EC%9D%B4%EC%96%B4%ED%94%84%EB%A0%88%EC%9E%84-%EC%B4%88%EC%95%88?node-id=21-12&p=f&t=Wi7fr4yikOwmhsYz-0)
<img width="564" height="706" alt="Figma Design Page" src="https://github.com/user-attachments/assets/7ff6b0b0-f765-4334-b25b-6e1312303372" />

### [Figma Prototype](https://www.figma.com/proto/1K4tYXBMTXyl9ryiw0ypWV/%EC%99%80%EC%9D%B4%EC%96%B4%ED%94%84%EB%A0%88%EC%9E%84?node-id=117-6&p=f&t=ezZM7gR19YVBguUu-0&scaling=min-zoom&content-scaling=fixed&page-id=117%3A2&starting-point-node-id=117%3A4&show-proto-sidebar=1)
<img width="564" alt="2-1 Main Page" src="https://github.com/user-attachments/assets/f5dcda9b-60a0-416c-b945-f01e49682519" />

## 7.2 App Flow & UI Specification
### 1. Landing Page
* A service named "STORY BRIDGE" appears
* **handling of failure cases**: If there is no internet connection, the service will show pop-up alerting the user that an internet connection is required to proceed.
<img width="200" alt="1-1  Landing Page " src="https://github.com/user-attachments/assets/b5fd895e-2cae-42ae-aa50-3acde1c21e14" />

### 2. Language Selection Page
* A text prompt appears asking for the native language (or mother tongue).
  * Language buttons for the languages supported by the service appear. Tapping a button moves to the main page.
  * Currently supporting English, Chinese, and Vietnamese.
* This screen appears only when the app is launched for the first time. The language can be changed later in Settings.
<img width="200" alt="1-2  Language Selection Page-1" src="https://github.com/user-attachments/assets/9417f302-d968-479c-bce9-491f74b9467b" />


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
* Automatic capture and warping in conjunction with the camera API (ML kit).
* **handling of failure cases**: An instructional message is displayed in the position of the bottom button (e.g., "Fit the page to the screen").
* For cover capture: Once the capture is complete, a "Next" button appears.

### 6. Voice Selection Page
* Similar layout to Language Selection Page.
* User can choose their voice preference for every reading session.
* Male and Female voice options are displayed.
* Before selecting, the user can preview each voice reading "Welcome to StoryBridge", helping them decide which voice they prefer.
* After selection, navigates to the Content Instruction Page.
<img width= "200" alt="3-3 Voice (confirmed)" src="https://github.com/user-attachments/assets/f7f78b10-4c8a-4dd8-a8db-2cd39d658de5" />

### 7. Content Instruction Page
* Instruction text "Now, take photos of the book pages" is displayed.
* A Start! button appears at the bottom.
* Tapping the Start! button navigates to the Camera Page for taking a photo of the content page.
<img width="200" alt="3-1 Content" src="https://github.com/user-attachments/assets/a470cba4-4836-40fd-a978-36e1128f4081" />

### 8. Loading Page
* A loading animation is displayed while the app processes the scanned page.
* OCR extraction, translation, and TTS preparation occur during this time.
<img width="200" alt="4-1 Loading" src="https://github.com/user-attachments/assets/6a2559ea-a916-4090-9489-0722bc6792f8" />

### 9. Reading Page
* The translated text is presented on a white background.
* A play button is located in the top-right corner of the text box. It is initially disabled and becomes active once the TTS function has loaded.
* Tapping the page reveals the top and bottom navigation bars.
  * Top Navigation Bar: Contains a Menu button and an Exit button.
  * Bottom Navigation Bar: Contains a Start New Capture button. Tapping this button moves to the camera screen. If there are previous capture records, a button or option to navigate to them will also be available (implicitly needed for navigation to past captures).
* Tapping the Menu button opens an overlay from the left, showing previous capture history as images. This section is scrollable.
  * Tapping an image navigates the user to that specific page. Translation and TTS are provided on this page, and the rest of the UI remains the same.
<img width="200" alt="4-2 Reading (4)" src="https://github.com/user-attachments/assets/5e1107e5-d68c-4fc4-864e-3173e7526282" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/c046952e-e400-40bd-9820-f57d383a8305" />
<img width="200" alt="4-2 Reading (1)" src="https://github.com/user-attachments/assets/2256bc38-4685-47ba-a0cb-aeea77a83782" />
<img width="200" alt="4-2 Reading (2)" src="https://github.com/user-attachments/assets/154a34d6-ff4e-438c-b545-63660ddddc14" />

### 10. Finish - Report
* Click the Finish Reading button to navigate to this page.
* A learning report is displayed showing reading progress (pages, word counts, minutes).
* Congratulations message "Congratulations! You read..." appears.
* The message shows the word counts, pages, time one by one after popping each balloon.
* A Next button appears at the bottom to proceed to the Save Decision Page.
<img width="200" alt="tutorial_9" src="https://github.com/user-attachments/assets/cb295ac2-5fd3-455d-9fb1-00bca7c9bbc1" />
<img width="200" alt="tutorial_10" src="https://github.com/user-attachments/assets/71a10824-f996-483b-80ac-f207d3b3dfb2" />


### 11. Save Decision Page
* Question "Do you want to save this session?" is displayed.
* Two buttons appear: 'Save' and 'Discard'.
* Tapping 'Save' saves the reading session to the previous reading list.
* Tapping 'Discard' discards the reading session.
* After making a decision, the Go Back to Main button appears at the bottom.
<img width="200" alt="5-1 Finish-3" src="https://github.com/user-attachments/assets/8219bd17-b5ac-4cc8-a081-d179d07f0e5d" />
