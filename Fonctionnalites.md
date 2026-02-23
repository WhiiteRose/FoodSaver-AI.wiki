# Fonctionnalites

## 1. Pantry Tracker

Composant principal : `src/components/PantryTracker.jsx`

Ce module permet de :
- ajouter des aliments avec categorie, quantite, date d'expiration
- afficher les aliments actifs (non consommes)
- marquer un aliment comme consomme
- supprimer un aliment
- voir des alertes "expiring soon" pour les items a J+0 a J+3

Details utiles :
- chargement des donnees depuis `localStorage` au montage
- sauvegarde automatique dans `localStorage` a chaque changement
- items expires affiches avec badge `Expired`

## 2. Ajout d'aliment

Composant : `src/components/AddFoodForm.jsx`

Champs disponibles :
- `name` (obligatoire)
- `category` (obligatoire)
- `quantity` (optionnel)
- `expiryDate` (obligatoire)

Regle importante :
- si la date d'expiration est vide, changer la categorie propose une date basee sur la duree moyenne de conservation

## 3. Recipe Generator

Composant : `src/components/RecipeGenerator.jsx`

Ce module :
- liste les ingredients actifs
- met en avant ceux qui expirent sous 7 jours
- permet de selectionner des ingredients
- genere une recette en local (mock)

Etat actuel :
- pas d'appel API OpenAI
- delai simule de 1.5 seconde pour reproduire un appel distant

## 4. Impact Dashboard

Composant : `src/components/ImpactDashboard.jsx`

KPIs affiches :
- Food Saved (lbs)
- CO2 Prevented (kg)
- Water Saved (gallons)
- Money Saved ($)

Formules utilisees (par item consomme) :
- `foodSaved += 0.5`
- `co2Prevented += 2.5`
- `waterSaved += 50`
- `moneySaved += 4`

Le dashboard inclut aussi :
- progression sauvegarde/gaspillage
- cartes d'information impact
- systeme d'achievements
