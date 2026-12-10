---
name: product-case-study
description: Write a portfolio case study for a product manager that shows product judgment (bets, user insights, decisions, trade-offs, results) rather than a delivery log. Use when someone asks to write, draft, restructure or review a product or PM case study for a portfolio, CV site or job application.
---

# Product Case Study

Write portfolio case studies that show **how the author thinks**: their bets, what they learned from users, the decisions they made and the trade-offs they accepted. Delivery and process are supporting evidence only.

- **Audience:** recruiters and hiring teams for product management roles, at startups and corporates.
- **Voice:** first person ("I" for the author's own decisions, "we" for team work), plain and concrete.

---

## Step 1. Before drafting: collect inputs

Ask all of these in one message, and don't start writing until the answers are in. If source material (docs, tickets, screenshots, analytics exports) is available, read it first and only ask what it doesn't answer.

**Facts**
- Company and customer, type (B2B / B2C / B2B2C), dates (start, launch, end of involvement), exact role title
- Responsibilities, team (roles and seniority), tools and tech stack (generic names only)
- Which names can be public, and what is confidential (vendors, internal slides, numbers)

**Judgment**
1. What was the key question, and what was your bet?
2. Who exactly did you build for, who did you interview, and why that segment?
3. What were the top pain points, in users' words?
4. What surprised you in research?
5. Which pain point drove each feature?
6. What trade-offs did you accept on purpose, and what did each one cost?
7. Which metric did each stakeholder care about, and what happened?
8. Is there a benchmark to put the main number in context?
9. What came next?
10. What are your 2–3 learnings?

**Evidence**
- Which screens, funnels and reports exist? Absolute numbers get blurred; percentages are fine.

---

## Step 2. Page structure

```
# [Client] × [Company]: [Outcome-led title, e.g. "Launching a Self-Serve Checkout in 7 Weeks"]
*One of [N] products I managed as a [Role] at [Company].*
> Naming note (only if wording is sensitive in this domain)

## TL;DR            FIRST, before anything else: context → my ownership → the scope call → result (3–4 sentences)
| number | number | number |   impact strip, each number with a one-line label

| Project description | Customer | Type | Involvement duration |
| Project role | Responsibilities | Project team size | Tools & technologies |   (2-column facts table, after the TL;DR)

## 1. Context                     Why now: what changed for the client or the market. Short.
## 2. Goal and constraints        One goal per stakeholder · the key question · **My bet:** · constraints
## 3. Who we built for            One segment, and why the MVP was limited to it
## 4. Pain points                 3 max, quoted in users' words
                                  **What surprised me in the interviews**: 2–3 insights that changed the design
## 5. Options and prioritisation  v1 scope in one line
                                  **Trade-offs I accepted on purpose**: table Decision | What it bought us | What it cost
## 6. The solution                "Every feature answers a pain point… and brings us closer to solving the problem:"
                                  numbered list: **Feature** → *pain point*. What it does, and the decision behind it
                                  Credibility or risk paragraph, if the domain needs it (e.g. "Designed for trust")
                                  **Technical approach** in words only: shared core and reuse, no internal details
## 7. Delivery                    2–4 bullets: UAT prioritisation logic, security/load, accessibility, sustainability
## 8. Metrics                     Table Stakeholder | Key metric | Why it mattered
                                  Funnel in percentages (source, window, year) · **In context**: benchmark and denominator · health alerts
## 9. What's next                 Roadmap tracks (now / long term) and next steps discussed with the client
## 10. What I learned             3 bullets: a bold lesson, then one or two sentences
---
*Sources: …*
```

---

## Step 3. Rules

**Content**
- The TL;DR always comes right under the title, before the facts table.
- Judgment over delivery. Every section leads with the decision, then the reason.
- No "what went wrong" section.
- Keep interview probes off the page: stakeholder disagreements, failure criteria, "what I'd do differently". Offer them as a separate interview-prep sheet.
- No invented success thresholds or placeholders on the page. Use only real figures the author provides.
- Only claim what a screenshot or source proves, and name the source and year.
- Benchmarks: use the newest credible source and state the denominator (e.g. "of feature visitors, not of all users"). Separate stated intent (surveys) from actual behaviour (purchases, sign-ups).

**Wording and confidentiality**
- Real company and client names are fine if the author confirms they can be public.
- Don't name confidential vendors or platforms. Use generic terms, e.g. "headless commerce backend", "product analytics tool", "an independent white-box pen test".
- No internal slides, architecture diagrams or org details. Describe architecture in words only.
- If the domain has sensitive terminology, follow the author's preferred term consistently and add a short naming note under the title.
- Tools: list frameworks plainly (e.g. "Next.js", not "Next.js / React frontend").
- Team size: words, not a count prefix (e.g. "Me and my five senior-level colleagues: …").

**Visuals**
- Don't embed images in the case. Give a separate **visual guide**: section → original file name → what it proves → edits needed (blur numbers, signatures, IDs, legends).
- 3–5 visuals max, each proving a decision or a number.

---

## Step 4. Workflow and delivery

1. If the author keeps an editable copy elsewhere (e.g. a shared doc), check it for edits before every update and merge them first.
2. Draft in Markdown, one file per case (e.g. `<case>/<case>-case-study.md`).
3. Share it for review. Apply every comment to all delivered formats.
4. Deliver Markdown, plus a text-only Word doc if asked (e.g. `pandoc -f markdown-yaml_metadata_block case.md -o case.docx`).
5. Send the visual guide separately, and offer an interview-prep sheet.
6. Text cut from one case that fits another goes in a buffer file for that case, so it isn't lost.
