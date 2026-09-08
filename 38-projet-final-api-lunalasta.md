# Projet final — API Lunalasta

[← Étape 37](37-crud-api-plus-postgresql.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md)

> **Mode élève :** construis ce projet progressivement. Ne demande une correction qu’après avoir tenté chaque bloc.

---

## 1. Objectifs

- Concevoir une API REST complète
- Organiser le projet en couches
- Utiliser PostgreSQL
- Réutiliser toutes les notions du parcours

## 2. Théorie

Le projet final sert de synthèse : il doit être développé progressivement, sans sauter directement vers une solution complète.

L’objectif est de construire une API autour de ressources comme `characters` et `cards`, avec validation, gestion d’erreurs et persistance PostgreSQL.

## 3. Syntaxe Node.js et TypeScript

```text
GET /characters
```
```text
POST /characters
```
```text
GET /cards
```
```text
POST /cards
```
```text
GET /characters/:id/cards
```

## 4. Exemple d’architecture

```text
src/
├── controllers/
├── routes/
├── services/
├── repositories/
├── models/
├── middleware/
├── database/
└── server.ts
```

## 5. Questions de compréhension

1. Quelles couches souhaites-tu créer et pourquoi ?
2. Quelles tables sont nécessaires ?
3. Quelles validations doivent être faites côté API ?
4. Quels codes HTTP utiliser pour création, erreur de validation et ressource absente ?

## 6. Exercices

### Exercice facile

Définir le schéma des tables et les routes.

### Exercice intermédiaire

Implémenter le CRUD `characters`.

### Exercice de réflexion

Ajouter les cartes et leur relation avec les personnages.

### Exercice de synthèse final

Ajouter validation, gestion centralisée des erreurs et tests Postman.

---

[← Étape 37](37-crud-api-plus-postgresql.md) · [🏠 Accueil](Home.md) · [📚 Programme](Programme.md)