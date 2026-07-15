# Grad Skills Explorer (2026)

An interactive, classroom-ready remake of *Skills Expected from Graduate Students in Search of Employment in Academic and Non-Academic Settings* (Renee Polziehn, University of Alberta, rev. 2011), updated with 2026 labor-market data and rebuilt for engagement.

Everything is one file — `index.html`. No build step, no dependencies to install, no accounts.

## What's inside

- **Explore the skills** — the 10 original skill areas plus 2 new for 2026 (AI & Digital Fluency, Resilience & Adaptability), in plain language. Every bullet is tap-to-claim: students inventory what they've actually done, and their taps suggest a self-rating.
- **Name that skill** — a 16-question game built from real grad-school moments; doubles as a 5-minute class warm-up.
- **Rate yourself** — the original worksheet's 0–5 rubric, with a live radar chart that fills in as students rate.
- **My radar** — strengths ("lead with these"), growth areas (each with a concrete first step), download/print.
- **Class activity** — a built-in 35-minute "Sell Your Skills" workshop with per-step timers and instructor notes.
- **Class mode (live)** — teacher starts a room and projects a 4-character code; students join by name. Teacher dashboard gets a live game scoreboard, a ✋ question queue (students can pause and ping the teacher, with an optional typed question), an anonymous aggregated class radar, and quick polls.

## How class mode works (and its one caveat)

Class mode is peer-to-peer (WebRTC via [PeerJS](https://peerjs.com)): the teacher's browser is the hub and students connect directly to it. **No server of yours, no accounts, and nothing is stored anywhere** — when the teacher closes the tab, the room is gone.

Two external services are touched at page load / room creation only:

- `cdnjs.cloudflare.com` — serves the PeerJS library
- PeerJS's free public broker — used once per connection for the WebRTC handshake

**Caveat:** some locked-down campus networks block WebRTC. Do a 2-minute test in the actual classroom (start a room on the podium machine, join from your phone). If the network blocks it, every other feature of the page still works — the ✋ button falls back to turning the student's screen into a bright "raised hand" banner.

Class-mode tips:

- Keep the teacher tab open the whole session; refreshing it ends the room (students can rejoin with a new code).
- The class radar only shows what students explicitly share (the "Share with class (anonymous)" button on their results tab). Names are never attached.
- Scoreboard is best projected during the Name-that-skill warm-up.

## Customizing

All content lives in plain JavaScript objects near the top of the `<script>` section of `index.html`:

- `SKILLS` — the 12 skill areas (names, plain-language bullets, employer terms, examples, growth tips)
- `QUIZ` — the 16 game scenarios
- `ACTIVITY` / `FACIL_NOTES` — the workshop steps and instructor notes

Edit, commit, push — Pages redeploys automatically.

## Sources

- Polziehn, R. (2011). *Skills Expected from Graduate Students in Search of Employment in Academic and Non-Academic Settings.* Faculty of Graduate Studies and Research, University of Alberta.
- [World Economic Forum, *Future of Jobs Report 2025* — Skills Outlook](https://www.weforum.org/publications/the-future-of-jobs-report-2025/in-full/3-skills-outlook/)
- [NACE *Job Outlook 2026*](https://www.naceweb.org/research/reports/job-outlook/2026/)

Student ratings, claims, scores, and questions exist only in browser memory during the session; nothing is persisted or transmitted except the live class-mode messages between connected devices.
