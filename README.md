# Régie du Théâtre des Six Horizons

Simulateur de régie complète pour une salle fictive à tribune tournante : 2 400 places et six plateaux en cercle. Deux spectacles originaux :

- *Le Convoi des Neiges*, environ 30 minutes, 96 tops ;
- *Le Serment de Bronze*, environ 8 minutes, 38 tops.

Tout fonctionne dans le navigateur, sans installation ni serveur.

## Mettre en ligne sur GitHub Pages

1. Créer un dépôt et y déposer `index.html`, `README.md` et le dossier `lib`.
2. Ouvrir **Settings > Pages**, choisir la branche `main` et le dossier `/ (root)`, puis enregistrer.
3. L'adresse du site s'affiche au bout d'une minute environ.

En local, il suffit d'ouvrir `index.html` dans un navigateur récent.

## Les pupitres

| Onglet | Contenu |
|---|---|
| Sécurité | Préparation de la salle, ouverture au public, chaînes de sécurité, évacuation |
| Machinerie | Rotation de la tribune, jusqu'à 23 axes motorisés, verrouillages |
| Lumière | 24 circuits, généraux, poursuites, noir sec, sortie DMX |
| Son | Console, 24 grappes de diffusion, micros HF, musiques, ambiances, bruitages |
| Vidéo | 6 écrans, 9 vidéoprojecteurs, serveur principal et serveur de secours |
| Effets | Brouillard, pluie, neige, flammes, artifices, gaz et armement |
| Écrire la conduite | Modifier, ajouter, importer ou exporter les tops |
| Mes médias | Importer musiques, voix, bruitages, images et vidéos |
| Formateur | Déclencher des incidents, accélérer le temps, choisir les pupitres tenus à la main |
| Bilan | Précision des tops, incidents, satisfaction, export du journal |

**A** annonce « attention », **Espace** envoie le top. Un double-clic sur un top de la liste s'y repositionne.

## Plusieurs écrans

« Détacher » ouvre à part le pupitre affiché. Adresses directes : `?poste=lumiere`, `son`, `video`, `machinerie`, `effets`, `securite` ou `vue` (vue 3D seule). Les fenêtres doivent être sur le même ordinateur et dans le même navigateur, avec la régie principale ouverte.

## Déroulé d'une journée

Trois séances s'enchaînent. Entre deux séances, il faut remettre les décors en place, changer les batteries HF et recharger liquide, gaz et artifices.

Avant chaque top, la régie annonce « attention » et les pupitres concernés répondent. En cas d'incident, la bonne décision ouvre une procédure de quatre étapes à faire dans l'ordre. L'onglet Sécurité propose aussi un mode dégradé et l'annulation.

L'intercom parle si le navigateur dispose d'une voix de synthèse française.

## Mes médias

Les fichiers importés restent dans le navigateur (IndexedDB) : ils ne sont ni envoyés en ligne, ni inclus dans le dépôt. Ils s'utilisent dans la conduite avec leur clé, par exemple `jouer perso-mon-theme`.

## Écrire sa conduite

Chaque top contient des commandes, une par ligne :

```
tribune p3
axe r3 100 6
lum p3.face 80 4 #ffb060
jouer depart
video p3 port 80 5
fx brouillard p3 50 15
```

L'aide-mémoire complet est dans l'onglet « Écrire la conduite ». La conduite modifiée est gardée dans le navigateur ; l'exporter en JSON pour la conserver.

## Modifier le code

Dans `index.html`, les parties 1 à 1 quater regroupent les plateaux, les axes, les conduites, les incidents et les médias. Les autres parties sont le moteur, le son, la vue 3D, les pupitres et le démarrage.

## À savoir

- Projet indépendant, sans lien avec un parc ou un spectacle existant. Histoires, décors, musiques, nom de salle et logo sont originaux.
- Les vitesses, seuils et procédures sont des valeurs de simulation, pas des consignes d'exploitation.
- La vue 3D utilise [three.js](https://threejs.org) r128 (licence MIT), fourni dans `lib`.
