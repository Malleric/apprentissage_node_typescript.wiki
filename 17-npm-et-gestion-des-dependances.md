# Partie 3 — Étape 17 : NPM et gestion des dépendances

[← Précédent](16-modules.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](18-comprendre-l-asynchronisme.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Comprendre `package.json` et `package-lock.json`
- Installer une dépendance
- Distinguer dépendance de production et de développement
- Créer des scripts npm

## 2. Théorie

npm gère les paquets du projet. `package.json` décrit le projet et ses dépendances. `package-lock.json` verrouille les versions réellement installées.

`node_modules` contient les paquets installés et n’est normalement pas versionné avec Git.

Cette étape appartient à **Partie 3 — Comprendre Node.js**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```bash
npm install express
```
```bash
npm install -D typescript
```
```bash
npm uninstall paquet
```
```bash
npm run dev
```

## 4. Exemples expliqués

```ts
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc"
  }
}
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle différence entre `dependencies` et `devDependencies` ?
2. À quoi sert `package-lock.json` ?
3. Pourquoi ne versionne-t-on pas `node_modules` ?
4. À quoi sert un script npm ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Ajouter des scripts `dev` et `build`.

### Exercice intermédiaire

Installer puis désinstaller une petite dépendance de test.

### Exercice de réflexion

Observer les changements produits dans `package.json` et `package-lock.json`.

---

[← Précédent](16-modules.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](18-comprendre-l-asynchronisme.md)
