<p align="center">
  <img src="docs/banniere.png" alt="Aurore — Debian 13 + Hyprland" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Tinaxx223/Aurore/releases/latest"><img src="https://img.shields.io/github/v/release/Tinaxx223/Aurore?label=version&color=7aa2f7&style=flat-square" alt="Version"></a>
  <img src="https://img.shields.io/badge/Debian-13%20Trixie-A81D33?logo=debian&logoColor=white&style=flat-square" alt="Debian 13">
  <img src="https://img.shields.io/badge/Hyprland-Wayland-58E1FF?logo=hyprland&logoColor=white&style=flat-square" alt="Hyprland">
  <img src="https://img.shields.io/badge/interface-fran%C3%A7ais-bb9af7?style=flat-square" alt="En français">
</p>

<p align="center">
  <b>Un bureau Linux moderne, beau et qui se règle à la souris.</b><br>
  Démarre depuis une clé USB, s'installe à côté de Windows, se met à jour tout seul.
</p>

<p align="center">
  <a href="#-aperçu">Aperçu</a> ·
  <a href="#-ce-quil-y-a-dedans">Fonctionnalités</a> ·
  <a href="#-essayer-et-installer">Installer</a> ·
  <a href="#-construire-liso">Construire l'ISO</a> ·
  <a href="#-mises-à-jour">Mises à jour</a>
</p>

---

## ✨ Aperçu

Aurore part d'une base solide, **Debian 13**, et y ajoute **Hyprland**, un bureau Wayland fluide et animé.
Là où Hyprland se configure d'habitude dans des fichiers texte, Aurore propose de vraies applications :
on change de thème, de barre, d'écran ou de clavier en quelques clics, et tout s'applique en direct.

<p align="center">
  <img src="docs/reglages-apparence.png" alt="Réglages › Apparence" width="90%">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/reglages-barre.png" alt="Réglages › Barre"></td>
    <td width="50%"><img src="docs/avant-installation.png" alt="Avant l'installation : chiffrement et pilotes"></td>
  </tr>
  <tr>
    <td align="center"><sub>La barre : pleine, en îlots, transparente ou floue</sub></td>
    <td align="center"><sub>Avant l'installation : chiffrement et pilotes du PC</sub></td>
  </tr>
</table>

### Heure bleue, et 16 autres thèmes

<p align="center">
  <img src="docs/themes.png" alt="Thèmes d'Aurore" width="100%">
</p>

Le thème d'Aurore, **Heure bleue**, reprend le ciel juste avant le lever du jour : une seule couleur vive,
le reste en nuances calmes. Chaque thème change tout le bureau d'un coup : barre, fenêtres, terminal,
notifications, lanceur, applications GTK et écran de verrouillage, avec des montagnes à ses couleurs en fond d'écran.
Tu peux aussi **créer ton thème** (Réglages › Apparence) ou **tirer le thème de ton fond d'écran**.

---

## 🧭 Ce qu'il y a dedans

| | |
|---|---|
| 🖥️ **Bureau** | Hyprland, barre Waybar (en haut, en bas ou sur le côté, 4 styles, couleur de chaque élément, météo, mises à jour, température), vue d'ensemble des bureaux, panneau rapide (Wi-Fi, son, Bluetooth, notifications), lanceur, captures d'écran, presse-papiers |
| ⚙️ **Réglages** | Apparence, barre, fenêtres, écran de connexion, écrans, son, réseau, Bluetooth, clavier et souris, énergie, pilotes, applications par défaut, sauvegardes, date et heure |
| 🛍️ **Logithèque** | Tout le catalogue Flathub avec fiches et captures, les logiciels Debian, installations en file d'attente, mises à jour |
| 💿 **Installateur** | À côté de Windows, sur une partition ou sur tout le disque · UEFI et BIOS · Secure Boot |
| 🔒 **Chiffrement** | Disque chiffré avec le mot de passe du compte (pas de phrase secrète à retenir en plus) |
| 🎮 **Pilotes** | Détection automatique avant l'installation : NVIDIA, Wi-Fi Broadcom, processeur… |
| ⏪ **Sauvegardes** | Points de restauration automatiques (btrfs + Timeshift), avant chaque mise à jour |
| 🔄 **Mises à jour** | Debian, Flathub et Aurore elle-même, sans réinstaller |
| 🌅 **Démarrage** | Écran de démarrage animé, écran de connexion personnalisable |

---

## ⌨️ Raccourcis

| Raccourci | Action |
|---|---|
| <kbd>Super</kbd> + <kbd>Entrée</kbd> | Terminal |
| <kbd>Super</kbd> + <kbd>Espace</kbd> | Applications |
| <kbd>Super</kbd> + <kbd>Alt</kbd> + <kbd>Espace</kbd> | Menu |
| <kbd>Super</kbd> + <kbd>I</kbd> | Réglages |
| <kbd>Super</kbd> + <kbd>S</kbd> | Logithèque |
| <kbd>Super</kbd> + <kbd>N</kbd> | Panneau rapide |
| <kbd>Super</kbd> + <kbd>Tab</kbd> | Vue d'ensemble des bureaux |
| <kbd>Super</kbd> + <kbd>L</kbd> | Verrouiller |
| <kbd>Super</kbd> + <kbd>F1</kbd> | Tous les raccourcis |

---

## 🚀 Essayer et installer

L'ISO se construit avec le script de ce dépôt (voir plus bas), puis :

1. **Mets l'ISO sur une clé USB** avec [Rufus](https://rufus.ie) (option « Persistance » pour garder
   tes fichiers), [Ventoy](https://www.ventoy.net) ou [balenaEtcher](https://etcher.balena.io).
2. **Démarre le PC sur la clé** : le bureau se lance tout seul.
   Utilisateur `user`, mot de passe `live`.
3. **Pour l'installer pour de bon** : Menu › *Installer sur le disque*.
   Tu choisis d'abord de chiffrer le disque et les pilotes, puis où installer.

> [!TIP]
> Sur un PC avec Windows, choisis *Installer à côté* : un menu au démarrage te laisse ensuite choisir entre les deux.

---

## 🔧 Construire l'ISO

Il faut **Windows avec WSL2 et Debian 13** (ou une Debian 13), et environ **20 Go** libres.

```bash
bash construire-iso.sh
```

Compte 30 à 90 minutes. L'ISO est copiée à côté du script.

<details>
<summary><b>Personnaliser</b> (clavier, langue, nom…)</summary>

<br>

Les réglages sont tout en haut de `construire-iso.sh` :

| Variable | Rôle |
|---|---|
| `KB_LAYOUT`, `KB_VARIANT` | Clavier (`ch` / `fr` = suisse romand, `fr` / vide = français) |
| `LOCALE`, `TIMEZONE` | Langue et fuseau horaire |
| `DISTRO_NAME` | Nom de la distribution |
| `DISTRO_VERSION` | Version (à augmenter à chaque mise à jour publiée) |
| `DEPOT_MAJ` | Dépôt GitHub d'où viennent les mises à jour |

</details>

---

## 🔄 Mises à jour

**Sur Aurore installée**, rien à faire : une notification prévient quand une nouvelle version sort.
Ensuite, au choix : *Menu › Mettre à jour*, *Logithèque › Mises à jour* ou *Réglages › À propos*.
Debian, les applis Flathub et Aurore sont mises à jour en une fois, après un point de restauration.

<details>
<summary><b>Publier une nouvelle version</b> (mainteneur)</summary>

<br>

1. Augmente `DISTRO_VERSION` dans `construire-iso.sh` (par exemple `1.2`).
2. Prépare la mise à jour (quelques minutes, sans refaire l'ISO) :
   ```bash
   bash construire-iso.sh --maj
   ```
   Deux fichiers apparaissent à côté du script : `aurore-maj.tar.gz` et `aurore-maj.tar.gz.sha256`.
3. Crée une [release](https://github.com/Tinaxx223/Aurore/releases/new) :
   tag `v1.2`, titre `Aurore 1.2`, les deux fichiers en pièces jointes,
   et les nouveautés en texte (elles s'affichent dans la Logithèque).

L'archive est vérifiée (sha256) avant d'être installée. Le dépôt doit rester **public**.

</details>

<details>
<summary><b>Mise à jour à la main</b> (installation en version 1.0)</summary>

<br>

Télécharge `aurore-maj.tar.gz` depuis la [dernière release](https://github.com/Tinaxx223/Aurore/releases/latest), puis :

```bash
cd ~/Téléchargements && tar -xzf aurore-maj.tar.gz && sudo python3 aurore-maj/installer
```

</details>

<details>
<summary><b>Commandes utiles</b></summary>

<br>

| Commande | Rôle |
|---|---|
| `hypr-live-update` | Met à jour Debian, Flathub et Aurore |
| `hypr-live-maj verifier` | Une nouvelle version d'Aurore est-elle sortie ? |
| `hypr-live-vue` | Vue d'ensemble des bureaux |
| `hypr-live-reglages` | Ouvre les Réglages |
| `hypr-live-logitheque` | Ouvre la Logithèque |
| `hypr-live-theme --help` | Moteur de thèmes en ligne de commande |
| `aurore-install` | Lance l'installation (depuis la clé USB) |
| `anim` | Animations dans le terminal |
| `fastfetch` | Infos du PC |

</details>

---

## 🙏 Merci

Aurore ne serait rien sans [Debian](https://www.debian.org), [Hyprland](https://hyprland.org),
[Waybar](https://github.com/Alexays/Waybar), [Calamares](https://calamares.io), [Flathub](https://flathub.org),
GTK et libadwaita, ni sans les palettes de couleurs de Tokyo Night, Catppuccin, Gruvbox, Rosé Pine, Nord,
Everforest, Kanagawa et Dracula.

<sub>Aurore est un projet personnel, sans lien officiel avec Debian ni avec Hyprland.</sub>

---

<details>
<summary>🇬🇧 <b>English</b></summary>

<br>

**Aurore** is a Linux distribution based on **Debian 13 (Trixie)** with the **Hyprland** Wayland desktop.
It runs live from a USB stick, installs alongside Windows (UEFI/BIOS, Secure Boot, optional disk encryption
with your account password), detects the right drivers, and comes with its own graphical *Settings* and
*Software* apps, 13 themes, automatic restore points and in-place updates published through this repository's
releases. The interface is in French.

Build the ISO from WSL2 or Debian 13 with `bash construire-iso.sh`; build an update with `--maj`.

</details>
