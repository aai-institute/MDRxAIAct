# Medical AI Dashboard Demonstrator (MDR x AI Act)

An educational demo from the appliedAI Institute for Europe. It classifies a photo of a tattoo (real tattoo, sticker, pen drawing or no tattoo) and walks through what the MDR (Medical Device Regulation) and the EU AI Act ask of a medical AI team: data, testing, human oversight and updates.

It is **not a medical device** and gives no diagnosis. A tattoo classifier was chosen on purpose, so the regulation can be explored without the risk of a real medical device.

Status: prototype, work in progress.

Live demo: https://aai-institute.github.io/MDRxAIAct/

## The six screens

Welcome, Explanation, Name, Photo, Results (with Confirm or Retake) and Under the Hood. On the Welcome, Explanation, Photo, Results, Confirm and Under the Hood screens a small glowing (i) button opens a short note linking what the demo shows to the rules. The text of those notes is in one file: `src/config/nuggets.ts`.

Under the Hood has two switches, **Show bias** and **Show drift**, which show what changes when the data is unbalanced or the model is not monitored.

## Run it locally

You need Node.js 20 or newer.

```sh
npm ci
npm run dev      # http://localhost:8080 (check the terminal for the port)
npm run build    # production build into dist/
npm run lint
```

The classifier runs on a separate inference server. In development, requests to `/api/models/` are proxied to it; set `INFERENCE_TARGET` to use your own server. In the production build the server address is set in `src/config/apiBase.ts` and `src/config/huggingface.ts`.

The app is served under the path `/MDRxAIAct/` (see `base` in `vite.config.ts`). If you rename the repository, change it there too.

## Deployment

Every push to `main` builds the app and publishes it with GitHub Pages (`.github/workflows/deploy.yml`).

## What is in the repository

- `src/` the React app (Vite, React 18, TypeScript, Tailwind, shadcn/ui, framer-motion)
- `public/` images, logos and the 3D bear
- `dataset_collection/` notes on how the training and test data were curated
- `tests/` end-to-end tests of the camera path

## Licence and funding

Copyright 2026 appliedAI Institute for Europe gGmbH, licensed under [CC BY-SA 4.0](LICENSE).

The project is part of a two-year programme funded by the Bavarian State Ministry of Digital Affairs, led by the appliedAI Institute for Europe with LMU, TUM and TH Nuremberg. See https://practical-ai-act.eu.

The LinkedIn icon in the footer is from Font Awesome Free 6.7.2 (CC BY 4.0).
