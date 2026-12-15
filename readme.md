# `🌐` ︲ Documentation TP — Serveur de déploiement FOG - DESCARTES BLEU

Ce dépôt présente un guide sur l'installation et la configuration du service de déploiement FOG sur notre serveur Debian 13, destiné à réinstaller les postes des salles de TP du centre de formations DESCARTES BLEU.

---

## 📑 ︲ Sommaire

- [📘 ︲ Introduction](#introduction)
  - [❔ ︲ Contexte et objectifs du TP](#contexte)
  - [👻 ︲ Présentation de FOG](#presentationFOG)
  - [⚙️ ︲ Configuration de la machine serveur](#configuration)
- [📦 ︲ Activité 2 : Installer le service de déploiement FOG](#installationFOG)
  - [🖧 ︲ Connexion au serveur en SSH](#connexionSSH)
  - [🔄 ︲ Mise à jour et installation de unzip](#unzip)
  - [📥 ︲ Téléchargement et extraction de FOG](#recuperationFOG)
  - [🚀 ︲ Lancement du script d'installation](#lancementInstalleur)
  - [🛠️ ︲ Paramétrage de l'installation](#questionsInstalleur)
  - [🔐 ︲ Récapitulatif et choix du HTTPS](#modeHTTPS)
  - [🌐 ︲ Connexion à l'interface Web](#interfaceWeb)
  - [🔌 ︲ Isolation du serveur sur un réseau privé](#isolationReseau)
- [⚙️ ︲ Activité 3 : Configurer le service FOG](#configurationFOG)
  - [📡 ︲ Configuration de l'adresse IP fixe](#ipFixe)
  - [🔁 ︲ Mise à jour de l'adresse IP dans FOG](#nouvelleIP)
  - [⏱️ ︲ Délai d'affichage du menu FOG](#delaiMenu)
  - [👥 ︲ Nombre de clients simultanés](#maxClients)
- [🗂️ ︲ Activité 4 : Organiser les images et les groupes](#imagesGroupes)
  - [🖼️ ︲ Création de l'image S126-master](#creationImage)
  - [🏫 ︲ Création du groupe S126](#creationGroupe)
  - [🔗 ︲ Lien entre le groupe et l'image](#affectationImage)
- [💻 ︲ Activité 5 : Préparer et recenser la machine master](#machineMaster)
  - [🧩 ︲ Personnalisation de la machine master](#personnalisation)
  - [📋 ︲ Pré-requis au recensement](#prerequis)
  - [📝 ︲ Recensement de la machine sur FOG](#recensement)
  - [🏷️ ︲ Renommage de la machine sur FOG](#renommage)
- [📸 ︲ Activité 6 : Généraliser et capturer l'image master](#sysprepCapture)
  - [🧹 ︲ Sysprep de la machine master](#sysprep)
  - [📤 ︲ Capture de l'image master](#capture)
  - [✅ ︲ Vérification de la capture](#verificationCapture)
- [🚀 ︲ Activité 7 : Déployer l'image en multicast](#deploiement)
  - [🖥️ ︲ Création de la machine de test](#machineDestinataire)
  - [📝 ︲ Recensement et ajout au groupe S126](#recensementClient)
  - [📡 ︲ Lancement du déploiement multicast](#multicastServeur)
  - [💽 ︲ Déploiement sur le client](#multicastClient)
  - [✅ ︲ Vérification du déploiement](#verificationDeploiement)

---

<a id="introduction"></a>
# `📘` ︲ Introduction

---

<a id="contexte"></a>
## `❔` ︲ Contexte et objectifs du TP

> [!NOTE]
> **Ce TP s'inscrit dans le cadre de la mise en place d'un service de déploiement pour le centre de formations Descartes-Bleu.** Le centre dispose de 24 salles de TP de 18 postes chacune, qui doivent être réinstallées chaque année. L'objectif est d'installer FOG sur notre serveur Debian 13 `SRV-FOG`, afin de stocker les images d'installation des salles puis de les déployer sur les postes en une seule fois.

---

<a id="presentationFOG"></a>
## `👻` ︲ Présentation de FOG

> [!NOTE]
> **FOG** (Free Open-Source Ghost) est une solution libre et gratuite de clonage et de déploiement d'images à travers le réseau. Elle permet de capturer l'image d'une machine de référence (la machine *master*), de la stocker sur le serveur, puis de la déployer sur une ou plusieurs machines en même temps (multicast). Le tout se gère depuis une interface Web.

> [!NOTE]
> Pour fonctionner, FOG installe plusieurs services sur le serveur : un serveur `DHCP` et `TFTP` pour que les clients puissent démarrer sur le réseau (`PXE`), un partage `NFS` pour stocker les images dans `/images`, `Apache` pour l'interface Web et `MariaDB` pour la base de données.

---

<a id="configuration"></a>
## `⚙️` ︲ Configuration de la machine serveur

> [!NOTE]
> Pour cette installation, les spécifications suivantes ont été utilisées :

- `🏷️` | **Nom de la machine :** `SRV-FOG` (Debian 13 sans interface graphique)
- `👤` | **Comptes :** `root` / `btssio` et `btssio` / `btssio`
- `📦` | **Version de FOG :** `1.6.0.158`
- `📡` | **Adresse IP pendant l'installation :** `172.20.10.3` / `255.255.255.240`
- `📌` | **Adresse IP fixe :** `172.16.0.2` / `255.255.255.0`
- `🔌` | **Carte réseau :** `Commutateur interne` Hyper-V (équivalent des LAN Segments sous VMware)
- `📦` | **Virtualisation :** `Hyper-V`

> [!TIP]
> A chaque activité validée, je vous conseille de faire un `point de contrôle` (snapshot) du serveur. Comme ça si vous faites une erreur, vous pouvez revenir en arrière sans tout recommencer.

---

<a id="installationFOG"></a>
# `📦` ︲ Activité 2 : Installer le service de déploiement FOG

<a id="connexionSSH"></a>
## `🖧` ︲ Connexion au serveur en SSH

> [!TIP]
> Pour afficher les captures d'écrans, cliquez sur le menu déroulant avec l'émoji : 📸

Notre serveur n'ayant pas d'interface graphique, je vous conseille de faire l'installation en SSH depuis votre poste. Cela permet notamment de copier/coller les commandes.

1. Ouvrez une invite de commandes (Win + R, puis saisissez `cmd`).
2. Connectez-vous au serveur avec le compte `btssio` :
   ```cmd
   ssh btssio@172.20.10.3
   ```
3. Saisissez le mot de passe `btssio`.
4. Passez en `root` avec la commande `su`, puis saisissez le mot de passe `btssio`.

<details>
  <summary><strong>📸︲Connexion SSH et passage en root</strong></summary>
  <img src="captures/2026-11-17 08_24_47-08_Ressources.docx - Word.png"/>
  <br>
  <img src="captures/2026-11-17 08_25_04-08_Ressources.docx - Word.png"/>
  <br>
  <img src="captures/2026-11-17 08_25_25-08_Ressources.docx - Word.png"/>
</details>

---

<a id="unzip"></a>
## `🔄` ︲ Mise à jour et installation de unzip

1. Mettez à jour la liste des paquets :
   ```bash
   apt update
   ```
2. Installez le paquet `unzip` :
   ```bash
   apt-get install unzip
   ```

> [!NOTE]
> Le paquet `unzip` nous permettra d'extraire l'archive `.zip` de FOG que nous allons télécharger.

<details>
  <summary><strong>📸︲Mise à jour des paquets</strong></summary>
  <img src="captures/2026-11-17 08_33_19-02_Activite_2_Installer_FOG.docx - Word.png"/>
</details>
<details>
  <summary><strong>📸︲Installation de unzip</strong></summary>
  <img src="captures/2026-11-17 08_54_41-02_Activite_2_Installer_FOG.docx - Word.png"/>
</details>

---

<a id="recuperationFOG"></a>
## `📥` ︲ Téléchargement et extraction de FOG

1. Rendez-vous dans le répertoire `/opt` :
   ```bash
   cd /opt
   ```
2. Téléchargez l'archive de FOG `1.6.0.158` :
   ```bash
   wget https://api.github.com/repos/FOGProject/fogproject/zipball/1.6.0.158 -O fog.zip
   ```
3. Extrayez l'archive :
   ```bash
   unzip fog.zip
   ```
4. Avec la commande `ls`, vous pouvez voir qu'un dossier `FOGProject-fogproject-8151382` a été créé. Rendez-vous dans son dossier `bin` :
   ```bash
   cd FOGProject-fogproject-8151382/bin
   ```

> [!NOTE]
> L'option `-O` permet de renommer le fichier téléchargé, ici en `fog.zip`.

<details>
  <summary><strong>📸︲Téléchargement de l'archive</strong></summary>
  <img src="captures/2026-11-17 09_06_44-Installation de FOG - Google Gemini — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Extraction de l'archive</strong></summary>
  <img src="captures/2026-11-17 09_08_53-Installation de FOG - Google Gemini — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Accès au dossier bin</strong></summary>
  <img src="captures/2026-11-17 09_09_51-Installation de FOG - Google Gemini — Mozilla Firefox.png"/>
</details>

---

<a id="lancementInstalleur"></a>
## `🚀` ︲ Lancement du script d'installation

1. Toujours dans le dossier `bin`, lancez le script d'installation :
   ```bash
   ./installfog.sh
   ```
2. Le logo FOG s'affiche avec la version `1.6.0`. Le script vous demande ensuite sur quelle distribution vous êtes. Notre serveur étant sous Debian, dans notre cas nous marquerons `2` pour `Debian Based Linux`, puis appuyez sur `Entrée`.

<details>
  <summary><strong>📸︲Lancement du script et choix de la distribution</strong></summary>
  <img src="captures/2026-11-17 09_12_19-Installation de FOG 1.4.4 sur Debian 9 – memo-linux.com — Mozilla Firefox.png"/>
</details>

---

<a id="questionsInstalleur"></a>
## `🛠️` ︲ Paramétrage de l'installation

Le script va ensuite vous poser plusieurs questions. Pour ce faire, répondez comme suit :

1. `What type of installation would you like to do?` : marquez `N` pour une installation normale.
2. `Would you like to change the default network interface from eth0?` : marquez `N`, on garde `eth0`.
3. `Would you like to use the FOG server for DHCP service?` : marquez `y`, notre serveur FOG fera office de serveur DHCP.
4. `Would you like to setup a router address for the DHCP server?` : marquez `n`.
5. `Would you like DHCP to handle DNS?` : marquez `n`.
6. `Would you like to install the additional language packs?` : marquez `y` pour avoir l'interface en français.
7. `Would you like to change it?` (le nom d'hôte) : marquez `N` pour garder `SRV-FOG`.
8. `Would you like to narrow or extend that?` : marquez `N`.

> [!NOTE]
> Il nous est demandé de ne pas créer de 2ème interface réseau. En production, il serait conseillé d'avoir une carte réseau dédiée au déploiement.

<details>
  <summary><strong>📸︲Réponses aux questions du script</strong></summary>
  <img src="captures/2026-11-17 09_16_53-Installation de FOG - Google Gemini — Mozilla Firefox.png"/>
</details>

---

<a id="modeHTTPS"></a>
## `🔐` ︲ Récapitulatif et choix du HTTPS

1. Un récapitulatif des paramètres s'affiche. Vérifiez bien l'interface `eth0`, l'adresse IP `172.20.10.3`, le masque `255.255.255.240`, le nom `SRV-FOG` et `Using FOG DHCP: Yes`.
2. Le script vous demande ensuite comment gérer le HTTPS. Il nous est demandé de ne pas sécuriser en HTTPS, dans notre cas nous marquerons donc `2` pour `http-only`.
3. Pour les noms d'hôtes supplémentaires du certificat (`Extra hostnames`), laissez vide et appuyez sur `Entrée`.
4. Si tout vous semble ok, validez pour lancer l'installation. Patientez, le script installe et configure tout seul les services (DHCP, TFTP, NFS, Apache, MariaDB...), ça peut prendre plusieurs minutes.
5. Le script vous demande d'aller sur l'interface Web pour installer la base de données. Ouvrez un navigateur sur `http://172.20.10.3/fog/management`, cliquez sur `Install/Update Now`, puis revenez sur le terminal et appuyez sur `Entrée`.

> [!NOTE]
> Il nous est également indiqué que la sécurisation de MariaDB n'est pas requise pour notre environnement de test.

<details>
  <summary><strong>📸︲Récapitulatif et choix du HTTPS</strong></summary>
  <img src="captures/2026-11-17 09_17_51-Installation de FOG - Google Gemini — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Noms d'hôtes supplémentaires</strong></summary>
  <img src="captures/Capture d'écran 2026-11-17 092050.png"/>
</details>

---

<a id="interfaceWeb"></a>
## `🌐` ︲ Connexion à l'interface Web

1. Depuis le navigateur de votre poste, allez sur `http://172.20.10.3/fog/management`.
2. Connectez-vous avec l'utilisateur `fog` et le mot de passe `password`.
3. Le `Tableau de bord` s'affiche, avec notamment la version de FOG (`1.6.0`) et l'adresse du serveur Web. FOG est bien installé.

> [!NOTE]
> En temps normal il est conseillé de changer le mot de passe par défaut du compte `fog`.

<details>
  <summary><strong>📸︲Tableau de bord</strong></summary>
  <img src="captures/2026-11-17 10_55_55-.png"/>
</details>

---

<a id="isolationReseau"></a>
## `🔌` ︲ Isolation du serveur sur un réseau privé

> [!NOTE]
> Notre serveur FOG fait office de serveur DHCP. S'il reste sur le réseau de la salle, il va distribuer des adresses IP aux autres machines de la salle. Il faut donc l'isoler.

1. Dans le `Gestionnaire Hyper-V`, créez un `commutateur virtuel interne` (dans mon cas nommé `master`). Ce type de commutateur relie les VM entre elles et avec notre poste, sans sortir sur le réseau de la salle (équivalent des `LAN Segments` sous VMware).
2. Dans les paramètres de la VM `SRV-FOG`, dans `Carte réseau`, sélectionnez ce commutateur.
3. Pour pouvoir accéder à l'interface Web depuis votre poste, la carte réseau `vEthernet (master)` de votre poste doit avoir une adresse IP du même réseau que le serveur. Dans mon cas `172.16.0.5` / `255.255.255.0`.
4. Les machines clientes devront être branchées sur ce même commutateur.
5. Fin de l'activité 2 : Faites un `point de contrôle` (snapshot) du serveur `SRV-FOG`, comme demandé à la fin de chaque activité.

---

<a id="configurationFOG"></a>
# `⚙️` ︲ Activité 3 : Configurer le service FOG

<a id="ipFixe"></a>
## `📡` ︲ Configuration de l'adresse IP fixe

1. Ouvrez le fichier de configuration réseau :
   ```bash
   nano /etc/network/interfaces
   ```
2. Remplacez la configuration de la carte `eth0` par :
   ```
   allow-hotplug eth0
   iface eth0 inet static
       address 172.16.0.2
       netmask 255.255.255.0
   ```
3. Enregistrez avec `Ctrl + O` puis `Entrée`, et quittez avec `Ctrl + X`.
4. Redémarrez le service réseau :
   ```bash
   systemctl restart networking
   ```
5. Vérifiez avec la commande `ip a`. Repérez la ligne `inet` de la carte `eth0`, dans mon cas on a bien `172.16.0.2/24`.

<details>
  <summary><strong>📸︲Vérification de l'adresse IP fixe</strong></summary>
  <img src="captures/2026-12-07 15_14_47-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="nouvelleIP"></a>
## `🔁` ︲ Mise à jour de l'adresse IP dans FOG

FOG a été installé avec l'ancienne adresse `172.20.10.3`. Changer l'IP de Debian ne suffit pas : FOG a écrit cette adresse dans plusieurs fichiers et dans sa base de données. Il faut donc la remplacer partout par `172.16.0.2`.

> [!CAUTION]
> Si on oublie cette étape, l'interface Web marche quand même, mais **le DHCP de FOG ne démarre plus** et aucune machine ne peut démarrer sur le réseau. Les clients restent bloqués sur `Start PXE over IPv4`. C'est ce qui m'est arrivé, comme nous allons le voir.

1. Connectez-vous en `root` sur le serveur et faites une copie de sauvegarde des fichiers que l'on va modifier :
   ```bash
   cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
   cp /tftpboot/default.ipxe /tftpboot/default.ipxe.bak
   cp /opt/fog/.fogsettings /opt/fog/.fogsettings.bak
   ```
2. Dans FOG 1.6, le serveur DHCP n'est plus `isc-dhcp-server` comme dans les anciens tutos, mais **Kea** (`kea-dhcp4-server`). Ouvrez sa configuration :
   ```bash
   nano /etc/kea/kea-dhcp4.conf
   ```
3. Modifiez les lignes suivantes. Dans notre cas, le réseau est `172.16.0.0/24` et les clients recevront une adresse entre `172.16.0.10` et `172.16.0.20` :
   ```
   "next-server": "172.16.0.2",
   { "name": "tftp-server-name", "data": "172.16.0.2" }
   "subnet": "172.16.0.0/24",
   "pools": [ { "pool": "172.16.0.10 - 172.16.0.20" } ],
   ```

> [!IMPORTANT]
> Le masque du `subnet` doit être le même que celui du serveur (`/24`). Dans mon cas il était resté en `/28` (adresses `.0` à `.15`), alors que la plage allait jusqu'à `.20`. Kea refuse alors de démarrer avec l'erreur `DHCP4_PARSER_FAIL ... does not match the prefix of a subnet`. On peut voir l'erreur avec `journalctl -u kea-dhcp4-server`.

4. Remplacez l'ancienne adresse dans le fichier de démarrage iPXE, qui indique aux clients où récupérer le menu FOG :
   ```bash
   sed -i "s/172.20.10.3/172.16.0.2/g" /tftpboot/default.ipxe
   ```
5. Faites de même dans le fichier de paramètres de FOG, pour que les futures mises à jour de FOG gardent la bonne adresse :
   ```bash
   sed -i "s/172.20.10.3/172.16.0.2/g; s/255.255.255.240/255.255.255.0/" /opt/fog/.fogsettings
   ```
   Vérifiez les lignes `NET_fog_server_ip`, `NET_subnet_mask`, `DHCP_range_start` et `DHCP_range_end`.
6. Dans l'interface Web, allez dans `Configuration FOG` puis `Paramètres BROUILLARD` (c'est la traduction automatique de `FOG Settings`). Dans `Search settings` en haut à droite, tapez `_HOST`, puis mettez `172.16.0.2` dans `FOG_TFTP_HOST` et `FOG_WEB_HOST`.
7. Redémarrez le DHCP et vérifiez qu'il est bien `active (running)` :
   ```bash
   systemctl restart kea-dhcp4-server
   systemctl status kea-dhcp4-server
   ```
8. Connectez-vous sur `http://172.16.0.2/fog/management`. Le tableau de bord affiche bien `172.16.0.2`.
9. Le nœud de stockage garde quant à lui l'ancienne adresse `172.20.10.3`, c'est pour ça que le tableau de bord l'indique comme indisponible. Nous le corrigerons plus bas, dans la partie [Nombre de clients simultanés](#maxClients).

> [!TIP]
> Pour être sûr de ne rien oublier, la commande `grep -rl "172.20.10.3" /etc /tftpboot` liste tous les fichiers qui contiennent encore l'ancienne adresse.

<details>
  <summary><strong>📸︲Adresse du serveur TFTP et Web dans FOG</strong></summary>
  <img src="captures/2026-12-13 13_18_14-Paramètres BROUILLARD _ FOG Project — Google Chrome.png"/>
</details>
<details>
  <summary><strong>📸︲Tableau de bord avec la nouvelle adresse IP</strong></summary>
  <img src="captures/2026-11-17 10_55_55-.png"/>

</details>

---

<a id="delaiMenu"></a>
## `⏱️` ︲ Délai d'affichage du menu FOG

> [!NOTE]
> Il nous est demandé de passer le délai d'affichage du menu FOG de `3` à `10` secondes, pour avoir le temps de choisir une option au démarrage d'un client.

1. Dans l'interface Web, allez dans `Configuration FOG` puis `iPXE Menu Configuration`.
2. Dans la partie `FOG Boot Settings`, repérez le paramètre `FOG_PXE_MENU_TIMEOUT`. Remplacez la valeur `3` par `10`.
3. Enregistrez la modification. Le message `iPXE config successfully stored!` s'affiche en haut à droite, la modification est bien prise en compte.

<details>
  <summary><strong>📸︲Paramètre FOG_PXE_MENU_TIMEOUT</strong></summary>
  <img src="captures/2026-12-07 15_38_51-iPXE Menu Configuration _ FOG Project — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Délai passé à 10 secondes</strong></summary>
  <img src="captures/2026-12-07 15_39_24-iPXE Menu Configuration _ FOG Project — Mozilla Firefox.png"/>
</details>

---

<a id="maxClients"></a>
## `👥` ︲ Nombre de clients simultanés

> [!NOTE]
> Par défaut, le serveur accepte `10` clients en même temps. Une salle comptant 18 postes, il faut augmenter cette valeur. Dans notre cas nous marquerons `54`, ce qui permet de déployer 3 salles en même temps (3 x 18).

1. Dans l'interface Web, allez dans `Storage Nodes` puis `Lister tous les nœuds de stockage`. Cliquez sur `DefaultMember`.
2. Dans le champ `Clients Storage Node Max`, remplacez `10` par `54`.
3. On en profite pour corriger le champ `Noeud de stockage IP`, qui est encore sur l'ancienne adresse `172.20.10.3`. Remplacez la par l'adresse de notre serveur `172.16.0.2`.
4. Cliquez sur `Mettre à jour`. Le message `Storage Node updated!` s'affiche et en haut de la page, `LES CLIENTS DE MAX` passe bien à `54`.
5. Retournez sur le `Tableau de bord` : la partie `Utilisation Noeud de stockage de disque` affiche bien l'espace libre du nœud `DefaultMember`, il est de nouveau disponible.
6. Fin de l'activité 3 : Faites un `point de contrôle` (snapshot) du serveur `SRV-FOG`, comme demandé à la fin de chaque activité.

> [!NOTE]
> Si vous enregistrez sans changer l'adresse IP, FOG affiche l'avertissement `The node did not answer on the network: 172.20.10.3`. C'est normal, le serveur n'a plus cette adresse.

<details>
  <summary><strong>📸︲Liste des nœuds de stockage</strong></summary>
  <img src="captures/2026-12-07 15_40_32-All Storagenodes _ FOG Project — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Nœud de stockage DefaultMember</strong></summary>
  <img src="captures/2026-12-07 15_41_24-modifier_ DefaultMember ID_ 1 _ FOG Project — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Nombre de clients passé à 54</strong></summary>
  <img src="captures/2026-12-07 15_41_41-modifier_ DefaultMember ID_ 1 — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Correction de l'adresse IP du nœud</strong></summary>
  <img src="captures/2026-12-08 12_35_00-.png"/>
</details>
<details>
  <summary><strong>📸︲Nœud de stockage de nouveau disponible sur le tableau de bord</strong></summary>
  <img src="captures/2026-12-13 12_18_04-Tableau de bord _ FOG Project — Google Chrome.png"/>
</details>

---

<a id="imagesGroupes"></a>
# `🗂️` ︲ Activité 4 : Organiser les images et les groupes

<a id="creationImage"></a>
## `🖼️` ︲ Création de l'image S126-master

1. Dans l'interface Web, allez dans `Images` puis `Créer une nouvelle image`.
2. Renseignez les champs :
   - **Nom de l'image :** `S126-master`
   - **Description de l'image :** `Image Windows 11 des postes de la salle 126`
   - **Chemin de l'image :** se remplit tout seul avec le nom de l'image (`/images/S126-master`)
   - **Image Storage Group :** `default - (1)`
   - **Image Operating System :** `Windows 11 - (10)`
   - **Type d'image :** `Single Disk - Resizable - (1)`
   - **Image Partition :** `Everything - (1)`
3. Laissez le reste par défaut et cliquez sur `Créer`. Le message `Image added!` s'affiche, l'image est bien créée.

<details>
  <summary><strong>📸︲Créer une nouvelle image</strong></summary>
  <img src="captures/2026-12-07 15_43_18-Créer une nouvelle image _ FOG Project — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Paramètres de l'image S126-master</strong></summary>
  <img src="captures/2026-12-07 15_43_59-Créer une nouvelle image _ FOG Project — Mozilla Firefox.png"/>
  <br>
  <img src="captures/2026-12-07 15_44_08-Créer une nouvelle image _ FOG Project — Mozilla Firefox.png"/>
</details>

---

<a id="creationGroupe"></a>
## `🏫` ︲ Création du groupe S126

1. Allez dans `Groupes` puis `Créer un nouveau groupe`.
2. Renseignez les champs :
   - **Nom de groupe :** `S126`
   - **Description du groupe :** `Postes clients de la salle 126`
3. Laissez le reste par défaut et cliquez sur `Créer`. Le message `Group added!` s'affiche, le groupe est bien créé.
4. Pour le retrouver, allez dans `Groupes` puis `Lister tous les groupes` et cliquez sur `S126`.

<details>
  <summary><strong>📸︲Créer un nouveau groupe</strong></summary>
  <img src="captures/2026-12-07 15_44_29-Créer un nouveau groupe _ FOG Project — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Paramètres du groupe S126</strong></summary>
  <img src="captures/2026-12-07 15_44_58-.png"/>
  <br>
  <img src="captures/2026-12-07 15_45_03-Créer un nouveau groupe _ FOG Project — Mozilla Firefox.png"/>
</details>
<details>
  <summary><strong>📸︲Groupe S126</strong></summary>
  <img src="captures/2026-12-08 08_12_50-modifier_ S126 ID_ 1 _ FOG Project — Mozilla Firefox.png"/>
</details>

---

<a id="affectationImage"></a>
## `🔗` ︲ Lien entre le groupe et l'image

> [!NOTE]
> L'image se définit directement depuis le groupe : le bouton `Mass edit` du groupe applique l'image choisie à toutes les machines membres du groupe en une seule fois. Lors d'un déploiement sur le groupe, chaque machine reçoit alors l'image `S126-master`.

1. Pour ajouter les machines au groupe, allez dans `Groupes` puis `Lister tous les groupes` et cliquez sur `S126`.
2. Cliquez sur `Associations` puis `Host Associations`.
3. Cochez les machines de la salle et validez.
4. Toujours dans `Host Associations`, dans le cadre `Mass Edit Member Hosts`, cliquez sur `Mass edit`.
   - Sur la ligne `image`, choisissez `Set on all` puis sélectionnez l'image `S126-master - (1)`.
   - Laissez les autres champs sur `No change` et cliquez sur `Mettre à jour`.
   - Le message `Mass Edit Success` s'affiche : toutes les machines du groupe ont bien l'image `S126-master`.

> [!CAUTION]
> Le `Mass edit` s'applique uniquement aux machines qui sont dans le groupe au moment où vous le faites. Une machine ajoutée au groupe plus tard ne prendra pas l'image automatiquement : il faudra refaire le `Mass edit` (ou lui donner l'image `S126-master` lors de son recensement, comme on le verra à l'activité 7).

5. Fin de l'activité 4 : Faites un `point de contrôle` (snapshot) du serveur `SRV-FOG`, comme demandé à la fin de chaque activité.

> [!NOTE]
> Pour le moment notre groupe a `0` membre, car aucune machine n'est encore recensée. Cette étape se fera donc après le recensement (Activité 5 et Activité 7).

<details>
  <summary><strong>📸︲Menu Associations du groupe</strong></summary>
  <img src="captures/2026-12-08 08_17_11-modifier_ S126 ID_ 1 _ FOG Project — Mozilla Firefox.png"/>
</details>

<details>
  <summary><strong>📸︲Association de l'image au groupe (Mass edit)</strong></summary>
  <img src="captures/2026-12-15 09_53_01-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
  <br>
  <img src="captures/2026-12-15 09_53_22-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
  <br>
  <img src="captures/2026-12-15 09_53_38-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
</details>

---

<a id="machineMaster"></a>
# `💻` ︲ Activité 5 : Préparer et recenser la machine master

<a id="personnalisation"></a>
## `🧩` ︲ Personnalisation de la machine master

> [!NOTE]
> La machine master est la machine de référence. C'est elle que nous allons capturer puis déployer sur les postes de la salle.

Il nous est demandé d'installer un des logiciels suivants : `FileZilla Client`, `LibreOffice`, `Visual Studio Code` ou `WinRAR`. Dans notre cas nous choisirons `Visual Studio Code`.

> [!NOTE]
> Pour télécharger le logiciel, la machine master a besoin d'Internet. Dans mon cas j'ai ajouté une 2ème carte réseau sur le `Commutateur Externe`, que je retirerai avant la capture.

1. Démarrez la machine Windows 11 qui servira de master et ouvrez `Microsoft Edge`.
2. Allez sur `code.visualstudio.com/download`.
3. Téléchargez la version **System Installer** `x64` (dans `Other builds` ou directement via `https://code.visualstudio.com/sha/download?build=stable&os=win32-x64`). Le fichier `VSCodeSetup-x64-1.150.0.exe` est téléchargé.

> [!IMPORTANT]
> Bien prendre le **System Installer** et non le `User Installer` proposé par défaut. Le `User Installer` installe VS Code dans le profil de l'utilisateur (`C:\Users\test\AppData\...`), donc uniquement pour ce compte. Après le Sysprep, le poste déployé crée un nouveau compte qui n'aurait pas le logiciel. Le `System Installer` installe dans `C:\Program Files`, pour tous les utilisateurs.

4. Lancez l'installeur et cliquez sur `Oui` sur la fenêtre du contrôle de compte d'utilisateur.
5. Cochez `Je comprends et j'accepte les termes du contrat de licence`, puis cliquez sur `Suivant`.
6. Vérifiez que le dossier de destination est bien `C:\Program Files\Microsoft VS Code`. Cliquez sur `Suivant`, puis encore `Suivant` pour le dossier du menu Démarrer.
7. Dans les tâches supplémentaires, je vous conseille de cocher `Créer une icône sur le Bureau`. Ça nous permettra de voir tout de suite si le logiciel est présent sur les postes déployés. Cliquez sur `Suivant`.
8. Pour `GitHub Copilot CLI`, choisissez `Don't add the copilot command`, nous n'en avons pas besoin. Cliquez sur `Suivant`.
9. Un récapitulatif s'affiche. Si tout vous semble ok, cliquez sur `Installer` et patientez.
10. Une fois l'installation terminée, laissez cochée `Exécuter Visual Studio Code` et cliquez sur `Terminer`. VS Code se lance (vous pouvez cliquer sur `Continue without Signing In`), le logiciel fonctionne bien.

<details>
  <summary><strong>📸︲Téléchargement de Visual Studio Code</strong></summary>
  <img src="captures/2026-12-13 12_25_29-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Contrat de licence et dossier de destination</strong></summary>
  <img src="captures/2026-12-13 12_30_44-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 12_30_56-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Tâches supplémentaires et récapitulatif</strong></summary>
  <img src="captures/2026-12-13 12_31_18-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 12_31_36-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Installation et fin de l'installation</strong></summary>
  <img src="captures/2026-12-13 12_32_10-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 12_33_06-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Visual Studio Code lancé sur la machine master</strong></summary>
  <img src="captures/2026-12-13 12_33_40-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="prerequis"></a>
## `📋` ︲ Pré-requis au recensement

> [!NOTE]
> Pour qu'une machine puisse être recensée par FOG, il faut :
> - qu'elle soit sur le même réseau privé que le serveur FOG
> - qu'elle démarre sur le réseau (`PXE`) en premier
> - que le `démarrage sécurisé` soit désactivé, car nous avons installé FOG en `http-only`
> - que le serveur FOG soit démarré

1. Éteignez la machine master. Les paramètres de démarrage ne peuvent pas être modifiés quand la VM est allumée.
2. Dans le `Gestionnaire Hyper-V`, faites un clic droit sur la VM puis `Paramètres...` (ou depuis la fenêtre de connexion de la VM : `Fichier` → `Paramètres...`).
3. Allez dans `Sécurité` et décochez `Activer le démarrage sécurisé`.
4. Allez dans `Microprogramme`, sélectionnez la `Carte réseau` branchée sur le commutateur `master` et cliquez sur `Monter` jusqu'à ce qu'elle soit en premier dans l'ordre de démarrage.
5. Si vous avez ajouté une 2ème carte réseau pour Internet (comme moi pour télécharger VS Code), sélectionnez-la et mettez `Commutateur virtuel` sur `Non connecté`. Comme ça la machine n'est plus que sur le réseau privé du serveur FOG.
6. Vérifiez que l'autre carte réseau est bien sur le commutateur `master`.
7. Cliquez sur `Appliquer` puis `OK`.

> [!TIP]
> Je vous conseille de mettre la carte en `Non connecté` plutôt que de cliquer sur `Retirer`. Comme ça, si vous avez besoin d'Internet plus tard, il suffit de la rebrancher.

<details>
  <summary><strong>📸︲Désactivation du démarrage sécurisé</strong></summary>
  <img src="captures/2026-12-13 12_52_34-Paramètres pour Windows 11 sur STBN-DELL5510.png"/>
</details>
<details>
  <summary><strong>📸︲Carte réseau en premier au démarrage</strong></summary>
  <img src="captures/2026-12-13 12_53_15-Paramètres pour Windows 11 sur STBN-DELL5510.png"/>
</details>
<details>
  <summary><strong>📸︲Cartes réseau de la machine master</strong></summary>
  <img src="captures/2026-12-13 12_53_40-Paramètres pour Windows 11 sur STBN-DELL5510.png"/>
  <br>
  <img src="captures/2026-12-13 12_53_53-Paramètres pour Windows 11 sur STBN-DELL5510.png"/>
</details>

---

<a id="recensement"></a>
## `📝` ︲ Recensement de la machine sur FOG

1. Démarrez la machine master. Elle démarre sur le réseau : elle reçoit une adresse du DHCP de FOG (`172.16.0.10` dans mon cas) puis le menu FOG s'affiche avec le message `Host is NOT registered!`.
2. Vous avez `10` secondes (comme nous l'avons réglé dans l'activité 3). Avec les flèches, sélectionnez `Perform Full Host Registration and Inventory` et appuyez sur `Entrée`.
3. FOG démarre son petit système Linux et lance l'enregistrement. Il n'y a rien à faire, patientez jusqu'à la première question.
4. Répondez aux questions :
   - `Enter hostname for this computer` : le nom de la machine. Dans mon cas j'ai marqué `MASTER`, nous le renommerons ensuite dans l'interface Web.
   - `Enter the image ID to associate with computer` : l'ID de l'image `S126-master`, dans notre cas `1` (vous pouvez afficher la liste avec `?`).
   - `Would you like to associate this host with groups?` : marquez `y`, puis l'ID du groupe `S126`, dans notre cas `1`. Ça ajoute directement la machine au groupe.
   - `snapins`, `product key`, `join a domain` : appuyez sur `Entrée` (non).
   - `primary user`, `other tag #1` et `#2` : laissez vide.
   - `Would you like to deploy image to this computer now?` : marquez `n`.
5. FOG fait l'inventaire du matériel de la machine (adresse MAC, processeur, disque...), puis la machine redémarre toute seule. Le menu FOG affiche maintenant `Host is registered as MASTER!`.
6. Dans l'interface Web, allez dans `hôtes` puis `Lister toutes les machines`. La machine apparaît bien dans la liste avec son adresse MAC, le groupe `S126` et l'image `S126-master`.

> [!CAUTION]
> A la dernière question, surtout ne pas répondre `y`. La machine déploierait l'image `S126-master`, qui est encore vide, et écraserait Windows sur la machine master.

> [!NOTE]
> Le petit système de FOG utilise un clavier `QWERTY`. Sur un clavier français, le `a` donne `q`, le `m` se trouve sur la touche `,` et les chiffres se tapent sans `Maj`. C'est pour ça que j'ai choisi un nom simple, puis que je l'ai renommé dans l'interface Web.

> [!NOTE]
> On ne lance pas la capture tout de suite, car il faut d'abord faire le Sysprep de la machine (Activité 6).

<details>
  <summary><strong>📸︲Menu FOG avant le recensement</strong></summary>
  <img src="captures/2026-12-13 13_10_12-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Questions du recensement</strong></summary>
  <img src="captures/2026-12-13 13_11_59-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 13_13_08-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 13_14_33-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Menu FOG après le recensement</strong></summary>
  <img src="captures/2026-12-13 13_15_06-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Machine recensée dans l'interface Web</strong></summary>
  <img src="captures/2026-12-13 13_15_22-All Hosts _ FOG Project — Google Chrome.png"/>
</details>

---

<a id="renommage"></a>
## `🏷️` ︲ Renommage de la machine sur FOG

1. Dans `hôtes` puis `Lister toutes les machines`, cliquez sur la machine recensée.
2. Dans l'onglet `Général`, modifiez le `Nom d'hôte`, dans notre cas `S126-MASTER`.
3. Vérifiez que `image hôte` est bien `S126-master - (1)`.
4. Cliquez sur `Mettre à jour`. Le message `Host updated!` s'affiche et le nom en haut de la page passe bien à `S126-MASTER`.
5. Dans `Groupes` puis `Lister tous les groupes`, le groupe `S126` a bien `1` membre.
6. Fin de l'activité 5 : Faites un `point de contrôle` (snapshot) du serveur `SRV-FOG`, comme demandé à la fin de chaque activité.

> [!NOTE]
> Le nom d'une machine Windows est limité à 15 caractères.

<details>
  <summary><strong>📸︲Renommage de l'hôte</strong></summary>
  <img src="captures/2026-12-13 13_15_42-modifier_ MASTER ID_ 1 _ FOG Project — Google Chrome.png"/>
  <br>
  <img src="captures/2026-12-13 13_15_52-modifier_ S126-MASTER ID_ 1 — Google Chrome.png"/>
</details>
<details>
  <summary><strong>📸︲Machine dans le groupe S126</strong></summary>
  <img src="captures/2026-12-13 13_16_08-All Groups _ FOG Project — Google Chrome.png"/>
</details>

---

<a id="sysprepCapture"></a>
# `📸` ︲ Activité 6 : Généraliser et capturer l'image master

<a id="sysprep"></a>
## `🧹` ︲ Sysprep de la machine master

> [!NOTE]
> Le **Sysprep** permet de généraliser Windows. Il supprime les informations propres à la machine (identifiant `SID`, nom, pilotes...). Sans ça, toutes les machines déployées auraient le même `SID`, ce qui pose problème sur un réseau et dans un domaine Active Directory.

> [!TIP]
> Avant de lancer le Sysprep, je vous conseille de faire un `point de contrôle` de la machine master. Si le Sysprep échoue ou si la capture se passe mal, vous pourrez revenir en arrière sans tout réinstaller.

1. Sur la machine master, ouvrez l'`Explorateur de fichiers` et allez dans `C:\Windows\System32\Sysprep`.
2. Lancez `sysprep.exe`.
3. Dans la fenêtre `Outil de préparation du système` :
   - Dans `Action de nettoyage du système`, choisissez `Entrer en mode OOBE (Out-of-Box Experience)`.
   - Cochez la case `Généraliser`.
   - Dans `Options d'extinction`, choisissez `Arrêter le système`.
4. Cliquez sur `OK`. Si tout se passe bien, le message `Sysprep est en cours d'exécution...` s'affiche. Il n'y a rien à faire, patientez, la machine s'éteint toute seule.

> [!CAUTION]
> Ne redémarrez pas la machine sur Windows après le Sysprep, sinon il faudra le refaire. Elle doit redémarrer directement sur le réseau pour la capture.

<details>
  <summary><strong>📸︲Outil de préparation du système</strong></summary>
  <img src="captures/2026-12-13 13_24_16-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Sysprep en cours d'exécution</strong></summary>
  <img src="captures/2026-12-13 14_21_18-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

Dans mon cas le Sysprep ne s'est pas lancé du premier coup, le message `Sysprep n'a pas pu valider votre installation de Windows` s'est affiché. Pour savoir pourquoi, il faut lire le fichier `setuperr.log` dans le dossier `C:\Windows\System32\Sysprep\Panther`. J'ai eu deux erreurs.

<details>
  <summary><strong>📸︲Erreur du Sysprep</strong></summary>
  <img src="captures/2026-12-13 13_24_32-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

**Erreur 1 : BitLocker**

Le journal indique `BitLocker is on for the OS volume`. Windows 11 active tout seul le chiffrement de l'appareil (dans `Chiffrement de lecteur BitLocker`, le lecteur `C:` est `en attente d'activation`), et le Sysprep refuse de généraliser un disque chiffré.

1. Ouvrez un `Terminal (administrateur)` (clic droit sur le menu `Démarrer`).
2. Marquez la commande suivante pour désactiver le chiffrement :
   ```powershell
   manage-bde -off c:
   ```
3. Le déchiffrement prend quelques minutes. Vous pouvez suivre l'avancement avec :
   ```powershell
   manage-bde -status c:
   ```
4. Attendez que `État de la conversion` affiche `Intégralement déchiffré` et `Pourcentage chiffré` `0,0%`.

<details>
  <summary><strong>📸︲Erreur BitLocker dans le journal</strong></summary>
  <img src="captures/2026-12-13 13_25_08-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 13_26_13-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Désactivation de BitLocker</strong></summary>
  <img src="captures/2026-12-13 14_07_49-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 14_11_37-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

**Erreur 2 : application installée pour un seul utilisateur**

Le journal indique `Package ... was installed for a user, but not provisioned for all users`. Une application du Microsoft Store a été installée (ou mise à jour) seulement pour l'utilisateur `test`, et le Sysprep ne sait pas la gérer. Dans mon cas c'était le pack de langue `Microsoft.LanguageExperiencePackfr-FR`, puis au deuxième essai `Microsoft.OneDrive.Photos`.

1. Dans le `Terminal (administrateur)`, supprimez l'application pour l'utilisateur, en mettant le nom indiqué dans le journal entre les `*` :
   ```powershell
   Remove-AppxPackage (Get-AppxPackage *LanguageExperience*)
   ```
2. Vérifiez qu'elle n'apparaît plus :
   ```powershell
   Get-AppxPackage -AllUsers *LanguageExperience*
   ```
3. Relancez le Sysprep. Si une autre application est bloquante, le journal donnera son nom, refaites la même chose avec ce nom.

> [!NOTE]
> Supprimer le pack de langue ne retire pas le français : la langue reste installée dans Windows (vérifiable avec `dism /online /get-intl`). Seule la copie installée pour l'utilisateur `test` est supprimée.

<details>
  <summary><strong>📸︲Erreur du pack de langue dans le journal</strong></summary>
  <img src="captures/2026-12-13 14_13_04-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Suppression de l'application</strong></summary>
  <img src="captures/2026-12-13 14_16_04-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="capture"></a>
## `📤` ︲ Capture de l'image master

1. Dans l'interface Web, allez dans `hôtes` puis `Lister toutes les machines` et cliquez sur `S126-MASTER`.
2. En haut à droite, cliquez sur `Capture`.
3. La fenêtre `Create a Capture task for host "S126-MASTER"?` s'affiche, cliquez sur `Créer`. Le message `Create tasking succeeded` s'affiche.
4. Dans `les tâches`, la tâche `Capture` de `S126-MASTER` apparaît dans les `Tâches actives`.
5. Démarrez la machine master. Elle démarre sur le réseau, et cette fois FOG voit qu'une tâche l'attend : il lance directement son petit système Linux, sans afficher le menu.
6. FOG vérifie le disque, réduit la partition Windows puis lance l'outil `Partclone`, qui copie le disque de la machine vers le serveur (`172.16.0.2:/images/dev/`). Il n'y a rien à faire, patientez, la durée dépend de la taille du disque. Vous pouvez aussi suivre l'avancement dans `les tâches` (colonne `Progress`).
7. A la fin, `Partclone` affiche `successfully cloned the device` et `Cloned successfully.`, puis la machine redémarre toute seule. Dans mon cas la capture a pris environ `7` minutes.
8. La machine redémarre ensuite sur Windows : éteignez-la (`Action` puis `Arrêter`). L'image est déjà sur le serveur, et il ne faut pas laisser la master passer l'écran d'accueil (OOBE).

> [!CAUTION]
> Si la machine démarre sur Windows au lieu du réseau, éteignez-la tout de suite (`Action` puis `Arrêter`) : le Sysprep serait perdu. Vérifiez dans `Microprogramme` que la carte réseau est bien en premier.

<details>
  <summary><strong>📸︲Création de la tâche de capture</strong></summary>
  <img src="captures/2026-12-13 14_22_39-modifier_ S126-MASTER ID_ 1 _ FOG Project — Google Chrome.png"/>
  <br>
  <img src="captures/2026-12-13 14_22_57-modifier_ S126-MASTER ID_ 1 _ FOG Project — Google Chrome.png"/>
</details>
<details>
  <summary><strong>📸︲Capture en cours</strong></summary>
  <img src="captures/2026-12-13 14_24_45-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 14_25_36-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 14_25_51-Gestion des tâches _ FOG Project — Google Chrome.png"/>
</details>
<details>
  <summary><strong>📸︲Fin de la capture</strong></summary>
  <img src="captures/2026-12-13 14_30_24-Windows 11 sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="verificationCapture"></a>
## `✅` ︲ Vérification de la capture

1. Dans l'interface Web, allez dans `les tâches`. La tâche de capture n'apparaît plus dans les `Tâches actives`.
2. Allez dans `Images` puis `Lister toutes les images`. L'image `S126-master` affiche maintenant une date dans la colonne `Captured`.
3. Sur le serveur, vous pouvez aussi vérifier que les fichiers de l'image sont bien là :
   ```bash
   ls -lh /images/S126-master
   du -sh /images/S126-master
   ```
   Dans mon cas l'image fait `16 Go` (le fichier `d1p3.img` est la partition Windows).
4. Fin de l'activité 6 : Faites un `point de contrôle` (snapshot) du serveur `SRV-FOG`, comme demandé à la fin de chaque activité.

> [!NOTE]
> Pendant la capture, l'image est d'abord envoyée dans `/images/dev/<adresse MAC>`, puis FOG la déplace dans `/images/S126-master` à la fin.

<details>
  <summary><strong>📸︲Tâche terminée</strong></summary>
  <img src="captures/2026-12-13 14_32_26-Gestion des tâches _ FOG Project — Google Chrome.png"/>
</details>
<details>
  <summary><strong>📸︲Image sur le serveur</strong></summary>
  <img src="captures/2026-12-13 14_32_33-All Images _ FOG Project — Google Chrome.png"/>
</details>

---

<a id="deploiement"></a>
# `🚀` ︲ Activité 7 : Déployer l'image en multicast

<a id="machineDestinataire"></a>
## `🖥️` ︲ Création de la machine de test

> [!NOTE]
> Le multicast permet d'envoyer l'image à toutes les machines du groupe en même temps, au lieu de les faire une par une. Le serveur n'envoie les données qu'une seule fois sur le réseau, peu importe le nombre de machines.

1. Dans le `Gestionnaire Hyper-V`, créez une nouvelle VM de `Génération 2`, dans mon cas `FOG - Client`, avec `4096 Mo` de mémoire et un disque de `80 Go`, sans système d'exploitation.
2. Mettez sa carte réseau sur le commutateur `master`, le même réseau privé que le serveur FOG.
3. Dans les `Paramètres` de la VM, comme pour la machine master (voir les [pré-requis](#prerequis)) :
   - `Sécurité` : décochez `Activer le démarrage sécurisé`.
   - `Microprogramme` : mettez la `Carte réseau` en premier.

> [!IMPORTANT]
> Le disque de la machine de destination doit être au moins aussi grand que la partition Windows de l'image, sinon FOG refuse de déployer. C'est pour ça que l'on met `80 Go`.

<details>
  <summary><strong>📸︲Paramètres de la VM de test</strong></summary>
  <img src="captures/2026-12-13 14_38_22-Paramètres pour FOG - Client sur STBN-DELL5510.png"/>
</details>

---

<a id="recensementClient"></a>
## `📝` ︲ Recensement et ajout au groupe S126

1. Démarrez la VM. Le menu FOG affiche `Host is NOT registered!`, sélectionnez `Perform Full Host Registration and Inventory`, comme nous l'avons vu [plus haut](#recensement).
2. Répondez aux questions :
   - `Enter hostname for this computer` : dans notre cas `S126-P01`.
   - `Enter the image ID` : `1` (`S126-master`).
   - `Would you like to associate this host with groups?` : `y`, puis `1` (`S126`).
   - Pour le reste appuyez sur `Entrée`, et à la dernière question `Would you like to deploy image to this computer now?` marquez `n`.
3. Le menu FOG affiche maintenant `Host is registered as S126-P01!`.

> [!TIP]
> Avec le clavier `QWERTY` de FOG, pour marquer `S126-P01` sur un clavier français : `Maj`+`S`, puis les touches `&` `é` `-` (pour `1` `2` `6`), la touche `)` (pour le `-`), `Maj`+`P`, puis `à` `&` (pour `0` `1`).

<details>
  <summary><strong>📸︲Recensement de la machine de test</strong></summary>
  <img src="captures/2026-12-13 14_39_24-FOG - Client sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 14_41_23-FOG - Client sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 14_42_11-FOG - Client sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

Il faut maintenant vérifier les membres du groupe `S126`. Dans mon cas la machine master était aussi dedans, car je l'avais ajoutée au groupe lors de son recensement.

4. Dans l'interface Web, allez dans `Groupes` puis `Lister tous les groupes` et cliquez sur `S126`.
5. Cliquez sur `Associations` puis `Host Associations`.
6. Sélectionnez `S126-MASTER`, cliquez sur `Remove selected` puis `Retirer`. Le message `Group updated!` s'affiche.
7. Rechargez la page : le groupe n'a plus que `1` membre, `S126-P01`.

> [!CAUTION]
> La machine master ne doit pas être dans le groupe de déploiement. Sinon la tâche multicast la prend aussi : le serveur attend qu'elle démarre (jusqu'à `10` minutes, réglage `FOG_UDPCAST_MAXWAIT`) et, si elle démarre, son Windows est écrasé.

<details>
  <summary><strong>📸︲Retrait de la machine master du groupe</strong></summary>
  <img src="captures/2026-12-13 14_42_44-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
  <br>
  <img src="captures/2026-12-13 14_42_50-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
</details>
<details>
  <summary><strong>📸︲Groupe S126 avec la machine de test</strong></summary>
  <img src="captures/2026-12-13 14_43_24-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
</details>

---

<a id="multicastServeur"></a>
## `📡` ︲ Lancement du déploiement multicast

> [!NOTE]
> Le déploiement se lance sur le **groupe** et non sur chaque machine : la tâche est créée pour toutes les machines du groupe `S126` en une seule fois. En haut à droite de la page du groupe, on trouve deux boutons :
> - `Deploy` : chaque machine du groupe reçoit l'image, mais le serveur l'envoie une fois par machine (unicast).
> - `Multi-Cast` : le serveur envoie l'image une seule fois pour toutes les machines en même temps. C'est ce que nous utiliserons, comme demandé dans cette activité.

1. Dans l'interface Web, allez dans `Groupes` puis `Lister tous les groupes` et cliquez sur `S126`.
2. En haut à droite, cliquez sur `Multi-Cast`.
3. La fenêtre `Create a Multi-Cast task for all 1 hosts in group "S126"?` s'affiche, cliquez sur `Créer`. Le message `Create tasking succeeded` s'affiche.
4. Dans `les tâches`, la tâche `Multi-Cast` de `S126-P01` apparaît avec le statut `Queued` (en attente des machines).

<details>
  <summary><strong>📸︲Boutons de déploiement du groupe S126</strong></summary>
  <img src="captures/2026-12-15 10_20_41-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
  <br>
  <img src="captures/2026-12-15 10_21_35-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
</details>
<details>
  <summary><strong>📸︲Création de la tâche multicast</strong></summary>
  <img src="captures/2026-12-13 14_43_33-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
  <br>
  <img src="captures/2026-12-13 14_43_45-modifier_ S126 ID_ 1 _ FOG Project — Google Chrome.png"/>
</details>
<details>
  <summary><strong>📸︲Tâche multicast en attente</strong></summary>
  <img src="captures/2026-12-13 14_43_59-Gestion des tâches _ FOG Project — Google Chrome.png"/>
</details>

---

<a id="multicastClient"></a>
## `💽` ︲ Déploiement sur le client

1. Redémarrez la VM `S126-P01` (`Action` puis `Réinitialiser`). Elle démarre sur le réseau, et comme une tâche l'attend, FOG lance directement son petit système Linux.
2. La machine rejoint la session multicast. Quand toutes les machines du groupe sont connectées, le serveur commence l'envoi : `Partclone` affiche `Starting to restore image (-) to device (/dev/sda3)`. Le `(-)` veut dire que l'image arrive du réseau et non d'un fichier.
3. Il n'y a rien à faire, patientez. Vous pouvez suivre l'avancement dans `les tâches` (statut `In-Progress` et colonne `Progress`).
4. A la fin, `Partclone` affiche `successfully restored the image (-) to the device`. Dans mon cas le déploiement a pris environ `11` minutes. La machine redémarre ensuite toute seule.
5. Windows termine sa préparation puis démarre sur l'expérience d'accueil (OOBE), grâce au Sysprep :
   - Région `France`, clavier `Français (Traditionnel, AZERTY)`, puis `Ignorer` pour la deuxième disposition.
   - La machine n'a pas Internet (réseau privé), cliquez sur `Je n'ai pas Internet`. Ça permet de créer un compte local.
   - Acceptez le contrat de licence, puis créez le compte local, dans mon cas `test`, avec son mot de passe et ses questions de sécurité.
   - Pour les paramètres de confidentialité, je vous conseille de tout mettre sur `Non` (et `Obligatoire uniquement` pour les données de diagnostic).

> [!NOTE]
> Une fois le transfert commencé, le journal du serveur indique `the session can no longer be joined` : une machine qui démarre en retard ne pourra plus rejoindre la session.

<details>
  <summary><strong>📸︲Déploiement en cours</strong></summary>
  <img src="captures/2026-12-13 14_45_24-FOG - Client sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-12-13 14_45_38-Gestion des tâches _ FOG Project — Google Chrome.png"/>
</details>
<details>
  <summary><strong>📸︲Fin du déploiement</strong></summary>
  <img src="captures/2026-12-13 14_56_23-FOG - Client sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Expérience d'accueil de Windows</strong></summary>
  <img src="captures/2026-12-13 15_02_08-FOG - Client sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="verificationDeploiement"></a>
## `✅` ︲ Vérification du déploiement

1. Une fois la session ouverte, le bureau s'affiche. L'icône `Visual Studio Code`, installée sur la machine master à l'activité 5, est bien présente.
2. Lancez `Visual Studio Code`. Il s'ouvre bien, et il est installé dans `C:\Program Files\Microsoft VS Code` (installation pour tous les utilisateurs, c'est pour ça qu'il est disponible pour le nouveau compte).
3. Dans l'interface Web, allez dans `Rapports` puis `Imaging Report` et cliquez sur l'onglet `Runs`. On retrouve la `Capture` de `S126-MASTER` et le `Multi-Cast` de `S126-P01`, tous les deux en `Complete`.
4. Fin de l'activité 7 : Faites un `point de contrôle` (snapshot) du serveur `SRV-FOG`, comme demandé à la fin de chaque activité.

> [!NOTE]
> Si le logiciel est présent, alors l'image a bien été capturée puis déployée par FOG. Pour équiper toute la salle, il suffit maintenant de recenser les autres machines dans le groupe `S126` et de relancer un `Multi-Cast` : elles recevront toutes l'image en même temps.

<details>
  <summary><strong>📸︲Bureau de la machine déployée</strong></summary>
  <img src="captures/2026-12-13 15_07_16-FOG - Client sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Logiciel présent sur la machine déployée</strong></summary>
  <img src="captures/2026-12-13 15_07_43-FOG - Client sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Historique des tâches dans FOG</strong></summary>
  <img src="captures/2026-12-13 15_08_20-Imaging Report _ FOG Project — Google Chrome.png"/>
</details>

---

**Esteban GUILLERMIN EGIDIO** | **BTS SIO SISR**
