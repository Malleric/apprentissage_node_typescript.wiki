# Partie 1 — Étape 6 : Fonctions

[← Précédent](05-boucles.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](07-tableaux.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Déclarer et appeler une fonction
- Typer les paramètres et la valeur de retour
- Utiliser `return` et `void`
- Écrire une fonction fléchée simple

## 2. Théorie

Une fonction regroupe des instructions réutilisables. Elle peut recevoir des paramètres et retourner une valeur.

Le typage des entrées et sorties rend les fonctions plus sûres et plus faciles à comprendre.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
function addition(a: number, b: number): number { return a + b; }
```
```ts
function afficher(message: string): void { console.log(message); }
```
```ts
const doubler = (n: number): number => n * 2;
```

## 4. Exemples expliqués

```ts
function calculerDegats(attaque: number, defense: number): number {
  return attaque - defense;
}

const resultat = calculerDegats(20, 8);
console.log(resultat);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle différence entre un paramètre et un argument ?
2. À quoi sert `return` ?
3. Quand utiliser `void` ?
4. Que garantit le type de retour d’une fonction ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer une fonction qui retourne le carré d’un nombre.

### Exercice intermédiaire

Créer une fonction qui indique si un niveau est suffisant.

### Exercice de réflexion

Créer une fonction de calcul de dégâts qui ne retourne jamais une valeur négative.

---

[← Précédent](05-boucles.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](07-tableaux.md)
