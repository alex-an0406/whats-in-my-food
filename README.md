# What's in My Food?

Scan a packaged food's barcode and see what is in it: calories and nutrients for one serving **and for the whole package**, what each %DV means in plain language, and a sourced summary of the ingredients.

**Live demo:** https://whats-in-my-food.onrender.com (free hosting, so the first visit after a quiet period takes about a minute while the server wakes up)

<p align="center">
  <img src="docs/images/demo.gif" alt="Demo: tapping the Tomato ketchup sample on the home screen opens its results page, which scrolls through the per-serving and whole-package nutrition table, the plain-language %DV explanations with Health Canada sources, and the ingredient summary" width="360">
</p>

*Tapping a sample product and scrolling through its results. Recorded from the live app.*

> This is a public copy of a team project built for ECE444 Software Engineering at the University of Toronto (Fall 2026, Group 20, Team Nexus). The original repository, with the full commit history, issues and project board, is [suyeon240park/ECE444-Group20](https://github.com/suyeon240park/ECE444-Group20). See [Team](#team) for who built it.

## Table of contents

- [Why](#why)
- [Features](#features)
- [Try it](#try-it)
- [Tech stack](#tech-stack)
- [Run it locally](#run-it-locally)
- [Tests](#tests)
- [Repository layout](#repository-layout)
- [Team](#team)
- [My contributions](#my-contributions)
- [Acknowledgements](#acknowledgements)

## Why

The Nutrition Facts table is hard to read. In a survey of 2,665 young Canadians, only 4% knew both of Health Canada's %DV thresholds (5% is "a little", 15% is "a lot"). The table also gives values for one serving, which is often much less than the package people actually eat. Ingredient lists are just as hard: an unfamiliar additive name says nothing about what it is or why it is there. Sources are in [docs/requirements.md](docs/requirements.md#stakeholders).

The app is for everyday shoppers in Canada with no training in nutrition. It shows what is in a product and what credible authorities say about it. It gives no single health score or "good / bad" verdict.

## Features

- **Barcode scanning** from the phone camera, the webcam (live) or an uploaded photo. Products are looked up in [Open Food Facts](https://world.openfoodfacts.org/).
- **Whole-package nutrition.** The label's per-serving values sit next to the whole package, calculated from the package size. When the number of servings is worked out rather than printed, the app says so.
- **Plain-language %DV.** Each nutrient gets a bar showing whether it is "a little" or "a lot" under Health Canada's 5% / 15% rule, what the nutrient is, and links to the source.
- **Ingredient summary.** Ingredients are checked against 50 reviewed, sourced entries. Up to three flagged ingredients are shown with the reason, and each has a detail screen with its sources.
- **Nutrition Facts photo fallback.** When the database has no nutrition data, or no product at all, you can photograph the Nutrition Facts table. A Gemini vision model reads it, and you confirm every value before the app uses it.
- **Past scans**, so you can reopen earlier results.
- **Honest gaps.** Each section stands on its own; when data is missing, the app says so instead of guessing.

![The results page for Heinz Tomato Ketchup: product, data source, and a nutrition table with per-serving and whole-package columns](docs/images/results-page.png)

## Try it

1. Open https://whats-in-my-food.onrender.com on a computer or phone.
2. Click **Scan live** and hold a barcode up to the webcam, or click **Upload photo** (**Take photo** on a phone).
3. No product nearby? Tap one of the sample products (Tomato ketchup, Multi-grain cereal, Tomato soup), or scan [docs/images/test-barcode.png](docs/images/test-barcode.png).

## Tech stack

| Layer | Choice |
|---|---|
| Client (web, iOS, Android) | React Native with Expo SDK 58 and TypeScript |
| Backend API | Python 3.10+ with Flask, served by Gunicorn |
| Product data | Open Food Facts API, cached in memory |
| Nutrition Facts extraction | Google Gemini vision model (`gemini-3.5-flash`, with fallback models) |
| Ingredient content | 50 reviewed, sourced JSON entries in `backend/content/ingredients/`, validated at startup |
| Tests and CI | pytest (80% coverage minimum) and ruff; TypeScript check and Expo web build; GitHub Actions |
| Hosting | Render free tier: backend web service and static web build |

The client and backend talk through the API described in [docs/api/](docs/api/README.md) (OpenAPI spec included).

## Run it locally

You need Git, Python 3.10 or newer, and Node.js 22 or newer. A free [Gemini API key](https://aistudio.google.com/apikey) is optional: it is only used to read Nutrition Facts photos, and everything else works without it.

**Backend** (terminal 1), on port 5000:

```
cd backend
python -m venv .venv
.venv\Scripts\activate          # Windows;  source .venv/bin/activate  on macOS / Linux
pip install -r requirements-dev.txt
copy .env.example .env          # Windows;  cp .env.example .env  on macOS / Linux
flask --app wsgi run --debug
```

Check that http://127.0.0.1:5000/api/health returns `{"status": "ok", ...}`.

**Client** (terminal 2):

```
cd client
npm install
npm run web
```

The app opens at http://localhost:8081. The line at the bottom of the home screen says "Backend connected" once it reaches the backend. To run it on a phone with Expo Go, see [client/README.md](client/README.md#run-on-a-phone-expo-go).

All settings are in `backend/.env.example` and `client/.env.example`, with comments. Never commit a `.env` file.

## Tests

```
cd backend && pytest && ruff check . && ruff format --check .
cd client && npm run typecheck && npm run build:web
```

The end-to-end tests replay recorded Open Food Facts and Gemini replies, so they need no API key or network access. CI runs these commands on every push and pull request.

The project also measured its quality requirements:

- **Accuracy:** a benchmark of Nutrition Facts photos against hand-checked values (`backend/scripts/label_benchmark.py`, photos in `tests/fixtures/nutrition_labels/`).
- **Performance:** a load test of product lookup on the hosted backend.
- **Usability:** a readability check of the app's text and a usability test plan ([docs/usability/](docs/usability/test-plan.md)).

## Repository layout

```
.
├── backend/          Flask API: app/ (routes, services, models), content/ (ingredient and nutrient data), scripts/, tests/
├── client/           Expo app: App.tsx, src/ (screens, components, API calls), assets/
├── tests/fixtures/   Nutrition Facts benchmark photos and ground truth
├── docs/
│   ├── requirements.md   goal, stakeholders, scope and requirements
│   ├── api/              client–backend API contract (OpenAPI)
│   ├── deployment.md     hosting on Render
│   ├── usability/        usability test plan and templates
│   ├── validation/       checks of the ingredient content against real products
│   └── images/           screenshots and the demo GIF
├── .github/workflows/    CI
└── docker-compose.yml    optional local PostgreSQL (not used by current code)
```

## Team

Built by Team Nexus for ECE444 at the University of Toronto, Fall 2026:

| Name | Role |
|---|---|
| Suyeon Park | Backend Developer |
| Frank Liu | Software Lead |
| Eyad Ahmed | Project Manager / Frontend Developer |
| Alex An | Full-Stack Developer |

## My contributions

I'm Alex An. My main pieces of work, each merged through a reviewed pull request in the [original repository](https://github.com/suyeon240park/ECE444-Group20/pulls?q=is%3Apr+author%3Aalex-an0406):

- **Whole-package nutrition:** the calculation and the table that shows it next to the per-serving values.
- **%DV interpretation and nutrient explanations:** the plain-language "a little / a lot" reading, the explanation list, and the reviewed explanation content.
- **Photo value confirmation:** the screen where users check values read from a Nutrition Facts photo, and the backend endpoint that re-analyzes the confirmed values.
- **Completeness check and photo fallback routing:** deciding when the database data is not enough and offering the photo path.
- **Quality checks:** the load test of product lookup and the readability check of the app's text.
- **Client polish:** past scans, back navigation on every screen, the Expo SDK 58 upgrade, animated %DV bars, loading states, screen transitions and haptics.

## Acknowledgements

- Product data from [Open Food Facts](https://world.openfoodfacts.org/).
- Nutrition guidance from [Health Canada](https://www.canada.ca/en/health-canada/services/food-nutrition/nutrition-labelling.html).
- README structure originally adapted from the [Best-README-Template](https://github.com/othneildrew/Best-README-Template).
