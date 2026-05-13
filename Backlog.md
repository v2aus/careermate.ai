# CareerMate AI — Product Backlog v1.0

**Source PRD:** [PRD.md](./PRD.md) v1.0
**Date:** 2026-05-13
**Estimation:** Fibonacci story points (1, 2, 3, 5, 8) — 1 ≈ trivial, 8 ≈ multi-day
**Priority:** P0 = must-have for MVP, P1 = important, P2 = nice-to-have / polish

---

## Epic Overview

| Epic | Module | Stories | Points | Sprint |
|---|---|---|---|---|
| E1 | Landing Page | 6 | 21 | 1, 4 |
| E2 | Register | 3 | 8 | 1 |
| E3 | Login | 3 | 7 | 1 |
| E4 | Forgot / Reset Password | 4 | 13 | 2 |
| E5 | Onboarding | 3 | 8 | 2 |
| E6 | Dashboard + AI Chat | 5 | 21 | 3 |
| E7 | Personal Settings | 4 | 12 | 4 |
| E8 | Cross-cutting (analytics, SEO, a11y) | 3 | 8 | 4 |
| **Total** | | **31** | **98** | |

---

## Epic 1 — Landing Page (E1)

### LP-1 — Navbar with Anchor Links (P0) — 3 pts
**User Story:** As a visitor, I want a sticky navbar with section links and a primary CTA, so that I can navigate the page and start signup easily.
**AC:**
- Logo (left) + 5 nav links (`Features`, `How It Works`, `Watch Demo`, `Testimonials`, `Contact`) + right-aligned CTAs `Login` and `Start for Free` on ≥ 768px.
- Sticky on scroll; active section is highlighted while scrolling.
- Clicking a link smooth-scrolls to its anchor.
- `Login` routes to `/login`; `Start for Free` routes to `/register`.
**DoD:** Component built; keyboard-navigable; Lighthouse a11y ≥ 90 on the page; merged + deployed to staging.
**Tasks:** layout shell · link list · sticky + scroll-shadow · IntersectionObserver for active state · CTA wiring · a11y pass.

### LP-2 — Mobile Hamburger Menu (P1) — 5 pts
**User Story:** As a mobile visitor, I want a hamburger menu, so that navigation is usable on small screens.
**AC:**
- Below 768px, links collapse into a hamburger icon.
- Tapping opens a drawer with all links + CTA.
- Esc closes; focus traps inside while open; body scroll locked.
- Respects `prefers-reduced-motion`.
**DoD:** Verified at 320 / 375 / 414 / 768px on iOS Safari + Android Chrome.

### LP-3 — Hero Section (P0) — 3 pts
**User Story:** As a visitor, I want a clear hero with headline + CTAs, so that I understand the value prop above the fold.
**AC:**
- Headline "Your AI Career Practice Partner" + subheadline.
- Primary `Start for Free` → `/register`; secondary `Watch Demo` → scroll to Demo section.
- Mascot illustration + floating cards render; image < 150KB WebP/AVIF.
**DoD:** LCP < 2.5s on 4G; matches mockup at 1440px.

### LP-4 — Mid-page Content Sections (P1) — 5 pts
**User Story:** As a visitor, I want to see problem framing, features, testimonials, and tech trust, so that I'm convinced before signing up.
**AC:**
- Problem section ("Still Struggling…") with 3 pain points + highlight card.
- Features grid 2×2 with reusable `FeatureCard`.
- Trust strip ("Built with the Power of AI Engineering").
- Testimonials with 2 cards.
**DoD:** Single reusable `FeatureCard` and `TestimonialCard` shared with future pages.

### LP-5 — Contact Form + Final CTA + Footer (P1) — 3 pts
**User Story:** As a visitor, I want a contact form, final CTA banner, and footer, so that I can reach out or convert before leaving.
**AC:**
- Contact form (name, email, message) with success + error states; submits to backend.
- Final blue/purple gradient CTA banner with `Start for Free` button.
- Footer with logo + link columns + copyright.
**DoD:** Form rate-limited; emails delivered to support inbox.

### LP-6 — Product Demo + Hero Polish (P2) — 2 pts
**User Story:** As a visitor, I want to preview the chatbot experience inline, so that I know what I'm signing up for.
**AC:** Chat-style mockup section with 2–3 demo bubbles; entry animations respect `prefers-reduced-motion`.
**DoD:** No CLS introduced; mobile-friendly.

---

## Epic 2 — Register (E2)

### REG-1 — Registration Happy Path (P0) — 3 pts
**User Story:** As a new visitor, I want to create an account with name, email, password, so that I can use CareerMate AI.
**AC:**
- Form: `Name`, `Email`, `Password`; all required.
- Email RFC-5322; password ≥ 8 chars with letters + numbers.
- Submit → backend creates user, returns session, shows "Registration successful! Logging you in…", auto-routes to `/onboarding`.
- Link to `/login` for existing users.
**DoD:** Passwords hashed with bcrypt/argon2; endpoint rate-limited; happy path E2E test passes.

### REG-2 — Focus + Inline Validation States (P0) — 2 pts
**User Story:** As a new user, I want clear focus and validation feedback, so that I can fix input errors immediately.
**AC:**
- Focus state highlights the active field (matches mockup).
- Invalid fields show red border + helper text on blur and on submit.
- `Submit` button disabled until form is structurally valid.
**DoD:** `aria-invalid` set on errored fields; keyboard navigation verified.

### REG-3 — Duplicate Email Failure (P0) — 3 pts
**User Story:** As a returning user who forgot they had an account, I want a clear message that the email exists, so that I can log in instead.
**AC:**
- Backend returns 409 on duplicate email.
- Frontend shows modal "Email already registered, please log in instead" with `Go to Login` button.
- Modal is dismissable; focus returns to email field on close.
**DoD:** Modal a11y compliant (focus trap, Esc close, `aria-modal`).

---

## Epic 3 — Login (E3)

### LOG-1 — Login Happy Path (P0) — 2 pts
**User Story:** As a returning user, I want to log in with email + password, so that I can access my dashboard.
**AC:**
- Form: `Email`, `Password`, optional `Remember me`.
- Success: shows "Login successful! Redirecting…" then routes to `/dashboard` (or `/onboarding` if profile incomplete).
- "Forgot password?" link → `/forgot-password`.
**DoD:** Session cookie httpOnly + Secure; JWT signed; route guard enforces auth.

### LOG-2 — Wrong Credentials (P0) — 2 pts
**User Story:** As a user typing the wrong password, I want a clear error, so that I can try again.
**AC:** Red banner "Incorrect email or password." appears above the form; both fields gain red borders; password is cleared.
**DoD:** No info leak about which field is wrong; rate-limit applied per-IP.

### LOG-3 — Network Error State (P1) — 3 pts
**User Story:** As a user with a flaky connection, I want a clear toast on network failure, so that I know to retry.
**AC:** Toast "Network error, please try again." appears top-right; auto-dismisses after 5s; submit button re-enabled.
**DoD:** Retry preserves form input; no duplicate submissions.

---

## Epic 4 — Forgot / Reset Password (E4)

### FP-1 — Request Reset Email (P0) — 3 pts
**User Story:** As a user who forgot my password, I want to enter my email and receive a code, so that I can begin resetting.
**AC:**
- `Forgot password?` page accepts email + Send.
- Backend issues a 6-digit code (10-min expiry) and emails it.
- Response is identical for known/unknown emails (anti-enumeration).
**DoD:** Email service configured (Resend/SES/Postmark); rate-limit ≤ 3 codes per email per hour.

### FP-2 — Code Verification (P0) — 3 pts
**User Story:** As a user, I want to enter the 6-digit code with auto-advance and resend, so that verification is fast.
**AC:**
- 6-cell input with auto-advance on keystroke and paste support.
- `Click to resend` with 60s cooldown.
- Invalid code → inline error; lockout after 5 wrong attempts.
**DoD:** Code stored hashed server-side; constant-time comparison.

### FP-3 — Set New Password + Mismatch Error (P0) — 3 pts
**User Story:** As a user, I want to set a new password and see immediate feedback on mismatches, so that I don't get locked out by typos.
**AC:**
- `Password` + `Confirm Password` fields; rule: ≥ 8 chars, letters + numbers, different from previous.
- Mismatch → red banner "Passwords don't match" + red borders.
- On success → check-mark screen "Reset password successful!" with `Go to login`.
**DoD:** Previous-password check enforced server-side; session invalidated everywhere on reset.

### FP-4 — Layout Shell for Reset Flow (P1) — 2 pts
**User Story:** As a user, I want consistent header/back navigation across all reset steps, so that I can recover if I lose my place.
**AC:** Every step shows logo top-left + `Back` button top-right; `Back` returns to the previous step without losing state.
**DoD:** Route history works on browser Back; refresh on step 3 returns user to step 1.

---

## Epic 5 — Onboarding (E5)

### ONB-1 — Welcome Step + Wizard Shell (P0) — 2 pts
**User Story:** As a newly registered user, I want a welcome screen with a clear start CTA, so that I'm guided into setup.
**AC:**
- Left sidebar shows 3 steps (Welcome / Basic Information / Finish) with the current step highlighted.
- `Start Setup` CTA advances to step 2.
**DoD:** Wizard state managed via URL (`/onboarding/welcome`, `/basic-info`, `/finish`).

### ONB-2 — Basic Information Capture (P0) — 3 pts
**User Story:** As a new user, I want to tell CareerMate my role, field, and goal, so that the AI can personalize answers.
**AC:**
- 3 required dropdowns: `Your Role`, `Your Field`, `Your Goal`.
- `Next` disabled until all 3 are set; `Back` returns to Welcome without data loss.
- Selections persist to the user profile on advance.
**DoD:** Dropdown options sourced from a config file (easy to extend); profile API returns the saved values.

### ONB-3 — Setup Complete + Resume Mid-Flow (P1) — 3 pts
**User Story:** As a user, I want a clear "done" screen and the ability to resume if I close the tab, so that I never get stuck.
**AC:**
- Step 3 shows "Setup Complete!" + `Go to Dashboard`.
- A user who closes the tab during onboarding lands at their last completed step on next login.
- Onboarding-complete flag is set on the user record.
**DoD:** Route guard on `/dashboard` redirects incomplete users back to onboarding.

---

## Epic 6 — Dashboard + AI Chat (E6)

### DASH-1 — Dashboard Shell + User Menu (P0) — 3 pts
**User Story:** As a logged-in user, I want a top bar with my email menu and a sidebar for resume, so that I can orient myself.
**AC:**
- Top bar: logo (left), user-email dropdown (right) with `Personal Settings` + `Logout`.
- Left sidebar: `My Resume` section, `Upload Resume` button.
- Greeting "Hi, {firstName} 👋" + subline in main panel.
**DoD:** Logout clears session + redirects to `/login`; route guard enforces auth.

### DASH-2 — Resume Upload Happy Path (P0) — 5 pts
**User Story:** As a user, I want to upload my resume as PDF, so that the AI can read it.
**AC:**
- Accepts `.pdf` only, max 5MB.
- After upload: shows filename + PDF tag + re-upload affordance.
- File stored encrypted in object storage; signed URLs used for retrieval.
**DoD:** PDF parsed to text and stored alongside metadata; parsing failures logged.

### DASH-3 — Resume Upload Error States (P0) — 2 pts
**User Story:** As a user uploading an oversized or wrong file, I want a clear error, so that I can fix it.
**AC:**
- Over 5MB → "The file is too large. Please compress it before uploading."
- Non-PDF → "Support only PDF file."
- Upload-in-progress → loading state + cancel option.
**DoD:** Errors don't navigate away from current state; retry preserves the upload affordance.

### DASH-4 — AI Chat Core (P0) — 8 pts
**User Story:** As a user, I want to chat with the AI and get streamed answers, so that I can ask career questions naturally.
**AC:**
- Chat input pinned to bottom; Enter sends, Shift+Enter newline.
- Sent message renders as right-aligned bubble; AI reply renders left-aligned with avatar + typing indicator while streaming.
- Conversation persists per session and is restored on reload.
**DoD:** Streaming starts within 1.5s; backend uses chosen LLM provider (decided Sprint 3 day 1); chat history saved to DB.

### DASH-5 — Resume-Grounded Replies (P1) — 3 pts
**User Story:** As a user with a resume uploaded, I want the AI to reference it, so that answers are personalized.
**AC:** When a resume exists, parsed resume text is included in the system prompt; the AI can cite resume content when relevant.
**DoD:** Prompt template documented; token budget guards against oversized resumes (truncate + summarize).

---

## Epic 7 — Personal Settings (E7)

### SET-1 — Settings Shell with Tabs (P0) — 2 pts
**User Story:** As a user, I want a settings page with tabs for Basic Info, Career & Learning, Account & Security, so that I can manage my profile.
**AC:**
- Left sidebar tabs; active tab highlighted; URL reflects tab.
- Reachable from the top-right user menu on Dashboard.
**DoD:** Tabs are deep-linkable (`/settings/basic-info`, etc.).

### SET-2 — Basic Info Tab (P0) — 3 pts
**User Story:** As a user, I want to edit my display name and avatar, so that my profile feels mine.
**AC:**
- Avatar upload (image, ≤2MB); display name; email read-only.
- `Save changes` → success toast "Basic info updated successfully." top-right.
- Failure → red toast "Failed to update, please try again."
**DoD:** Avatar stored in object storage; fallback to initials when missing.

### SET-3 — Career & Learning Tab (P0) — 2 pts
**User Story:** As a user whose goals have changed, I want to update role / field / goal, so that the AI stays relevant.
**AC:** Reuses the same dropdowns as Onboarding; saving updates the profile used by the chatbot system prompt.
**DoD:** Same dropdown component used in Onboarding (no duplication).

### SET-4 — Account & Security / Password Change (P0) — 5 pts
**User Story:** As a user, I want to change my password from settings, so that I can rotate credentials.
**AC:**
- Fields: `Current Password`, `New Password`, `Confirm New Password`.
- Mismatch → red banner + red borders on new + confirm fields.
- Wrong current password → inline error.
- Success → green toast; existing sessions optionally invalidated.
**DoD:** Server validates current password; rate-limit applied; success notification sent via email.

---

## Epic 8 — Cross-Cutting (E8)

### CC-1 — Analytics Events (P1) — 3 pts
**User Story:** As a PM, I want key events tracked, so that I can measure activation and engagement.
**AC:** Events fired — `page_view`, `nav_cta_click`, `register_success`, `onboarding_complete`, `resume_uploaded`, `chat_message_sent`.
**DoD:** Analytics tool chosen (GA4 / PostHog), wired, events visible in dashboard.

### CC-2 — SEO + OG (P1) — 2 pts
**User Story:** As a marketer, I want OG previews and proper indexing, so that shared links convert.
**AC:** `<title>`, meta description, OG image, Twitter card; sitemap.xml + robots.txt; logged-in routes `noindex`.
**DoD:** Preview verified on LinkedIn, X, Slack.

### CC-3 — Accessibility + Performance Audit (P1) — 3 pts
**User Story:** As a user with a disability, I want the product to be usable with keyboard + screen reader, so that I'm not excluded.
**AC:** Lighthouse a11y ≥ 90 on all 7 screens; Performance ≥ 90 on mobile for public pages; `prefers-reduced-motion` respected.
**DoD:** Audit report attached to PR; P0 issues fixed before launch.

---

## Sprint Plan

### Sprint 1 (Week 1–2) — "Landing + Auth Skeleton" — 18 pts
- LP-1 (3), LP-3 (3)
- REG-1 (3), REG-2 (2), REG-3 (3)
- LOG-1 (2), LOG-2 (2)

### Sprint 2 (Week 3–4) — "Onboarding + Password Recovery" — 19 pts
- ONB-1 (2), ONB-2 (3), ONB-3 (3)
- FP-1 (3), FP-2 (3), FP-3 (3), FP-4 (2)

### Sprint 3 (Week 5–6) — "Dashboard + AI Chat MVP" — 21 pts
- DASH-1 (3), DASH-2 (5), DASH-3 (2), DASH-4 (8), DASH-5 (3)

### Sprint 4 (Week 7–8) — "Settings + Landing Polish + Launch" — 30 pts
- SET-1 (2), SET-2 (3), SET-3 (2), SET-4 (5)
- LP-2 (5), LP-4 (5), LP-5 (3), LP-6 (2)
- LOG-3 (3), CC-1 (3), CC-2 (2), CC-3 (3)

---

## Definition of Ready (DoR) — applies to all stories
A story is *ready to start* when:
1. Acceptance Criteria are written and reviewed.
2. Designs (or mockup references) are linked.
3. External dependencies (API keys, services) are decided.
4. Estimate is set by the team (not just the author).
5. Story is in the current or next sprint.

## Definition of Done (DoD) — applies to all stories
A story is *done* when:
1. Code merged to `main` via reviewed PR.
2. Unit / integration tests added where applicable; CI green.
3. Deployed to staging and verified against AC.
4. Accessibility checked (keyboard nav, focus rings, contrast).
5. Telemetry / analytics events wired if specified.
6. No new P0 / P1 bugs introduced.

---

*End of Backlog v1.0 — derived from PRD v1.0. Update sprint assignments after each planning ceremony.*
