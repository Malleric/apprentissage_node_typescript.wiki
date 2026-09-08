# Partie 6 — Étape 26 : Express avec TypeScript

[← Précédent](25-premiere-api-node-js.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](27-routes-parametres-et-query-parameters.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Installer Express
- Créer une application Express
- Déclarer une route GET
- Comprendre le rôle de `Request` et `Response`

## 2. Théorie

Express simplifie le routage HTTP, les middlewares et la construction des réponses.

Une route associe une méthode HTTP et un chemin à une fonction de traitement.

Cette étape appartient à **Partie 6 — Création d’API avec Node.js et TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```bash
npm install express
```
```bash
npm install -D @types/express
```
```ts
import express from "express";
```
```ts
app.get("/characters", (req, res) => { ... });
```

## 4. Exemples expliqués

```ts
import express from "express";

const app = express();

app.get("/characters", (_req, res) => {
  res.json([{ id: 1, nom: "Lunalasta" }]);
});

app.listen(3000);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Que simplifie Express ?
2. Que fait `res.json()` ?
3. Quelle différence entre route et serveur ?
4. Pourquoi installer `@types/express` en TypeScript ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer une route `/health`.

### Exercice intermédiaire

Créer une route `/characters` qui retourne un tableau.

### Exercice de réflexion

Ajouter une route `/about` et choisir son format de réponse.

---

[← Précédent](25-premiere-api-node-js.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](27-routes-parametres-et-query-parameters.md)
