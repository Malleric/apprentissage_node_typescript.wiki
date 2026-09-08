# Partie 5 — Étape 21 : Lire et écrire des fichiers

[← Précédent](20-async-await.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](22-json.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Lire un fichier texte
- Écrire et ajouter du contenu
- Gérer les erreurs de fichiers
- Utiliser `node:fs/promises`

## 2. Théorie

Node.js fournit un accès au système de fichiers. La version `fs/promises` s’intègre naturellement avec `async/await`.

Les chemins et erreurs d’accès doivent être gérés proprement.

Cette étape appartient à **Partie 5 — Fichiers et données avec Node.js**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
import { readFile, writeFile, appendFile } from "node:fs/promises";
```
```ts
await readFile("data.txt", "utf8");
```
```ts
await writeFile("data.txt", contenu, "utf8");
```

## 4. Exemples expliqués

```ts
import { readFile } from "node:fs/promises";

async function lire(): Promise<void> {
  const contenu = await readFile("data.txt", "utf8");
  console.log(contenu);
}

lire().catch(console.error);
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Pourquoi utiliser `fs/promises` ?
2. Que signifie l’encodage `utf8` ?
3. Que se passe-t-il si le fichier n’existe pas ?
4. Quelle différence entre écrire et ajouter du contenu ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Écrire un fichier `notes.txt`.

### Exercice intermédiaire

Lire puis afficher son contenu.

### Exercice de réflexion

Créer un journal texte auquel on ajoute une ligne à chaque exécution.

---

[← Précédent](20-async-await.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](22-json.md)
