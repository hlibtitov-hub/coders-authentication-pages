# Coders — Application Introduction & Authentication Pages

The **Coders** application — a platform for competitive programmers, built as
a series of course assignments. This repository covers the **introduction**
(app setup and theme) and the **authentication pages** assignment.

## Application overview

Six main pages:
- Sign-in and Sign-up pages
- Home page featuring a list of challenges (`/`, `/challenges`)
- Challenge coding-lab page (`/workspace/:challengeId`)
- Leaderboard page (`/leaderboard`)
- Profile page (`/profile`)

## Theme

The application supports **light and dark themes** with the colors from the
introduction:

- Navbar background (light): `#E5E7EB`
- Navbar background (dark): `#23155B`
- Main background (light): `#CBD5E1`
- Main background (dark): `#4322C9A3`
- Font colors: white in dark theme, black in light theme

The theme is managed in a Redux slice, toggled from the navbar and persisted
in localStorage.

## Authentication Pages assignment — implemented tasks

1. **Sign-up page UI** (`src/pages/SignUp.jsx`)
2. **Sign-in page UI** (`src/pages/SignIn.jsx`)
3. **React Router** set up with routing logic between the sign-in and sign-up
   pages (`src/App.jsx`)
4. **Redux Toolkit store** with the authentication state used by the
   components (`src/redux/store.js`, `src/redux/authSlice.js`)
5. **ProtectedRoute component** (`src/components/ProtectedRoute.jsx`) that
   ensures the user is authenticated before displaying the requested content;
   unauthenticated users are redirected to the sign-in page
6. **Form validation**:
   - Sign-in page: validation with **React state management** (email format,
     password length, error messages)
   - Sign-up page: validation with **react-hook-form + zod** (schema with
     first/last name, email, password and password confirmation matching)

## Project structure

```
src/
├── pages/        # SignIn, SignUp, Home, Workspace, Leaderboard, Profile
├── components/   # React components used across the application
├── api/          # code for interacting with the remote API (future backend)
├── contexts/     # custom React contexts
├── hooks/        # custom hooks
├── redux/        # store configuration, auth/theme/workspace slices
└── data/         # dummy data used until the backend integration
```

## How to run

```bash
npm install
npm run dev
```

Open http://localhost:5173 — you will be redirected to `/signin`
(ProtectedRoute in action). Sign in with any email and a password of 6+
characters, or create an account on `/signup`.

## Tech stack

React 18 + Vite, TailwindCSS, Redux Toolkit, React Router v6,
react-hook-form + zod, react-icons.
