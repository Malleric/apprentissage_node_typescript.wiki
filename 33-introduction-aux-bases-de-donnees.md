# Partie 7 — Étape 33 : Introduction aux bases de données

[← Précédent](32-gestion-centralisee-des-erreurs.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](34-premieres-requetes-sql.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Comprendre table, ligne et colonne
- Comprendre clé primaire et clé étrangère
- Distinguer base relationnelle et fichier JSON
- Identifier le rôle de PostgreSQL

## 2. Théorie

Une base relationnelle organise les données en tables reliées entre elles. PostgreSQL est un SGBD relationnel robuste et très utilisé.

Les contraintes permettent de préserver l’intégrité des données.

Cette étape appartient à **Partie 7 — Bases de données**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
TABLE characters
```
```ts
id PRIMARY KEY
```
```ts
name VARCHAR(...)
```
```ts
character_id FOREIGN KEY
```

## 4. Exemples expliqués

```text
characters
+----+------------+--------+
| id | name       | level  |
+----+------------+--------+
| 1  | Lunalasta  | 10     |
+----+------------+--------+
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Qu’est-ce qu’une clé primaire ?
2. À quoi sert une clé étrangère ?
3. Quelle différence entre une ligne et une colonne ?
4. Pourquoi une base est-elle préférable à un simple JSON pour une vraie API ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Modéliser une table `characters`.

### Exercice intermédiaire

Modéliser une table `cards`.

### Exercice de réflexion

Proposer une relation entre personnages et cartes.

---

[← Précédent](32-gestion-centralisee-des-erreurs.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](34-premieres-requetes-sql.md)
