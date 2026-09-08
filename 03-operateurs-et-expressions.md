# Partie 1 — Étape 3 : Opérateurs et expressions

[← Précédent](02-variables-et-types-primitifs.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](04-conditions.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Utiliser les opérateurs arithmétiques
- Comparer des valeurs
- Combiner des conditions logiques
- Construire des chaînes avec les template strings

## 2. Théorie

Une expression produit une valeur. Les opérateurs permettent de calculer, comparer ou combiner des valeurs.

Les comparaisons strictes `===` et `!==` sont préférables aux comparaisons non strictes.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
a + b
```
```ts
a - b
```
```ts
a * b
```
```ts
a / b
```
```ts
a % b
```
```ts
a === b
```
```ts
a > b
```
```ts
conditionA && conditionB
```
```ts
conditionA || conditionB
```
```ts
!condition
```
```ts
`Niveau : ${niveau}`
```

## 4. Exemples expliqués

```ts
const attaque = 18;
const defense = 7;
const degats = attaque - defense;
const critique = attaque > 15;

console.log(`Dégâts : ${degats}`);
console.log(`Critique : ${critique}`);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Que renvoie une comparaison comme `10 > 5` ?
2. Quelle différence entre `&&` et `||` ?
3. À quoi sert `%` ?
4. Pourquoi préférer `===` à `==` ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Calculer le prix TTC à partir d’un prix HT et d’un taux de TVA.

### Exercice intermédiaire

Déterminer si un personnage peut utiliser une compétence avec deux conditions.

### Exercice de réflexion

Écrire une expression qui vérifie qu’une valeur est comprise entre 1 et 100.

---

[← Précédent](02-variables-et-types-primitifs.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](04-conditions.md)
