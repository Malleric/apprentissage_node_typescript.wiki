# Partie 6 — Étape 29 : Architecture d’une API

[← Précédent](28-body-json.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](30-middleware-express.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Séparer routes, contrôleurs, services et modèles
- Comprendre les responsabilités
- Éviter la logique métier dans les routes
- Organiser un projet extensible

## 2. Théorie

Une architecture en couches rend le projet plus lisible et testable. La route gère l’URL, le contrôleur traduit HTTP, le service contient la logique métier.

Il ne faut pas sur-architecturer un petit projet, mais apprendre la séparation des responsabilités tôt est utile.

Cette étape appartient à **Partie 6 — Création d’API avec Node.js et TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
routes/
```
```ts
controllers/
```
```ts
services/
```
```ts
models/
```
```ts
server.ts
```

## 4. Exemples expliqués

```text
src/
├── controllers/
│   └── character.controller.ts
├── routes/
│   └── character.routes.ts
├── services/
│   └── character.service.ts
├── models/
│   └── character.ts
└── server.ts
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quel rôle joue une route ?
2. Quel rôle joue un contrôleur ?
3. Où placer la logique métier ?
4. Pourquoi éviter un `server.ts` de plusieurs centaines de lignes ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Découper une API existante en routes et contrôleurs.

### Exercice intermédiaire

Ajouter une couche service.

### Exercice de réflexion

Dessiner le trajet d’une requête depuis HTTP jusqu’au service.

---

[← Précédent](28-body-json.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](30-middleware-express.md)
