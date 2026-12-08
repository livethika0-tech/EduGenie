# 🎓 EduGenie — Google Gemini Powered Learning Assistant

> A modern, AI-powered learning platform engineered for students to master concepts, create structured revision notes, practice interactive quizzes, and receive intelligent answer evaluations.

---

## 🌟 Overview

**EduGenie** is a student-centric SaaS web application built with **React**, **React Router v6**, **Vite**, and **Axios**. Designed with an EdTech design system featuring a deep navy sidebar (`#0B0F3B`), page surface (`#F5F6FB`), and vibrant indigo/violet branding (`#4F46E5` / `#5B4CF0`).

The frontend is prepared for seamless Node.js/Express backend integration and includes an offline mock data layer so every screen, chart, and AI tool is interactive out of the box.

---

## 🚀 Key Features

### 1. 🤖 AI Tutor (`/ai-tutor`)
- Conversational learning partner powered by Google Gemini reasoning.
- Step-by-step breakdowns, code block formatting with 1-click copy, and rich markdown support.
- Quick suggestion chips (*"Give an example"*, *"Explain in simple words"*, *"Make it more detailed"*, *"Explain the importance"*).
- Actions for copying, elaborating, feedback (thumbs up/down), and auto-scrolling chat history.

### 2. 💡 Explain a Topic (`/explain`)
- Input subject, topic, and difficulty level (*Beginner*, *Intermediate*, *Advanced*).
- 5-part structured breakdown:
  1. **Simple Explanation** (intuitive analogies)
  2. **Key Concepts** (structural cards)
  3. **Concrete Example** (practical code/scenarios)
  4. **Important Points & Pitfalls** (checklist)
  5. **Quick Summary**
- 1-click copy, regenerate, save, and clear.

### 3. 📝 Smart Revision Notes (`/notes`)
- Generates structured, examination-ready study notes across 6 sections:
  - Overview
  - Key Concepts
  - Important Definitions
  - Concrete Examples
  - Real-World Importance
  - Quick Revision Checklist
- Inline note editing, Markdown (`.md`) download, and shareable link.

### 4. 🧠 Interactive AI Quiz Suite (`/quiz`, `/quiz/:quizId`, `/quiz/:quizId/result`)
- Configure subject, topic, difficulty (*Easy*, *Medium*, *Hard*), and exact question counts (*5, 10, 15*).
- Dynamic question tracking (`Question 2 of 10`) strictly matching the requested count.
- Countdown exam timer and option selection cards.
- Polished result screen with celebratory confetti, score percentage, performance verdict, and question-by-question solution rationales.
- Automatically logs attempts to Learning History.

### 5. ✍️ Answer Evaluation (`/evaluate`)
- Submit subjective or long-form answers against any question prompt.
- Instant AI evaluation with numerical score (`0-100`), correctness verdict badge, strengths identified, missing points/gaps, ideal explanation, and actionable improvement steps.

### 6. 📅 Personalized Study Plan (`/study-plan`)
- Converts syllabi into actionable day-by-day milestone roadmaps (*3, 7, 14, 30 days*).
- Interactive task completion checkboxes that dynamically update the overall progress bar.

### 7. 📊 Learning Analytics & History (`/progress`, `/history`)
- **Progress Dashboard**: Interactive SVG weekly line chart with daily tooltips, topic distribution bars, and semester milestone trackers.
- **Learning History**: Filterable history table (All, Quiz, Notes, AI Tutor, Evaluation, Study Plan) with search and modal inspection.

### 8. 👤 Student Profile & Settings (`/profile`, `/settings`)
- Profile details, avatar, stats, edit profile modal, and password update modal.
- System preferences for daily reminders, streak alerts, UI preferences, and privacy retention.

---

## 🎨 Design System

| Element | Specification |
|---|---|
| **Primary Accent** | Indigo `#4F46E5`, Violet `#5B4CF0` |
| **Sidebar** | Deep Navy `#0B0F3B`, Hover `#161D5A` |
| **Page Background** | Light `#F5F6FB` |
| **Cards** | Pure White `#FFFFFF`, Radius `16-20px`, Subtle shadows |
| **Typography** | Inter & Poppins (400, 500, 600, 700) |
| **Status Accents** | Success `#22C55E`, Warning `#F59E0B`, Danger `#EF4444`, Info `#0EA5E9` |

---

## 🛠️ Technology Stack

- **Frontend**: React 19, JavaScript (ESM), HTML5, CSS3
- **Routing**: React Router DOM v7
- **HTTP Client**: Axios with centralized request/response interceptors
- **Icons**: Lucide React
- **Celebration Effects**: Canvas Confetti
- **Build Tool**: Vite 8

---

## 📁 Project Structure

```
tn-skills/
├── public/
│   └── favicon.svg           # Custom EduGenie SVG branding
├── src/
│   ├── assets/               # Visual assets and illustrations
│   ├── components/
│   │   ├── charts/           # WeeklyProgressChart, TopicDistributionChart
│   │   ├── common/           # Button, Input, Card, Modal, StatCard, EmptyState, LoadingSpinner
│   │   └── layout/           # MainLayout, Sidebar, Topbar, ProtectedRoute
│   ├── context/
│   │   ├── AuthContext.jsx   # Authentication state, login, register, profile updates
│   │   └── ToastContext.jsx  # Floating toast notifications
│   ├── pages/
│   │   ├── auth/             # LoginPage, RegisterPage, ForgotPasswordPage, ResetPasswordPage
│   │   ├── dashboard/        # DashboardPage (4 stats, 8 action tiles, charts, recent activity)
│   │   ├── evaluate/         # EvaluateAnswerPage
│   │   ├── explain/          # ExplainTopicPage
│   │   ├── history/          # LearningHistoryPage
│   │   ├── notes/            # GenerateNotesPage
│   │   ├── profile/          # ProfilePage
│   │   ├── progress/         # ProgressPage
│   │   ├── quiz/             # GenerateQuizPage, QuizActivePage, QuizResultPage
│   │   ├── settings/         # SettingsPage
│   │   ├── studyplan/        # StudyPlanPage
│   │   ├── tutor/            # AITutorPage
│   │   └── LandingPage.jsx   # Public Landing Page with Hero and Features
│   ├── services/
│   │   ├── api.js            # Centralized Axios client with mock fallbacks
│   │   └── mockData.js       # Realistic educational data generator
│   ├── App.jsx               # Application routes & provider wrappers
│   ├── index.css             # Design system variables & global styling
│   └── main.jsx              # React DOM entrypoint
├── package.json
└── vite.config.js
```

---

## ⚡ Getting Started

### 1. Prerequisites
- **Node.js** (v18 or higher recommended)
- **npm** or **yarn**

### 2. Installation
```bash
git clone https://github.com/KamaliSenthilkumar/EduGenie-Google-Gemini-Powered-Learning-Assistant.git
cd EduGenie-Google-Gemini-Powered-Learning-Assistant
npm install
```

### 3. Development Server
```bash
npm run dev
```
Open your browser at `http://localhost:5173`.

### 4. Production Build
```bash
npm run build
npm run preview
```

---

## 🔒 Security & Backend Integration

- **No secret API keys** (`GEMINI_API_KEY`, `MONGODB_URI`, etc.) are stored in the frontend repository or browser bundle.
- The centralized client in `src/services/api.js` points to `VITE_API_URL` (default: `http://localhost:5000/api`) with JWT Bearer authentication.

---

## 📄 License
This project is licensed under the MIT License.
