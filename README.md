# Agile Backlog, Release Forecast & Flow Proof

- **Project:** CampusPulse Sprint Portal (`bigjoe667/campuspulse-sprint`)
- **Index Number:** `bc/its/24/167`
- **GitHub Username:** `@bigjoe667`
- **Date:** December 12, 2026
- **Full Report:** [Agile_Backlog_Forecast_Flow_Report_bc_its_24_167.pdf](Agile_Backlog_Forecast_Flow_Report_bc_its_24_167.pdf)

---

## 1. Refined Team Backlog & Planning Poker Estimates

The team refined **13 user stories** totaling **56 story points**. Every story includes explicit, testable acceptance criteria. Estimates were assigned during a team Planning Poker session using the modified Fibonacci scale (`1, 2, 3, 5, 8, 13`).

![Refined Team Backlog with Acceptance Criteria and Planning Poker Estimates](screenshots/01_backlog_estimates.png)

### Reasoning for the Two Largest Story Point Estimates

1. **US-104 — Interactive Event Calendar & Filtering (13 Story Points):**
   Initial Planning Poker votes ranged between 8 and 13. The team converged on 13 points because this story spans three synchronized UI views (Monthly, Weekly, List) without full page reloads, requires indexed backend query filtering under a strict `<300ms` latency SLA, must handle timezone and multi-day event edge cases, and requires full responsive + empty-state verification across mobile (`375px`) and desktop (`1440px`) viewports.
2. **US-101 — User Authentication & Student SSO Login (8 Story Points):**
   Initial votes were 5, 8, and 8. The team agreed on 8 points due to security-critical complexity: JWT issuance and refresh-token rotation, stateful account lockout after 5 consecutive failed attempts (15-minute cooldown), single-use 30-minute password-reset tokens, and end-to-end integration tests across all protected API routes.

---

## 2. Release Forecast & Assumptions

Using the total refined backlog of **56 story points** and baseline velocity assumptions, below is the Best-Case, Likely, and Worst-Case release forecast starting **Monday, December 14, 2026**:

| Scenario | Assumed Velocity | Exact Sprints Needed (`56 ÷ V`) | Rounded Sprints | Total Duration | Projected Delivery Date |
| --- | --- | --- | --- | --- | --- |
| **Best-Case** | 22 pts / sprint | 2.55 sprints | 3 Sprints | 6 Weeks | Friday, Jan 22, 2027 |
| **Likely (Baseline)** | 16 pts / sprint | 3.50 sprints | 4 Sprints | 8 Weeks | Friday, Feb 5, 2027 |
| **Worst-Case** | 12 pts / sprint | 4.67 sprints | 5 Sprints | 10 Weeks | Friday, Feb 19, 2027 |

### Explicit Forecast Assumptions

- **Team Composition:** 4 cross-functional developers (2 frontend, 2 backend/QA) working part-time academic sprint hours (~15 hrs/week per developer).
- **Sprint Cadence:** Fixed 2-week sprints (10 working days per sprint), starting December 14, 2026.
- **Focus Factor (0.80):** Baseline (Likely) velocity of 16 pts/sprint assumes 20% overhead for code reviews, sprint ceremonies, and bug triage.
- **Best-Case (22 pts/sprint):** Assumes zero unplanned production defects, no scope creep, and immediate PR turnaround (`<4 hours`).
- **Worst-Case (12 pts/sprint):** Accounts for review bottlenecks (as observed in Week 1), 1–2 days of unplanned rework per sprint, and potential integration delays on US-104 (13 pts).
- **Scope Freeze & Definition of Done:** Forecast assumes the 56-point scope is fixed; a story is only counted toward velocity when it passes automated CI checks, peer review, and QA acceptance criteria.

---

## 3. One-Week WIP-Limited Board Evidence

We ran one full week of work (**Mon Dec 7 – Fri Dec 11, 2026**) through a Kanban board with explicit column WIP limits: **Ready (WIP: 4)**, **In Progress (WIP: 3)**, and **In Review / QA (WIP: 2)**.

### Day 1 (Mon Dec 7) — Initial pull into In Progress (3/3 WIP limit reached)
![Day 1 Board](screenshots/02_board_day1_start.png)

### Day 3 (Wed Dec 9) — In Review / QA hits 2/2 WIP limit; US-108 held in In Progress
![Day 3 Board](screenshots/03_board_day3_wip_limit.png)

### Day 5 (Fri Dec 11) — 6 items (12 story points) completed; 2 items remain in In Review / QA (2/2 WIP)
![Day 5 Board](screenshots/04_board_day5_completed.png)

### Card Movement Log (Week 1: Dec 7 – Dec 11, 2026)

| Day | Card ID | Movement | WIP Limit Observation |
| --- | --- | --- | --- |
| Mon Dec 7 | US-110, US-109, US-108 | Ready → In Progress | In Progress hits 3/3 WIP limit immediately. |
| Tue Dec 8 | US-110 (2 pts) | In Progress → Review → Done | First item completed; US-111 pulled into In Progress. |
| Wed Dec 9 | US-109, US-103 | In Progress → In Review / QA | In Review / QA hits 2/2 WIP; US-108 blocked from moving until Thu. |
| Thu Dec 10 | US-109, US-112 | In Review / QA → Done | Review slot freed; US-108 and US-113 pulled into Review. |
| Fri Dec 11 | US-108, US-113 | In Review / QA → Done | Week closes with 6 Done items (12 pts) and 2 in Review (US-101, US-103). |

---

## 4. Cycle-Time & Lead-Time Data (6 Completed Items)

- **Average Lead Time:** `4.50 days` (Created → Done)
- **Average Cycle Time:** `1.83 days` (Started / In Progress → Done)
- **Average Queue / Wait Time:** `2.67 days (59.3%)`

| Story ID | Title | Points | Created | Started | Completed | Lead Time (d) | Cycle Time (d) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| US-110 | Health-Check Endpoint & CI Smoke Test | 2 | Dec 4 | Dec 7 | Dec 8 | 4.0 | 1.0 |
| US-111 | Favicon, App Shell & Page Title Metadata | 1 | Dec 5 | Dec 7 | Dec 8 | 3.0 | 1.0 |
| US-109 | Dark Mode & WCAG Contrast Pass | 3 | Dec 4 | Dec 7 | Dec 9 | 5.0 | 2.0 |
| US-112 | Fix Mobile Footer & Nav Overflow | 1 | Dec 6 | Dec 8 | Dec 10 | 4.0 | 1.5 |
| US-108 | Organizer Attendance CSV Export | 3 | Dec 5 | Dec 7 | Dec 11 | 6.0 | 3.5 |
| US-113 | API Rate-Limit Middleware Config | 2 | Dec 6 | Dec 9 | Dec 11 | 5.0 | 2.0 |
| **Totals / Averages (n = 6)** | — | **12 pts** | — | — | — | **4.50 d** | **1.83 d** |

![Lead Time vs. Cycle Time across 6 Completed Items](screenshots/05_cycle_lead_time_chart.png)

---

## 5. One-Page Flow Analysis

### What the Data Says About Our Team's Flow
Across the 6 completed items in Week 1, our team achieved an average cycle time of **1.83 days** (ranging from 1.0 to 3.5 days) against an average lead time of **4.50 days** (ranging from 3.0 to 6.0 days). This yields a **flow efficiency of 40.7%** (`1.83 ÷ 4.50`), meaning that nearly **59.3%** of an item's total lifetime (`2.67 days`) is spent waiting in queues rather than being actively developed or tested.

Small, well-scoped stories (1–2 points: US-110, US-111, US-112) flow through to Done in 1.0 to 1.5 days, whereas 3-point items—and larger 5-to-8 point items still on the board—exhibit noticeably higher variance (US-108 took 3.5 days of cycle time despite coding finishing on Day 3).

### The Main Bottleneck: Code Review & QA Queue
- **Primary Bottleneck — In Review / QA (WIP Limit = 2):** Board snapshots from Day 3 and Day 5 show `In Review / QA` pinned at its `2/2` WIP limit for the second half of the week. On Day 3, US-108 finished coding but could not transition out of `In Progress` because both review slots were occupied by US-109 and US-103. By Day 5, US-101 (8 pts) and US-103 (5 pts) were still sitting in `In Review / QA`.
- **Secondary Contributor — Batch Size:** Larger stories (5–8+ points like US-101 and US-104) create large pull requests that occupy a limited review slot for multiple days, blocking smaller items behind them.

### The One Change We Will Make Next Week
**Daily 15-Minute "Review First" Swarm & Story Splitting Rule:**
1. Starting Monday of Week 2, the team will hold a mandatory 15-minute **"Review First"** block at the start of each workday (9:30–9:45 AM) before any developer pulls new work from `Ready`.
2. Any story estimated at `≥ 8 points` (starting with US-104 at 13 points) must be split into smaller vertical slices (`≤ 5 points`) during backlog refinement before entering `Ready`.

### Expected Impact & How We Will Verify It
1. **Cycle Time:** Reduce average cycle time from `1.83 days` to `≤ 1.40 days` by eliminating multi-day PR idle time in `In Review / QA`.
2. **Lead Time & Flow Efficiency:** Reduce average lead time from `4.50 days` to `≤ 3.20 days`, lifting flow efficiency above `45%`.
3. **Forecast Confidence:** Keep Sprint 2 velocity consistently at or above our `16 pts/sprint` Likely baseline so we stay on track for the **Feb 5, 2027** release date.
