# Font Selector

Un outil d'une page pour composer des combinaisons de fontes, avec de vrais textes.
Ouvrir `index.html` dans le navigateur (double-clic, pas besoin de serveur).

## Fichiers

- `index.html` : l'outil (CSS + JS dans le fichier). Les textes d'exemple
  (français, anglais, latin, signes) sont dans la constante `TEXTES`.
- `fontes/` : les fontes proposées (cas A) et leur index `fontes/fontes.js`.
  Pour l'instant : les 24 familles libres de la typothèque.
- L'interface n'utilise que des fontes système (sans-serif et monospace) ; le titre est un SVG.
- `outils/maj-fontes.py` : lit les fichiers de `fontes/` et écrit `fontes/fontes.js`.
- `outils/copier-libres.py` : recopie les familles libres de la typothèque dans `fontes/`.
- `_ancien-svg/` : première version à base de SVG, plus utilisée (peut être supprimée).

## Ajouter ou retirer des fontes (cas A)

1. Déposer les fichiers (.woff2, .woff, .otf, .ttf) dans `fontes/`, un dossier par famille.
2. `python3 outils/maj-fontes.py` (prérequis : `pip install fonttools`, et `brotli` pour lire les .woff2).
3. Recharger la page.

Le navigateur ne peut pas lister un dossier quand la page est ouverte d'un
double-clic : c'est `fontes/fontes.js` qui lui dit quelles fontes existent.
On peut aussi le modifier à la main. Format :

    ajouterFontes({
     "source": "Fontes locales",
     "racine": "",                       // relatif au dossier de fontes.js (ou une URL : cas B)
     "fontes": [
      { "nom": "Spectral", "classement": "3.3_Sér_Réales", "empattement": "serif", "licence": "Lib",
        "styles": [ { "nom": "Regular", "poids": 400, "italique": false, "fichier": "Spectral/Spectral-Regular.otf" } ] }
     ]
    });

`empattement` : `serif`, `sans` ou `autre`. `classement` : codes de la typothèque
(`3.2_Sér_Garaldes`…). Ces trois champs, s'ils ont été remplis à la main, sont
conservés quand on relance le script.

## Sources de fontes

Cochées dans la colonne de droite (« Fontes ») :

- **local** : `fontes/fontes.js` (ce dossier).
- **Typothèque** : `../Eracom_Typotheque_v4_0/fontes.js`, si le dossier est à côté de font-selector.
  Régénérer : `python3 outils/maj-fontes.py ../Eracom_Typotheque_v4_0 --source "Typothèque"`.
  Les fichiers OTF/TTF sont préférés aux fichiers web ; le dossier « 8. Non-Latines » est ignoré.
  Depuis la v4 de la typothèque, les étiquettes du Finder des fichiers (é_Cla_…, é_Lic_…, é_Fdr_…)
  donnent le classement, l'empattement, la licence et les infos (fonderie, squelette, OpenType…).
  Lancer le script sur le Mac avec brotli installé, sinon les fichiers .woff2 sont ignorés.
  Firefox refuse les fontes situées hors du dossier de la page : utiliser Chrome ou Safari.
- **Fontes Libres MS** : `fontes.json` chargé depuis GitHub (dépôt `coursweb/fontes-libres`).
  Le dossier `../fontes-libres-ms/` est prêt à être poussé. Adresse : constante `SOURCES_WEB`
  dans le script de `index.html`. Index : `python3 outils/maj-fontes.py ../fontes-libres-ms --json --source "Fontes Libres MS"`.

Rôles, réglages et favoris sont gardés dans le navigateur (localStorage).
Exporter les favoris en JSON pour les sauvegarder ou les rendre.

## Réalisation

Le projet initial a été réalisé le 13.12.2026 par Manuel Schmalstieg, avec utilisation de le module LLM Claude Opus 5.5.