# Partie 7 — Étape 36 : Connecter Node.js à PostgreSQL

[← Précédent](35-relations-entre-tables.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](37-crud-api-plus-postgresql.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Installer un pilote PostgreSQL
- Créer une connexion
- Exécuter une requête paramétrée
- Stocker les secrets dans l’environnement

## 2. Théorie

Node.js communique avec PostgreSQL via un pilote comme `pg`. Les requêtes paramétrées réduisent les risques d’injection SQL.

Les informations de connexion ne doivent pas être codées en dur dans le dépôt Git.

Cette étape appartient à **Partie 7 — Bases de données**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```bash
npm install pg
```
```bash
npm install -D @types/pg
```
```ts
import { Pool } from "pg";
```
```ts
pool.query("SELECT * FROM characters WHERE id = $1", [id])
```

## 4. Exemples expliqués

```ts
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

const result = await pool.query(
  "SELECT id, name, level FROM characters WHERE id = $1",
  [1]
);

console.log(result.rows);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Pourquoi utiliser une requête paramétrée ?
2. À quoi sert un pool de connexions ?
3. Pourquoi utiliser `process.env` ?
4. Quel risque présente une chaîne SQL construite par concaténation ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer une connexion PostgreSQL.

### Exercice intermédiaire

Lire tous les personnages.

### Exercice de réflexion

Lire un personnage par ID avec une requête paramétrée.

---

[← Précédent](35-relations-entre-tables.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](37-crud-api-plus-postgresql.md)
