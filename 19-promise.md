# Partie 4 — Étape 19 : Promise

[← Précédent](18-comprendre-l-asynchronisme.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](20-async-await.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Comprendre les états d’une Promise
- Créer une Promise simple
- Utiliser `.then()` et `.catch()`
- Chaîner des traitements

## 2. Théorie

Une Promise représente un résultat qui sera disponible plus tard. Elle peut être en attente, réussie ou rejetée.

Les Promises structurent mieux les traitements asynchrones que les callbacks imbriqués.

Cette étape appartient à **Partie 4 — Programmation asynchrone**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
new Promise((resolve, reject) => { ... })
```
```ts
promise.then(...).catch(...)
```

## 4. Exemples expliqués

```ts
const attente = new Promise<string>((resolve) => {
  setTimeout(() => resolve("Terminé"), 500);
});

attente
  .then((message) => console.log(message))
  .catch((error) => console.error(error));
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quels sont les trois états principaux d’une Promise ?
2. Quel rôle joue `resolve` ?
3. Quel rôle joue `reject` ?
4. À quoi sert `.catch()` ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer une Promise qui retourne un nombre après 500 ms.

### Exercice intermédiaire

Créer une Promise qui peut réussir ou échouer selon un booléen.

### Exercice de réflexion

Chaîner deux transformations successives avec `.then()`.

---

[← Précédent](18-comprendre-l-asynchronisme.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](20-async-await.md)
