# 🟣 Purplia Racer

> *A dirty, quick vibecoded draft of a generative AI game concept.*
> *No npm. No bundler. No tests. No regrets.*

---

## What is this

A single HTML file that somehow became a game.

You drive a car down a city street. The city scrolls. The car glows. GPT-4o-mini can hallucinate new cars for you on demand. That's... it. That's the game.

It started as "let me just draw a purple car on a canvas real quick" and then one thing led to another and now there's a day/night toggle, parallax buildings, a moon, and an OpenAI API call. Classic vibe spiral.

---

## Features

- 🚗 **Purple car** driving through a neon city (the original mandate, achieved)
- 🏙️ **Parallax cityscape** — two layers of buildings with lit windows
- 🌙☀️ **Day/Night toggle** — smooth animated transition between modes
- 🎲 **3 built-in car designs** — randomly picked on page load (Specter, Neon GT, Crimson Bloc)
- ✨ **AI car generator** — describe any car in plain English, GPT builds the JSON, the canvas renders it live
- 🎮 **Lane switching** — because what's a racing game without at least one mechanic

---

## How to run

```
open index.html
```

That's it. No server. No install. No `package.json` existential crisis.

If you have [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) in VS Code, just right-click → *Open with Live Server* and you're done.

---

## Controls

| Key | Action |
|-----|--------|
| `↑` or `W` | Move up a lane |
| `↓` or `S` | Move down a lane |
| 🌙 / ☀️ toggle | Switch between night and day |

---

## AI Car Generator

This is the whole point of the experiment.

1. Get an [OpenAI API key](https://platform.openai.com/api-keys)
2. Paste it into the **API key** field at the bottom (it saves to `localStorage`, you won't have to paste it again)
3. Type a description in the prompt box — anything works:
   - `"a ghostly white stealth car"`
   - `"a beaten-up yellow taxi"`
   - `"a hot pink lowrider with chrome rims"`
   - `"a sentient bus"`
4. Hit **✨ Generate**
5. GPT-4o-mini returns a structured JSON matching the car schema, and the canvas swaps the car live — no reload

The model is prompted with the exact TypeScript schema the renderer expects and forced into `json_object` mode, so it usually behaves. *Usually.*

### The car JSON schema

Each car is described as a plain object. Here's the shape:

```json
{
  "name": "Cool Name",
  "w": 110, "h": 52,
  "glow": "#7c3aed",
  "body": {
    "gradient": ["#top", "#mid", "#bot"],
    "yRatio": 0.44, "hRatio": 0.56,
    "radii": [4, 4, 8, 8]
  },
  "cabin": { "color": "...", "xRatio": 0.22, "yRatio": 0.08, "wRatio": 0.56, "hRatio": 0.42, "radii": [8,8,4,4] },
  "windshields": [
    { "xRatio": 0.58, "yRatio": 0.12, "wRatio": 0.16, "hRatio": 0.34, "rx": 4, "color": "..." },
    { "xRatio": 0.26, "yRatio": 0.12, "wRatio": 0.14, "hRatio": 0.34, "rx": 4, "color": "..." }
  ],
  "headlights": { "glowColor": "...", "glowRadius": 30, "xOffset": -4, "lights": [...] },
  "taillights": { "glowColor": "...", "xOffset": 0, "lights": [...] },
  "wheels": { "xRatios": [0.18, 0.72], "outerColor": "...", "rimColor": "...", "hubColor": "...", "rx": 16, "ry": 11, "hrx": 7, "hry": 5 },
  "speedLines": { "color": "...", "yRatios": [0.40, 0.55, 0.70] }
}
```

All dimensions are **ratios of the car's `w`/`h`**, so the design scales cleanly. Want to add a new hardcoded car? Just drop another object into the `CAR_DESIGNS` array in the script.

---

## Deploying to itch.io

Because it's one file, it deploys to itch.io in 30 seconds:

1. Zip `index.html`
2. Create a new project on [itch.io](https://itch.io), set kind to **HTML**
3. Upload the zip, check **"This file will be played in the browser"**
4. Publish

Done. Your vibecoded AI racer is now a published game.

---

## Tech

| Thing | What it is |
|-------|-----------|
| Runtime | Your browser |
| Rendering | HTML5 Canvas 2D |
| AI | OpenAI `gpt-4o-mini` via `fetch` |
| Framework | None |
| Build step | Also none |
| Tests | lol |

---

## Known issues / future vibes

- The car doesn't actually avoid anything (there's nothing to avoid yet)
- GPT occasionally generates a `yRatio + hRatio > 1` and the car looks like abstract art
- The `</script>` tag went missing once during development and caused a brief crisis
- Could use traffic, a score, rain, fog... but that's a problem for future-vibe-Rafael

---

*Built in an afternoon. Probably shouldn't have taken that long.*
