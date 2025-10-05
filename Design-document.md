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
- [3. Testing Plan](#3-testing-plan)
  - [3.1 Unit & Integration Testing](#31-unit--integration-testing)
  - [3.2 Acceptance Testing (UAT)](#32-acceptance-testing-u)

# 1. Document Revision History
|Version|Date|Description|
|---|---|---|
|Rev 1.0|2025-10-4|Initial version|
|Rev 1.1|2025-10-5|ER diagram update|

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-Level Architecture
<img width="660" height="328" alt="Architecture" src="https://github.com/user-attachments/assets/88adce65-aecd-4ff1-842e-2076a4d30e48" />

## 2.2. Class Diagrams
### 2.2.1 Android Class Diagram
<img width="900" height="1200" alt="Frontend_class" src="https://github.com/user-attachments/assets/14952029-f6b9-4dc7-a9b5-c07377a72239" />

### 2.2.2 Backend Class Diagram
<img width="900" height="500" alt="backend_class" src="https://github.com/user-attachments/assets/f4f08b56-35ce-44af-9395-a7c943d9848c" />

## 2.3 Database Model (ER Diagram)
<img width="900" height="400" alt="ER" src="https://github.com/user-attachments/assets/1bbde773-cb85-47a3-8f38-9641da1ce299" />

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

---

## 3.2 Acceptance Testing (UAT)
* TBD

| ID | User Story | Expected Result |
|----|-------------|-----------------|
| **UAT-01** | Language selection | Selected language saved; next screen displayed |
| **UAT-02** | Voice selection | Voice type saved and used for TTS generation |
| **UAT-03** | Camera auto-capture | Automatically captures when alignment and lighting are good |
| **UAT-04** | Translation + Emotional TTS | Translated text and expressive narration displayed |
| **UAT-05** | Reading summary | Reading report shown with playback and session history |
