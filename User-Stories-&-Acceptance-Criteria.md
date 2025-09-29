# What we already wrote in-class

User Story 1:
As a 5-year-old Korean–Vietnamese child in a Korean kindergarten, I want my classroom’s Korean picture books to appear with Vietnamese text and an expressive read-aloud, so that I can follow the same books as my friends and grow my Korean and home-language skills together.

User Story 2:
As a parent, I hope my child feels proud when looking at the learning reports provided by the app and thinks, 'Wow, I've learned so much!' The reason is that I want my child to see their own growth and gain greater motivation.

# New User Stories
**1-1. Landing Page**
- As a user (both multicultural child and their parents), I can see the app logo when the app launches, so that I recognize it is starting.

**1-2. Language Selection Page**
- As a multicultural child, I can see the language selection buttons for English and Vietnamese, so that I know which languages I can choose from.
- As a multicultural child, I can choose my preferred language as English, so that I can read and listen to books in a language I understand.
- As a multicultural child, I can choose my preferred language as Vietnamese, so that I can read and listen to books in a language I understand.

**2-1 Main Page**
- Book selection
    - As a multicultural child, I can see my previous reading list, so that I can know what I have read before.
    - As a multicultural child, I can see the book covers in my previous reading list, so that I can easily recognize each book.
    - As a multicultural child, I can see the book titles in my previous reading list, so that I can identify the name of each book.
    - As a multicultural child, I can see the reading dates of the books in my previous reading list, so that I can recall when I read them.
    - As a multicultural child, I can tap the `Continue button` on one of the books in my reading list,
    - As a multicultural child, I can tap the `Continue button` on one of the books in my reading list, so that I can continue reading from where I left off.
- Settings
    - As a multicultural child, I can see the `Settings button` on the Main Page, so that I know I can change the app’s settings.
    - As a multicultural child, I can tap the `Settings button`, so that I can open the Settings Page and adjust preferences (e.g., language, voice).
- Start New Reading button
    - As a multicultural child, I can see the `Start New Reading button` on the Main Page, so that I know I can begin reading a new book.
    - As a multicultural child, I can tap the `Start New Reading button`, so that I can scan and read new books.

**3-1 Choose Voice**
- As a multicultural child, I can see the male voice option, so that I know I can listen to books with a male narrator.
- As a multicultural child, I can tap the male voice option, so that I can set the narration voice to male.
- As a multicultural child, I can see the female voice option, so that I know I can listen to books with a female narrator.
- As a multicultural child, I can tap the female voice option, so that I can set the narration voice to female.

**3-2 Camera** 
- As a multicultural child, I can open the camera view, so that I can see the book page I want to scan.
- As a multicultural child, I can see a guide that says "Fit the page to the screen," so that I can position the page correctly.

**3-3 Adjust Position & Angle**
- As a multicultural child, I can see a guide that says “Adjust Camera Position" so that I can position the page correctly.

**3-4 Adjust Lighting**
- As a multicultural child, I can see a guide that says “Too Dark" so that I can adjust the lighting around the book.
- As a multicultural child, I can see a guide that says “Too Bright" so that I can adjust the lighting around the book.

**3-5 Capture**
- As a multicultural child, I can capture the page automatically without pressing a button, so that I can scan easily.
- As a multicultural child, I can see a `Go Reading button`, so that I know the page was captured successfully.
- As a multicultural child, I can tap a `Go Reading button`, so that I can proceed to the Loading Page.

**4-1 Loading**
- As a multicultural child, I can see a loading animation after capture, so that I know the app is processing my page.

**4-2 Reading Page**
- As a multicultural child, I can see the page which I scanned, so that I can see the original Korean text.
- As a multicultural child, I can see the page which I scanned, so that I can see the illustration of the book.
- As a multicultural child, I can see the translated text box next to the Korean text box, so that I can understand the story in my language.
- As a multicultural child, I can tap the translated text box, so that I can listen to the books.
- As a multicultural child, I can tap the translated text box twice, so that I can stop listen to the books.

**4-2 Reading Page + UI (First scan)**
- As a multicultural child, I can tap the page which I scanned, so that I can see additional menus.
- As a multicultural child, I can see the `hamburger menu button`, so that I know I can open Menu Page.
- As a multicultural child, I can tap the `hamburger menu button`, so that I can open the previous pages side tab.
- As a multicultural child, I can see the `Finish Reading button`, so that I know I can end the session.
- As a multicultural child, I can tap the `Finish Reading button`, so that I can complete my current reading.
- As a multicultural child, I can see the `Start New Capture button`, so that I know I can add another page.
- As a multicultural child, I can tap the `Start New Capture button`, so that I can scan a new page.

**4-2 Reading Page + UI (Second scan)**
- As a multicultural child, I can see the `left arrow button`, so that I know I can read the previous page.
- As a multicultural child, I can tap the `left arrow button`, so that I can read the previous page.

**4-3 Menu Page**
- As a multicultural child, I can see the side tab of previous pages, so that I can choose the page I want to read.
- As a multicultural child, I can tap the page of side tab of previous pages, so that I can choose the page I want to read.
- As a multicultural child, I can see the `close button` of the side tab, so that I know I can go back to the reading.
- As a multicultural child, I can tap the `close button` of the side tab, so that I can go back to the reading.

**4-4 Reading Page + UI (Back to the First Scan)**
- As a multicultural child, I can see the `left arrow button`, so that I know I can read the previous page.
- As a multicultural child, I can tap the `left arrow button`, so that I can read the previous page.
- As a multicultural child, I can see the `right arrow button`, so that I know I can read the next page.
- As a multicultural child, I can tap the `right arrow button`, so that I can read the next page.

**5-1 Finish**
- As a multicultural child, I can see learning reports, so that I can check my reading progress.
- As a multicultural child, I can see badges I got, so that I feel rewarded for my reading.

**5-2 Finish - Main Button**
- As a multicultural child, I can see the `Go Back to Main button`, so that I know I can go back to the Main Page after reading.
- As a multicultural child, I can tap the `Go Back to Main button`, so that I can go back to the Main Page after reading.

# User Scenario
### Scenario 1: App launch shows logo
- **Given** that I open the app,
- **When** the app is launching,
- **Then** I should see the StoryBridge logo displayed on the screen,
- **And** the logo should remain visible until the main page is ready to load.

### Scenario 2: App launch without logo (negative case)
### Scenario (1): No internet connection
- **Given** that I open the app without internet connection,
- **When** the landing screen appears,
- **Then** I should see an error message saying “No internet connection,”
- **And** I should stay on the landing page or get a “Retry” option.

### Scenario (2): Backend server not responding
- **Given** that I open the app with internet access,
- **When** the app cannot reach the backend server,
- **Then** I should see an error message saying “Server not responding,”
- **And** I should be given the option to retry or continue in offline mode if available.

### Scenario (3): Logo resource fails to load
- **Given** that I open the app,
- **When** the logo image cannot be loaded,
- **Then** I should see fallback text “StoryBridge” instead of the logo,
- **And** the app should still proceed to the main page.