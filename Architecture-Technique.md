# Architecture technique

## Stack

- React 18
- Vite 5
- CSS modulaire par composant
- `localStorage` pour la persistance locale

## Arborescence principale

```text
src/
  App.jsx
  main.jsx
  components/
    Header.jsx
    Navigation.jsx
    PantryTracker.jsx
    AddFoodForm.jsx
    FoodItem.jsx
    RecipeGenerator.jsx
    ImpactDashboard.jsx
    ProgressChart.jsx
    StatCard.jsx
```

## Flux de donnees

`App.jsx` centralise l'etat global :
- `currentView`
- `foodItems`
- `stats`

`PantryTracker.jsx` :
- lit `foodItems` depuis `localStorage` au montage
- ecrit `foodItems` dans `localStorage` a chaque changement
- recalcule `stats` en fonction des elements consommes

`RecipeGenerator.jsx` :
- consomme `foodItems`
- gere sa selection locale (`selectedItems`)
- cree une recette mockee

`ImpactDashboard.jsx` :
- consomme `foodItems` + `stats`
- calcule les ratios d'impact et achievements

## Modele de donnees d'un item

```js
{
  id: number,
  name: string,
  category: 'produce' | 'dairy' | 'meat' | 'grains' | 'canned' | 'frozen' | 'other',
  quantity: string,
  expiryDate: string,    // YYYY-MM-DD
  addedDate: string,     // ISO datetime
  consumed: boolean
}
```

## Limitations actuelles

- pas de backend
- pas d'authentification utilisateur
- pas de synchro multi-device
- generation IA non connectee a un service externe
- pas de suite de tests automatique (unit/integration/e2e)

## Points d'extension recommandes

- brancher un vrai provider LLM pour les recettes
- externaliser la persistance (API + DB)
- ajouter la notification proactive des expirations
- introduire des tests component/integration
