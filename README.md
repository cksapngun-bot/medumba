# Mə̀dʉ̂mbɑ̀ pas à pas

Application web d’apprentissage du mə̀dʉ̂mbɑ̀ (langue bamiléké du Cameroun), dans l’esprit de Duolingo : alphabet, tons, règles d’orthographe et premières lectures, avec audio enregistré et validation de la prononciation.

## Lancer en local

L’application est une page statique (`index.html` + dossier `audio/`). Servez le dossier avec n’importe quel serveur web, par exemple :

    python3 -m http.server 8000

puis ouvrez http://localhost:8000. (Ouvrir le fichier directement peut bloquer le chargement des sons.)

## Héberger avec GitHub Pages

Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.

## Contenu

- `index.html` : toute l’application (leçons, exercices, moteur de reconnaissance vocale).
- `audio/l00.mp3` … `audio/l32.mp3` : les 33 lettres, dans l’ordre du manuel.
- `audio/t-h|m|b|d|u.mp3` : ton haut, moyen, bas, descendant, montant.

## Synthèse vocale

Le carnet [`entrainement/medumba_tts_colab.ipynb`](entrainement/medumba_tts_colab.ipynb) affine un modèle MMS-TTS (Meta, licence CC-BY-NC 4.0) avec le corpus exporté depuis le studio (`studio.html`, accès par mot de passe).
Ouvrir directement dans Google Colab : https://colab.research.google.com/github/cksapngun-bot/medumba/blob/main/entrainement/medumba_tts_colab.ipynb
