# Partie 5 — Étape 23 : Petit projet de gestion de données

[← Précédent](22-json.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](24-comprendre-http-et-les-api-rest.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Construire un CRUD sur fichier JSON
- Séparer lecture, écriture et logique métier
- Réutiliser interfaces et fonctions asynchrones
- Valider les données avant sauvegarde

## 2. Théorie

Le CRUD signifie Create, Read, Update, Delete. Cette logique reviendra ensuite dans les API et les bases de données.

Même avec un simple fichier JSON, il faut déjà séparer les responsabilités.

Cette étape appartient à **Partie 5 — Fichiers et données avec Node.js**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
create / read / update / delete
```
```ts
await chargerDonnees()
```
```ts
await sauvegarderDonnees(donnees)
```

## 4. Exemples expliqués

```ts
interface Personnage {
  id: number;
  nom: string;
}

const personnages: Personnage[] = [];

function ajouter(personnage: Personnage): void {
  personnages.push(personnage);
}
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. Que signifie CRUD ?
2. Pourquoi centraliser la lecture du fichier dans une fonction ?
3. Pourquoi valider avant de sauvegarder ?
4. Quel problème peut poser deux écritures concurrentes dans le même fichier ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer un CRUD de personnages stocké dans `data.json`.

### Exercice intermédiaire

Ajouter une recherche par identifiant et une modification.

### Exercice de réflexion

Séparer le projet en modules `repository`, `service` et `index`.

---

[← Précédent](22-json.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](24-comprendre-http-et-les-api-rest.md)
