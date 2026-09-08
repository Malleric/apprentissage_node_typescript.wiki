# Partie 4 — Étape 20 : async / await

[← Précédent](19-promise.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](21-lire-et-ecrire-des-fichiers.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Déclarer une fonction `async`
- Attendre une Promise avec `await`
- Combiner `await` et `try/catch`
- Écrire du code asynchrone lisible

## 2. Théorie

`async/await` est une syntaxe construite au-dessus des Promises. Elle rend le code asynchrone plus proche du style séquentiel.

Une fonction `async` retourne toujours une Promise.

Cette étape appartient à **Partie 4 — Programmation asynchrone**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
async function charger() { ... }
```
```ts
const resultat = await operation();
```
```ts
try { await ... } catch (error) { ... }
```

## 4. Exemples expliqués

```ts
async function executer(): Promise<void> {
  try {
    const resultat = await Promise.resolve("OK");
    console.log(resultat);
  } catch (error) {
    console.error(error);
  }
}

executer();
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Que retourne toujours une fonction `async` ?
2. Peut-on utiliser `await` n’importe où ?
3. Pourquoi `try/catch` est-il utile avec `await` ?
4. Quel lien existe entre `await` et Promise ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Réécrire un exemple `.then()` avec `async/await`.

### Exercice intermédiaire

Gérer une Promise rejetée avec `try/catch`.

### Exercice de réflexion

Exécuter deux opérations indépendantes et réfléchir à l’intérêt de `Promise.all`.

---

[← Précédent](19-promise.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](21-lire-et-ecrire-des-fichiers.md)
