[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **Français** · [العربية](README.ar.md) · [Português](README.pt.md)

# FrameKeel Studio

**Un canevas infini pour le cinéma, la publicité et l’animation 3D.** FrameKeel Studio réunit scénario, références, découpage et montage dans un projet local. Suivez une scène jusqu’au montage final ou retrouvez directement le seul plan à refaire.

[Télécharger FrameKeel Studio (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Notes de version](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

![Last Signal · À gauche, le scénario et le dessin de Pip. Au centre, le découpage. À droite, trois études de cadrage importées.](screenshots/canvas.png)

*Last Signal · À gauche, le scénario et le dessin de Pip. Au centre, le découpage. À droite, trois études de cadrage importées.*

## Canevas infini | Du scénario à la séquence

Placez librement les blocs de texte, d’image et de vidéo. Reliez chaque plan à ses références. Prenez du recul pour lire la séquence ou suivez un lien jusqu’au dessin du personnage. Rangez les blocs par étape de production ou sur une grille.

Créez un canevas par scène ou dupliquez-le pour essayer une autre ouverture. Réutilisez personnages, décors et accessoires de la bibliothèque. Déplacer une carte ne change pas le montage : c’est la timeline qui fixe l’ordre de lecture.

### Cinéma et séries | Un tournant en trois plans

Une voix perce les parasites : « Pip, rentre à la maison. » Le plan large révèle son isolement. La caméra s’approche de ses yeux qui s’éclairent. Une impulsion bleue sur le récepteur suffit à donner sa réponse.

- Décomposez le scénario en temps forts modifiables ou passez au découpage. Précisez cadre, mouvement, lumière, dialogue, son et durée.
- Séparez la composition de la première image du mouvement à venir. Combinez plans générés par IA, rushes existants et illustrations en parallaxe 2,5D.
- Visionnez les prises et choisissez une version. Remplacez seulement le deuxième plan dans le montage et gardez la prise précédente pour comparaison.

### Publicité | Du visuel principal au film produit

Préparez une image fixe avec des références distinctes pour la composition, les finitions et la lumière. Passez à la publicité vidéo dans le même projet et reprenez les éléments archivés.

![Sunbeam · Vue d’ensemble de l’appareil, reflet dans l’objectif, puis détail du déclencheur en rythme.](screenshots/ad.png)

*Sunbeam · Vue d’ensemble de l’appareil, reflet dans l’objectif, puis détail du déclencheur en rythme.*

« Gardons le boîtier orange, mais atténuons le reflet. » Comparez les variantes du plan 02 à la photo produit. Remplacez cet insert sans toucher à l’ouverture ni au déclic final. Pour respecter la géométrie exacte, importez le modèle 3D dans le studio virtuel.

### Animation 3D | Du mouvement à la lumière

Dans Blender, vérifiez les positions, les occultations et les trajectoires de caméra. Le modèle sans texture sert au cadrage ; les couleurs et les matières viennent des références artistiques.

![Studio virtuel · Première image rendue dans Cycles avec une focale de 50 mm et deux clés de caméra aux images 1 et 96.](screenshots/studio.png)

*Studio virtuel · Première image rendue dans Cycles avec une focale de 50 mm et deux clés de caméra aux images 1 et 96.*

Importez un fichier .blend préparé. Animez une orbite, une rotation du produit ou un balayage lumineux. Vérifiez le cadre dans Workbench, l’éclairage dans Eevee et les reflets dans Cycles. Testez six images avec les réglages finaux pour estimer le temps de rendu, puis rattachez le clip au plan. La modélisation et le rig se font dans Blender, à installer séparément.

### Montage et livraison | Du timecode au plan source

Ajustez les coupes, synchronisez voix et sous-titres, mixez la musique et exportez en MP4 en local avec FFmpeg. Depuis le contrôle qualité, retrouvez l’instant et le plan à corriger. Séparez le livrable client de l’archive du projet modifiable.

Comparez les capacités, les prix indicatifs et vos propres essais pour les modèles d’image, de vidéo, de voix, de musique et de texte. Les illustrations sont des rendus Blender originaux. Les projets de démonstration ne sont pas inclus et ne constituent pas un test de modèle.

[Comparaison de modèles vidéo, tarifs indicatifs et évaluations locales dans FrameKeel Studio](screenshots/compare.png)

## Télécharger et lancer sur macOS

Édition communautaire gratuite. Testée sur Mac avec puce Apple, sous macOS et Chrome. Interface et guides en sept langues. La langue par défaut est l’anglais. Modifiez-la sous le logo ou dans les réglages du canevas. Le navigateur mémorise votre choix. Aucun compte ni clé pour démarrer. La génération en ligne est facturée séparément.

[Node.js 24 LTS](https://nodejs.org/en/download) · [FFmpeg](https://ffmpeg.org/download.html)

Installez Node.js 24 LTS. Téléchargez `FrameKeel-Studio.zip` ci-dessus, et non l’archive `Source code` de GitHub. Double-cliquez pour décompresser. Dans Terminal, saisissez `cd` suivi d’une espace, faites glisser le dossier contenant `start.mjs` et appuyez sur Entrée. Exécutez les deux commandes ci-dessous. Pas besoin de `npm install`.

```sh
node --version
node start.mjs
```

[http://127.0.0.1:5489/](http://127.0.0.1:5489/) · Ouvrez cette adresse dans Chrome et laissez Terminal ouvert. Sur la page d’accueil, `Démarrage rapide` donne accès aux guides locaux. Pour relancer l’application, exécutez `node start.mjs` dans le même dossier.

Pour vérifier les médias et exporter localement, installez FFmpeg et ffprobe et ajoutez-les au PATH. Testez les commandes dans le même terminal avant le démarrage. Blender et Edge TTS sont facultatifs et s’installent séparément.

```sh
ffmpeg -version
ffprobe -version
```

## Essayer sans dépenser de crédits

- Créez un projet de film, reliez un scénario à une image et rangez le canevas par étape. Ajustez le zoom, enregistrez et rouvrez le projet.
- Ouvrez `Réglages des modèles` → `Comparer les modèles` → `Images`. Choisissez deux modèles et deux fichiers locaux différents. Notez les résultats sans lancer de génération.
- Après validation d’une vidéo, ouvrez `Production` → `Montage`, ajoutez-la avec + et ajustez sa durée. Vérifiez et confirmez le rendu local via `Rendu et export` → `Rendu vidéo local`.

## Fichiers et services

Facultatif : après le premier lancement, modifiez `$HOME/.ai-video-board-community/providers.env` en texte brut. Renseignez uniquement vos clés, par exemple `DEEPSEEK_API_KEY`. Limitez les droits avec la commande suivante et redémarrez. Ne collez aucune clé dans les consignes ou les noms de modèles.

```sh
chmod 600 ~/.ai-video-board-community/providers.env
```

Vos projets sont stockés localement. Les fonctions en ligne transmettent les contenus nécessaires au prestataire choisi. Vérifiez les frais avant de confirmer. Créez la musique sur Suno, téléchargez-la puis importez-la. Aucun compte ni crédit n’est fourni.

Enregistrez, attendez la fin des tâches puis appuyez sur `Ctrl+C` dans Terminal. Avant une mise à jour, sauvegardez en lieu sûr le dossier `$HOME/.ai-video-board-community/` qui contient projets et clés. Ne partagez ni le dossier ni les journaux privés. N’exposez pas les ports 5489 et 5490 à Internet.

## Dépannage

- Si `node --version` échoue, installez Node.js 24 et relancez Terminal. Si `start.mjs` est introuvable, vérifiez le dossier décompressé.
- Si la page ne s’ouvre pas, consultez Terminal. Arrêtez l’ancienne instance et vérifiez que les ports 5489 et 5490 sont libres. Utilisez l’adresse locale plutôt que le fichier index.html.

FrameKeel Studio · Community v63 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
