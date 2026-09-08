# Partie 1 — Étape 10 : Synthèse des fondamentaux

[← Précédent](09-interfaces-et-types-typescript.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](11-fonctions-avancees.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Réutiliser variables, conditions, boucles, fonctions, tableaux et interfaces
- Organiser un petit programme
- Découper une logique en fonctions
- Lire un énoncé et concevoir une solution simple

## 2. Théorie

Cette étape consolide les fondamentaux. Le but n’est pas d’introduire une nouvelle notion majeure, mais de combiner correctement celles déjà vues.

Une bonne solution commence par modéliser les données puis séparer les responsabilités dans plusieurs petites fonctions.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
interface Personnage { ... }
```
```ts
const personnages: Personnage[] = [];
```
```ts
function ajouterPersonnage(...) { ... }
```
```ts
for (const personnage of personnages) { ... }
```

## 4. Exemples expliqués

```ts
interface Personnage {
  nom: string;
  niveau: number;
  vie: number;
}

const personnages: Personnage[] = [
  { nom: "Lunalasta", niveau: 10, vie: 100 },
  { nom: "Lyséria", niveau: 8, vie: 85 }
];

for (const personnage of personnages) {
  console.log(`${personnage.nom} - niveau ${personnage.niveau}`);
}
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelles notions sont nécessaires pour représenter plusieurs personnages ?
2. Pourquoi créer une interface avant le tableau ?
3. Quelle fonction pourrais-tu écrire pour rechercher un personnage ?
4. Quand préférer `filter` à une boucle classique ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un gestionnaire de personnages en mémoire avec ajout et affichage.

### Exercice intermédiaire

Ajouter une recherche par nom et un filtre par niveau minimum.

### Exercice de réflexion

Ajouter une fonction de modification de la vie d’un personnage sans rendre sa vie négative.

---

[← Précédent](09-interfaces-et-types-typescript.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](11-fonctions-avancees.md)
