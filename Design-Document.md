# Project: StoryBridge
### **Table of Contents**
- [Project: StoryBridge](#project-storybridge)
    - [**Table of Contents**](#table-of-contents)
- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
  - [2.2. Class Diagrams](#22-class-diagrams)
    - [2.2.1 Frontend Class Diagram](#221-frontend-class-diagram)
    - [2.2.2 Backend Class Diagram](#222-backend-class-diagram)
  - [2.3 Database Model (ER Diagram)](#23-database-model-er-diagram)
    - [USER Table](#user-table)
    - [SESSION Table](#session-table)
    - [PAGE Table](#page-table)
    - [BB (Bounding Box) Table](#bb-bounding-box-table)
  - [Relationship Summary](#relationship-summary)
    - [Cardinality Details](#cardinality-details)
  - [Key Constraints Summary](#key-constraints-summary)
    - [Primary Keys (PK)](#primary-keys-pk)
    - [Unique Keys (UK)](#unique-keys-uk)
    - [Foreign Keys (FK)](#foreign-keys-fk)
  - [Data Flow Example](#data-flow-example)
  - [Notes](#notes)
  - [2.4 API Specification](#24-api-specification)
    - [2.4.1 Overview](#241-overview)
    - [2.4.2 Summary](#242-summary)
    - [2.4.3  1. User : Initialization, Language preference](#243--1-user--initialization-language-preference)
    - [2.4.4 2. Session: Start reading session, Voice preference, Get Info](#244-2-session-start-reading-session-voice-preference-get-info)
    - [2.4.5 3. Process: Send Image \& Check Results](#245-3-process-send-image--check-results)
    - [2.4.6 4. Page: Get Image, OCR, TTS](#246-4-page-get-image-ocr-tts)
    - [2.4.7 5. BE ↔ AI](#247-5-be--ai)
- [3. Testing Plan](#3-testing-plan)
  - [3.1 Architecture \& Testing Goal (MVVM)](#31-architecture--testing-goal-mvvm)
    - [Architecture Overview](#architecture-overview)
    - [**Frontend (Android – MVVM)**](#frontend-android--mvvm)
    - [**Backend (Django – Modular Layered)**](#backend-django--modular-layered)
    - [Acceptance Testing (UAT)](#acceptance-testing-uat)
  - [3.3 Coverage (Testing Schedule \& Trigger)](#33-coverage-testing-schedule--trigger)
    - [Overall FE Test Coverage (Jacoco, 25.12.07)](#overall-fe-test-coverage-jacoco-251207)
    - [Trigger](#trigger)
    - [Coverage Breakdown](#coverage-breakdown)
    - [Covered Components](#covered-components)
    - [Known Gaps / Future Improvements](#known-gaps--future-improvements)
    - [Overall BE Test Coverage (Pytest, 25.11.16)](#overall-be-test-coverage-pytest-251116)
    - [Trigger](#trigger-1)
    - [Test Folder Structure](#test-folder-structure)
    - [Coverage Breakdown](#coverage-breakdown-1)
    - [Covered Components](#covered-components-1)
    - [Test Categories](#test-categories)
    - [Known Gaps / Future Improvements](#known-gaps--future-improvements-1)


# 1. Document Revision History
|Version|Date|Description|
|---|---|---|
|Rev 1.0|2025-10-4|Initial version|
|Rev 1.1|2025-10-5|ER diagram update|
|Rev 1.2|2025-10-16|System Architecture update|
|Rev 1.3|2025-10-19|Overall Update: class diagrams, api specification|
|Rev 1.4|2025-11-2|Api specification & testing plan update|
|Rev 1.5|2025-11-16|Class Digram, Database model, api specification, Testing plan & result update|
|Rev 1.6|2025-12-01|FE Testing result update|
|Rev 1.7|2025-12-07|FE Testing result final update|

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/ac0d51ec-1a57-4eec-ba3b-4cdc4c427fe6" />

The system consists of **three main modules — Frontend, Backend, and AI. —**

- **Frontend (Android + Kotlin)**
  - Built with **Kotlin**
  - Uses **Google ML Kit** for automatic page capture
  - Communicates with the server via **Retrofit**, sending requests and receiving data such as translated text and generated audio

- **Backend (Django + sqlite3)**
  - Serves as the bridge between the Android client and AI services.
  - Stores metadata and processing results in **SQLite3**, a lightweight, serverless, and self-contained SQL database engine.
  - Handles image upload, OCR (Clova), translation, and TTS (OpenAI).
  - Utilizes **LangChain** and **LangGraph** to manage AI workflows and orchestrate multi-step language tasks.

- **AI (Clova, OpenAI)**
  - **Clova OCR** extracts Korean text from images.  
  - **OpenAI** translates the text into English and generates **emotion-based TTS**.

- **Deploy (Amazon EC2)**
  - Server for deployment

## 2.2. Class Diagrams
### 2.2.1 Frontend Class Diagram
<img width="1000" alt="FE class diagram image" src="https://github.com/user-attachments/assets/62c99f38-f221-4866-b443-d8a21d307ade" />

| Class / Component | Role & Description |
|-------------------|--------------------|
| **LandingActivity** | The first screen shown when the app launches. Displays the app logo briefly before navigating to the main page. |
| **MainActivity** | The main entry point of the app. Handles navigation to new reading sessions and the settings page. |
| **SettingActivity** | Manages user preferences such as language, voice type, and UI options. Saves configurations to local storage. |
| **StartSessionActivity** | Initializes a new reading session by communicating with the backend to create a session ID. |
| **CameraSessionActivity** | Manages camera session workflow - Launches CameraActivity for image capture.|
| **CameraActivity** | Uses **CameraX** to automatically capture book pages and upload images to the backend for OCR and translation. |
| **VoiceSelectActivity** | Allows users to select a preferred voice type (male/female) before starting a reading session. |
| **ContentInstructionActivity** | Indicate users that it's time to capture the content clearly. |
| **LoadingActivity** | Displays a loading screen while waiting for backend processing. Receives OCR/translation/TTS results and session metadata. |
| **ReadingActivity** | Displays the translated text and plays the generated audio. Loads image and audio URLs from **S3 storage**. |
| **FinishActivity** | Shown after a reading session ends. Provides a brief summary about the session(time, pages, word counts) to encourage users. |
| **DecideSaveActivity** | Shows save/discard option that user can decide whether to save session. Return to Main button shows up after selection.|


| Class / Component | Role & Description |
|-------------------|--------------------|
| **SessionCard** | Represents a visual card component summarizing past or ongoing reading sessions in the main view. |
| **TopNavigationBar** | Common top navigation bar for MainActivity, includes title and settings button for changing language. |
| **BottomNavigation** | Persistent bottom navigation mene while reading that shows page information. Also provides buttons for adding page, and traversal to previous/next page. |
| **LeftOverlay** | Semi-transparent overlay used in **ReadingActivity** to for traversal between arbitrary pages.|


| Class / Component | Role & Description |
|-------------------|--------------------|
| **UserApi** | Defines API endpoints related to user data (e.g., preferences, login if applicable). |
| **SessionApi** | Handles backend communication for creating, updating, and retrieving reading sessions. |
| **ProgressApi** | Manages synchronization of user progress and reading history between client and server. |
| **PageApi** | Fetches or uploads individual page data, including OCR and translation results. |


| Class / Component | Role & Description |
|-------------------|--------------------|
| **RetrofitClient** | Singleton class configuring **Retrofit** with base URL, JSON converter, and authentication headers for all API calls. |
| **AppSettings** | Utility class managing shared preferences such as storing language. |

For more information like specific member functions or MVVM pattern implementations refer to [FrontEnd Class diagram](https://github.com/snuhcs-course/swpp-2025-project-team-09/wiki/FrontEnd-Class-diagram) page.
 
<br><br>
### 2.2.2 Backend Class Diagram
<img width="1000" alt="backend_class" src="https://github.com/user-attachments/assets/56930c91-30f5-4bfc-8fe9-5d64c55c3c5a" />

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

For more information refer to [Backend Class diagram](https://github.com/snuhcs-course/swpp-2025-project-team-09/wiki/Backend-Class-diagram) page.

<br><br>

## 2.3 Database Model (ER Diagram)
<img width="1000" height="180" alt="er update_1116" src="https://github.com/user-attachments/assets/aee2d2e1-272d-4521-b035-2a3a6da57f9d" />

### USER Table

**Table Name:** `apis_user`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| uid | UUID | **PK** | Primary Key, auto-generated UUID |
| device_info | VARCHAR(255) | **UK, NOT NULL** | Unique device identifier |
| language_preference | VARCHAR(20) | NOT NULL, DEFAULT 'en' | User's target language |
| created_at | DATETIME | NOT NULL | Account creation timestamp |
| updated_at | DATETIME | NOT NULL, AUTO | Last update timestamp |

**Indexes:**
- PRIMARY KEY: `uid`
- UNIQUE KEY: `device_info`

---

### SESSION Table

**Table Name:** `apis_session`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | **PK** | Primary Key, auto-generated UUID |
| user_id | UUID | **FK → USER.uid, NOT NULL, CASCADE** | Foreign Key to User |
| title | VARCHAR(255) | NOT NULL | Book title (Korean) |
| translated_title | VARCHAR(255) | NULLABLE | Translated book title |
| cover_img_url | TEXT | NULLABLE | Cover image file path |
| created_at | DATETIME | NOT NULL | Session start time |
| ended_at | DATETIME | NULLABLE | Session end time |
| isOngoing | BOOLEAN | NOT NULL, DEFAULT TRUE | Session status flag |
| totalPages | INTEGER | NOT NULL, DEFAULT 0 | Total number of pages |
| totalWords | INTEGER | NOT NULL, DEFAULT 0 | Total words read |
| voicePreference | VARCHAR(50) | NULLABLE | Voice style ('echo'/'shimmer') |

**Indexes:**
- PRIMARY KEY: `id`
- FOREIGN KEY: `user_id` → `USER.uid`

**Relationships:**
- **Many-to-One**: SESSION → USER (via `user_id`)
- **One-to-Many**: SESSION → PAGE (reverse: `pages`)

---

### PAGE Table

**Table Name:** `apis_page`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | INTEGER | **PK, AUTO_INCREMENT** | Primary Key |
| session_id | UUID | **FK → SESSION.id, NOT NULL, CASCADE** | Foreign Key to Session |
| img_url | TEXT | NULLABLE | Page image file path |
| audio_url | TEXT | NULLABLE | Deprecated (use BB.audio_base64) |
| translation_text | TEXT | NULLABLE | Deprecated (use BB.translated_text) |
| bbox_json | JSON | DEFAULT {} | Deprecated (use BB table) |
| created_at | DATETIME | NOT NULL | Page creation timestamp |

**Indexes:**
- PRIMARY KEY: `id`
- FOREIGN KEY: `session_id` → `SESSION.id`

**Relationships:**
- **Many-to-One**: PAGE → SESSION (via `session_id`)
- **One-to-Many**: PAGE → BB (reverse: `bbs`)

**Notes:**
- All text/audio data is now stored in BB (Bounding Box) table

---

### BB (Bounding Box) Table

**Table Name:** `apis_bb`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | INTEGER | **PK, AUTO_INCREMENT** | Primary Key (implicit) |
| page_id | INTEGER | **FK → PAGE.id, NOT NULL, CASCADE** | Foreign Key to Page |
| original_text | TEXT | NOT NULL | Korean OCR text |
| translated_text | TEXT | NULLABLE | Translated text (English/Chinese) |
| audio_base64 | JSON | DEFAULT [] | List of base64-encoded audio clips |
| coordinates | JSON | DEFAULT {} | Bounding box coordinates {x1,y1,x2,y2,x3,y3,x4,y4} |
| tts_status | VARCHAR(20) | NOT NULL, DEFAULT 'pending' | TTS processing status |

**Indexes:**
- PRIMARY KEY: `id`
- FOREIGN KEY: `page_id` → `PAGE.id`

**Relationships:**
- **Many-to-One**: BB → PAGE (via `page_id`)

**Enumerations:**
- `tts_status`: ['pending', 'processing', 'ready', 'failed']

**JSON Field Schemas:**
- `coordinates`:
  ```json
  {
    "x1": float,
    "y1": float,
    "x2": float,
    "y2": float,
    "x3": float,
    "y3": float,
    "x4": float,
    "y4": float
  }
  ```
- `audio_base64`:
  ```json
  ["base64_string_1", "base64_string_2", ...]
  ```

---

## Relationship Summary

```
USER (1) ──────────── (N) SESSION
                        │
                        │
                        └── (1) ──────────── (N) PAGE
                                                │
                                                │
                                                └── (1) ──────────── (N) BB
```

### Cardinality Details

| Parent | Relationship | Child | Cardinality | ON DELETE |
|--------|--------------|-------|-------------|-----------|
| USER | creates | SESSION | 1:N | CASCADE |
| SESSION | contains | PAGE | 1:N | CASCADE |
| PAGE | has | BB | 1:N | CASCADE |

**Cascade Behavior:**
- Deleting a `USER` → Deletes all `SESSION` records → Deletes all `PAGE` records → Deletes all `BB` records
- Deleting a `SESSION` → Deletes all `PAGE` records → Deletes all `BB` records
- Deleting a `PAGE` → Deletes all `BB` records

---

## Key Constraints Summary

### Primary Keys (PK)
- `USER.uid` - UUID (auto-generated)
- `SESSION.id` - UUID (auto-generated)
- `PAGE.id` - INTEGER (auto-increment)
- `BB.id` - INTEGER (auto-increment, implicit)

### Unique Keys (UK)
- `USER.device_info` - Ensures one user per device

### Foreign Keys (FK)
- `SESSION.user_id` → `USER.uid` (CASCADE)
- `PAGE.session_id` → `SESSION.id` (CASCADE)
- `BB.page_id` → `PAGE.id` (CASCADE)

---

## Data Flow Example

```
1. User registers
   └─> USER record created with unique device_info

2. User starts reading session
   └─> SESSION record created (linked to USER)

3. User uploads page image
   └─> PAGE record created (linked to SESSION)
       └─> OCR detects text regions
           └─> Multiple BB records created (linked to PAGE)
               ├─> Each BB has original_text (Korean)
               ├─> Translation pipeline populates translated_text
               └─> TTS pipeline populates audio_base64

4. User ends session
   └─> SESSION.ended_at updated
   └─> SESSION.isOngoing set to False

5. User deletes session
   └─> SESSION deleted (CASCADE)
       └─> All PAGE records deleted
           └─> All BB records deleted
```

---

## Notes

- All UUID fields use `uuid.uuid4()` for generation
- All DATETIME fields use `timezone.now()` for defaults
- JSON fields are used for flexible storage of coordinates and audio data
- The `audio_url`, `translation_text`, and `bbox_json` fields in PAGE are deprecated and kept for backward compatibility
- Current architecture stores all text/audio data in BB (Bounding Box) table for granular control


## 2.4 API Specification

### 2.4.1 Overview
The backend exposes a set of RESTful APIs for processing images, managing sessions and pages, and retrieving user reading sessions.  
All requests and responses use **JSON** format unless otherwise specified.

### 2.4.2 Summary

**UserApi.kt**
Name | Endpoint | Type | Description | Related Activity
-- | -- | -- | -- | --
userRegister() |/user/register | POST | Called when app is first opened. Register new user.   |LandingActivity 
userLogin() |/user/login | POST | Called when registered user opens the app.  |LandingActivity
userLang() |/user/lang | PATCH | Set user's preferred learning language.  |LandingActivity <br> SettingsActivity
userInfo() |/user/info | GET | Retrieve user's previous session information to load in MainActivity. |LandingActivity

<br><br>

**SessionApi.kt**
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
| sessionStart() | /session/start | POST | Start a new reading session. | StartSessionActivity |
| sessionVoice() | /session/voice | POST | Select TTS voice preference. | VoiceSelectActivity|
| sessionEnd() | /session/end | POST | End ongoing reading session. Save decision based on user selection. | FinishActivity|
| sessionStats() | /session/stats | GET | Retrieve learning statistics to display on finish screen. | FinishActivity|
| sessionInfo() | /session/info | GET | Retrieve brief information (title, cover, date) to display on main screen.| MainActivity|
| sessionReview() | /session/review | GET | Retrieve all information of a previous session. Called when session card is clicked on Main.| MainActivity|
| sessionReload() | /session/reload | GET | Retrieve session and page information to resume reading from a specific page. | ReadingActivity|
| sessionReloadAll() | /session/reload_all | GET | Retrieve all page information of the entire session. | MainActivity|
| sessionDiscard() | /session/discard | POST | Delete all data related to session (Session, Pages, BBs, image files). | DecideSaveActivity|

<br><br>

**ProceessApi.kt**
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
|processUpload()|/process/upload|POST|Upload captured image.|StartSessionActivity <br> CameraActivity|
|processUpload()|/process/upload_cover|POST|Upload captured cover image. Retrieve book title and male/female TTS samples|StartSessionActivity <br> CameraActivity|
|processCheckOCRTranslation()|/process/check_ocr|GET|Check OCR and translation progress. Used to display progress bar.|LoadingActivity|
|processCheckTTS()|/process/check_tts|GET|Check TTS progress. Used to display progress bar.|LoadingActivity <br> ReadingActivity|

<br><br>

**PageApi.kt**
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
|pageGetImage()|/page/get_image|GET|Retrieve image.|LoadingActivity|
|pageGetOCRTranslation()|/page/get_ocr|GET|Retrieve original text, translated text, and bounding box information. Navigate to ReadingActivity immediately after response. |LoadingActivity|
|pageGetTTS()|/page/get_tts|GET|Retrieve TTS audio. Processed in ReadingActivity considering latency|ReadingActivity|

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
- 2-7. Reload Session
    - **Endpoint:** `/session/reload`
    - **Request (GET)**

        ```python
        {
          "user_id": "string",
          "started_at": "datetime",
          "page_index": "integer"
        }
        ```

    - **Response**
        - **Status: 200 OK**

            ```python
            {
              "session_id": "string",
              "page_index": "integer",
              "image_base64": "string",
              "translation_text": "string",
              "audio_url": "string"
            }
            ```

        - **Status: 400 Bad Request**

            ```python
            {
              "error_code": 400,
              "message": "Missing required parameters"
            }
            ```

        - **Status: 404 Not Found**

            ```python
            {
              "error_code": 404,
              "message": "SESSION__NOT_FOUND"
            }
            ```

        - **Status: 500 Internal Server Error**
- 2-8. Reload All Session
    - **Endpoint:** `/session/reload_all`
    - **Request (GET)**

        ```python
        {
          "user_id": "string",
          "started_at": "datetime"
        }
        ```

    - **Response**
        - **Status: 200 OK**

            ```python
            {
              "session_id": "string",
              "started_at": "datetime",
              "pages": [
                {
                  "page_index": "integer",
                  "img_url": "string",
                  "translation_text": "string",
                  "audio_url": "string",
                  "ocr_results": [
                    {
                      "bbox": {
                        "x": "integer",
                        "y": "integer",
                        "width": "integer",
                        "height": "integer"
                      },
                      "original_txt": "string",
                      "translated_text": "string"
                    }
                  ]
                }
              ]
            }
            ```

        - **Status: 400 Bad Request**
        - **Status: 404 Not Found**

            ```python
            {
              "error_code": 404,
              "message": "SESSION__NOT_FOUND"
            }
            ```

        - **Status: 500 Internal Server Error**
- 2-9. Discard Session
    - **Endpoint:** `/session/discard`
    - **Request (POST)**

        ```python
        {
          "session_id": "string"
        }
        ```

    - **Response**
        - **Status: 200 OK**

            ```python
            {
              "message": "Session discarded successfully"
            }
            ```

        - **Status: 400 Bad Request**

            ```python
            {
              "error": "Missing session_id"
            }
            ```

        - **Status: 404 Not Found**

            ```python
            {
              "error_code": 404,
              "message": "SESSION__NOT_FOUND"
            }
            ```

        - **Status: 500 Internal Server Error**

            ```python
            {
              "error": "Internal server error message"
            }
            ```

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
           "session_id": "string",           # Session UUID (same as input)
           "page_index": 0,                  # Cover page is always 0
           "status": "ready",                # Returns immediately with completed status
           "submitted_at": "datetime",       # Upload timestamp (ISO8601)
           "title": "string",                # Book title extracted via OCR
           "tts_male": "string (base64)",    # Male voice (Echo) audio base64
           "tts_female": "string (base64)"   # Female voice (Shimmer) audio base64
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
            "text_with_context": "[PREVIOUS]: ...\n[CURRENT]: Korean sentence\n[NEXT]: ...",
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

## 3.1 Architecture & Testing Goal (MVVM)

### Architecture Overview
StoryBridge adopts the **MVVM (Model–View–ViewModel)** architecture for the Android frontend and a **modular layered structure (Controller–Module–Model)** for the Django backend.  

---

### **Frontend (Android – MVVM)**
| Type | Framework | Target Components |
|------|-----------|-------------------|
| **Local Unit Test – Parsing** | JUnit + Gson | Retrofit response models (OCR, TTS, Session, Page); JSON parsing correctness |
| **Local Unit Test – ViewModel** | JUnit + Coroutines Test + MockK | StateFlow logic, state transitions (save / discard / loading), error handling |
| **Local Unit Test – Repository** | JUnit + MockWebServer | Retrofit networking, HTTP edge cases, null-body handling, Result wrapping |
| **UI Instrumentation Test (including View and ViewModelFactory test)** | Espresso (real device) | Activity navigation, button behavior, ViewModel interaction, visibility and toast validation |
| **Focus** |  | **Achieve ≥ 80% Instruction Coverage** and **≥ 70% Branch Coverage** across the Android frontend. Ensure reliable JSON parsing, correct ViewModel behavior, stable Repository–API interaction, and validated end-to-end UI flows on real devices. |

---

### **Backend (Django – Modular Layered)**
| Type | Framework | Coverage Goal | Target Components |
|------|------------|----------------|-------------------|
| **Unit Test (Backend)** | **Pytest** | ≥ 80% | OCRProcessor, TranslationProcessor, TTSProcessor, Django Models |
| **Integration Test (Backend)** | **Django TestClient** | ≥ 80% | Full API pipeline (OCR → Translation → TTS), Views, URLs, Middleware |
| **Focus** |  |  | Validate AI workflow orchestration, endpoint responses, DB model logic, and REST API consistency. |

---

### Acceptance Testing (UAT)

| ID | User Story | Expected Result |
|----|-------------|-----------------|
| **UAT-01** | Language selection | Selected language saved; next screen displayed |
| **UAT-02** | Voice selection | Voice type saved and used for TTS generation |
| **UAT-03** | Camera auto-capture | Automatically captures when alignment and lighting are good |
| **UAT-04** | Translation + Emotional TTS | Translated text and expressive narration displayed |
| **UAT-05** | Reading summary | Reading report shown with playback and session history |


## 3.3 Coverage (Testing Schedule & Trigger)

### Overall FE Test Coverage (Jacoco, 25.12.07)

**Unit & Integration test**

<img width="950" height="350" alt="image" src="https://github.com/user-attachments/assets/2d202aaa-a07b-4863-8a56-ab1363623e0c" />

- **Instruction(Line) Coverage:** 80% (Meets the criteria)
- **Branch Coverage:** 54%

**Unit test(data, network packages) only**

<img width="625" height="500" alt="image" src="https://github.com/user-attachments/assets/d38c0c78-e79a-47f5-8811-11d83ca59414" />

- **Instruction(Line) Coverage:** 91% (Meets the criteria)
- **Branch Coverage:** 63%

### Trigger
**Unit & Integration test**

- Run `./gradlew clean jacocoTestReport` with a real device connected.  

- After execution, the Jacoco coverage report can be viewed at:
`app/build/reports/jacoco/jacocoTestReport/html/index.html`

**Unit test only**

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/3db39a9a-dca9-492f-8573-c15b4e8168a5" />

- Change test configuration: `Modify Run configuration > Specify packages > only select data, ntework packages (w/o ui package)`
- Then `Run unit test`

### Coverage Breakdown
| Test Type | Description | Coverage Contribution |
|----------|-------------|-----------------------|
| **Local Unit Test – Parsing** | Gson parsing tests for OCR/TTS/Session/Page response models | High (100%) |
| **Local Unit Test – ViewModel** | StateFlow transitions, error handling | High (100%) except branch coverage |
| **Local Unit Test – Repository** | Retrofit + MockWebServer endpoint tests | High |
| **UI Instrumentation Test - Activity(View, ViewModelFactory)** | Espresso test on real device (navigation, visibility, button logic) | Medium except branch coverage |

- Repository test
<img width="750" height="120" alt="image" src="https://github.com/user-attachments/assets/f177cdea-d6be-44bb-8650-7844d14ff1ea" />

- MVVM test example - Main page
<img width="750" height="120" alt="image" src="https://github.com/user-attachments/assets/f71f0b24-08b5-4ede-83a1-a18e62d8cc55" />

### Covered Components
- Retrofit data models (OCR, TTS, Session, Page)
- ViewModel state machines (e.g., DecideSaveViewModel)
- Repository API logic and HTTP edge cases
- Activity-level UI flows (Camera, Reading, Save / Discard flow)

### Known Gaps / Future Improvements
- CameraX / MLKit pipeline excluded from coverage
- Navigation + lifecycle branches not fully captured
- Instrumentation tests contribute limited branch coverage

---

### Overall BE Test Coverage (Pytest, 25.11.16)

<img width="750" alt="image" src="https://github.com/user-attachments/assets/586a1175-1157-4976-a2b1-cc23360a2761" />


- **Overall Coverage:** 94% (Exceeds the 80% goal)
- **Total Tests:** 353 passed
- **Execution Time:** 7.67 seconds

### Trigger

**Option 1: Coverage report**
```bash
cd backend
pytest --cov=apis
```

**Option 2: CLI interface**
```bash
cd backend
python run_tests.py
```

### Test Folder Structure

```
tests/
├── integration/
│   ├── __init__.py
│   ├── controller/
│   │   ├── test_page_controller_integration.py
│   │   ├── test_process_controller_integration.py
│   │   ├── test_session_controller_integration.py
│   │   └── test_user_controller_integration.py
│   └── models/
│       ├── test_page_bb_integration.py
│       ├── test_session_page_integration.py
│       └── test_user_session_integration.py
└── unit/
    ├── controller/
    │   ├── test_page_controller.py
    │   ├── test_process_controller.py
    │   ├── test_session_controller.py
    │   └── test_user_controller.py
    ├── models/
    │   ├── test_bb_model.py
    │   ├── test_page_model.py
    │   ├── test_session_model.py
    │   └── test_user_model.py
    └── modules/
        ├── test_ocr_processor.py
        └── test_tts_processor.py
```

### Coverage Breakdown

| Test Type | Description | Coverage Contribution |
|----------|-------------|-----------------------|
| **Integration Test – Controllers** | Full pipeline testing with real model objects for user, session, page, and process controllers | High (97-100%) |
| **Integration Test – Models** | Multi-model interaction tests (User-Session, Session-Page, Page-BB relationships) | High (100%) |
| **Unit Test – Controllers** | Isolated view logic tests for each controller endpoint | High (97-100%) |
| **Unit Test – Models** | Database model logic and methods (User, Session, Page, BB) | High (100%) |
| **Unit Test – Modules** | OCR and TTS processing logic, internal algorithm validation | Medium-High (OCR: 97%, TTS: 72%) |

**Component-Level Coverage:**
- **Controllers:** 97-100% (process_controller: 100%, session_controller: 98%, page_controller: 97%, user_controller: 100%)
- **Models:** 100% across all models (User, Session, Page, BB)
- **Modules:** OCR 97%, TTS 72%

### Covered Components

- **Controller Layer:**
  - User registration, login, language preference management
  - Session lifecycle (start, voice selection, end, stats, review)
  - Image upload and AI processing pipeline orchestration
  - Page-level OCR, translation, and TTS retrieval endpoints

- **Model Layer:**
  - User model (device registration, language preference)
  - Session model (metadata, page management, statistics calculation)
  - Page model (image storage, processing status)
  - BB (Bounding Box) model (OCR text, translation, TTS audio, coordinates)

- **Module Layer:**
  - OCR processing workflow (Naver Clova API integration, text extraction)
  - TTS processing workflow (OpenAI TTS API integration, emotion-based audio generation)

### Test Categories

**Integration Tests:**
- **controller/**: Real database operations with model persistence, full request-response cycle validation
- **models/**: Cross-model relationship testing (CASCADE deletion, foreign key constraints)

**Unit Tests:**
- **controller/**: Endpoint logic, request validation, error handling, response formatting
- **models/**: Model methods, field validation, default values, business logic
- **modules/**: Internal processing algorithms, API call mocking, error recovery

### Known Gaps / Future Improvements

- **TTS module coverage (72%):** Some edge cases in emotion detection and audio chunking logic not fully tested
- **External API dependency:** Tests use mocked responses; integration with actual Clova OCR and OpenAI TTS should be validated in staging environment
- **Concurrency testing:** Multi-user concurrent session processing not extensively covered
- **Performance testing:** Load testing for batch OCR/TTS processing not included in current test suite

---

