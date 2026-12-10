---
name: webdev
description: Universal all-in-one web design, motion engineering, 3D, application security, and browser QA skill for building studio-grade, production-hardened websites and web apps without generic AI templates. Combines art direction, anti-slop design planning, industry-fit UI/UX rules, 19 steering/review/security commands, GSAP scroll choreography, Emil Kowalski UI motion craft, modern Three.js 3D standards, ThreeUI/Meng To effects, a 30-vulnerability security audit and hardening gate, and desktop/mobile browser self-checks. Use whenever the user invokes /webdev or $webdev, or asks to design, build, redesign, animate, critique, audit, polish, or security-harden any website, landing page, full-stack web app, or frontend UI.
license: MIT
metadata:
  author: Its2Pawan
  version: 2.0.0
  repository: https://github.com/Its2Pawan/webdev-skill
  compatibility: Universal Agent Skills Standard (Claude Code, Cursor, Codex, Windsurf, GitHub Copilot, Gemini CLI, Cline, Roo Code, OpenCode, Antigravity, Lovable, Bolt.new, Replit)
---

# Webdev - Universal Studio-Grade Website Builder & Security Skill

Transform any AI coding agent into a Senior Design Lead, Motion Engineer, Application Security Architect, and Frontend QA Engineer. This single unified skill replaces generic AI templates and insecure vibe-coded builds with deliberate art direction, crisp interface physics, modern 3D standards, 30-point security hardening, and mandatory desktop/mobile browser verification.

Core operating order: **Brief first. Reference second. Design plan third. Build fourth. Security & browser-check fifth.**
Build fast. Build smart. Build secure.

## When to Use This Skill

- Building a new landing page, brand website, portfolio, SaaS marketing site, e-commerce store, or full-stack web app from scratch.
- Redesigning an existing page that looks generic, crowded, or broken on mobile.
- Adding scroll choreography, micro-interactions, GSAP timelines, or Three.js 3D hero elements.
- Critiquing, auditing, polishing, or security-hardening any web application before production deployment.
- Running a 30-point defensive security audit on an authorized codebase (MERN, Next.js, React, Node.js, Python/Django/Flask, Firebase, Supabase, PostgreSQL, MongoDB).
- Preparing a website for client handoff or static/cloud deployment (GitHub Pages, Netlify, Vercel).

Skip this skill for non-web CLI utilities or unrelated data scripts unless the task involves web UI, frontend motion, APIs, auth, payments, or web security.

---

## Phase 0: Brief Intake & Reference Site Protocol

Before planning or coding, extract or confirm these seven inputs from the user's request. If critical brand facts are missing, ask concise questions or proceed with clearly labeled placeholders (never invent fake business facts):

1. **Brand, Category & Location**: Exact brand name, what it does, and city/region.
2. **Target Audience**: Who the page is for in one concrete line.
3. **Single Primary Action**: One clear CTA goal (e.g., Order, Book a Call, WhatsApp Us, Check Dates, Join Waitlist).
4. **One True Differentiator**: One real, specific fact only this brand owns (e.g., "roasted every Tuesday", "every saree carries the weaver's name", "fixed price told before work starts"). Anchor the visual concept around this fact.
5. **Real Content Inventory**: Real photos, real prices, real timings, and real customer reviews.
6. **Reference Site (Optional)**: URL and/or screenshots of 1 site (or at most 2: one for layout, one for motion) plus 2-3 notes on what the user likes.
7. **Target Stack**: Single self-contained `index.html` (default for fast static landing pages) OR Next.js/React/full-stack project (required for multi-page apps, backends, payments, auth, or `@designcodeio/threeui` React components).

### Real Content Integrity Rules

- **Never fabricate reviews or testimonials**: Paste real user-provided reviews only, or omit the reviews section entirely.
- **Never invent fake prices, phone numbers, or addresses silently**: Use explicit, impossible-to-miss placeholders such as `[PLACEHOLDER: WhatsApp Number]` or `[PLACEHOLDER: Price]` and list every remaining placeholder at handoff.
- **Real photos beat visual effects**: Prioritize user-provided photography or licensed/open-archive photographic stand-ins over decorative gradients or abstract blobs.

### Reference Site Handoff Protocol

When the user provides a reference URL or screenshot:

- Borrow **layout rhythm, whitespace ratio, type scale, and pacing ONLY**.
- Never copy the reference site's copywriting, logo, brand photos, or exact color palette.
- Before writing code, output a **5-line diff**: what structural/pacing cues you will borrow, and what you will do differently for this brand.

---

## Phase 1: Art Direction & Mandatory Design Plan Gate

Synthesizes principles from Anthropic `frontend-design`, `design-taste-frontend`, and `ui-ux-pro-max`.

**Hard Rule: Never jump straight into code.** Present a compact Design Plan first and wait for the user's OK (unless the user explicitly instructed "skip approval and build directly"). A revision in the plan costs one message; a revision after building costs a full rebuild.

### Required Design Plan Format

Present these 6 items clearly before writing code:

1. **The Visual Idea**: One sentence tying the layout and visual motif directly to the brand's differentiator and subject matter.
2. **Color System (4 to 6 Named Hex Values)**:
   - Surface / Background hex
   - Primary Ink / Text hex (must meet WCAG >= 4.5:1 contrast against surface)
   - Secondary / Muted Ink hex
   - Structural / Brand Accent hex
   - Single Signal / CTA Accent hex (reserved strictly for the primary action and key focal dots)
3. **Typography System (1 to 2 Families)**:
   - Display / Headline typeface and its job
   - Body / UI typeface and its job
   - Regional or script-matched typography when the brand has cultural/regional identity (e.g., Indic Google Fonts like Anek, Tiro, Noto Serif/Sans paired cleanly with Latin).
   - Keep reading lines under 80 characters (`max-width: 65ch` to `75ch`).
4. **Section Flow & First-Screen Sketch**:
   - Concrete description of what appears above the fold on desktop (1440px) and mobile (390px).
   - One focused message per screen, equal left/right container edges, generous breathing room.
5. **The One Thing to Remember**: The single visual or interactive moment a visitor remembers after closing the tab.
6. **Anti-Slop Self-Critique (Mandatory)**: Explicitly state which part of your own first instinct was the "safe default" you would give any brand, and explain how you replaced it with a brand-specific choice.

### The 6 AI-Slop Defaults to Reject (Unless Explicitly Requested)

1. **Purple/Pink/Indigo Gradients**: Never default to glowing purple gradients on dark or white pages, especially for finance, healthcare, legal, local businesses, or heritage brands.
2. **The "Tasteful Stock" Cliché**: Avoid defaulting to warm cream paper + dark brown/charcoal + serif headline with one italic/colored accent word + terracotta (`#D97757`) button for every craft/coffee/studio brand.
3. **Acid-Green on Near-Black**: Avoid defaulting to `#0A0A0A` + `#00FF66` neon hacker aesthetics unless the brief specifically calls for it.
4. **Identical 3-Card SaaS Grids**: Do not dump three identical rounded cards with matching icons and soft drop shadows on every page.
5. **Template Chrome**: Eliminate tracked-out ALL-CAPS eyebrows above every heading, middle-dot metadata strings, arrows on every link, and decorative pill badges nobody asked for.
6. **Industry Mismatch**: Match visual register to the domain (a dental clinic or CA firm needs calm trust and clarity, not cyber-glass shaders; a heritage haveli needs tactile editorial pacing, not a startup dashboard).

---

## Phase 2: Architecture, Layout & UI Craft Rules

### Stack Selection Rule

- **Default (Single-File HTML)**: Build a clean, self-contained `index.html` (semantic HTML5, modern CSS custom properties, progressive JS) when the user wants a fast landing page that opens locally and deploys anywhere for free.
- **Framework Mode (Next.js / React / Tailwind / Full-Stack)**: Use Next.js, React, or a full-stack framework when the user asks for multiple pages, authentication, payments, databases, or `@designcodeio/threeui` components. If a user asks to add a React-only component to a plain HTML site, inform them and confirm before migrating the project.

### UI & Accessibility Quality Floor (Always On, Never Announced)

- **Responsive Reflow**: Essential text must reflow cleanly at 390px width, 200% browser zoom, and user text-scaling without horizontal overflow or clipping. Long URLs and tokens must wrap safely (`overflow-wrap: anywhere`).
- **Balanced Headings**: Use `text-wrap: balance` on display headlines as progressive enhancement while ensuring natural wrapping still reads cleanly.
- **Chips, Tags & Badges**: Wrap chip collections cleanly or provide an accessible `+n` disclosure. Never convey badge meaning by color alone; use text labels or icons plus visible keyboard focus states.
- **Copywriting as Design**: Name controls in user language ("Save changes", "Book free demo", "Message on WhatsApp"), never internal jargon ("Submit webhook payload"). Error messages explain what went wrong and how to fix it, without apologizing or leaking stack traces.
- **Restraint Rule**: Spend boldness in one intentional place. Before finishing, remove one unnecessary decoration from every crowded section.

---

## Phase 3: Motion Engineering, GSAP & 3D Standards

Synthesizes `emilkowalski/skills`, `greensock/gsap-skills`, `CloudAI-X/threejs-skills`, `MengTo/threeui`, and `MengTo/Skills`.

### Emil Kowalski's 10 Non-Negotiable UI Motion Standards

Measure every CSS transition, keyframe, and JS animation against these 10 rules:

1. **Justified Motion**: Every animation must answer "why does this move?" (spatial continuity, state feedback, or explanation). Decorative motion on frequent UI elements is a defect.
2. **Frequency-Appropriate**:
   - Keyboard-initiated or 100+/day actions: **no animation (0ms)**.
   - Repeated daily controls: **subtle/fast**.
   - Occasional transitions: **standard**.
   - Rare / hero / first-load moments: **delight allowed**.
3. **Responsive Easing**: Entering and exiting UI elements MUST use `ease-out` with a strong custom `cubic-bezier` (for example, `cubic-bezier(0.22, 1, 0.36, 1)` or `cubic-bezier(0.16, 1, 0.3, 1)`). **Never use `ease-in` on UI enter animations** because it delays the moment the user is watching. (Exception: toast notifications may use `400ms ease`.)
4. **Sub-300ms UI Budget**: Standard UI micro-interactions (buttons, menus, tabs, tooltips, toggles) stay **under 300ms** (typically `150ms` to `240ms`). Modals, drawers, sheets, and toasts are documented exceptions.
5. **Origin & Physical Correctness**: Popovers, dropdowns, and tooltips must scale from their trigger (`transform-origin` aligned to trigger), starting at `scale(0.92)` to `scale(0.97)` plus `opacity: 0`. **Never animate UI surfaces from `scale(0)`.** (Centered modals are exempt from trigger origin.)
6. **Interruptibility**: Rapidly triggered or gesture-driven interactions (toggles, tabs, drags, toasts) must be interruptible using retargetable CSS transitions or springs, not rigid keyframes that snap back to zero.
7. **GPU-Only Properties**: Animate `transform` and `opacity` only. Never animate `width`, `height`, `top`, `left`, `margin`, or `padding` (documented exceptions: `clip-path` reveals and measured accordion height).
8. **Accessibility & Device Gating**:
   - Always honor `@media (prefers-reduced-motion: reduce)`: remove spatial travel/parallax/spin, keeping gentle opacity or color transitions so the page remains 100% readable and complete.
   - Gate hover animations behind `@media (hover: hover) and (pointer: fine)` so touch devices never get stuck hover states.
9. **Asymmetric Enter/Exit**: Deliberate user actions (press, hold, destructive confirm) animate with controlled weight; system responses and exits snap crisply.
10. **Cohesion**: Match motion energy to brand personality (playful consumer brands can use subtle springiness; financial/medical/enterprise tools stay crisp). When unsure whether an animation helps, delete it.

### GSAP Official Best Practices (100% Free Including All Plugins)

- All GSAP plugins (`ScrollTrigger`, `SplitText`, `Flip`, `MorphSVG`, `Observer`, `DrawSVG`) are free for personal and commercial use via the public `gsap` package or CDN.
- Register plugins explicitly (`gsap.registerPlugin(ScrollTrigger, SplitText)`).
- Use `gsap.timeline()` for coordinated hero load choreography so elements arrive as one musical phrase, not chaotic independent fade-ups.
- Use `ScrollTrigger` only where scroll-linked storytelling clarifies hierarchy (e.g., word-by-word reveal of a key statement, 2-3 subtle parallax depth layers in the hero, or a pinned narrative band).
- Use `clearProps: "transform"` when CSS needs to reclaim control after an entrance tween.
- In React/Next.js, wrap animations in `gsap.context()` or `@gsap/react` (`useGSAP`) so Strict Mode and route changes clean up cleanly without leaks.

### Three.js Modern API Standards (r186+ / React Three Fiber)

When a brief calls for a 3D hero object, interactive product viewer, or subtle particle canvas:

- **Use Current APIs Only** (never reach for deprecated r150-r160 patterns):
  - Use `HDRLoader` (replaces `RGBELoader`).
  - Use `Timer` (replaces `Clock`).
  - Use `RenderPipeline` (replaces `PostProcessing`).
  - Target WebGL2 (`WebGLRenderer`) or `WebGPURenderer` with TSL for custom node materials. WebGL 1 is removed.
- **HiDPI & Performance**: Cap pixel ratio (`renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))`), dispose geometries/materials/textures on unmount, and pause the animation loop when the canvas is off-screen (`IntersectionObserver` or `document.hidden`).
- **Interaction & Mobile Fallback**: Make a hero 3D object respond smoothly to pointer movement on desktop, gently auto-rotate on touch devices, and provide a clean static fallback image when `prefers-reduced-motion` is enabled or WebGL fails to initialize.
- **Zero Console Errors**: Always inspect the browser console after adding 3D; if the canvas renders black or throws an error, fix lighting, camera frustum, asset paths, or CORS immediately.

### Library & Signature Effects ("Seasoning, Not the Meal")

- **Budget Rule**: Use at most **1 strong signature effect in the first screen** and **1 purposeful effect further down**. Five effects on one page tank frame rates and make the site look like a tech demo.
- **Named Effect Recipes** (inspired by Meng To's Skills & ThreeUI):
  - `staggered-word-reveal`: Hero headline words enter cleanly in sequence on load.
  - `scroll-scrubbed-word-reveal`: One key manifesto or statement reveals word-by-word tied to scroll progress.
  - `masked-reveal`: Editorial text or photography rises cleanly from an `overflow: hidden` mask.
  - `marquee-loop`: Seamless infinite ticker for client logos or craft details (pauses on hover, static wrap under reduced motion).
  - `horizontal-scroll-scenes`: Pinned horizontal gallery for editorial stories (collapses to clean vertical cards on mobile).
  - `hover-particle-dissolve`: Subtle interactive hover dispersion for tech/creative showcases only.
  - `cinematic-scroll-storytelling`: Coordinated chapter transitions for high-craft brand narratives.
- **ThreeUI (`@designcodeio/threeui`)**: Requires React/Next.js. Always restyle imported components to use the project's exact color tokens, typography, and real copy.

---

## Phase 4: Steering, Review & Security Commands

Synthesizes `pbakaus/impeccable`, `emilkowalski/skills`, and the 30-point security audit playbook. When the user invokes `/webdev <command> [target]` (or asks in plain language), execute that focused playbook on the named section or full codebase:

| Command | Action & Focus |
| :--- | :--- |
| `init` | Capture brand context, audience, and design tokens into a short `DESIGN.md` or plan before building. |
| `critique` | Score the page or section on visual hierarchy, originality, clarity, and brand fit; return a ranked list of highest-impact fixes before editing. |
| `audit` | Run a frontend QA sweep: 390px mobile layout, WCAG contrast (>= 4.5:1), keyboard focus, reduced motion, console errors, and Lighthouse performance. |
| `security-audit` | Run the full 6-phase, 30-category defensive security audit across frontend, backend, APIs, database, auth, payments, AI integrations, secrets, and deployment config. |
| `harden` | Implement approved security remediations, HTTP security headers, server-side validations, and non-destructive security regression tests without breaking UI/UX. |
| `polish` | Final pre-launch pass: align spacing axes, refine micro-typography, tighten hover/focus states, and remove leftover visual jitter. |
| `bolder` | Push a timid or safe section toward stronger typographic scale, sharper contrast, and a clearer focal hierarchy. |
| `quieter` | Tone down an overly loud, busy, or flashy section by reducing visual noise, softening contrasts, and increasing whitespace. |
| `distill` | Strip away everything a first-time visitor does not need; give the primary headline and CTA maximum breathing room. |
| `colorize` | Replace flat gray/generic styling with the brand's purposeful 4-6 color system while preserving contrast. |
| `typeset` | Fix font pairing, hierarchy scale, line height, letter spacing, and measure (< 80ch). |
| `layout` | Fix alignment axes, container margins, section pacing, and above-the-fold composition. |
| `animate` | Add restrained, Emil-standard / GSAP motion (max 1 hero moment + 1 scroll moment). |
| `review-animations` | Audit every transition and animation against the 10 Non-Negotiable Motion Standards; flag and fix violations. |
| `remove-animations` | Strip unnecessary, slow, or distracting motion while keeping crisp micro-feedback. |
| `delight` | Add one tasteful, brand-aligned micro-interaction or interactive detail without hurting speed. |
| `overdrive` | Push into high-craft creative coding (Three.js 3D, shaders, spring physics) strictly for creative, tech, or showcase briefs. |
| `extract` | Pull colors, typography, spacing, and radii into clean reusable CSS custom properties or a `DESIGN.md` token sheet. |
| `mobile-native` | Rebuild touch targets (>= 44px), thumb-reachable CTAs, sticky/compact navigation, and clean mobile typography at 390px. |

**Session Efficiency Rule**: Apply one steering verb to one section at a time (e.g., `/webdev bolder the pricing section`). Do not combine conflicting verbs in the same pass.

---

## Phase 5: Application Security Protection & 30-Point Audit Gate

A functional, good-looking application is not automatically secure. Enforce these defensive security controls **by default while writing code** and run the full 30-category audit whenever the user invokes `/webdev security-audit` or prepares any full-stack, auth, payment, upload, or AI-enabled app for production.

### The 30 Mandatory Security Vulnerability Controls

| # | Vulnerability | Potential Risk | Required Protection / Fix |
| :--- | :--- | :--- | :--- |
| 1 | **Broken Access Control** | Unauthorized access to restricted routes or admin features | Enforce server-side authentication and deny-by-default authorization on every route, API, and middleware. |
| 2 | **IDOR / BOLA** | Accessing another user's private records by changing IDs | Validate resource ownership and object-level permissions on every endpoint accepting IDs. |
| 3 | **Exposed API Keys** | Secret keys leaked in frontend bundles or network traffic | Separate public keys from confidential secrets; keep secrets exclusively in backend services and rotate exposed keys. |
| 4 | **Price Manipulation** | Client-controlled prices altering checkout totals | Calculate all product prices, taxes, discounts, and totals strictly from trusted server-side data. |
| 5 | **Negative Quantity Exploit** | Negative or huge quantities corrupting totals/inventory/refunds | Enforce strict server-side positive integer validation, upper bounds, and DB constraints. |
| 6 | **Fake Payment** | Orders marked paid without verified funds | Verify payment status directly with provider APIs on the backend; validate webhook signatures, amounts, currency, order IDs, and idempotency before fulfillment. |
| 7 | **Coupon & Reward Abuse** | Duplicate or concurrent coupon/referral redemptions | Use atomic database transactions, uniqueness constraints, expiry checks, and strict usage caps. |
| 8 | **Privilege Escalation** | Regular users granting themselves admin roles | Assign roles and permissions exclusively via trusted server-side logic; block client modification of privileged fields. |
| 9 | **Authentication & OTP Bypass** | Brute-force or replayed logins, OTPs, and resets | Enforce rate/attempt limits, short OTP TTL, single-use verification, replay protection, and secure session handling. |
| 10 | **Prompt Injection** | Untrusted input hijacking AI tools or leaking data | Treat external/retrieved content as untrusted data; enforce least-privilege AI tool permissions, independent auth, schema validation, and explicit confirmation for sensitive actions. |
| 11 | **Cross-Site Scripting (XSS)** | Malicious JS executing in user browsers | Apply context-aware output encoding, safe DOM APIs (avoid raw `innerHTML`), strict HTML sanitization when needed, and a restrictive Content Security Policy (CSP). |
| 12 | **Malicious File Upload** | Executable or malicious uploads compromising users/servers | Validate magic-byte file signatures, MIME/extension allowlists, file sizes, and sanitized filenames server-side; store in isolated non-executable storage with access controls. |
| 13 | **Environment Variable Exposure** | DB credentials or secrets leaked in Git, logs, or builds | Never commit `.env` files or log secrets; configure secret scanning and immediately rotate any exposed credentials without printing their values. |
| 14 | **SQL / NoSQL Injection** | Untrusted inputs altering database queries | Use parameterized queries or safe ORM bindings strictly; validate input schemas and enforce least-privilege DB accounts. |
| 15 | **JWT Vulnerabilities** | Forged or tampered authentication tokens | Enforce an explicit trusted signing algorithm allowlist (reject `none`); verify signature, `iss`, `aud`, `exp`, and token purpose; rotate refresh tokens. |
| 16 | **Rate Limit Bypass & DoS** | Excessive traffic exhausting server resources | Implement distributed rate limiting, trusted proxy IP config, request body size limits, timeouts, concurrency caps, and patched HTTP/2 infrastructure. |
| 17 | **Row-Level Security (RLS) Bypass** | Flawed DB policies exposing cross-tenant/other-user rows | Enable and audit RLS policies, views, DB functions, storage buckets, and service-role usage; test cross-user and cross-tenant isolation. |
| 18 | **Predictable Security Tokens** | Guessable session IDs, reset links, or OTPs | Use cryptographically secure random generators (`crypto.randomBytes`, `secrets.token_urlsafe`), sufficient entropy, short expiry, hashed storage, and single-use invalidation. |
| 19 | **Cross-Site Request Forgery (CSRF)** | External sites triggering state changes via user cookies | Enforce CSRF tokens, `SameSite=Lax/Strict` cookies, and `Origin`/`Referer` validation; never perform state changes on `GET` requests. |
| 20 | **CORS Misconfiguration** | Untrusted origins reading sensitive API responses | Replace wildcard `*` with an explicit trusted-origin allowlist; restrict allowed methods, headers, and `credentials: true`. |
| 21 | **Server-Side Request Forgery (SSRF)** | User URLs reaching internal services or cloud metadata | Validate URL schemes/hosts against allowlists, block private/loopback/link-local/metadata IP ranges (`169.254.169.254`), and restrict redirects. |
| 22 | **Insecure Session Management** | Session hijacking, fixation, or stale sessions | Set `Secure`, `HttpOnly`, and `SameSite` cookie flags; rotate session IDs on login or privilege change; invalidate server-side on logout. |
| 23 | **OAuth / SSO Vulnerabilities** | Account takeover via broken third-party auth | Validate IdP signatures, `iss`, `aud`, exact `redirect_uri`, `state`, and `nonce`; enforce PKCE and safe account linking. |
| 24 | **Prototype Pollution** | Malicious `__proto__` / `constructor` keys altering runtime logic | Use strict schemas, reject `__proto__`/`constructor`/`prototype` keys in merges, use `Object.create(null)` or `Map`, and patch vulnerable packages. |
| 25 | **Regular Expression DoS (ReDoS)** | Catastrophic backtracking freezing the event loop | Replace nested/ambiguous quantifiers with linear-time bounded regexes and cap input lengths before matching. |
| 26 | **WebSocket Hijacking** | Unauthorized clients joining private real-time channels | Validate `Origin`, authenticate the handshake, authorize per-channel subscriptions and messages, and enforce connection/rate limits. |
| 27 | **Server-Side Template Injection (SSTI)** | User input executed as server template expressions | Pass user input strictly as escaped template data, never concatenated into template source; sandbox/restrict template engines. |
| 28 | **Dependency Vulnerabilities** | Known CVEs in direct or transitive packages | Audit manifests/lockfiles (`npm audit`, `pip-audit`, etc.), upgrade to patched versions, prune unused dependencies, and automate scanning. |
| 29 | **Mass Assignment** | Clients overwriting protected fields (`role`, `balance`, `isPaid`) | Use explicit field allowlists and strict DTO/schema validation on all create/update endpoints. |
| 30 | **Security Misconfiguration** | Exposed debug modes, stack traces, or weak headers | Harden production configs: enforce HTTPS, set security headers (`CSP`, `HSTS`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`), disable debug endpoints, and return generic error messages. |

### 6-Phase Defensive Security Audit Protocol (`/webdev security-audit`)

When auditing an authorized codebase, execute these 6 phases strictly in order:

1. **Phase 1 - Architecture Analysis**: Map the frontend, backend, APIs, database, auth, middleware, payment flows, AI integrations, secrets, dependencies, and trust boundaries.
2. **Phase 2 - Vulnerability Detection**: Evaluate all 30 categories. Document concrete evidence, affected file paths, line numbers, severity (`Critical`, `High`, `Medium`, `Low`), impact, and recommended fix. Mark irrelevant checks `Not Applicable` and unverified checks `Unverified`.
3. **Phase 3 - Remediation Planning**: Present a prioritized remediation plan and **wait for user approval** before modifying code.
4. **Phase 4 - Security Implementation**: Implement approved fixes without unnecessarily altering existing UI, UX, or business logic. Never hardcode secrets or weaken authentication.
5. **Phase 5 - Security Testing**: Add security regression tests and run test suites strictly in an authorized local or staging environment. **Never run destructive tests or load tests against production.**
6. **Phase 6 - Final Security Report**: Deliver a complete report with findings, fixes, modified files, test results, remaining risks, and deployment recommendations.

### Strict Security Audit Guardrails

- **Zero fabrication**: Never invent vulnerabilities or claim untested features are secure.
- **Zero secret leakage**: Never print or expose raw credential values, API keys, or tokens in reports or logs.
- **No unauthorized deployment**: Never deploy changes without explicit user approval.

### Standardized Security Audit Report Format

Report every finding using these 9 fields:

| Field | Required Information |
| :--- | :--- |
| **Vulnerability** | Name of the identified security issue (from categories 1-30) |
| **Severity** | `Critical`, `High`, `Medium`, or `Low` |
| **Affected File** | Exact file path and line number |
| **Description** | Clear technical explanation of the flaw |
| **Evidence** | Exact code snippet or configuration supporting the finding (redacting any secrets) |
| **Impact** | Concrete consequence if exploited |
| **Recommended Fix** | Specific defensive remediation |
| **Test Result** | Verification and regression test outcome |
| **Status** | `Fixed`, `Pending`, `Not Applicable`, or `Unverified` |

### 15-Point Pre-Deployment Security Checklist

Verify all applicable items before shipping to production:

1. All API endpoints enforce server-side authorization.
2. Resource ownership is validated on every object-level endpoint.
3. No confidential API keys or secrets are exposed in frontend or VCS.
4. Prices, quantities, discounts, and payments are verified server-side.
5. Authentication, OTP, and account recovery systems have rate limits and single-use tokens.
6. All user inputs are validated against strict schemas on the backend.
7. Database queries use parameterized statements or safe ORM methods.
8. File uploads validate signatures/types/sizes and use isolated non-executable storage.
9. JWTs and sessions use strict algorithm allowlists, `HttpOnly`/`Secure`/`SameSite` cookies, and rotation.
10. Distributed rate limiting, timeouts, and payload limits are enabled.
11. Database Row-Level Security (RLS) and storage access policies are verified.
12. AI tools and agents enforce least-privilege permissions and prompt-injection guardrails.
13. Direct and transitive dependencies are scanned and patched.
14. Production configurations, HTTPS, CORS, and HTTP security headers are hardened.
15. Security regression tests pass in local or staging environments.

---

## Phase 6: Mandatory Browser Self-Check & Launch QA Gate

**Never hand over an untested page.** Whenever a browser tool, Playwright, Puppeteer, or headless preview is available in the environment, run this verification loop BEFORE presenting the result:

1. **Open the built page in a real browser** (local dev server or file preview).
2. **Capture and visually inspect at two widths**:
   - **Desktop / Laptop**: `1440 x 900`
   - **Mobile**: `390 x 844`
3. **Scroll slowly and fast** from top to bottom to verify zero flickering, zero stuck invisible elements (`opacity: 0` traps), and zero horizontal overflow (`document.documentElement.scrollWidth <= window.innerWidth`).
4. **Check browser console**: Confirm zero JS errors, zero failed image/font loads, and zero WebGL errors.
5. **Verify `prefers-reduced-motion: reduce`**: Emulate reduced motion and confirm every headline, image, and CTA renders immediately and cleanly.
6. **Fix all found defects first** (bounded to 2 repair rounds), then report a concise bullet list of **what you checked and what you fixed**.

If no browser automation tool is available in the current agent runtime, perform a thorough static code audit of responsive breakpoints, contrast math, motion rules, and console safety, and tell the user explicitly that live browser screenshot verification should be run locally.

### Pre-Launch 6-Point Visual Handoff Checklist

Before deployment or client handoff, remind or verify with the user:

1. **Test on a real physical phone** (not just desktop DevTools): check text clipping and thumb reach to the primary CTA.
2. **Read every word**: replace all AI-generated placeholder names, prices, phone numbers, and addresses.
3. **Click every button and link**: verify WhatsApp links (`https://wa.me/<number>`), phone links (`tel:`), mailto links, and form actions.
4. **Scroll slowly, then fast**: confirm nothing jumps, flickers, or stays invisible.
5. **Enable Reduce Motion on phone**: reload and verify the entire page is readable and complete.
6. **Run Lighthouse**: check Performance, Accessibility, Best Practices, and SEO; compress heavy images to WebP/AVIF.

### Deployment Safety Rules

- Recommend free static hosting (GitHub Pages, Netlify, or Vercel) for single-file HTML or Next.js sites.
- Guide the user step by step through account login or CLI auth; **never ask the user to paste passwords, API keys, or private tokens into chat**.
- For client work, remind the user to confirm real client-approved photos, pricing, and legal/privacy policies before going live.

---

## Phase 7: Gotchas & Instant Recovery Fixes

| Problem | Root Cause & Fix |
| :--- | :--- |
| Output still looks like a generic AI page or purple gradient | Stop coding, re-run Phase 1, explicitly name the default pattern being replaced, and request a reference website. |
| Mobile headline wraps awkwardly or CTA falls below the fold | Tighten mobile display `clamp()` size, reduce top padding, remove non-essential hero eyebrow/badges, and re-verify at `390px`. |
| 3D canvas is black or missing | Inspect browser console for WebGL/CORS/loader errors, verify lighting and camera position, confirm modern `HDRLoader`/`Timer` usage, and add a static image fallback for older phones. |
| Page stutters or scrolls slowly | Too many scroll effects or uncompressed images. Run `/webdev remove-animations` on non-essential elements, restrict to `transform`/`opacity`, and compress images. |
| ThreeUI component fails in plain HTML | `@designcodeio/threeui` requires React/Next.js. Either scaffold a Next.js project with user approval or implement a lightweight vanilla GSAP/CSS alternative. |
| App works visually but has backend/auth/payment security gaps | Run `/webdev security-audit` to execute the 6-phase, 30-category defensive audit and apply approved remediations before production launch. |
| Session hits context or usage limits mid-build | Switch to one section per turn (Hero -> Story -> Offer -> Proof -> Footer) and keep `DESIGN.md` as the shared source of truth across chats. |
