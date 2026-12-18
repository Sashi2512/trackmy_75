<div align="center">

# TrackMy75 — Smart Attendance Tracker

**Know exactly where you stand on attendance — and how many classes you can safely miss.**

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-12-FFCA28?logo=firebase&logoColor=black)

</div>

---

## Overview

Most colleges require a minimum of **75% attendance**, but keeping track of it across subjects, leaves, and condonation is tedious. **TrackMy75** is a web app that does the maths for you.

Set up your weekly timetable once, mark each lecture as *Present* or *Absent* day by day, and the dashboard shows your overall and per-subject attendance, how many lectures you can still skip, and how many you need to attend to get back above the line. Approved leaves (medical, event, college duty) can be applied in bulk so they count in your favour.

<!-- Add screenshots here, e.g. ![Dashboard](docs/dashboard.png) -->

## Features

- **Secure authentication** — sign in with Google or email and password (Firebase Auth).
- **Student profile** — store your name, roll number, college, and semester.
- **Timetable setup** — upload an image or PDF of your timetable, review the extracted lectures, and correct anything manually. You can also skip the upload and build it from scratch.
- **Editable weekly schedule** — Monday to Saturday, with lecture name, faculty, room, and start/end times, auto-sorted by time.
- **Daily attendance marking** — pick any date and mark each lecture as Present, Absent, or Granted. Changes can be reverted.
- **Live attendance analytics**
  - Overall attendance percentage with a progress ring
  - Per-subject breakdown of present, absent, and granted lectures
  - Colour-coded status against the 75% target
- **Smart guidance** — for each subject, see how many lectures you can still **safely skip**, or how many you **must attend** to recover.
- **Low-attendance alerts** — subjects below the target are surfaced on the dashboard, lowest first.
- **Granted leave** — apply Medical Leave, Event Leave, College Duty, or other leave across a date range, to all lectures or a chosen few. Granted lectures count as attended and can be undone.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | [Next.js 16](https://nextjs.org/) (App Router) |
| UI | [React 19](https://react.dev/), [Tailwind CSS 4](https://tailwindcss.com/), [Lucide Icons](https://lucide.dev/) |
| Language | [TypeScript](https://www.typescriptlang.org/) |
| Backend | [Firebase](https://firebase.google.com/): Authentication, Cloud Firestore, Cloud Storage, Analytics |
| Linting | ESLint 9 with `eslint-config-next` |

## How It Works

| Route | Purpose |
| --- | --- |
| `/` | Entry point. Redirects to login, profile setup, or the dashboard depending on your account state. |
| `/login` | Sign in or create an account (Google or email/password). |
| `/profile` | Create or edit your student profile. |
| `/upload` | Upload a timetable image/PDF, or skip and set it up manually. |
| `/confirm` | Review, edit, add, or remove lectures before saving the timetable. |
| `/dashboard` | Mark attendance, view statistics, and manage granted leave. |

## Attendance Logic

Granted lectures count as attended.

```text
attended   = present + granted
conducted  = present + absent + granted
percentage = attended / conducted × 100

safe skips = floor(attended × 100 / target − conducted)
must attend = ceil((target × conducted − 100 × attended) / (100 − target))   // only when below target
```

The target is currently fixed at **75%**.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 20.9 or later
- npm (bundled with Node.js)
- A [Firebase](https://console.firebase.google.com/) project (only needed if you want to run your own backend)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Sashi2512/trackmy_75.git
cd trackmy_75

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Using your own Firebase project

The Firebase configuration lives in [`src/firebase/config.ts`](src/firebase/config.ts). To point the app at your own backend:

1. Create a project in the [Firebase console](https://console.firebase.google.com/) and register a **Web app**.
2. Enable **Authentication** with the **Google** and **Email/Password** providers.
3. Create a **Cloud Firestore** database.
4. Enable **Cloud Storage** (used for timetable uploads).
5. Replace the values in `firebaseConfig` with the ones from your Firebase project settings.
6. Apply the security rules below.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create an optimized production build |
| `npm start` | Run the production build |
| `npm run lint` | Lint the codebase with ESLint |

## Data Model

All data is scoped to the signed-in user.

```text
users/{uid}                              Student profile
├── timetable/{lectureId}                Weekly lectures (day, times, subject, faculty, room)
├── attendance/{lectureId_YYYY-MM-DD}    One record per lecture per date (Present | Absent | Granted)
├── grantedAttendance/{grantId}          Leave requests (reason, dates, lectures, note)
└── uploads/{uploadId}                   Metadata for uploaded timetable files

Storage: users/{uid}/uploads/...         Uploaded timetable images and PDFs
```

### Recommended security rules

Restrict every user to their own data.

**Firestore**

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;

      match /{document=**} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```

**Storage**

```text
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{userId}/{allPaths=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## Project Structure

```text
trackmy_75/
├── src/
│   ├── app/
│   │   ├── login/              # Authentication page
│   │   ├── profile/            # Student profile form
│   │   ├── upload/             # Timetable upload
│   │   ├── confirm/            # Timetable review and editing
│   │   ├── dashboard/          # Attendance tracking and analytics
│   │   ├── layout.tsx          # Root layout
│   │   └── page.tsx            # Auth-aware redirect
│   ├── context/
│   │   └── AuthContext.tsx     # Auth state and user profile provider
│   ├── firebase/
│   │   └── config.ts           # Firebase initialisation
│   └── services/
│       └── timetableExtractor.ts   # Timetable extraction service
├── public/                     # Static assets
├── old_vanilla_version/        # Original HTML/CSS/JS prototype
├── next.config.ts
├── tsconfig.json
└── package.json
```

## Roadmap

- [ ] Real OCR / AI timetable extraction. The current service in `src/services/timetableExtractor.ts` returns sample data behind a stable interface, so it can be swapped for a provider such as Tesseract, Google Cloud Vision, or Gemini without touching the UI.
- [ ] Configurable attendance target (currently 75%)
- [ ] Move Firebase configuration to environment variables
- [ ] Holiday and cancelled-class handling
- [ ] Per-subject targets
- [ ] Dark mode in the Next.js app (available in the legacy version)
- [ ] Automated tests and CI

## Legacy Version

The [`old_vanilla_version`](old_vanilla_version/) folder contains the original prototype built with plain HTML, CSS, and JavaScript. It stores data in the browser's `localStorage` and includes a dark mode toggle. It is kept for reference and is not part of the Next.js app.

## Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a pull request

Please run `npm run lint` before submitting.

## Author

**Sashi** — [@Sashi2512](https://github.com/Sashi2512)

---

<div align="center">

If this project helps you, consider giving it a ⭐

</div>
