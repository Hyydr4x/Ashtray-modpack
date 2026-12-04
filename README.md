# Jouer sur Ashtray's MC Server

Avec ce modpack, **tes mods se mettent à jour tout seuls** à chaque lancement du jeu. Tes réglages, tes touches, tes mondes solo, tes packs de ressources, tes shaders et les mods que tu ajoutes toi-même ne sont jamais touchés.

## 1. Installer Prism Launcher (une fois)
1. Télécharge **Prism Launcher** sur <https://prismlauncher.org> (Windows : « Setup ») et installe-le.
2. Ouvre-le, puis connecte ton **compte Microsoft** (obligatoire : le serveur vérifie les comptes officiels) (en haut à droite : *Comptes* → *Gérer les comptes* → *Ajouter Microsoft*).
3. Si Prism propose de télécharger Java, accepte.

## 2. Ajouter le modpack (une fois)
1. *Ajouter une instance* → *Importer*.
2. Colle ce lien : `https://raw.githubusercontent.com/Hyydr4x/ashtray-modpack/main/Ashtray-Prism.zip` (ou choisis le fichier `Ashtray-Prism.zip` si on te l'a envoyé), puis *OK*.
3. Double-clique sur l'instance **Ashtray's MC Server**. Au premier lancement, une fenêtre télécharge les mods, ce qui prend quelques minutes.

## 3. Garder tes réglages actuels (facultatif)
Si tu jouais déjà avec un autre launcher, copie tes fichiers dans la nouvelle instance :
1. Ferme le jeu.
2. Ouvre ton ancien dossier. Avec le launcher officiel, c'est `%appdata%\.minecraft` : colle ça dans la barre d'adresse de l'explorateur.
3. Dans Prism : clic droit sur l'instance → *Dossier* → ouvre `.minecraft`.
4. Copie dedans ce que tu veux garder :
   - `options.txt` : réglages et touches ;
   - `servers.dat` : ta liste de serveurs ;
   - `saves` : mondes solo ;
   - `screenshots` ;
   - `resourcepacks` et `shaderpacks` ;
   - `config` : réglages des mods.

## Ajouter tes propres mods
Mets-les dans le dossier `mods` de l'instance, comme d'habitude. Les mises à jour automatiques les laissent tranquilles.
Sodium, Iris (shaders), JourneyMap (minimap), JEI et Emotecraft sont déjà dans le modpack : inutile de les ajouter.
N'y mets pas une autre version d'un mod qui est déjà dans le modpack.

## Les voitures (Terracart+)
- **H** au volant : phares (ils éclairent vraiment la route). **K** : klaxon. Touches modifiables dans Options → Commandes.
- **Télécommande** (torche de redstone, redstone et pépites de fer) : clic droit sur ta voiture pour l'associer, puis clic droit dans le vide pour qu'elle vienne à toi, même de loin. Accroupi + clic droit : phares. En main, elle indique où est ta voiture.
- Toutes les voitures, avec leur nom, sont sur la carte et la minicarte **JourneyMap**.
- **Coffre** : accroupi + clic droit main vide sur la voiture (27 places). Il suit la voiture partout ; si elle est détruite, son contenu tombe par terre.
- **Tableau de bord** au volant, à droite de la barre d'objets : vitesse en km/h, compteur kilométrique, essence (avec le temps de conduite restant) et état de la voiture.
- `/voitures` : le classement des voitures qui ont le plus roulé. La télécommande en main affiche aussi les kilomètres de ta voiture.
- **Radar de vitesse** (5 fers, 1 vitre, 1 redstone) : à poser au bord de la route. Chaque voiture qui passe voit sa vitesse ; au-dessus de la limite, c'est le flash (et une impulsion de redstone, pour une barrière ou une lampe). Clic droit dessus : change la limite (30 à 130 km/h) et montre le record. Pas d'amende, c'est pour rire.
- **Pompe à essence** (6 fers, 1 redstone, 1 seau) : on la remplit en cliquant dessus avec du charbon, du charbon de bois, des blocs de charbon ou un seau de lave (toute la pile part d'un coup). Clic droit main vide, assis dans ta voiture ou garé à côté : le plein est fait. Elle est partagée, et sa réserve (10 pleins max) est rendue en charbon si on la casse.
- **Jerrican** (7 fers) : un demi-plein de secours à garder dans le coffre. Il se remplit à la pompe ou à l'établi avec 2 charbons ; clic droit sur la voiture pour le vider. La barre sous l'objet montre ce qu'il reste.

## Discord
- Le salon **#minecraft** et le chat du jeu sont reliés : ce qui s'écrit d'un côté apparaît de l'autre.
- Sur Discord : `!joueurs` (qui est en ligne), `!pos` ou `!pos pseudo` (où sont les joueurs, sans coordonnées), `!meteo` (heure et météo du jeu), `!uptime` (état du serveur), `!msg pseudo texte` (un message que seul ce joueur voit dans le jeu), `!aide`.
- Le salon de la carte montre une **carte en direct** avec la tête des joueurs connectés, mise à jour chaque minute.

## Courses (Raceway)
- `/race list` : les circuits ; `/race solo <circuit>` : contre la montre ; `/race top <circuit>` : les records.
- Près des circuits, un **tableau des records** flottant affiche le top 10 et le meilleur tour, mis à jour tout seul.

## Courrier
- `/courrier annuaire` : la liste des joueurs qui ont une boîte aux lettres (ceux en ligne sont indiqués), sans leur adresse.
- En te connectant, un message te rappelle ce qui t'attend : lettres dans ta boîte, colis à côté, envois en route.

## Les mises à jour
Il n'y a rien à faire : à chaque lancement, une petite fenêtre vérifie le modpack et télécharge ce qui a changé.

## Trouver un objet (JEI) et le menu créatif

- Dans la barre de recherche de JEI (en bas à droite de l'inventaire), tu peux taper un **nom d'objet ou un nom de mod** : `terracart` montre les voitures et tous les accessoires de Terracart+ (plaque, aileron, télécommande...).
- En créatif, chaque mod qui n'avait pas d'onglet en a maintenant un à son nom (Terracart+, Courrier, Raceway, FVTM...). Les flèches en haut à droite du menu créatif changent de page.
