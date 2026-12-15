# Cosmos Store

Catalogue de la boutique Cosmos (fichiers lus par la console).

- `catalog.json` : les jeux et les applications
- `news.json` : les nouvelles (la date au format AAAA-MM-JJ, la plus récente est détectée toute seule)
- `media/` : pochettes et images

## Mise en ligne (GitHub Pages)
1. Crée un dépôt public nommé `cosmos-store` et envoie ces fichiers.
2. Dans le dépôt : Settings > Pages > Source : branche `main`, dossier `/ (root)`.
3. Ton adresse sera `https://TONPSEUDO.github.io/cosmos-store/`.
4. Dans `theme.qml`, mets cette adresse dans `property string storeUrl`.

## Ajouter une nouvelle
Ajoute un bloc dans `news.json`. La pastille rouge apparaît sur la console tant que la dernière nouvelle n'a pas été lue.

## Ajouter un jeu
Mets le zip dans les Releases du dépôt, ajoute un bloc dans `catalog.json` avec le lien `download` et l'empreinte `sha256`
(sur Mac : `shasum -a 256 fichier.zip`).
