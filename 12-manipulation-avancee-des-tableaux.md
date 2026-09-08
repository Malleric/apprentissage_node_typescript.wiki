# Partie 2 — Étape 12 : Manipulation avancée des tableaux

[← Précédent](11-fonctions-avancees.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](13-classes-et-programmation-orientee-objet.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Maîtriser `map`, `filter`, `find`, `some`, `every`, `reduce`
- Enchaîner plusieurs opérations
- Choisir la bonne méthode selon le besoin
- Éviter les mutations inutiles

## 2. Théorie

Les méthodes de tableaux constituent un style très courant en JavaScript et TypeScript moderne.

`reduce` permet d’agréger une collection en une seule valeur.

Cette étape appartient à **Partie 2 — TypeScript intermédiaire**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
tableau.some(...)
```
```ts
tableau.every(...)
```
```ts
tableau.reduce((acc, valeur) => ..., initial)
```

## 4. Exemples expliqués

```ts
const prix = [10, 20, 30];
const total = prix.reduce((somme, valeur) => somme + valeur, 0);
console.log(total);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle méthode utiliser pour savoir si au moins un élément correspond ?
2. Quelle méthode utiliser si tous les éléments doivent correspondre ?
3. Quel rôle joue l’accumulateur de `reduce` ?
4. Peut-on chaîner `filter` puis `map` ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Calculer le total d’un panier.

### Exercice intermédiaire

Vérifier si tous les utilisateurs sont actifs.

### Exercice de réflexion

Filtrer des produits disponibles puis transformer leur prix.

---

[← Précédent](11-fonctions-avancees.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](13-classes-et-programmation-orientee-objet.md)
