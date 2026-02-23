# Installation and Setup

## Prerequisites

- Node.js 18+ recommended
- npm

## Local Installation

```bash
git clone https://github.com/WhiiteRose/FoodSaver-AI.git
cd FoodSaver-AI
npm install
```

## Environment Variables

The project includes `.env.example`:

```bash
VITE_OPENAI_API_KEY=your_api_key_here
```

Current behavior:
- the variable can be set, but it is not used in the current code
- recipe generation is mocked locally

## Run the App

```bash
npm run dev
```

Then open `http://localhost:5173`.

## Production Build

```bash
npm run build
npm run preview
```

## Available Scripts

- `npm run dev`: start Vite dev server
- `npm run build`: build production bundle
- `npm run preview`: preview production build locally

## Common Issues

- Port already in use:
  run `npm run dev -- --port 5174`
- Node/Vite errors:
  check your Node version with `node -v` and upgrade to Node 18+ if needed
