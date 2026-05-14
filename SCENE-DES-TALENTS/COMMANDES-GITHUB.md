# Création du dépôt GitHub en ligne de commande

## Option 1 — avec GitHub CLI
```bash
gh repo create PRAFUL33290/SCENE-DES-TALENTS --public --source=. --remote=origin --push
```

## Option 2 — après création manuelle du dépôt sur github.com
```bash
git init
git add .
git commit -m "Initialise le mini-site Scène des Talents"
git branch -M main
git remote add origin https://github.com/PRAFUL33290/SCENE-DES-TALENTS.git
git push -u origin main
```
