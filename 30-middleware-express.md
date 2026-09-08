# Partie 6 — Étape 30 : Middleware Express

[← Précédent](29-architecture-d-une-api.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](31-validation-des-donnees.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Comprendre la chaîne des middlewares
- Créer un middleware personnalisé
- Utiliser `next()`
- Ajouter un logger simple

## 2. Théorie

Un middleware est une fonction exécutée entre la réception de la requête et la réponse finale. Il peut lire, modifier, bloquer ou transmettre la requête.

`next()` transmet l’exécution au middleware ou à la route suivante.

Cette étape appartient à **Partie 6 — Création d’API avec Node.js et TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
app.use((req, res, next) => { ...; next(); });
```

## 4. Exemples expliqués

```ts
app.use((req, _res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
});
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Qu’est-ce qu’un middleware ?
2. À quoi sert `next()` ?
3. Que se passe-t-il si un middleware ne répond pas et n’appelle pas `next()` ?
4. Quels usages imagines-tu pour les middlewares ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un logger avec date, méthode et URL.

### Exercice intermédiaire

Créer un middleware qui ajoute une propriété simple à la requête.

### Exercice de réflexion

Créer un middleware qui refuse une requête sans header particulier.

---

[← Précédent](29-architecture-d-une-api.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](31-validation-des-donnees.md)
