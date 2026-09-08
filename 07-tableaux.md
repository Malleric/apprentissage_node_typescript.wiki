# Partie 1 — Étape 7 : Tableaux

[← Précédent](06-fonctions.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](08-objets.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Créer et typer des tableaux
- Ajouter et retirer des éléments
- Rechercher et transformer des valeurs
- Utiliser `find`, `filter` et `map`

## 2. Théorie

Un tableau regroupe plusieurs valeurs ordonnées. En TypeScript, on précise généralement le type des éléments.

Les méthodes de tableaux permettent d’éviter de nombreuses boucles manuelles.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
const noms: string[] = [];
```
```ts
noms.push("Lunalasta");
```
```ts
noms.pop();
```
```ts
noms.find(...);
```
```ts
noms.filter(...);
```
```ts
noms.map(...);
```
```ts
noms.includes("Lunalasta");
```

## 4. Exemples expliqués

```ts
const niveaux: number[] = [3, 12, 8, 20];
const hautsNiveaux = niveaux.filter((niveau) => niveau >= 10);
const doubles = hautsNiveaux.map((niveau) => niveau * 2);

console.log(doubles);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle différence entre `find` et `filter` ?
2. Que retourne `map` ?
3. `push` modifie-t-il le tableau original ?
4. Comment typer un tableau de nombres ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un tableau de 5 noms et en ajouter un sixième.

### Exercice intermédiaire

Filtrer les nombres supérieurs à 10.

### Exercice de réflexion

Transformer un tableau de prix HT en prix TTC.

---

[← Précédent](06-fonctions.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](08-objets.md)
