# Visual Prompt Recipes (Stages 4 and 6)

Use these when the current environment cannot generate images or previews itself. Always fill in the real project name, hex codes, fonts, flows and screens. Never leave placeholders in what you hand the user.

## Brand board: ChatGPT / Gemini image (Stage 4)
Start the prompt with this instruction (for ChatGPT):
> *Before generating, ask me: "Do you have a logo you'd like me to use? If yes, upload it now; if not, reply 'proceed' and I'll design one."*

Then:
> Create a photorealistic brand board for **[Name]**, a [one-line description] for [audience]. Brand archetype: [archetype]. Tone: [tone].
> Palette (60-30-10): Primary [hex] (60%), Secondary [hex] (30%), Accent [hex] (10%), Tertiary [hex], Ink [hex], Surface [hex]. Show six physical colour swatches labelled with these exact hex codes.
> Include: a logo lockup for "[Name]", a typography specimen ("Aa" in [heading font] and [body font]), two UI cards from the app using the palette, and a laptop + phone showing the app.
> Style: [Variation 1: minimalist editorial flat-lay on warm stone, soft daylight, 45° angle] OR [Variation 2: cinematic 3D spatial grid, dark slate, rim lighting].
> Landscape 16:9. Only these words may appear: the brand name, "Aa", "123", and the hex codes. No other text.

## Device mock-up (Stage 4 or 6)
> A clean product mock-up of **[Name]** on a [phone / laptop / both], showing the [screen name] screen: [3–5 key components]. Colours: Primary [hex], Accent [hex], Surface [hex], Ink [hex]. Font: [font]. Real-looking interface, no lorem ipsum, minimal readable text. Soft studio light, neutral background, 16:9.

## Figma AI: one prompt per flow (Stage 6)
Rules: Figma AI rejects prompts over **2,000 characters**, so write one prompt per flow (aim for 1,300–1,800 characters) and show the character count. Each flow goes in its own section.
> Create a Figma section named "Flow [N] – [Flow name]" for **[Name]** ([platform], [frame size e.g. 390×844]).
> Place an overview card at top-left: goal "[goal]", trigger "[trigger]".
> Lay out [n] frames left to right, 48px apart, in order: [Screen 1]: [components]; [Screen 2]: [components]; …
> Use Auto Layout, 8px spacing scale, [radius]px corners. Colours: Primary [hex], Secondary [hex], Accent [hex], Surface [hex], Ink [hex]. Fonts: [heading]/[body].
> Add prototype links between the main buttons in order.

If the user has many flows, give a "next prompt" for each so they can paste them one after another.

## Multi-screen showcase (Stage 6)
> A presentation image of **[Name]** showing [3–5] key screens side by side on phones (or a laptop + phones): [screen names]. Exact colours [hex list], fonts [fonts]. Real interface details from these screens: [components]. Clean gradient background in [tertiary hex]. 16:9.

## Clickable preview (Stage 6, when HTML/artifacts are available)
Build one HTML page with the 3–5 key screens as phone-sized frames, the brand colours and fonts, and working navigation between screens (buttons switch the visible screen). Use realistic sample content for this idea. Save it to the Vault.
