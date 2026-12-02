# Aldi: a voice-first symptom card for new mothers

A hackathon prototype that helps women 6 weeks to 12 months after giving birth describe their symptoms by voice or text and turns that into a clear card for their doctor. This repository is the web frontend, which I built.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?logo=react&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)

> **Demo only. Don't enter real health data.** Aldi is a hackathon prototype, not a medical device, and it doesn't diagnose anything.

## Result

**Shared 3rd place (one of three 3rd-place teams) out of 49 teams** at Women Who AI Buildathon × Lovable (15 November 2026), a women's AI hackathon focused on women's health. Built by a team of four (see [Team](#team)).

Live demo (published from this repository): https://design-continuation-studio.lovable.app

## Screenshots

![Aldi sign-in screen with a daytime sky](docs/screenshots/login-day.png)
*Sign-in screen with the daytime sky. The "Деморежим" panel signs in to fictional demo accounts ("Вымышленные данные для показа": invented data for the demo).*

![Aldi design-system page with the 3D night sky](docs/screenshots/design-system-night.png)
*Design-system page at night: quote-backed card fields ("Не указано" for missing, "⚠ Проверьте" for uncertain), the urgent-help banner that offers to call 103 or 112, and the colour tokens. The sky, hills and grass are a real-time WebGL scene.*

These were captured from a local run without the backend, so they show only the screens that work on their own (see [How to run](#how-to-run)).

## What Aldi does

**For the patient** (all interface text is in Russian and uses the polite "Вы"):
- She talks to a multilingual voice agent, or types, about how she feels.
- Aldi builds a **doctor card** from her words. Every line on the card has to be backed by a quote from the patient; missing information shows as "Не указано" and uncertain information as "⚠ Проверьте". Aldi never offers a diagnosis.
- If something sounds urgent, a red banner tells her to call 103 or 112 straight away.
- She can edit the card, send it to her clinic, or delete it.

**For the doctor:** a separate cabinet (`/cabinet`) with clinic-code sign-in, a link and QR code to give patients, a list of received cards, and an A4 print view.

**Privacy by design:** every browser tab title is just "Aldi", and no medical words appear in URLs or browser history.

## Architecture

| Part | What it is | Who built it |
|---|---|---|
| Frontend (this repo) | TanStack Start, React 19, Tailwind CSS v4. Animated sky with React Three Fiber, Drei and post-processing. Voice UI with `@elevenlabs/react`. | Feruza (me) |
| Backend API | A separate service (not in this repo) for sign-in, intakes, cards, sharing with the doctor, translation and voice sessions. All screens, including the doctor cabinet, call it under `/api/...`. | Marzhan |
| Voice agent | ElevenLabs conversational agent; the frontend gets a signed session URL from the backend. | Dilyara |
| Multilingual model and 3D | The dataset that made the model multilingual, and the 3D model. | Aizere |

An earlier version of the doctor cabinet stored cards in Supabase. The Supabase files (`src/integrations/supabase/`, `drizzle/`, `.env`) are left over from that version and aren't used by the current screens. The `.env` file holds only Supabase's **publishable** key and project URL, which are meant to be public.

## How to run

Tested on Linux with Node.js 26.14.0 and Bun 1.4.5. The repo pins exact dependency versions in `bun.lock`, so install with Bun:

```bash
git clone https://github.com/BLESSING-F/aldi-postpartum-app.git
cd aldi-postpartum-app
npm install -g bun                # or install Bun from bun.sh
bun install --frozen-lockfile
bun run test                      # 25 tests in 6 files, all pass
bun run build                     # production build
bun run dev                       # local dev server; open the URL it prints
```

**What works without the backend:** the sign-in screen (`/login`; add `?time=day`, `?time=dawn` or `?time=night` to try the sky), and the design-system page (`/styleguide`). All other screens, the demo sign-in and the voice agent need the backend API, which isn't part of this repo. In development, `/api` is proxied to `http://localhost:3000`, or to the address in the `API_PROXY` environment variable. Without a backend, sign-in doesn't work.

The dev server also loads the sky's cloud and orb textures from the published app (`/__l5e`), so the sky needs an internet connection.

## Limitations

- **Prototype, not a medical product.** It was built during a hackathon. It hasn't been tested with patients or clinicians, and it doesn't diagnose.
- **The backend isn't here.** This repo can't run the full patient flow by itself; see [How to run](#how-to-run).
- **The demo accounts are public.** The one-tap demo sign-in uses a shared password that is part of the frontend code, so anyone can open the demo doctor's cabinet. That's fine for invented data only, which is why real health data must not be entered.
- **Most of the code is AI-generated** (see [AI use](#ai-use)). I directed and reviewed it, but it hasn't had a full manual code review.
- **Linting:** `bun run lint` reports about 1,550 issues, almost all Prettier formatting (1,543). The tests and the build pass.
- Smoothness of the 3D sky on real phones was never measured; the screenshots come from software rendering.

## Team

| Name | Role |
|---|---|
| Feruza Shamshimetova | Frontend and website design (this repository) |
| Marzhan Mamatova | Backend, and connecting the pieces of the project |
| Dilyara Vakhitova | Concept and the voice agent |
| Aizere Dayletbayeva | 3D model, and the dataset that made the model multilingual |

**My part:** I built the frontend and designed the website: the patient screens, the living-sky look, the quote-backed card UI, the doctor cabinet and the demo mode.

## What I learned

- How to integrate a voice agent into a user interface: session handling, call states, and an orb that reacts to the call's volume.
- Prompt engineering: I built the frontend by describing screens and design rules to an AI app builder, then checking and refining what it produced.
- How a multilingual model is tuned, by seeing how my teammates did it.

## AI use

I built the frontend with [Lovable](https://lovable.dev), an AI app builder: I wrote the prompts and set the design direction, and checked the results. That is why most commits in this repo are authored by Lovable's bot. The backend-integration commits were made with help from Claude. This README was drafted with Claude's help, and every statement in it was checked against the code and a local run.

## License

No license yet: all rights reserved by the team until we agree on one. Please ask before reusing the code.
