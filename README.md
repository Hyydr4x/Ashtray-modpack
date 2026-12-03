# Jouer sur Ashtray's MC Server

Avec ce modpack, **tes mods se mettent à jour tout seuls** à chaque lancement du jeu. Tes réglages, tes touches, tes mondes solo, tes packs de ressources, tes shaders et les mods que tu ajoutes toi-même ne sont jamais touchés.

## 1. Installer Prism Launcher (une fois)
1. Télécharge **Prism Launcher** sur <https://prismlauncher.org> (Windows : « Setup ») et installe-le.
2. Ouvre-le, puis connecte ton **compte Microsoft** (en haut à droite : *Comptes* → *Gérer les comptes* → *Ajouter Microsoft*).
3. Si Prism propose de télécharger Java, accepte.

## 2. Ajouter le modpack (une fois)
1. *Ajouter une instance* → *Importer*.
2. Colle ce lien : `https://raw.githubusercontent.com/TON-PSEUDO/ashtray-modpack/main/Ashtray-Prism.zip` (ou choisis le fichier `Ashtray-Prism.zip` si on te l'a envoyé), puis *OK*.
3. Double-clique sur l'instance **Ashtray's MC Server**. Au premier lancement, une fenêtre télécharge les mods, ce qui prend quelques minutes.

### Le mod à télécharger à la main : Custom Nether Portals
Son auteur interdit le téléchargement automatique. Au premier lancement, l'installeur le signale et donne le lien CurseForge :
1. Ouvre le lien et télécharge `Custom Nether Portals - Fabric - MC 26.1.2- 3.0.0.jar`.
2. Laisse le fichier dans *Téléchargements* : l'installeur le récupère tout seul.
3. S'il ne le trouve pas, mets le fichier dans le dossier `mods` de l'instance (clic droit sur l'instance → *Dossier* → `.minecraft` → `mods`) et relance.

Tu n'as à le faire qu'une fois.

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
Mets-les dans le dossier `mods` de l'instance, comme d'habitude. Par exemple Sodium, Iris, une minimap, etc. Les mises à jour automatiques les laissent tranquilles.
N'y mets pas une autre version d'un mod qui est déjà dans le modpack.

## Les mises à jour
Il n'y a rien à faire : à chaque lancement, une petite fenêtre vérifie le modpack et télécharge ce qui a changé.
