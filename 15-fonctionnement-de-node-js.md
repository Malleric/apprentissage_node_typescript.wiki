# Partie 3 — Étape 15 : Fonctionnement de Node.js

[← Précédent](14-gestion-des-erreurs.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](16-modules.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Comprendre le rôle du processus Node.js
- Lire des arguments de ligne de commande
- Lire des variables d’environnement
- Distinguer navigateur et Node.js

## 2. Théorie

Node.js exécute JavaScript côté système et serveur. Il donne accès au système de fichiers, aux processus, au réseau et à d’autres API absentes du navigateur.

`process` représente le processus Node.js courant.

Cette étape appartient à **Partie 3 — Comprendre Node.js**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
process.argv
```
```ts
process.env
```
```ts
process.cwd()
```
```ts
process.exitCode = 1;
```

## 4. Exemples expliqués

```ts
const nom = process.argv[2] ?? "inconnu";
console.log(`Bonjour ${nom}`);
console.log(`Dossier courant : ${process.cwd()}`);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Qu’est-ce que `process` ?
2. Que contient `process.argv` ?
3. À quoi servent les variables d’environnement ?
4. Pourquoi Node.js peut-il lire des fichiers alors qu’un navigateur est plus limité ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un script qui lit un prénom passé en argument.

### Exercice intermédiaire

Lire une variable d’environnement `APP_ENV`.

### Exercice de réflexion

Créer un script CLI qui refuse de démarrer si un argument obligatoire manque.

---

[← Précédent](14-gestion-des-erreurs.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](16-modules.md)
