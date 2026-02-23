# Installation et configuration

## Prerequis

- Node.js 18+ recommande
- npm (ou equivalent)

## Installation locale

```bash
git clone https://github.com/WhiiteRose/FoodSaver-AI.git
cd FoodSaver-AI
npm install
```

## Variables d'environnement

Le projet contient un `.env.example` avec :

```bash
VITE_OPENAI_API_KEY=your_api_key_here
```

Etat actuel du code :
- la variable peut etre definie, mais elle n'est pas utilisee dans la version actuelle
- la generation de recettes est mockee localement

## Lancer le projet

```bash
npm run dev
```

Puis ouvrir `http://localhost:5173`.

## Build de production

```bash
npm run build
npm run preview
```

## Scripts disponibles

- `npm run dev` : serveur de developpement Vite
- `npm run build` : build de production
- `npm run preview` : apercu local du build

## Problemes frequents

- Port deja pris :
  lancer `npm run dev -- --port 5174`
- Erreurs Node/Vite :
  verifier la version de Node (`node -v`) et migrer vers Node 18+ si besoin
