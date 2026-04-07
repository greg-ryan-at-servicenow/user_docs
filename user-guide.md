# Project Catalyst — User Guide

This guide covers everything available to users with the **User** role. Users are typically sales reps and sales engineers who research accounts, prepare for calls, and get AI coaching.

---

## Logging In

1. Navigate to your Project Catalyst URL
2. Enter your email and password
3. On your first login (or after an admin password reset), you'll be required to set a new password before continuing
4. Passwords must be at least 8 characters

Your session lasts 24 hours before you need to log in again.

---

## Navigation

Project Catalyst uses a sidebar on the left side of the screen:

- **Deep Research** — start new company research, see recent accounts
- **Accounts** — browse all researched accounts

The sidebar collapses to icon-only mode using the collapse button at the bottom. You'll also find:

- **Dark/Light mode toggle** — switch themes
- **Sign out** — ends your session

---

## Deep Research

The Deep Research page is your command center.

### Starting Research

1. Enter a company website URL (e.g., `https://disney.com`)
2. Click **Start Research**
3. The AI runs 6 parallel research phases:
   - Website scraping
   - Company Overview
   - Business Summary
   - Technology Landscape
   - Competitive Intel
   - Risk & Signals
   - ServiceNow Opportunity Mapping (runs last with full context)
   - Embedding generation
4. Progress updates in real-time — you can navigate away and come back

### Recent Accounts

Below the research form, you'll see:
- **In Progress** — any accounts currently being researched (with spinning indicators)
- **Recent Accounts** — your last 8 researched accounts as cards with status badges

Click any account card to jump directly to its dossier.

---

## Accounts

The Accounts page shows all researched companies as a card grid.

### Features

- **Search** — filter accounts by name, URL, or industry (appears with 4+ accounts)
- **Status badges** — Complete (green), Researching (blue pulse), Failed (red), Pending (gray)
- **Time stamps** — shows how recently each account was updated
- **Delete** — hover over a card to reveal the delete button (trash icon)

Click any card to open the account detail.

---

## Account Detail

The account detail page is a scrollable dashboard with everything you need for sales prep.

### Sections (top to bottom)

#### KPI Cards
Four cards across the top: Industry, Employees, Revenue, Founded/HQ.

#### Discovery & Demo Tabs
Two tabs for your sales cycle workflow:

**Discovery Tab:**
- **Discovery Prep Notes** — add notes with intel, observations, and meeting context. These feed directly into guide generation. Most recent notes are prioritized.
- **Discovery Guide** — click "Create Discovery Guide" to generate an AI-powered prep document using your deep research + prep notes. The guide includes:
  - Call objective and hypothesis
  - Current state hypothesis by domain
  - Consultative discovery questions (verbatim-ready)
  - Differentiated point of view
  - Preliminary demo recommendation
  - Watch-outs
- **Transcripts** — upload discovery call transcripts (.md or .txt). Click "Coaching" to get AI analysis comparing the transcript against your guide.

**Demo Tab:**
- **Demo Prep Notes** — same as discovery, but these feed into demo guide generation
- **Demo Guide** — generated from deep research + demo notes + latest discovery transcript
- **Transcripts** — upload demo recordings for coaching analysis

#### Intelligence Confidence Radar
Radar chart showing confidence levels across all 6 research sections.

#### Executive Leadership
Cards showing key executives with initials avatars, titles, and tenure.

#### ServiceNow Opportunities (Priority Ranked)
Opportunities sorted by maturity (early = highest upside first). The top opportunity is highlighted. Each shows:
- Product name and maturity badge
- Pain points specific to this company
- Talk tracks for conversations

#### Competitive Intelligence
Competitor products with vendor, category, displacement opportunity, and ServiceNow advantage.

#### Technology Landscape (collapsed by default)
Tech stack, cloud providers, ITSM/ITOM/CSM platforms, SaaS tools — all as expandable tag lists.

#### Business Summary (collapsed by default)
Company description, products, target markets, recent news.

#### Risk & Signals
Red flags and green flags in side-by-side cards, plus job posting signals.

### Actions (top right)

- **Re-research** — run fresh research with `force_refresh` (navigates to Deep Research page with progress)
- **Notes** — go to the full notes page for this account
- **Export .md** — download the complete dossier as markdown
- **Export PDF** — download as formatted PDF
- **Delete** — remove the account and all its data

---

## Account Notes

The full notes page (accessed via the Notes button on account detail) supports four note types:

- **Note** — general observations
- **Transcript** — call transcripts
- **Meeting** — meeting notes
- **Email** — email correspondence

Notes are displayed most-recent-first. You can create and delete notes from this page.

> **Tip:** For guide generation, use the **Discovery Prep Notes** and **Demo Prep Notes** on their respective tabs instead — those are specifically filtered into guide context.

---

## Coaching Analysis

When you view a transcript with coaching, the AI compares it against the latest guide and provides:

- **Overall Score** (0-100)
- **6 Metrics** with progress bars:
  - Guide Adherence
  - Topic Coverage
  - Question Quality
  - Stakeholder Engagement
  - Discovery Depth
  - Next Steps Clarity
- **Strengths** (green), **Improvements** (amber), **Critical Points** (red)
- **Topics Covered vs Missed** as badges
- **Stakeholder Analysis** — engagement level and sentiment per person
- **Full Transcript Viewer** with speaker formatting

Coaching results are cached — viewing the same transcript again loads instantly.

---

## Tips

- **Add prep notes before generating guides** — the AI uses them as context, so notes about recent meetings, emails, or observations make the guide much more relevant
- **Research multiple companies** — the system handles parallel research across accounts
- **Re-research periodically** — company situations change; use the Re-research button to get fresh intel
- **Upload transcripts quickly** — the upload button accepts .md and .txt files directly
- **Use dark mode** — toggle in the sidebar footer for late-night prep sessions
