<p align="center">
  <img src="docs/logo.png" width="96" alt="Logo de Soundboard">
</p>

<h1 align="center">Soundboard</h1>

<p align="center">
  <b>Français</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  Joue tes sons dans Discord et dans tes jeux, change ta voix et garde un œil sur ton micro, sans quitter la partie.<br>
  Gratuit, léger, pour Windows 10 et 11.
</p>

<p align="center">
  <a href="https://github.com/khelyan2k/Soundboard-releases/releases/latest"><b>Télécharger la dernière version</b></a>
</p>

<p align="center">
  <img src="docs/fr-playing.gif" alt="Plusieurs sons en lecture, avec leur progression" width="900">
</p>

---

## Sommaire

- [Pourquoi Soundboard](#pourquoi-soundboard)
- [Installation](#installation)
- [Configurer Discord (ou un jeu)](#configurer-discord-ou-un-jeu)
- [Fonctionnalités](#fonctionnalités)
- [Mises à jour](#mises-à-jour)
- [Désinstallation](#désinstallation)
- [Questions fréquentes](#questions-fréquentes)
- [Vie privée](#vie-privée)

## Pourquoi Soundboard

- **Tes sons, ta voix et le son du PC dans un seul micro.** Discord et tes jeux reçoivent tout en même temps, et tu entends tout dans ton casque.
- **Pensé pour jouer.** Raccourcis qui marchent en plein jeu, overlay par-dessus l'écran, audio en priorité temps réel : pas de coupure de micro, même dans les jeux gourmands.
- **Léger.** Un seul petit programme, sans navigateur caché, qui ne dessine rien quand sa fenêtre est réduite.
- **Simple à installer.** Le micro virtuel s'installe en un clic et s'appelle tout seul **Soundboard MIC**.
- **En français et en anglais**, au choix.

## Installation

**Il te faut** Windows 10 (version 2004 ou plus récente) ou Windows 11, en 64 bits.

1. Ouvre la page des [versions publiées](https://github.com/khelyan2k/Soundboard-releases/releases/latest) et télécharge `Soundboard_X.Y.Z_x64-setup.exe` (dans **Assets**).
2. Lance le fichier. Si Windows affiche « Windows a protégé votre PC », c'est normal pour une petite appli sans certificat payant : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Choisis ta langue, puis suis l'installation. Elle ne demande pas de droits administrateur et crée un raccourci sur le Bureau et dans le menu Démarrer.
4. Au premier lancement, si le micro virtuel n'est pas encore là, Soundboard propose de l'installer :
   - il télécharge VB-CABLE, le câble audio virtuel gratuit de [VB-Audio](https://vb-audio.com/Cable/), depuis son site officiel, et Windows vérifie sa signature ;
   - Windows demande l'autorisation administrateur (c'est un pilote audio) ;
   - dans la fenêtre qui s'ouvre, clique sur **Install Driver**, puis redémarre le PC si on te le demande.
5. C'est prêt. Le micro virtuel apparaît partout sous le nom **Soundboard MIC**.

## Configurer Discord (ou un jeu)

<img src="docs/fr-help.png" alt="Aide Discord en cinq étapes dans l'application" width="900">

1. Dans Discord : **Paramètres utilisateur** → **Voix et vidéo**.
2. **Périphérique d'entrée** : choisis **Soundboard MIC**.
3. Garde ton casque habituel en **Périphérique de sortie**.
4. Désactive la **suppression de bruit**, l'**annulation d'écho** et le **gain automatique** de Discord : ils prennent la musique et les effets pour du bruit. Soundboard a sa propre réduction de bruit, qui ne s'applique qu'à ta voix et laisse les sons intacts.
5. Pour parler en appuyant sur une touche, utilise l'**appuyer pour parler** de Soundboard plutôt que celui de Discord (celui de Discord couperait aussi les sons).

Même principe pour un jeu ou une autre appli : choisis **Soundboard MIC** comme micro. Le bouton **Aide Discord**, dans **Mixage**, rappelle ces étapes.

## Fonctionnalités

L'appli a six pages : **Sons**, **Mixage**, **Voix**, **Paramètres**, **Nouveautés** et **À propos**.

### Tes sons

<img src="docs/fr-sounds.png" alt="La page Sons avec ses catégories" width="900">

- Importe tes sons avec **Importer** ou en les glissant dans la fenêtre : MP3, WAV, OGG, FLAC, M4A/AAC, AIFF, sans limite de nombre.
- Range-les dans des catégories colorées (des flèches apparaissent quand il y en a beaucoup) et retrouve-les avec la recherche.
- Chaque son a son volume (jusqu'à 200 %), sa vitesse et son raccourci.
- Plusieurs sons peuvent jouer en même temps. Quand tu recliques sur un son déjà lancé, tu choisis s'il recommence, se superpose ou s'arrête.
- Clic droit sur un son ou une catégorie pour la modifier. **Échap** coupe tout.

### Le lecteur

- Pause et reprise, et barre de position pour te déplacer dans le son.
- Vitesse de ×0,5 à ×2, pendant la lecture, en gardant la hauteur de la voix ou non.

### Modificateur de voix

<img src="docs/fr-voice.gif" alt="Choix d'une voix : aiguë, écureuil, grave, monstre, robot, radio, écho" width="900">

- Neuf voix : **Normale**, **Aiguë**, **Écureuil**, **Grave**, **Monstre**, **Robot**, **Radio**, **Écho**, ou **Personnalisée** avec la hauteur de ton choix (de −12 à +12 demi-tons).
- L'effet s'applique en direct à ta voix envoyée sur Discord et en jeu, pas aux sons de la soundboard.
- Active **M'entendre** pour écouter ta voix modifiée dans ton casque.

### Overlay en jeu

<img src="docs/fr-overlay.gif" alt="Overlay : état du micro et sons en cours, par-dessus l'écran" width="720">

- **Overlay du micro** : un coup d'œil suffit pour savoir si ton micro est coupé. Il peut ne s'afficher que quand tu es coupé.
- **Overlay des sons en cours** : les sons qui jouent, avec leur progression.
- Les deux s'activent séparément. Tu choisis leur taille et leur opacité, et tu les places où tu veux avec **Déplacer**.
- Tes clics passent à travers, et l'overlay ne prend jamais la main sur le jeu.
- Visible par-dessus les jeux en **fenêtré** ou **plein écran fenêtré** (pas en plein écran exclusif).

### Ton micro

<img src="docs/fr-mic.png" alt="Réglages du micro : réduction de bruit et porte de bruit" width="900">

- Ton vrai micro est mélangé aux sons : Discord reçoit ta voix et les sons en même temps.
- **Réduction de bruit** : retire le souffle, le clavier et le ventilateur, comme dans OBS.
- **Porte de bruit** réglable avec un vumètre, pour couper le micro sous un certain niveau.
- **Appuyer pour parler** ou **toujours actif**, raccourci pour couper ou réactiver (la même touche peut servir aux deux), et petit bip dans le casque quand tu coupes ou réactives, comme sur Discord.

### Le son du PC

- Envoie **tout le son du PC** dans le micro virtuel, comme pour un stream, ou **seulement les applis choisies**.
- **Anti-écho** : Discord et les applis de ta liste sont laissés de côté, pour que les gens en appel ne s'entendent pas.

### La table de mixage

<img src="docs/fr-mixer.png" alt="La table de mixage : sources et sorties" width="900">

- Une ligne par source (sons, micro, son du PC) avec son vumètre, et une carte par sortie : le **micro virtuel** (ce que Discord entend) et le **casque** (ce que tu entends).
- **Limiteur** sur chaque sortie : le son ne sature pas, même en poussant le volume.
- **Profils de mix** (« Jeu », « Stream »…) à appliquer en un clic ou avec un raccourci.

### Les raccourcis

- Un raccourci par son, un pour tout arrêter, d'autres pour le micro et les profils.
- Touches simples, combinaisons avec Ctrl, Alt ou Maj, pavé numérique, F13 à F24, boutons latéraux et molette de la souris.
- Ils marchent en plein jeu, sans bloquer la touche dans le jeu.

### Au quotidien

- Fermer la fenêtre ne quitte pas l'appli : elle reste près de l'horloge, avec un menu pour tout arrêter, couper les raccourcis ou quitter.
- Lancement au démarrage de Windows, directement réduit si tu veux.
- Langue au choix (français ou anglais) et taille de l'interface réglable.
- La page **Nouveautés** liste ce qui change à chaque version.

## Mises à jour

Soundboard vérifie les mises à jour au démarrage puis toutes les 6 heures. Quand une version sort, un bandeau te la propose : un clic, et elle s'installe toute seule. Tes sons, tes catégories et tes réglages sont conservés.

Chaque mise à jour est signée : l'appli refuse tout fichier qui ne vient pas de ce dépôt.

## Désinstallation

1. **Paramètres Windows** → **Applications** → **Applications installées** → **Soundboard** → **Désinstaller**.
2. Coche **Supprimer les données de l'application** si tu veux aussi effacer tes sons et tes réglages.
3. Une fenêtre propose de **retirer VB-CABLE** en même temps. Réponds **Non** si une autre appli s'en sert.

## Questions fréquentes

**Mes amis n'entendent pas les sons.**
Vérifie que Discord utilise **Soundboard MIC** comme périphérique d'entrée et que le **micro virtuel** est allumé dans **Mixage**. Désactive aussi la suppression de bruit de Discord.

**Je n'entends pas les sons dans mon casque.**
Dans **Mixage**, allume le **casque** et vérifie le périphérique choisi.

**Ma voix modifiée ne passe pas.**
Le modificateur s'applique à ton micro : active **Utiliser mon micro** dans les réglages du micro, dans **Mixage**.

**Je ne vois pas l'overlay dans mon jeu.**
Passe le jeu en **plein écran fenêtré** (ou fenêtré sans bordure) : Windows n'affiche rien par-dessus un jeu en plein écran exclusif.

**Un raccourci ne marche pas dans un jeu.**
Vérifie qu'il n'est pas déjà pris par le jeu. Si le jeu tourne en administrateur, lance Soundboard en administrateur, lui aussi.

**Windows a bloqué l'installateur.**
C'est le filtre SmartScreen : **Informations complémentaires** → **Exécuter quand même**.

## Vie privée

Soundboard fonctionne entièrement sur ton PC. Il ne collecte rien, n'a pas de compte et n'envoie ni tes sons ni ta voix ailleurs que dans le micro virtuel. Il se connecte à internet seulement pour vérifier les mises à jour sur ce dépôt et, si tu le demandes, pour télécharger VB-CABLE depuis vb-audio.com.
