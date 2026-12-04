# TP Services Réseaux Avancés : RDP, VNC et noVNC

Travaux pratiques de **Services Réseaux Avancés** (DGI-ESP, L3 GLSI, 2026-2027, Dr GUEYE) réalisés par **Marie Gueye**.

Ce dépôt documente la mise en place de trois accès distants, avec les commandes utilisées, les erreurs rencontrées et mes captures d'écran :

- **RDP** : Bureau à distance de Windows 11 Pro, client Remmina, et accès RDP à une VM VirtualBox ;
- **VNC** : serveur TigerVNC avec bureau XFCE sur Ubuntu 24.04, client TigerVNC Viewer, tunnel SSH ;
- **noVNC** : accès au bureau depuis un navigateur avec Websockify, tunnel SSH, démarrage automatique avec systemd.

Le rapport complet est dans [`rapport/Rapport_TP_RDP_VNC_noVNC_Marie_Gueye.pdf`](rapport/Rapport_TP_RDP_VNC_noVNC_Marie_Gueye.pdf).

## Sommaire

1. [Environnement](#environnement)
2. [RDP](#rdp)
3. [VNC](#vnc)
4. [noVNC](#novnc)
5. [Démarrage automatique (systemd)](#démarrage-automatique-systemd)
6. [Problèmes rencontrés](#problèmes-rencontrés)
7. [Sécurité](#sécurité)
8. [Structure du dépôt](#structure-du-dépôt)
9. [Galerie des captures](#galerie-des-captures)

## Environnement

| Élément | Détail |
|---|---|
| PC Windows | Windows 11 Pro 23H2 (build 22631.6199), compte `Pro`, Wi-Fi |
| VM | VirtualBox 7.2.6, VM `ubuntugueye`, Ubuntu 24.04, 2 CPU, 2048 Mo de RAM, réseau en accès par pont |
| Extension Pack | 7.2.6 |
| Adresses | VM : `192.168.1.13`. PC : `192.168.1.32`, puis `192.168.1.10`, puis `192.168.1.6` (DHCP) |
| Ports | RDP Windows 3389, RDP VM 3390, VNC display :2 = 5902, noVNC 6080, SSH 22 |
| Clients | `mstsc`, Remmina, TigerVNC Viewer 1.16.2, navigateur, OpenSSH Windows |

> Sur les captures, les adresses IPv6 publiques et l'adresse MAC sont masquées.

## RDP

### Serveur Windows

1. Vérifier l'édition (Pro, Enterprise ou Education) : **Windows 11 Pro 23H2**.
2. Activer **Paramètres > Système > Bureau à distance**.
3. Relever l'adresse IP du PC avec `ipconfig`.
4. Utilisateurs : le compte `Pro` est administrateur, il a déjà accès.
5. Pare-feu : l'entrée **Bureau à distance** est cochée en privé et public.

![Windows 11 Pro](captures/rdp_01_winver.png)

### Client Linux (Remmina)

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

Profil : protocole **RDP**, serveur `192.168.1.32`, utilisateur `pro`.

![Profil Remmina](captures/rdp_05_remmina_profil.png)

### RDP d'une VM VirtualBox

1. Réseau de la VM en **accès par pont**.
2. **Configuration > Affichage > Bureau à distance** : activer le serveur, port **3390** (3389 est pris par Windows), sécurité TLS, authentification Aucune (test local seulement).
3. Installer l'**Extension Pack 7.2.6**, de la même version que VirtualBox (avec la 7.2.4, la VM s'arrêtait avec l'erreur `VERR_PDM_USB_NAME_CLASH`).
4. Se connecter avec `mstsc` sur `IP_DU_PC:3390` (ici `192.168.1.10:3390`) et accepter l'avertissement de certificat (certificat auto-signé).

![Réglages du serveur de bureau à distance](captures/vbox_06_bureau_a_distance_3390.png)

## VNC

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install tigervnc-standalone-server -y
sudo apt install xfce4 xfce4-goodies dbus-x11 -y
```

**Display :2 (port 5902).** Le display 1 est déjà pris par la session Ubuntu (`ls /tmp/.X11-unix/`), donc `vncserver :1` échoue.

```bash
vncserver :2          # définir le mot de passe VNC
vncserver -kill :2
```

Fichier `~/.vnc/xstartup` : la version du sujet (`startxfce4 &`) s'arrête aussitôt sous Ubuntu 24.04 (Wayland, `dbus-launch` absent). Version qui fonctionne :

```bash
#!/bin/bash
unset WAYLAND_DISPLAY SESSION_MANAGER DBUS_SESSION_BUS_ADDRESS
export XDG_SESSION_TYPE=x11 GDK_BACKEND=x11
exec dbus-launch --exit-with-session startxfce4
```

```bash
chmod +x ~/.vnc/xstartup
vncserver -localhost no :2     # connexion directe depuis le LAN
vncserver -list
```

Client : **TigerVNC Viewer** (RealVNC Connect impose un compte). Adresse : `192.168.1.13:2`.

![Bureau XFCE dans TigerVNC Viewer](captures/vnc_18_bureau_xfce_tigervnc.png)

### Tunnel SSH

```bash
# Sur la VM
sudo apt install openssh-server -y
vncserver -localhost yes :2

# Sur le PC Windows
ssh -L 5902:localhost:5902 vboxuser@192.168.1.13
# TigerVNC Viewer : localhost:2
```

Vérification : `sudo tail -n 15 /var/log/auth.log` montre `Accepted publickey for vboxuser`.

## noVNC

```bash
sudo apt install git websockify -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

- Accès direct : `http://192.168.1.13:6080/vnc.html` (sans HTTPS, le navigateur affiche un avertissement).
- Accès par tunnel : `ssh -L 6080:localhost:6080 vboxuser@192.168.1.13`, puis `http://localhost:6080/vnc.html`.

![noVNC dans le navigateur](captures/novnc_05_bureau_navigateur.png)

**Websockify** fait le pont entre le navigateur (WebSocket) et le serveur VNC (TCP). noVNC ne demande aucune installation côté client, mais ajoute un proxy à sécuriser, et il est un peu moins performant qu'un client natif.

## Démarrage automatique (systemd)

`/etc/systemd/system/vncserver@.service` :

```ini
[Unit]
Description=TigerVNC display %i
After=network.target

[Service]
Type=forking
User=vboxuser
ExecStartPre=-/usr/bin/vncserver -kill :%i
ExecStart=/usr/bin/vncserver -localhost yes :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/novnc.service` :

```ini
[Unit]
Description=noVNC
After=network.target vncserver@2.service

[Service]
Type=simple
User=vboxuser
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@2.service
sudo systemctl enable --now novnc.service
systemctl status vncserver@2.service novnc.service
```

Après un redémarrage de la VM, les deux services sont `active (running)` depuis le même instant (4 décembre, 00:01:23). La ligne `ExecStartPre ... FAILURE` est normale : le `-kill` échoue quand aucune session n'existe, et le `-` devant la commande la fait ignorer.

![Service noVNC actif après démarrage](captures/systemd_10_status_novnc_apres_demarrage.png)

## Problèmes rencontrés

| Problème | Cause | Solution |
|---|---|---|
| VM « Avortée », `VERR_PDM_USB_NAME_CLASH` | Extension Pack 7.2.4, VirtualBox 7.2.6 | Installer l'Extension Pack 7.2.6 |
| Avertissement de certificat avec `mstsc` | Certificat auto-signé de VirtualBox | Accepter sur le réseau local de test |
| Adresse IP du PC qui change | DHCP | Relever l'adresse avec `ipconfig` avant chaque test |
| `apt` : « Temporary failure resolving » | Connexion Internet coupée | Rétablir la connexion et relancer |
| `vncserver :1` : un serveur X11 tourne déjà | Display 1 pris par la session Ubuntu | Utiliser le display :2 (port 5902) |
| Session VNC arrêtée en moins de 3 s | `startxfce4 &`, `dbus-launch` absent, Wayland | Installer `dbus-x11`, réécrire `xstartup` |
| RealVNC Connect demande un compte | Version orientée abonnement | Utiliser TigerVNC Viewer |
| Connexion refusée (10061) en direct | Serveur à l'écoute sur 127.0.0.1 seulement | `vncserver -localhost no :2`, ou tunnel SSH |
| Connexion refusée par le tunnel | Tunnel SSH fermé | Rouvrir `ssh -L 5902:localhost:5902 ...` |
| `multi-user.terget` invalide | Faute de frappe dans le service | Corriger en `target`, `daemon-reload` |

## Sécurité

- L'authentification « Aucune » du RDP VirtualBox convient pour un test local, pas pour un usage réel.
- Garder TigerVNC en `-localhost yes` et passer par un tunnel SSH (connexion par clé).
- noVNC écoute en HTTP sans TLS : à utiliser derrière un tunnel SSH ou un proxy HTTPS.

## Structure du dépôt

```text
.
├── README.md
├── rapport/
│   └── Rapport_TP_RDP_VNC_noVNC_Marie_Gueye.pdf
└── captures/            # 69 captures (rdp_, vbox_, vnc_, tunnel_, novnc_, systemd_)
```

## Galerie des captures

<details>
<summary>RDP (Windows et Remmina) (7 captures)</summary>

**Version de Windows : Windows 11 Professionnel, version 23H2 (build 22631.6199).**

![Version de Windows : Windows 11 Professionnel, version 23H2 (build 22631.6199).](captures/rdp_01_winver.png)

**Adresse IPv4 du PC serveur avec ipconfig : 192.168.1.32 (carte Wi-Fi). Les adresses IPv6 sont masquées.**

![Adresse IPv4 du PC serveur avec ipconfig : 192.168.1.32 (carte Wi-Fi). Les adresses IPv6 sont masquées.](captures/rdp_02_ipconfig_pc_192-168-1-32.png)

**Fenêtre « Utilisateurs du Bureau à distance » : « Pro a déjà un accès ».**

![Fenêtre « Utilisateurs du Bureau à distance » : « Pro a déjà un accès ».](captures/rdp_03_utilisateurs_bureau_a_distance.png)

**Applications autorisées par le Pare-feu : Bureau à distance coché en privé et en public.**

![Applications autorisées par le Pare-feu : Bureau à distance coché en privé et en public.](captures/rdp_04_pare_feu.png)

**Bureau du PC Windows affiché dans la session distante (25/11/2026, 23:59).**

![Bureau du PC Windows affiché dans la session distante (25/11/2026, 23:59).](captures/rdp_06_telephone_bureau_windows.png)

**Explorateur de fichiers ouvert dans la session distante (26/11/2026, 00:03).**

![Explorateur de fichiers ouvert dans la session distante (26/11/2026, 00:03).](captures/rdp_07_telephone_explorateur.png)

**Profil Remmina : protocole RDP, serveur 192.168.1.32, utilisateur pro.**

![Profil Remmina : protocole RDP, serveur 192.168.1.32, utilisateur pro.](captures/rdp_05_remmina_profil.png)

</details>

<details>
<summary>RDP de la VM VirtualBox (13 captures)</summary>

**Réseau de la VM : accès par pont, carte Intel PRO/1000 MT Desktop sur la carte Wi-Fi Intel du PC (adresse MAC masquée).**

![Réseau de la VM : accès par pont, carte Intel PRO/1000 MT Desktop sur la carte Wi-Fi Intel du PC (adresse MAC masquée).](captures/vbox_01_reseau_acces_par_pont.png)

**Dans la VM, ip a donne 192.168.1.13/24 sur l'interface enp0s3.**

![Dans la VM, ip a donne 192.168.1.13/24 sur l'interface enp0s3.](captures/vbox_02_vm_ip_a.png)

**Nouvelle adresse IPv4 du PC : 192.168.1.10 (adresses IPv6 masquées).**

![Nouvelle adresse IPv4 du PC : 192.168.1.10 (adresses IPv6 masquées).](captures/vbox_03_ipconfig_pc_192-168-1-10.png)

**Serveur de bureau à distance de la VM : port 3390, sécurité TLS, authentification Aucune.**

![Serveur de bureau à distance de la VM : port 3390, sécurité TLS, authentification Aucune.](captures/vbox_06_bureau_a_distance_3390.png)

**Gestionnaire d'extensions vide.**

![Gestionnaire d'extensions vide.](captures/vbox_04_extension_pack_vide.png)

**Extension Pack installé en version 7.2.4.**

![Extension Pack installé en version 7.2.4.](captures/vbox_05_extension_pack_7-2-4.png)

**VM « Avortée » et message d'erreur VERR_PDM_USB_NAME_CLASH.**

![VM « Avortée » et message d'erreur VERR_PDM_USB_NAME_CLASH.](captures/vbox_07_vm_avortee_driver_clash.png)

**Extension Pack 7.2.6, actif.**

![Extension Pack 7.2.6, actif.](captures/vbox_08_extension_pack_7-2-6.png)

**Vérification de l'adresse du PC avant la connexion : 192.168.1.10.**

![Vérification de l'adresse du PC avant la connexion : 192.168.1.10.](captures/vbox_09_ipconfig_pc_192-168-1-10.png)

**Connexion Bureau à distance vers 192.168.1.10:3390.**

![Connexion Bureau à distance vers 192.168.1.10:3390.](captures/vbox_10_mstsc_3390.png)

**Avertissement de certificat : nom incorrect et autorité non approuvée.**

![Avertissement de certificat : nom incorrect et autorité non approuvée.](captures/vbox_11_avertissement_certificat.png)

**Bureau Ubuntu de la VM affiché dans la session ouverte sur 192.168.1.10 (photo de l'écran).**

![Bureau Ubuntu de la VM affiché dans la session ouverte sur 192.168.1.10 (photo de l'écran).](captures/vbox_12_telephone_ubuntu.png)

**Terminal ouvert dans la VM à distance : ip a (adresses IPv6 et MAC masquées).**

![Terminal ouvert dans la VM à distance : ip a (adresses IPv6 et MAC masquées).](captures/vbox_13_telephone_ubuntu_terminal.png)

</details>

<details>
<summary>VNC (20 captures)</summary>

**apt update && apt upgrade : seul le dépôt cdrom donne un avertissement, les dépôts Ubuntu sont lus normalement.**

![apt update && apt upgrade : seul le dépôt cdrom donne un avertissement, les dépôts Ubuntu sont lus normalement.](captures/vnc_01_apt_update.png)

**Installation de XFCE (xfce4 et xfce4-goodies) terminée.**

![Installation de XFCE (xfce4 et xfce4-goodies) terminée.](captures/vnc_02_install_xfce.png)

**Sockets X11 existants : X0, X1, X1024, X1025.**

![Sockets X11 existants : X0, X1, X1024, X1025.](captures/vnc_03_ls_x11_unix.png)

**vncserver :2 : définition du mot de passe VNC, serveur créé sur le port 5902.**

![vncserver :2 : définition du mot de passe VNC, serveur créé sur le port 5902.](captures/vnc_04_vncserver_2.png)

**vncserver -kill :2 : aucun serveur actif à arrêter à ce moment.**

![vncserver -kill :2 : aucun serveur actif à arrêter à ce moment.](captures/vnc_05_kill.png)

**Fichier xstartup du sujet.**

![Fichier xstartup du sujet.](captures/vnc_06_xstartup_sujet.png)

**Session arrêtée trop tôt, puis vncserver -list vide.**

![Session arrêtée trop tôt, puis vncserver -list vide.](captures/vnc_07_session_arretee.png)

**Première correction du fichier xstartup.**

![Première correction du fichier xstartup.](captures/vnc_08_xstartup_v1.png)

**vncserver -list : display 2, port 5902, serveur Xtigervnc.**

![vncserver -list : display 2, port 5902, serveur Xtigervnc.](captures/vnc_09_vncserver_list.png)

**Version finale du fichier xstartup (X11 et dbus-launch).**

![Version finale du fichier xstartup (X11 et dbus-launch).](captures/vnc_15_xstartup_final.png)

**Adresse de la VM : 192.168.1.13 (adresses IPv6 et MAC masquées).**

![Adresse de la VM : 192.168.1.13 (adresses IPv6 et MAC masquées).](captures/vnc_10_vm_ip_a.png)

**RealVNC Connect : compte ou essai gratuit exigé.**

![RealVNC Connect : compte ou essai gratuit exigé.](captures/vnc_11_realvnc_connect.png)

**TigerVNC Viewer : il suffit d'indiquer l'adresse du serveur.**

![TigerVNC Viewer : il suffit d'indiquer l'adresse du serveur.](captures/vnc_12_tigervnc_viewer.png)

**Échec de la connexion à 192.168.1.13:2 (erreur 10061).**

![Échec de la connexion à 192.168.1.13:2 (erreur 10061).](captures/vnc_13_connexion_refusee_10061.png)

**ss : le port 5902 n'écoute que sur 127.0.0.1.**

![ss : le port 5902 n'écoute que sur 127.0.0.1.](captures/vnc_14_ss_127-0-0-1.png)

**vncserver -localhost no :2 puis vncserver -list.**

![vncserver -localhost no :2 puis vncserver -list.](captures/vnc_16_vncserver_localhost_no.png)

**ss : le port 5902 écoute sur toutes les interfaces (0.0.0.0).**

![ss : le port 5902 écoute sur toutes les interfaces (0.0.0.0).](captures/vnc_17_ss_0-0-0-0.png)

**Bureau XFCE du serveur dans TigerVNC Viewer.**

![Bureau XFCE du serveur dans TigerVNC Viewer.](captures/vnc_18_bureau_xfce_tigervnc.png)

**Terminal lancé dans la session VNC : ip a.**

![Terminal lancé dans la session VNC : ip a.](captures/vnc_19_terminal_ip_a.png)

**Gestionnaire de fichiers Thunar dans la session VNC.**

![Gestionnaire de fichiers Thunar dans la session VNC.](captures/vnc_20_thunar.png)

</details>

<details>
<summary>Tunnel SSH pour VNC (8 captures)</summary>

**Service ssh : enabled et active (running).**

![Service ssh : enabled et active (running).](captures/tunnel_01_ssh_actif.png)

**vncserver -localhost yes :2 : ss montre 127.0.0.1:5902.**

![vncserver -localhost yes :2 : ss montre 127.0.0.1:5902.](captures/tunnel_02_vncserver_localhost_yes.png)

**Tunnel SSH ouvert depuis le PC Windows.**

![Tunnel SSH ouvert depuis le PC Windows.](captures/tunnel_03_ssh_L_5902.png)

**TigerVNC Viewer : serveur localhost:2.**

![TigerVNC Viewer : serveur localhost:2.](captures/tunnel_04_tigervnc_localhost_2.png)

**Connexion refusée sur localhost:2 quand le tunnel est fermé.**

![Connexion refusée sur localhost:2 quand le tunnel est fermé.](captures/tunnel_05_refus_tunnel_ferme.png)

**Tunnel rouvert (dernière connexion depuis 192.168.1.6, mon adresse du jour).**

![Tunnel rouvert (dernière connexion depuis 192.168.1.6, mon adresse du jour).](captures/tunnel_06_ssh_L_5902_ok.png)

**Bureau XFCE affiché à travers le tunnel SSH.**

![Bureau XFCE affiché à travers le tunnel SSH.](captures/tunnel_07_bureau_via_tunnel.png)

**Extrait de auth.log : connexion SSH acceptée par clé publique.**

![Extrait de auth.log : connexion SSH acceptée par clé publique.](captures/tunnel_08_auth_log.png)

</details>

<details>
<summary>noVNC (9 captures)</summary>

**Installation de git et de websockify avec apt.**

![Installation de git et de websockify avec apt.](captures/novnc_02_apt_git_websockify.png)

**Clonage du dépôt noVNC et contenu du dossier (vnc.html, core, app, utils...).**

![Clonage du dépôt noVNC et contenu du dossier (vnc.html, core, app, utils...).](captures/novnc_01_git_clone.png)

**novnc_proxy : écoute sur :6080 et redirige vers localhost:5902.**

![novnc_proxy : écoute sur :6080 et redirige vers localhost:5902.](captures/novnc_03_novnc_proxy.png)

**Page noVNC et bandeau « Lancer sans HTTPS n'est pas recommandé ».**

![Page noVNC et bandeau « Lancer sans HTTPS n'est pas recommandé ».](captures/novnc_04_page_connecter.png)

**Bureau XFCE dans le navigateur.**

![Bureau XFCE dans le navigateur.](captures/novnc_05_bureau_navigateur.png)

**Terminal ouvert dans la session noVNC.**

![Terminal ouvert dans la session noVNC.](captures/novnc_06_terminal_navigateur.png)

**Gestionnaire de fichiers dans la session noVNC.**

![Gestionnaire de fichiers dans la session noVNC.](captures/novnc_07_thunar_navigateur.png)

**Tunnel SSH vers le port 6080.**

![Tunnel SSH vers le port 6080.](captures/novnc_08_ssh_L_6080.png)

**noVNC sur localhost:6080 à travers le tunnel.**

![noVNC sur localhost:6080 à travers le tunnel.](captures/novnc_09_bureau_via_tunnel.png)

</details>

<details>
<summary>Services systemd (12 captures)</summary>

**Création du fichier vncserver@.service (on voit déjà la faute terget).**

![Création du fichier vncserver@.service (on voit déjà la faute terget).](captures/systemd_01_nano_vncserver_service.png)

**Contenu de vncserver@.service.**

![Contenu de vncserver@.service.](captures/systemd_02_cat_vncserver_service.png)

**Création du fichier novnc.service.**

![Création du fichier novnc.service.](captures/systemd_03_nano_novnc_service.png)

**Contenu de novnc.service.**

![Contenu de novnc.service.](captures/systemd_04_cat_novnc_service.png)

**Erreur « multi-user.terget is not a valid unit name », deux fois.**

![Erreur « multi-user.terget is not a valid unit name », deux fois.](captures/systemd_05_erreur_terget.png)

**Vérification des lignes WantedBy avec grep.**

![Vérification des lignes WantedBy avec grep.](captures/systemd_06_grep_wantedby.png)

**Après correction : les liens symboliques sont créés pour les deux services.**

![Après correction : les liens symboliques sont créés pour les deux services.](captures/systemd_07_enable_now_ok.png)

**vncserver@2.service actif (3 décembre).**

![vncserver@2.service actif (3 décembre).](captures/systemd_09_status_vncserver.png)

**novnc.service actif (3 décembre) : proxy 6080 vers 5902.**

![novnc.service actif (3 décembre) : proxy 6080 vers 5902.](captures/systemd_08_status_novnc.png)

**vncserver@2.service actif depuis le 4 décembre à 00:01:23.**

![vncserver@2.service actif depuis le 4 décembre à 00:01:23.](captures/systemd_11_status_vncserver_apres_demarrage.png)

**novnc.service actif depuis le 4 décembre à 00:01:23.**

![novnc.service actif depuis le 4 décembre à 00:01:23.](captures/systemd_10_status_novnc_apres_demarrage.png)

**noVNC après le démarrage : bureau XFCE et fenêtre du trousseau de clés.**

![noVNC après le démarrage : bureau XFCE et fenêtre du trousseau de clés.](captures/systemd_12_novnc_navigateur_keyring.png)

</details>

## Auteur

**Marie Gueye**, L3 GLSI, DGI-ESP, 2026-2027.
