# Installation dans un GitHub Wiki

GitHub stocke le wiki dans un dépôt Git séparé.

Exemple :

```bash
git clone https://github.com/UTILISATEUR/DEPOT.wiki.git
```

Copie ensuite le contenu de ce dossier dans le dépôt `.wiki`, puis :

```bash
git add .
git commit -m "Ajout du cours Node.js + TypeScript"
git push
```

Fichiers spéciaux :
- `Home.md` : page d’accueil
- `_Sidebar.md` : menu latéral automatique
- `_Footer.md` : pied de page automatique
- `_Header.md` : simple référence documentaire ; GitHub Wiki ne le charge pas automatiquement
