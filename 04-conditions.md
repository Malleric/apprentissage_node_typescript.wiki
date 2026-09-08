# Partie 1 — Étape 4 : Conditions

[← Précédent](03-operateurs-et-expressions.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](05-boucles.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Écrire des conditions avec `if`, `else if`, `else`
- Utiliser `switch`
- Combiner plusieurs conditions
- Choisir la structure conditionnelle adaptée

## 2. Théorie

Les conditions permettent au programme de prendre une décision en fonction d’une expression booléenne.

`switch` est pratique pour comparer une même valeur à plusieurs cas précis.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
if (condition) { ... }
```
```ts
else if (autreCondition) { ... }
```
```ts
else { ... }
```
```ts
switch (valeur) { case "x": ...; break; default: ... }
```

## 4. Exemples expliqués

```ts
const niveau = 12;

if (niveau >= 20) {
  console.log("Expert");
} else if (niveau >= 10) {
  console.log("Intermédiaire");
} else {
  console.log("Débutant");
}
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Que se passe-t-il si la condition d’un `if` vaut `false` ?
2. Quand utiliser `else if` ?
3. Dans quel cas `switch` peut-il être plus lisible ?
4. Peut-on imbriquer des conditions ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Afficher `majeur` ou `mineur` selon un âge.

### Exercice intermédiaire

Attribuer une rareté selon une valeur numérique.

### Exercice de réflexion

Créer un petit système de permission avec rôle et statut actif.

---

[← Précédent](03-operateurs-et-expressions.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](05-boucles.md)
