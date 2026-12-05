# Flow Patterns (Stage 5)

## Flow 1: Launch & onboarding (every product)
1. **Splash screen**: centred logo, product name, tagline, short loading indicator.
2. **Onboarding carousel**: 3 swipeable cards with the value proposition (one benefit each), progress dots, Skip and Get Started; optionally "What brings you here?" to tailor the experience.
3. **Notification setup**: why notifications help (one line), permission request, choose channels (push, email, SMS) and quiet hours; "Maybe later" always available.
4. **Account setup and sign-in**: sign up/sign in (email, phone, Google/Apple where it fits the audience), basic profile, role or preferences.

Adapt the wording and steps to the audience. A consumer app may skip roles; a business tool may add a workspace or team step. In markets where phone numbers are the norm (e.g. much of Africa and Asia), offer phone + OTP sign-in.

## Core flow patterns by domain (pick 3–4 that fit, then rename them for this product)
| Domain | Typical core flows |
|---|---|
| Finance / fintech | identity verification (KYC) and account setup · add money / payments · transactions and alerts · statements and reconciliation |
| Health | patient intake and consent · booking and consultation · records, prescriptions and results · follow-up and reminders |
| Logistics / delivery | create a shipment or order · route and dispatch · live tracking and exceptions · proof of delivery and payment |
| Real estate / rentals | list a property · search, tour and apply · agreement and deposit · maintenance and rent |
| Agriculture | farm or plot setup · planning and monitoring · harvest and storage · selling and distribution |
| E-commerce / retail | catalogue and product pages · cart and checkout · order fulfilment and tracking · returns and refunds |
| Energy / climate | asset or meter setup · usage monitoring · alerts and optimisation · reporting and certificates |
| Education | placement / diagnostic · learning path and lessons · practice, grading and feedback · progress and certificates |
| Media / creators / books | discover and browse · save, collect and organise · create or share · community and recommendations |
| Productivity / lifestyle | capture (task, note, habit) · plan the day/week · reminders and streaks · review and insights |
| Food & dining | discover meals or recipes · order or plan · cook or track · review and reorder |
| Travel & events | search and discover · book and pay · trip/event day (tickets, check-in) · review and share |
| Sports & fitness | set goals and plan · log workouts · progress and streaks · community and challenges |
| SaaS / B2B tools | workspace and team setup · core work object (create, edit, collaborate) · alerts and automation · reports, billing and audit |
| Legal / civic / nonprofit | intake and eligibility · case or request tracking · documents and signatures · outcomes and reporting |

## Screens
- Aim for **10–12 screens** across all flows for an MVP (Flow 1 usually takes 3–4).
- For each screen: name · purpose (one line) · key components (3–6) · where the user goes next.
- Always cover: an **empty state** for the main list, an **error state** for the main action, and **offline/slow network** behaviour if the audience needs it.

## Flow map conventions (Mermaid)
- One `flowchart LR` per flow. Rectangles for screens, `{diamonds}` for decisions, labelled arrows for outcomes.
- Show the happy path left to right; branch errors and alternatives downwards.
- Keep labels identical to the screen names in the list.

```mermaid
flowchart LR
  A[Browse cold rooms] --> B[Room details]
  B --> C{Available on date?}
  C -- Yes --> D[Book and pay]
  C -- No --> E[Join waitlist]
  D --> F{Payment ok?}
  F -- Yes --> G[Booking confirmed]
  F -- No --> H[Retry payment]
  H --> D
```
*(Illustrative example.)*

## Information architecture conventions
- Sitemap as `flowchart TD`, grouped by main navigation section.
- Main navigation: 3–5 items for mobile tab bars, up to 7 for web sidebars.
- Every screen reachable in ≤ 3 taps/clicks from Home, or explain why not.
- One name per concept everywhere (don't mix "Bookings", "Reservations" and "Orders" for the same thing).
