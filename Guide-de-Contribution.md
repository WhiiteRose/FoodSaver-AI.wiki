# Guide de contribution

## Workflow recommande

1. Fork du repository
2. Creer une branche de feature
3. Implementer la modification
4. Tester localement
5. Ouvrir une Pull Request

## Setup contribution

```bash
git clone https://github.com/<votre-user>/FoodSaver-AI.git
cd FoodSaver-AI
npm install
npm run dev
```

## Convention de branche

- `feature/<nom-court>`
- `fix/<nom-court>`
- `docs/<nom-court>`

Exemples :
- `feature/openai-recipe-api`
- `fix/date-expiry-calculation`

## Controle qualite minimal avant PR

- l'application demarre sans erreur
- navigation `Pantry -> Recipes -> Impact` fonctionnelle
- ajout/suppression/consommation d'items verifie
- generation de recette verifiee
- persistance `localStorage` verifiee apres refresh

## Bonnes pratiques de code

- garder les composants simples et specialises
- eviter la duplication de logique de date
- nommer les etats de facon explicite
- documenter les decisions non evidentes dans la PR

## Message de commit conseille

Format simple :

```text
type(scope): short summary
```

Exemples :
- `feat(recipes): add real api integration placeholder`
- `fix(pantry): handle expired items correctly`
- `docs(wiki): add architecture page`
