# 🏆 Tournament Hub — Real-Time Bracket & Score Tracker

A high-performance, single-page web application featuring a sleek, modern neo-dark UI designed for real-time tournament coordination, score tracking, and live bracket rendering. Specifically built to manage dual-bracket tournaments (Boys & Girls categories) with manual matchup configuration, automated bye-week processing, local storage live-sync, and administrator credentialed operations.

This project is built using a **100% Zero-Dependency Vanilla Stack** (HTML5, CSS3, ES6 JavaScript) to highlight maximum performance, clean asset architecture, and robust DOM state management.

---

## 🚀 Live Demo & Hosting
The application is pre-configured for instant deployment on [Vercel](https://vercel.com).
- **Vercel Build Target**: `/games_mangement-main/v4.html`
- **Fallback SPA Routing**: Pre-configured via `vercel.json` to handle client-side routes gracefully.

---

## ✨ Key Features

### 1. Dual-Category Tournament Support
- Independent tournament configurations for **⚽ Boys** and **🏐 Girls** categories.
- Separate rosters, brackets, round tracking, active match status, and final champion determination.

### 2. Manual Matchup Builder & Roster Management
- Register teams with explicit team names and captain names.
- Roster counts are updated dynamically using reactive UI elements.
- **Matchup Builder Modal**: Allows administrators to click and pair teams manually in real-time, displaying a checklist of remaining available teams.

### 3. Algorithmic Bracket & Bye-Week Handling
- Generates tournament rounds dynamically (R1, Quarter-Finals, Semi-Finals, and Finals).
- **Automated Bye-Weeks**: Automatically identifies and generates standard bye weeks if an odd number of teams is registered, advancing the team automatically to the next round.
- Supports next-round bracket expansion and winner-advancement matching with a single click.

### 4. Interactive Live Score Tracker
- Score increment/decrement point steppers (limit-capped to a standard 21-point match).
- Real-time score state mapping to active bracket cards.
- Custom validation checks before declaring winners or clearing matches.

### 5. Multi-Tab Real-Time Sync (Client-Side "Multiplayer")
- Uses the native **Web Storage API (`storage` event listener)** to coordinate state updates.
- Any change made by the Admin in one browser window/tab instantly reflects on the Public Live Viewer screen in another tab or monitor—**without requiring WebSockets or a database backend**.

### 6. Role-Based Interfaces & Security
- **Admin Dashboard**: Secured via custom login credentials. Enables roster additions, matchup building, score manipulation, and tournament resets.
- **Public Live Viewer**: A clean, read-only dashboard showing live brackets, active match scores with blinking "LIVE" indicators, final results, and champion banners.
- **Protected Actions**: Critical tournament resets require re-authentication with the administrator password (`kala@8989`).

---

## 🎨 Design & Aesthetic System
The project boasts a bespoke visual identity centered around a dark-mode gaming aesthetic:
- **Harmony Color Palette**: Built on HSL custom properties:
  - **Base Background**: Sleek dark space (`#0b0d12`)
  - **Boys Theme**: Vibrant electric blue (`#3b82f6` with matching neon glow/dim shadows)
  - **Girls Theme**: Hyper-pink (`#ec4899` with matching neon highlights)
  - **Accents**: Rich gold (`#f0b429`) for trophies/champions, victory green (`#22c55e`), and danger red (`#ef4444`).
- **Modern Typography**: Handpicked fonts imported via Google Fonts:
  - **Bebas Neue** for high-impact display headings and tournament bracket titles.
  - **DM Sans** for highly legible, premium content text.
  - **DM Mono** for technical tables, scores, and status tags.
- **Fluid & Responsive Layout**: Responsive breakpoints adapt perfectly across large desktop monitors, tablets, and mobile screens.
- **Micro-Animations**: Hover transitions, custom neon gradients, eye-catching toast notifications, shake validation warnings, and blinking live dots for immersive interaction.

---

## 🛠 Tech Stack

- **Frontend Core**: HTML5 (Semantic Structure)
- **Styling & Theme**: Vanilla CSS3 (Custom Variables, Flexbox, Grid, Glassmorphic Backdrop Filters)
- **Application Logic**: Vanilla ES6+ JavaScript (State management, event listener propagation, dynamic HTML template strings)
- **Deployment Optimizations**: Vercel JSON routing configuration

---

## 📂 Project Structure

```
├── games_mangement-main/
│   ├── v4.html          # Main Application File (Markup, Styles & Scripts)
│   └── vercel.json      # Vercel Deployment & Rewriting Rules
└── README.md            # Project Documentation
```

---

## 💻 Local Development Setup

Because the project is engineered with a zero-dependency architecture, you don't need `npm install` or complex build configurations.

### Quick Start:
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/rajuyuvaraj/-Badminton_mangement-main.git
   cd -Badminton_mangement-main
   ```
2. **Launch in Browser**:
   - Double-click the `games_mangement-main/v4.html` file to open it directly.
   - *Alternatively (Recommended)*: Serve it with a local server like **VS Code Live Server** or Python's built-in HTTP module:
     ```bash
     python -m http.server 8000
     ```
     Then navigate to `http://localhost:8000/games_mangement-main/v4.html`.

### Admin Credentials:
- **Username**: `admin`
- **Password**: `kala@8989`

---

## 💼 Professional Resume Highlights

For developers presenting this project on a resume or portfolio, here are the key technical competencies demonstrated by this codebase:

- **State Management & Architectural Cleanliness**: Designed a clean, unified, centralized data model (`S`) representing teams, active brackets, current round indexes, and status flags. Implemented atomic persistence and state restoration routines.
- **Advanced Client-Side Architecture**: Engineered a dynamic tab-synchronization scheme using the standard Web Storage API, achieving real-time data sync without backend latency or host pricing constraints.
- **DOM Optimization & UI/UX Design**: Built highly optimized DOM manipulation logic that dynamically constructs HTML structures, interactive SVG nodes, and toast alerts based on state changes.
- **Responsive Web Design**: Coded comprehensive mobile and tablet media queries from scratch, handling complex flex wrap scenarios and layout switches (e.g. converting multi-column tournament brackets to vertical cards on smaller screens).
- **Secure Authentication Mocking**: Implemented secure client-side checks and password validation routines for high-risk actions like resetting databases and committing final winner statuses.
