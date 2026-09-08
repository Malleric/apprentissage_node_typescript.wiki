# Partie 6 — Étape 28 : Body JSON

[← Précédent](27-routes-parametres-et-query-parameters.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](29-architecture-d-une-api.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Activer `express.json()`
- Lire `req.body`
- Créer une ressource avec POST
- Valider les propriétés minimales

## 2. Théorie

Le body contient les données envoyées par le client. Express doit être configuré pour analyser le JSON.

Le serveur ne doit jamais faire confiance automatiquement au contenu reçu.

Cette étape appartient à **Partie 6 — Création d’API avec Node.js et TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
app.use(express.json());
```
```ts
req.body
```
```ts
res.status(201).json(...)
```

## 4. Exemples expliqués

```ts
app.use(express.json());

app.post("/characters", (req, res) => {
  const { nom, niveau } = req.body;

  if (typeof nom !== "string" || typeof niveau !== "number") {
    return res.status(400).json({ error: "Données invalides" });
  }

  res.status(201).json({ nom, niveau });
});
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Pourquoi faut-il appeler `express.json()` ?
2. À quoi sert `req.body` ?
3. Pourquoi retourner 201 après une création ?
4. Pourquoi faut-il valider les types malgré TypeScript ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un POST `/products`.

### Exercice intermédiaire

Refuser un produit sans nom.

### Exercice de réflexion

Ajouter une validation simple du prix.

---

[← Précédent](27-routes-parametres-et-query-parameters.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](29-architecture-d-une-api.md)
