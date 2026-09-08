# Partie 1 — Étape 5 : Boucles

[← Précédent](04-conditions.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](06-fonctions.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Répéter une instruction avec `for` et `while`
- Parcourir un tableau avec `for...of`
- Utiliser `break` et `continue`
- Éviter les boucles infinies

## 2. Théorie

Une boucle répète un bloc de code. Le choix dépend de la manière dont on connaît ou non le nombre d’itérations.

`for...of` est particulièrement lisible pour parcourir les valeurs d’un tableau.

Cette étape appartient à **Partie 1 — Fondamentaux de la programmation avec TypeScript**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
for (let i = 0; i < 5; i++) { ... }
```
```ts
while (condition) { ... }
```
```ts
for (const valeur of tableau) { ... }
```
```ts
break;
```
```ts
continue;
```

## 4. Exemples expliqués

```ts
const noms = ["Lunalasta", "Lyséria", "Lysséa"];

for (const nom of noms) {
  console.log(nom);
}
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Quelle boucle utiliser si tu connais le nombre d’itérations ?
2. À quoi sert `break` ?
3. Quelle différence entre `for` classique et `for...of` ?
4. Quel risque présente un `while` mal contrôlé ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Afficher les nombres de 1 à 10.

### Exercice intermédiaire

Parcourir un tableau de noms et n’afficher que ceux de plus de 6 caractères.

### Exercice de réflexion

Créer une boucle qui s’arrête dès qu’elle rencontre la valeur `STOP`.

---

[← Précédent](04-conditions.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](06-fonctions.md)
