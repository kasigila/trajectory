# Trajectory

A local studio for dated body-weight scenarios. You set a plan with intake and activity assumptions by date, and Trajectory charts what the published Hall dynamic adult model projects from those assumptions, next to the readings you record yourself.

**Live demo: https://kasigila.github.io/trajectory/**

Everything runs in your browser. There is no account, no server copy of your data, and no health-platform sync. Data stays in localStorage on your device, and you can export or delete it from inside the app.

## Screenshots

<!-- Add screenshots before sharing this repo widely: overview chart, simulator, and compare view. Save them under docs/screenshots/ and link them here. -->

Screenshots to add: the overview chart with a recorded trend and the model line, the simulator view, and the compare view for two scenarios.

## What you can do with it

- Create a profile and a dated plan, with different intake and activity assumptions for different phases.
- Record weigh-ins or import them by CSV, then read them against the model projection.
- Run scenarios in the simulator and compare two scenarios side by side.
- Read insights and a report view that explain, in plain language, how a chart should and should not be read.
- Switch units, theme, and other preferences in settings. The app asks you to confirm you are 18 or older before it opens.

Dots on the chart are your recorded readings. The solid line is the model run from your saved plan. The shaded band is a sensitivity range, not a confidence interval. The app explains this distinction on screen, and it matters.

## How it is built

- TypeScript and React 19, built with Vite 6.
- The model lives in `src/model/`. `hall.ts` implements the Hall equations, `engine.ts` resolves a plan day by day, and the forecast runs in a web worker so the interface stays responsive.
- State lives in `src/state/`, with its own schema, seed data, export, and undo handling.
- Views live in `src/views/`: Overview, Simulator, Compare, Progress, Insights, Connections, Report, Settings, Onboarding, and the age Gate.
- Tests use Vitest and sit next to the code they cover, for example `engine.test.ts`, `bounds.test.ts`, `crossing.test.ts`, and `units.test.ts` in the model folder.

## Run it locally

You need Node.js and npm.

```bash
npm install
npm run dev
```

The dev server listens on 0.0.0.0:5173. Open http://127.0.0.1:5173, confirm you are 18 or older, and the sample profile shows the trajectory chart first.

Other commands:

```bash
npm test          # run the Vitest suite
npm run build     # type-check, then build for production
npm run preview   # preview the production build
```

## Repository structure

```text
trajectory/
  src/
    model/        Hall model, forecasting, CSV import, dates, units, tests
    state/        Local storage schema, store, export, seed data
    components/   Chart, timeline, shell, and shared UI pieces
    views/        One file per screen
    App.tsx       Routing between views and the age gate
  scripts/        Layout and flow check scripts
  public/         Favicon and app mark
```

## A note on the model

The forecast is the published Hall dynamic adult model (`hall-lancet-2011`, webappendix to Hall et al., Lancet 2011;378:826-837). A projection is a model range based on the assumptions you enter. It is not a promise of what a scale will show on a given morning.

## Disclaimer

Trajectory is a wellness and education tool for adults 18 and older. It is not a clinically validated medical device and it is not medical advice. It does not diagnose, treat, or manage a medical condition, and it does not prescribe intake or exercise. Questions about your health belong with a qualified professional.
