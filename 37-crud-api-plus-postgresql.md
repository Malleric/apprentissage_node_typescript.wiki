# Partie 7 — Étape 37 : CRUD API + PostgreSQL

[← Précédent](36-connecter-node-js-a-postgresql.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Projet final →](38-projet-final-api-lunalasta.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Relier routes HTTP et requêtes SQL
- Implémenter un CRUD complet
- Gérer les cas 404 et les erreurs SQL
- Structurer repository, service et controller

## 2. Théorie

Cette étape relie toutes les briques : HTTP, Express, TypeScript, architecture et PostgreSQL.

Une couche repository ou data-access centralise les requêtes SQL et évite de mélanger SQL et contrôleurs.

Cette étape appartient à **Partie 7 — Bases de données**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
GET /characters
```
```ts
POST /characters
```
```ts
PUT /characters/:id
```
```sql
DELETE /characters/:id
```
```ts
repository.findById(id)
```

## 4. Exemples expliqués

```ts
export async function findCharacterById(id: number) {
  const result = await pool.query(
    "SELECT id, name, level FROM characters WHERE id = $1",
    [id]
  );

  return result.rows[0] ?? null;
}
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle couche devrait contenir le SQL ?
2. Que doit retourner l’API si l’ID n’existe pas ?
3. Pourquoi séparer contrôleur et repository ?
4. Quelles validations restent nécessaires même avec PostgreSQL ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer GET et POST connectés à PostgreSQL.

### Exercice intermédiaire

Ajouter PUT et DELETE.

### Exercice de réflexion

Ajouter une gestion d’erreurs cohérente et tester toutes les routes avec Postman.

---

[← Précédent](36-connecter-node-js-a-postgresql.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Projet final →](38-projet-final-api-lunalasta.md)
