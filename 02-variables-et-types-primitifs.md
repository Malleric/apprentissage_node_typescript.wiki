# Partie 1 — Étape 2 : Variables et types primitifs

[← Précédent](01-decouvrir-node-js-et-typescript.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](03-operateurs-et-expressions.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Déclarer des variables avec `const` et `let`
- Utiliser `string`, `number`, `boolean`
- Comprendre l’inférence de type
- Savoir quand annoter explicitement un type

## 2. Théorie

`const` sert pour une liaison qui ne sera pas réassignée. `let` sert lorsque la valeur doit changer. `var` est ancien et sera évité.

TypeScript peut souvent déduire le type d’une variable à partir de sa valeur initiale.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
const nom: string = "Lunalasta";
```
```ts
let niveau: number = 1;
```
```ts
const active: boolean = true;
```
```ts
const ville = "Roubaix"; // type inféré : string
```

## 4. Exemples expliqués

```ts
const personnage: string = "Lunalasta";
let niveau: number = 1;
const actif: boolean = true;

niveau = niveau + 1;
console.log(personnage, niveau, actif);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle différence existe entre `const` et `let` ?
2. Quel type TypeScript infère pour `const age = 25` ?
3. Peut-on réassigner une variable déclarée avec `const` ?
4. Pourquoi évite-t-on généralement `var` ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer trois variables représentant un nom, un niveau et un statut actif.

### Exercice intermédiaire

Créer une variable `points` qui augmente de 10 puis afficher sa valeur.

### Exercice de réflexion

Choisir entre `const` et `let` pour cinq données de ton choix et justifier chaque choix.

---

[← Précédent](01-decouvrir-node-js-et-typescript.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](03-operateurs-et-expressions.md)
