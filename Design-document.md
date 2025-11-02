# Project: StoryBridge
### **Table of Contents**
- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
  - [2.2 Class Diagrams](#22-class-diagrams)
    - [2.2.1 Frontend Class Diagram](#221-android-class-diagram)
    - [2.2.2 Backend Class Diagram](#222-backend-class-diagram)
  - [2.3 Database Model (ER Diagram)](#23-database-model-er-diagram)
  - [2.4 API Specification](#24-api-specification)
    - [2.4.1 Overview](#241-overview)
    - [2.4.2 Summary](#242-summary)
    - [2.4.3 User: Initialization, Language Preference](#243-user-initialization-language-preference)
    - [2.4.4 Session: Start, Voice Preference, Info](#244-session-start-voice-preference-info)
    - [2.4.5 Process: Send Image & Check Results](#245-process-send-image--check-results)
    - [2.4.6 Page: Get Image, OCR, TTS](#246-page-get-image-ocr-tts)
    - [2.4.7 Backend ↔ AI](#247-backend--ai)
- [3. Testing Plan](#3-testing-plan)
  - [3.1 Unit & Integration Testing](#31-unit--integration-testing)
  - [3.2 Acceptance Testing (UAT)](#32-acceptance-testing-uat)


# 1. Document Revision History
|Version|Date|Description|
|---|---|---|
|Rev 1.0|2025-10-4|Initial version|
|Rev 1.1|2025-10-5|ER diagram update|
|Rev 1.2|2025-10-16|System Architecture update|
|Rev 1.3|2025-10-19|Overall Update: class diagrams, api specification|
|Rev 1.4|2025-11-2|Api specification update|
# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/76eb4922-19b6-46d2-a2c6-b694dc564345" />

The system consists of **three main modules — Frontend, Backend, and AI. —**

- **Frontend (Android + Kotlin)**
  - Built with **Kotlin**
  - Uses **Google ML Kit** for automatic page capture
  - Communicates with the server via **Retrofit**, sending requests and receiving data such as translated text and generated audio

- **Backend (Django + PostgreSQL)**
  - Serves as the bridge between the Android client and AI services.
  - Stores metadata and processing results in **PostgreSQL**, a powerful open-source relational database.
  - Handles image upload, OCR (Clova), translation, and TTS (OpenAI).
  - Utilizes **LangChain** and **LangGraph** to manage AI workflows and orchestrate multi-step language tasks.

- **AI (Clova, OpenAI)**
  - **Clova OCR** extracts Korean text from images.  
  - **OpenAI** translates the text into English and generates **emotion-based TTS**.

- **Deploy (Amazon EC2)**
  - Server for deployment
  - Now, we use local development server(ngrok). We will deploy our code by EC2 instance in Iteration 3.

## 2.2. Class Diagrams
### 2.2.1 Frontend Class Diagram
<img width="1000" alt="FE class diagram image" src="https://github.com/user-attachments/assets/6c5c9ed1-5f93-4fc8-8088-696f1e1d592d" />


| Class / Component | Role & Description |
|-------------------|--------------------|
| **LandingActivity** | The first screen shown when the app launches. Displays the app logo briefly before navigating to the main page. |
| **MainActivity** | The main entry point of the app. Handles navigation to new reading sessions and the settings page. |
| **SettingActivity** | Manages user preferences such as language, voice type, and UI options. Saves configurations to local storage. |
| **StartSessionActivity** | Initializes a new reading session by communicating with the backend to create a session ID. |
| **VoiceSelectActivity** | Allows users to select a preferred voice type (male/female) before starting a reading session. |
| **CameraActivity** | Uses **CameraX** to automatically capture book pages and upload images to the backend for OCR and translation. |
| **LoadingActivity** | Displays a loading screen while waiting for backend processing. Receives OCR/translation/TTS results and session metadata. |
| **ReadingActivity** | Displays the translated text and plays the generated audio. Loads image and audio URLs from **S3 storage**. |
| **FinishActivity** | Shown after a reading session ends. Provides a brief summary and a “Return to Main” button after a short delay. |

| Class / Component | Role & Description |
|-------------------|--------------------|
| **SessionCard** | Represents a visual card component summarizing past or ongoing reading sessions in the main view. |
| **TopNavigation** | Common top navigation bar displayed across multiple activities, includes title and back button. |
| **BottomNavigation** | Persistent bottom navigation menu enabling quick access to key sections (Home, Settings, History). |
| **LeftOverlay** | Semi-transparent overlay used in **CameraActivity** to guide page alignment for automatic capture. |
| **Page** | Data model representing a single page within a reading session (includes image URL, text, and audio link). |

| Class / Component | Role & Description |
|-------------------|--------------------|
| **UserApi** | Defines API endpoints related to user data (e.g., preferences, login if applicable). |
| **SessionApi** | Handles backend communication for creating, updating, and retrieving reading sessions. |
| **ProgressApi** | Manages synchronization of user progress and reading history between client and server. |
| **PageApi** | Fetches or uploads individual page data, including OCR and translation results. |

| Class / Component | Role & Description |
|-------------------|--------------------|
| **RetrofitClient** | Singleton class configuring **Retrofit** with base URL, JSON converter, and authentication headers for all API calls. |
| **AppSettings** | Utility class managing shared preferences, storing language, voice, and theme settings locally on the device. |

<br><br>

### 2.2.2 Backend Class Diagram
<img width="1000" alt="backend_class" src="https://github.com/user-attachments/assets/170c5099-4e5d-4961-bd65-8a449fc28882" />

**Module Layer**
| Class / Component | Role & Description |
|-------------------|--------------------|
| ocr_processor | Handles Optical Character Recognition (OCR) for scanned pages. Extracts text and bounding boxes from images and prepares the text for translation. |
| tts_processor | Handles Text-to-Speech (TTS) processing. Converts translated text of a page into audio files for each paragraph or sentence. |

**Controller Layer**
| Class / Component | Role & Description |
|-------------------|--------------------|
| user_controller | Manages user-related endpoints. Handles user registration, profile updates, and retrieval of user-related resources like owned books or sessions. |
| session_controller | Manages session-related endpoints. Creates, retrieves, updates, and deletes sessions associated with users. Provides session metadata like total pages and timestamps. |
| process_controller | Orchestrates the AI processing pipeline. Handles image uploads, triggers OCR → Translation → TTS, and provides endpoints to check the status of each processing step. |
| page_controller | Manages page-level endpoints. Retrieves images, OCR results, and TTS results for individual pages, supporting frontend display and playback. |

**Model Layer**
| Class / Component | Role & Description |
|-------------------|--------------------|
| User | Represents a registered user. Stores basic information (UID, nickname, preferred language, creation date) and retrieves the list of books owned by the user. |
| Session | A session entity created by a user. Contains multiple pages and provides methods to add, retrieve, and delete pages. |
| Page | Represents a single scanned book page. Stores image, translated text, and audio URLs generated by the AI modules. |
| BB | Represents a bounding box within a page. Stores the coordinates of text regions, the original text, translated text, and associated audio for TTS playback. |

<br><br>

## 2.3 Database Model (ER Diagram)
<img width="900" height="400" alt="ER" src="https://github.com/user-attachments/assets/1bbde773-cb85-47a3-8f38-9641da1ce299" />

| Table / Entity | Role & Description |
|----------------|--------------------|
| **USER** | Stores basic user information such as name, preferred language, and selected voice style. A single user can have multiple reading sessions. |
| **BOOK** | Contains metadata of the book being read, including title, author, ISBN, and cover image URL. |
| **READING_SESSION** | Represents one reading instance where a user reads a specific book. Tracks the selected voice style and creation time. |
| **PAGE_RESULT** | Stores results for each processed page, including image URL, translated text, audio URL, OCR confidence score, and processing status. |
| **STORAGE_S3** | Manages files uploaded to **Amazon S3**, storing URLs, file type, size, and upload timestamps. |
| **ERROR_LOG** | Records any processing or system errors during a reading session, including error type, message, and timestamp. |


## 2.4 API Specification

### 2.4.1 Overview
The backend exposes a set of RESTful APIs for processing images, managing sessions and pages, and retrieving user reading sessions.  
All requests and responses use **JSON** format unless otherwise specified.

### 2.4.2 Summary

**UserApi.kt**
Name | Endpoint | Type | Description | Related Activity
-- | -- | -- | -- | --
userRegister() |/user/register | POST | 앱을 처음 열었을  때 호출. 유저 등록.   |LandingActivity 
userLogin() |/user/login | POST | 이미 등록된 유저가 앱을 열었을 때 호출.  |LandingActivity
userLang() |/user/lang | PATCH | 유저가 학습을 원하는 언어 설정.  |LandingActivity <br> SettingsActivity
userInfo() |/user/info | GET | MainActivity에 로드하기 위해 유저가 이전에 학습한 세션 정보 호출. |LandingActivity

<br><br>

**SessionApi.kt**
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
| sessionStart() | /session/start | POST | 새로운 리딩 세션 시작. | StartSessionActivity |
| sessionVoice() | /session/voice | POST | TTS 목소리 선택. | VoiceSelectActivity|
| sessionEnd() | /session/end | POST | 진행 중인 리딩 세션 종료. 사용자 선택에 따라 저장 결정. | FinishActivity|
| sessionStats() | /session/stats | GET | 종료 화면에서 보여 줄 학습 관련 기록들 호출. | FinishActivity|
| sessionInfo() | /session/{session_id}/info | GET | 메인 화면에서 보여줄 간략한 정보들 (title, cover, date) 호출.| MainActivity|
| sessionReview() | /session/{session_id}/review | GET | 이전에 진행했던 세션의 정보를 모두 호출. Main에서 세션 카드를 눌렀을 때 호출.| MainActivity|

<br><br>

**ProceessApi.kt**
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
|processUpload()|/process/upload|POST|캡쳐한 이미지 업로드.|StartSessionActivity <br> CameraActivity|
|processUpload()|/process/upload_cover|POST|캡쳐한 표지 이미지 업로드. 책 제목 및, 남성/여성 TTS 샘플 받아오기|StartSessionActivity <br> CameraActivity|
|processCheckOCRTranslation()|/process/check_ocr|GET|OCR, 번역 진행도 호출. progress bar을 표시하는 데 사용.|LoadingActivity|
|processCheckTTS()|/process/check_tts|GET|TTS 진행도 호출. progress bar을 표시하는 데 사용.|LoadingActivity <br> ReadingActivity|

<br><br>

**PageApi.kt**
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
|pageGetImage()|/page/get_image|GET|이미지 받아오기.|LoadingActivity|
|pageGetOCRTranslation()|/page/get_ocr|GET|원본 텍스트, 번역 텍스트, bounding box 정보 호출. response가 온 직후 ReadingActivity로 넘어감. |LoadingActivity|
|pageGetTTS()|/page/get_tts|GET|TTS 오디오 호출. latency를 고려하여 ReadingActivity에서 처리|ReadingActivity|

<br><br>

### 2.4.3  1. User : Initialization, Language preference

- 1-1. Register (only first launch)
    - **Endpoint:** `/user/register`
    - **Request (POST)**
        
        ```json
        {
          "device_info": "string",
          "language_preference": "string"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```json
            {
              "user_id": "string",
              "language_preference": "string"
            }
            ```
            
        - **Status: 400 Bad Request**
            
            ```python
            {
              "error_code": 400,
              "message": "USER__INVALID_REQUEST_BODY"
            }
            ```
            
        - **Status: 409 Conflict**
            
            ```python
            {
            "error_code": 409,
            "message": "USER__DEVICE_ALREADY_REGISTERED"
            }
            ```
            
        - **Status: 500 Internal Server Error**
            
            ```python
            {
              "error_code": 500,
              "message": "SERVER__INTERNAL_ERROR"
            }
            ```
            
- 1-2. Login
    - **Endpoint:** `/user/login`
    - **Request (POST)**
        
        ```json
        {
          "device_info": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```json
            {
              "user_id": "string",
              "language_preference": "string"
            }
            ```
            
        - **Status: 404 Not Found**
            
            ```python
            {
            "error_code": 404,
            "message": "USER__DEVICE_NOT_REGISTERED"
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 500 Internal Server Error**
- 1-3. Change Language Preference
    - **Endpoint:** `/user/lang`
    - **Request (PATCH)**
        
        ```json
        {
          "device_info": "string",
          "language_preference": "string"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```json
            {
              "user_id": "string",
              "language_preference": "string",
              "updated_at": "datetime"
            }
            ```
            
        - **Status: 404 Not Found**
        - **Status: 400 Bad Request**
        - **Status: 500 Internal Server Error**
- 1-4. Get user's full reading list
    - **Endpoint:** `/user/info`
    - **Request (GET)**

        ```python
        {
          "device_info": "string",
        }
        ```

    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "user_id": "string",
              "title": "string",
              "image_base64": "string",
              "started_at": "datetime"
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**


### 2.4.4 2. Session: Start reading session, Voice preference, Get Info

- 2-1. Start Reading Session
    - **Endpoint:** `/session/start`
    - **Request (POST)**
        
        ```python
        {
          "user_id": "string",
          "page_index": 0  # first page (0-indexed)
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "started_at": "datetime",
              "page_index": 0
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
            
            ```python
            {
              "error_code": 404,
              "message": "USER__NOT_FOUND"
            }
            ```
            
        - **Status: 500 Internal Server Error**
- 2-2. Select Voice for Session
    - **Endpoint:** `/session/voice`
    - **Request (POST)**
        
        ```python
        {
          "session_id": "string",
          "voice_style": "string"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "voice_style": "string"
            }
            ```
            
        - **Status: 400 Bad Request**
            - missing or unsupported voice style
        - **Status: 404 Not Found**
            
            ```python
            {
              "error_code": 404,
              "message": "SESSION__NOT_FOUND"
            }
            ```
            
        - **Status: 500 Internal Server Error**
- 2-3. End Reading Session
    - **Endpoint:** `/session/end`
    - **Request (POST)**
        
        ```python
        {
          "session_id": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "ended_at": "datetime",
              "total_pages": 10
            }
            ```
            
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 2-4. Get Session Statistics
    - **Endpoint:** `/session/stats`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "user_id": "string",
              "started_at": "datetime",
              "ended_at": "datetime",
              "total_pages": "integer",
              "total_time_spent": "integer",
              "total_words_read": "integer",
              // other details to encourage readers
              ]
            }
            
            ```
            
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 2-5. Get Session Info
    - **Endpoint:** `/session/info`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "user_id": "string",
              "page_index": 5,
              "voice_style": "string",
              "started_at": "datetime",
              "ended_at": null
              "total_pages": null
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 2-6. Review
    - **Endpoint:** `/session/review`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "user_id": "string",
              "started_at": "datetime",
              "ended_at": "datetime",
              "total_pages": "integer",
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**

### 2.4.5 3. Process: Send Image & Check Results

- 3-1. Upload Image
    - **Endpoint:** `/process/upload`
    - **Request (POST)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer,
          "lang": "string",
          "image_base64": "string"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "status": "string",
              "submitted_at": "datetime"
            }
            
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 422 Unprocessable Entity**
            
            ```python
            {
              "error_code": 422,
              "message": "PROCESS__UNABLE_TO_PROCESS_IMAGE"
            }
            ```
            
            - OCR cannot detect any text in the image
            - Translation fails for some reason
        - **Status: 500 Internal Server Error**
- 3-2. Check OCR, Translation Status
    - **Endpoint:** `/process/check_ocr_translation`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "status": "string",           // "pending", "processing", "ready"
              "progress": integer,          // 0-100, estimated progress percentage
              "submitted_at": "datetime",   // when image was uploaded
              "processed_at": "datetime or null" // when processing finished, null if not ready
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 3-3. Check TTS Status
    - **Endpoint:** `/process/check_tts`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "status": "string",           // "pending", "processing", "ready"
              "progress": integer,          // 0-100, estimated progress percentage
              "submitted_at": "datetime",   // when image was uploaded
              "processed_at": "datetime or null" // when processing finished, null if not ready
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**

- 3-4. Upload Cover Image
    - **Endpoint:** `/process/upload_cover`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "lang": "string",
          "page_index": integer
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
        ```python
        {
           "session_id": "string",           # 입력과 동일한 세션 UUID
           "page_index": 0,                  # 커버 페이지는 항상 0
           "status": "ready",                # 즉시 완료 상태로 반환
           "submitted_at": "datetime",       # 업로드 시각 (ISO8601)
           "title": "string",                # OCR을 통해 추출된 책 제목
           "tts_male": "string (base64)",    # 남성 보이스 (Echo) 오디오 base64
           "tts_female": "string (base64)"   # 여성 보이스 (Shimmer) 오디오 base64
         }
         ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**

### 2.4.6 4. Page: Get Image, OCR, TTS

- 4-1. Get Image
    - **Endpoint:** `/page/get_image`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "image_base64": "string",        // Base64-encoded image
              "stored_at": "string (datetime)" // when image was uploaded/saved
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 4-2. Get OCR, Translation Results
    - **Endpoint:** `/page/get_ocr_translation`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer,
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "ocr_results": [ # can be empty
                {
                  "bbox": {
                    "x": integer,
                    "y": integer,
                    "width": integer,
                    "height": integer
                  },
                  "original_txt": "string",
                  "translation_txt": "string"
                },
                {
                  "bbox": {
                    "x": integer,
                    "y": integer,
                    "width": integer,
                    "height": integer
                  },
                  "original_txt": "string",
                  "translation_txt": "string"
                }
                /* ...more boxes per page */
              ],
              "processed_at": "string (datetime)"
            }
            
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 4-3. Get TTS Results
    - **Endpoint:** `/page/get_tts`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": Integer,
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": "integer",
              "audio_results": [
                {
                  "bbox_index": "integer",   
                  "audio_base64": "string" 
                }
              ],
              "generated_at": "string (datetime)"
            }
            
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**

### 2.4.7 5. BE ↔ AI

- 5-1. OCR (Naver Clova)
    - **Endpoint: Invoke URL of API Gateway**
    - **Request (POST)**
        - Content-Type : application/json
        - X-OCR-SECRET : {X-OCR-SECRET }
        
        ```python
        {
          "images": [
            {
              "format": "jpg",
              "name": "sample_image",
              "data": "{base64_encoded_image_data}"
            }
          ]
          "lang": "ko",
          "requestId": "string",
          "resultType": "string",
          "timestamp": {{$timestamp}},
          "version": "V1"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "version": "string",            // API version, e.g., "V1"
              "requestId": "string",          // Unique request ID
              "timestamp": "integer",         // Unix timestamp in milliseconds
              "images": [
                {
                  "uid": "string",            // Unique ID for the image
                  "name": "string",           // Image name or label
                  "inferResult": "string",    // "SUCCESS" or "FAIL"
                  "message": "string",        // Status message
                  "fields": [                 // OCR recognized fields (words/phrases)
                    {
                      "inferText": "string",      // Recognized text
                      "inferConfidence": "float"  // Confidence score (0.0 ~ 1.0)
                    }
                    /* ...more fields per image */
                  ],
                  "validationResult": {
                    "result": "string"        // Validation result, e.g., "NO_REQUESTED"
                  }
                }
                /* ...more images per request */
              ]
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 5-2. Translation (GPT-4o-mini)
    - **Endpoint:**
    - **Request (POST)**
        - Content-Type: application/json
        
        ```python
        {
            "text_with_context": "[PREVIOUS]: ...\n[CURRENT]: 한국어 문장\n[NEXT]: ...",
            "target_lang": "English"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "translation": "This is the translated English sentence.",
              "latency": 0.235
            }
            ```
            
- 5-3. TTS (GPT-4o-mini)
    - **Endpoint:**
    - **Request (POST)**
        - Content-Type: application/json
        
        ```python
        {
            "model": "gpt-4o-mini-tts",
            "voice": "shimmer",               # or any supported voice
            "input": "Translated text here",  # the text to be spoken
            "instructions": "[Tone: gentle, pacing: slow, emotion: calm]"  # optional TTS instructions
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "status": "ok",
              "file_path": "/audio/session_001_page_01.mp3",
              "duration": 3.42,      // optional, seconds
              "voice": "shimmer",
              "instructions": "Tone: gentle, pacing: slow, emotion: calm"
            }
            ```

# 3. Testing Plan

## 3.1 Unit & Integration Testing
* TBD

| Type | Framework | Coverage Goal | Target Components |
|------|------------|----------------|-------------------|
| **Unit Test (Android)** | JUnit, Mockito | ≥ 80% | ViewModel, Camera Controller |
| **Integration Test (Android)** | Espresso | ≥ 70% | Activity transitions, Retrofit API |
| **Unit Test (Backend)** | Pytest | ≥ 80% | OCRProcessor, TranslationProcessor, TTSProcessor |
| **Integration Test (Backend)** | Django TestClient | ≥ 70% | API pipeline (OCR → TTS), Django Views, URLs, and Middleware|

Coverage will be reported per component following the MVVM and modular backend structure.

## 3.2 Acceptance Testing (UAT)
* TBD

| ID | User Story | Expected Result |
|----|-------------|-----------------|
| **UAT-01** | Language selection | Selected language saved; next screen displayed |
| **UAT-02** | Voice selection | Voice type saved and used for TTS generation |
| **UAT-03** | Camera auto-capture | Automatically captures when alignment and lighting are good |
| **UAT-04** | Translation + Emotional TTS | Translated text and expressive narration displayed |
| **UAT-05** | Reading summary | Reading report shown with playback and session history |

# Project: StoryBridge
### **Table of Contents**
- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
  - [2.2 Class Diagrams](#22-class-diagrams)
    - [2.2.1 Frontend Class Diagram](#221-android-class-diagram)
    - [2.2.2 Backend Class Diagram](#222-backend-class-diagram)
  - [2.3 Database Model (ER Diagram)](#23-database-model-er-diagram)
  - [2.4 API Specification](#24-api-specification)
    - [2.4.1 Overview](#241-overview)
    - [2.4.2 Summary](#242-summary)
    - [2.4.3 User: Initialization, Language Preference](#243-user-initialization-language-preference)
    - [2.4.4 Session: Start, Voice Preference, Info](#244-session-start-voice-preference-info)
    - [2.4.5 Process: Send Image & Check Results](#245-process-send-image--check-results)
    - [2.4.6 Page: Get Image, OCR, TTS](#246-page-get-image-ocr-tts)
    - [2.4.7 Backend ↔ AI](#247-backend--ai)
- [3. Testing Plan](#3-testing-plan)
  - [3.1 Unit & Integration Testing](#31-unit--integration-testing)
  - [3.2 Acceptance Testing (UAT)](#32-acceptance-testing-uat)


# 1. Document Revision History
|Version|Date|Description|
|---|---|---|
|Rev 1.0|2025-10-4|Initial version|
|Rev 1.1|2025-10-5|ER diagram update|
|Rev 1.2|2025-10-16|System Architecture update|
|Rev 1.3|2025-10-19|Overall Update: class diagrams, api specification|
|Rev 1.4|2025-11-2|Api specification update|
# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/76eb4922-19b6-46d2-a2c6-b694dc564345" />

The system consists of **three main modules — Frontend, Backend, and AI. —**

- **Frontend (Android + Kotlin)**
  - Built with **Kotlin**
  - Uses **Google ML Kit** for automatic page capture
  - Communicates with the server via **Retrofit**, sending requests and receiving data such as translated text and generated audio

- **Backend (Django + PostgreSQL)**
  - Serves as the bridge between the Android client and AI services.
  - Stores metadata and processing results in **PostgreSQL**, a powerful open-source relational database.
  - Handles image upload, OCR (Clova), translation, and TTS (OpenAI).
  - Utilizes **LangChain** and **LangGraph** to manage AI workflows and orchestrate multi-step language tasks.

- **AI (Clova, OpenAI)**
  - **Clova OCR** extracts Korean text from images.  
  - **OpenAI** translates the text into English and generates **emotion-based TTS**.

- **Deploy (Amazon EC2)**
  - Server for deployment
  - Now, we use local development server(ngrok). We will deploy our code by EC2 instance in Iteration 3.

## 2.2. Class Diagrams
### 2.2.1 Frontend Class Diagram
<img width="1000" alt="FE class diagram image" src="https://github.com/user-attachments/assets/6c5c9ed1-5f93-4fc8-8088-696f1e1d592d" />


| Class / Component | Role & Description |
|-------------------|--------------------|
| **LandingActivity** | The first screen shown when the app launches. Displays the app logo briefly before navigating to the main page. |
| **MainActivity** | The main entry point of the app. Handles navigation to new reading sessions and the settings page. |
| **SettingActivity** | Manages user preferences such as language, voice type, and UI options. Saves configurations to local storage. |
| **StartSessionActivity** | Initializes a new reading session by communicating with the backend to create a session ID. |
| **VoiceSelectActivity** | Allows users to select a preferred voice type (male/female) before starting a reading session. |
| **CameraActivity** | Uses **CameraX** to automatically capture book pages and upload images to the backend for OCR and translation. |
| **LoadingActivity** | Displays a loading screen while waiting for backend processing. Receives OCR/translation/TTS results and session metadata. |
| **ReadingActivity** | Displays the translated text and plays the generated audio. Loads image and audio URLs from **S3 storage**. |
| **FinishActivity** | Shown after a reading session ends. Provides a brief summary and a “Return to Main” button after a short delay. |

| Class / Component | Role & Description |
|-------------------|--------------------|
| **SessionCard** | Represents a visual card component summarizing past or ongoing reading sessions in the main view. |
| **TopNavigation** | Common top navigation bar displayed across multiple activities, includes title and back button. |
| **BottomNavigation** | Persistent bottom navigation menu enabling quick access to key sections (Home, Settings, History). |
| **LeftOverlay** | Semi-transparent overlay used in **CameraActivity** to guide page alignment for automatic capture. |
| **Page** | Data model representing a single page within a reading session (includes image URL, text, and audio link). |

| Class / Component | Role & Description |
|-------------------|--------------------|
| **UserApi** | Defines API endpoints related to user data (e.g., preferences, login if applicable). |
| **SessionApi** | Handles backend communication for creating, updating, and retrieving reading sessions. |
| **ProgressApi** | Manages synchronization of user progress and reading history between client and server. |
| **PageApi** | Fetches or uploads individual page data, including OCR and translation results. |

| Class / Component | Role & Description |
|-------------------|--------------------|
| **RetrofitClient** | Singleton class configuring **Retrofit** with base URL, JSON converter, and authentication headers for all API calls. |
| **AppSettings** | Utility class managing shared preferences, storing language, voice, and theme settings locally on the device. |

<br><br>

### 2.2.2 Backend Class Diagram
<img width="1000" alt="backend_class" src="https://github.com/user-attachments/assets/170c5099-4e5d-4961-bd65-8a449fc28882" />

**Module Layer**
| Class / Component | Role & Description |
|-------------------|--------------------|
| ocr_processor | Handles Optical Character Recognition (OCR) for scanned pages. Extracts text and bounding boxes from images and prepares the text for translation. |
| tts_processor | Handles Text-to-Speech (TTS) processing. Converts translated text of a page into audio files for each paragraph or sentence. |

**Controller Layer**
| Class / Component | Role & Description |
|-------------------|--------------------|
| user_controller | Manages user-related endpoints. Handles user registration, profile updates, and retrieval of user-related resources like owned books or sessions. |
| session_controller | Manages session-related endpoints. Creates, retrieves, updates, and deletes sessions associated with users. Provides session metadata like total pages and timestamps. |
| process_controller | Orchestrates the AI processing pipeline. Handles image uploads, triggers OCR → Translation → TTS, and provides endpoints to check the status of each processing step. |
| page_controller | Manages page-level endpoints. Retrieves images, OCR results, and TTS results for individual pages, supporting frontend display and playback. |

**Model Layer**
| Class / Component | Role & Description |
|-------------------|--------------------|
| User | Represents a registered user. Stores basic information (UID, nickname, preferred language, creation date) and retrieves the list of books owned by the user. |
| Session | A session entity created by a user. Contains multiple pages and provides methods to add, retrieve, and delete pages. |
| Page | Represents a single scanned book page. Stores image, translated text, and audio URLs generated by the AI modules. |
| BB | Represents a bounding box within a page. Stores the coordinates of text regions, the original text, translated text, and associated audio for TTS playback. |

<br><br>

## 2.3 Database Model (ER Diagram)
<img width="900" height="400" alt="ER" src="https://github.com/user-attachments/assets/1bbde773-cb85-47a3-8f38-9641da1ce299" />

| Table / Entity | Role & Description |
|----------------|--------------------|
| **USER** | Stores basic user information such as name, preferred language, and selected voice style. A single user can have multiple reading sessions. |
| **BOOK** | Contains metadata of the book being read, including title, author, ISBN, and cover image URL. |
| **READING_SESSION** | Represents one reading instance where a user reads a specific book. Tracks the selected voice style and creation time. |
| **PAGE_RESULT** | Stores results for each processed page, including image URL, translated text, audio URL, OCR confidence score, and processing status. |
| **STORAGE_S3** | Manages files uploaded to **Amazon S3**, storing URLs, file type, size, and upload timestamps. |
| **ERROR_LOG** | Records any processing or system errors during a reading session, including error type, message, and timestamp. |


## 2.4 API Specification

### 2.4.1 Overview
The backend exposes a set of RESTful APIs for processing images, managing sessions and pages, and retrieving user reading sessions.  
All requests and responses use **JSON** format unless otherwise specified.

### 2.4.2 Summary

**UserApi.kt**
Name | Endpoint | Type | Description | Related Activity
-- | -- | -- | -- | --
userRegister() |/user/register | POST | 앱을 처음 열었을  때 호출. 유저 등록.   |LandingActivity 
userLogin() |/user/login | POST | 이미 등록된 유저가 앱을 열었을 때 호출.  |LandingActivity
userLang() |/user/lang | PATCH | 유저가 학습을 원하는 언어 설정.  |LandingActivity <br> SettingsActivity
userInfo() |/user/info | GET | MainActivity에 로드하기 위해 유저가 이전에 학습한 세션 정보 호출. |LandingActivity

<br><br>

**SessionApi.kt**
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
| sessionStart() | /session/start | POST | 새로운 리딩 세션 시작. | StartSessionActivity |
| sessionVoice() | /session/voice | POST | TTS 목소리 선택. | VoiceSelectActivity|
| sessionEnd() | /session/end | POST | 진행 중인 리딩 세션 종료. 사용자 선택에 따라 저장 결정. | FinishActivity|
| sessionStats() | /session/stats | GET | 종료 화면에서 보여 줄 학습 관련 기록들 호출. | FinishActivity|
| sessionInfo() | /session/{session_id}/info | GET | 메인 화면에서 보여줄 간략한 정보들 (title, cover, date) 호출.| MainActivity|
| sessionReview() | /session/{session_id}/review | GET | 이전에 진행했던 세션의 정보를 모두 호출. Main에서 세션 카드를 눌렀을 때 호출.| MainActivity|

<br><br>

**ProceessApi.kt**
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
|processUpload()|/process/upload|POST|캡쳐한 이미지 업로드.|StartSessionActivity <br> CameraActivity|
|processUpload()|/process/upload_cover|POST|캡쳐한 표지 이미지 업로드. 책 제목 및, 남성/여성 TTS 샘플 받아오기|StartSessionActivity <br> CameraActivity|
|processCheckOCRTranslation()|/process/check_ocr|GET|OCR, 번역 진행도 호출. progress bar을 표시하는 데 사용.|LoadingActivity|
|processCheckTTS()|/process/check_tts|GET|TTS 진행도 호출. progress bar을 표시하는 데 사용.|LoadingActivity <br> ReadingActivity|

<br><br>

**PageApi.kt**
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
|pageGetImage()|/page/get_image|GET|이미지 받아오기.|LoadingActivity|
|pageGetOCRTranslation()|/page/get_ocr|GET|원본 텍스트, 번역 텍스트, bounding box 정보 호출. response가 온 직후 ReadingActivity로 넘어감. |LoadingActivity|
|pageGetTTS()|/page/get_tts|GET|TTS 오디오 호출. latency를 고려하여 ReadingActivity에서 처리|ReadingActivity|

<br><br>

### 2.4.3  1. User : Initialization, Language preference

- 1-1. Register (only first launch)
    - **Endpoint:** `/user/register`
    - **Request (POST)**
        
        ```json
        {
          "device_info": "string",
          "language_preference": "string"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```json
            {
              "user_id": "string",
              "language_preference": "string"
            }
            ```
            
        - **Status: 400 Bad Request**
            
            ```python
            {
              "error_code": 400,
              "message": "USER__INVALID_REQUEST_BODY"
            }
            ```
            
        - **Status: 409 Conflict**
            
            ```python
            {
            "error_code": 409,
            "message": "USER__DEVICE_ALREADY_REGISTERED"
            }
            ```
            
        - **Status: 500 Internal Server Error**
            
            ```python
            {
              "error_code": 500,
              "message": "SERVER__INTERNAL_ERROR"
            }
            ```
            
- 1-2. Login
    - **Endpoint:** `/user/login`
    - **Request (POST)**
        
        ```json
        {
          "device_info": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```json
            {
              "user_id": "string",
              "language_preference": "string"
            }
            ```
            
        - **Status: 404 Not Found**
            
            ```python
            {
            "error_code": 404,
            "message": "USER__DEVICE_NOT_REGISTERED"
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 500 Internal Server Error**
- 1-3. Change Language Preference
    - **Endpoint:** `/user/lang`
    - **Request (PATCH)**
        
        ```json
        {
          "device_info": "string",
          "language_preference": "string"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```json
            {
              "user_id": "string",
              "language_preference": "string",
              "updated_at": "datetime"
            }
            ```
            
        - **Status: 404 Not Found**
        - **Status: 400 Bad Request**
        - **Status: 500 Internal Server Error**
- 1-4. Get user's full reading list
    - **Endpoint:** `/user/info`
    - **Request (GET)**

        ```python
        {
          "device_info": "string",
        }
        ```

    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "user_id": "string",
              "title": "string",
              "image_base64": "string",
              "started_at": "datetime"
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**


### 2.4.4 2. Session: Start reading session, Voice preference, Get Info

- 2-1. Start Reading Session
    - **Endpoint:** `/session/start`
    - **Request (POST)**
        
        ```python
        {
          "user_id": "string",
          "page_index": 0  # first page (0-indexed)
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "started_at": "datetime",
              "page_index": 0
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
            
            ```python
            {
              "error_code": 404,
              "message": "USER__NOT_FOUND"
            }
            ```
            
        - **Status: 500 Internal Server Error**
- 2-2. Select Voice for Session
    - **Endpoint:** `/session/voice`
    - **Request (POST)**
        
        ```python
        {
          "session_id": "string",
          "voice_style": "string"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "voice_style": "string"
            }
            ```
            
        - **Status: 400 Bad Request**
            - missing or unsupported voice style
        - **Status: 404 Not Found**
            
            ```python
            {
              "error_code": 404,
              "message": "SESSION__NOT_FOUND"
            }
            ```
            
        - **Status: 500 Internal Server Error**
- 2-3. End Reading Session
    - **Endpoint:** `/session/end`
    - **Request (POST)**
        
        ```python
        {
          "session_id": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "ended_at": "datetime",
              "total_pages": 10
            }
            ```
            
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 2-4. Get Session Statistics
    - **Endpoint:** `/session/stats`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "user_id": "string",
              "started_at": "datetime",
              "ended_at": "datetime",
              "total_pages": "integer",
              "total_time_spent": "integer",
              "total_words_read": "integer",
              // other details to encourage readers
              ]
            }
            
            ```
            
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 2-5. Get Session Info
    - **Endpoint:** `/session/info`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "user_id": "string",
              "page_index": 5,
              "voice_style": "string",
              "started_at": "datetime",
              "ended_at": null
              "total_pages": null
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 2-6. Review
    - **Endpoint:** `/session/review`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "user_id": "string",
              "started_at": "datetime",
              "ended_at": "datetime",
              "total_pages": "integer",
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**

### 2.4.5 3. Process: Send Image & Check Results

- 3-1. Upload Image
    - **Endpoint:** `/process/upload`
    - **Request (POST)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer,
          "lang": "string",
          "image_base64": "string"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "status": "string",
              "submitted_at": "datetime"
            }
            
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 422 Unprocessable Entity**
            
            ```python
            {
              "error_code": 422,
              "message": "PROCESS__UNABLE_TO_PROCESS_IMAGE"
            }
            ```
            
            - OCR cannot detect any text in the image
            - Translation fails for some reason
        - **Status: 500 Internal Server Error**
- 3-2. Check OCR, Translation Status
    - **Endpoint:** `/process/check_ocr_translation`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "status": "string",           // "pending", "processing", "ready"
              "progress": integer,          // 0-100, estimated progress percentage
              "submitted_at": "datetime",   // when image was uploaded
              "processed_at": "datetime or null" // when processing finished, null if not ready
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 3-3. Check TTS Status
    - **Endpoint:** `/process/check_tts`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "status": "string",           // "pending", "processing", "ready"
              "progress": integer,          // 0-100, estimated progress percentage
              "submitted_at": "datetime",   // when image was uploaded
              "processed_at": "datetime or null" // when processing finished, null if not ready
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**

- 3-4. Upload Cover Image
    - **Endpoint:** `/process/upload_cover`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "lang": "string",
          "page_index": integer
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
        ```python
        {
           "session_id": "string",           # 입력과 동일한 세션 UUID
           "page_index": 0,                  # 커버 페이지는 항상 0
           "status": "ready",                # 즉시 완료 상태로 반환
           "submitted_at": "datetime",       # 업로드 시각 (ISO8601)
           "title": "string",                # OCR을 통해 추출된 책 제목
           "tts_male": "string (base64)",    # 남성 보이스 (Echo) 오디오 base64
           "tts_female": "string (base64)"   # 여성 보이스 (Shimmer) 오디오 base64
         }
         ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**

### 2.4.6 4. Page: Get Image, OCR, TTS

- 4-1. Get Image
    - **Endpoint:** `/page/get_image`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "image_base64": "string",        // Base64-encoded image
              "stored_at": "string (datetime)" // when image was uploaded/saved
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 4-2. Get OCR, Translation Results
    - **Endpoint:** `/page/get_ocr_translation`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": integer,
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": integer,
              "ocr_results": [ # can be empty
                {
                  "bbox": {
                    "x": integer,
                    "y": integer,
                    "width": integer,
                    "height": integer
                  },
                  "original_txt": "string",
                  "translation_txt": "string"
                },
                {
                  "bbox": {
                    "x": integer,
                    "y": integer,
                    "width": integer,
                    "height": integer
                  },
                  "original_txt": "string",
                  "translation_txt": "string"
                }
                /* ...more boxes per page */
              ],
              "processed_at": "string (datetime)"
            }
            
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 4-3. Get TTS Results
    - **Endpoint:** `/page/get_tts`
    - **Request (GET)**
        
        ```python
        {
          "session_id": "string",
          "page_index": Integer,
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "session_id": "string",
              "page_index": "integer",
              "audio_results": [
                {
                  "bbox_index": "integer",   
                  "audio_base64": "string" 
                }
              ],
              "generated_at": "string (datetime)"
            }
            
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**

### 2.4.7 5. BE ↔ AI

- 5-1. OCR (Naver Clova)
    - **Endpoint: Invoke URL of API Gateway**
    - **Request (POST)**
        - Content-Type : application/json
        - X-OCR-SECRET : {X-OCR-SECRET }
        
        ```python
        {
          "images": [
            {
              "format": "jpg",
              "name": "sample_image",
              "data": "{base64_encoded_image_data}"
            }
          ]
          "lang": "ko",
          "requestId": "string",
          "resultType": "string",
          "timestamp": {{$timestamp}},
          "version": "V1"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "version": "string",            // API version, e.g., "V1"
              "requestId": "string",          // Unique request ID
              "timestamp": "integer",         // Unix timestamp in milliseconds
              "images": [
                {
                  "uid": "string",            // Unique ID for the image
                  "name": "string",           // Image name or label
                  "inferResult": "string",    // "SUCCESS" or "FAIL"
                  "message": "string",        // Status message
                  "fields": [                 // OCR recognized fields (words/phrases)
                    {
                      "inferText": "string",      // Recognized text
                      "inferConfidence": "float"  // Confidence score (0.0 ~ 1.0)
                    }
                    /* ...more fields per image */
                  ],
                  "validationResult": {
                    "result": "string"        // Validation result, e.g., "NO_REQUESTED"
                  }
                }
                /* ...more images per request */
              ]
            }
            ```
            
        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**
        - **Status: 500 Internal Server Error**
- 5-2. Translation (GPT-4o-mini)
    - **Endpoint:**
    - **Request (POST)**
        - Content-Type: application/json
        
        ```python
        {
            "text_with_context": "[PREVIOUS]: ...\n[CURRENT]: 한국어 문장\n[NEXT]: ...",
            "target_lang": "English"
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "translation": "This is the translated English sentence.",
              "latency": 0.235
            }
            ```
            
- 5-3. TTS (GPT-4o-mini)
    - **Endpoint:**
    - **Request (POST)**
        - Content-Type: application/json
        
        ```python
        {
            "model": "gpt-4o-mini-tts",
            "voice": "shimmer",               # or any supported voice
            "input": "Translated text here",  # the text to be spoken
            "instructions": "[Tone: gentle, pacing: slow, emotion: calm]"  # optional TTS instructions
        }
        ```
        
    - **Response**
        - **Status: 200 OK**
            
            ```python
            {
              "status": "ok",
              "file_path": "/audio/session_001_page_01.mp3",
              "duration": 3.42,      // optional, seconds
              "voice": "shimmer",
              "instructions": "Tone: gentle, pacing: slow, emotion: calm"
            }
            ```

# 3. Testing Plan

## 3.1 Unit & Integration Testing
* TBD

| Type | Framework | Coverage Goal | Target Components |
|------|------------|----------------|-------------------|
| **Unit Test (Android)** | JUnit, Mockito | ≥ 80% | ViewModel, Camera Controller |
| **Integration Test (Android)** | Espresso | ≥ 70% | Activity transitions, Retrofit API |
| **Unit Test (Backend)** | Pytest | ≥ 80% | OCRProcessor, TranslationProcessor, TTSProcessor |
| **Integration Test (Backend)** | Django TestClient | ≥ 70% | API pipeline (OCR → TTS), Django Views, URLs, and Middleware|

Coverage will be reported per component following the MVVM and modular backend structure.

## 3.2 Acceptance Testing (UAT)
* TBD

| ID | User Story | Expected Result |
|----|-------------|-----------------|
| **UAT-01** | Language selection | Selected language saved; next screen displayed |
| **UAT-02** | Voice selection | Voice type saved and used for TTS generation |
| **UAT-03** | Camera auto-capture | Automatically captures when alignment and lighting are good |
| **UAT-04** | Translation + Emotional TTS | Translated text and expressive narration displayed |
| **UAT-05** | Reading summary | Reading report shown with playback and session history |

# 3. Testing Plan

## 3.1 Architecture & Testing Goal (MVVM)

### 🧩 Architecture Overview
StoryBridge adopts the **MVVM (Model–View–ViewModel)** architecture for the Android frontend, and a **modular layered structure (Controller–Module–Model)** for the backend.  
Each layer will be tested independently to ensure reliability and fault isolation.

| Component | Role | Test Focus | Framework | Coverage Target |
|------------|------|-------------|------------|-----------------|
| **Model** | Handles business logic, data persistence, and API integration | Validate business rules, data schema, and transformation logic | JUnit (Kotlin), Pytest (Python) | ≥ 80% |
| **ViewModel** | Manages UI state, exposes LiveData, interacts with Model | Verify data flow between View and Model, state updates, and API call responses | JUnit, Mockito | ≥ 80% |
| **View (Activity / Fragment)** | UI presentation and user interaction | UI flow, error displays, button logic, navigation, accessibility | Espresso (Android UI Test) | ≥ 70% |
| **Backend Controller Layer** | Handles REST endpoints | Endpoint correctness, status codes, input validation | Django TestClient | ≥ 70% |
| **Backend Module Layer** | OCR / Translation / TTS workflow orchestration | Mock AI responses, ensure sequential execution and data consistency | Pytest, Mock API | ≥ 80% |
| **Database / Model Layer** | Entity relationships and data integrity | CRUD operations, cascading deletes, FK relationships | Pytest + Django ORM | ≥ 80% |

### 🎯 Testing Goals
- Ensure end-to-end validation from **image upload → OCR → Translation → TTS → UI playback**  
- Maintain **consistent user experience** under variable network latency  
- Achieve **≥ 80% coverage** for business logic (Model & ViewModel) and **≥ 70%** for UI and backend endpoints  
- Detect regressions automatically through **pre-merge CI testing**

---

## 3.2 Who (Responsibility Assignment)

| Team Role | Member | Responsibility |
|------------|---------|----------------|
| **PM (Project Manager)** | [Name] | Approves testing plan, reviews coverage reports, manages CI/CD integration |
| **Frontend Developer 1 (Android)** | [Name] | Unit tests for ViewModel & Model classes (JUnit, Mockito) |
| **Frontend Developer 2 (Android)** | [Name] | UI & integration tests for Activities and Navigation (Espresso) |
| **Backend Developer 1** | [Name] | Unit tests for OCRProcessor, TTSProcessor, TranslationProcessor |
| **Backend Developer 2** | [Name] | Integration tests for Django Views and REST APIs |
| **All Members** | — | Perform regression testing before releases; peer review each other’s test PRs |

---

## 3.3 When (Testing Schedule & Trigger)

| Stage | Trigger | Description | Responsible |
|--------|----------|--------------|--------------|
| **Local Unit Test** | On each feature branch commit | Run JUnit/Pytest locally; ensure individual component stability | Individual developer |
| **Pre-Merge CI Test** | Before PR merge to `develop` branch | GitHub Actions or Jenkins automatically run full test suite | All developers |
| **Integration Test** | After backend–frontend sync | Run end-to-end tests using staging API endpoints | Assigned test owner |
| **UAT (User Acceptance Test)** | After PM approval for release candidate | Conduct on real device and server; verify user scenarios (UAT-01 ~ UAT-05) | PM + All Members |
| **Regression Test** | Before deployment to EC2 | Automated + manual test of all major functions | Entire team |

---

## 3.4 Reporting & Metrics

- **Coverage Reports:**  
  - Android: `jacocoTestReport` (Gradle) → generates `.xml` & HTML reports  
  - Backend: `pytest --cov=.` → generates coverage summary in CI  
- **CI Integration:**  
  - Pull requests fail automatically if coverage falls below threshold  
  - Weekly test summary shared via Slack or Notion  
  - All test logs stored in `/reports/test/` folder for traceability