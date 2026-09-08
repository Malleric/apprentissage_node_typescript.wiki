# Partie 6 — Étape 24 : Comprendre HTTP et les API REST

[← Précédent](23-petit-projet-de-gestion-de-donnees.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](25-premiere-api-node-js.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Comprendre requête et réponse HTTP
- Identifier méthodes, URL, headers et body
- Connaître les principaux codes de statut
- Comprendre le principe général d’une API REST

## 2. Théorie

HTTP est le protocole utilisé pour échanger des messages entre clients et serveurs web. Une API REST expose des ressources à travers des URL et des méthodes HTTP cohérentes.

Les codes HTTP décrivent le résultat de la requête.

Cette étape appartient à **Partie 6 — Création d’API avec Node.js et TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
GET /characters
```
```ts
POST /characters
```
```ts
GET /characters/42
```
```ts
200 OK
```
```ts
201 Created
```
```ts
400 Bad Request
```
```ts
404 Not Found
```
```ts
500 Internal Server Error
```

## 4. Exemples expliqués

```ts
POST /characters
Content-Type: application/json

{
  "nom": "Lunalasta",
  "niveau": 10
}
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle différence entre GET et POST ?
2. À quoi sert le body ?
3. Que signifie un code 404 ?
4. Pourquoi une API utilise-t-elle souvent JSON ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Associer plusieurs opérations CRUD à leurs méthodes HTTP.

### Exercice intermédiaire

Choisir les codes HTTP adaptés à cinq situations.

### Exercice de réflexion

Concevoir les routes REST d’une ressource `products`.

---

[← Précédent](23-petit-projet-de-gestion-de-donnees.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](25-premiere-api-node-js.md)
