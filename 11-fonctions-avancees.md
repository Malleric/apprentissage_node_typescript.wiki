# Partie 2 — Étape 11 : Fonctions avancées

[← Précédent](10-synthese-des-fondamentaux.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](12-manipulation-avancee-des-tableaux.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Utiliser paramètres optionnels et valeurs par défaut
- Typer des callbacks
- Comprendre les fonctions anonymes
- Écrire des signatures de fonctions explicites

## 2. Théorie

TypeScript permet de préciser finement la forme des fonctions. Cela devient important dès que des fonctions sont passées comme valeurs à d’autres fonctions.

Les paramètres par défaut réduisent les vérifications répétitives.

Cette étape appartient à **Partie 2 — TypeScript intermédiaire**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
function saluer(nom: string, titre?: string) { ... }
```
```ts
function multiplier(a: number, b: number = 2) { ... }
```
```ts
type Operation = (a: number, b: number) => number;
```

## 4. Exemples expliqués

```ts
type Operation = (a: number, b: number) => number;

const addition: Operation = (a, b) => a + b;
const soustraction: Operation = (a, b) => a - b;

console.log(addition(10, 5));
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle différence entre paramètre optionnel et valeur par défaut ?
2. Qu’est-ce qu’un callback ?
3. Pourquoi typer une fonction ?
4. Une fonction peut-elle être stockée dans une variable ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer une fonction avec un paramètre optionnel.

### Exercice intermédiaire

Créer une fonction qui reçoit une autre fonction de calcul.

### Exercice de réflexion

Créer un système simple permettant de choisir entre addition et multiplication.

---

[← Précédent](10-synthese-des-fondamentaux.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](12-manipulation-avancee-des-tableaux.md)
