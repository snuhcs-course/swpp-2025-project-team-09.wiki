# Project Abstract
> **StoryBridge** is a software solution designed to ensure inclusive storytime for multicultural children who find Korean difficult to understand in Korean kindergartens. Recognizing that nearly all classroom books are exclusively in Korean, StoryBridge transforms physical Korean picture books into interactive, translated reading experiences in a child’s preferred non-Korean language. 
>
> This intentional direction fosters linguistic and cognitive growth. A strong home-language foundation is critical for cognitive, linguistic, and socio-emotional development, often leading to comparable or superior literacy in the majority language. StoryBridge ensures multicultural children can access the same classroom books for better comprehension and engagement.

### Main Features
---

**Automatic Page Capture**: Utilizes the CameraX API with edge/blur detection for automatic, hands-free page capture, accommodating the difficulty children have holding a book and a device.

**OCR and Translation**: Naver OCR extracts text and bounding boxes for accurate placement of translated overlays near the original Korean text. GPT-3.5 handles the translation due to its multilingual strength.

**Emotional Text-to-Speech (TTS)**: The system employs a prompt-based approach using GPT-3.5 to infer dynamic emotional context from the translated text. This analysis generates fine-grained prompts (e.g., "whisper suspensefully") to vocalize the story with appropriate feeling, maximizing engagement.



# Customer
🧒 Multicultural children in Korea who find **Korean difficult to understand**, along with their parents and educators.

# Competitive Landscape
### 1. Identify the competitors of the market
- StoryBridge operates in the **'Phygital' (Physical + Digital) interactive children's book market**. 
- Competitors fall into three main categories:

|Competitors|Example|Key Characteristics|
|------|---|---|
|1. Digital Content Libraries|Offer a massive, subscription-based library of pre-selected digital eBooks and audiobooks.|Epic!, ReadingIQ, Vooks|
|2. AR/XR Specific Content Providers|Utilize Augmented Reality (AR) or Extended Reality (XR) to provide an immersive experience for specific, pre-produced book titles. The content library is fixed and limited.|National Library for Children and Young Adults’ ‘XR Book Play’|
|3. Traditional Publishers' Enhanced Apps|Deliver digital versions of bestsellers and read-aloud narration.|Kindle/Apple Books|


### 2. What makes our project different
|Differentiation Factor|StoryBridge's Unique Feature|Competitors' Common Limitations|
|------|---|---|
|Content Flexibility|Empowers users to create interactive experiences with any Korean physical picture book they already own.|Limited to a fixed library of pre-selected digital titles (Epic!) or a small, specific selection of AR/XR-enabled books ('XR Book Play').|
|Interaction Model|Facilitates a Phygital experience, seamlessly blending the physical and digital worlds to enhance reading comprehension and engagement.|Often treats reading as a solitary digital activity or an in-app "game" that distracts from the original text.|
|Audio Experience|Features Emotional Text-to-Speech (TTS) that analyzes the story's emotional context for a deeply engaging and expressive narration.|Generic translation apps (e.g., Papago) provide only a mechanical, functional voice or simple text overlay, lacking emotional resonance.|
|Economic/Emotional Value|Maximizes the value of existing physical books and maintains the familial ritual of reading a physical book.|Requires an ongoing subscription fee for the digital library or investment in new, specific-use hardware/books.|


### 3. In essence
- StoryBridge sets itself apart by transforming a child's physical picture books into interactive experiences, a stark contrast to services limited to a fixed library of pre-selected digital content. While platforms like the National Library for Children and Young Adults’ ‘XR Book Play’ and ‘Epic!’ offer a limited selection of pre-produced stories, StoryBridge empowers users to utilize any Korean book, offering a virtually unlimited and personalized reading experience. 
- Furthermore, its Emotional TTS provides a deeply engaging and expressive narrative, unlike the mechanical narration of simple translation apps.

# Functional Requirements
- [User Stories & User Acceptance Criteria with Acceptance Tests](https://github.com/snuhcs-course/swpp-2025-project-team-09/wiki/User-Stories-&-Acceptance-Criteria)

# Non-Functional Requirements
### Performance and Response Latency
- **Goal**: Minimize the time delay between a user capturing a page and the system delivering the interactive audio/visual experience.
- **Optimization**: Introduce parallel processing in the translation-emotion analysis-TTS (Text-to-Speech) pipeline. This will allow the system to initiate emotional analysis and TTS generation immediately after the translation output is received, significantly reducing the overall perceived response latency.

# UI Requirements
- [Prototype (via Figma)](https://github.com/snuhcs-course/swpp-2025-project-team-09/wiki/Prototype)
- [App Flow & UI Specification](https://github.com/snuhcs-course/swpp-2025-project-team-09/wiki/App-Flow-&-UI-Specification)