# Partie 6 — Étape 32 : Gestion centralisée des erreurs

[← Précédent](31-validation-des-donnees.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](33-introduction-aux-bases-de-donnees.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Centraliser les erreurs HTTP
- Créer des erreurs métier simples
- Éviter les `try/catch` répétitifs
- Produire des réponses d’erreur cohérentes

## 2. Théorie

Une API devient plus maintenable lorsque les erreurs suivent un format uniforme et sont traitées au même endroit.

Le middleware d’erreur Express possède une signature particulière avec quatre paramètres.

Cette étape appartient à **Partie 6 — Création d’API avec Node.js et TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
app.use((err, req, res, next) => { ... });
```
```ts
class AppError extends Error { ... }
```

## 4. Exemples expliqués

```ts
class AppError extends Error {
  constructor(public status: number, message: string) {
    super(message);
  }
}

app.use((err: unknown, _req, res, _next) => {
  if (err instanceof AppError) {
    return res.status(err.status).json({ error: err.message });
  }
  res.status(500).json({ error: "Erreur interne" });
});
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Pourquoi centraliser les erreurs ?
2. Quel code utiliser pour une ressource inexistante ?
3. Pourquoi ne pas exposer toutes les erreurs internes au client ?
4. Quel avantage apporte une classe `AppError` ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un middleware d’erreur minimal.

### Exercice intermédiaire

Créer une erreur 404 métier.

### Exercice de réflexion

Faire remonter une erreur depuis un service jusqu’au middleware d’erreur.

---

[← Précédent](31-validation-des-donnees.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](33-introduction-aux-bases-de-donnees.md)
