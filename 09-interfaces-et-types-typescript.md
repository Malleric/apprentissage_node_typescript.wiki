# Partie 1 — Étape 9 : Interfaces et types TypeScript

[← Précédent](08-objets.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](10-synthese-des-fondamentaux.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Définir une forme d’objet avec `interface`
- Créer des alias avec `type`
- Utiliser les propriétés optionnelles
- Utiliser les unions de types

## 2. Théorie

Une interface décrit la structure attendue d’un objet. Un alias `type` peut décrire des objets, unions et compositions de types.

Les unions limitent une valeur à plusieurs possibilités explicites.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
interface Personnage { nom: string; niveau: number; }
```
```ts
type Role = "admin" | "user";
```
```ts
interface Produit { description?: string; }
```

## 4. Exemples expliqués

```ts
type Role = "admin" | "user";

interface Utilisateur {
  nom: string;
  role: Role;
  email?: string;
}

const utilisateur: Utilisateur = {
  nom: "Eric",
  role: "admin"
};
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. À quoi sert une interface ?
2. Que signifie `?` après un nom de propriété ?
3. Qu’est-ce qu’une union de types ?
4. Dans quel cas `type` est-il plus pratique qu’une interface ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer une interface `Carte` avec nom, coût et rareté.

### Exercice intermédiaire

Créer un type `Statut` limité à trois valeurs.

### Exercice de réflexion

Créer une interface `Commande` contenant un tableau de produits.

---

[← Précédent](08-objets.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](10-synthese-des-fondamentaux.md)
