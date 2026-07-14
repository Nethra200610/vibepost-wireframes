# VibePost — UI/UX Wireframing Case Study

A low-fidelity wireframing project for **VibePost**, a Twitter-style social app (login, home feed, create post, profile, search, notifications). Built as a UI/UX Design coursework deliverable covering user research → personas → user flows → low-fi wireframes → design thinking documentation.

---

## 📋 Table of Contents
1. [User Research](#1-user-research)
2. [User Personas](#2-user-personas)
3. [User Flows](#3-user-flows)
4. [Design Thinking Process](#4-design-thinking-process)
5. [Low-Fidelity Wireframes](#5-low-fidelity-wireframes)
6. [Next Steps](#6-next-steps)

---

## 1. User Research

### Research approach
Lightweight methods appropriate for an early-stage/solo project:
- **Competitive teardown** of Twitter/X, Threads, and Bluesky to identify interaction patterns users already expect from this app category.
- **5 informal user interviews**, structured around 6 core questions, with people who use a text-based social app daily.
- **Assumption mapping** — listing what we're guessing about users, then flagging the riskiest guesses.

### Key interview questions
1. What app do you open first thing in the morning, and why?
2. What makes you post something vs. just scroll?
3. What's the most annoying part of posting on your current app?
4. How do you decide whose content you want to see more of?
5. What would make you check notifications *less* obsessively, not more?
6. Describe the last time you searched for something on a social app — did you find it?

### Synthesized findings
| Finding | Implication for design |
|---|---|
| Speed matters most at post-creation | Compose flow must be a single screen, minimal taps |
| Feed trust > feed volume | Feed should clearly reflect who/what the user chose to follow |
| Notifications are love/hate | Group and label notification types clearly (mention, like, follow) |
| Search is reactive, not exploratory | Optimize search for finding a *specific* person/post, not browsing |
| Profiles are viewed more than edited | Prioritize the "view" layout; editing can be simpler/secondary |

### Risk assumptions to validate post-launch
- That users want a single unified home feed rather than separate "Following" / "For You" tabs.
- That image upload is the only non-text content needed at launch (vs. video/GIFs).

---

## 2. User Personas

### 🟢 Persona 1 — "Active Poster" · Maya, 27, Marketing Coordinator
- Posts 2–3x/day — mostly short takes and replies.
- **Goal:** build a small, engaged following around her niche (indie music).
- **Frustration:** apps that bury the compose button or add steps before posting.
- **Needs:** fast compose flow, clear reply/notification threading.

### 🔵 Persona 2 — "Lurker" · Dave, 34, Software Engineer
- Rarely posts; checks the feed daily during his commute.
- **Goal:** stay informed on a few topics/people without noise.
- **Frustration:** feeds that feel algorithmically random.
- **Needs:** predictable feed order, easy search, minimal notification clutter.

### 🟠 Persona 3 — "New User" · Priya, 19, Student
- Just signed up after a friend's invite.
- **Goal:** figure out who to follow and how the app works within 5 minutes.
- **Frustration:** unclear onboarding, empty feed with nothing to do.
- **Needs:** simple login/sign-up flow, an easy path to find people, quick profile setup.

---

## 3. User Flows

### Flow A — First-time login → first post
```mermaid
flowchart TD
    A[Welcome Screen] --> B[Login / Sign Up]
    B --> C["Home Feed (empty state)"]
    C --> D[Search]
    D --> E[View Profile]
    E --> F[Follow]
    F --> G["Home Feed (populated)"]
    G --> H["Tap Compose (+)"]
    H --> I[Create Post: text + optional file]
    I --> J[Post]
    J --> K["Home Feed (new post at top)"]
```

### Flow B — Returning user checks notifications and replies
```mermaid
flowchart TD
    A[Home Feed] --> B[Tap Notifications icon]
    B --> C["Notifications List (mentions / likes / follows)"]
    C --> D[Tap a mention]
    D --> E["Post Detail (thread view)"]
    E --> F[Tap Reply]
    F --> G[Compose Reply]
    G --> H[Post]
    H --> I["Back to Notifications (marked as read)"]
```

### Flow C — Search for a person or topic
```mermaid
flowchart TD
    A[Home Feed] --> B[Tap Search icon]
    B --> C[Search Input]
    C --> D["Results (People / Posts tabs)"]
    D --> E[Tap result]
    E --> F[Profile or Post Detail]
```

*(GitHub renders Mermaid diagrams natively in Markdown — these will show as flowcharts once pushed.)*

---

## 4. Design Thinking Process

1. **Diverge on structure before pixels.** Before opening a design tool, we listed every screen the flows above required (Welcome, Login, Home Feed, Compose, Profile, Search, Notifications, Post Detail) and sketched their relationships as a simple sitemap — a step often skipped when jumping straight to visuals.
2. **Prioritize the compose flow.** Research flagged posting friction as the #1 abandonment risk, so the create-post wireframe was iterated first and kept to a single screen (no multi-step wizard).
3. **Low fidelity on purpose.** Wireframes below intentionally use greyscale boxes, placeholder blocks, and no branding or color — the goal at this stage is to validate *layout and flow*, not visual style, so reviewers aren't distracted critiquing colors before the structure is right.
4. **Annotate intent, not just layout.** Each wireframe ties its layout decisions back to a specific research finding or persona need (see captions below).
5. **Validate against personas.** Each flow was walked through from Maya's, Dave's, and Priya's perspective to catch gaps — e.g., Priya's onboarding needed an explicit "empty feed" state, which was added to Flow A.
6. **Next stage:** usability-test the low-fi wireframes with 3–5 people using the flows above as task scripts, then move to mid-fidelity once navigation and layout hold up.

---

## 5. Low-Fidelity Wireframes

All six core screens, designed greyscale/box-style to focus reviewers on layout and flow rather than visual polish.

### Welcome / Login
Prioritizes a fast, low-friction entry — supports Priya's need to get started in minutes.

![Login wireframe](wireframes/1_login.svg)

### Home Feed
Chronological, single-column feed with clear per-post actions — supports Dave's need for a predictable, non-noisy feed.

![Home feed wireframe](wireframes/2_home_feed.svg)

### Create Post
Single-screen compose with no intermediate steps — directly answers the #1 research finding on posting friction.

![Create post wireframe](wireframes/3_create_post.svg)

### Profile
Optimized for viewing (bio, stats, post grid) since research showed profiles are viewed far more than edited.

![Profile wireframe](wireframes/4_profile.svg)

### Search
Simple input + tabbed results (People / Posts), built for reactive lookup rather than exploratory browsing.

![Search wireframe](wireframes/5_search.svg)

### Notifications
Grouped by type (mentions, likes, follows) to reduce the "generic noise" frustration raised in interviews.

![Notifications wireframe](wireframes/6_notifications.svg)

---

## 6. Next Steps
- Usability-test these wireframes with 3–5 people using Flows A, B, and C as task scripts.
- Incorporate findings, then move to mid-fidelity mockups (spacing, real copy, component states) in Figma.
- Introduce visual design (color, type, branding) only after the navigation and layout are validated.

---

## Repo Structure
```
.
├── README.md              ← this file (research, personas, flows, design rationale)
└── wireframes/            ← low-fidelity SVG wireframes for all 6 core screens
    ├── 1_login.svg
    ├── 2_home_feed.svg
    ├── 3_create_post.svg
    ├── 4_profile.svg
    ├── 5_search.svg
    └── 6_notifications.svg
```
