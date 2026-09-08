# Partie 6 — Étape 27 : Routes, paramètres et query parameters

[← Précédent](26-express-avec-typescript.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](28-body-json.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Lire un paramètre de route
- Lire un query parameter
- Convertir une chaîne vers un nombre
- Valider les paramètres reçus

## 2. Théorie

Les paramètres de route identifient souvent une ressource précise. Les query parameters servent plutôt à filtrer, trier ou paginer.

Les données reçues dans l’URL sont des chaînes de caractères tant qu’elles ne sont pas converties.

Cette étape appartient à **Partie 6 — Création d’API avec Node.js et TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
app.get("/characters/:id", ...)
```
```ts
req.params.id
```
```ts
req.query.level
```

## 4. Exemples expliqués

```ts
app.get("/characters/:id", (req, res) => {
  const id = Number(req.params.id);

  if (Number.isNaN(id)) {
    return res.status(400).json({ error: "ID invalide" });
  }

  res.json({ id });
});
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle différence entre paramètre de route et query parameter ?
2. Quel type reçoit-on généralement depuis `req.params` ?
3. Pourquoi utiliser `Number.isNaN` ?
4. Quelle URL utiliser pour filtrer par niveau ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer `/products/:id`.

### Exercice intermédiaire

Créer `/products?minPrice=10`.

### Exercice de réflexion

Ajouter deux filtres optionnels sur une liste en mémoire.

---

[← Précédent](26-express-avec-typescript.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](28-body-json.md)
