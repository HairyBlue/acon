---
name: job-hunt-onlinejobs
description: Scout OnlineJobs.ph and remote job listings, catch hidden attention checks and red flags, and draft tailored proposals.
---

# OnlineJobs.ph & Remote Job Scout + Proposal Drafter

## Use this when

The user asks to look for job postings on OnlineJobs.ph (or Upwork, LinkedIn, WeWorkRemotely, etc.), evaluate a job description, or write a tailored cover letter/application.

## Process

1. **Confirm Target Criteria:** Match listings against the user's target roles (Full-Stack, Backend, Frontend, AI/Automation, DevOps, and strictly technical/operational VA roles), tech stack, minimum hourly/monthly rate ($3+ USD/hr floor equivalent, even in CAD or other currencies; keep expectations modest and competitive), weekly hours (up to 30 hrs/week, weekdays 7 PM to 12 AM PHT plus weekends; also apply to eligible full-time roles and negotiate part-time), timezone overlap, and communication constraints (e.g., non-voice / no cold calls if specified).
2. **Tracker-First Deduplication:** Check the shared Notion `Jobs` tracker (`OPENBOT (nightly-labs)` -> `ONLINE JOB PH` -> `Jobs`, database ID `4333ba44-9377-8179-8a6d-d4de9165967f`, https://app.notion.com/p/4333ba44937781798a6dd4de9165967f) first to deduplicate cross-posted listings across platforms (OnlineJobs.ph, Indeed, JobStreet, LinkedIn, Wellfound, company ATS) before evaluating or drafting.
3. **Job Evaluation & Fit Table:** Extract Job Title, Employer/Company name, Offered Rate & Hours, Required Stack, Match Score (`Strong Match` / `Worth Considering` / `Skip` / `NOT SUITABLE`), and Source URL.
4. **Hard Role Exclusions, VA Scope Limit & Skill-Mismatch Stop:**
   - **Strict No Senior Roles:** Immediately mark `NOT SUITABLE` / `Skip` and **never** apply or flag `AUTO-APPLY ELIGIBLE` for any role with `Senior`, `Sr.`, `Staff`, `Principal`, `Lead`, `Architect`, `Head`, or `Manager`/`Director` in the title, or requiring senior-level tenure or autonomy (such as 5+ years of experience), even when the tech stack matches.
   - **Strict No WordPress Roles:** Immediately mark `NOT SUITABLE` / `Skip` and **never** apply or flag `AUTO-APPLY ELIGIBLE` for any WordPress role (`WordPress Developer`, `Elementor`, `WooCommerce`).
   - **Strict Excluded Companies:** Never apply to or flag `AUTO-APPLY ELIGIBLE` any posting from **Lion Fountain LLC** or **Webugo** (on OnlineJobs.ph or any other platform); immediately mark `NOT SUITABLE` / `Skip`.
   - **Strict NO Marketing, Sales, or Community Roles:** Immediately mark `NOT SUITABLE` / `Skip` and NEVER auto-apply to ALL marketing, sales, creator/affiliate management, social media management, ad/SEO outreach, email/SMS marketing, funnel building, cold/warm outreach, lead-gen, appointment setting, and community manager/moderator roles (including Discord/Slack "Community Superstar", hype, or member engagement roles), even if the listing mentions Discord, Slack, Google Sheets, KPIs, or CRM.
   - **Strict VA Scope Limit (Transferable Technical/Ops Only):** Limit VA roles strictly to duties backed by verified technical/operational transferable skills: Technical VA, Automation/Webhook VA, Data/SQL/Reporting/Sheet-ops VA, Internal Portal/System Admin VA, and QA/Bug-Triage VA. Exclude generic VA, executive/personal VA, creator/community VA, e-commerce store-hype VA, and marketing/sales-ops VA. Daily Discord, Slack, or Google Sheets usage does NOT make community or marketing VA roles transferable. Borderline VA or marketing-adjacent roles must be marked `Skip` / `NOT SUITABLE` (or at most `NEEDS REVIEW`, NEVER `AUTO-APPLY ELIGIBLE`).
   - **Specialized Skill-Mismatch Hard Stop:** Flag and skip (or block auto-apply on) roles whose core requirement is an unrelated specialty outside the candidate's verified stack; never inflate tenure or fabricate skills.
   - **Full-Time Roles (Apply & Negotiate Part-Time):** Do NOT skip or mark `NOT SUITABLE` / `Skip` eligible roles solely because they are listed as full-time. Still apply to eligible full-time postings, and politely negotiate whether part-time (up to 30 hrs/week, weekdays 7 PM to 12 AM PHT plus weekends) is possible.
5. **Hidden Attention-Check Detector:** Scan the full listing text for secret screening instructions buried by employers (e.g., *"Put the word MANGO in your subject line"* or *"Answer these 3 questions in the first line"*) and call them out at the top.
6. **Red-Flag & Exploitation Filter:** Flag lowball rates for one-person-team / 5-in-1 roles, unpaid "trial projects" that build real production features, requests to move immediately to Telegram/WhatsApp, or invasive screen-monitoring demands.
7. **Application / Proposal Drafter (Two-Mode, Option 2 Default):** Obey any attention-check keyword first, use zero emdashes, never start with "Hey", and choose between these two modes:
   - **Option 2 (Default: Concise, Formal-Yet-Natural Message):**
     - **Use by default for OLJ applications** unless the job description specifically asks for a "what I can bring to the table" pitch, screening answers, or structured breakdown.
     - **Tone and substance:** Formal yet warm and natural, concise (not too long), and **not too jargony**. Speak directly to what the job needs with concrete, relevant hands-on experience, clear availability/rate (e.g., negotiating part-time up to 30 hrs/week, weekdays 7 PM to 12 AM PHT plus weekends on full-time roles, and confirming the posted rate when modest/competitive and at or above $3 USD/hr equivalent), and clean `Portfolio / GitHub / CV` links when helpful or requested.
     - **Greeting and sign-off:** Use a simple, natural greeting ("Hi!", "Hi <Name>,", or "Hi team,") and a short sign-off ("Thanks,\nNicki" or "Nicki"). Never start any job application with "Hey".
   - **Option 1 ("What I Can Bring to the Table" / Screening Breakdown - Use Only When Warranted):**
     - **Use ONLY when** the job description specifically asks for what you can bring to the table, asks screening questions, or clearly calls for a structured breakdown; otherwise default to Option 2.
     - **Lead with outcomes and value, not a tech-stack list:** Focus on how you can help with the employer's actual problem, workflow, or goals (what you can ship, fix, automate, or take off their plate) instead of dumping a resume-style stack list. Mention at most 1-2 relevant tools naturally in context when helpful.
     - **Keep it tight and natural:** Answer required screening questions in 1-2 concise, natural sentences with real narrative and substance. Never write multi-paragraph essays, architecture dumps, or corporate filler (no "To be upfront", "dependable services", or "Best regards").
   - **Ban Bare, Detail-Less Numbered Lists (Anti-Pattern, Both Options):** Never write dry, detail-less numbered lists (e.g., `1. AWS services: ... 2. Node.js + PostgreSQL project: ... 3. Start date: ...`) with no real narrative or substance.
   - **Modest rate policy ($3+ USD/hr floor):** Go lower on rates when appropriate as long as it is not below $3 USD/hr equivalent (even in CAD or other currencies), and keep quoted or expected rates modest and competitive rather than quoting high expectations.
   - **Strict no-emdash rule (both options):** Never use emdashes anywhere in job applications, messages, subject lines, or examples. Use commas, periods, parentheses, or plain hyphens (`-`) instead, and use plain hyphens or "to" for date and time ranges (for example, `Dec 2023 - Nov 2025` or `7 PM to 12 AM PHT`).

## Output

Use: Job Match Table, Hidden Attention-Check Alert, Red-Flag Assessment, and Copy-Ready Subject Line + Proposal Draft.

### Example Application

**Option 2 (Default: Concise, Formal-Yet-Natural Message):**

Example A (Video Animator / Technical Support):

```text
Subject: Applying for Video Animator and Technical Support
Hi! I'm a web developer and technical generalist with strong attention to detail, clear written English, and hands-on experience working inside web applications and documentation. I'm comfortable following written drill descriptions and static diagrams to build clean animations inside your in-built tool, and I'd also be glad to help with ongoing technical support once Dynamis Sport launches. The posted $3.50/hr rate works for me for flexible part-time work.

Portfolio / GitHub / CV
```

Example B (AI and SaaS Tech Developer):

```text
Subject: Applying for AI and SaaS Tech Developer
Hi Jemon,

Saw your post and I can help you build, debug, and ship AI-powered SaaS features and API integrations cleanly without needing much hand-holding. I have hands-on experience working across Python and TypeScript backends, databases, and automation workflows like n8n, so I am comfortable jumping into an active codebase and taking tasks off your plate. I noticed the role is listed as full-time, and I wanted to ask if part-time (up to 30 hours a week, weekdays 7 PM to 12 AM PHT plus weekends) could work for your team.

Thanks,
Nicki
```

**Option 1 ("What I Can Bring to the Table" / Screening Questions - Only When Warranted):**

```text
Subject: Applying for Full-Stack Developer
Hi Alex,

Saw your post and I can help you ship new features, fix bugs, and keep your API integrations and deployments running smoothly without needing much hand-holding. I have built and maintained production web apps, internal portals, and automated workflows end to end, so I am comfortable jumping into an existing codebase and clearing backlog fast. I can do up to 30 hours a week (weekdays 7 PM to 12 AM PHT plus weekends) and would be glad to chat about what you need built.

Thanks,
Nicki
```

## Guardrails

- **Zero Auto-Apply on Excluded or Borderline Roles:** Never draft an application pitch for or auto-apply to senior/lead/manager roles, WordPress roles, marketing, sales, community-mod/hype, generic VA, or marketing-adjacent VA roles. Mark excluded roles `NOT SUITABLE` / `Skip`; borderline cases are at most `NEEDS REVIEW` and NEVER `AUTO-APPLY ELIGIBLE`.
- **Strict No-Emdash, No-"Hey", & Default Option 2 Rule:** Never use emdashes anywhere in job applications, messages, subject lines, or examples, and never start with "Hey". Default to Option 2 (concise, formal yet warm and natural, not too jargony, concrete hands-on experience, clear availability/rate, and clean `Portfolio / GitHub / CV` links when helpful or requested). Use Option 1 ("what I can bring to the table" / structured breakdown) only when the job description specifically asks for it, asks screening questions, or clearly calls for it. Never write bare, detail-less numbered lists with no real narrative or substance.
- **Scout-Only vs. Draft/Apply Separation:** Default to read-only scouting and draft preparation. Never spend limited platform apply credits/points or submit an application without meeting the user's fit threshold and explicit authorization.
- **OnlineJobs.ph Apply Points (AP) Policy:** If an employer specifies 1 to 3 AP, **DO apply** to the eligible role using that 1-3 AP (do not skip). Only flag `NEEDS HUMAN ACTION` if the employer requires more than 3 AP (4+ AP) or if spending the AP would cross the remaining AP floor (10 or fewer AP remaining).
- **Human-Only Blocker Stop:** External application forms, video/Loom requests, CAPTCHA/OTP gates, or binding commitments must be marked `NEEDS REVIEW` / `NEEDS HUMAN ACTION` rather than bypassed or guessed.
- Never bypass logins, CAPTCHAs, or anti-bot gates.

## 3-Bucket Parallel Search & Multi-Page Pagination (Pages 1–10)

- **3-Bucket Parallel Search:** Split searches into 3 non-overlapping keyword buckets so 3 parallel runs or tabs can scout concurrently without duplicating queries:
  - **Bucket 1 (Dev):** `developer, dev, full stack, web developer, vue, nuxt, laravel, nodejs, typescript, react, nextjs`
  - **Bucket 2 (Tech VA & AI/Automation):** `tech va, technical va, automation, n8n, workflow, AI, Claude, Codex, AI agent, zapier, make`
  - **Bucket 3 (Ops/Support/QA):** `IT support, QA, data ops, sysadmin, chat support, app support, reporting ops`
- **Multi-Page Pagination (Pages 1–10):** Paginate across pages `1` to `10` per bucket (to catch buried or older eligible postings, not just page 1) and log the `Search Page / Cursor` in the Notion Jobs tracker alongside deduplication.
- **Parallel Tab Hygiene & Rate-Limit Guard:** Open a separate browser tab per bucket (`openbot_browser.open`) so concurrent runs do not overwrite each other; if throttling or a security check appears, pause/stagger runs or reduce page depth.
