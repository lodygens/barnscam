# Barnscam — Spécifications et parcours TP

Ce document est composé de trois chapitres : exigences **fonctionnelles**, détail **technique**, puis **séances** pas à pas.
---

# Partie I — Spécifications fonctionnelles

## I.1 But du projet


Ce projet permet construire un système de vidéosurveillance intelligent qui utilise l'IA pour détecter des intrusions dans un champ de vision.

Ce projet a un but pédagogique en permettant de découvrir, étape par étape, plusieurs domaines informatiques :

- Linux, l'OS open source pour gérer [le Rasberry Pi](https://www.raspberrypi.com)
- Le [réseau informatique](https://fr.wikipedia.org/wiki/Réseau_informatique) pour mettre en place un système à distance.
- La [vidéo numérique](https://fr.wikipedia.org/wiki/Vidéo), pour comprendre ce qu’est un [flux vidéo](https://fr.wikipedia.org/wiki/Streaming).
- Le langage [Python](https://www.w3schools.com/python/), pour écrire tes premiers scripts simples.
- L’[intelligence artificielle](https://fr.wikipedia.org/wiki/Intelligence_artificielle) embarquée, pour détecter automatiquement des objets ou des personnes.
- La [cybersécurité](https://www.w3schools.com/cybersecurity/index.php), pour sécuriser le système.

Le résultat de ce projet est un Raspberry Pi qui capture un flux vidéo, le traite localement avec une carte [IA Hailo-8](https://hailo.ai/products/ai-accelerators/hailo-8-ai-accelerator/), détecte la présence d'une personne, enregistre les images localement, les envoie par le réseau et émet une alerte en cas d'intrusion. La carte Hailo-8 sera montée sur une carte [M.2 Hat+](https://www.raspberrypi.com/products/m2-hat-plus/). L'alerte sera envoyé via un [bot telegram](https://core.telegram.org/bots) (et [aussi cette page](https://anthemcreation.com/intelligence-artificielle/creer-bot-telegram-guide-complet/)).

Chaque étape du projet propose les commandes à executer, les explications, et les vérifications nécessaires.

---

## I.2 Système cible (autonomie et périmètre)

## Présentation du projet

On veut construire un système de vidéosurveillance connecté qui doit pouvoir fonctionner de manière autonome :

- capture la vidéo localement ;
- analyse les images localement avec une IA ;
- enregistre les vidéos localement et les garde quelque jours ;
- envoie une alerte selon certain critères de détection de risque ;
- permet de consulter le flux vidéo à la demande.

L’idée principale est la suivante : il ne faut pas envoyer tout le flux vidéo en permanence à travers le réseau, surtout si on utilise une connexion mobile 4G/5G. On préfère traiter la vidéo sur place, dans le barns, puis transmettre seulement les informations utiles.

Exemple :

- rien ne bouge dans le barns → on ne stocke rien et on n’envoie rien ;
- un chat passe → on peut enregistrer, mais pas forcément alerter ;
- une personne entre → on enregistre et on envoie une alerte ;
- le propriétaire entre avec son téléphone → on pourra plus tard éviter l’alerte.


## I.3 Chaîne fonctionnelle de traitement

### 3.2 Chaîne de traitement vidéo

```text
Caméra
  ↓
Capture vidéo locale
      └───────┬──────────────────────┬─────────────────────┐
              │                      │                     │
    Analyse locale par IA     Enregistrement local     Flux vidéo 
              │                      │                à la demande
          Détection :             Accès à
      personne, voiture,        la demande
      animal, mouvement...
              │
         Décision :
        alerte ou pas ?
              │        
        ┌─────┼─────┐  
      Oui:         Non
    Message
```

## I.4 Traitement local, confidentialité et rôle du réseau

La détection est faite localement, pas dans le cloud. 
Cela a plusieurs avantages :

- moins de données envoyées sur Internet ;
- meilleure confidentialité.
- moins de dépendance à la qualité du réseau.

Et des inconvénients :

- respect RGPD ;
- gestion des sauvegardes ; 
- la sécurité doit être optimale.



**Principe retenu sur la liaison réseau :**

Le Raspberry Pi doit :

- enregistrer la vidéo localement ;
- analyser la vidéo localement, grâce à l'IA ;
- envoyer seulement les alertes éventuelles avec les images associés ;
- accès aux enregistrements à la demande ;
- accès au live à la demande.

## I.5 Conservation des enregistrements

Objectif pédagogique du TP : conserver environ **huit jours** de vidéo en **roulement** (les plus anciennes sont remplacées). Le dimensionnement en gigaoctets selon le débit est détaillé en **partie II** (bande passante et stockage).

## I.6 Choix d’architecture réseau (niveau besoin)

Trois options réalistes sont envisagées pour connecter le site « barns » : LAN, pont Wi‑Fi longue portée, routeur 4G/5G. Les schémas et compromis détaillés sont en **partie II**.

## I.7 Critères de réussite du projet

Le projet est réussi si :

1. Le Raspberry Pi démarre correctement.
2. Linux est installé et mis à jour.
3. La caméra Raspberry Pi prend une photo.
4. La carte Hailo-8 est visible avec `lspci`.
5. `hailortcli fw-control identify` reconnaît la carte.
6. Frigate démarre dans Docker.
7. Une caméra est visible dans Frigate.
8. Une personne peut être détectée.
9. Les vidéos sont enregistrées localement.
10. Le flux vidéo n'est transmis à distance que lorsque c'est nécessaire.
11. Une notification de test arrive sur **Telegram** lorsqu’une détection correspond aux filtres (bot **frigate-notify** configuré).

## I.8 Extensions possibles (piste d’évolution)

### Extension 1 — Reconnaître le propriétaire sans reconnaissance faciale

Avant de faire de la reconnaissance faciale, on peut utiliser un signal plus simple : la présence du téléphone du propriétaire.

Exemple :

```text
personne détectée
+ téléphone du propriétaire détecté
= pas d'alerte
```

Cela évite beaucoup de problèmes liés à la reconnaissance faciale.

### Extension 2 — Ajouter Home Assistant

Home Assistant permet de créer des scénarios :

- envoyer une notification sur téléphone ;
- allumer une lumière ;
- déclencher une sirène ;
- désactiver les alertes quand le propriétaire est présent.

### Extension 3 — Ajouter plusieurs caméras

Avec une Hailo-8, on peut envisager plusieurs flux vidéo, selon la résolution, le nombre d'images par seconde, et la complexité du modèle IA.

### Extension 4 — Écrire un script Python d'alerte

On peut écrire un programme Python qui reçoit un événement et affiche :

```text
Alerte : personne détectée dans le barns à 22:14
```

Puis, plus tard, ce script pourra envoyer un message Telegram, un e-mail ou une notification mobile.

---

## I.9 Résultat attendu du parcours

On a utilisé un vrai système Linux, branché du matériel, découvert le réseau, manipulé de la vidéo, installé un logiciel avec Docker, et utilisé une carte d'intelligence artificielle pour détecter des personnes.

C'est exactement ce que fait souvent l'informatique appliquée : relier du matériel, du logiciel, des données, du réseau et des règles métier pour résoudre un problème concret.

La prochaine étape sera de rendre le système plus intelligent, plus robuste et plus sécurisé.


---

# Partie II — Spécifications techniques

## II.1 Schéma général du système

### 3.1 Vue globale

Le système est composé d'un ordinateur *Raspberry Pi*, avec une carte [d'inférence](https://fr.wikipedia.org/wiki/Intelligence_artificielle#Logique) *Hailo8* et une caméra. Le système utilise une connexion réseau.

```text
Système de vidéo surveillance
├── Raspberry Pi 5
│   ├── caméra Raspberry Pi
│   ├── carte IA Hailo-8 via M.2 HAT+
│   ├── stockage local SSD ou carte microSD
│   ├── logiciel de capture vidéo
│   ├── détection d'objets/personnes
│   └── règles d'alerte
│
└── accès distant sécurisé
    ├── consultation du flux à la demande
    └── notifications en cas d'événement
```

La détection est faite localement, pas dans le cloud. 
Cela a plusieurs avantages :

- moins de données envoyées sur Internet ;
- meilleure confidentialité.
- moins de dépendance à la qualité du réseau.

Et des inconvénients :

- respect RGPD ;
- gestion des sauvegardes ; 
- la sécurité doit être optimale.

---

## II.2 Options réseau

Le système de surveillance est connecté.
On envisage trois options réalistes.

### 4.1 Option A — LAN

Le système est connecté à son propre provider Internet.

```text
Raspberry Pi → LAN → WAN → accès distant sécurisé
```

Avantages :
- simple à installer;
- excellents débit et stabilité réseau.

Inconvénients : dépend d'un forfait Internet spécifique.

### 4.2 Option B — Pont Wi-Fi longue portée

Un pont Wi-Fi longue portée utilise deux antennes directionnelles : une côté maison, une côté barns.

```text
Maison ))) liaison radio ((( Barns
```

Avantages :

- pas d'abonnement mobile ;
- peut fournir un bon débit ;
- connexion intégrée au réseau de la maison.

Inconvénients :

- il faut une ligne de vue dégagée ;
- les arbres peuvent gêner fortement le signal ;
- l'installation et l'alignement peuvent être complexes.

### 4.3 Option C — Routeur 4G/5G

Un routeur 4G/5G est installé avec sa carte carte SIM. Le Raspberry Pi est connecté au routeur en Ethernet ou en Wi-Fi local.

```text
Raspberry Pi → routeur 4G/5G → réseau mobile → accès distant sécurisé
```

Avantages : simple à installer.

Inconvénients :

- dépend d'un forfait mobile ;
- dépend de la couverture réseau ;
- le débit montant peut varier ;
- il faut éviter d'envoyer un flux vidéo en continu.

On commencera avec l'option A, pour developper; on passera à l'option C pour mettre le système en place.

---


## II.3 Matériel nécessaire et rôle des composants

### 5.1 Liste principale

Pour réaliser le projet, il faut :

- un Raspberry Pi 5 ;
- une alimentation officielle ou de bonne qualité ;
- une carte microSD de 32 Go minimum pour le système ;
- une caméra ; soit une Raspberry Pi, soit une webcam ;
- un Raspberry Pi M.2 HAT+ ;
- une carte IA Hailo-8 au format M.2 compatible ;
- un boîtier pour protéger le Raspberry Pi ;
- éventuellement un SSD USB ou NVMe pour le stockage vidéo ;
- un routeur 4G/5G avec carte SIM ;
- un câble Ethernet court entre le Raspberry Pi et le routeur ;
- un ordinateur personnel pour préparer l'installation ;
- un écran, clavier et souris pour la première configuration, ou une connexion SSH.

### 5.2 Pourquoi un Raspberry Pi ?

Le Raspberry Pi est un petit ordinateur peu coûteux, silencieux et peu consommateur d'énergie. Il peut faire tourner Linux, se connecter à une caméra, exécuter des programmes écrits en Python, Go etc., et communiquer avec des périphériques comme une carte IA.

Dans ce projet, il sert de cerveau local du système.

### 5.3 Pourquoi une carte Hailo-8 ?

La Hailo-8 est une carte d'accélération IA. Elle ne remplace pas le Raspberry Pi, mais elle accélère une tâche spécifique : l'inférence de modèles d'intelligence artificielle.

L'inférence signifie : prendre une image en entrée et demander à un modèle IA ce qu'il voit dans cette image.

Exemple :

```text
Image capturée → modèle IA → résultat : "personne détectée à 87 %"
```

Sans accélérateur, le processeur du Raspberry Pi peut être trop lent ou trop chargé. Avec la Hailo-8, la détection peut être beaucoup plus rapide et plus efficace.

On notera que l'IA donne toujours un indice de fiabilité; en effet, les IA sont des systèmes statistiques.

### 5.4 Pourquoi Frigate ?

[Frigate](https://frigate.video) est un logiciel de vidéosurveillance open source. Il sait :

- recevoir des flux vidéo ;
- détecter des objets ;
- utiliser des accélérateurs IA comme Hailo ou Coral ;
- enregistrer des événements ;
- gérer des zones de détection ;
- envoyer des notifications via d'autres outils ;
- fonctionner avec Home Assistant.

Dans ce projet, Frigate est le logiciel de vidéosurveillance intelligente.

---


## II.4 Bande passante vidéo

Une vidéo consomme beaucoup de données. C'est un point essentiel dans un système connecté en 4G/5G.

### 6.1 Débit vidéo typique

Le tableau suivant donne une approximation des débits nécessaires en fonction de la résolution vidéo:

| Résolution vidéo | Débit typique          |
|:-----------------|:-----------------------|
| 720p H.264       | 1 à 3 Mbit/s           |
| 1080p H.264      | 2 à 6 Mbit/s           |
| 2K / 4 MP H.264  | 4 à 10 Mbit/s          |
| 4K H.264         | 8 à 20 Mbit/s ou plus  |

Envoyer une vidéo 1080p à 4 Mbit/s en continu :

```text
4 Mbit/s = 0,5 Mo/s environ
0,5 Mo/s × 3600 = 1,8 Go par heure
1,8 Go × 24 = 43,2 Go par jour
43,2 Go × 30 = environ 1,3 To par mois
```

Donc, avec une connexion 5G, il est préférable de ne pas envoyer la vidéo en permanence.


### 6.2 Principe retenu

Le Raspberry Pi doit :

- enregistrer la vidéo localement ;
- analyser la vidéo localement, grâce à l'IA ;
- envoyer seulement les alertes éventuelles avec les images associés ;
- accès aux enregistrements à la demande ;
- accès au live à la demande.

---


## II.5 Espace disque pour la vidéo

On souhaite que le sytème garde huit jours glissants de vidéo. 
Il faut donc déterminer la quantité de stockage nécessaire; elle dépend du débit vidéo.

Formule simplifiée :

```text
- 1 Mbit/s = 0,125 Mo/s (rappel: 1 octet = 8 bits)
- un jour : 24 * 60 * 60 = 86 400s
- 0,125 Mo/s × 86 400 s = 10 800 Mo/jour
- 10 800 Mo = 10,8 Go 

Donc le stockage par jour en Go = débit en Mbit/s × 10,8 environ
```


Exemples :

| Débit vidéo | Stockage par jour | Stockage pour 8 jours |
|---:|---:|---:|
| 1 Mbit/s | environ 10,8 Go | environ 86 Go |
| 2 Mbit/s | environ 21,6 Go | environ 173 Go |
| 4 Mbit/s | environ 43,2 Go | environ 346 Go |
| 6 Mbit/s | environ 64,8 Go | environ 518 Go |
| 8 Mbit/s | environ 86,4 Go | environ 691 Go |

Conclusion pratique :

- la quantité de stockage nécessaire suggère d'utiliser un disque dur de type [*SSD*](https://fr.wikipedia.org/wiki/SSD) ;
- pour une caméra 1080p bien compressée, un SSD de 512 Go peut suffire pour environ 8 jours ;
- pour une meilleure marge, un SSD de 1 To est confortable ;
- il faut prévoir une gestion des enregistrements en boucle, c'est-à-dire supprimer automatiquement les anciennes vidéos, au fur et à mesure.

---


## II.6 Mini-glossaire

### Raspberry Pi

Petit ordinateur monocarte capable de faire tourner Linux.

### Linux

Système d'exploitation très utilisé sur les serveurs, les objets connectés et les systèmes embarqués.

### Terminal

Fenêtre dans laquelle on tape des commandes texte.

### SSH

Protocole permettant d'administrer une machine à distance de manière sécurisée.

### Caméra NoIR

Caméra sans filtre infrarouge, utile pour voir dans le noir avec un éclairage infrarouge.

### IA

Intelligence artificielle. Dans ce projet, elle sert à reconnaître des objets dans une image.

### Inférence

Utilisation d'un modèle IA déjà entraîné pour analyser de nouvelles données.

### Hailo-8

Accélérateur IA spécialisé dans l'inférence locale.

### Frigate

Logiciel open source de vidéosurveillance avec détection d'objets.

### Docker

Outil permettant de lancer des applications dans des conteneurs.

### Bande passante

Quantité de données pouvant être transmise par seconde sur un réseau.

### RTSP

Protocole souvent utilisé pour transporter un flux vidéo de caméra.

### VPN

Réseau privé virtuel permettant d'accéder à distance à une machine sans l'exposer directement sur Internet.


---

# Partie III — Séances (pas à pas)

Les titres **`## N. Séance …`** ci‑dessous reprennent la numérotation du **`README.md`** d’origine (sections 8 à 22).

## 8. Séance 1 — Installer le système d'exploitation du Raspberry Pi

> **NB** : cette séance est nécessaire pour installer un nouveau raspberry.

Installer Raspberry Pi OS sur une carte microSD et démarrer le Raspberry Pi.

On veut apprendre :

- ce qu'est un système d'exploitation ;
- ce qu'est Linux ;
- comment préparer une carte microSD ;
- comment démarrer un Raspberry Pi.


### Préliminaire 

On veut pouvoir se connecter au raspberry pi. Pour cela nous utiliserons [*Secure Shell (ssh)*](https://fr.wikipedia.org/wiki/Secure_Shell)
SSH (Secure Shell) est un protocole qui permet de se connecter à une machine distante de manière sécurisée.
Il chiffre les échanges, authentifie le serveur et le client, et permet d'utiliser une machine (ici, notre Raspberry Pi) à distance.

Pour se connecter au raspberry à distance avec *SSH*, il faut générer une paire de clé. La clé privée sera gardée cachée dans ton ordinateur et on copie la clé publique sur le raspberry.

Les commandes suivantes doivent être faites sur ton poste de travail (ton ordinateur).

1. Vérifier si une clé SSH existe déjà :

```bash
ls -la ~/.ssh
```

2. Créer une clé SSH (si tu n'en as pas encore) :

- Si le répertoire `.ssh` n'existe pas, il faut le créer

```bash
mkdir ~/.ssh
```

- Il faut protéger le répertoire `.ssh`

```bash
chmod 700 ~/.ssh
```

- Il faut générer une nouvelle paire de  clé SSH; ne mettons pas de *passphrase* pour cet exemple

```bash
cd ~/.ssh && ssh-keygen -t ed25519

# Voici l'output que tu dois voir
#
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/mboleg/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in id_ed25519
Your public key has been saved in id_ed25519.pub
The key fingerprint is:
SHA256:N5YbjdLBOmwQHKo1d2Z1pfb0pH/gYsnCcgmU2hpwsQw mboleg@mba-oleg.local
The key's randomart image is:
+--[ED25519 256]--+
|    E.+.  . ...  |
|     +.+ + . .   |
|    = * * o o . .|
|   o = X o * o + |
|  .   o S O . + .|
|       + B * o o |
|      . . * = . o|
|         o o .  .|
|                 |
+----[SHA256]-----+
```


3. Ajouter un alias pratique pour se connecter au Raspberry Pi :

Sur un réseau local (Wi‑Fi ou câble), les ordinateurs n’ont en général **pas de serveur DNS**.  
Pour s’annoncer et être visible sur un réseau local, il existe un système, le **DNS multicast** (**mDNS**, documenté dans la série de normes **[Zéro-configuration réseau](https://fr.wikipedia.org/wiki/Z%C3%A9ro-configuration_r%C3%A9seau)**). En IPv4 comme en IPv6, les appareils peuvent se faire connaître sur le LAN par des **multicast**, sans aucune configuration manuelle. Sous Raspberry Pi OS, ce rôle est en pratique rempli par le démon **`avahi-daemon`** (équivalent côté Apple du service **Bonjour**). Ainsi, depuis ton poste, le nom **`raspberrypi.local`** peut être **résolu automatiquement** vers l’adresse IP du Pi sur le même sous-réseau — tant que le pare-feu et le routeur laissent passer le trafic mDNS. Si **`raspberrypi.local`** ne répond pas (réseau d’établissement restrictif, isolation client Wi‑Fi, etc.), il faudra utiliser l’**adresse IP** affichée sur l’écran du Pi ou par le routeur à la place.

On peut donc créer un alias qui permettra de se connecter au raspberry, quelque soit son adresse IP.

```bash
echo "alias raspberry='ssh -Y raspberrypi.local'" >> ~/.zshrc
source ~/.zshrc
```

Ensuite, si quand le raspberry sera connecté au même Wifi que ton poste, tu pourras te connecter rapidement avec :

```bash
raspberry
```

### Étape 1 — Télécharger Raspberry Pi Imager

Sur ton ordinateur personnel, installe [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

Raspberry Pi Imager est l'outil officiel qui permet de créer un image de boot pour le Raspberry Pi sur une carte microSD.

### Étape 2 — Choisir le système

Dans Raspberry Pi Imager :

1. Choisis le modèle : Raspberry Pi 5.
2. Choisis l'OS : Raspberry Pi OS 64-bit.
3. Choisis le stockage : ta carte microSD.
4. Ouvre les options avancées.
5. Configure :
   - le nom d'utilisateur ;
   - pour plus de sécurité, on n'utilisera pas de mot de passe ; tu dois copier le contenu du fichier `~/.ssh/id_ed25519.pub` ;
   - le nom de machine, par exemple `barns-pi` ;
   - le Wi-Fi si nécessaire ;
   - SSH activé, si tu veux administrer le Pi à distance.

### Étape 3 — Écrire la carte microSD

Clique sur `Write` ou `Écrire`.

Attention : cela efface complètement la carte microSD.

### Étape 4 — Premier démarrage

Insère la carte microSD dans le Raspberry Pi, branche l'écran, le clavier, la souris et l'alimentation.

Attends le démarrage complet du système.

### Point de contrôle

Ouvre un terminal et tape :

```bash
uname -a
```

Cette commande affiche des informations sur le noyau Linux.

Puis :

```bash
cat /etc/os-release
```

Cette commande affiche la version du système installé.

---

## 9. Séance 2 — Premiers pas avec Linux

### Objectif

Apprendre les commandes Linux de base.

### Commandes essentielles

Afficher le dossier courant :

```bash
pwd
```

Lister les fichiers :

```bash
ls
```

Lister avec plus de détails :

```bash
ls -l
```

Changer de dossier :

```bash
cd Documents
```

Revenir au dossier personnel :

```bash
cd
```

Créer un dossier :

```bash
mkdir hello
```

Entrer dans le dossier :

```bash
cd hello
```

Créer un fichier texte :

```bash
echo "Bonjour Raspberry Pi" > hello.txt
```

Afficher le contenu :

```bash
cat hello.txt
```

### Question de compréhension

À ton avis, quelle est la différence entre :

```bash
ls
```

et :

```bash
ls -l
```

---

## 10. Séance 3 — Prendre en main le système à jour

### Objectif

Installer les mises à jour du système.

### Commandes

```bash
sudo apt update
sudo apt full-upgrade -y
```

Explication :

- `sudo` exécute une commande avec les droits administrateur ;
- `apt update` met à jour la liste des paquets disponibles ;
- `apt full-upgrade` installe les mises à jour ;

### Point de contrôle

Après redémarrage :

```bash
hostname
```

Tu devrais voir le nom de ta machine, que tu as choisi lors de l'étape 2;  par exemple :

```text
barns-pi
```

### Installer Git

Le logiciel [Git](https://fr.wikipedia.org/wiki/Git) est un service de gestion logicielle.

Nous allons l'utiliser pour gérer le projet.

Pour installer `git`sur le Raspberry Pi:

```
sudo apt update
sudo apt install git
```


### Récupérer ce dépôt

Tout le contenu utile au TP (**énoncé**, exemples **Frigate** sous `frigate/examples/`) est disponible dans le dépôt `Github` suivant : **[https://github.com/lodygens/barnscam](https://github.com/lodygens/barnscam)**. Pour l'installer, il faut le *cloner* comme suit:


```bash
git clone https://github.com/lodygens/barnscam.git
cd barnscam
```

Tu peux le cloner le même dépôt sur ton PC et sur le Raspberry Pi.


Cloner le repo depuis GitHub, installe les fichiers suivants:

| Chemin relatif | Rôle |
|:---------------|:-----|
| `README.md` | Énoncé du TP : objectifs, matériel, séances et commandes. |
| `frigate/examples/config-camera-csi.yml` | Configration *Frigate* pour la **caméra Raspberry Pi (CSI)**  |
| `frigate/examples/docker-compose.camera-csi.yml` | `docker-compose.yml` pour Frigate avec une **caméra Raspberry Pi (CSI)** . |
| `frigate/examples/config-camera-usb.yml` | Configration *Frigate* Idem pour une **webcam USB**. |
| `frigate/examples/docker-compose.camera-usb.yml` | `docker-compose.yml` pour Frigate avec une **webcam USB** . |
| `frigate/examples/frigate-notify.config.yml` | Configuration de **[frigate-notify](https://github.com/0x2142/frigate-notify)** (Telegram, **sans** secrets réels : à remplacer sur le Pi). |
| `frigate/examples/docker-compose.service-frigate-notify.yml` | Bloc **`services:`** à **fusionner** dans ton `docker-compose.yml` pour ajouter **frigate-notify** à côté de **Frigate**. |
| `frigate/examples/env.telegram.example` | Modèle de variables d’environnement pour jeton / **chat_id** (fichier vide de secrets ; à copier en `.env` local si tu relies Compose aux secrets). |

Les chemins sous `frigate/examples/` sont des **supports de cours** ; ils ne sont pas générés par Docker. Tu les récupères avec le dépôt, puis tu les **copies** dans **`~/frigate/`** sur le Pi (Frigate, puis **séance 13** pour Telegram) ou tu en adaptes le contenu localement.


---

## 11. Séance 4 — Installer la caméra Raspberry Pi

### Objectif

Brancher la caméra et vérifier qu'elle fonctionne.

### Étape 1 — Éteindre le Raspberry Pi

```bash
sudo shutdown now
```

Attends que le Raspberry Pi soit bien éteint, puis débranche l'alimentation.

### Étape 2 — Brancher la caméra

Branche la nappe caméra sur le connecteur caméra du Raspberry Pi 5.

Attention :

- ne force jamais la nappe ;
- vérifie le sens de branchement ;
- manipule la nappe avec soin.

### Étape 3 — Redémarrer

Rebranche l'alimentation.

### Étape 4 — Tester la caméra

Dans un terminal :

```bash
rpicam-hello
```

Si tu es connecté avec un écran, une prévisualisation doit apparaître.

Prendre une photo :

```bash
rpicam-still -o test.jpg
```

Lister le fichier :

```bash
ls -lh test.jpg
```

### Point de contrôle

Si `test.jpg` existe, la caméra fonctionne.

Tu peux afficher l'image depuis l'interface graphique ou la copier sur ton ordinateur.

---

## 12. Séance 5 — Installer le M.2 HAT+ et la Hailo-8

### Objectif

Installer physiquement la carte M.2 HAT+ et la carte Hailo-8.

### Étape 1 — Éteindre le Raspberry Pi

```bash
sudo shutdown now
```

Débranche ensuite l'alimentation.

### Étape 2 — Installer le M.2 HAT+

Le M.2 HAT+ permet de connecter un périphérique M.2 au Raspberry Pi 5 via le bus PCIe.

Installe le HAT en suivant la documentation du fabricant :

- vis de fixation ;
- nappe PCIe ;
- connecteur M.2 ;
- carte Hailo-8 fixée dans le slot M.2 ;
- attention à ne pas tordre la nappe.

### Étape 3 — Redémarrer

Rebranche l'alimentation.

---

## 13. Séance 6 — Vérifier que la Hailo-8 est reconnue

### Objectif

Vérifier que Linux voit la carte Hailo-8.

### Étape 1 — Installer l'outil `lspci`

```bash
sudo apt update
sudo apt install -y pciutils
```

### Étape 2 — Lister les périphériques PCIe

```bash
lspci
```

Cherche une ligne contenant `Hailo`.

Commande plus précise :

```bash
lspci -nn | grep -i hailo
```

Résultat attendu approximatif :

```text
Co-processor: Hailo Technologies Ltd. Hailo-8 AI Processor
```

### Étape 3 — Installer les paquets Hailo

```bash
sudo apt install -y dkms hailo-all
sudo reboot
```

### Étape 4 — Vérifier le driver

Après redémarrage :

```bash
lsmod | grep -i hailo
```

Puis :

```bash
ls -l /dev/hailo*
```

On espère voir un périphérique comme :

```text
/dev/hailo0
```

### Étape 5 — Identifier la carte avec HailoRT

```bash
hailortcli fw-control identify
```

Résultat attendu approximatif :

```text
Board Name: Hailo-8
Device Architecture: HAILO8
```

### Point de contrôle

La carte Hailo-8 est correctement reconnue si :

```text
lspci voit Hailo
+ /dev/hailo0 existe
+ hailortcli fw-control identify fonctionne
```

### Dépannage — pas de `/dev/hailo0`, message « Module hailo_pci not found »

Si après reboot **`ls -l /dev/hailo*`** ne montre rien et que :

```bash
sudo modprobe hailo_pci
```

répond par exemple **`FATAL: Module hailo_pci not found in directory /lib/modules/<ton-noyau>`**, alors **aucun pilote Hailo n’est installé pour ce noyau**. Les paquets **`hailort`** / **`hailofw`** (userspace + firmware) ne suffisent pas : il faut le **module noyau**, en pratique construit par **DKMS** pour la version exacte de `uname -r`.

**1. Vérifier que le module est bien absent et l’état des paquets**

```bash
find /lib/modules/$(uname -r) -name '*hailo*' 2>/dev/null
sudo dkms status
dpkg -l | grep -iE 'hailo|dkms'
```

**2. Si la commande `dkms` est introuvable** (`sudo: dkms: command not found`), DKMS n’est pas installé : sans lui, le paquet métier ne peut pas déposer **`hailo_pci.ko`**. Installer DKMS puis réinstaller le méta‑paquet Hailo :

```bash
sudo apt update
sudo apt install -y raspberrypi-kernel-headers dkms
sudo apt install --reinstall hailo-all
sudo reboot
```

Après reboot, contrôler : `sudo dkms status`, puis `find` comme ci‑dessus. Ensuite : `sudo modprobe hailo_pci` et **`ls -l /dev/hailo0`**.

**3. Si DKMS est là mais aucun paquet pilote ou build en erreur**, consulter les journaux DKMS sous **`/var/lib/dkms/`** (fichiers `make.log`). Un noyau **très récent** peut précéder une mise à jour des paquets Hailo sur le dépôt ; dans ce cas **`sudo apt full-upgrade`** puis reboot, ou en dernier recours aligner avec la doc [Frigate — Raspberry Pi / Hailo](https://docs.frigate.video/frigate/installation/#raspberry-pi-52).

**Note** : lors de l’installation du module, un avertissement du type **`modules_install: missing 'System.map' file. Skipping depmod`** peut apparaître ; tant que **`hailo_pci`** charge et **`/dev/hailo0`** existe, ce n’est pas forcément bloquant. Si vous cherchez le nom du paquet pilote sur votre image : `apt-cache search hailo | grep -i dkms` et **`apt show hailo-all`** (liste des dépendances).

### Test rapide : caméra, carte Hailo, détection d’objets

Les étapes de cette séance montrent que la **carte Hailo-8 et le firmware** répondent. Ce n’est **pas**, à elles seules, la preuve qu’un **modèle d’objets** tourne sur le flux vidéo.

**Caméra CSI (officielle Raspberry Pi)**

Voir la séance 4 « Installer la caméra Raspberry Pi » pour le branchement. Validation rapide sur le Pi après `rpicam-hello` :

```bash
rpicam-still -o test.jpg && ls -lh test.jpg
```

Si `test.jpg` existe et a une taille plausible, la capture fonctionne.

**Webcam USB (Video4Linux, `/dev/video*`)**

La webcam est vue comme un périphérique V4L2. Il faut repérer **quel** fichier `/dev/videoN` correspond à une **vraie capture vidéo** (certaines webcams exposent plusieurs entrées : métadonnées sur `video0`, flux sur `video1`, etc.). Procédure précise :

Étape **A** — Paquets utiles :

```bash
sudo apt update
sudo apt install -y ffmpeg v4l-utils
```

Étape **B** — Brancher la webcam **avant** de lancer ces commandes, puis lister les périphériques :

```bash
v4l2-ctl --list-devices
```

Repère la ligne avec le nom commercial de ta webcam ; en dessous, note **tous** les `/dev/videoN` listés pour ce matériel. Ce sont tes candidats (souvent `video0` seul ou `video0` + `video1`).

Étape **C** — Pour **chaque** candidat pertinent (typiquement `video0`, puis si besoin `video1`), regarde si le flux est utilisable :

```bash
v4l2-ctl --device=/dev/video0 --all
```

(Optionnel : formats supportés :)

```bash
v4l2-ctl --device=/dev/video0 --list-formats-ext
```

Étape **D** — Enregistrer **une image fixe** avec `ffmpeg` (remplace `video0` par le bon numéro si besoin). Commence avec la ligne simple :

```bash
ffmpeg -hide_banner -y -f v4l2 -i /dev/video0 -frames:v 1 test_usb.jpg
```

S’il y a une erreur (format résolution inexploitable, fichier vide ou erreur ffmpeg), utilise les indications de l’étape C. Exemple très courant si la webcam préfère du MJPEG en 1280×720 :

```bash
ffmpeg -hide_banner -y -f v4l2 \
  -input_format mjpeg \
  -video_size 1280x720 \
  -i /dev/video0 \
  -frames:v 1 test_usb.jpg
```

Adapte `1280x720` et `mjpeg` aux lignes données par `--list-formats-ext` pour **ton** périphérique.

Étape **E** — Vérifier le fichier :

```bash
ls -lh test_usb.jpg
```

Un fichier présent avec une taille non nulle (souvent des dizaines ou centaines de kio selon la scène) indique une capture correcte depuis ce `/dev/videoN`.

Étape **F** — Si « Permission denied » sur `/dev/video*` :

```bash
groups
```

L’utilisateur qui lance ffmpeg doit faire partie du groupe `video`. Sinon :

```bash
sudo usermod -aG video "$USER"
```

 puis **déconnexion / nouvelle session SSH** (ou reboot) avant de réessayer.

*(Afficher une vidéo « en live » avec `ffplay` sur une fenêtre nécessite un écran ou un environnement graphique ; depuis un PC en SSH sans bureau, **`test_usb.jpg` + copie avec `scp` reste la méthode la plus simple** pour voir une image comme sur la CSI.)*


---

## 14. Séance 7 — Comprendre la détection d'objets

### Objectif

Comprendre ce que fait l'intelligence artificielle dans ce projet.

Une IA de détection d'objets prend une image et renvoie une liste d'objets détectés.

Exemple :

```text
Entrée : image de la caméra
Sortie :
- person, confiance 0.91, position x/y
- bicycle, confiance 0.73, position x/y
```

La confiance est un nombre entre 0 et 1.

- 0,20 signifie : le modèle n'est pas très sûr ;
- 0,90 signifie : le modèle est très sûr.

Dans notre système, on pourra créer une règle :

```text
Si une personne est détectée avec une confiance supérieure à 0,75,
alors enregistrer l'événement et envoyer une alerte.
```

---

## 15. Séance 8 — Installer Docker

### Objectif

Installer Docker pour lancer Frigate proprement.

Docker permet d'exécuter des logiciels dans des conteneurs. Un conteneur est une sorte de mini-environnement isolé qui contient une application et ses dépendances.

### Installation

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
sudo reboot
```

Après redémarrage :

```bash
docker --version
```

Tester Docker :

```bash
docker run hello-world
```

### Point de contrôle

Si le message `Hello from Docker!` apparaît, Docker fonctionne.

---

## 16. Séance 9 — Préparer Frigate

### Objectif

Préparer les dossiers de configuration de Frigate.

### Où exécuter cette séance

Cette séance doit être réalisée **sur le Raspberry Pi** (SSH ou terminal connecté au Pi).

**Pourquoi** : Docker, la caméra (CSI ou USB via `/dev/video*`) et l’accès matériel (ex. **`/dev/hailo0`**) sont là. Les commandes suivantes (**`mkdir`**, **`cp`**, **`docker compose`**) ont donc la même vocation : être lancées **sur le Pi**, pas depuis ton portable seul sans déploiement sur la machine qui hébergera Frigate.

Les exemples du TP supposent que les fichiers `frigate/examples/` existent **sur ce Pi**. Si tu n’as cloné le dépôt que sur ton **ordinateur personnel**, transfère‑les :

| Méthode | Idée |
|:--------|:-----|
| **`git clone` sur le Pi** | Depuis une session SSH sur le Pi : `git clone https://github.com/lodygens/barnscam.git ~/barnscam` puis les `cp … ~/barnscam/frigate/examples/…` ci‑dessous (tu peux choisir un autre dossier cible : adapte les chemins dans les `cp`). |
| **`scp` depuis ton poste vers le Pi** | Exemple (depuis le Mac, remplace utilisateur `@` hôte Pi) : `scp frigate/examples/config-camera-csi.yml frigate/examples/docker-compose.camera-csi.yml pi@raspberrypi.local:~/` puis déplace‑les où il faut, ou bien `scp -r frigate/examples pi@raspberrypi.local:~/`. |
| **Clé USB / autre** | Copier le dossier `frigate/examples` sur le Pi, puis ajuster les chemins dans les `cp` pour pointer vers cet emplacement. |

Tu pourras alors utiliser le chemin `~/barnscam/frigate/examples/…` après un clone **`~/barnscam`** sur le Pi, ou tous chemins relatifs à l’endroit où tu as déposé les fichiers.

### Créer les dossiers

```bash
mkdir -p ~/frigate/config
mkdir -p ~/frigate/storage
cd ~/frigate
```

Configuration et **Docker Compose** exhaustifs par type de caméra (fichiers sans commentaires, prêts à copier) dans **`frigate/examples/`** :

| Fichier | Rôle |
|:--------|:-----|
| `config-camera-csi.yml` | `config.yml` pour **caméra CSI** officielle : **go2rtc** + **`rpicam-vid`** (1280×720 H.264, 15 ips), détecteur **Hailo** et sections MQTT, FFmpeg, Birdseye, enregistrements, instantanés, télémétrie, journalisation et caméra **`  `**. |
| `docker-compose.camera-csi.yml` | **Compose** : image **stable**, **`privileged`**, **`/dev/hailo0`**, ports **5000**, **8554**, **8555**, **1984** (interface **go2rtc**). |
| `config-camera-usb.yml` | `config.yml` pour **webcam USB** : **go2rtc** avec **`ffmpeg:device?video=0&video_size=1024x576#video=h264`**, détection **1024×576**, même périmètre fonctionnel global que pour la CSI. |
| `docker-compose.camera-usb.yml` | Identique au CSI **avec** exposition de **`/dev/video0`** et **`/dev/video1`** dans le conteneur. |

Déploiement type (**sur le Raspberry Pi**, caméra CSI ; remplace le chemin **`~/barnscam`** si ton clone ou tes fichiers copiés sont ailleurs) :

```bash
# créer les répertoires
mkdir -p ~/frigate/config ~/frigate/storage
# copier les fichiers
cp ~/barnscam/frigate/examples/config-camera-csi.yml ~/frigate/config/config.yml
cp ~/barnscam/frigate/examples/docker-compose.camera-csi.yml ~/frigate/docker-compose.yml
# démarrer frigate dan un container; le 1er démarrage est un peu long car il faut télécharger une image Docker de 1,5Gb 
cd ~/frigate && docker compose up -d
```

Pour une **webcam USB**, copie à la place **`config-camera-usb.yml`** et **`docker-compose.camera-usb.yml`** sous les mêmes noms cibles **`config.yml`** et **`docker-compose.yml`**.

### Fichier de configuration

Dans les fichiers de configuration, il faut bien faire attention que le même identifiant **`barns`** désigne deux choses différentes mais qui **doivent porter exactement le même nom** : le **nom de la caméra dans `cameras.barns`**, **et**, dans l’URL `rtsp://127.0.0.1:8554/barns`, la **entrée créée sous `go2rtc.streams.barns`**.

Le port **8554** est celui où **go2rtc** publie ses flux lorsqu’il est **intégré à l’image Frigate** standard (avec **Docker Compose** du projet). Une autre version ou un compose personnalisé peut utiliser un autre mapping ; il faut alors **garder les URLs cohérentes**.

L’installation Frigate officielle prévoit d’ailleurs **`go2rtc`** pour fabriquer un [*RTSP*](https://fr.wikipedia.org/wiki/Real_Time_Streaming_Protocol) lisible ensuite par le bloc **`cameras.…​.ffmpeg.inputs`**. Référence utile : « [USB Cameras](https://docs.frigate.video/configuration/camera_specific/#usb-cameras-aka-webcams) » et « [Configuring go2rtc](https://docs.frigate.video/guides/configuring_go2rtc/) ».

#### Cas A — Caméra officielle Raspberry Pi (connecteur CSI, nappe caméra)

1. Sur le système « bare metal » (sans conteneur), la caméra doit déjà passer le test : **`rpicam-still`** (séance 4).
2. **go2rtc** lit le flux avec la chaîne officielle **`rpicam-vid`** (logiciel **`rpicam-apps`**, anciennement *libcamera*), et le republie en RTSP sur le même hôte où tourne Frigate.
3. Exemple : même structure que ci‑dessus, mais en **ajoutant** la section suivante **`go2rtc`** (et en conservant **`path: rtsp://127.0.0.1:8554/barns`**) :

```yaml
go2rtc:
  streams:
    barns:
      - exec:rpicam-vid -n -t 0 --codec h264 --inline --width 1280 --height 720 --framerate 15 -o -
```

Sens des options fréquentes : **`-t 0`** = flux continu ; **`--codec h264`** = sortie exploitée aisément par Frigate ; **`-n`** = pas de prévisualisation locale (adapté sans écran) ; **`--inline`** aide souvent ffmpeg à suivre les images clés. **Résolution et FPS** : adapte‑les selon la charge CPU et ton modèle (tu peux commencer avec des valeurs plus modestes tant que tu valides le démarrage).

Sur certains setups (pilotes, firmware, modèle de Pi), une ligne **`exec`** peut nécessiter d’autres réglages (FPS, autres options **`rpicam-vid`**). Si le flux refuse de démarrer, vérifie d’abord que **`rpicam-vid -t 2000 -o test.h264`** (test court hors Frigate) produit bien une vidéo.

Pour le **Docker Compose** : comme pour la webcam, les conteneurs doivent **voir le matériel caméra**. En pratique on utilise **`privileged: true`** (déjà proposé plus loin dans le TP pour Frigate/Hailo) et, si nécessaire, le passage des **`/dev/video*`** exposés par la pile caméra CSI sur cette machine (`libcamera`/V4L2). Les versions et images Frigate peuvent varier : en cas de doute, suis les notes officielles *Home Assistant OS* / Raspberry Pi correspondant à ta version.

Accélération matérielle côté Frigate : pour un Raspberry Pi 64 bits avec flux H 264, la doc préconise souvent **`hwaccel_args: preset-rpi-64-h264`** dans **`cameras.<nom>.ffmpeg`** ; vérifie la rubrique hardware acceleration vidéo de ta version Frigate ([FFmpeg presets](https://docs.frigate.video/configuration/ffmpeg_presets)).

#### Cas B — Webcam USB (`/dev/videoN`)

Une webcam USB ne parle pas **RTSP** toute seule : il faut qu’une couche (**go2rtc** recommandé par Frigate) lise **`/dev/video*`** et republie en RTSP ; alors le bloc `path: rtsp://127.0.0.1:8554/…​` comme dans l’exemple minimal ci‑dessus est cohérent.

Préparation (hors Docker, depuis un shell sur le Pi) :

1. **`v4l-utils`** : liste des périphériques : `v4l2-ctl --list-devices` ; identifier le **`/dev/videoN`** utilisé pour la capture (Cf séance 6 : parfois `video0` n’est pas le bon flux, mais `video1`).
2. Formats : exemple Frigate officiel :  
   **`ffmpeg -f v4l2 -list_formats all -i /dev/video0`** (remplace **`0`** par ton indice **`N`**). Note une **taille et un format supportés**, par exemple 1024×576 (Cf séance 6).

Dans **`config.yml`**, ajouter par exemple :

```yaml
go2rtc:
  streams:
    barns:
      - "ffmpeg:device?video=0&video_size=1024x576#video=h264"
```

Corrige **`video=`** : **`0`** = **`/dev/video0`**, **`1`** = **`/dev/video1`**, etc. Adapte **`video_size=WxH`** à ce qui ressort de la commande `list_formats`.

Le bloc **`cameras.barns.ffmpeg`** reste alors celui du **premier exemple** du TP (flux **`detect` + `record`**) ; pour la source résultant du **restream**, la doc conseille **`input_args: preset-rtsp-restream`** sur le **`path` RTSP** vers go2rtc :

```yaml
cameras:
  barns:
    enabled: true
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/barns
          input_args: preset-rtsp-restream
          roles:
            - detect
            - record
      # À étudier sur Pi : preset-rpi-64-h264 quand tu consommes du H.264 depuis go2rtc
```

Frigate conseille aussi (documentation USB) de mettre **`detect.enabled: false`** sur la caméra **tant que le flux vidéo n’est pas fiable**, puis réactiver quand **`http://<ip-du-pi>:5000`** montre bien l’aperçu (et **`go2rtc`**, selon déploiement, **`:1984`** pour inspector le flux interne — voir leur guide). La checklist complète (**`detectors:`**, rôles **`detect`**, **`objects.track`**) est décrite sous **« Activer et vérifier la détection »** (séance 11).

Avec Docker : le conteneur doit voir le bon **`/dev/videoN`** (en pratique **`privileged: true`** comme dans cet atelier, et souvent un montage explicite du type **`/dev/video0:/dev/video0`** pour chaque nœud utile). Si le flux reste vide après couplage, repasse par une capture **`ffmpeg`** ou une image fixe **hors Frigate** (séance 6).

---

## 17. Séance 10 — Ajouter le détecteur Hailo dans Frigate

### Objectif

Configurer Frigate pour utiliser la Hailo-8 au lieu du processeur du Raspberry Pi.

Dans `config.yml`, on ajoute une section `detectors`.

Exemple :

```yaml
detectors:
  hailo8:
    type: hailo8l
    device: PCIe
```

Le nom de clé `hailo8` est libre ; la valeur **`type: hailo8l`** est celle que Frigate attend pour le détecteur Hailo sur Pi (les versions récentes n’acceptent plus `hailo8` comme type).

Frigate pourra alors utiliser la Hailo-8 pour accélérer la détection d'objets.

### Point important

La configuration exacte peut dépendre de la version de Frigate, de Raspberry Pi OS et du driver Hailo installé. Si Frigate indique que le détecteur CPU est utilisé, cela signifie que Hailo n'est pas encore correctement pris en compte.

Message à éviter :

```text
CPU detectors are not recommended
```

Cela veut dire que Frigate n'utilise pas encore l'accélérateur IA.

### Si les logs affichent `HAILO_INVALID_DRIVER_VERSION` (erreur 76)

Cela signifie que la **version du pilote Hailo sur le Raspberry Pi** (noyau / paquets `hailo-*`) et la **version de `libhailort` embarquée dans l’image Docker Frigate** ne sont **pas compatibles** entre elles : ce n’est pas un problème de `config.yml`, mais d’**alignement des versions**.

Pistes courantes :

1. **Mettre à jour l’hôte puis redémarrer** (souvent suffisant après un décalage apt / image) : `sudo apt update && sudo apt full-upgrade`, puis `sudo reboot`. Vérifier ensuite `hailortcli fw-control identify` (séance 6).
2. **Mettre à jour l’image Frigate** (`docker compose pull` puis recréation du conteneur) pour rapprocher `libhailort` côté conteneur de celle attendue par ton noyau.
3. Sur **Raspberry Pi OS Bookworm**, la doc Frigate rappelle qu’il faut le **pilote Hailo correct** (et parfois **désactiver** l’ancien pilote noyau intégré) : voir [Installation — Raspberry Pi / Hailo](https://docs.frigate.video/frigate/installation/#raspberry-pi-52). Sur **Trixie**, le pilote passe plutôt par DKMS sans le même conflit.

Tant que l’erreur 76 subsiste, le processus détecteur plante ; le *watchdog* Frigate peut alors arrêter tout le service (« Detection appears to have stopped »).

---

## 18. Séance 11 — Lancer Frigate avec Docker Compose

### Objectif

Lancer Frigate comme service.

Créer le fichier :

```bash
nano ~/frigate/docker-compose.yml
```

Exemple de départ :

```yaml
services:
  frigate:
    container_name: frigate
    image: ghcr.io/blakeblackshear/frigate:stable
    restart: unless-stopped
    privileged: true
    shm_size: "256mb"
    volumes:
      - ./config:/config
      - ./storage:/media/frigate
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "5000:5000"
      - "8554:8554"
      - "8555:8555/tcp"
      - "8555:8555/udp"
    devices:
      - /dev/hailo0
```

Comme dans la [doc Frigate (Raspberry Pi / Hailo)](https://docs.frigate.video/frigate/installation/#raspberry-pi-52), la ligne **`devices: - /dev/hailo0`** suffit : c’est la forme courte (équivalente à **`/dev/hailo0:/dev/hailo0`** quand le chemin est le même dans le conteneur). Pour une webcam USB, ajoute aussi les lignes **`/dev/videoN`** nécessaires (voir l’exemple **`frigate/examples/docker-compose.camera-usb.yml`**).

Lancer Frigate :

```bash
cd ~/frigate
docker compose up -d
```

Voir les logs :

```bash
docker logs -f frigate
```

#### Messages usuels au démarrage

Certaines lignes au boot sont **sans gravité** si elles disparaissent et que l’interface répond :

| Observation | Lecture |
|----------------|--------|
| **`connect() failed (111: Connection refused)`** vers **`http://127.0.0.1:5001/auth`**, erreur **`502`** sur **`/api/version`** | **NGINX** interroge l’API Frigate **avant** qu’elle écoute — fenêtre très courte après le démarrage. À surveiller seulement si des **502 répètés** une fois **`FastAPI started`** affiché. |
| **`./run.user: … /tmp/cache/homekit_config.json: No such file`** puis *Failed to convert HomeKit config* | Une étape startup touche **`/tmp/cache`** avant que Frigate le crée ; sans **HomeKit**, tu peux **ignorer**. |
| **`The current SHM size of … is too small`** | Augmente **`shm_size`** dans **`docker-compose.yml`** (voir l’exemple ci‑dessus avec **`256mb`**) puis **`docker compose up -d`** pour **recréer** le conteneur. |

#### Mémoire partagée Docker (`shm_size`)

Frigate partage les images caméra dans la **mémoire partagée** du conteneur. Une valeur trop basse (souvent **128 MB**) déclenche l’avertissement ci‑dessus — l’atelier utilise **`shm_size: "256mb"`** dans les exemples Compose ; augmente encore si plusieurs caméras ou résolutions élevées.

### Point de contrôle

Depuis un navigateur sur le même réseau, ouvrir :

```text
http://adresse-ip-du-raspberry-pi:5000
```

Pour trouver l'adresse IP du Raspberry Pi :

```bash
hostname -I
```

### Activer et vérifier la détection

Il **n’y a pas** de bouton « Démarrer la détection » : elle tourne dès que **`config.yml`** est cohérent et que le conteneur a rechargé la config.

1. **`detectors:`** au moins un détecteur (ex. **`hailo8l`** / **`device: PCIe`** — séance 10). Sans détecteur valide, Frigate ne peut pas analyser les images.
2. **`cameras.<nom>.ffmpeg.inputs`** : **`roles`** incluant **`detect`** (souvent avec **`path: rtsp://127.0.0.1:8554/…`** et **`preset-rtsp-restream`**).
3. **`cameras.<nom>.detect.enabled: true`** — pendant le réglage du flux, la doc conseille **`false`** tant que **`http://<ip-du-pi>:5000`** n’affiche pas une image stable, puis **`true`**.
4. **`cameras.<nom>.objects.track`** : liste des classes (ex. **`person`**, **`car`**, …), comme dans **`frigate/examples/config-camera-*.yml`**.
5. **`snapshots.bounding_box: true`** au niveau global **`snapshots:`** et sous **`cameras.<nom>.snapshots:`** — les **instantanés** enregistrés sur disque ont alors un **rectangle** autour de chaque objet détecté (personne, animal, véhicule, etc., selon les classes suivies). C’est déjà le cas dans **`frigate/examples/config-camera-*.yml`**.

Après modification : **`docker compose restart frigate`** depuis **`~/frigate`**.

**Vérifications** : UI caméra (événements, boîtes englobantes), onglet **System** pour la charge détecteur et les FPS.

### Boîtes rectangulaires (personnes, animaux, objets)

- **Instantanés sur disque** (`/media/frigate/…`, clichés liés aux événements) : avec **`bounding_box: true`**, Frigate **dessine le rectangle** sur le fichier image. Dans les exemples **`frigate/examples/config-camera-*.yml`**, **`clean_copy`** est à **`false`** pour ne conserver **que** la version **avec** cadres (évite une seconde image sans rectangle). Si tu as besoin d’images « propres » sans cadre pour autre chose, repasse **`clean_copy: true`**.
- **Interface web** (onglets **Review** / **Events**, lecture d’un clip) : les rectangles s’affichent en **superposition** dans le navigateur sur la vue analysée.
- **Fichiers d’enregistrement continu** (`record`) : le flux enregistré est en général **sans** rectangles « brûlés » dans la vidéo (pour limiter la charge CPU) ; les cadres se voient surtout **dans l’UI** ou sur les **snapshots**.
- **Vue Live** : selon ta version de Frigate, active l’affichage des **régions / debug** depuis l’interface (souvent via les réglages de la vue caméra ou l’espace **Debug** / mouvement) pour visualiser mouvement et détections en direct — voir la doc officielle *Live view*.

---

## 19. Séance 12 — Définir des règles d'alarme

### Objectif

Comprendre comment transformer une détection en alerte utile.

Une bonne alarme n'est pas simplement :

```text
mouvement détecté → alerte
```

Cela génère trop de fausses alertes.

On préfère :

```text
personne détectée dans une zone importante → alerte
```

Exemple de logique :

```text
Si objet = person
Et confiance > 0,75
Et zone = entrée du barns
Alors créer une alerte
```

### Zones de détection

On peut définir des zones dans l'image :

- porte du barns ;
- zone voiture ;
- établi ;
- zone à ignorer.

Cela permet de ne pas déclencher une alerte si une personne apparaît dans une zone sans importance.

---

## 20. Séance 13 — Bot Telegram pour les alertes

### Objectif

Recevoir sur ton téléphone une **notification Telegram** (texte + image d’événement) lorsque Frigate détecte un objet pertinent (personne, voiture, cheval, etc.), **sans** ouvrir de port entrant sur Internet : le Raspberry Pi **initie** la connexion vers les serveurs Telegram.

Frigate expose une **API HTTP** ; un petit service auxiliaire **[`frigate-notify`](https://github.com/0x2142/frigate-notify)** interroge cette API (mode **WebAPI**) et envoie les messages via le **Bot API** Telegram. La doc du projet est sur **[frigate-notify.0x2142.com](https://frigate-notify.0x2142.com/latest/install/)**.

### Étape 1 — Créer le bot avec BotFather

1. Sur le téléphone, ouvre Telegram et cherche le compte officiel **[@BotFather](https://t.me/BotFather)**.
2. Envoie **`/newbot`**, choisis un **nom** affiché (ex. *Barnscam alertes*) puis un **identifiant** unique terminé par `bot` (ex. `mon_barnscam_alert_bot`).
3. BotFather répond avec un **jeton d’API** (`token`) du type  
   `123456789:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`. **Conserve-le précieusement** : toute personne qui le possède peut faire écrire ton bot.

**À ne jamais faire :** coller le jeton dans un dépôt Git public, une capture d’écran ou un forum.

### Étape 2 — Obtenir ton `chat_id`

Telegram doit savoir **à quel utilisateur (ou groupe)** envoyer les messages.

1. Démarre une conversation avec **ton bot** (cherche son `@` envoyé par BotFather, touche *Démarrer*).
2. Envoie au moins un message court au bot (ex. *test*).
3. Sur le Raspberry Pi ou sur ton PC (avec `curl` installé), remplace `TON_JETON` et exécute :

```bash
curl -s "https://api.telegram.org/botTON_JETON/getUpdates" | less
```

Dans la réponse JSON, repère **`chat":{"id":`** : c’est un entier (positif pour un dialogue privé, négatif pour certains groupes/supergroupes). Note cette valeur : **`chat_id`**.

**Astuce :** si `getUpdates` est vide, envoie de nouveau un message au bot puis relance la commande.

### Étape 3 — Vérifier l’envoi sans Frigate

Toujours avec `TON_JETON` et `TON_CHAT_ID` :

```bash
curl -s -X POST "https://api.telegram.org/botTON_JETON/sendMessage" \
  -d chat_id="TON_CHAT_ID" \
  -d text="Test Barnscam : le bot répond."
```

Si le message arrive sur Telegram, la chaîne **API → ton compte** fonctionne.

### Étape 4 — Configurer `frigate-notify`

Copier depuis le dépôt les modèles fournis :

| Fichier dans le dépôt | Sur le Pi (à côté de `docker-compose.yml`) |
|:----------------------|:--------------------------------------------|
| `frigate/examples/frigate-notify.config.yml` | `~/frigate/frigate-notify.config.yml` |
| `frigate/examples/docker-compose.service-frigate-notify.yml` | contenu à **fusionner** dans ton `docker-compose.yml` existant (section `services`) |

Ouvre **`frigate-notify.config.yml`** et remplace :

- **`REPLACE_ME_CHAT_ID`** par ton identifiant numérique (sans guillemets superflus si c’est un entier simple ; tu peux garder le chat id entre guillemets).
- **`REPLACE_ME_BOT_TOKEN`** par le jeton fourni par BotFather.

Points importants du modèle :

- **`frigate.server`** est **`frigate:5000`** : il suppose que le conteneur Frigate s’appelle **`frigate`** sur le **même réseau Docker Compose** (comme dans les exemples du TP).
- **`webapi.enabled: true`** avec un **intervalle** de **2** secondes : pas besoin de **MQTT** sur Frigate pour ce scénario.
- **`app.mode: events`** : suit les **événements** Frigate. Tu peux plus tard te rapprocher du mode **`reviews`** (alertes uniquement) si tu configures les *Reviews* dans Frigate 0.14+ et que tu accordes celles-ci avec la doc **frigate-notify**.
- **`alerts.labels.allow`** limite les notifications aux mêmes classes que ton suivi (**`person`**, **`car`**, …, **`horse`**).

### Étape 5 — Lancer le service Docker

À la racine de ton projet Frigate sur le Pi (`~/frigate`) :

1. Fusionner le bloc du fichier **`docker-compose.service-frigate-notify.yml`** dans **`docker-compose.yml`** sous `services:` (au même niveau que **`frigate`**).
2. Redémarrer les services :

```bash
cd ~/frigate
docker compose up -d
```

Vérifie les journaux :

```bash
docker logs -f frigate-notify
```

Tu dois voir une connexion réussie au serveur Frigate et, lors d’une détection, l’envoi côté Telegram.

### Point de contrôle

1. **`curl` `sendMessage`** fonctionne (étape 3).
2. **`docker logs frigate-notify`** ne montre pas d’erreur permanente de connexion à **`http://frigate:5000`**.
3. Lors d’un passage devant la caméra (objet dans **`labels.allow`**), **Telegram** reçoit une alerte (souvent avec miniature issue de Frigate).

### Sécurité et vie privée

- Ne versionne **pas** le fichier contenant le **jeton** ; idéalement utilise un fichier ignoré par Git ou des **variables d’environnement** / secrets Docker (voir la doc **frigate-notify** `FN_ALERTS__TELEGRAM__TOKEN`, etc.).
- Le fichier **`env.telegram.example`** du dépôt rappelle les noms de variables ; tu peux t’en servir pour documenter ta machine sans y mettre de secrets réels.
- Pour aller plus loin : filtrer par **zones** Frigate dans **frigate-notify** (`alerts.zones`) pour n’alerter que la « porte du barns », comme évoqué en **séance 12**.

---

## 21. Séance 14 — Accès distant sécurisé

### Objectif

Comprendre pourquoi il ne faut pas exposer directement la caméra sur Internet.

Mauvaise idée :

```text
Internet → port ouvert → Frigate ou caméra
```

Bonne idée :

```text
Raspberry Pi → VPN sortant → téléphone ou ordinateur autorisé
```

Solutions possibles :

- Tailscale ;
- WireGuard ;
- VPN personnel ;
- accès via Home Assistant sécurisé.

Dans une version simple du projet, on peut commencer par un accès local uniquement. L'accès distant sera une extension.

---

## 22. Séance 15 — Ajouter le routeur 4G/5G

### Objectif

Connecter le barns au réseau mobile.

### Étapes générales

1. Installer la carte SIM dans le routeur.
2. Vérifier que le routeur capte le réseau mobile.
3. Connecter le Raspberry Pi au routeur avec un câble Ethernet.
4. Vérifier que le Raspberry Pi a Internet.

Commande de test :

```bash
ping -c 4 raspberrypi.com
```

Si tu obtiens des réponses, la connexion fonctionne.

### Point important

Avec une connexion 4G/5G, le Raspberry Pi peut être derrière un NAT opérateur. Il ne faut donc pas supposer qu'on pourra ouvrir facilement un port entrant. Il vaut mieux utiliser un VPN sortant.

---

## 23. Séance 16 — Synthèse du système final

À ce stade, le système complet ressemble à ceci :

```text
Caméra Raspberry Pi
  ↓
Raspberry Pi 5
  ↓
Frigate
  ↓
Hailo-8 pour l'IA
  ↓
Détection : person, car, bicycle, cat, dog, horse
  ↓
Enregistrement local 8 jours
  ↓
Alerte seulement si événement important
  ↓
Bot Telegram (notification push, frigate-notify)
  ↓
Routeur 4G/5G ou pont Wi-Fi
  ↓
Consultation à distance sécurisée
```

Ce projet a permis de découvrir :

- l'installation d'un système Linux ;
- les commandes de base ;
- le branchement d'une caméra ;
- le bus PCIe et le format M.2 ;
- le rôle d'une carte IA ;
- la vidéo numérique ;
- la bande passante ;
- le stockage ;
- Docker ;
- Frigate ;
- la logique d'alarme ;
- les notifications **Telegram** (**frigate-notify**) ;
- les bases de la sécurité réseau.

---

