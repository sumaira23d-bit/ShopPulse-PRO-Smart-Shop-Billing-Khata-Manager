<div align="center">

# StudyMate AI — Agentic Study

**An agentic AI learning assistant built for the Education domain to organize syllabi, summarize complex topics, generate adaptive quizzes, and prioritize exam revision.**

![Domain](https://img.shields.io/badge/Domain-Education-4f46e5?style=for-the-badge)
![Version](https://img.shields.io/badge/Prototype-v2.0-10b981?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-5%20Members-0f172a?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-HTML5%20%7C%20Tailwind%20%7C%20Chart.js-6366f1?style=for-the-badge)

</div>

---

## Project Submission Links

| Deliverable | Link |
| :--- | :--- |
| **1. Code Deployment (GitHub)** | [github.com/sumaira23d-bit/studymate-ai](https://github.com/sumaira23d-bit/studymate-ai) |
| **2. PRD Document** | [Open Google Doc PRD](https://docs.google.com/document/d/1mhf1k6oG0IngS3_JDAiSzRfBHi5J8XevR7jVZrH8zTM/edit) |
| **3. Live Application (GitHub Pages)** | `https://sumaira23d-bit.github.io/studymate-ai/` *(activates once Pages is enabled on `main`)* |
| **4. Presentation Slides** | [Open Google Slides Deck](https://docs.google.com/presentation/d/1mFFIhuZ21imMzrXQ6LRLuNon6VEfCxa3R6dKy0jVa64/edit) |
| **5. Video Recording** | Add your Google Drive / YouTube Unlisted link here |

---

## Problem & Vision

Students frequently juggle multiple courses, unstructured syllabi, and approaching exams using static timetables and passive re-reading. **StudyMate AI — Agentic Study** replaces static planning with a **multi-step agentic workflow** that continuously adapts study priorities around each student's real quiz performance and weak areas.

---

## Key Features (v2.0)

| Module | Capability |
| :--- | :--- |
| **Weekly Syllabus Organizer** | Add, search, filter by week (1–4), track completion, monitor exam countdowns, and export a full `.txt` revision plan. |
| **Agentic Topic Summarizer** | Visible 4-step reasoning trace supporting 3 modes: *Exam Bullet Summary*, *Simple ELI5 Explanation*, and *Active Recall Flashcards*. |
| **Adaptive Practice Quiz** | Multiple-choice quizzes with progress tracking, instant explanations, grading, and automatic weak-area flagging (<70% mastery). |
| **Revision Priority Queue & Analytics** | Auto-ranks topics by urgency and mastery gaps with interactive Chart.js bar charts plus a built-in **Pomodoro Focus Timer** (25m/5m). |
| **Responsive UI & Theme Toggle** | Clean mobile-first layout with saved Dark/Light mode and persistent local browser storage (`localStorage`). |

---

## Multi-Step Agentic Workflow

```mermaid
flowchart LR
    A["1. Parse Input<br/>(Syllabus & Notes)"] --> B["2. Retrieve Concepts<br/>(Key Exam Terms)"]
    B --> C["3. Synthesize Output<br/>(Summary / Cards / Quiz)"]
    C --> D["4. Adapt Plan<br/>(Update Mastery & Rank)"]
    D -. Feedback Loop .-> A
```

**Revision Priority Scoring Formula:**
```text
Priority = (100 - Mastery%) × 0.65 + Exam Urgency Bonus + Difficulty Bonus
```

---

## Team Structure (5 Members)

| Member | Primary Responsibility |
| :--- | :--- |
| **Member 1 (Team Leader)** | Product Vision, PRD Ownership, Coordination & Final Submission |
| **Member 2** | Agentic AI Workflow Design & Summarization Pipeline |
| **Member 3** | Frontend Architecture, UI/UX, Dark Mode & Responsive Design |
| **Member 4** | Adaptive Quiz Engine, Analytics Charts & Priority Scoring Logic |
| **Member 5** | QA Testing, GitHub Deployment, Slides & Demo Recording |

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Tailwind CSS (v3.4.17), Vanilla JavaScript (ES6+)
- **Data Visualization:** Chart.js (v4.4.1)
- **Icons & Typography:** Lucide Icons, Google Fonts (`Inter`)
- **State Persistence:** Browser `localStorage` (privacy-first, zero backend required)

---

## How to Run Locally or Deploy on GitHub Pages

1. Clone or download this repository and open `index.html` in any modern web browser.
2. To host live on GitHub Pages:
   - Open **Settings → Pages** in this repository.
   - Under **Build and deployment**, select **Deploy from a branch** → **`main`** → **`/ (root)`**.
   - Click **Save** and wait 1–2 minutes for the live URL to appear.

---

## Roadmap (Phase 2)

- PDF syllabus & lecture-slide upload with Retrieval-Augmented Generation (RAG)
- Live LLM API integration for unlimited dynamic quizzes & conversational tutoring
- User accounts, cloud sync, and collaborative study groups
