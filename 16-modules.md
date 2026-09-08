# Partie 3 — Étape 16 : Modules

[← Précédent](15-fonctionnement-de-node-js.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](17-npm-et-gestion-des-dependances.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Séparer le code en plusieurs fichiers
- Exporter et importer des fonctions
- Comprendre ES Modules
- Identifier la différence générale avec CommonJS

## 2. Théorie

Les modules permettent de découper un programme en unités réutilisables. Les projets TypeScript modernes utilisent fréquemment les ES Modules.

Un bon module expose uniquement ce dont les autres fichiers ont besoin.

Cette étape appartient à **Partie 3 — Comprendre Node.js**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
export function addition(...) { ... }
```
```ts
import { addition } from "./math.js";
```
```ts
export default ...
```

## 4. Exemples expliqués

```ts
// math.ts
export function addition(a: number, b: number): number {
  return a + b;
}

// index.ts
import { addition } from "./math.js";
console.log(addition(2, 3));
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Pourquoi découper un programme en modules ?
2. Quelle différence entre `export` et `import` ?
3. Qu’est-ce qu’un export nommé ?
4. Pourquoi éviter un fichier unique contenant tout le projet ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un module `math.ts` avec deux fonctions.

### Exercice intermédiaire

Créer un module `characters.ts` qui exporte une interface et une fonction.

### Exercice de réflexion

Découper un petit programme existant en au moins trois modules cohérents.

---

[← Précédent](15-fonctionnement-de-node-js.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](17-npm-et-gestion-des-dependances.md)
