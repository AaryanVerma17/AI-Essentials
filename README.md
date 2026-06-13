# 🍽️ Recipe Finder - AI-powered Ingredient-Based Recipe Generator

> Bug Busters Assignment Project #2 · Built with the Claude API

---

## What it does

Recipe Finder takes the ingredients you already have at home and instantly generates a complete, step-by-step recipe tailored to your skill level and dietary needs - no sign-up, no account, no friction.

You enter your Anthropic API key, type what's in your fridge, and the AI handles the rest.

---

## Features

- **Ingredient-based generation** - paste any combination of ingredients and get a creative, usable recipe
- **Skill level selector** - Beginner, Intermediate, or Advanced cooking instructions
- **Meal type selector** - Breakfast, Lunch, Dinner, Snack, or Any
- **Dietary restriction chips** - toggle Vegan, Gluten-Free, Keto, Dairy-Free, or Nut-Free as hard constraints
- **Real-time streaming** - the recipe streams word-by-word as the model generates it
- **Bring your own key** - users enter their own Anthropic API key; it's never stored anywhere

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| AI Model | Claude Sonnet (`claude-sonnet-4-6`) via Anthropic API |
| Streaming | Server-Sent Events (SSE) via `ReadableStream` |
| Fonts | Inter via Google Fonts |
| Deployment | GitHub Pages (static, no build step) |

No frameworks. No bundlers. No dependencies. One file.

---

## How to get an API key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up or log in
3. Navigate to **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-api03-...`)
5. Paste it into the API key field on the site

Your key is sent directly to Anthropic's servers and is never stored, logged, or shared.

---

## How I built it

1. **Prompt engineering** - crafted a structured system prompt that constrains the model to use only listed ingredients, respect dietary flags, and output in a consistent emoji-formatted recipe template
2. **Streaming integration** - used the Anthropic streaming API (`stream: true`) with a `ReadableStream` reader to display tokens in real time as they arrive
3. **UI design** - built a three-section static page (hero, generator, footer) with a dark charcoal colour scheme entirely in plain CSS, no framework
4. **Chip toggle system** - dietary restriction pills toggle active state via JS class manipulation and feed directly into the prompt as hard constraints
5. **BYOK model** - users supply their own Anthropic API key via a password input field, keeping the app stateless and free to deploy

---

## Project structure

```
/
└── index.html       # Entire app - HTML, CSS, and JS in one file
└── README.md        # This file
```

---

## How to run locally

No setup needed. Just open the file:

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/recipe-finder.git

# Open in browser
open index.html
```

Or drag `index.html` into any browser window.

---

## Deployment (GitHub Pages)

1. Push `index.html` and `README.md` to a GitHub repository
2. Go to **Settings → Pages**
3. Under **Branch**, select `main` and click **Save**
4. Your live URL will appear within 60 seconds

---

## Example

**Input:**
> Chicken breast, rice, broccoli, soy sauce, garlic, ginger · Intermediate · Dinner · No restrictions

**Output (streamed):**
```
🍽️ Garlic Ginger Teriyaki Chicken Bowl

⏱️ Prep: 10 min | Cook: 25 min | Serves: 2

📋 INGREDIENTS
• 2 chicken breasts, sliced thin
• 1 cup jasmine rice
• ...

👨‍🍳 INSTRUCTIONS
1. Cook rice according to packet instructions...
...

💡 TIP
Slice the chicken against the grain for maximum tenderness.
```

---

## Acknowledgements

- [Anthropic Claude API](https://www.anthropic.com) — the AI backbone
- [Inter typeface](https://fonts.google.com/specimen/Inter) — typography
- Bug Busters cohort — for the project brief