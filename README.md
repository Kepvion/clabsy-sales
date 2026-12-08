# Clabsy Sales — Real Estate CRM & Inventory Platform

Real estate CRM and plot inventory platform built with **React 19**, **Tailwind CSS v4**, and **Vite** for managing property availability, interactive parcel maps, Kanban lead pipelines, site visits, and booking workflows.

**Live Demo:** [clabsy-sales.vercel.app](https://clabsy-sales.vercel.app)

---

## Features

- **Executive Dashboard:** Sales KPIs, conversion breakdown, performance charts, and active agent leaderboard.
- **Interactive Plot & Inventory Grid:** Visual parcel map with status filters (Available, Booked, Reserved, Blocked), corner charges, and inspection modals.
- **Kanban Lead Pipeline:** Stage tracking across New Lead, Site Visit Scheduled, Negotiation, and Closed Won/Lost.
- **Site Visit & Booking Flow:** 4-step reservation workflow with double-booking guards and customer 360° visit tracking.
- **Client Persistence:** Centralized React Context (`AppContext.jsx`) backed by `localStorage`.

---

## Tech Stack

- React 19, Vite, Tailwind CSS v4, Lucide React, Oxlint

---

## Getting Started

### Prerequisites
- Node.js >= 18
- npm >= 9

### Installation & Local Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Kepvion/clabsy-sales.git
   cd clabsy-sales
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

4. **Production Build**:
   ```bash
   npm run build
   ```

---

## Project Structure

```
clabsy-sales/
├── src/
│   ├── components/
│   │   ├── booking/       # Booking workflows and confirmation modals
│   │   ├── common/        # Reusable UI primitives (Modals, Badges, Toasts)
│   │   ├── customers/     # Customer profiles and visit scheduling
│   │   ├── dashboard/     # Metric cards, sales charts, agent leaderboard
│   │   ├── inventory/     # Plot map grid, inventory filters, plot modals
│   │   ├── layout/        # Responsive header and navigation sidebar
│   │   ├── leads/         # Kanban pipeline and lead creation forms
│   │   └── siteVisits/    # Site visit tracking and history
│   ├── context/           # AppContext state provider
│   ├── data/              # Initial seed datasets & mock store
│   └── utils/             # Currency, date, and data formatters
├── public/                # Static assets & brand icons
├── package.json
└── vite.config.js
```

---

## License

MIT © [Priyanka Kumari (Kepvion)](https://github.com/Kepvion)
