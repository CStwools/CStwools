<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img src="images/logo-light.png" alt="CStwools" width="482">
  </picture>
</p>

<p align="center">
  <b>Comprends tes matchs CS2 et progresse.</b><br>
  Une appli Windows gratuite qui analyse tes démos à ta place.<br>
  Dans la même fenêtre : un soundboard, des lineups de grenades, ton inventaire, les matchs pros et l'éclairage RGB.
</p>

<p align="center">
  <a href="https://github.com/CStwools/CStwools/releases/latest/download/CStwools.zip"><b>Télécharger CStwools</b></a> ·
  <a href="#installer">Comment l'installer</a> ·
  <a href="https://github.com/CStwools/CStwools/releases">Toutes les versions</a> ·
  <a href="https://cstwools.com/fr/">Site</a> ·
  <a href="https://discord.gg/ua7U6u9ZU4">Discord</a> ·
  <a href="https://ko-fi.com/cstwools">Ko-fi</a> ·
  <a href="README.md">English</a>
</p>

![La vue d'ensemble de Stats : dernière session, rating, rang et forme](images/stats-overview.webp)

## Stats : tes matchs, analysés pour toi

Connecte ton compte Steam en scannant un QR code. CStwools récupère ton historique de matchs, puis télécharge et analyse les démos de tes matchs, même avec CS2 fermé.

Faceit ne laisse pas les applis télécharger ses démos : tu cliques sur « Télécharger la démo » sur leur site, et CStwools fait le reste.

### Après chaque match

- Rapport du match et de toute la session : visée, duels, trades, utilitaires, économie
- Replay 2D de chaque round, avec les tirs et les grenades, et des heatmaps
- HLTV Rating 3.0, estimé d'après la démo (cartes du mappool actuel seulement, Rating 2.0 sur les autres)
- Clips automatiques de tes meilleurs rounds, enregistrés avec OBS

![Le rapport d'un match dans Stats](images/stats-report.webp)

![Le replay 2D d'un round dans Stats](images/stats-replay.webp)

### Pour progresser

- Un coach te compare aux joueurs de tes propres lobbies, compétence par compétence et carte par carte
- 3 priorités à travailler, chacune avec un exercice et un objectif chiffré
- Les situations à revoir, ouvertes dans le replay juste avant qu'elles arrivent

![Le coach de Stats : note globale, points forts et points faibles](images/stats-coach.webp)

### Ton profil

- Carte de joueur : ton rôle de chaque côté (entry, lurker, anchor, rotator...), ton arme et ton style
- Ton rang en Premier, Faceit et Compétitif, ta progression et tes records
- Ton pouls à l'écran pendant que tu joues, avec une montre ou une ceinture Bluetooth compatible

### Avec tes amis, et les pros

- « Qui carry ? » : toi et tes amis, sur les matchs joués ensemble
- Analyseur de démos pour les matchs où tu n'as pas joué : dépose la démo d'un pro ou d'un ami, tes stats ne changent pas

![« Qui carry ? » dans Stats](images/stats-friends.webp)

## Cinq autres outils dans la même fenêtre

Tu actives ceux que tu veux et tu caches les autres. L'appli est en français et en anglais.

![La fenêtre de CStwools avec ses six outils](images/app.webp)

### CSBoard

- Joue tes sons dans ton micro de CS2
- Liste des sons par-dessus le jeu, utilisable au pavé numérique sans t'arrêter de bouger
- Raccourci, volume et catégories pour chaque son
- Changeur de voix avec 14 voix : radio, robot, hélium, démon...

![La liste des sons de CSBoard par-dessus CS2](images/csboard.webp)

### Grenades

- Une touche ouvre les lineups par-dessus le jeu
- Suit ta carte, ton camp et la grenade que tu as en main
- Lineups de csnades.gg, des démos pros que tu déposes, et les tiens
- Enregistre un lineup en jeu et partage-le avec tes amis
- En entraînement, « Me placer » te place pile au bon endroit, visée comprise

![Un lineup de smoke sur Mirage dans Grenades](images/grenades.webp)

### Inventory

- Ce que vaut ton inventaire sur Steam et CSFloat, et son évolution
- Float, stickers, charms, phase Doppler et % de fade de chaque skin
- Journal de ce qui entre et de ce qui sort
- Liste de souhaits et alertes de prix

![Un inventaire avec sa valeur Steam et CSFloat](images/inventory.webp)

### Esport

- Matchs pros en direct, programme, résultats, tournois et classement mondial
- Notifications pour tes équipes, joueurs et tournois favoris
- « Moi vs les pros » : tes stats à côté de celles du pro de ton choix

![Moi vs les pros dans Esport](images/esport.webp)

### RGB (bêta)

- Ton éclairage suit la partie : équipe, vie, munitions, compte à rebours de la bombe
- Effets pour les kills, les headshots, les flashs, quand tu es en feu...
- Aperçu en direct et simulateur, pour essayer sans lancer CS2

Testé seulement avec Corsair (iCUE) et OpenRGB. Les autres marques peuvent ne pas marcher.

![L'aperçu en direct du clavier dans RGB](images/rgb.webp)

## Installer

1. Télécharge [`CStwools.zip`](https://github.com/CStwools/CStwools/releases/latest/download/CStwools.zip) (186 Mo) et décompresse-le où tu veux. Il n'y a pas d'installateur.
2. Lance `CStwools.exe`. La première fois, Windows affiche « Windows a protégé votre ordinateur » parce que l'appli n'est pas signée : clique sur **Informations complémentaires**, puis **Exécuter quand même**.
3. Choisis ta langue, tes outils et leurs fonctions. Connecter ton compte Steam est facultatif.

Quand une nouvelle version sort, CStwools te propose de l'installer.

> [!NOTE]
> Les fichiers « Source code » de la page des versions ne contiennent que cette page et ses images. GitHub les ajoute tout seul. L'appli est dans `CStwools.zip`.

## Ce qu'il te faut

| | |
|---|---|
| **Système** | Windows 64 bits. Pas de version Mac ni Linux. |
| **Affichage de CS2** | Plein écran fenêtré, pour voir les sons et les lineups par-dessus le jeu. |
| **OBS et FFmpeg** | Seulement pour les clips et les vidéos de lineups. CStwools les télécharge sur leurs sites officiels. |
| **VB-Cable** | Seulement pour CSBoard. CStwools le télécharge aussi, et Windows te demande ton autorisation. |
| **Espace disque** | Environ 5 Go par match enregistré si tu actives les clips, 40 Go au maximum. |

## Sans compte Steam

| Outil | Ce qui marche |
|---|---|
| CSBoard, Grenades, RGB | Tout |
| Esport | Tout sauf « Moi vs les pros » |
| Inventory | Colle le lien de ton profil Steam. Ton inventaire doit être public. |
| Stats | Seulement l'analyseur de démos |

## Questions

**Est-ce que je risque un ban ?**
CStwools ne lit pas la mémoire du jeu et n'y injecte rien. L'état de la partie vient de la Game State Integration, une fonction officielle de Valve. Le reste vient de tes démos et de ton historique Steam. L'appli ne te montre rien sur tes adversaires pendant un match.

Faceit interdit les logiciels qui donnent un avantage déloyal, sans préciser si les lineups affichés en match en font partie. Leur support n'a pas su me répondre : à toi de voir pour tes matchs Faceit.

**Où vont mes données ?**
Elles restent dans le dossier `data` de l'appli, sur ton PC. Il n'y a pas de compte CStwools. Rien n'est envoyé au créateur : pas de statistiques d'usage, pas de publicité. L'appli va sur Internet pour récupérer tes matchs, les prix, les lineups et les matchs pros. Elle ne poste sur Discord que si tu l'as réglé.

**Comment effacer mes données ?**
Pour une appli : quitte CStwools, puis supprime son dossier dans `data` (par exemple `data\stats`). Pour tout effacer : déconnecte ton compte Steam dans les Réglages, éteins « Lancer au démarrage de Windows », quitte CStwools et supprime son dossier. Il reste deux petits fichiers à supprimer dans `game\csgo\cfg` de CS2 : `gamestate_integration_cstwools.cfg` et `cstwools_lineup.cfg`. Le détail est dans le `README.md` du zip, partie *Your data*.

**Que garde-t-elle de mon compte Steam ?**
Un jeton de connexion sur ton PC, que tu peux retirer dans les Réglages. Tu te connectes en scannant un QR code avec l'appli Steam : ton mot de passe n'est jamais demandé.

**Est-ce autorisé par Steam ?**
CStwools n'est pas validée par Valve. Les règles de Steam limitent les outils automatiques, sans dire clairement si lire son propre historique en fait partie. CStwools le fait lentement, et ne touche ni à tes échanges ni à tes achats. Si tu préfères éviter, une partie de l'appli marche sans compte.

**Est-ce open source ?**
Non. L'appli est gratuite, sous une [licence non commerciale](LICENSE.txt). Le code des 6 outils est dans le zip en fichiers Python et JavaScript lisibles, dans le dossier `programs` : tu peux regarder ce qu'ils font.

**C'est vraiment gratuit ?**
Oui, tout. Les dons ne débloquent rien.

## Bugs, idées et soutien

- Questions, bugs et idées : [Discord](https://discord.gg/ua7U6u9ZU4)
- Dons : [Ko-fi](https://ko-fi.com/cstwools), ou [des skins par échange Steam](https://steamcommunity.com/tradeoffer/new/?partner=25831991&token=NAcBrmW0)

## Licence

CStwools © 2026 [Donald Trunks](https://steamcommunity.com/profiles/76561197986097719). Gratuit, revente interdite : voir [LICENSE.txt](LICENSE.txt).

Cette page et [cstwools.com](https://cstwools.com/fr/) sont les seuls endroits officiels pour télécharger CStwools. Partage le lien, pas les fichiers : une copie trouvée ailleurs a pu être modifiée. Tu peux montrer l'appli en vidéo, en stream et dans des articles, même sur une chaîne qui rapporte de l'argent.

CStwools n'est ni fait ni approuvé par Valve. Counter-Strike et Steam sont des marques de Valve Corporation.
