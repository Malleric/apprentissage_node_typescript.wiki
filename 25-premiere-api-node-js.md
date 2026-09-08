# Partie 6 — Étape 25 : Première API Node.js

[← Précédent](24-comprendre-http-et-les-api-rest.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](26-express-avec-typescript.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Créer un serveur HTTP minimal
- Comprendre le rôle d’un port
- Lire l’URL d’une requête
- Envoyer une réponse HTTP

## 2. Théorie

Node.js peut créer un serveur HTTP sans framework. Cette étape aide à comprendre ce qu’un framework comme Express simplifie ensuite.

Le serveur écoute un port et traite chaque requête entrante.

Cette étape appartient à **Partie 6 — Création d’API avec Node.js et TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
import { createServer } from "node:http";
```
```ts
server.listen(3000);
```
```ts
response.statusCode = 200;
```
```ts
response.end("OK");
```

## 4. Exemples expliqués

```ts
import { createServer } from "node:http";

const server = createServer((request, response) => {
  response.statusCode = 200;
  response.setHeader("Content-Type", "application/json");
  response.end(JSON.stringify({ message: "Bonjour" }));
});

server.listen(3000);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. À quoi sert un port ?
2. Quel objet représente la requête ?
3. Quel objet représente la réponse ?
4. Pourquoi utiliser un framework ensuite ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un serveur qui répond `Bonjour`.

### Exercice intermédiaire

Retourner du JSON.

### Exercice de réflexion

Gérer manuellement deux URL différentes et observer la complexité.

---

[← Précédent](24-comprendre-http-et-les-api-rest.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](26-express-avec-typescript.md)
