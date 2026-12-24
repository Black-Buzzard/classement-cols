# Classement des cols à vélo

Un site qui classe les cols de vélo selon un score calculé tranche par tranche, avec des réglages modifiables. Il fonctionne entièrement dans le navigateur : pas de serveur, pas de base de données, hébergement gratuit avec GitHub Pages.

## Ouvrir le site

**👉 [https://black-buzzard.github.io/classement-cols/](https://black-buzzard.github.io/classement-cols/)**

Cliquez sur ce lien, ou copiez l'adresse dans un navigateur, sur ordinateur comme sur téléphone. Il n'y a rien à installer.

Si le dépôt change de propriétaire, l'adresse devient `https://nouveau-pseudo.github.io/classement-cols/` : pensez à mettre ce lien à jour.

## Le score

Chaque col est découpé en tranches de longueur fixe (50 m par défaut). Le score du col est la **somme des scores de ses tranches** :

> score d'une tranche = distance (km) × pente (%) ^ puissance × (1 + altitude ÷ diviseur) × poids

- **distance** : longueur de la tranche ; la dernière va jusqu'au sommet ;
- **pente** : en %, entre le début et la fin de la tranche ; une tranche plate ou en descente vaut 0 ;
- **altitude** : au milieu de la tranche, en mètres ;
- **poids** : augmente régulièrement du « poids au pied du col » (0,5 par défaut) jusqu'à 1 au sommet.

Avant le découpage, les altitudes sont lissées par une moyenne glissante (200 m par défaut). La puissance, le diviseur d'altitude, le poids au pied, la longueur des tranches et le lissage sont réglables sur le site.

## D'où viennent les données

Tout vient des services gratuits de l'IGN (Géoplateforme), en France uniquement :

- **Altitudes** : celles de la route dans la BD TOPO, plus précises que celles d'un GPS. Les tunnels, les passages sans altitude (jusqu'à 500 m) et les sauts de plus de 3 m sont remplacés par une pente régulière.
- **Itinéraires** : la route la plus courte entre le départ et le sommet. Si un point n'est pas accessible en voiture (col de la Loze, par exemple), le site cherche un passage par les voies goudronnées ouvertes aux vélos, sans sentiers ni chemins.
- **Recherche de lieux** : le géocodage de l'IGN.

Ces données sont sous Licence Ouverte 2.0 : la source doit rester citée, ce que fait le bas de la page.

## La carte

La carte montre le tracé de chaque col, avec son rang au sommet. Le tracé est enregistré avec le col (champ `trace` de `donnees.js`, une liste de points latitude, longitude), simplifié à 10 m près pour rester léger. Il sert seulement au dessin, jamais au calcul du score. Un col sans tracé reste classé mais n'apparaît pas sur la carte : il faut le supprimer puis l'ajouter à nouveau.

## Les fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | La page : affichage, réglages, carte, graphique, fenêtre « Ajouter un col ». |
| `moteur.js` | Le calcul du score, les appels à l'IGN et l'enregistrement dans le navigateur. |
| `donnees.js` | Le classement publié : les réglages par défaut et le profil d'altitude et le tracé de chaque col. |

Les visiteurs peuvent changer les réglages, ajouter des cols et masquer des cols publiés. Tout cela reste dans leur navigateur et ne modifie jamais le site.

## Mettre à jour le classement publié

1. Sur le site en ligne, ajoutez les cols voulus, masquez ceux à retirer et choisissez les réglages par défaut.
2. Cliquez sur **Télécharger pour publier** : vous obtenez un nouveau `donnees.js`.
3. Sur GitHub, ouvrez le dépôt, cliquez sur **Add file**, puis **Upload files**, déposez ce fichier et validez avec **Commit changes**.
4. Après une ou deux minutes, le site affiche le nouveau classement.

## Modifier le site

Modifiez `index.html` ou `moteur.js`, directement sur GitHub (icône crayon) ou sur votre ordinateur. Pour essayer en local, lancez un petit serveur dans le dossier du projet, par exemple `python3 -m http.server`, puis ouvrez `http://localhost:8000`. Ouvrir `index.html` par double-clic peut bloquer certaines fonctions.

Repères dans le code :

- formule du score : fonction `detailTranches` dans `moteur.js` ;
- lissage et découpage en tranches : `lisser` et `reechantillonner` ;
- carte des cols : fonction `situer` dans `index.html` ;
- couleurs des pentes : variables `--p0` à `--p5` en haut de `index.html` ;
- réglages proposés et leurs limites : tableau `REGLAGES` en haut de `moteur.js`.

Si le format de `donnees.js` change, gardez la compatibilité avec les fichiers existants ou republiez le classement.

## Mise en ligne avec GitHub Pages

Dans le dépôt, allez dans **Settings**, puis **Pages**. Dans **Branch**, choisissez `main` et `/ (root)`, puis **Save**. Le site est publié à l'adresse `https://pseudo.github.io/nom-du-depot/`.
