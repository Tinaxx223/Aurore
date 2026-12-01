# Aurore

**Aurore** est une distribution Linux basée sur **Debian 13 (Trixie)** avec le bureau **Hyprland**.
Elle démarre depuis une clé USB (session live), s'installe sur le disque comme un vrai système,
à côté de Windows si tu veux, et se règle entièrement à la souris.

Tout le système est produit par un seul script : `construire-iso.sh`.

---

## Ce qu'il y a dedans

**Bureau**
- Hyprland (depuis trixie-backports), barre Waybar, notifications Mako, lanceur Wofi
- Barre au choix : pleine, en îlots, transparente ou floue
- Thèmes complets (couleurs, fonds d'écran générés, coins, polices) appliqués partout en direct
- Panneau rapide (Wi-Fi, son, Bluetooth, notifications)
- Écran de démarrage animé (Plymouth) et écran de connexion personnalisable
- En-tête Aurore dans chaque terminal, et des animations (`anim`)

**Applications maison**
- **Réglages** : apparence, barre, fenêtres, écrans, son, réseau, Bluetooth, clavier et souris,
  énergie, pilotes, applications par défaut, sauvegardes, date et heure, à propos
- **Logithèque** : tout le catalogue Flathub (fiches, captures d'écran) et les paquets Debian,
  installations en file d'attente, page des mises à jour

**Installation**
- Installateur Calamares : à côté de Windows, sur une partition, sur tout le disque ou à la main
- UEFI et BIOS, Secure Boot
- Chiffrement du disque avec le mot de passe du compte (pas de phrase secrète à part)
- Pilotes conseillés pour le PC détectés avant l'installation (NVIDIA, Wi-Fi Broadcom, processeur…)
- Points de restauration automatiques (Timeshift sur btrfs), avant chaque mise à jour

**Mises à jour**
- Debian et Flathub comme d'habitude
- Aurore elle-même (ses outils, thèmes, réglages) depuis les releases de ce dépôt,
  sans réinstaller : une notification prévient quand une nouvelle version sort

---

## Raccourcis principaux

| Raccourci | Action |
|---|---|
| `SUPER + Entrée` | Terminal |
| `SUPER + Espace` | Applications |
| `SUPER + Alt + Espace` | Menu |
| `SUPER + I` | Réglages |
| `SUPER + S` | Logithèque |
| `SUPER + N` | Panneau rapide |
| `SUPER + L` | Verrouiller |
| `SUPER + F1` | Tous les raccourcis |

---

## Construire l'ISO

Il faut **Windows avec WSL2 et Debian 13**, et environ **20 Go** libres.

```bash
bash construire-iso.sh
```

Compte 30 à 90 minutes. L'ISO est copiée à côté du script.

Les réglages sont tout en haut du script :

| Variable | Rôle |
|---|---|
| `KB_LAYOUT`, `KB_VARIANT` | Clavier (`ch` / `fr` = suisse romand) |
| `LOCALE`, `TIMEZONE` | Langue et fuseau horaire |
| `DISTRO_NAME` | Nom de la distribution |
| `DISTRO_VERSION` | Version (à augmenter à chaque mise à jour publiée) |
| `DEPOT_MAJ` | Dépôt GitHub des mises à jour (`Tinaxx223/Aurore`) |

## Utiliser l'ISO

1. Mets l'ISO sur une clé avec **Rufus** (option « Persistance » pour garder tes fichiers),
   **Ventoy** ou **Balena Etcher**.
2. Démarre le PC sur la clé : le bureau se lance tout seul
   (utilisateur `user`, mot de passe `live`).
3. Pour l'installer pour de bon : **Menu › Installer sur le disque**.

---

## Publier une mise à jour

1. Augmente `DISTRO_VERSION` dans `construire-iso.sh` (par exemple `1.2`).
2. Prépare la mise à jour (quelques minutes, pas d'ISO) :

   ```bash
   bash construire-iso.sh --maj
   ```

   Deux fichiers apparaissent à côté du script :
   `aurore-maj.tar.gz` et `aurore-maj.tar.gz.sha256`.
3. Crée une release sur ce dépôt :
   - tag : `v1.2` (le même numéro que `DISTRO_VERSION`)
   - titre : `Aurore 1.2`
   - les deux fichiers en pièces jointes
   - le texte : les nouveautés (elles s'affichent dans la Logithèque)

Sur chaque PC où Aurore est installée : **Menu › Mettre à jour**, la notification,
ou **Logithèque › Mises à jour**. L'archive est vérifiée (sha256) avant d'être installée.

> Ce dépôt doit rester **public** : Aurore y lit les releases sans compte GitHub.

### Mise à jour à la main

Pour une installation qui n'a pas encore l'outil de mise à jour (Aurore 1.0) :
télécharge `aurore-maj.tar.gz` depuis la dernière release, puis :

```bash
cd ~/Téléchargements && tar -xzf aurore-maj.tar.gz && sudo python3 aurore-maj/installer
```

---

## Commandes utiles sur Aurore

| Commande | Rôle |
|---|---|
| `hypr-live-update` | Met à jour Debian, Flathub et Aurore |
| `hypr-live-maj verifier` | Y a-t-il une nouvelle version d'Aurore ? |
| `hypr-live-reglages` | Ouvre les Réglages |
| `hypr-live-logitheque` | Ouvre la Logithèque |
| `hypr-live-theme --help` | Moteur de thèmes en ligne de commande |
| `aurore-install` | Lance l'installation (depuis la clé USB) |
| `anim` | Animations dans le terminal |
| `fastfetch` | Infos du PC |
