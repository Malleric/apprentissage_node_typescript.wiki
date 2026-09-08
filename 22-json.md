# Partie 5 — Étape 22 : JSON

[← Précédent](21-lire-et-ecrire-des-fichiers.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](23-petit-projet-de-gestion-de-donnees.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Convertir un objet en JSON
- Convertir du JSON en objet
- Lire et écrire des fichiers JSON
- Comprendre les limites du format JSON

## 2. Théorie

JSON est un format texte très utilisé pour échanger et stocker des données structurées. Les API REST l’utilisent énormément.

`JSON.stringify` sérialise une valeur JavaScript ; `JSON.parse` effectue l’opération inverse.

Cette étape appartient à **Partie 5 — Fichiers et données avec Node.js**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
JSON.stringify(objet)
```
```ts
JSON.stringify(objet, null, 2)
```
```ts
JSON.parse(texte)
```

## 4. Exemples expliqués

```ts
const personnage = { nom: "Lunalasta", niveau: 10 };
const texte = JSON.stringify(personnage, null, 2);
console.log(texte);

const copie = JSON.parse(texte);
console.log(copie.nom);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle différence entre objet JavaScript et texte JSON ?
2. À quoi sert `JSON.stringify` ?
3. Pourquoi utiliser `null, 2` dans `JSON.stringify` ?
4. Quelles valeurs JavaScript ne sont pas représentées naturellement en JSON ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Sérialiser un tableau de personnages.

### Exercice intermédiaire

Lire un fichier JSON puis afficher une propriété.

### Exercice de réflexion

Écrire une petite fonction générique de sauvegarde JSON.

---

[← Précédent](21-lire-et-ecrire-des-fichiers.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](23-petit-projet-de-gestion-de-donnees.md)
