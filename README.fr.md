[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **Français** · [العربية](README.ar.md) · [Português](README.pt.md)

# FrameKeel Studio

**Du scénario au montage, plan par plan.** FrameKeel Studio réunit les outils de production sur votre ordinateur, pour le cinéma indépendant, l’animation et la publicité. Si le client souhaite changer une prise, comparez les versions et remplacez uniquement le passage concerné.

[Télécharger FrameKeel Studio (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Notes de version](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

Édition communautaire gratuite. Testée sur Mac avec puce Apple, sous macOS et Chrome. Interface et guides en sept langues. La langue par défaut est l’anglais. Modifiez-la sous le logo ou dans les réglages du canevas. Le navigateur mémorise votre choix. Aucun compte ni clé pour démarrer. La génération en ligne est facturée séparément.

![Comparaison de modèles vidéo, tarifs indicatifs et évaluations locales dans FrameKeel Studio](screenshots/compare.png)

## Fonctions

- Décomposez le scénario en actions et en plans modifiables. Distinguez l’image initiale, le mouvement de caméra et les raccords. Réutilisez les références des personnages, des décors et des accessoires.
- Choisissez pour chaque plan un déplacement de caméra entre plusieurs calques, le montage de prises existantes ou la génération vidéo. Avec Blender, préparez aussi les cadrages et l’éclairage d’un produit.
- Comparez les modèles d’image, de vidéo, de voix, de musique et de langage grâce aux tarifs indicatifs et à vos propres essais A/B.
- Ajustez les plans, synchronisez les voix et les sous-titres, mixez la musique et exportez localement. Retrouvez les défauts par repère temporel et séparez la livraison client de l’archive de travail.

## Télécharger et lancer sur macOS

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

- Ouvrez `Réglages des modèles` → `Comparer les modèles` → `Images`. Choisissez deux modèles et deux fichiers locaux différents. Notez les résultats sans lancer de génération.
- Sélectionnez `Nouveau projet de film` pour un film ou `Publicité vidéo` pour un spot. Retrouvez les projets enregistrés dans `Tous les projets`.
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

FrameKeel Studio · Community v62 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
