# Partie 7 — Étape 35 : Relations entre tables

[← Précédent](34-premieres-requetes-sql.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](36-connecter-node-js-a-postgresql.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Créer des relations
- Comprendre 1-N et N-N
- Utiliser une table de liaison
- Écrire un JOIN simple

## 2. Théorie

Les relations évitent de dupliquer inutilement l’information. Une relation plusieurs-à-plusieurs nécessite généralement une table de liaison.

Les JOIN permettent de recomposer des informations stockées dans plusieurs tables.

Cette étape appartient à **Partie 7 — Bases de données**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```sql
FOREIGN KEY
```
```sql
INNER JOIN
```
```sql
LEFT JOIN
```

## 4. Exemples expliqués

```sql
SELECT c.name, card.name
FROM characters c
JOIN character_cards cc ON cc.character_id = c.id
JOIN cards card ON card.id = cc.card_id;
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quand faut-il une table de liaison ?
2. Quelle différence générale entre `INNER JOIN` et `LEFT JOIN` ?
3. Pourquoi éviter de stocker une liste d’IDs dans une seule colonne texte ?
4. À quoi sert une clé étrangère ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Modéliser une relation auteur → livres.

### Exercice intermédiaire

Modéliser personnages ↔ cartes.

### Exercice de réflexion

Écrire une requête qui liste les cartes d’un personnage.

---

[← Précédent](34-premieres-requetes-sql.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](36-connecter-node-js-a-postgresql.md)
