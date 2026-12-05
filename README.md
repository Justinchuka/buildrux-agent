<p align="center">
  <a href="SKILL.md"><img src="https://img.shields.io/badge/SKILL.md-view-2D5BFF?style=flat-square&labelColor=14151A" alt="View SKILL.md"></a>
  <a href="references/"><img src="https://img.shields.io/badge/Reference%20Guides-8%20files-2D5BFF?style=flat-square&labelColor=14151A" alt="Reference guides"></a>
  <a href="examples/sample-session.md"><img src="https://img.shields.io/badge/Sample%20Session-read-2D5BFF?style=flat-square&labelColor=14151A" alt="Sample session"></a>
  <a href="evals/test-prompts.md"><img src="https://img.shields.io/badge/Test%20Evals-15%20prompts-2D5BFF?style=flat-square&labelColor=14151A" alt="Test evals"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2D5BFF?style=flat-square&labelColor=14151A" alt="MIT licence"></a>
</p>

<p align="center">
  <img src="assets/banner.svg" alt="BuildrUX: idea in, launch-ready product out" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Agent%20Skill-SKILL.md-CDF851?style=for-the-badge&labelColor=14151A" alt="Agent Skill">
  <img src="https://img.shields.io/badge/Stages-8-2D5BFF?style=for-the-badge&labelColor=14151A" alt="8 stages">
  <img src="https://img.shields.io/badge/Vault-15%20docs-5B4EE4?style=for-the-badge&labelColor=14151A" alt="15 documents">
  <img src="https://img.shields.io/badge/AI%20key-not%20needed-FF6B5B?style=for-the-badge&labelColor=14151A" alt="No extra API key needed">
  <img src="https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge&labelColor=14151A" alt="MIT licence">
</p>

<p align="center">
  <b>Idea in. Launch-ready product out.</b><br>
  An autonomous agent skill that takes one person from a rough idea, or no idea at all,<br>
  to a researched, branded, documented and built product, with launch posts ready to share.
</p>

---

## <img src="assets/logo.svg" width="26" align="top" alt=""> What it is

**BuildrUX** is an agent skill: a set of instructions your AI assistant follows to act as a product team. It runs a guided, 8-stage journey (idea, problem, audience, theme, flows and PRD, visuals, build, content) and saves every document it produces into a **Project Vault**, so nothing gets lost and anyone can pick up where you left off.

It's the method behind the BuildrUX app, packaged so you can use it inside the AI tool you already work in.

## 🎯 The problem it solves

Turning an idea into a product usually means jumping between a dozen tools and templates: a brainstorm here, a persona there, a half-finished PRD, colours picked on a whim, a build that doesn't match the plan, and launch posts written at midnight. Steps get skipped, decisions get lost, and the product drifts from the problem it was meant to solve.

BuildrUX keeps one thread from the first sentence of your idea to your launch post, so every stage builds on the last.

## ⚡ Why it's useful

- **You answer a few questions; it does the heavy lifting.** It pre-selects sensible answers at every step, and you adjust only what you want.
- **Real documents, not chat scrollback.** Brief, personas, journey map, empathy map, flow maps, sitemap, PRD, brand system, build notes and launch posts are each saved as their own file.
- **It builds in the tool you're in.** In Claude it builds in Claude, in Codex it builds in Codex, and so on.
- **It asks before big moves.** Generating document packs, building, deploying and posting all wait for your yes.
- **Honest by design.** If your tool can't generate images, run code or search the web, it tells you and hands you a ready-to-paste alternative.

## 🧩 What it can do

<p align="center">
  <img src="assets/stages.svg" alt="The 8 BuildrUX stages" width="100%">
</p>

| Stage | What you get |
|---|---|
| **0 · Start** | One question: *"Do you have an idea, or would you like me to suggest one?"* |
| **1 · Idea** | Brainstorm, 5 name ideas built from your idea, refined pitch, "why it matters", optional brief/PRD upload. Or 3 ideas suggested by industry, vertical, global goal or a roll of the dice |
| **2 · Problem** | Industry, pillar, vertical, pain points, validation check, problem statement |
| **3 · Audience** | Audience, country and local laws, business model, metrics, product type, plus a 5-document pack (brief and research, personas, journey map, empathy map, competitor snapshot) |
| **4 · Theme** | Brand archetype, tone of voice, 60-30-10 palette with hex codes, fonts, brand board |
| **5 · Flows & PRD** | User flows with flow maps, information architecture with a sitemap, and a PRD (written, or yours rewritten) |
| **6 · Visuals** | Screen previews and mock-ups, or ready-to-paste Figma AI and image prompts |
| **7 · Build** | Build plan → your go-ahead → the MVP built, tested, launch-checked and optionally deployed |
| **8 · Content** | 2 launch-post styles, each in a short and long version, plus a first-users plan; posts only with your approval |

<p align="center">
  <img src="assets/vault.svg" alt="The Project Vault: 15 documents" width="100%">
</p>

## 🛠 How it works

1. You say something like *"I want to build an app"*, or *"BuildrUX"*.
2. BuildrUX introduces itself, lists the 8 stages, and waits for **proceed**.
3. Each stage starts with a progress tracker, does its work, shows you its picks, and saves its documents.
4. You steer with simple commands: **next**, **back**, **edit [thing]**, **status**, **skip**, **pause**.
5. If you change something early (say, the country), it updates every later decision and document that depends on it.

## 👥 Who it's for

Founders and indie hackers, product designers, students and bootcamp learners, agencies prototyping for clients, and anyone with an idea who wants a structured path from "what if" to "it's live".

## ✨ What makes it different

- **End to end in one thread**: from the first idea through the build to launch posts, in a single guided conversation.
- **Pre-selects instead of interrogating**: decisions are made for you and can be adjusted, not asked as blank questions.
- **Every artefact is its own file**, numbered and kept in sync, so it hands over cleanly to another builder.
- **Built-in fallbacks** for tools without image generation, code execution, web search or social posting.
- **Doesn't force creative ideas into business boxes**: a book club, a habit tracker or a playlist app gets classified as what it is.

## 📦 Installation and use

The skill follows the open **Agent Skills** convention: a folder with a `SKILL.md` (YAML front matter plus instructions) and supporting files.

**Claude (web, desktop and mobile apps)**
1. Download `buildrux.skill` (it's a ZIP of the `buildrux/` folder). If you cloned this repo, zip the `buildrux/` folder itself so the ZIP contains `buildrux/SKILL.md`.
2. In Claude, go to **Customize → Skills**, click **+**, then **+ Create skill → Upload a skill**, and upload the ZIP. Code execution must be on. Full guide: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
3. Start a new chat and say *"BuildrUX"* or *"I want to build an app."*

**Claude Code**
Copy the folder to `~/.claude/skills/buildrux/` (all your projects) or `.claude/skills/buildrux/` (one project), then ask for BuildrUX or type `/buildrux`. Docs: [Claude Code skills](https://code.claude.com/docs/en/skills).

**Other AI tools (Codex, Google AI Studio, OpenCode, Cursor, …)**
If the tool supports Agent Skills, install the folder the way its documentation describes. If not, paste the contents of `SKILL.md` into its custom instructions, system prompt or project instructions, and attach the files in `references/`.

## ✅ Supported platforms

| Platform | Status |
|---|---|
| Claude (apps and Claude Code) | Designed for it; should work, unverified as an installed skill |
| Codex, Google AI Studio, OpenCode, Cursor | Should work via Agent Skills support or pasted instructions; unverified |
| Any chat-only assistant | Works for planning and documents; builds become ready-to-paste prompts |

## 🗂 Repository contents

```
buildrux/
├── SKILL.md                            The agent's full instructions (intro, rules, Stages 0–8, Project Vault)
├── references/
│   ├── document-templates.md           Structures for all 15 Project Vault documents
│   ├── classification-guide.md         Industries, verticals, UN goals, consumer categories, classification rules
│   ├── naming-guide.md                 How names are built from your idea's own words
│   ├── brand-and-colour-system.md      Colour families, 12 archetypes, 8 tones, 60-30-10 rules, fonts
│   ├── flow-patterns.md                Onboarding flow, core flows by domain, flow-map and sitemap conventions
│   ├── visual-prompt-recipes.md        Brand board, mock-up and Figma AI prompt recipes
│   ├── content-styles.md               The 6 launch-post styles, lengths and posting checklist
│   └── environment-adaptation.md       Capability checks and fallbacks for each kind of AI tool
├── examples/
│   └── sample-session.md               Illustrative session from intro to Stage 2
├── evals/
│   └── test-prompts.md                 15 test scenarios with expected behaviour
├── assets/                             Logo, banner and README graphics (SVG)
├── README.md
└── LICENSE                             MIT
```

## 💬 Example prompts

- *"BuildrUX. I have an idea for a cold-room booking app for small farmers."*
- *"I want to build something but I don't have an idea. Suggest one around education."*
- *"Here's my PRD. Start BuildrUX at the flows stage."*
- *"Roll the dice and give me a product idea for climate action."*
- *"Take my habit-tracker idea from problem statement to a built MVP."*
- *"status"* (mid-journey, to see progress and your Project Vault)

## ⚠️ Known limitations

- Image generation, interactive previews, building, deploying and posting depend on what your AI tool supports. Otherwise you get ready-to-paste prompts.
- Market, competitor and legal research is only as current as your tool's web access. Without it, those parts are labelled "general knowledge, to verify".
- Laws and regulations it mentions are a starting point, not legal advice.
- Pain points, personas and research are generated fresh for each idea, not drawn from a fixed database, so check the key facts.

## 🤝 Contributing

Found a stage that misbehaves, or have a better template? Open an issue with the prompt you used, what happened, and what you expected (the scenarios in `evals/test-prompts.md` are a good starting point). Pull requests that improve templates, add flow patterns or tighten fallbacks are welcome.

## 📄 Licence

MIT © 2026 Justin Chuka Aboh. See [LICENSE](LICENSE).

<p align="center">
  <img src="assets/logo.svg" width="56" alt="BuildrUX logo"><br>
  <sub><b>BuildrUX</b> · from idea to launch, one guided journey</sub>
</p>
