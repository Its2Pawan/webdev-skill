# /webdev - Universal Studio-Grade Website Builder & Security Skill for Every AI Agent

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/Version-2.0.0-purple.svg)](https://github.com/Its2Pawan/webdev-skill)
[![Agent Skills Standard](https://img.shields.io/badge/Standard-Agent%20Skills%20(SKILL.md)-blue.svg)](https://agentskills.io)
[![Security Audit](https://img.shields.io/badge/Security-30--Point%20Audit%20Included-red.svg)](https://github.com/Its2Pawan/webdev-skill)
[![Compatible Agents](https://img.shields.io/badge/Agents-40%2B%20AI%20Coding%20Agents-brightgreen.svg)](https://github.com/Its2Pawan/webdev-skill)
[![Maintainer](https://img.shields.io/badge/Maintainer-%40Its2Pawan-black.svg)](https://github.com/Its2Pawan)

**One unified `SKILL.md` that turns any AI coding agent into a Senior Design Lead, Motion Engineer, Application Security Architect, and Frontend QA Engineer.**

Ask an AI agent for a website with no guidance and you get two problems: a generic template everyone else gets (purple gradient or stock serif cards) and vibe-coded security holes that should never touch production. **`/webdev`** solves both by combining the core workflows of **9 leading open-source website skills** plus a complete **30-vulnerability defensive security audit & hardening framework** into **one single, universal skill** for every AI coding agent.

> **Skills first. Reference second. Design plan third. Build fourth. Security & browser-check fifth.**
> **Build fast. Build smart. Build secure.**

---

## What Is Inside `/webdev`

Instead of juggling 9 conflicting design repos (300+ MB) and separate security checklists, `skills/webdev/SKILL.md` distills all four pillars into one cohesive pipeline:

| Pillar | What `/webdev` Does | Distilled Upstream Inspiration |
| :--- | :--- | :--- |
| **1. Designer (Art Direction & Review)** | Writes a brand-specific Design Plan (4-6 named hex colors, purposeful typography, layout sketch, anti-slop self-critique) and waits for your OK before coding. Includes 19 steering, review, and security commands (`critique`, `audit`, `polish`, `bolder`, `quieter`, `distill`, `typeset`, `layout`, `mobile-native`, `security-audit`, `harden`, etc.) and industry-fit UI/UX rules. | Anthropic `frontend-design`, Leonxlnx `taste-skill`, Paul Bakaus `impeccable`, NextLevelBuilder `ui-ux-pro-max` |
| **2. Animator (Motion & 3D)** | Enforces Emil Kowalski's 10 Non-Negotiable UI Motion Standards (sub-300ms UI, custom `ease-out` curves, trigger `transform-origin`, GPU-only `transform`/`opacity`, `prefers-reduced-motion`), official free GSAP (`ScrollTrigger`, `SplitText`, timelines), and modern Three.js r186+ APIs (`HDRLoader`, `Timer`, `RenderPipeline`, WebGL2/WebGPU + static mobile fallbacks). | GreenSock `gsap-skills`, Emil Kowalski `skills`, CloudAI-X `threejs-skills` |
| **3. Library & Browser QA** | Applies signature editorial effects with restraint ("seasoning, not the meal": max 1 hero effect + 1 lower-page effect), handles React/Next.js vs. single-file HTML routing, and mandates a real-browser self-check at **1440px desktop** and **390px mobile** before showing you the result. | Meng To `threeui`, Meng To `Skills`, Browser QA & Pre-Launch Protocol |
| **4. Security Protection (30-Point Audit)** | Enforces secure-by-default coding rules and includes a full 6-phase defensive security audit covering **30 web, API, auth, payment, DB, and AI vulnerabilities**, a 9-field audit report format, and a 15-point pre-deployment security checklist. | *The Ultimate Vibe Coding Security Audit Guide* (30 Vulnerabilities & AI Audit Prompts) |

---

## Repository Structure

```text
webdev-skill/
├── README.md                 # Full public documentation, design prompts, 8 briefs, 30 security audit prompts & install guide
├── LICENSE                   # MIT License
└── skills/
    └── webdev/
        └── SKILL.md          # The complete all-in-one universal /webdev skill (Design + Motion + 3D + Security + QA)
```

---

## Installation (Works with Every AI Agent)

### Method 1: One-Line Universal CLI (Recommended)

Works automatically with Claude Code, Cursor, OpenAI Codex, Windsurf, GitHub Copilot, Google Antigravity, and 40+ Agent Skills-compatible tools:

```bash
npx skills add Its2Pawan/webdev-skill --skill webdev
```

Choose **Project** (only the current website folder) or **Global** (all projects), then restart your agent.

### Method 2: Manual Install by AI Agent & Platform

Clone this repo (or click **Code -> Download ZIP**) and copy `skills/webdev/SKILL.md` into your agent's skill or rules directory:

| AI Agent / Platform | Project-Level Path | Global / User-Level Path | How to Invoke |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `.claude/skills/webdev/SKILL.md` | `~/.claude/skills/webdev/SKILL.md` | Type `/webdev` or ask naturally |
| **OpenAI Codex** | `.agents/skills/webdev/SKILL.md` | `~/.agents/skills/webdev/SKILL.md` | Mention `$webdev` or ask naturally |
| **Cursor** | `.agents/skills/webdev/SKILL.md` or `.cursor/rules/webdev.mdc` | `~/.cursor/skills/webdev/SKILL.md` | Auto-triggered or `@webdev` |
| **Windsurf** | `.windsurf/rules/webdev.md` | `~/.codeium/windsurf/memories/` | Auto-triggered in Cascade |
| **GitHub Copilot** | `.github/instructions/webdev.instructions.md` | Workspace / Repo instructions | Auto-applied in Copilot Chat/Agent |
| **Gemini CLI / Google Antigravity** | `.gemini/skills/webdev/SKILL.md` | `~/.gemini/skills/webdev/SKILL.md` | `/webdev` or `npx skills add Its2Pawan/webdev-skill --agent antigravity` |
| **Cline / Roo Code / OpenCode** | `.clinerules/webdev.md`, `.roo/rules/webdev.md`, `.opencode/skills/webdev/SKILL.md` | Global rules / skills folder | Auto-applied or `/webdev` |
| **Lovable / Bolt.new / Replit / ChatGPT** | Paste `SKILL.md` into Project Knowledge, System Prompt, or Custom Instructions | N/A | Ask to build or security-audit any web app |

Supported stacks: **Single-file HTML/CSS/JS, Next.js, React, MERN Stack, Node.js, Python, Django, Flask, Firebase, Supabase, PostgreSQL, MongoDB**, and modern web frameworks.

**Quick Git Copy Command (Claude Code + Universal `.agents`):**

```bash
git clone https://github.com/Its2Pawan/webdev-skill.git
# For Claude Code (global)
mkdir -p ~/.claude/skills && cp -r webdev-skill/skills/webdev ~/.claude/skills/
# For Codex / Cursor / Universal Agent Skills (global)
mkdir -p ~/.agents/skills && cp -r webdev-skill/skills/webdev ~/.agents/skills/
```

**Verify Installation:** Restart your agent and ask:

> *"Which web design and security skills do you have?"*

---

## Step 1: Show Your Agent a Site You Love

Saying *"make it premium"* means nothing to an AI model. Showing one real reference site sets spacing, type scale, pacing, and motion instantly.

### Best Reference Galleries

| Gallery | URL | Best Used For |
| :--- | :--- | :--- |
| **Awwwards** | [awwwards.com/websites](https://www.awwwards.com/websites) | Sites of the Day, filterable by industry |
| **Godly** | [godly.website](https://godly.website) | Short video previews showing real scroll and hover motion |
| **One Page Love** | [onepagelove.com](https://onepagelove.com) | Single-page landing pages (closest to what you build first) |
| **Minimal Gallery** | [minimal.gallery](https://minimal.gallery) | Clean, quiet sites for clinics, studios, and consultants |
| **Httpster** | [httpster.net](https://httpster.net) | Bold, editorial, unusual layouts that stand out |
| **Mobbin** | [mobbin.com](https://mobbin.com) | Real app screens, SaaS dashboards, and onboarding flows |
| **GSAP Showcase** | [gsap.com/showcase](https://gsap.com/showcase) | High-craft scroll-driven and animated websites |

### Reference Handoff Prompt

Pick **1 site** (or at most 2: one for layout, one for motion), attach 2 screenshots (hero + one inner section), and paste:

```text
Here is a website I like: [LINK] (screenshots attached).
What I like: [the big calm headline / how little is on each screen / the way pictures slide in].
Use it as a reference for layout, spacing and pacing only. Do not copy its words, logo,
pictures or exact colours. Our brand is different: [ONE LINE ABOUT YOUR BRAND].
Before you build, tell me in five lines what you will borrow and what you will do differently.
```

---

## Step 2: The Master Starting Prompt

Fill in the brackets and paste into your AI agent after installing `/webdev`:

```text
/webdev
I want a landing page for [BRAND], a [WHAT IT IS] in [CITY / REGION].
Who it is for: [YOUR CUSTOMER, IN ONE LINE].
The one thing a visitor should do: [ORDER / BOOK / CALL / WHATSAPP US].
What makes it different: [ONE TRUE DETAIL ABOUT THE BUSINESS].
Real content I have: [PHOTOS / PRICES / REVIEWS, or "none yet: use clearly marked placeholders and no fake reviews"].
A site I like the look of: [LINK + SCREENSHOTS, or "none"]. Borrow its layout and pacing, not its words or pictures.

Before you write any code:
1. Use the /webdev skill. Confirm you loaded it.
2. Show me a short design plan: 4 to 6 colours with hex codes, the fonts and what each is for, a rough sketch of the first screen, and the one thing people should remember.
3. Tell me which part of the plan is the safe default you would use for any brand, and change that part.
Then wait for my OK.

Build it as [one HTML file / a Next.js project]. Motion: one strong moment when the page loads, and scroll effects only where they help. Respect the "reduce motion" setting.

When it is built, open it yourself at laptop width (1440) and phone width (390), take screenshots, look at them, fix what is broken, and only then show me. List what you fixed.
```

---

## Step 3: Steering, Motion & Review Commands

Once your page is built, steer **one section at a time** using `/webdev` commands:

```text
/webdev critique the first screen of this page
/webdev bolder the pricing section
/webdev quieter the hero background
/webdev audit the whole page on a phone
/webdev review-animations
/webdev security-audit
/webdev harden
/webdev polish the footer and navigation
```

### Add the 3 Signature Motion Effects

```text
Add motion to this page, three things only:
(1) the headline's words appear one by one on load, and one later line reveals word by word on scroll;
(2) in the first screen, two or three layers move at different speeds on scroll;
(3) one 3D object that fits the brand turns to follow the mouse, and turns slowly by itself on a phone.
Keep all text readable if animation is off. Then open the page, scroll through it and tell me what you checked.
```

### Drop In a Named Library Effect

```text
I want the "[NAME OF THE EFFECT OR COMPONENT]" from [ThreeUI / Meng To's skills] in the first screen of this site.
Add it using our colours and fonts, keep our text, and make sure it works on a phone.
If it needs a React project and this site is plain HTML, tell me before changing anything.
```

### 4 Quick UI Fix Prompts

| Issue | Copy-Paste Fix Prompt |
| :--- | :--- |
| **Crowded hero** | `The first screen feels crowded. Remove what a first-time visitor does not need and give the headline more room.` |
| **Broken phone fold** | `On a phone the headline breaks badly and the button is below the fold. Fix the phone layout only, then show me a phone screenshot.` |
| **Too much motion** | `Review all the animation on this page. Remove any that does not help someone understand the page, and make the rest faster.` |
| **Swap placeholders** | `Replace every placeholder with this real content: [PASTE]. Tell me if anything is still a placeholder.` |

---

## Step 4: Security Protection & 30-Point Audit Guide

Generating a functional application does not guarantee it is secure. `/webdev` includes built-in defensive security rules and a full **30-vulnerability audit framework** (18 core + 12 advanced web/API/AI checks) that you can run on any authorized codebase before production deployment.

### 30 Security Vulnerabilities Checklist

| No. | Vulnerability | Potential Risk | Recommended Fix |
| :--- | :--- | :--- | :--- |
| 1 | Broken Access Control | Unauthorized access to restricted routes | Server-side authorization |
| 2 | IDOR / BOLA | Access another user's private data | Resource ownership validation |
| 3 | Exposed API Keys | Theft of secret API keys | Backend secret management |
| 4 | Price Manipulation | Unauthorized price modification | Server-side price calculation |
| 5 | Negative Quantity Exploit | Manipulated transaction totals | Strict input validation |
| 6 | Fake Payment | Orders without successful payment | Server-side payment verification |
| 7 | Coupon & Reward Abuse | Multiple unauthorized redemptions | Atomic redemption and usage limits |
| 8 | Privilege Escalation | Unauthorized administrator access | Server-controlled role assignment |
| 9 | Authentication & OTP Bypass | Unauthorized account access | Rate limits and single-use OTPs |
| 10 | Prompt Injection | Unauthorized AI actions | Restricted AI tool permissions |
| 11 | Cross-Site Scripting (XSS) | Malicious browser script execution | Output encoding and CSP |
| 12 | Malicious File Upload | Upload of dangerous files | File validation and isolated storage |
| 13 | Environment Variable Exposure | Exposure of database credentials | Secret scanning and rotation |
| 14 | SQL / NoSQL Injection | Unauthorized database operations | Parameterized queries |
| 15 | JWT Vulnerabilities | Authentication token forgery | Signature and claims verification |
| 16 | Rate Limit Bypass & DoS | Application downtime | Distributed rate limiting |
| 17 | Row-Level Security (RLS) Bypass | Unauthorized database access | Secure RLS policies |
| 18 | Predictable Security Tokens | Predictable reset or session tokens | Secure random generators |
| 19 | Cross-Site Request Forgery (CSRF) | Unauthorized actions through user sessions | CSRF protection |
| 20 | CORS Misconfiguration | Unauthorized cross-origin data access | Trusted origin allowlist |
| 21 | Server-Side Request Forgery (SSRF) | Unauthorized internal network access | Outbound request restrictions |
| 22 | Insecure Session Management | Session theft or misuse | Secure cookies and session rotation |
| 23 | OAuth / SSO Vulnerabilities | Unauthorized identity verification | Secure OAuth and SSO validation |
| 24 | Prototype Pollution | Unauthorized object modification | Safe object handling |
| 25 | Regular Expression DoS (ReDoS) | Server resource exhaustion | Safe regular expressions |
| 26 | WebSocket Hijacking | Unauthorized real-time communication | Origin and session validation |
| 27 | Server-Side Template Injection (SSTI) | Unauthorized server-side execution | Safe template rendering |
| 28 | Dependency Vulnerabilities | Exploitation of insecure packages | Dependency scanning and updates |
| 29 | Mass Assignment | Modification of protected database fields | Explicit field allowlists |
| 30 | Security Misconfiguration | Exposure of internal systems and information | Production security hardening |

### Master AI Security Audit Prompt (All 30 Categories in One Pass)

Run `/webdev security-audit` or paste this complete prompt into any AI coding agent:

```text
/webdev security-audit
Act as a senior cybersecurity engineer, application security architect and full-stack developer.
Perform a comprehensive defensive security audit of my authorized application and its complete codebase.

Audit all 30 security categories:
1. Broken Access Control | 2. IDOR / BOLA | 3. Exposed API Keys | 4. Price Manipulation |
5. Negative Quantity Exploit | 6. Fake Payment | 7. Coupon & Reward Abuse | 8. Privilege Escalation |
9. Authentication & OTP Bypass | 10. Prompt Injection | 11. Cross-Site Scripting (XSS) |
12. Malicious File Upload | 13. Environment Variable Exposure | 14. SQL / NoSQL Injection |
15. JWT Vulnerabilities | 16. Rate Limit Bypass & DoS | 17. Row-Level Security Bypass |
18. Predictable Security Tokens | 19. Cross-Site Request Forgery (CSRF) | 20. CORS Misconfiguration |
21. Server-Side Request Forgery (SSRF) | 22. Insecure Session Management | 23. OAuth / SSO Vulnerabilities |
24. Prototype Pollution | 25. Regular Expression DoS (ReDoS) | 26. WebSocket Hijacking |
27. Server-Side Template Injection (SSTI) | 28. Dependency Vulnerabilities | 29. Mass Assignment |
30. Security Misconfiguration.

Review the frontend, backend, APIs, database, authentication, middleware, payment integrations, AI integrations, environment variables, dependencies and deployment configuration.

Phase 1: Architecture Analysis - Understand the application architecture and identify security trust boundaries.
Phase 2: Vulnerability Detection - Document evidence, affected files, line numbers, severity, impact and recommended fixes. Mark irrelevant checks as Not Applicable and unverified checks as Unverified.
Phase 3: Remediation Planning - Present a remediation plan before modifying code.
Phase 4: Security Implementation - After approval, implement fixes without unnecessarily changing existing UI, UX or business logic. Never hardcode secrets or weaken authentication.
Phase 5: Security Testing - Add security regression tests and run existing tests in an authorized local or staging environment. Do not perform destructive tests or load tests against production.
Phase 6: Final Security Report - Generate a final report containing findings, fixes, modified files, test results, remaining risks and deployment recommendations.

Do not fabricate vulnerabilities or claim that untested features are secure. Do not expose credential values. Do not deploy changes without approval. Prioritize secure, maintainable, production-ready code.
```

### All 30 Individual Security Audit Prompts

Use any targeted prompt below when auditing a single area of your authorized codebase:

1. **Broken Access Control**: `Audit my entire application for broken access control. Review frontend routes, backend endpoints, middleware and administrative functionality. Ensure that authentication and authorization are enforced server-side. Implement deny-by-default access control and add regression tests for unauthorized requests.`
2. **IDOR / BOLA**: `Review all endpoints that accept user IDs, order IDs, document IDs or other resource identifiers. Ensure that every request validates resource ownership and access permissions. Implement object-level authorization and add cross-account isolation tests.`
3. **Exposed API Keys**: `Scan my frontend, backend, configuration files and production build for exposed API keys and credentials. Distinguish public configuration keys from confidential secrets. Move confidential credentials to secure backend services, recommend rotation of exposed keys and prevent future leakage.`
4. **Price Manipulation**: `Audit the complete checkout and pricing workflow. Ensure that product prices, taxes, discounts and final totals are calculated using trusted server-side data. Reject unauthorized pricing changes and add automated tests for transaction integrity.`
5. **Negative Quantity Exploit**: `Review all cart, checkout, inventory and refund endpoints. Implement strict server-side validation for quantities, ensuring that purchase quantities are positive integers within permitted limits. Add appropriate database constraints and boundary-value tests.`
6. **Fake Payment**: `Audit my payment integration. Ensure that payment status is verified directly with the payment provider on the backend. Validate webhook signatures, transaction amounts, currencies and order identifiers. Implement idempotency and prevent order fulfillment until payment is confirmed.`
7. **Coupon & Reward Abuse**: `Review coupon, referral, loyalty and reward redemption workflows. Implement atomic database transactions, redemption limits, expiration checks and uniqueness constraints. Ensure concurrent requests cannot cause duplicate redemptions.`
8. **Privilege Escalation**: `Audit registration, profile updates, role management and administrative endpoints. Ensure roles and permissions are assigned exclusively through trusted server-side logic. Prevent unauthorized modification of privileged fields and implement role-based authorization tests.`
9. **Authentication & OTP Bypass**: `Review login, registration, OTP verification, two-factor authentication and account recovery. Implement secure attempt limits, short OTP expiration, single-use verification, secure session handling and replay protection. Add authentication regression tests.`
10. **Prompt Injection**: `Audit all AI integrations, system instructions, retrieved documents, tool calls and user inputs. Treat external content as untrusted data. Enforce least-privilege tool permissions, independent authorization, structured output validation and explicit confirmation for sensitive operations.`
11. **Cross-Site Scripting (XSS)**: `Review all user-generated content, HTML rendering, DOM operations and dynamic templates for reflected, stored and DOM-based XSS risks. Implement context-aware output encoding, safe rendering, appropriate HTML sanitization and a restrictive Content Security Policy.`
12. **Malicious File Upload**: `Audit all file upload and download functionality. Validate file signatures, allowed formats, file sizes and filenames on the server. Store uploads in isolated, non-executable storage. Implement access controls and malware scanning where appropriate.`
13. **Environment Variable Exposure**: `Review environment files, Git history, configuration files, CI/CD pipelines, logs and deployment artifacts for exposed secrets. Configure secret scanning and secure environment management. Recommend immediate rotation of any compromised credentials without displaying their values.`
14. **SQL / NoSQL Injection**: `Audit all database queries, ORM operations, filters and user-controlled search parameters. Replace unsafe query construction with parameterized queries or safe ORM methods. Enforce strict input schemas, restrict database privileges and add injection-prevention regression tests.`
15. **JWT Vulnerabilities**: `Review JWT generation, signing, verification, expiration and refresh workflows. Enforce an explicit allowlist of trusted signing algorithms. Validate signatures, issuer, audience, expiration and token purpose. Implement secure key management and refresh-token rotation where appropriate.`
16. **Rate Limit Bypass & DoS**: `Audit API rate limiting, reverse proxy configuration, request processing and resource consumption. Implement distributed rate limits, trusted proxy configuration, request size restrictions, timeouts and concurrency limits. Review HTTP/2 infrastructure and ensure relevant security patches are installed.`
17. **Row-Level Security (RLS) Bypass**: `Review database RLS policies, views, functions, storage permissions and privileged service accounts. Ensure users can access only authorized records. Verify that views and database functions preserve intended access restrictions. Add cross-user and cross-tenant isolation tests.`
18. **Predictable Security Tokens**: `Audit all session identifiers, password reset tokens, verification codes and security-sensitive random values. Replace non-cryptographic random generators with cryptographically secure alternatives. Enforce sufficient entropy, expiration, secure storage and single-use behavior where required.`
19. **Cross-Site Request Forgery (CSRF)**: `Audit all state-changing endpoints for CSRF vulnerabilities. Implement appropriate CSRF tokens, secure SameSite cookie settings and origin validation. Ensure GET requests do not perform sensitive state-changing operations.`
20. **CORS Misconfiguration**: `Review CORS configuration across all APIs and environments. Replace unnecessarily permissive policies with explicit trusted-origin allowlists. Restrict allowed methods, headers and credentialed requests according to application requirements.`
21. **Server-Side Request Forgery (SSRF)**: `Review all URL fetching, webhook, image proxy, import and external integration functionality. Implement destination validation, outbound network restrictions and safe redirect handling. Prevent unauthorized access to internal services and cloud metadata endpoints.`
22. **Insecure Session Management**: `Audit session creation, storage, expiration, logout and invalidation. Implement Secure, HttpOnly and appropriate SameSite cookie attributes. Rotate session identifiers after authentication or privilege changes and invalidate sessions when required.`
23. **OAuth / SSO Vulnerabilities**: `Review all Google, Microsoft, GitHub, OAuth, OpenID Connect and SAML integrations where applicable. Validate identity-provider responses, issuer, audience, redirect URIs, signatures, state and nonce. Implement PKCE where applicable and secure account-linking procedures.`
24. **Prototype Pollution**: `Audit object merging, recursive assignment, configuration parsing and user-controlled object properties. Implement strict object schemas, safe merge operations and protected property handling. Review dependencies for known prototype pollution vulnerabilities.`
25. **Regular Expression DoS (ReDoS)**: `Review regular expressions used in validation, search, parsing and request processing. Identify potentially excessive computational complexity. Replace unsafe patterns with bounded alternatives and implement input-length restrictions and execution safeguards.`
26. **WebSocket Hijacking**: `Audit WebSocket connections, authentication, subscriptions and message handlers. Validate trusted origins, authenticate connections and enforce authorization for individual channels and messages. Implement connection limits, message validation and session expiration.`
27. **Server-Side Template Injection (SSTI)**: `Review all server-side templates, dynamic rendering and email generation functionality. Ensure user-controlled content is treated as data rather than executable template expressions. Enable appropriate escaping and restrict template capabilities.`
28. **Dependency Vulnerabilities**: `Audit all direct and transitive dependencies, package manifests and lockfiles. Identify known security vulnerabilities and unsupported packages. Recommend compatible patched versions, remove unnecessary dependencies and configure automated dependency security scanning.`
29. **Mass Assignment**: `Review all create and update endpoints for unrestricted assignment of request data to database models. Implement explicit field allowlists and strict request schemas. Protect administrative roles, account balances, payment status, ownership and other sensitive fields.`
30. **Security Misconfiguration**: `Audit production configuration, HTTP security headers, debug settings, database permissions, cloud storage, administrative endpoints and error handling. Disable unnecessary services, enforce HTTPS, apply least-privilege permissions and prevent sensitive information from appearing in error responses.`

### Security Audit Report Format

| Field | Required Information |
| :--- | :--- |
| **Vulnerability** | Name of the identified security issue |
| **Severity** | Critical, High, Medium, or Low |
| **Affected File** | File path and line number |
| **Description** | Explanation of the vulnerability |
| **Evidence** | Code or configuration supporting the finding |
| **Impact** | Potential consequences |
| **Recommended Fix** | Proposed security solution |
| **Test Result** | Verification and regression test results |
| **Status** | Fixed, Pending, Not Applicable, or Unverified |

---

## 8 Ready-to-Paste Business Briefs

Copy any row into the first lines of the Master Starting Prompt and swap in your real business details. The **last column (What makes it different)** is what stops the site from looking generic.

| Business Type | Brand, What It Is & Where | Who It Is For | One Primary Action | What Makes It Different |
| :--- | :--- | :--- | :--- | :--- |
| **Chai brand** | Kulhad Co., a masala chai brand in Indore | Office teams who order chai in bulk | Order a monthly box | Chai is blended fresh every Monday in small lots |
| **Handloom sarees** | Taana Baana, Maheshwari handloom sarees from Maheshwar | Women buying a wedding or festival saree online | Message us on WhatsApp | Every saree carries the weaver's name |
| **Heritage hotel** | Haveli Residency, a 12-room heritage stay in Jaipur | Couples and families planning a 2-night trip | Check dates and book | A 140-year-old courtyard haveli run by the same family |
| **Trek company** | Beyond the Pass, small-group treks in Ladakh | First-time trekkers from metro cities | See dates for the next batch | Groups of eight, with a local guide from Leh |
| **CA firm** | Verma & Associates, chartered accountants in Bhopal | Salaried people and small shop owners | Book an ITR filing call | A fixed price told before any work starts |
| **Coaching class** | Vector Classes, JEE maths coaching in Kota | Class 11 and 12 students and their parents | Book a free demo class | Batches of 25, weekly test reports sent to parents |
| **Wedding films** | Saat Phere Films, wedding photo and film in Udaipur | Couples marrying in the next 12 months | Check our dates | One team shoots only two weddings a month |
| **Home bakery** | Maa ki Rasoi Bakes, eggless cakes in Nagpur | Parents ordering birthday cakes | Order on WhatsApp | 100% eggless, order by 6 pm for next-day delivery |

---

## Pre-Launch Checklists & Free Hosting

### 6-Point Visual & UX Check

- [ ] **Open it on your own phone** - check text wrapping and thumb reach to the main CTA.
- [ ] **Read every word** - replace all placeholder names, prices, phone numbers, and addresses.
- [ ] **Press every button and link** - verify WhatsApp, tel, mailto, and booking links.
- [ ] **Scroll slowly, then fast** - nothing should jump, flicker, or stay invisible.
- [ ] **Turn on Reduce Motion** on your phone and reload - every section must stay readable.
- [ ] **Check speed** - ask your agent: *"Run a Lighthouse check on this page and fix what scores badly."*

### 15-Point Pre-Deployment Security Checklist

- [ ] All API endpoints have appropriate server-side authorization.
- [ ] Resource ownership is validated on every object-level endpoint.
- [ ] No confidential API keys are exposed in frontend bundles or Git.
- [ ] Prices, quantities, and payments are verified server-side.
- [ ] Authentication and OTP systems have rate limits and single-use tokens.
- [ ] User inputs are validated on the backend.
- [ ] Database queries are protected against SQL/NoSQL injection.
- [ ] File uploads are validated and stored in isolated, non-executable storage.
- [ ] JWT and session security (`HttpOnly`, `Secure`, `SameSite`, rotation) is implemented.
- [ ] Rate limiting and resource protection are enabled.
- [ ] Database Row-Level Security (RLS) access policies are verified.
- [ ] AI tools have restricted least-privilege permissions and prompt-injection guards.
- [ ] Dependencies are scanned and updated for known vulnerabilities.
- [ ] Production configurations, CORS, HTTPS, and security headers are hardened.
- [ ] Security regression tests have passed in local or staging environments.

### Put It Online for Free

Host any single-file HTML or Next.js site free on **GitHub Pages**, **Netlify**, or **Vercel**. Ask your agent:

> *"Put this site online on a free host and give me the link. Tell me each step you need me to do."*

*(Complete account sign-ups and logins yourself - never paste passwords or private tokens into AI chat. AI-generated security fixes should always be reviewed and independently tested before production launch.)*

---

## Optional: Installing the 9 Individual Upstream Skills

`/webdev` already consolidates the core principles and workflows of all 9 open-source skills plus the 30-point security audit into one file. If you also want the standalone upstream packages (such as Impeccable's CLI checker, UI UX Pro Max's Python BM25 reference DB, or ThreeUI's React component package), install them individually:

| # | Skill | Category | License | Install Command | Repository |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Frontend Design** | Designer | Apache-2.0 | `npx skills add anthropics/skills --skill frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) |
| 2 | **Taste** | Designer | MIT | `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| 3 | **Impeccable** | Designer | Apache-2.0 | `npx impeccable install` (then `/impeccable init`) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| 4 | **UI UX Pro Max** | Designer | MIT | `npx skills add nextlevelbuilder/ui-ux-pro-max-skill --skill ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| 5 | **GSAP Skills** | Animator | MIT | `npx skills add https://github.com/greensock/gsap-skills` | [greensock/gsap-skills](https://github.com/greensock/gsap-skills) |
| 6 | **Emil Kowalski's Skills** | Animator | MIT | `npx skills@latest add emilkowalski/skills` | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| 7 | **Three.js Skills** | Animator (3D) | MIT | `npx skills add cloudai-x/threejs-skills` | [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) |
| 8 | **ThreeUI** | Library (React) | MIT | `npm install @designcodeio/threeui` | [MengTo/threeui](https://github.com/MengTo/threeui) |
| 9 | **Meng To's Skills** | Library | MIT | `npx skills add MengTo/Skills --skill cinematic-scroll-storytelling` | [MengTo/Skills](https://github.com/MengTo/Skills) |

---

## Troubleshooting & FAQ

- **`npx: command not found`**: Install Node.js (v22+ recommended for browser automation), restart your terminal, and re-run.
- **My agent isn't using `/webdev`**: Restart your agent and ask *"Which skills do you have?"*. Confirm `SKILL.md` sits directly inside `.claude/skills/webdev/` or `.agents/skills/webdev/`.
- **Still getting a generic purple gradient**: Say plainly: *"This looks like a default AI page. Show me the design plan again, change the safe defaults, and follow this reference site."*
- **3D object is black or missing**: Ask: *"The 3D object does not show. Open the page, read the browser console, and fix the error. Add a static image fallback for older phones."*
- **Page is slow or scroll stutters**: Too many competing effects. Run `/webdev review-animations` or `/webdev remove-animations` and compress images to WebP.
- **Does completing the 30-point audit guarantee 100% security?** No checklist guarantees total security, and not every category applies to every app. Always review AI-generated fixes and test independently in staging before production deployment.
- **Can I use this for client / commercial websites?** Yes. This repository is MIT licensed, and all 9 upstream repositories use MIT or Apache-2.0 licenses.

---

## Credits & Attribution

Curated, unified, and maintained by **Pawan Kumar ([@Its2Pawan](https://github.com/Its2Pawan))**.

Built with credit to the open-source creators behind the 9 upstream projects, the *9 Free Skills for Websites* guide (`@theharshchouksey`), and *The Ultimate Vibe Coding Security Audit Guide*:

- [Anthropic](https://github.com/anthropics/skills) (`frontend-design`, Apache-2.0)
- [Leonxlnx](https://github.com/Leonxlnx/taste-skill) (`taste-skill`, MIT)
- [Paul Bakaus](https://github.com/pbakaus/impeccable) (`impeccable`, Apache-2.0)
- [NextLevelBuilder](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (`ui-ux-pro-max-skill`, MIT)
- [GreenSock](https://github.com/greensock/gsap-skills) (`gsap-skills`, MIT)
- [Emil Kowalski](https://github.com/emilkowalski/skills) (`skills`, MIT)
- [CloudAI-X](https://github.com/CloudAI-X/threejs-skills) (`threejs-skills`, MIT)
- [Meng To](https://github.com/MengTo/threeui) (`threeui` & [MengTo/Skills](https://github.com/MengTo/Skills), MIT)

## License

Released under the [MIT License](https://opensource.org/licenses/MIT). Contributions, PRs, and issue reports are welcome at [github.com/Its2Pawan/webdev-skill](https://github.com/Its2Pawan/webdev-skill).
