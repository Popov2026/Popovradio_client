# Popov Radio — l'application de bureau (Windows, Mac, Linux)

**Français** | [English](README.en.md)

**[Popov Radio](https://popovradio.fr)** est une webradio 24 h/24 consacrée à la musique
électronique, à la scène démo et aux musiques de puces : modules Amiga (`.mod`, `.xm`,
`.s3m`), SID du Commodore 64, YM de l'Atari ST, remix de musiques de jeux vidéo… présentée
par des animateurs à voix de synthèse qui annoncent les morceaux en direct.

Cette page présente **l'application de bureau** : le lecteur de
[popovradio.fr](https://popovradio.fr) dans une vraie fenêtre, avec une icône, un mode
compact et quelques fonctions en plus.

| Système | Fichier | Remarque |
|---|---|---|
| Windows 10 / 11 (64 bits) | [`PopovRadio.exe`](https://github.com/Popov2026/Popovradio_client/raw/main/release/PopovRadio.exe) | aucun installateur : un seul fichier |
| Windows 11 ARM | [`PopovRadio-arm64.exe`](https://github.com/Popov2026/Popovradio_client/raw/main/release/PopovRadio-arm64.exe) | Surface Pro X, Snapdragon… |
| macOS 11 et suivants | [`PopovRadio-mac.zip`](https://github.com/Popov2026/Popovradio_client/raw/main/release/PopovRadio-mac.zip) | Intel et Apple Silicon |
| Linux x86_64 | [`popovradio-linux-x86_64.tar.gz`](https://github.com/Popov2026/Popovradio_client/raw/main/release/popovradio-linux-x86_64.tar.gz) | WebKitGTK 4.1, installation sans droits administrateur |

**Version actuelle : 1.4.0**

> ℹ️ **Ce dépôt ne contient pas de code source.** Popov Radio et ses applications sont des
> logiciels gratuits mais non libres : seuls les programmes prêts à l'emploi sont
> distribués. Voir [Licence](#licence).

### Téléchargement

- Cliquez sur le nom du fichier dans le tableau ci-dessus : le téléchargement démarre.
- Ou le bouton **⬇ APP** du lecteur sur [popovradio.fr](https://popovradio.fr) : il
  propose le bon fichier selon votre système, pris ici sur GitHub.
- Depuis le dossier **[`release/`](release/)** de ce dépôt (cliquez sur un fichier puis sur l'icône de téléchargement).

![Le lecteur Popov Radio](captures/lecteur.png)

---

## Sommaire

1. [Fonctions](#fonctions)
2. [Installation](#installation)
3. [Utilisation](#utilisation) et [skins](#skins)
4. [Mises à jour](#mises-à-jour)
5. [Confidentialité](#confidentialité)
6. [Questions fréquentes](#questions-fréquentes)
7. [Remerciements](#remerciements)
8. [Licence](#licence)

---

## Fonctions

- **Tout le lecteur de popovradio.fr** : flux en direct (MP3), titre en cours et
  « À SUIVRE », historique, votes, oscilloscope et vumètres, minuterie de sommeil.
- **Trois tailles de fenêtre**
  - **FULL** : le lecteur complet ;
  - **LITE** : un bandeau compact sans bordure (titre, lecture, volume) ;
  - **ULTRA** : les symboles seuls (▶/⏸ 📌 ⤢ ✕), à poser dans un coin de l'écran.
  En LITE et ULTRA, la fenêtre se déplace avec la poignée **⠿**.
- **📌 Premier plan** : la fenêtre reste au-dessus des autres.
- **🎨 Skins** : quatre habillages du lecteur, dont trois clins d'œil aux lecteurs des
  années 90 (voir [Skins](#skins)).
- **Icône dans la zone de notification** (Windows et Linux) : morceau en cours,
  lecture / pause, premier plan, lancement au démarrage, lecture automatique, quitter.
  Fermer la fenêtre garde la radio en fond (réglable).
- **Touches multimédia du clavier** (Windows) : lecture / pause et stop.
- **Une seule instance** : relancer l'application ramène la fenêtre existante.
- **Secours hors ligne** : si le site est injoignable, l'application ouvre sa copie
  intégrée du lecteur.
- **Annonce des nouvelles versions** (voir [Mises à jour](#mises-à-jour)).
- **Menu d'application sous Mac** : ⌘Q, ⌘H, ⌘M, copier / coller.

## Installation

### Windows

1. Téléchargez `PopovRadio.exe` (ou `PopovRadio-arm64.exe` sur un PC ARM).
2. Double-cliquez. Au premier lancement, Windows SmartScreen peut afficher « Windows a
   protégé votre ordinateur » : cliquez sur **Informations complémentaires** puis
   **Exécuter quand même**. Le programme n'est pas signé par un certificat payant.
3. L'application utilise **Microsoft Edge WebView2**, déjà présent sur Windows 10 et 11
   à jour.

Les réglages sont rangés dans `%APPDATA%\PopovRadio`. Pour désinstaller : décochez
« Lancer au démarrage », quittez, supprimez le `.exe` et ce dossier.

### Mac

1. Téléchargez `PopovRadio-mac.zip` et décompressez-le.
2. Glissez **Popov Radio** dans **Applications**.
3. Premier lancement : **clic droit → Ouvrir**, puis **Ouvrir** (l'application n'est pas
   notariée par Apple). Sur macOS 15, si ce choix n'apparaît pas : **Réglages Système →
   Confidentialité et sécurité → Ouvrir quand même**.

### Linux

```sh
tar xzf popovradio-linux-x86_64.tar.gz
cd popovradio-linux-x86_64 && ./installer.sh
```

Cherchez ensuite « Popov Radio » dans le menu des applications. Pas besoin de droits
administrateur. Désinstallation : `./desinstaller.sh`.

Prérequis : **WebKitGTK 4.1**, déjà présent sur la plupart des bureaux récents (Ubuntu
22.04+, Debian 12+, Fedora, Mint 21+…). Sinon :

| Distribution | Commande |
|---|---|
| Debian / Ubuntu | `sudo apt install libwebkit2gtk-4.1-0` |
| Fedora | `sudo dnf install webkit2gtk4.1` |
| Arch | `sudo pacman -S webkit2gtk-4.1` |

L'icône de notification fonctionne sous KDE, XFCE, Cinnamon, MATE… ; sous GNOME, avec
l'extension « AppIndicator ».

## Utilisation

| Bouton | Action |
|---|---|
| **▶ PLAY / ■ STOP** | lancer ou arrêter le flux |
| **⊟ LITE** | passer en bandeau compact sans bordure |
| **▪ ULTRA** | (en LITE) ne garder que les symboles |
| **📌** | garder la fenêtre au premier plan |
| **⠿** | déplacer la fenêtre compacte |
| **⤢** | (en ULTRA) revenir au lecteur complet |
| **✕** | fermer (ou réduire dans la zone de notification) |

## Skins

Bouton **🎨 SKIN** du lecteur, ou menu de l'icône de notification → **Skin du lecteur**.
Le choix est retenu, et fonctionne aussi en LITE et ULTRA.

| Skin | Style |
|---|---|
| **Origine (néon)** | le lecteur de popovradio.fr |
| **DOS Tracker** | écran texte bleu 80 colonnes, police VGA, vumètres tramés ░▒▓ |
| **Win 3.1** | fenêtres grises en relief, bureau sarcelle, afficheurs LCD |
| **Classique 97** | lecteur métal sombre, afficheur vert, spectre en couleurs |

![Skins DOS Tracker, Win 3.1 et Classique 97](captures/skins.png)

![Les skins en modes LITE et ULTRA](captures/skins_compacts.png)

Les skins sont des créations originales inspirées des lecteurs de modules et de MP3 des
années 90 : ils ne reprennent ni image, ni logo, ni nom de ces logiciels.

### Vos skins Winamp classiques (.wsz)

**🎨 SKIN → 📂 Charger un skin .wsz…** puis choisissez un fichier `.wsz` (par exemple sur
[skins.webamp.org](https://skins.webamp.org), qui en recense des dizaines de milliers).

- La fenêtre devient le lecteur du skin, à sa taille exacte ; déplacez-la par sa barre de
  titre. Le titre en cours défile dans l'afficheur.
- ▶ / ■ du skin, l'icône de notification et les touches multimédia pilotent la radio.
- Le bouton ✕ du skin revient au skin précédent ; ─ range la fenêtre près de l'horloge.
- Vos skins sont gardés (8 Mo au plus chacun) et listés dans le menu 🎨 et dans le menu
  de l'icône ; **🗑 Retirer** efface celui qui est affiché.
- Une connexion Internet est nécessaire : le lecteur qui affiche ces skins,
  [Webamp](https://github.com/captbaritone/webamp) (licence MIT), est téléchargé depuis
  cdn.jsdelivr.net au premier skin choisi, avec contrôle d'intégrité.

Popov Radio ne fournit aucun skin `.wsz` : ce sont vos fichiers. Winamp est une marque de
ses propriétaires ; Popov Radio n'y est pas affilié.

## Mises à jour

Au démarrage puis toutes les 6 heures, l'application consulte le fichier
[`release/version.json`](release/version.json) de cette page. Si une version plus récente existe, un bandeau
le signale avec un bouton de téléchargement ; un bouton **⬆** reste visible tant que la
mise à jour n'est pas faite. Le téléchargement se fait uniquement depuis cette page
GitHub, et rien n'est installé sans votre accord.

## Confidentialité

- Aucun compte, aucune publicité, aucun traceur.
- L'application se présente au serveur comme `PopovRadioWindows/1.4.0`
  (ou `PopovRadioMac`, `PopovRadioLinux`) : cela sert uniquement à compter les auditeurs
  par type de lecteur dans les statistiques de la radio.
- Les réglages (taille, premier plan, lancement au démarrage) restent sur votre
  ordinateur.

## Questions fréquentes

**Le son ne démarre pas tout seul.** Activez « Lecture automatique » dans le menu de
l'icône de notification, ou appuyez sur ▶ PLAY.

**L'antivirus bloque le fichier.** C'est fréquent pour les programmes récents et non
signés. Le fichier officiel ne vient que du dossier `release/` de ce dépôt ; vérifiez-le avec
[`SHA256SUMS.txt`](release/SHA256SUMS.txt).

**Sous Wayland, la fenêtre compacte ne retient pas sa position.** C'est une limite de
Wayland : la position est choisie par le bureau.

**Où signaler un problème ?** Dans les [Issues](../../issues) de ce dépôt, ou sur le
Discord de la radio (bouton DISCORD du lecteur).

## Remerciements

Popov Radio ne serait rien sans la musique. Un immense merci aux sites et aux artistes
qui ont donné leur **accord de diffusion** :

- **[RKO — Remix.Kwed.Org](https://remix.kwed.org)** : la référence des remix de musiques
  du Commodore 64 ;
- **[AmigaRemix](https://amigaremix.com)** : les remix des musiques de l'Amiga ;
- **[Remix64 — C64 Remix](https://remix64.com)** : remix des musiques du Commodore 64 ;
- **[OverClocked ReMix](https://ocremix.org)** : la communauté historique des remix de
  musiques de jeux vidéo ;
- **[Gibs](https://www.youtube.com/@gibs2b)**.

Les morceaux restent la propriété de leurs auteurs ; leur diffusion sur Popov Radio se
fait avec l'accord de ces sites et artistes. Merci aussi à tous les musiciens de la scène
démo dont les modules tournent à l'antenne.

- **[Webamp](https://github.com/captbaritone/webamp)** (Jordan Eldredge et contributeurs,
  licence MIT), pour l'affichage des skins `.wsz`.
- **Anthropic Claude**, pour son aide sur le code.
- **Popov Radio** : Popov2026.

## Licence

**Logiciel gratuit, propriétaire.** © 2026 Popov2026. Tous droits réservés.

- Vous pouvez télécharger, installer et utiliser l'application gratuitement, et partager
  le lien de cette page ou de popovradio.fr.
- Le code source de Popov Radio et de ses applications **n'est pas publié** et n'est pas
  distribué par ce dépôt.
- La décompilation, la modification et la revente des programmes ne sont pas autorisées.
- Le logiciel est fourni « tel quel », sans garantie.

Texte complet : [`LICENCE.txt`](LICENCE.txt).

*Les noms et marques cités appartiennent à leurs propriétaires respectifs.*
