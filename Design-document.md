# Project: StoryBridge
### **Table of Contents**
- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
  - [2.2 Class Diagrams](#22-class-diagrams)
    - [2.2.1 Android Class Diagram](#221-android-class-diagram)
    - [2.2.2 Backend Class Diagram](#222-backend-class-diagram)
  - [2.3 Database Model (ER Diagram)](#23-database-model-er-diagram)
  - [2.4 API Specification](#24-api-specification)
    - [2.4.1 Overview](#241-overview)
    - [2.4.2 Endpoints Summary](#242-endpoints-summary)
    - [2.4.3 Data Flow](#243-data-flow)
- [3. Testing Plan](#3-testing-plan)
  - [3.1 Unit & Integration Testing](#31-unit--integration-testing)
  - [3.2 Acceptance Testing (UAT)](#32-acceptance-testing-u)

# 1. Document Revision History
|Version|Date|Description|
|---|---|---|
|Rev 1.0|2025-10-4|Initial version|
|Rev 1.1|2025-10-5|ER diagram update|
|Rev 1.2|2025-10-16|System Architecture update|

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/45648dc2-5afe-4380-8ef5-619f1d248f66" />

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
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/6321287c-a9a5-43c5-8f91-9a930e8d8457" />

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
The backend exposes a set of RESTful APIs for processing images, managing books and pages, and retrieving user reading sessions.  
All requests and responses use **JSON** format unless otherwise specified.

### 2.4.2 Endpoints Summary

| Method | Endpoint | Description |
|---------|-----------|-------------|
| **POST** | `/api/process_image/` | Uploads an image to process OCR → Translation → TTS. Returns JSON containing `translated_text`, `audio_url`, and metadata. |
| **GET** | `/api/books/<user_uid>/` | Retrieves a list of books owned by the user. |
| **GET** | `/api/pages/<book_id>/` | Retrieves all pages of a given book, including translation and audio info. |
| **POST** | `/api/books/` | Creates a new book entry associated with a specific user. |
| **POST** | `/api/pages/` | Adds a new processed page to an existing book. |
| **GET** | `/api/sessions/<user_uid>/` | Fetches reading session history and metadata. |

### 2.4.3 Data Flow

- **POST** `/api/process_image/`

- **Request (from Android):**
  - Sent as `multipart/form-data` via **Retrofit**
  - Contains:
    | Key | Type | Description |
    |-----|------|-------------|
    | `image` | File | Captured book page image |
    | `lang` | String | Target translation language (e.g., `"en"`) |

- **Response (from Backend):**
  ```json
  {
    "image_url": "https://s3.amazonaws.com/storybridge/images/page_1.jpg",
    "translated_text": "The little bird flew over the hill.",
    "audio_url": "https://s3.amazonaws.com/storybridge/audio/page_1.mp3",
    "status": "success",
    "timestamp": "2025-10-05T12:30:00Z"
  }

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
