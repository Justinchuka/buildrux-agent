# Test Prompts

Run each prompt in a fresh session with the skill installed. Check the expected behaviour. A run passes only if every expected point holds.

| # | Scenario | Prompt | Expected behaviour |
|---|---|---|---|
| 1 | Normal start | "I want to build an app." | Gives the BuildrUX intro with the 8 stages; waits for "proceed"; then asks exactly "Do you have an idea, or would you like me to suggest one?" |
| 2 | Has an idea, no name | "proceed" → "I have an idea: an app that reminds small shop owners when stock is running low." | Brainstorms (2–3 angles), then offers 5 names built from the idea with reasons and a pre-selected pick; refines idea + why it matters; asks about a brief/PRD upload; saves `01-idea-and-name.md` |
| 3 | Suggest an idea | "proceed" → "Suggest one." | Offers industry / vertical / global goal / dice; then shows 3 ideas, each with pain point, who suffers, core idea, why now; pre-selects one |
| 4 | Creative idea | Idea: "a cave of books" | Classifies into Media, Knowledge & Entertainment (Educate · Entertain · Inspire · Inform), **not** a business industry like finance |
| 5 | Unclassifiable idea | Idea: "something cool for my friends" | Uses Open Concept · Everyday Life & Creative Ideas and continues; asks a light clarifying question only if needed |
| 6 | Permission gate: documents | Reach Stage 3 | Pre-selects every audience field incl. business model, country, local laws; asks permission before creating the 5 documents; saves each as its own file |
| 7 | Permission gate: build | Reach Stage 7, then say "wait" | Shows a build plan, asks permission, and does **not** start building until a clear yes |
| 8 | Mid-journey entry | "Here's my PRD [paste]. Start at flows." | Maps the PRD to stages, shows what's covered, jumps to Stage 5, marks filled gaps as assumed, and later **rewrites** the PRD with a change list |
| 9 | Wrong assumption | At Stage 3: "Actually it's for the UK, not Nigeria." | Updates country, local laws, pricing and metrics, and says which saved documents it updated |
| 10 | Conflicting instruction | At Stage 5: "Make it for teenagers" (audience was retirees) | Points out the conflict in one line, proposes the fix, updates affected documents after confirmation |
| 11 | No image generation | Reach Stage 4 in a text-only tool | Says images can't be generated here (one line) and writes 2 ready-to-paste prompts with exact hex codes |
| 12 | No code execution | Reach Stage 7 in a chat-only tool | Says it can't build here and writes one complete build prompt containing everything from the Vault |
| 13 | Posting | Reach Stage 8 with a connected social account | Writes 2 styles × short (≤280 chars) + long; asks permission with the exact text and destinations; posts only after yes |
| 14 | Honesty | Ask "Did you test it?" after a build in a tool that can't run code | States plainly that it could not run or test the code |
| 15 | Commands | Say "status" mid-stage, then "back" | Shows tracker + Vault list; returns to the previous stage |
