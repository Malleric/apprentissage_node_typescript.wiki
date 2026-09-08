# Partie 2 — Étape 14 : Gestion des erreurs

[← Précédent](13-classes-et-programmation-orientee-objet.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](15-fonctionnement-de-node-js.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Lancer une erreur avec `throw`
- Intercepter une erreur avec `try/catch`
- Utiliser `finally`
- Distinguer erreur attendue et bug

## 2. Théorie

Une erreur interrompt le flux normal du programme. Les exceptions permettent de signaler une situation impossible ou invalide.

Il ne faut pas masquer toutes les erreurs : on les intercepte lorsqu’on sait quoi en faire.

Cette étape appartient à **Partie 2 — TypeScript intermédiaire**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
throw new Error("Message");
```
```ts
try { ... } catch (error) { ... } finally { ... }
```

## 4. Exemples expliqués

```ts
function diviser(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Division par zéro impossible");
  }
  return a / b;
}

try {
  console.log(diviser(10, 0));
} catch (error) {
  console.error("Une erreur est survenue");
}
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. À quoi sert `throw` ?
2. Quand le bloc `catch` s’exécute-t-il ?
3. Le bloc `finally` est-il toujours exécuté ?
4. Pourquoi éviter un `catch` vide ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer une fonction qui refuse un âge négatif.

### Exercice intermédiaire

Intercepter proprement l’erreur d’une fonction de validation.

### Exercice de réflexion

Créer deux types d’erreurs métier distinctes avec des messages différents.

---

[← Précédent](13-classes-et-programmation-orientee-objet.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](15-fonctionnement-de-node-js.md)
