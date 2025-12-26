# 📚 Book Crush

**Book Crush** is a React single-page application that helps romance readers discover new books through filtering and swiping — think **“Tinder for Romance Books.”**

Users can sign up or log in, filter books by detailed preferences (tropes, spice level, rating, etc.), swipe through recommendations, and save favorites to a personal **Want to Read** shelf.

---

## Features

- **Authentication**
  - Email/password sign up and sign in using **Supabase Auth**
  - Protected routes via an `AuthGate` wrapper

- **Advanced Filtering**
  - Filter by title, author, subgenre, page count, rating, spice level, and tropes

- **Swiping Interface**
  - Tinder-style card swiping powered by `react-tinder-card`
  - Swipe right to add a book to your **Want to Read** list

- **Want To Read Shelf**
  - Per-user persisted list stored in Supabase
  - Supports deletion and reloads on refresh

- **Autoplay Carousel**
  - Decorative looping carousel of featured book covers on the dashboard

- **Responsive UI**
  - Modular CSS/SCSS per component and page
  - Clean, centered layout with background imagery

---

## Tech Stack

**Frontend**
- React 18
- TypeScript (`.tsx`)
- `react-router-dom`

**UI / Animation**
- `react-tinder-card`
- `framer-motion`
- `react-spring` / `@react-spring/web`

**Backend / Database**
- Supabase
  - Authentication
  - PostgREST endpoints
  - Custom RPC functions

**Styling**
- CSS + SCSS (Sass)

**Build Tools**
- Create React App (`react-scripts`)
- `web-vitals`

---

## Architecture & Data Flow

- **Routing**
  - Routes are defined in `index.js`
  - The landing route (`/`) is protected by `AuthGate`

- **Authentication**
  - `useAuth` subscribes to Supabase auth state
  - Unauthenticated users are redirected to `/login`

- **Searching**
  - The dashboard builds query parameters from user-selected filters
  - Book data is fetched via Supabase PostgREST endpoints or a custom RPC
  - Results are passed to the swiping screen via router state

- **Swiping**
  - Books are displayed one card at a time using `react-tinder-card`
  - Right swipes insert the book into the user’s `want_to_read` table

- **Persistence**
  - Saved books are tied to the authenticated user in Supabase
  - The Want To Read shelf fetches and displays persisted data on load

