# Skyjo (version personnelle non officielle)

Jeu de cartes à deux, sur téléphone. Sans lien avec l'éditeur du jeu ; visuels propres à ce dépôt.

## Pseudo et invitations

- Pseudo obligatoire pour jouer en ligne (facultatif en direct), commun à Orapa Mine, Codenames Duo, Skyjo et au menu.
- Invitation : QR code, lien ou code. Le bouton « Scanner un QR code » ouvre la caméra dans le jeu. Sur iPhone, l'appareil photo ouvre Safari : la page propose alors de copier le code. La lecture du QR code charge au besoin jsQR depuis unpkg.

## Publier

1. Créer un dépôt public `skyjo-duo`.
2. Déposer à la racine tous les fichiers de l'archive.
3. Settings, Pages, branche `main`, `/ (root)`.
4. Adresse : https://simsim-1705.github.io/skyjo-duo/

Firebase : la base d'Orapa Mine est réutilisée. Pour jouer à trois, publier une fois les règles de `firebase-rules.json` (console Firebase, Realtime Database, Règles).

## Jouer

En ligne (différé, code de 12 caractères) ou en direct (code court ou échange manuel). Navigation en bas : Accueil, Jouer, Statistiques, Réglages. Cinq touchers sur le titre affichent le mode debug.

## À trois

En ligne seulement (la connexion directe reste à deux). Choisir « 3 » avant « Créer une partie », partager le code ou le QR code, puis « Lancer la partie » quand les deux autres sont dans la salle d'attente. Les trois doivent avoir la dernière version du jeu. Il faut publier les règles de `firebase-rules.json` (ajout de `third`), sinon le troisième joueur est refusé. Si un joueur s'arrête, la partie se bloque et doit être abandonnée.

## Règles appliquées

150 cartes de -2 à 12, 12 cartes par joueur en 4 colonnes, 2 retournées au départ. Défausse : échange obligatoire. Pioche : garder, ou défausser puis retourner une carte. Colonne de trois valeurs identiques retirée. Dernier tour quand un joueur a tout retourné ; son total positif est doublé s'il n'est pas strictement le plus bas. Fin à 100 points, le plus bas gagne. Les lignes identiques ne comptent pas.

## Limite

Les deux téléphones connaissent la pioche et les cartes cachées (elles découlent d'une graine partagée). Rien ne les affiche, mais un joueur qui bricole le navigateur pourrait les lire.

## Notifications

Cloche dans la partie en ligne, ou Réglages : « Me prévenir quand c'est à moi ». À activer sur chaque téléphone. Elles fonctionnent application fermée et passent par le serveur d'envoi d'Orapa Mine (aucun coup ni code n'y transite). Sur iPhone, le jeu doit être ouvert depuis l'icône de l'écran d'accueil. En partie en direct, la notification n'arrive que si le jeu est ouvert en arrière-plan.
