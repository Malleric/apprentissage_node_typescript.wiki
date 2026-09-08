# Partie 6 — Étape 31 : Validation des données

[← Précédent](30-middleware-express.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](32-gestion-centralisee-des-erreurs.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Valider les données entrantes
- Distinguer validation syntaxique et métier
- Retourner des erreurs 400 cohérentes
- Introduire progressivement une bibliothèque de validation

## 2. Théorie

TypeScript vérifie le code à la compilation, pas les données reçues depuis Internet. Les entrées HTTP doivent donc être contrôlées à l’exécution.

On distingue souvent validation de forme et règles métier.

Cette étape appartient à **Partie 6 — Création d’API avec Node.js et TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
typeof valeur === "string"
```
```ts
Number.isFinite(valeur)
```
```ts
res.status(400).json({ error: ... })
```

## 4. Exemples expliqués

```ts
function validerNiveau(niveau: unknown): niveau is number {
  return typeof niveau === "number" && Number.isInteger(niveau) && niveau >= 1;
}
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Pourquoi TypeScript ne suffit-il pas pour valider une requête HTTP ?
2. Qu’est-ce que le type `unknown` ?
3. Quelle différence entre données mal formées et règle métier invalide ?
4. Pourquoi centraliser la validation ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Valider un objet `CharacterInput`.

### Exercice intermédiaire

Retourner une liste d’erreurs de validation.

### Exercice de réflexion

Comparer une validation manuelle à l’usage d’une bibliothèque spécialisée.

---

[← Précédent](30-middleware-express.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](32-gestion-centralisee-des-erreurs.md)
