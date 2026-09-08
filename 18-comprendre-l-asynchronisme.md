# Partie 4 — Étape 18 : Comprendre l’asynchronisme

[← Précédent](17-npm-et-gestion-des-dependances.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](19-promise.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Distinguer synchrone et asynchrone
- Comprendre qu’une opération peut terminer plus tard
- Observer l’ordre d’exécution
- Introduire l’event loop sans entrer dans les détails internes

## 2. Théorie

Node.js peut lancer certaines opérations puis continuer le programme en attendant leur résultat. C’est essentiel pour les fichiers, le réseau et les bases de données.

L’ordre d’affichage n’est donc pas toujours l’ordre visuel du code.

Cette étape appartient à **Partie 4 — Programmation asynchrone**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
setTimeout(() => { ... }, 1000);
```

## 4. Exemples expliqués

```ts
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

console.log("C");
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quel ordre d’affichage attends-tu dans l’exemple ?
2. Pourquoi Node.js ne bloque-t-il pas forcément pendant une attente ?
3. Quelles opérations réelles sont souvent asynchrones ?
4. Pourquoi l’asynchronisme est-il important pour les API ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Prédire puis tester l’ordre de plusieurs `setTimeout`.

### Exercice intermédiaire

Créer trois tâches différées avec des délais différents.

### Exercice de réflexion

Expliquer pourquoi un code asynchrone peut sembler plus difficile à lire.

---

[← Précédent](17-npm-et-gestion-des-dependances.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](19-promise.md)
