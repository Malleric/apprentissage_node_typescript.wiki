# Partie 7 — Étape 34 : Premières requêtes SQL

[← Précédent](33-introduction-aux-bases-de-donnees.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](35-relations-entre-tables.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Lire avec SELECT
- Créer avec INSERT
- Modifier avec UPDATE
- Supprimer avec DELETE
- Filtrer avec WHERE

## 2. Théorie

SQL est le langage principal des bases relationnelles. Les quatre opérations CRUD correspondent naturellement à SELECT, INSERT, UPDATE et DELETE.

Un `UPDATE` ou `DELETE` sans `WHERE` peut modifier toutes les lignes : c’est un point de vigilance majeur.

Cette étape appartient à **Partie 7 — Bases de données**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```sql
SELECT * FROM characters;
```
```sql
INSERT INTO characters (name, level) VALUES ('Lunalasta', 10);
```
```sql
UPDATE characters SET level = 11 WHERE id = 1;
```
```sql
DELETE FROM characters WHERE id = 1;
```

## 4. Exemples expliqués

```sql
SELECT id, name, level
FROM characters
WHERE level >= 10
ORDER BY level DESC
LIMIT 10;
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle commande lit des données ?
2. Pourquoi `WHERE` est-il particulièrement important avec `DELETE` ?
3. Que fait `ORDER BY` ?
4. À quoi sert `LIMIT` ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Écrire un SELECT filtrant des personnages.

### Exercice intermédiaire

Insérer un nouveau personnage.

### Exercice de réflexion

Modifier puis supprimer une ligne ciblée par son id.

---

[← Précédent](33-introduction-aux-bases-de-donnees.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](35-relations-entre-tables.md)
