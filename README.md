<h1 align="center">
  <img src="https://img.shields.io/badge/MMB-AGENT-red?style=for-the-badge&logo=youtube&logoColor=white" alt="MMB AGENT" />
  <br/>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&pause=1000&color=FF0000&center=true&vCenter=true&width=500&lines=MMB+AGENT+24%2F7;YouTube+Automation+Tool;Built+by+Kuldeep+Parhapati" alt="Typing SVG" />
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Co--Founder-Kuldeep%20Parhapati-gold?style=flat-square" />
  <img src="https://img.shields.io/badge/Made%20With-❤️-red?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Active-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Version-1.0.0-blue?style=flat-square" />
</p>

<p align="center">
  <b>YouTube Automation Tool — MoreLogin + Playwright CDP + Human-Like Behavior</b>
  <br/>
  <i>Har profile ka alag agent, alag behavior, alag fingerprint. 24/7 automation.</i>
</p>

---

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/kuldeep93507/MMB-AGENT-24-7.git
cd MMB-AGENT-24-7

# 2. Install
npm install

# 3. Start Frontend (Terminal 1)
npm run dev

# 4. Start Backend (Terminal 2)
npm run server

# 5. Open in browser
# http://localhost:5173 (or next available port)
```

**Requirements:**
- Node.js v22+
- MoreLogin Desktop App (running + logged in)
- MoreLogin Local API enabled (Settings → API & MCP)

---

## 📋 Features

| Page | Description |
|------|-------------|
| 📊 Dashboard | Real-time stats, active profiles, rate limits, tech stack |
| 👤 Profiles | MoreLogin real profiles — start/stop/create/delete/arrange windows |
| 📺 Channels | YouTube channels — InnerTube API (all videos, no API key) |
| � Video Shuffle | Auto-assign unique videos per profile — no overlap, history tracking |
| 🔗 Backlinks | External referral traffic — LinkedIn/Quora/Blog → YouTube |
| 📅 Scheduler | Multi-video, timer (manual/scheduled), per-profile agents |
| 🎮 Manual Control | Batch scroll/search/play, platform detection, keywords |
| 📈 Analytics | Live views, watch time, likes, subscribes, per-profile stats |
| 💬 Comments | Templates, bulk add, random pick, categories |
| 🛡️ Proxy Health | Speed test, IP check per profile |
| 📋 Job Queue | Task status tracking |
| 📜 Activity Logs | Persistent, filterable, exportable |
| ⚙️ Settings | MoreLogin API, Git Push, Coming Soon features |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│ Frontend (React + TypeScript + Tailwind + Vite)         │
│ ├── Dashboard, Profiles, Channels, Scheduler...        │
│ └── Vite Proxy → MoreLogin API + YouTube + Backend     │
├─────────────────────────────────────────────────────────┤
│ Backend (Node.js + Express — port 3100)                 │
│ ├── Orchestrator (manages Worker Threads)               │
│ ├── Worker Thread 1 → Profile Agent → Playwright CDP   │
│ ├── Worker Thread 2 → Profile Agent → Playwright CDP   │
│ ├── Worker Thread N → Profile Agent → Playwright CDP   │
│ └── Manual Control (Direct CDP — no worker)            │
├─────────────────────────────────────────────────────────┤
│ MoreLogin Desktop App (port 40000)                      │
│ ├── Anti-detect browser profiles                        │
│ ├── Fingerprint management                              │
│ └── Proxy per profile (Smartproxy)                     │
└─────────────────────────────────────────────────────────┘
```

---

## 🤖 Human-Like Behavior

| Feature | Implementation |
|---------|---------------|
| Typing | Random speed per character (60-180ms) + occasional pauses |
| Scrolling | Smooth small increments (5-12 steps) — not jumps |
| Search Results | Browse 5-7 sec before clicking video |
| Video Watch | 6 phases — each unique per tab/profile |
| Mouse Movement | Random positions, natural curves |
| No Clicks During Watch | Only scroll + mouse move |
| No Pause/Resume | Video plays continuously |
| Ad Skip | Configurable — skip after X seconds or watch full |
| Platform Detection | Windows/macOS/Android — different behavior |

---

## � Traffic Sources

| Source | How It Works |
|--------|-------------|
| 🔍 YouTube Search | Human-like typing → browse results → click |
| 🔗 Direct URL | Navigate directly to video |
| 📺 Suggested | Channel page → Videos tab → click |
| 🌐 Google Search | Google.com → search → YouTube result click |
| 🔗 Backlink | External site (LinkedIn/Quora/Blog) → find YouTube link → click |
| 🎲 Random | Randomly picks from all above |

---

## 📁 Project Structure

```
MMB-AGENT-24-7/
├── src/
│   ├── components/
│   │   ├── Dashboard.tsx          # Stats + Rate Limits
│   │   ├── ProfilesPage.tsx       # MoreLogin profiles
│   │   ├── ProfileSettings.tsx    # Per-profile config dialog
│   │   ├── ChannelsPage.tsx       # YouTube channels
│   │   ├── VideoShufflePage.tsx   # Auto video assignment
│   │   ├── BacklinkPoolPage.tsx   # External referral traffic
│   │   ├── SchedulerPage.tsx      # Automation scheduler
│   │   ├── ManualControlPage.tsx  # Live manual control
│   │   ├── AnalyticsPage.tsx      # Live analytics
│   │   ├── CommentTemplatesPage.tsx
│   │   ├── ProxyHealthPage.tsx
│   │   ├── LogsPage.tsx
│   │   ├── SettingsPage.tsx
│   │   ├── Sidebar.tsx
│   │   └── TopBar.tsx
│   ├── services/
│   │   ├── moreloginApi.ts        # MoreLogin Local API
│   │   ├── youtubeApi.ts          # YouTube InnerTube + Playlist
│   │   ├── backendApi.ts          # Backend communication
│   │   ├── notifications.ts       # Browser notifications
│   │   └── updateChecker.ts       # Auto-update system
│   ├── store/
│   │   ├── useStore.ts            # Main state (profiles, jobs, logs)
│   │   └── useChannelStore.ts     # Channel state
│   └── types/
│       └── index.ts
├── server/
│   ├── index.cjs                  # Express API server
│   ├── agent.cjs                  # Playwright CDP agent
│   ├── worker.cjs                 # Worker Thread (isolated)
│   └── orchestrator.cjs           # Worker pool manager
├── version.json                   # Auto-update version
├── vite.config.ts                 # Vite + proxies
└── package.json
```

---

## ⚠️ Known Issues & Solutions

### MoreLogin API Integration Problems (Detailed):

| Problem | Cause | Solution |
|---------|-------|----------|
| **403 Forbidden** | `Authorization: Bearer <key>` galat hai | Sirf raw key bhejo: `Authorization: 0df5ef07ccfd376ba7461deab39c040f6f80db8fc5829bfd` — NO "Bearer" prefix |
| **ECONNRESET** | Vite built-in `http-proxy` module MoreLogin ke saath incompatible | Custom Vite middleware with Node.js native `http.request` — same approach as official MoreLogin SDK |
| **403 with Origin header** | Browser se direct call pe MoreLogin CORS reject karta hai | Sab API calls Vite proxy (`/morelogin-api`) ke through — browser directly MoreLogin ko call nahi karta |
| **Profile start timeout** | MoreLogin ko browser launch me 10-30 sec lagta hai | 60 second timeout + status polling after 10s — agar timeout ho to `/api/env/status` check karo |
| **401 Unauthorized** | API Key galat ya Security Verification disabled | MoreLogin → Settings → API & MCP → Security Verification ON → API Key copy karo |
| **Port changes every start** | MoreLogin har baar random CDP port assign karta hai | Backend automatically `/api/env/start` response se `debugPort` read karta hai — manual port yaad rakhne ki zarurat nahi |

### How MoreLogin API Works (Step by Step):

```
1. MoreLogin Desktop App start karo (login karo)
2. Settings → API & MCP → Local API enable
3. Security Verification ON → API Key copy
4. API base: http://127.0.0.1:40000
5. Header: Authorization: <your-api-key> (raw, no Bearer)
6. POST /api/env/page → profiles list
7. POST /api/env/start {envId} → {debugPort} milega
8. Playwright CDP connect: http://127.0.0.1:<debugPort>
9. POST /api/env/close {envId} → profile stop
```

### Other Issues:

| Issue | Solution |
|-------|----------|
| YouTube light theme | `page.emulateMedia({ colorScheme: 'dark' })` + cookie `PREF=f6=400` |
| Search bar not clicking | `'/'` keyboard shortcut (most reliable) + 3 fallback methods |
| Data lost on refresh | localStorage persistence for channels, schedules, logs, history |
| CORS from phone (Tailscale) | Vite `--host` flag + all APIs through Vite proxy (`/backend-api`, `/morelogin-api`) |
| YouTube RSS only 15 videos | YouTube InnerTube private API — gets ALL videos (no limit) |
| Scroll jumps | Smooth scroll: 5-12 small steps with 30-80ms delay between each |

---

## 🔄 Auto-Update (2 Laptops)

**Laptop 1 (Main):**
Settings → "Push to GitHub" → version + changelog → push

**Laptop 2:**
TopBar → "Update Available" banner → "Update Now" → done!

---

## �️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 + TypeScript + Tailwind CSS 4 + Vite 7 |
| Backend | Node.js + Express + Worker Threads |
| Automation | Playwright CDP (playwright-core) |
| Browser | MoreLogin Anti-detect |
| Proxy | Smartproxy Residential (US) |
| Data | localStorage (frontend) + in-memory (backend) |
| Update | GitHub raw + git pull |

---

## � Coming Soon

- AdsPower / GoLogin / Multilogin support
- CAPTCHA solver (2Captcha, Anti-Captcha, CapSolver)
- SQLite database (persistent backend storage)
- Warmup system (Shorts + random browsing)

---

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=FFD700&center=true&vCenter=true&width=600&lines=MMB+AGENT+—+Co-Founder+%26+Made+by+Kuldeep+Parhapati;YouTube+Automation+at+Scale+—+24%2F7+Operation" alt="Footer" />
</p>

<p align="center">
  <b>⭐ MMB AGENT — Co-Founder & Made by Kuldeep ParJapati ⭐</b>
</p>
