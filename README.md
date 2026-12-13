# Event Management System

A React web app for **discovering live events** and **managing your own event registrations**. Event data is live from the **Ticketmaster Discovery API**. You can search by keyword or city, filter by category, see full event details, and register for the events you want to attend.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Redux Toolkit](https://img.shields.io/badge/Redux%20Toolkit-764ABC?logo=redux&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-7-CA4245?logo=reactrouter&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

---

## Features

- **Browse upcoming events** from Ticketmaster, sorted by date
- **Search** by keyword and **city**
- **Category filters**: Music, Sports, Arts & Theatre, Film, Miscellaneous
- **Event details page** with full information for each event
- **User accounts**: register, log in and log out
- **My Events**: register for events and cancel registrations, on a **protected route** that requires login
- **Light / dark theme** toggle, remembered between visits
- State managed with **Redux Toolkit**. Users, sessions and registrations are saved in `localStorage`, so they survive page reloads

## Pages

| Route | Page | Access |
|---|---|---|
| `/` | Redirects to `/events` | Public |
| `/events` | Event listing with search and filters | Public |
| `/events/:id` | Event details | Public |
| `/login` · `/register` | Authentication | Public |
| `/my-events` | Your registered events | Logged-in users |

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 20+
- A free **Ticketmaster API key** from the [Ticketmaster Developer Portal](https://developer.ticketmaster.com/) (create an app and copy its *Consumer Key*)

### Installation

```bash
git clone https://github.com/Abdull-Moizz/Event-Management-System.git
cd Event-Management-System
npm install
```

### Configure the API key

Create a `.env` file in the project root (it is ignored by git):

```env
VITE_TICKETMASTER_API_KEY=your_ticketmaster_consumer_key
```

### Run

```bash
npm run dev
```

Open <http://localhost:5173>.

### Other scripts

| Command | Description |
|---|---|
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
src/
├── components/
│   ├── EventCard.jsx        # Event card in the listing grid
│   ├── Navbar.jsx           # Navigation and theme toggle
│   └── ProtectedRoute.jsx   # Redirects to /login when not signed in
├── pages/
│   ├── Events.jsx           # Listing, search and category filters
│   ├── EventDetails.jsx     # Single-event view and register button
│   ├── MyEvents.jsx         # The user's registrations
│   ├── Login.jsx
│   └── Register.jsx
├── redux/
│   ├── store.js
│   ├── authSlice.js         # Register / login / logout
│   ├── eventsSlice.js       # Event data and loading state
│   └── registrationsSlice.js# Register / cancel for events
├── services/
│   └── ticketmaster.js      # Ticketmaster Discovery API calls
├── App.jsx                  # Routes
└── main.jsx
```

## Note on authentication

Accounts are stored **in the browser's `localStorage`** and there is no backend. This keeps the project self-contained for demonstration, but it is not secure, so don't use real passwords. A production version would need a backend with hashed passwords and token-based sessions.

## Tech stack

React 19 · Redux Toolkit · React Redux · React Router 7 · Vite · ESLint · Ticketmaster Discovery API

## Author

**Abdul Moiz**: [GitHub](https://github.com/Abdull-Moizz) · [LinkedIn](https://www.linkedin.com/in/abdul-moiz-333027374/)
