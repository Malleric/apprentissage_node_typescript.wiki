# Partie 1 — Étape 1 : Découvrir Node.js et TypeScript

[← Précédent](Home.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](02-variables-et-types-primitifs.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Distinguer JavaScript, Node.js et TypeScript
- Installer et vérifier Node.js, npm et TypeScript
- Créer un premier projet TypeScript
- Compiler et exécuter un fichier TypeScript

## 2. Théorie

JavaScript est un langage. Node.js est un environnement d’exécution JavaScript hors navigateur. TypeScript ajoute un système de types statiques à JavaScript puis est compilé en JavaScript.

Un projet Node.js est généralement décrit par un fichier `package.json`. TypeScript utilise souvent un fichier `tsconfig.json` pour sa configuration.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```bash
node --version
```
```bash
npm --version
```
```bash
npm init -y
```
```bash
npm install -D typescript tsx @types/node
```
```bash
npx tsc --init
```
```bash
npx tsx src/index.ts
```

## 4. Exemples expliqués

```ts
const message: string = "Bonjour Node.js et TypeScript !";
console.log(message);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle différence fais-tu entre Node.js et TypeScript ?
2. À quoi sert `package.json` ?
3. Pourquoi TypeScript doit-il être transformé en JavaScript ?
4. Quelle commande permet d’exécuter directement un fichier TypeScript avec `tsx` ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un projet Node.js vide et afficher ton prénom dans la console.

### Exercice intermédiaire

Ajouter un script `dev` dans `package.json` qui lance `src/index.ts` avec `tsx`.

### Exercice de réflexion

Expliquer avec tes propres mots le trajet : fichier `.ts` → exécution par Node.js.

---

[← Précédent](Home.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](02-variables-et-types-primitifs.md)
