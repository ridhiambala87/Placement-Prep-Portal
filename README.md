<div align="center">

# Placement Prep Portal

**One platform for campus placement preparation: aptitude, coding, DSA and interviews.**

[![Live Demo](https://img.shields.io/badge/Live-Demo-10A5B2?style=for-the-badge&logo=vercel&logoColor=white)](https://placement-portal-bay-nine.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev)
[![Deployed on Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)

[Live Site](https://placement-portal-bay-nine.vercel.app) · [Features](#features) · [Run Locally](#getting-started) · [Folder Structure](#folder-structure) · [Team](#team)

</div>

---

## Table of Contents

1. [About the Project](#about-the-project)
2. [Screenshots](#screenshots)
3. [Features](#features)
4. [Tech Stack](#tech-stack)
5. [Getting Started](#getting-started)
6. [Why React? What Changed](#why-react-what-changed)
7. [Folder Structure](#folder-structure)
8. [How It Works](#how-it-works)
9. [Color Palette](#color-palette)
10. [Responsive Design](#responsive-design)
11. [Testing](#testing)
12. [Challenges and Fixes](#challenges-and-fixes)
13. [Limitations](#limitations)
14. [Future Scope](#future-scope)
15. [Team](#team)

---

## About the Project

Final-year students preparing for campus recruitment usually rely on many scattered resources: one site for aptitude, another for coding practice, random PDFs for interview questions.

**Placement Prep Portal** brings all of this into a single, simple website built around four preparation paths:

| Path | What you get |
|---|---|
| Aptitude & Reasoning | Topic lists and a working aptitude mock test |
| Coding & DSA | Study links and a coding mock test |
| Interview Preparation | HR and technical question practice |
| Mock Tests | Scored tests with instant answer feedback |

It also includes a searchable resource library, company-wise prep cards, live job listings and a personal dashboard that tracks your readiness.

---

## Screenshots

> Add your screenshots to a `screenshots/` folder and update the paths below.

| Home | Mock Test |
|---|---|
| ![Home page](screenshots/home.png) | ![Mock test](screenshots/mock-test.png) |

| Dashboard | Resources |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Resources](screenshots/resources.png) |

---

## Features

| Feature | Description |
|---|---|
| Fixed Navigation | Navy navbar, stays visible on scroll, present on every page |
| Light / Dark Mode | Toggle in navbar, saved with `localStorage`, persists across pages |
| Hero Section | Two-column layout with a preparation "dashboard" visual, typing effect and readiness score |
| Search Section | Homepage search bar + topic chips that jump to filtered resources (`/resources?q=...`) |
| Statistics | Quick numbers about the platform, counting up when scrolled into view |
| Preparation Categories | Aptitude, Coding, DSA and Interview topic lists |
| Feature Grid | Built with CSS Grid, 4 columns → 2 → 1 responsively |
| Company Preparation | 8 company cards; clicking one shows its exam, rounds, tips and a button to practise the matching mock test |
| Mock Tests | Three working tests with scoring and instant feedback: Aptitude (5 questions), Coding Basics (10 questions from an online question bank, with built-in backup questions) and Interview Basics (10 HR + technical questions) |
| Resources Page | 12 topic cards (CSS Grid) with a live search |
| Resource Detail | Study links for one topic (`/resource?topic=...`) in six categories |
| Jobs & Internships | Remote jobs open to candidates in India (Himalayas, via `/api/jobs`), with filters and "Load more" |
| Sign Up | Full registration form with validation + CAPTCHA, saved to `localStorage` |
| Sign In | Credential check, CAPTCHA, Show/Hide Password and Remember Me; goes straight to the Dashboard on success |
| Dashboard | Protected page: readiness ring, per-category progress bars, test history table, editable profile, GitHub card, Tip of the Day, quick actions |
| Logout | Clears the logged-in state, redirects home, and alerts the user |
| About Us | Mission, vision and a simple team section |
| Contact Us | Validated form, emailed through Web3Forms, with a backup copy in `localStorage` |
| Privacy & Terms | What is stored and where, and the site's simple terms |
| Loading Screen | Navy overlay with a spinner shown once when the site first loads |
| Active Nav Highlight | Current page is highlighted (orange underline) in the navbar |
| Responsive Design | Mobile (320–480px), Tablet (768–1024px), Desktop (1200px+) |

---

## Tech Stack

- **React 19** (plain JavaScript / JSX, no TypeScript), built with **Vite**
- **React Router** (`react-router-dom`) for page navigation, the only extra library
- **CSS3**: Flexbox, CSS Grid, media queries, CSS variables, transitions. Four global CSS files, no framework
- **Browser `localStorage`** for demo user data, test history and theme (no database)
- **One Vercel serverless function** (`api/jobs.js`) that fetches job listings for the Jobs page
- **Web3Forms** for emailing the contact form

JavaScript Promises (`new Promise`, `.then/.catch/.finally`, `Promise.all`, `Promise.allSettled`, `Promise.race`, `async/await`) are used inside real features. See [PROMISES.md](PROMISES.md) for where each one is and how to see it working.

---

## Getting Started

### Prerequisites

[Node.js](https://nodejs.org/) version 18 or newer.

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ridhiambala87/Placement-Prep-Portal.git
cd Placement-Prep-Portal

# 2. Install dependencies (first time only)
npm install

# 3. Start the dev server, then open the URL it prints
npm run dev
```

### Available scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Make the production version in `dist/` |
| `npm run preview` | Serve that production build locally |

### Running the Jobs page locally

The Jobs page gets its data from `/api/jobs` (`api/jobs.js`), a **Vercel serverless function**. `npm run dev` only starts Vite, which does not run that function, so you will see the message *"The jobs service isn't available here…"*. Everything else works normally.

To see real jobs, either:

- run the whole site with Vercel's dev server: `npx vercel dev`, or
- open the [deployed site](https://placement-portal-bay-nine.vercel.app).

### Deployment

The project is deployed on **Vercel**. `vercel.json` sends every URL except `/api/*` to `index.html`, so refreshing a page like `/jobs` still works in a single-page app.

---

## Why React? What Changed

The site was first built with plain HTML pages and vanilla JavaScript, then converted to React. It looks and behaves the same; what changed is how the code is organised:

- **Components**: the page is built from small reusable pieces (`Navbar`, `Footer`, `JobCard`, `Captcha`, `Reveal`…). Repeated cards are made from data arrays with `.map()` instead of copy-pasted HTML.
- **Router (single-page app)**: there is one `index.html`. React Router swaps the page content when a link is clicked, so the navbar, footer and loading screen are written once in `Layout`.
- **State and context**: the screen is drawn from state (`useState`) instead of changing the DOM by hand. Who is logged in lives in one shared `AuthContext`, so the navbar updates instantly after login, logout or a profile edit.
- **Hooks**: reusable logic is in custom hooks (`useTheme`, `useQuiz`, `useScrollReveal`, `useCountUp`, `useTypingEffect`, `useCaptcha`…).
- **Cleanup**: every timer, animation frame, observer and event listener is removed when its component goes away, and slow network replies are ignored if the user has moved on (a "stale request guard").
- **Safety**: text from APIs and `localStorage` is rendered as JSX, which React escapes automatically, so the project uses no `innerHTML` at all.

---

## Folder Structure

```text
Placement-Prep-Portal/
│
├── index.html               → The ONE html page; React fills in <div id="root">
├── package.json             → Scripts (dev/build/preview) and dependencies
├── vite.config.js           → Vite setup (React plugin)
├── vercel.json              → Send every URL except /api/* to index.html
│
├── api/
│   └── jobs.js              → Vercel serverless function: fetches jobs from Himalayas
│
├── src/
│   ├── main.jsx             → Entry point: global CSS, saved theme, <AuthProvider>, <App/>
│   ├── App.jsx              → All routes (React Router)
│   │
│   ├── pages/               → One component per page
│   │   ├── HomePage.jsx            ResourcesPage.jsx     ResourceDetailPage.jsx
│   │   ├── JobsPage.jsx            DashboardPage.jsx     LoginPage.jsx
│   │   ├── SignupPage.jsx          AboutPage.jsx         ContactPage.jsx
│   │   └── PrivacyPage.jsx         TermsPage.jsx         NotFound.jsx
│   │
│   ├── components/          → Shared pieces: Layout, Navbar, Footer, LoadingScreen,
│   │   │                      ProtectedRoute, Reveal, Captcha, PasswordInput,
│   │   │                      FieldError, ResourceCard, JobCard
│   │   ├── home/            → Hero, SearchSection, Stats, Categories, FeatureGrid,
│   │   │                      Companies, MockTests, CtaSection
│   │   └── dashboard/       → WelcomeHeader, StatCards, Readiness, HistoryTable,
│   │                          ProfileCard, GithubCard, TipOfTheDay, QuickActions
│   │
│   ├── context/
│   │   └── AuthContext.jsx  → Who is logged in: login(), logout(), updateUser()
│   │
│   ├── hooks/               → Custom hooks: useTheme, useQuiz, useCaptcha,
│   │                          useScrollReveal, useCountUp, useTypingEffect,
│   │                          useHeroScore, useButtonRipple, useDocumentTitle,
│   │                          usePrefersReducedMotion
│   │
│   ├── data/                → Plain data arrays: homeData, mockTests,
│   │                          resources, resourceDetails
│   │
│   ├── utils/               → Plain functions (no React): authStorage, userStorage,
│   │                          readiness, quizHelpers, promiseHelpers, tracking,
│   │                          github, tips, jobFormat
│   │
│   ├── api/
│   │   └── jobsApi.js       → fetchJobs(): calls our /api/jobs endpoint
│   │
│   └── styles/              → style.css, forms.css, responsive.css,
│                              resource-detail.css (imported globally)
│
├── PROMISES.md              → Where every Promise example is
└── README.md
```

Links between pages use **router paths** like `/resources` or `/resource?topic=dsa` (React Router's `<Link>`), not `.html` files.

---

## How It Works

### Authentication

Sign Up and Sign In are built with JavaScript and `localStorage` for demonstration, as required for a frontend-only college project.

- Every account is saved in one JSON array under the `users` key, so several students can sign up in the same browser.
- Sign Up refuses an email that already has an account. Sign In finds the account by email (ignoring upper/lower case) and compares the password.
- The signed-in session (without the password) is kept in `loggedInUser` and shared through `AuthContext`.
- Each student's data is saved under `<key>:<email>` (for example `mockTestHistory:asha@example.com`) using the `userKey()` helper in `src/utils/userStorage.js`.
- Data from the older single-user version (`registeredUser`) is moved across automatically.

### localStorage keys

| Key | What it stores |
|---|---|
| `users` | All accounts (array) |
| `loggedInUser` | Current session, no password |
| `mockTestHistory:<email>` | Each student's test results (latest 50) |
| `resourceClicks:<email>` | Topics explored |
| `githubCache:<email>` | GitHub card data, cached for 30 minutes |
| `theme`, `rememberMe` | Dark mode choice, saved email |

### Dark Mode

Dark mode uses CSS custom properties. `:root` defines the light values; `body.dark-mode` defines the *same* variable names with darker colors. The `useTheme` hook toggles the class on `<body>` and saves the choice with `localStorage.setItem("theme", "dark")`. The saved theme is applied before React's first render, so there is no flash of the wrong theme.

### CAPTCHA

`generateCaptcha()` builds a random 5-character string using `Math.random()`. The `useCaptcha` hook keeps the code in state and the `Captcha` component displays it. On submit, the typed value is compared (case-insensitive) with the code; a wrong answer shakes the box and generates a new code.

### Dashboard

`/dashboard` is a protected route. `ProtectedRoute` checks the user from `AuthContext` and redirects guests to Sign In with `<Navigate replace>` before anything is drawn.

- **Overall Readiness ring**: the average of four category percentages, drawn with a CSS `conic-gradient`.
- **Category progress bars**: calculated by `calculateReadiness()` in `src/utils/readiness.js`, which the homepage also uses, so both always match.
  - Aptitude and Interview = best score in that test.
  - Coding & DSA = 80% from the best Coding Basics score + 20% from resources explored (5 clicks gives the full 20%).
  - Mock Tests = how many of the 3 tests were passed with 60% or more.
- **Mock Test History table**: each test is saved as `{ date, time, test, score, total }`, capped at the 50 most recent.
- **Editable profile**: saving merges changes into the stored user with the spread operator and updates the session through `updateUser()`.
- **GitHub card and Tip of the Day**: loaded together with `Promise.allSettled`; the GitHub result is cached for 30 minutes.

---

## Color Palette

| Role | Color | Hex |
|---|---|---|
| Navbar, footer, headings | Navy | `#0B203C` |
| Primary buttons, links | Teal | `#10A5B2` |
| CTAs, highlights, active states | Orange | `#F5A524` |
| Page background | Light gray | `#F4F7FA` |
| Cards | White | `#FFFFFF` |
| Body text | Dark gray | `#1F2937` |

Applied roughly 60% white/light-gray, 25% navy, 10% teal, 5% orange, and kept consistent across every page and in dark mode.

---

## Responsive Design

| Device | Width | Layout |
|---|---|---|
| Mobile | 320px–480px | Single column, hamburger menu, stacked cards, full-width buttons |
| Tablet | 768px–1024px | Two-column layouts for categories, feature grid, resource cards and footer |
| Desktop | 1200px+ | Full multi-column layout: two-column hero, four-column feature and company grids |

Resize the browser window (or use DevTools' device toolbar) to see all three breakpoints.

---

## Testing

Tested by hand:

- [x] Wrong password and wrong CAPTCHA are rejected
- [x] Duplicate email is blocked at sign up
- [x] Dashboard redirects guests to Sign In
- [x] DevTools offline mode shows backup quiz questions
- [x] Blocked tip API: `allSettled` handles the rejected result
- [x] Corrupt `localStorage` does not crash pages
- [x] Layouts checked at 320px, 768px and 1200px
- [x] `npm run build` passes and the site is deployed on Vercel

---

## Challenges and Fixes

| Problem | Fix |
|---|---|
| Effects ran twice (React StrictMode in dev) | Every effect returns a cleanup that clears timers and listeners |
| Old data showing up late | A request id ("stale request guard") ignores late replies |
| Jobs API blocked in the browser (CORS) | Our own Vercel function fetches the jobs on the server |
| Refreshing `/jobs` gave a 404 on Vercel | `vercel.json` rewrites every path to `index.html` |
| Bad saved data crashed pages | Every `JSON.parse` is wrapped in `try/catch` |
| Quiz API down or offline | `Promise.race` with an 8 s timeout, then built-in backup questions are shown |

---

## Limitations

Authentication here is for **demonstration only**. Passwords are stored as plain text in the browser, which is intentional and expected for a frontend-only college project. A real website would need a backend server, a database and properly hashed passwords.

---

## Future Scope

- [ ] Real backend and database
- [ ] Hashed passwords and secure login
- [ ] Timed and company-wise mock tests
- [ ] Progress charts over time

---

## Team

| Role | Name |
|---|---|
| Team Leader | **Ridhi Jain** |
| Team Member | Ryan Sharma |
| Team Member | Garv Goel |
| Team Member | Kartik Thakur |

---

<div align="center">

If you found this project useful, consider giving it a star on GitHub.

</div>
