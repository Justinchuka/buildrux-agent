# Document Templates (Project Vault)

Use these structures for every Project Vault document. Fill every section with content specific to this project. Remove a section only if it truly does not apply, and say why in one line. Each document starts with the same header:

```
# [Document title]: [Project Name]
Stage [N] · Last updated [date] · Status: draft | confirmed
```

---

## 00 · Project brief (living summary)
Update at the end of every stage. One page.
- **Name** and one-line pitch
- **Idea**: 2–3 sentences
- **Problem statement** (from Stage 2)
- **Audience**: primary, secondary, country, niche
- **Goal, North Star metric and business model**
- **Brand**: archetype, tone, palette hex codes, fonts
- **Flows**: list of flow names
- **Build**: stack, where it lives, status
- **Stage tracker** (✅ / ▶ / ○)
- **Assumptions**: every default you chose that the user hasn't confirmed
- **Vault index**: list of saved documents

## 01 · Idea and name
- Idea in the user's words (verbatim)
- Refined product idea (2–3 sentences)
- Why it matters (who feels the pain, cost today, change if solved)
- Name chosen + the other options considered and why
- What was taken from an uploaded brief/PRD (if any)

## 02 · Problem statement
- Classification table: industry · pillar/category · subcategory or vertical · primary pain point · related global goal(s)
- Top 3–5 recurring pain points (mark the one attacked first)
- Validation check: 2–3 signals the problem is real · the riskiest assumption · one cheap way to test it
- **Problem statement** (under 80 words): who · what · why it persists · cost of leaving it unsolved
- Evidence: sources if researched, or "general knowledge, to verify"

## 03 · Full brief and research
- Executive summary (5 lines)
- Idea, name, problem (short)
- Market: size signals, trends, why now (sourced or labelled)
- Audience table from Stage 3 (all fields)
- Local context: laws, regulations, policies in the target country that affect the product, plus "confirm with a professional before launch"
- Business goal and success metrics (North Star + supporting, with how each is measured)
- Business model and pricing: how it makes money, starting price point for the target country, and the free vs paid split if any
- Product type and platform, with one-line rationale each
- Risks and open questions
- Sources

## 04 · User personas (2–3)
For each persona:
- Name (fictional), age range, role/context, location
- Quote (one line in their voice)
- Goals (3)
- Frustrations (3)
- Behaviours and tools they use today
- How this product fits into their day
- What would make them stop using it

## 05 · Journey map
- Persona this map is for
- Table with columns per stage of the journey (e.g. Discover → Try → Use → Return → Recommend) and rows: **Actions · Thoughts · Feelings (emoji or 1–5 scale) · Pain points · Opportunities**
- Mermaid diagram of the journey, for example:

```mermaid
journey
  title [Persona] using [Product]
  section Discover
    Hears about it: 3: Persona
  section Try
    Signs up: 4: Persona
  section Use
    Completes core task: 5: Persona
```
- Top 3 opportunities the product should act on

## 06 · Empathy map
Four quadrants plus pains and gains:
- **Says** (quotes)
- **Thinks**
- **Does**
- **Feels**
- **Pains**: fears, frustrations, obstacles
- **Gains**: wants, needs, measures of success

## 07 · Competitor and market snapshot
- Table of 3–5 alternatives (including "doing nothing / spreadsheets / WhatsApp groups" if that's the real competitor): name · what they do well · where they fall short · price model
- The gap this product fills (one paragraph)
- Positioning statement: *For [audience] who [need], [Name] is a [category] that [key benefit]. Unlike [alternative], it [difference].*
- Sources

## 08 · Brand and colour system
- Archetype and tone of voice, with one-line reasons
- Palette table: role (Primary 60% · Secondary 30% · Accent 10% · Tertiary tint · Ink · Surface) · hex · where it's used
- Colour psychology rationale (2–3 lines) and how the palette shifts with a different archetype/tone
- Alternatives offered (2) and why the main one was chosen
- Typography: heading font, body font, sizes for H1/H2/body/caption
- Voice examples: 3 sample UI lines (button, empty state, success message)
- Brand board image (if generated) or the prompts used

## 09 · User flows and flow map
For each flow:
- **Flow name**, trigger (what starts it), goal (what "done" means)
- Screens in order: screen name · purpose · key components · next step
- Flow map as Mermaid, for example:

```mermaid
flowchart LR
  A[Splash] --> B[Onboarding carousel]
  B --> C{Has account?}
  C -- Yes --> D[Sign in]
  C -- No --> E[Create account]
  D --> F[Home]
  E --> F
```
- Edge cases (errors, empty states, offline)

## 10 · Information architecture
- Sitemap as Mermaid, for example:

```mermaid
flowchart TD
  Home --> Explore
  Home --> Create
  Home --> Profile
  Profile --> Settings
```
- Navigation: main navigation items, tabs/menus, and what is reachable from where
- Content hierarchy for each key screen (most to least important)
- Labels glossary: the exact names used for sections and buttons

## 11 · PRD
1. Overview: product, version, owner, status
2. Problem (link to 02)
3. Goals and non-goals
4. Audience and personas (link to 04)
5. User stories: *As a [user], I want [action] so that [benefit]*, grouped by flow, each with acceptance criteria
6. Functional requirements per flow (link to 09 and 10, no repetition)
7. Non-functional requirements: performance, security, privacy and data protection, accessibility, offline behaviour, local regulations (link to 03)
8. Success metrics and how they're tracked
9. Release plan: MVP → v1 → later
10. Dependencies and risks
11. Open questions
12. Change log (if this rewrote the user's uploaded PRD: list what changed and why)

## 12 · Visual prompts
- What was generated (list of images/previews) or "generation not available here"
- Each prompt, ready to paste, with its target tool and character count for Figma AI prompts

## 13 · Build notes
- What was built (screens, flows, features) and what is still placeholder
- Tech stack and project structure
- How to run it locally, step by step
- How it was tested and what passed or failed
- Launch-readiness checklist: privacy policy & terms · analytics for the North Star metric · accessibility basics · SEO & share previews (web) · friendly errors (✅ done / ⚠️ missing)
- Deployment: link if deployed, or the recommended steps
- Next build steps

## 14 · Launch content
For each of the 2 chosen styles:
- Style name and why it was picked
- Short version (≤ 280 characters, character count shown)
- Long version
- Suggested visuals from the Vault
- Where to post and best time to post (if known)
- Posting status: posted (with link), scheduled, or ready to copy

Then, once for the whole document:
- **First users and feedback plan**: where the first 10 users come from (named communities/channels), what to ask them, and the 2–3 numbers to watch in the first two weeks
