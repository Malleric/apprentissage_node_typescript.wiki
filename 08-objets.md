# Partie 1 — Étape 8 : Objets

[← Précédent](07-tableaux.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](09-interfaces-et-types-typescript.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Créer un objet
- Lire et modifier ses propriétés
- Manipuler des objets imbriqués
- Utiliser des objets dans des tableaux

## 2. Théorie

Un objet regroupe des propriétés nommées. Il permet de représenter une entité métier comme un utilisateur, un produit ou un personnage.

Les objets sont au cœur des données JSON et des API.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
const personnage = { nom: "Lunalasta", niveau: 1 };
```
```ts
personnage.niveau
```
```ts
personnage.niveau = 2
```
```ts
const personnages = [personnage];
```

## 4. Exemples expliqués

```ts
const personnage = {
  nom: "Lunalasta",
  stats: {
    vie: 100,
    mana: 80
  }
};

personnage.stats.vie -= 10;
console.log(personnage.stats.vie);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Qu’est-ce qu’une propriété d’objet ?
2. Comment accéder à une propriété imbriquée ?
3. Un tableau peut-il contenir des objets ?
4. Pourquoi les objets sont-ils utiles dans une API ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un objet `produit` avec référence, nom et prix.

### Exercice intermédiaire

Créer un objet contenant un sous-objet `adresse`.

### Exercice de réflexion

Créer un tableau de personnages puis afficher uniquement ceux dont la vie est supérieure à 50.

---

[← Précédent](07-tableaux.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](09-interfaces-et-types-typescript.md)
