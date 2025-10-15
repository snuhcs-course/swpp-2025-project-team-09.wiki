## Summary

### UserApi.kt
Name | Endpoint | Type | Description | Related Activity
-- | -- | -- | -- | --
userRegister() |/user/register | POST | 앱을 처음 열었을  때 호출. 유저 등록.   |LandingActivity 
userLogin() |/user/login | POST | 이미 등록된 유저가 앱을 열었을 때 호출.  |LandingActivity
userLang() |/user/lang | PATCH | 유저가 학습을 원하는 언어 설정.  |LandingActivity <br> SettingsActivity
userInfo() |/user/info | GET | MainActivity에 로드하기 위해 유저가 이전에 학습한 세션 정보 호출. |LandingActivity

<br><br>

### SessionApi.kt
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
| sessionStart() | /session/start | POST | 새로운 리딩 세션 시작. | StartSessionActivity |
| sessionVoice() | /session/voice | POST | TTS 목소리 선택. | VoiceSelectActivity|
| sessionEnd() | /session/end | POST | 진행 중인 리딩 세션 종료. 사용자 선택에 따라 저장 결정. | FinishActivity|
| sessionStats() | /session/stats | GET | 종료 화면에서 보여 줄 학습 관련 기록들 호출. | FinishActivity|
| sessionInfo() | /session/{session_id}/info | GET | 메인 화면에서 보여줄 간략한 정보들 (title, cover, date) 호출.| MainActivity|
| sessionReview() | /session/{session_id}/review | GET | 이전에 진행했던 세션의 정보를 모두 호출. Main에서 세션 카드를 눌렀을 때 호출.| MainActivity|

<br><br>

### ProceessApi.kt
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
|processUpload()|/process/upload|POST|캡쳐한 이미지 업로드.|StartSessionActivity <br> CameraActivity|
|processCheckOCRTranslation()|/process/check_ocr|GET|OCR, 번역 진행도 호출. progress bar을 표시하는 데 사용.|LoadingActivity|
|processCheckTTS()|/process/check_tts|GET|TTS 진행도 호출. progress bar을 표시하는 데 사용.|LoadingActivity <br> ReadingActivity|

<br><br>

### PageApi.kt
| Name | Endpoint | Type | Description | Related Activity |
|---|---|---|---|---|
|pageGetImage()|/page/get_image|GET|이미지 받아오기.|LoadingActivity|
|pageGetOCRTranslation()|/page/get_ocr|GET|원본 텍스트, 번역 텍스트, bounding box 정보 호출. response가 온 직후 ReadingActivity로 넘어감. |LoadingActivity|
|pageGetTTS()|/page/get_tts|GET|TTS 오디오 호출. latency를 고려하여 ReadingActivity에서 처리|ReadingActivity|


<br><br><br>

## FE ↔ BE

### 1. User : Initialization, Language preference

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


### 2. Session: Start reading session, Voice preference, Get Info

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

### 3. Process: Send Image & Check Results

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

### 4. Page: Get Image, OCR, TTS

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

## BE ↔ AI

- 1-1. OCR (Naver Clova)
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
- 2-1. Translation (GPT-4o-mini)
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
            
- 3-1. TTS (GPT-4o-mini)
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