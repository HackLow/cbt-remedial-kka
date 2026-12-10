# Remedial CBT System — Grade 10 Coding and Artificial Intelligence (KKA)

A single-file (`index.html`), standalone web-based **Computer-Based Test (CBT)** application built for conducting remedial evaluations in **Coding and Artificial Intelligence (KKA) — Grade 10**. Designed to be lightweight for free hosting on **GitHub Pages**, it features multi-layered anti-cheat security for both mobile devices (Android/iOS) and desktop computers.

🌐 **Live Exam Link:** [https://hacklow.github.io/cbt-remedial-kka/](https://hacklow.github.io/cbt-remedial-kka/)

---

## Key Features

### 1. Exam Security & Anti-Cheat Protection
* **Fullscreen Lock & Minimize Detection:** Enforces fullscreen mode upon starting the exam and detects attempts to exit fullscreen, switch tabs, or minimize the browser (automatically locks and submits the exam after 3 violations).
* **Mobile Blackout Privacy Shield:** Immediately blacks out the screen when detecting 3-finger or multi-touch gestures (Android screenshot gestures), edge swipes (notification/control center), hardware button presses (`Volume`/`Power`), or split-screen/floating window modes.
* **Anti-Copy & Anti-Paste:** Disables text selection/copying on exam questions and blocks paste actions from both system clipboards and mobile virtual keyboard clipboard bars.
* **Dynamic Forensic Watermark:** Displays a moving student identity watermark (Full Name, Class, and Timestamp) across the entire screen as a visual deterrent against external camera photography.

### 2. Student Exam Workflow
* Student identity validation enforcing standardized class formatting (`X-TJKT ...`).
* Built-in 30-minute countdown timer with automatic submission upon expiration.
* Case-study essay questions applying computational thinking to HTML, CSS, and JavaScript fundamentals, answered using structured **Pseudocode**.

### 3. Teacher Dashboard & Proctoring
* **Protected Authentication:** Secured with SHA-256 hash verification and temporary anti-brute-force lockout after 3 failed PIN attempts.
* **Live Monitoring:** Tracks students currently taking the exam along with violation counts, as well as a real-time list of completed submissions.
* **Automated Scoring & Manual Review:** Computes initial scores automatically based on pseudocode logic keywords, paired with a **Check Answer** modal to inspect raw student responses and adjust grades manually.
* **Auto-Deduplication & Data Management:** Automatically removes the first attempt if a student accidentally submits twice, plus single and bulk deletion tools for testing cleanup.
* **CSV Export & Spreadsheet Integration:** Supports exporting grade reports to `.csv` (Excel) and direct cloud syncing with **Google Sheets** via Google Apps Script.

---

## Repository Structure

```text
cbt-remedial-kka/
├── index.html          # Main CBT application (Frontend + Security Engine + Teacher Dashboard)
└── README.md           # Project documentation
```
---
Setup & Configuration
A. Enabling Google Sheets Sync (Optional)
To automatically collect student submissions from mobile devices onto the proctor's computer:

Open the CBT application and log in to the Teacher Dashboard.

Click the Google Sheets Guide (GitHub Pages) button in the dashboard header.

Copy the provided Google Apps Script code into Extensions > Apps Script in your Google Sheet, then deploy it as a Web App (Who has access: Anyone).

Paste the resulting Web App URL into the GOOGLE_SCRIPT_URL constant inside index.html.
---
B. Changing the Teacher Dashboard PIN
Open index.html and locate the TEACHER_PIN_SHA256 configuration section.

Update the PIN character sequence as needed, then commit your changes to the main branch.
---
License
Developed for school learning evaluations and remedial assessments.
