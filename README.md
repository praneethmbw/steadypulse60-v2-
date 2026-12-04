# SteadyPulse 60 v2

Gamified, personalized, blood-pressure-safe 6-week adaptive workout PWA (**Endurance · Agility · Mobility**).

## Highlights
- **4-Step Smart Onboarding Wizard:** Personalizes intensity ceilings (`RPE ≤ 6–7`, `≤ 7`, or `≤ 8`), rest buffers, session length (`30 / 45 / 60 min`), joint-safe exercise substitutions (**knees**, **shoulders**, **lower back**), **Fully Equipped Gym / Barbell** options, and starting weight targets from rough Squat/Bench/Row/Hinge inputs.
- **Simplified Athletic Home:** App name + 3 tabs (**Workout Plan**, **Live Timer**, **Progress & BP**), live automated **My Progress** grading (`A+`–`C`) from logged weights/reps & RPE control, and **Today's Workout** hero banner.
- **Sequential Unlocks & Adaptive Rotation:** Order-based **Workout 1 → 4** (missed days never break the sequence; Saturdays & Sundays are rest days), Week 1 locked from manual swaps, and Weeks 2–6 auto-rotated based on logged performance.
- **Private & Shareable:** Zero-backend PWA — every friend who opens the link keeps their own private profile, custom plan, and logs on their device, with optional sync to their own Google Drive (`steadypulse60-v2-data.json`).

## Install on Phone
1. Open the GitHub Pages URL (`https://praneethmbw.github.io/steadypulse60-v2-/`).
2. **iPhone (Safari):** Tap **Share** → **Add to Home Screen**.
3. **Android (Chrome):** Tap **⋮** → **Add to Home screen** / **Install app**.

## Optional Google Drive Sync for Friends
Since this app lives on the same origin (`https://praneethmbw.github.io`), your existing Google OAuth Client ID works out of the box. While the OAuth app is in **Testing** mode, add each friend's Gmail address under **Google Cloud Console → Google Auth Platform → Audience → Test users** so they can sync privately to their own Drive.
