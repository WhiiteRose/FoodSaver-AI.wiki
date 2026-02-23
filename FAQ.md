# FAQ

## Pourquoi la cle OpenAI dans `.env` ne change rien ?

La version actuelle du projet ne fait pas d'appel OpenAI.
Le composant `RecipeGenerator.jsx` utilise une generation de recette mockee.

## Ou sont stockees mes donnees ?

Dans le navigateur, via `localStorage` (cle `foodItems`).
Les donnees ne sont pas synchronisees sur un serveur.

## Comment reinitialiser mes donnees ?

Option 1 :
- vider `localStorage` depuis les DevTools du navigateur

Option 2 :
- supprimer les items un par un depuis l'interface

## Pourquoi je ne peux pas generer de recette ?

La generation est desactivee tant qu'aucun ingredient n'est selectionne.
Il faut au moins un item actif coche dans la liste.

## Les items expires sont-ils supprimes automatiquement ?

Non. Ils restent visibles tant qu'ils ne sont pas marques comme consommes ou supprimes.

## Puis-je utiliser l'application hors ligne ?

Partiellement oui.
La logique actuelle est locale et persiste en `localStorage`.
Un futur appel API pour les recettes necessitera une connexion reseau.
