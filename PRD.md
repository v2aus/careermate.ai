# CareerMate AI — Product Requirements Document (PRD) v1.0

**Version:** 1.0
**Owner:** CareerMate AI Team
**Date:** 2026-05-13
**Status:** Draft — ready for Sprint planning
**Scope:** Full MVP product (Marketing → Auth → Onboarding → Core App → Settings)

---

## 1. Background & Vision

### 1.1 Problem
Students and early-career job seekers struggle with a fragmented prep stack: generic AI tools rewrite resumes but don't understand career context; career services are slow; job boards overwhelm. They need a **single, guided AI partner** that knows them and walks them from "I'm applying" to "I got the offer."

### 1.2 Vision
CareerMate AI is a **personal AI career coach** that:
- Understands each user's role, field, and goal (via onboarding).
- Reviews their resume.
- Answers career questions in a conversational chatbot interface.
- Grows with them through resume, interview, and learning modules over time.

---

## 2. Target Users & Pain Points

- **Persona A — Searching Sam** (final-year student): doesn't know how to translate projects into resume bullets; no safe interview practice; overwhelmed by job postings.
- **Persona B — Switching Sophia** (career switcher): resume still reads like the old career; unclear what skills the new field values; struggles to tell a switch narrative.
- **Persona C — International Ivy** (stretch): English polish, visa-aware filtering, cultural interview norms.

---

## 3. Value Proposition

> **"Upload your resume, tell us your goal, and chat with an AI that actually knows your career — from first draft to first offer."**

| Pain | Our Answer |
|---|---|
| Generic AI lacks context | Onboarding captures role / field / goal; chatbot uses it on every turn |
| No place to ask follow-up career questions | Persistent chat interface with resume context |
| Resume buried in folders | Upload → stored on profile → AI can read it |
| Settings scattered | One **Personal Settings** hub for profile, career goals, and security |

---

## 4. Scope & MVP

### 4.1 MVP — In Scope
1. **Public Landing Page**.
2. **Register** — create account with email + password.
3. **Login** — email + password sign-in.
4. **Forgot / Reset Password** — email → 6-digit code → new password.
5. **Onboarding wizard** — 3 steps: Welcome → Basic Info (Role / Field / Goal) → Finish.
6. **Dashboard (首屏)** — sidebar with resume upload + main AI chat panel.
7. **Personal Settings** — Basic Info, Career & Learning, Account & Security.

### 4.2 Out of Scope (deferred)
- Social login (Google / GitHub).
- Email verification on signup (gated by a checkbox/honor-system for MVP).
- Resume builder UI (only upload + AI reading in MVP).
- Mock interview module, Job Insight, Learning Hub.
- Credits / billing.
- Mobile app (responsive web only).
- Multi-language (English only).

---

## 5. Key Features (Product-level Modules)

| Module | Status | Notes |
|---|---|---|
| Landing | Shipping | Marketing + lead capture |
| Auth (Register / Login / Forgot) | Shipping | Email + password |
| Onboarding | Shipping | 3-step wizard |
| Dashboard + AI Chat | Shipping | Resume upload + chatbot |
| Personal Settings | Shipping | 3 tabs |
| Resume Builder | Deferred | Phase 3 |
| Mock Interview | Deferred | Phase 4 |
| Job Insight / Learning Hub | Deferred | Phase 5 |
| Credits System | Deferred | Phase 6 |

---

## 6. Functional Requirements

### 6.1 Landing Page (FR-LP)
- **FR-LP-01:** Navbar displays logo + nav links (`Features`, `How It Works`, `Watch Demo`, `Testimonials`, `Contact`) + right-aligned CTAs `Login` and `Start for Free` on screens ≥ 768px.
- **FR-LP-02:** Navbar is sticky on scroll; active section's link is highlighted.
- **FR-LP-03:** Below 768px, nav collapses into a hamburger menu with focus trap and Esc-to-close.
- **FR-LP-04:** Hero section displays headline "Your AI Career Practice Partner," subheadline, and two CTAs.
- **FR-LP-05:** Primary CTA `Start for Free` routes to `/register`; secondary CTA `Watch Demo` scrolls to Demo section.
- **FR-LP-06:** Page includes Problem Statement, Features (2×2 grid), Demo, Trust strip, Testimonials, Contact, Final CTA banner, Footer.
- **FR-LP-07:** Contact form submits to backend with success/error states.
- **FR-LP-08:** Analytics fire `nav_cta_click`, `hero_primary_cta_click`, `final_cta_click`, `lead_form_submit`.
- **FR-LP-09:** SEO: `<title>`, meta description, OG image, sitemap, robots.txt.
- **FR-LP-10:** All images optimized (`<150KB`, WebP/AVIF where supported).
- **FR-LP-11:** Final CTA banner (blue/purple gradient) displays `Start for Free` button routing to `/register`.

### 6.2 Register (FR-REG)
- **FR-REG-01:** Form fields — `Name`, `Email`, `Password`. All required.
- **FR-REG-02:** Email must match RFC-5322 format; password ≥ 8 chars with letters + numbers.
- **FR-REG-03:** Inline focus state highlights the active field.
- **FR-REG-04:** Inline error state shows red border + helper text for invalid inputs.
- **FR-REG-05:** On success → show "Registration successful! Logging you in…" confirmation, then auto-route to `/onboarding`.
- **FR-REG-06:** On duplicate email → modal "Email already registered, please log in instead" with `Go to Login` button.
- **FR-REG-07:** Link to `/login` for users with existing accounts.

### 6.3 Login (FR-LOG)
- **FR-LOG-01:** Form fields — `Email`, `Password`, optional `Remember me` checkbox.
- **FR-LOG-02:** Submit returns JWT/session cookie; success state shows "Login successful! Redirecting…" then routes to `/dashboard` (or `/onboarding` if not yet completed).
- **FR-LOG-03:** Wrong credentials → red banner "Incorrect email or password."
- **FR-LOG-04:** Network error → toast "Network error, please try again."
- **FR-LOG-05:** "Forgot password?" link routes to `/forgot-password`.

### 6.4 Forgot / Reset Password (FR-FP)
- **FR-FP-01:** Step 1 — enter email → backend sends 6-digit code with 10-min expiry.
- **FR-FP-02:** Step 2 — 6-digit code input with auto-advance + `Click to resend` (60s cooldown).
- **FR-FP-03:** Step 3 — `Password` + `Confirm Password`; client-side rule: ≥ 8 chars, letters + numbers, must differ from previous password.
- **FR-FP-04:** Mismatched passwords → inline red banner "Passwords don't match" + red borders on both fields.
- **FR-FP-05:** Success → check-mark screen "Reset password successful!" with `Go to login` button.
- **FR-FP-06:** Every step shows the CareerMate logo top-left and a `Back` button top-right.

### 6.5 Onboarding (FR-ONB)
- **FR-ONB-01:** 3-step wizard with left-side step indicator (Welcome / Basic Information / Finish).
- **FR-ONB-02:** Step 1 — Welcome screen with `Start Setup` CTA.
- **FR-ONB-03:** Step 2 — `Your Role`, `Your Field`, `Your Goal` dropdowns. All required to enable `Next`.
- **FR-ONB-04:** `Back` returns to previous step without losing data.
- **FR-ONB-05:** Step 3 — "Setup Complete!" screen with `Go to Dashboard` CTA.
- **FR-ONB-06:** Onboarding answers are persisted to the user profile and accessible via Settings → Career & Learning.
- **FR-ONB-07:** Users who close the tab mid-onboarding land back at the last completed step on next login.

### 6.6 Dashboard / 首屏 (FR-DASH)
- **FR-DASH-01:** Top bar — logo (left), user-email dropdown (right) with `Personal Settings` and `Logout`.
- **FR-DASH-02:** Left sidebar — `My Resume` section with `Upload Resume` button.
- **FR-DASH-03:** Resume upload accepts `.pdf` only, max 5MB. Out-of-spec → error state "The file is too large. Please compress it before uploading" with `Support only PDF file` helper.
- **FR-DASH-04:** Successful upload shows file name + filetype tag + a re-upload affordance.
- **FR-DASH-05:** Main panel — greeting "Hi, {firstName} 👋" + subline "I'm here to help with your resume, interviews, and more. Just ask anything."
- **FR-DASH-06:** Chat input pinned to bottom; supports Enter to send, Shift+Enter for new line.
- **FR-DASH-07:** Sent message renders right-aligned bubble; AI reply renders left-aligned with the CareerMate avatar and a typing indicator while streaming.
- **FR-DASH-08:** If a resume is uploaded, AI replies are grounded with resume context (system prompt receives parsed resume text).
- **FR-DASH-09:** Conversation persists per session and is restored on reload.

### 6.7 Personal Settings (FR-SET)
- **FR-SET-01:** Left sidebar tabs — `Basic Info`, `Career & Learning`, `Account & Security`.
- **FR-SET-02:** **Basic Info** — avatar upload, display name, email (read-only), and a `Save changes` button.
- **FR-SET-03:** **Career & Learning** — same Role / Field / Goal fields as onboarding; saving updates the profile used by the chatbot.
- **FR-SET-04:** **Account & Security** — `Login Email`, `Change Password` (Current / New / Confirm).
- **FR-SET-05:** Mismatched new passwords → red banner + red borders.
- **FR-SET-06:** Successful save shows toast top-right "Basic info updated successfully."
- **FR-SET-07:** Failed save shows red toast "Failed to update, please try again."
- **FR-SET-08:** Logout button (top-right user menu) clears session and routes to `/login`.

---

## 7. Non-functional Requirements

1. **Performance:** Logged-in pages first interactive < 2s on 4G; chat reply streaming starts within 1.5s.
2. **Responsive:** All 7 screens verified at 320 / 375 / 768 / 1024 / 1440 px.
3. **Accessibility:** WCAG AA contrast; keyboard nav on all forms; focus ring visible; password fields have `aria-invalid` on error.
4. **Security:**
   - Passwords hashed with bcrypt/argon2.
   - JWT or httpOnly session cookies; CSRF protection on state-changing endpoints.
   - Rate-limit auth endpoints (login, register, forgot-password code generation).
   - Resume files stored encrypted at rest; signed URLs for download.
5. **Privacy:** GDPR-aligned — user can delete account and all resumes via Settings (post-MVP, currently support@ ticket).
6. **Reliability:** 99.5% uptime; auth & chat endpoints monitored.
7. **SEO:** Public pages (`/`, `/login`, `/register`) indexable; logged-in pages `noindex`.
8. **Observability:** Front-end errors → Sentry; key events (signup, onboarding-complete, first-chat) → analytics.

---

## 8. Milestones

### Sprint 1 (Week 1–2) — "Landing + Auth Skeleton"
- Landing page MVP (Nav + Hero).
- Register + Login screens with happy path + error states.
- Backend: user table, password hashing, session/JWT.
- **DoD:** A new user can register and reach an empty `/dashboard` placeholder.

### Sprint 2 (Week 3–4) — "Onboarding + Forgot Password"
- Onboarding 3-step wizard with persistence.
- Forgot/Reset password flow (4 steps).
- Backend: email service (transactional code), profile fields.
- **DoD:** New user completes onboarding → profile persists; user can reset a forgotten password end-to-end.

### Sprint 3 (Week 5–6) — "Dashboard + AI Chat MVP"
- Dashboard layout (sidebar + greeting + chat input).
- Resume upload (PDF, ≤5MB, parsed to text).
- AI chat with streaming + resume-context system prompt.
- **DoD:** User can upload resume, ask "Review my resume," and receive a grounded answer.

### Sprint 4 (Week 7–8) — "Settings + Polish + Tracking"
- Personal Settings (3 tabs) with save toasts and password change.
- Landing page remaining sections (Features, Testimonials, CTA, Footer).
- Analytics events, Sentry, SEO pass, accessibility audit.
- **DoD:** All FRs & NFRs met; production launch candidate.

---

## 9. Risks & Open Questions

| Risk / Question | Owner | Mitigation / Decision Needed By |
|---|---|---|
| AI provider choice (Claude vs OpenAI) for chat | Eng lead | Sprint 3 day 1 — affects streaming + cost model |
| Resume parsing library (pdf-parse vs cloud OCR) | Eng | Sprint 3 day 2 |
| Email transactional service (SES vs Resend vs Postmark) | Eng | Sprint 2 day 1 |
| File storage (S3 vs Supabase Storage) | Eng | Sprint 3 day 1 |
| Whether email verification is required pre-onboarding | PM | Before Sprint 1 — currently deferred |
| Avatar upload — host on S3 or generate from initials | PM | Before Sprint 4 |
| Chat history retention policy & privacy disclosure | PM + Legal | Before Sprint 3 |

---

## 10. Success Metrics

- **Activation:** % of registered users who complete onboarding ≥ 70%.
- **Engagement:** % of onboarded users who send ≥ 1 chat message in 7 days ≥ 50%.
- **Resume adoption:** % of active users with at least one resume uploaded ≥ 40%.
- **Retention:** D7 active-user retention ≥ 25%.
- **Quality:** Zero P0 bugs in production for 2 weeks post-launch; Lighthouse a11y ≥ 90 on all pages.

---

## 11. Appendix — Screen × State Matrix

| Screen | Key States Covered |
|---|---|
| Landing | Default, mobile, CTA click |
| Register | Default, focus, validation error, success, duplicate-email failure |
| Login | Default, validation error, success, network error |
| Forgot Password | Email → Code → New password → Mismatch error → Success |
| Onboarding | Welcome, Basic Info, Setup Complete |
| Dashboard | Empty, resume uploaded, uploading, upload error, chat reply |
| Personal Settings | Basic Info, Career & Learning, Account & Security, password mismatch, success toast |

---

*End of PRD v1.0. Feeds the Sprint 1–4 plan and a unified backlog covering Landing, Auth, Onboarding, Dashboard/Chat, and Settings.*
