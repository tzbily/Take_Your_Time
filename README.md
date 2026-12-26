# 🌳 Take Your Time

**Slow down. Take your time.**

A calm wellness web app built for busy students — log your "little wins," take intentional breaks, and watch a tree grow as your healthy habits take root.

> Built as a team project for **COMP 307 (Web Development)** at McGill University.
> Completed December 2026.
> The source code is kept private for academic-integrity reasons (the course runs every year), so this repo showcases the project with screenshots and a demo instead.

## What It Does

- **Little Wins** — log small positive actions ("4 km run," "reading 5 pages") and watch your tree grow through 5 stages, from *Planted Seed* to *Blooming Sanctuary Tree*
- **Habits** — track daily habits with streaks and all-time win counts
- **Take a Break** — guided break activities with stress logging
- **Analytics** — visualize your habits and breaks over time with charts
- **Accounts** — registration, login, and a personal dashboard with saved quotes and stats

## Tech Stack

- **Frontend:** React, Tailwind CSS
- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Auth:** Session-based authentication with protected routes

## My Contributions

I built the habits and analytics experience end to end:

**Backend**
- `backend/routes/habitRoutes.js` — habit CRUD and win logging
- `backend/routes/analyticsRoutes.js` — aggregated stats for charts
- `backend/models/Habit.js`, `backend/models/BreakLog.js` — Mongoose models

**Frontend**
- `frontend/src/components/GrowingTree.jsx` — the 5-stage growing-tree component (custom inline SVG illustrations)
- `frontend/src/pages/Habits.jsx` — little-wins logging, streaks, and tree progress
- `frontend/src/pages/Analytics.jsx` — Tailwind bar-chart visualizations

## Team

Built with Abdallah Mekouar (break feature) and William Abrokwah (auth, dashboard, app shell).

---

Built by [Tania Zbily](https://github.com/tzbily) · Completed December 2026 · McGill Computer Science


![Tree demo](assets/take-your-time-tree.gif)
My GrowingTree feature: logging "little wins" grows your tree through 5 stages, from Planted Seed to Blooming Sanctuary Tree.

---

The source code is kept private for academic-integrity reasons (the course runs every year), so this repo showcases the project with screenshots and a demo instead.
