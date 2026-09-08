# Partie 2 — Étape 13 : Classes et programmation orientée objet

[← Précédent](12-manipulation-avancee-des-tableaux.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](14-gestion-des-erreurs.md)

> **Mode élève :** réponds aux questions et réalise les exercices avant de demander la correction ou l’étape suivante.

---

## 1. Objectifs

- Créer une classe et un constructeur
- Définir des propriétés et méthodes
- Comprendre `public`, `private`, `protected`
- Découvrir l’héritage sans en abuser

## 2. Théorie

Une classe sert à décrire des objets possédant un état et un comportement. Elle n’est pas obligatoire partout : de simples objets et fonctions suffisent souvent.

L’encapsulation limite l’accès direct à certains détails internes.

Cette étape appartient à **Partie 2 — TypeScript intermédiaire**. Le but est de maîtriser la notion avant de poursuivre.

## 3. Syntaxe Node.js et TypeScript

```ts
class Personnage { constructor(public nom: string) {} }
```
```ts
private vie: number = 100;
```
```ts
class Archer extends Personnage { ... }
```

## 4. Exemples expliqués

```ts
class Personnage {
  constructor(public nom: string, private vie: number) {}

  subirDegats(valeur: number): void {
    this.vie = Math.max(0, this.vie - valeur);
  }

  getVie(): number {
    return this.vie;
  }
}

const lunalasta = new Personnage("Lunalasta", 100);
lunalasta.subirDegats(20);
console.log(lunalasta.getVie());
```

### Explication

1. Lis d’abord le code sans l’exécuter et essaie de prédire le résultat.
2. Identifie les valeurs d’entrée, les transformations effectuées et la valeur ou l’effet produit.
3. Exécute ensuite l’exemple dans ton projet et compare le résultat avec ta prédiction.
4. Modifie une seule valeur à la fois afin d’observer précisément l’impact de chaque changement.

## 5. Questions de compréhension

1. À quoi sert un constructeur ?
2. Pourquoi utiliser `private` ?
3. Que représente `this` ?
4. Les classes sont-elles obligatoires en TypeScript ?

> Ne consulte pas de correction avant d’avoir formulé tes propres réponses.

## 6. Exercices

### Exercice facile

Créer une classe `Produit`.

### Exercice intermédiaire

Ajouter une méthode de réduction de prix.

### Exercice de réflexion

Créer une sous-classe spécialisée et expliquer si l’héritage est vraiment utile.

---

[← Précédent](12-manipulation-avancee-des-tableaux.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md) · [Suivant →](14-gestion-des-erreurs.md)
