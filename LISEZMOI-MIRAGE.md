# MIRAGE : mise en ligne (studio AterWork)

MIRAGE est une application SÉPARÉE de Quatro. Elle a besoin de son PROPRE projet Firebase et de son propre dossier sur GitHub Pages.

## 1. Firebase (nouveau projet)
1. console.firebase.google.com > Ajouter un projet (ex. `Echo-game`).
2. Build > Authentication > Get started > activer **Anonyme** (et **Google** si tu veux les comptes).
3. Build > Realtime Database > Créer (région europe-west1).
4. Onglet **Règles** : colle le contenu de `database.rules.json` et clique Publier.
5. Paramètres du projet > Général > ajoute une appli Web, copie `apiKey` et l'URL de la base.

## 2. config.js
Copie `config.example.js` en `config.js`, remplis `apiKey` et `databaseURL`. Ne l'écrase plus ensuite lors des mises à jour.

## 3. GitHub Pages
Nouveau dépôt `mirage` (public), envoie TOUT le contenu de ce dossier (+ ton `config.js`), Settings > Pages > Deploy from branch > main. Adresse : `https://sprityongodnes.github.io/mirage/`.

## 4. Facultatif
- Google : crée un ID client Web, ajoute `https://sprityongodnes.github.io` aux origines autorisées, puis `window.QUATRO_GOOGLE={clientId:"..."}` dans config.js. Ne mets JAMAIS le « code secret du client » dans le jeu.
- Tournois officiels : dans la base, crée `admins/<ton identifiant>/ok = true` (ton identifiant s'affiche à la création d'un tournoi).

## Modes de jeu (tous dispo : bot, classé, privé, tournoi)
Classique, Reflet éclair, Reflet 90°, Quintette mixte, Chaos (les trois règles ensemble). Le classé n'apparie que des joueurs du même mode. L'Elo en ligne est commun à tous les modes.

## Contenu
16 leçons, 90 puzzles vérifiés par le moteur, entraînement libre (menaces, indice), analyse de tes erreurs, défi du jour (partie + puzzle, classement).

## Limites de la v1
Français uniquement, pas de skins. 5 niveaux de bot fixes.
