<div align="center">

# 🧭 SyncTrip — AI-Powered Collaborative Group Trip Planner

**One trip becomes one shared workspace for the entire group — shared itineraries, expense splitting, interactive route mapping, and Google Gemini AI planning.**

[![Next.js](https://img.shields.io/badge/Next.js-16.3-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Firebase](https://img.shields.io/badge/Firebase-12-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Google Gemini](https://img.shields.io/badge/Gemini_AI-%40google%2Fgenai-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

[Features](#-key-features) • [App Routes](#-app-routes) • [Tech Stack](#-tech-stack) • [Project Structure](#-project-structure) • [Local Setup](#-local-development)

</div>

---

## ✨ Overview

**SyncTrip** replaces scattered group chats and spreadsheets with a unified travel workspace. Groups can collaborate on day-by-day itineraries, invite members via shareable invite links, track shared expenses, visualize trip routes on a map, and generate tailored multi-day plans through the **Google Gemini API** (`@google/genai`).

---

## 🚀 Key Features

- **Day-by-Day Collaborative Itineraries:** Organize trip activities across days with categories (*sightseeing*, *food*, *transport*, *lodging*, *leisure*, *shopping*, *entertainment*), estimated costs, locations, and notes (`lib/itinerary.ts`, `types/itinerary.ts`).
- **AI Itinerary Generation API:** Server route `POST /api/ai/generate-itinerary` validates requests with `zod`, computes trip length (1–7 days), and generates structured activity schedules using `GEMINI_API_KEY` via `@google/genai`.
- **Shared Expense Tracking:** Track group spending and per-trip expense records (`lib/expenses.ts`, `types/expense.ts`).
- **Group Invitations & Auth:** Email/password signup, login, password reset, protected routes, and shareable invitation flows (`/invite/[inviteId]`) backed by Firebase Auth, Firestore (`firestore.rules`), and Storage (`storage.rules`).
- **Trip Map Visualizer:** Interactive route/activity visualization component (`components/TripMapVisualizer.tsx`) configured with `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`.
- **Consistent Design System:** Documented warm travel palette (`#D97706` brand orange, `#FAFAF8` neutral canvas, `#172033` deep navy ink, `#6D5BD0` AI accent) in [DESIGN.md](DESIGN.md) and [STITCH_DESIGN_SPEC.md](STITCH_DESIGN_SPEC.md).

---

## 🗺️ App Routes

| Route | Purpose |
| :--- | :--- |
| `/` | Landing page |
| `/signup`, `/login`, `/reset-password` | Authentication flows |
| `/dashboard` | Group trips dashboard |
| `/trip/new` | Create a new trip workspace |
| `/trip/[tripId]` | Shared itinerary, map, expenses & AI planner workspace |
| `/invite/[inviteId]` | Accept a shared trip invitation |
| `POST /api/ai/generate-itinerary` | Zod-validated Gemini AI itinerary generator |

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Next.js 16.3 (`App Router`), React 19.2, TypeScript 5 |
| **UI & Styling** | Tailwind CSS v4, shadcn/ui (`@base-ui/react`), `class-variance-authority`, `lucide-react`, `react-day-picker`, `tw-animate-css` |
| **Validation & Dates** | Zod 4, `date-fns` 4 |
| **AI** | Google Gemini API (`@google/genai`) |
| **Backend & Rules** | Firebase 12 (Auth, Firestore, Storage), Firebase App Hosting (`apphosting.yaml`) |

---

## 📁 Project Structure

```plaintext
SyncTrip/
├── app/
│   ├── api/ai/generate-itinerary/  # Gemini AI itinerary API route
│   ├── dashboard/                  # Trips overview
│   ├── invite/[inviteId]/          # Group invite acceptance
│   ├── login/, signup/, reset-password/
│   ├── trip/new/, trip/[tripId]/   # Trip creation & workspace
│   └── layout.tsx, page.tsx, globals.css
├── components/
│   ├── ui/                         # Reusable shadcn/ui primitives
│   ├── AuthProvider.tsx, ProtectedRoute.tsx
│   ├── EmptyState.tsx, ErrorState.tsx
│   └── TripCard.tsx, TripMapVisualizer.tsx
├── hooks/useAuth.ts
├── lib/                            # auth, expenses, firebase, invitations, itinerary, trips, utils
├── schemas/auth.ts                 # Zod schemas
├── types/                          # expense, itinerary, trip, user types
├── apphosting.yaml                 # Firebase App Hosting config
├── firestore.rules, storage.rules  # Firebase security rules
├── DESIGN.md                       # Design tokens & rules
└── STITCH_DESIGN_SPEC.md           # Screen-by-screen UI spec
```

---

## 💻 Local Development

```bash
git clone https://github.com/aayushtyagi00/SyncTrip.git
cd SyncTrip
npm ci
```

Copy `.env.example` to `.env.local` and fill in your credentials:

```env
# Firebase Configuration
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key_here
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id

# Google Maps API
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# Google Gemini API
GEMINI_API_KEY=your_gemini_api_key
```

Run the app and checks:

```bash
npm run dev     # Start dev server at http://localhost:3000
npm run lint    # Run ESLint
npm run build   # Build production bundle
```

---

## 📚 Design Documentation

- [DESIGN.md](DESIGN.md) — Color tokens, typography, button/form/budget/map UI guidelines
- [STITCH_DESIGN_SPEC.md](STITCH_DESIGN_SPEC.md) — Complete screen-by-screen UI/UX specification

---

<div align="center">
  <sub>Built by <a href="https://github.com/aayushtyagi00">Aayush Tyagi</a></sub>
</div>
