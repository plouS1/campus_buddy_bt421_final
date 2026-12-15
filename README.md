# Campus Buddy

**Find your people on campus.** Campus Buddy is a mobile-first social app for
university students. You post casual plans ("coffee at 3", "pickup soccer
tonight"), see what others are doing, swipe through classmates who share your
interests, and message the ones you connect with.

Campus Buddy was a **team project and our final for BT 421 at Stevens Institute
of Technology**. The brief was to develop a business idea from scratch and
present it to the class: the problem, the product, the business case, and how
it would be built and secured. This repo is the clickable **MVP** we built for
that presentation. It runs entirely in the browser inside a simulated phone
frame, so the whole product flow can be demoed live without installing anything
or standing up a backend.

**Live demo:** [project-qbhrz.vercel.app](https://project-qbhrz.vercel.app)

**Stack:** React 19 · Vite · Tailwind CSS v4 · React Router v7 · Context API · Vercel

---

## The problem

Making friends at university is hardest at exactly the moments it matters most:
first year, transferring in, or after your original group drifts apart. Existing
options miss in different ways. Group chats are closed. Instagram is for people
you already know. Dating-style apps send the wrong signal. Club fairs happen
twice a year.

Campus Buddy aims at the low-stakes middle: *"I'm doing X at Y, anyone want to
join?"*, limited to verified students at your own school so there's a baseline
of trust.

---

## What the MVP does

| Screen | What you can do |
|---|---|
| **Onboarding** | Two-step sign-up: name, **@stevens.edu email**, major and year, then pick at least 3 interests from 18 tags. |
| **Feed** | A stream of activity posts (what, where, when, optional note). Tap **Join** to mark yourself interested; the count updates live. A floating **+** opens a bottom-sheet composer to post your own activity. |
| **Find** | A card stack of students you haven't connected with yet, each with major, year, bio and interests. **Skip** or **Connect**. Connecting opens a new conversation automatically. |
| **Messages** | Inbox with unread badges (also shown on the bottom nav). Open a thread to chat; Enter sends. |
| **Profile** | Your details, interests, connection and post counts, and your own posts. Edit name, major, year and interests in place. |

Every route except onboarding is guarded: without a signed-in user you're sent
back to `/`.

### Stevens-only sign-up

The onboarding form only accepts emails ending in `@stevens.edu`. In the MVP
this is a **client-side format check**, not real verification: no email is sent
and nothing is stored. It demonstrates the intended rule (one campus, verified
students only); real verification is part of the production design below.

---

## How it's built

```
src/
├── App.jsx                 # Router + route guard, wrapped in AppProvider and PhoneFrame
├── context/
│   ├── AppContext.jsx      # All app state and actions (single source of truth)
│   └── useApp.js           # Context + hook
├── screens/                # Onboarding, Feed, Finder, Messages, ChatThread, Profile
├── components/             # PhoneFrame, BottomNav, ActivityCard, PostComposer, Avatar, InterestTag
└── data/mockData.js        # Seed students, posts, conversations, and the interest/major/year lists
```

- **One context, no backend.** `AppContext` holds the current user, posts,
  students, connections, conversations and the Finder position, plus the
  actions that change them (`login`, `addPost`, `toggleInterested`,
  `connectStudent`, `sendMessage`, `markRead`, …). Every screen reads and writes
  through `useApp()`, so a connection made in Find shows up straight away in
  Messages and Profile.
- **Seeded with mock data:** 10 students, 6 activity posts and 3 conversations,
  so the app feels lived-in on first load.
- **Phone simulator.** `PhoneFrame` draws a 430×932 device shell (status bar,
  Dynamic Island, home indicator) around the app, so the demo reads as a mobile
  product even on a laptop.
- **State is in memory.** Refreshing the page resets everything to the seed
  data. That's deliberate for a demo, and it's the first thing the production
  design replaces.

---

## Data flow

The data-flow design behind the app (Level 1 DFD). The MVP implements P1–P4 in
memory. Notifications (P5) and the partner-business side exist only in the
production design.

```mermaid
flowchart LR
    Student([Student<br/>.edu verified])
    Business([Partner business<br/>local ads / discounts])

    P1[P1 · Auth & Profile]
    P2[P2 · Activity Feed]
    P3[P3 · Friend Matching]
    P4[P4 · Messaging]
    P5[P5 · Notifications]

    DS1[(DS1 · Users)]
    DS2[(DS2 · Posts)]
    DS3[(DS3 · Connections)]
    DS4[(DS4 · Messages)]
    DS5[(DS5 · Notification queue)]

    Student -- login --> P1 -- store profile --> DS1
    Student -- post / join --> P2 -- store post --> DS2
    DS2 -- delivered feed --> Student
    DS1 -- profile data --> P3
    P3 -- save connection --> DS3
    P3 -- match made --> P4
    P4 -- save message --> DS4
    P4 -- delivered message --> Student
    Business -- sponsored post --> P4
    P2 -- trigger --> P5
    P3 -- trigger --> P5
    P5 -- queue push --> DS5
    P5 -- push notification --> Student
```

---

## From MVP to production

Alongside the demo, the final presentation covered how Campus Buddy would run
for real. In short:

**Architecture.** Keep the React client and put a stateless **Node.js + Express**
REST API behind it, with **Socket.io** for live messages, presence and
"someone joined your activity" alerts. **PostgreSQL** (AWS RDS) stores users,
posts, connections and message history; **Redis** holds sessions, the hot feed
cache, presence, and the pub/sub bridge between WebSocket nodes. Static assets
and photos go through **S3 + CloudFront**, email through **SES**, and push
through **SNS / Firebase Cloud Messaging**. Each layer scales on its own, so a
messaging spike doesn't slow the feed.

**Identity.** University SSO (Google Workspace OAuth or a magic link to the
.edu address) issues a short-lived **JWT signed with RS256**. Every write checks
that the token's user owns the resource.

**Security.** The two things to protect are *who is really a student* and
*the location and social graph of young adults*. The STRIDE threat model and
the OWASP Top 10 review put these first:

| Risk | Mitigation |
|---|---|
| Fake or impersonating accounts | .edu verification via SSO, rate-limited sign-up, profile reporting and fast takedown |
| Reading other users' chats or posts (IDOR) | Ownership checks on every request, strict response serialization |
| Forged admin claims | RS256 signing, server-side RBAC, admin API on an internal network |
| Harassment with no audit trail | Append-only message logs, immutable audit logs, case-tracked reports |
| Feed or WebSocket flooding | Per-user and per-IP rate limits, AWS WAF + Shield, session caps |

**Compliance.** FERPA for US campuses (access, correction and full deletion of
student data) and GDPR for EU students (consent, erasure, 72-hour breach
notice), with SOC 2 Type II as the target for university procurement.

**Roadmap.**

| Phase | Focus |
|---|---|
| Launch | .edu verification, TLS 1.3 everywhere, input sanitization, expiring JWTs |
| Months 1–2 | API rate limiting, dependency scanning in CI, reporting and moderation queue, audit logging |
| Months 3–6 | WAF, third-party penetration test, RBAC hardening, secret scanning, privacy settings |
| Months 6–12 | SOC 2 Type II, GDPR DPAs for EU universities, bug bounty, SIEM, red-team exercise |

---

## Run it locally

Requires Node.js 20.19+ or 22.12+ (Vite 8).

```bash
npm install
npm run dev
```

Then open the URL Vite prints. Sign up with any name and an address ending in
`@stevens.edu`.

Other scripts: `npm run build` (production bundle in `dist/`),
`npm run preview` (serve the build), `npm run lint`.

---

## Limitations

- No backend or persistence: a refresh resets the app.
- The Stevens email rule is a format check, not verification.
- Other students never reply in chat; their profiles and posts are seed data.
- Built and tested as a desktop demo of a phone UI, not as an installable app.
