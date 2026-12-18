<div align="center">
  <img src="/assets/banner-mumtaz.png" alt="Mumtaz Banner" width="100%" />

  <h1>Mumtaz Attendance &amp; Learning Progress System</h1>

  <p>
    <a href="https://www.mumtazbimbel.web.id/">
      <img src="https://img.shields.io/badge/Landing%20Page-1D4ED8?style=for-the-badge&logo=vercel&logoColor=white" alt="Landing Page" />
    </a>
    <a href="https://app.mumtazbimbel.web.id/">
      <img src="https://img.shields.io/badge/Open%20Web%20App-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open Web App" />
    </a>
    <a href="https://github.com/KEBAB-SHIIII/mumtaz-bimbel-dashboard/issues">
      <img src="https://img.shields.io/badge/Report%20Bug-1E3A8A?style=for-the-badge&logo=github&logoColor=white" alt="Report Bug" />
    </a>
    <a href="https://github.com/KEBAB-SHIIII/mumtaz-bimbel-dashboard/issues">
      <img src="https://img.shields.io/badge/Request%20Feature-0284C7?style=for-the-badge&logo=github&logoColor=white" alt="Request Feature" />
    </a>
  </p>
</div>

## About The Project

**The problem:** At **Bimbel Mumtaz Sampit**, tutors reported lessons through Google Forms, and the admin checked the spreadsheet by hand every month. That took 2–3 days, mistakes and duplicate entries were easy to miss, and parents had no clear summary of what their children were learning.

**Our solution:** An integrated web platform where tutors record each lesson in a short form, AI screens every entry automatically and alerts the admin on Telegram when something looks wrong, approved sessions feed tuition bills and tutor pay, and parents can track AI-generated learning summaries anytime.

| Who | What They Can Do |
| :--- | :--- |
| **Admin** | Review flagged sessions, receive instant Telegram anomaly alerts, manage master data, monitor analytics and tutor pay, print PDF invoices/payrolls, and export reports to Google Sheets |
| **Tutor** | Record lessons quickly with auto-calculated duration and learning notes, fix entries that need revision, and view estimated monthly pay |
| **Parent &amp; Visitors** | Log in to the Parent Portal with a Parent ID to view approved sessions plus AI-generated per-session and monthly learning summaries, or ask the Landing Page AI Assistant about programs, schedules, and registration |

## Contributors

| Student ID | Name | Learning Path | Focus Area |
| :--- | :--- | :--- | :--- |
| DS005B6X1386 | Noreencia Beatrice | Data Science Specialist | Data analysis and Project manager |
| DS009B6Y0668 | Ghiyyas Abiyasha Winardi | Data Science Specialist | Data preparation and processing |
| AE009B6Y1064 | Muhamad Fazrin Nugraha | Next-Gen AI Engineer | Model development and AI service integration |
| AE620B6X1333 | Nasywa Salsabiila Romadhona | Next-Gen AI Engineer | Model development and AI strategy planning |
| FS009B6Y0568 | Farhan Harits Prakoso | AI Full-Stack Developer | Backend, database, and AI integration |
| FS126B6Y1508 | Rama Dwi Nugraha | AI Full-Stack Developer | Frontend UI/UX, and Chatbot Integration |

---

## AI-Assisted Attendance Screening

Each submitted or corrected session is checked automatically (`LightGBM` + deterministic business guardrail) against the center's rules and the same tutor's or student's sessions within 30 days. Flagged entries (`Revision` or `Reject`) also trigger a real-time, Zero-PII push notification to the Admin's private Telegram channel. Admins can override any status, and sessions are still saved safely if the AI service is unavailable.

**Flow:** Tutor submits → AI checks → Valid / Revision / Reject (+ Telegram alert if flagged) → Admin reviews flagged sessions → Tutor fixes and resubmits

| Result | Condition | What Happens |
| :--- | :--- | :--- |
| **Valid** | No rule is broken. Exactly 30 or 180 minutes, and starting exactly at 07:00 or 21:00, are still valid | Approved automatically and counted toward billing and tutor pay |
| **Revision** | Lesson is over 180 or under 30 minutes. Starts after 21:00 or before 07:00 (WIB). Same tutor, student, subjects, date, and duration as an earlier session but a different start time. Overlapping time on the same day for the same tutor with another student, the same student with another tutor, or the same pair | On hold. Tutor can edit it, and the admin decides whether to approve |
| **Reject** | Exact copy of an earlier session (same tutor, student, subjects, date, start time, and duration) | On hold. Tutor cannot edit it, and the admin can delete it |

Priority when rules overlap: Reject, then Revision, then Valid. When two sessions clash, only the one submitted later is flagged.

---

## System Architecture &amp; Deliverables

```text
  ┌─────────────────────────────┐      ┌─────────────────────────────────┐
  │  Landing Page & AI Chatbot  │      │ Main App: Tutor / Admin / Parent│
  │   (www.mumtazbimbel.web.id) │      │    (app.mumtazbimbel.web.id)    │
  └──────────────┬──────────────┘      └────────────────┬────────────────┘
                 │                                      │
                 │                                      ▼
                 │                        ┌───────────────────────────┐
                 │                        │   Node.js + Express API   │
                 │                        │     + Neon PostgreSQL     │
                 │                        └─────────────┬─────────────┘
                 │ POST /v1/assistant/ask               │ /v1/anomaly/analyze
                 │                                      │ /v1/learning-summary/*
                 ▼                                      ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │              FastAPI AI Service (Azure Container Apps)               │
  │   LightGBM + Guardrail  •  Google Gemini  •  FAISS RAG  •  SVM NLP   │
  └──────────────────┬────────────────────────────────┬──────────────────┘
                     │ Flagged Session Alert          │ /v1/sentiment/*
                     ▼                                ▼
      ┌─────────────────────────────┐  ┌─────────────────────────────┐
      │   Admin Telegram Channel    │  │   Data Science Dashboard    │
      │   (Zero-PII Push Alerts)    │  │   (Analytics & Sentiment)   │
      └─────────────────────────────┘  └─────────────────────────────┘
```

| Component | Repository | Live URL |
| :--- | :--- | :--- |
| **Main Web App &amp; Parent Portal** *(Full-Stack)* | [`mumtaz-bimbel-dashboard`](https://github.com/KEBAB-SHIIII/mumtaz-bimbel-dashboard) | [app.mumtazbimbel.web.id](https://app.mumtazbimbel.web.id/) |
| **AI Microservice — ML, RAG, Intent &amp; Sentiment** *(Gen AI)* | [`AI-MODEL-MUMTAZ`](https://github.com/KEBAB-SHIIII/AI-MODEL-MUMTAZ) | [Swagger UI (`/docs`)](https://service-mumtaz-ai.proudgrass-089840c0.indonesiacentral.azurecontainerapps.io/docs) |
| **Public Landing Page &amp; AI Chatbot** *(Frontend)* | [`mumtaz-bimbel-landing-page`](https://github.com/KEBAB-SHIIII/mumtaz-bimbel-landing-page) | [www.mumtazbimbel.web.id](https://www.mumtazbimbel.web.id/) |
| **Analytics &amp; Sentiment Dashboard** *(Data Science)* | [`mumtaz-data-science`](https://github.com/KEBAB-SHIIII/data-science ) | https://mumtazbimbel.streamlit.app/ |

---

## Built With

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | ![React](https://img.shields.io/badge/React_19-0F172A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-0F172A?style=flat-square&logo=vite&logoColor=646CFF) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-0F172A?style=flat-square&logo=tailwind-css&logoColor=38B2AC) ![TypeScript](https://img.shields.io/badge/TypeScript-0F172A?style=flat-square&logo=typescript&logoColor=3178C6) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js_22+-0F172A?style=flat-square&logo=nodedotjs&logoColor=339933) ![Express](https://img.shields.io/badge/Express_5-0F172A?style=flat-square&logo=express&logoColor=FFFFFF) ![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-0F172A?style=flat-square&logo=drizzle&logoColor=C5F74F) |
| **AI Service** | ![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=flat-square&logo=fastapi&logoColor=009688) ![Python](https://img.shields.io/badge/Python_3.12-0F172A?style=flat-square&logo=python&logoColor=3776AB) ![LightGBM](https://img.shields.io/badge/LightGBM-0F172A?style=flat-square&logo=python&logoColor=FFD43B) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-0F172A?style=flat-square&logo=scikitlearn&logoColor=F7931E) ![Google Gemini](https://img.shields.io/badge/Google_Gemini-0F172A?style=flat-square&logo=googlegemini&logoColor=8E75B2) ![FAISS](https://img.shields.io/badge/FAISS_Vector_DB-0F172A?style=flat-square&logo=meta&logoColor=0467DF) |
| **Database** | ![Neon PostgreSQL](https://img.shields.io/badge/Neon_PostgreSQL-0F172A?style=flat-square&logo=postgresql&logoColor=00E599) |
| **Integrations** | ![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot_API-0F172A?style=flat-square&logo=telegram&logoColor=26A5E4) ![Google Sheets API](https://img.shields.io/badge/Google_Sheets_API-0F172A?style=flat-square&logo=googlesheets&logoColor=34A853) ![Docker](https://img.shields.io/badge/Docker-0F172A?style=flat-square&logo=docker&logoColor=2496ED) |

---

## Project Scope

| What It Does | What It Does Not Do |
| :--- | :--- |
| Keeps all attendance, student and tutor data, billing, and pay calculations in one secure database | Use Google Sheets as the main database. It is only used to export monthly reports |
| Gives Admins, Tutors, and Parents dedicated pages showing only what each role is allowed to see | Send personal identifiers (student/tutor names, phone numbers, addresses, or login details) to AI services — all AI endpoints enforce a strict Zero-PII policy |
| Screens every session automatically, generates parent-friendly AI learning summaries, calculates bills and tutor pay by grade level, and creates PDF invoices | Count flagged sessions toward billing or pay before the admin approves them, or process online payments directly |

---

## Acknowledgements

Developed as part of the **Asah** capstone program in collaboration with **Bimbel Mumtaz Sampit** (Team **A26-CS035**).
