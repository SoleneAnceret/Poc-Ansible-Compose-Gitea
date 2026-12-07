# PoC Gitea – déploiement reproductible et cloisonné avec Ansible et Docker Compose

Preuve de concept réalisée dans le cadre du prescrit tutoré **« Outillages du prototypage »** (DSNS L3, compétence C4).

> **Question testée** : une instance Gitea adossée à PostgreSQL peut-elle être déployée sur une machine Debian 12 neuve, uniquement par des playbooks Ansible et un fichier Compose, de façon idempotente, en n'exposant que le service web aux collaborateurs et l'administration SSH à la seule machine de déploiement ?

Ce README permet de **reconstruire la PoC sans explication orale**. Les résultats, preuves et interprétations sont dans [`COMPTE-RENDU.pdf`](COMPTE-RENDU.pdf).

---

## Sommaire

1. [Vue d'ensemble](#1-vue-densemble)
2. [Laboratoire](#2-laboratoire)
3. [Préparation des machines (avant amorçage)](#3-préparation-des-machines-avant-amorçage)
4. [Outillage de la machine de déploiement](#4-outillage-de-la-machine-de-déploiement)
5. [Contenu du dépôt](#5-contenu-du-dépôt)
6. [Préparer la connexion et les secrets](#6-préparer-la-connexion-et-les-secrets)
7. [Déployer](#7-déployer)
8. [Vérifier le cloisonnement](#8-vérifier-le-cloisonnement)
9. [Remise à zéro](#9-remise-à-zéro)
10. [Dépannage](#10-dépannage)
11. [Versions de référence](#11-versions-de-référence)

---

## 1. Vue d'ensemble

| Responsabilité | Outil | Fichiers |
|---|---|---|
| Préparer la machine (accès, paquets, Docker, SSH, pare-feu) | Ansible | `01-amorcage.yml`, `02-docker.yml`, `04-durcissement.yml` |
| Décrire l'application (services, réseaux, volumes) | Docker Compose | `templates/compose.yaml.j2` |
| Déposer la pile et la démarrer | Ansible (`community.docker.docker_compose_v2`) | `03-gitea.yml` |
| Protéger les secrets | `ansible-vault` + `.env` local | `group_vars/poc/vault.yml`, `.env.example` |

Après la préparation manuelle décrite en section 3, **aucune étape manuelle n'est effectuée sur la cible** : tout passe par les playbooks.

**Hors périmètre** : TLS/HTTPS, haute disponibilité, tenue en charge, sauvegarde, LDAP/SSO, SSH intégré à Gitea, supervision, politique de mises à jour en production.

---

## 2. Laboratoire

### 2.1 Topologie

![Topologie GNS3](schemas/topologie.png)

| Nœud | Rôle | RAM | Disque |
|---|---|---|---|
| NAT1 | Passerelle et DNS vers les dépôts (Debian, Docker, Docker Hub) | – | – |
| Switch1 | Commutateur L2 reliant les trois VM et le NAT | – | – |
| `machine-ansible` | Exécute Ansible, détient la clé SSH, le coffre et le dépôt Git | 2048 Mo | 10 Gio |
| `poc-cible` | Objet de la PoC : Docker et la pile Gitea + PostgreSQL | 2048 Mo | 10 Gio |
| `poste-client` | Instrument de mesure : simule un collaborateur et observe depuis l'extérieur | 512 Mo | 2 Gio |

> La cible doit être une **VM** (et non un conteneur) : elle fait tourner Docker, systemd et son propre pare-feu nftables.
> Le poste client n'est **pas** géré par Ansible : c'est un instrument d'observation.

### 2.2 Plan d'adressage

Réseau `192.168.122.0/24` (NAT de GNS3), passerelle et DNS `192.168.122.1`.

| Nœud | Adresse | Interface |
|---|---|---|
| `machine-ansible` | 192.168.122.10/24 | `enp2s0` |
| `poc-cible` | 192.168.122.100/24 | `enp2s0` |
| `poste-client` | 192.168.122.11/24 | `enp2s0` |
| PC hôte | 192.168.122.1 | passerelle NAT |

### 2.3 Matrice de flux

| # | Source | Destination | Protocole / port | Décision | Mis en œuvre par |
|---|---|---|---|---|---|
| F1 | machine-ansible (.10) | poc-cible | SSH / 22 | Autorisé | nftables, chaîne `input` |
| F2 | Réseau du labo (dont poste-client) | poc-cible | HTTP / 80 | Autorisé | Port publié par Compose (chemin `forward`) |
| F3 | machine-ansible | poc-cible | HTTP / 80 | Autorisé | Port publié par Compose |
| F4 | poste-client | poc-cible | SSH / 22 | **Refusé** | Politique `drop` |
| F5 | Toute source | poc-cible | PostgreSQL / 5432 | **Refusé** | Aucun port publié + politique `drop` |
| F6 | Conteneur Gitea | Conteneur PostgreSQL | 5432, réseau Docker interne | Autorisé | Réseau `back` en `internal: true` |
| F7 | poc-cible | Internet | HTTP(S) 80/443, DNS 53 | Autorisé (sortant) | `ct state established,related` |
| F8 | Réseau du labo | poc-cible | ICMP echo | Autorisé | nftables, chaîne `input` |
| F9 | PC hôte (.1) | machine-ansible | SSH / 22 | Autorisé | Hors cible (confort d'administration) |
| F10 | Toute autre source | poc-cible | Tout autre flux | **Refusé** | `policy drop` |
| F11 | PC hôte (.1) | poc-cible | SSH / 22 | **Refusé** | Politique `drop` |

### 2.4 Image et template GNS3

| Élément | Valeur |
|---|---|
| Image d'origine | `debian-12.6.qcow2`, Debian 12.6 *genericcloud* amd64 préparée par le projet GNS3 |
| Source | <https://sourceforge.net/projects/gns-3/files/Qemu%20Appliances/debian-12.6.qcow2/download> |
| Empreinte SHA-256 | `5f0700c138fb4a8d4551f59faf65ad9eb611fa9b96be9ca22236bde280a6ae19` |
| Noyau | `6.1.0-22-cloud-amd64` |
| Compte par défaut | `debian` / `debian`, `sudo` sans mot de passe |

Vérifier l'image, puis créer une **copie** agrandie (ne jamais modifier l'image d'origine : GNS3 crée des clones liés qui en dépendent) :

```bash
sha256sum debian-12.6.qcow2          # doit correspondre à l'empreinte ci-dessus
cp debian-12.6.qcow2 debian-12.6-10G.qcow2
qemu-img resize debian-12.6-10G.qcow2 10G
qemu-img info debian-12.6-10G.qcow2 | grep 'virtual size'   # attendu : 10 GiB
```

Dans GNS3 (*Edit > Preferences > QEMU VMs*), créer le template **« Debian 12.6 10G »** sur cette copie, avec :

- **Network > Type : `Paravirtualized Network I/O (virtio-net-pci)`**. Obligatoire : le noyau cloud de Debian n'a pas de pilote e1000, la VM n'aurait aucune interface réseau.
- RAM selon le tableau 2.1 (réglée ensuite sur chaque nœud).

Placer les nœuds depuis ce template, relier les trois VM au switch et le switch au NAT.

---

## 3. Préparation des machines (avant amorçage)

Gestes manuels minimaux pour qu'Ansible puisse joindre la cible. À faire **dans la console GNS3** de chaque VM (compte `debian` / `debian`), dans cet ordre.

| Étape | machine-ansible | poc-cible | poste-client |
|---|---|---|---|
| 3.1 Agrandir la partition | oui | oui | facultatif |
| 3.2 Neutraliser cloud-init | oui | oui | oui |
| 3.3 Arrêter les mises à jour automatiques | oui | oui | facultatif |
| 3.4 Nom d'hôte | oui | oui | (déjà fait par cloud-init) |
| 3.5 Régénérer les clés d'hôte SSH | oui | oui | non |
| 3.6 Adresse IP fixe | oui | oui | oui |
| 3.7 Outils d'observation | `nmap` | non | `curl`, `nmap` |

### 3.1 Agrandir la partition (au premier démarrage)

```bash
lsblk                         # sda 10G mais sda1 encore à 1.9G
sudo growpart /dev/sda 1      # étend la partition
sudo resize2fs /dev/sda1      # étend l'ext4 à chaud
df -h /
```
Contrôle : `df -h /` affiche environ **9,7G**.

### 3.2 Neutraliser cloud-init

cloud-init a configuré la machine au premier démarrage ; laissé actif, il peut réécrire réseau et nom.

```bash
sudo touch /etc/cloud/cloud-init.disabled
```
Contrôle (après redémarrage) : `cloud-init status` → `status: disabled`.

### 3.3 Arrêter les mises à jour automatiques

Elles prennent le verrou `dpkg` dès que le réseau monte et font dériver les versions. (Le playbook d'amorçage les **masque** ensuite.)

```bash
sudo systemctl disable --now apt-daily.timer apt-daily-upgrade.timer unattended-upgrades.service
```
Contrôle : `systemctl is-enabled apt-daily.timer apt-daily-upgrade.timer unattended-upgrades.service` → `disabled` ×3.

### 3.4 Nom d'hôte

Seule la première ligne change selon la machine.

```bash
NOM=poc-cible        # machine-ansible, poc-cible ou poste-client
sudo hostnamectl set-hostname "$NOM"
sudo sed -i "s/^127.0.1.1.*/127.0.1.1\t$NOM/" /etc/hosts
grep -q '^127.0.1.1' /etc/hosts || echo -e "127.0.1.1\t$NOM" | sudo tee -a /etc/hosts
exec bash
```
Contrôle : `hostname` affiche le nom ; `sudo true` n'affiche aucun « unable to resolve host ».

### 3.5 Régénérer les clés d'hôte SSH

Toutes les copies de l'image partagent la même empreinte (`SHA256:Gojcktfl97…`).

```bash
sudo rm -f /etc/ssh/ssh_host_*
sudo ssh-keygen -A
sudo systemctl restart ssh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```
**Noter l'empreinte de `poc-cible`** : elle sera comparée à celle annoncée lors de la première connexion (section 6.2).

### 3.6 Adresse IP fixe

Le nom de l'interface dépend de la carte virtuelle : le relever avec `ip -br link` (ici `enp2s0`). Seule la ligne `IP=` change selon la machine (voir 2.2).

```bash
IP=192.168.122.100     # .10 machine-ansible, .100 poc-cible, .11 poste-client
sudo tee /etc/network/interfaces.d/enp2s0 > /dev/null <<EOF
# Interface du laboratoire PoC - adressage statique
auto enp2s0
iface enp2s0 inet static
    address $IP/24
    gateway 192.168.122.1
    dns-nameservers 192.168.122.1
EOF
cat /etc/network/interfaces.d/enp2s0      # vérifier que la vraie adresse est écrite (pas "$IP")
sudo ifup enp2s0
```

> Ne pas décommenter en plus le bloc d'exemple de `/etc/network/interfaces` : un second bloc (par ex. `ens4`) ferait échouer `networking.service` au démarrage.

Contrôles :

```bash
grep -nE '^\s*(auto|iface)' /etc/network/interfaces /etc/network/interfaces.d/*
# attendu : uniquement lo (fichier principal) et enp2s0 (interfaces.d/enp2s0)
ip -br addr show enp2s0       # UP et la bonne adresse
ip route                      # default via 192.168.122.1
ping -c 2 192.168.122.1       # passerelle
ping -c 2 deb.debian.org      # DNS et Internet
```

### 3.7 Outils d'observation

```bash
sudo apt update && sudo apt install -y curl nmap && sudo apt clean   # poste-client
sudo apt install -y nmap && sudo apt clean                           # machine-ansible
```
Contrôle : `which curl nmap ssh` → trois chemins sous `/usr/bin`.

### 3.8 Contrôle final et point de reprise

Sur chaque VM, après `sudo reboot` :

```bash
systemctl is-active networking   # active
ip -br addr show enp2s0          # adresse conservée
hostname                         # nom conservé
```

Puis arrêter les nœuds (`sudo poweroff`) et prendre un **snapshot GNS3** (ex. `00-Etat initial`).

---

## 4. Outillage de la machine de déploiement

Ansible est **sans agent** : seule `machine-ansible` l'installe. La cible n'a besoin que de SSH et Python.

> Confort : travailler depuis le PC hôte en SSH (`ssh debian@192.168.122.10`) plutôt que dans la console GNS3, qui gère mal les copier-coller longs.

```bash
sudo apt update
sudo apt install -y ansible sshpass git
sudo apt clean
```

| Paquet | Rôle |
|---|---|
| `ansible` | `ansible-core` et collections (`ansible.posix`, `community.docker`) |
| `sshpass` | Fournit le mot de passe à SSH pour la seule première connexion (amorçage) |
| `git` | Récupération et versionnage du dépôt |

Contrôle :

```bash
ansible --version   # core 2.14.18
git --version       # 2.39.5
```

---

## 5. Contenu du dépôt

### 5.1 Récupérer le projet

Le dépôt est fourni sous forme de **bundle Git** (`poc-gitea.bundle`) : un seul fichier qui contient tous les fichiers suivis **et l'historique**. Le copier sur machine-ansible, puis :

```bash
git clone poc-gitea.bundle ~/poc-gitea
cd ~/poc-gitea
git log --oneline | head -3        # contrôle : l'historique est présent
```

Variante, si la forge de la PoC est déjà en service (dépôt privé : compte autorisé requis) :

```bash
git clone http://192.168.122.100/poc-admin/poc-gitea.git ~/poc-gitea
```

> **Toutes les commandes Ansible se lancent depuis `~/poc-gitea`** : `ansible.cfg` y est lu dans le répertoire courant.

### 5.2 Arborescence

| Fichier / dossier | Rôle |
|---|---|
| `ansible.cfg` | Inventaire par défaut, collections du projet en priorité, journal `journal/ansible.log`, affichage des différences |
| `requirements.yml` | Collection `community.docker` **3.13.10** (apporte `docker_compose_v2`) |
| `inventory/poc.ini` | Machine gérée : `poc-cible` (192.168.122.100) |
| `group_vars/poc/vars.yml` | Paramètres en clair : réseau, versions épinglées, images, renvois vers les secrets |
| `group_vars/poc/vault.yml` | Secrets **chiffrés** (`ansible-vault`, AES-256) |
| `templates/compose.yaml.j2` | Fichier Compose de la pile Gitea + PostgreSQL |
| `templates/gitea.env.j2` | Secrets de la pile, déposés en `0600` root |
| `templates/nftables.conf.j2` | Règles de filtrage compatibles Docker |
| `files/00-durcissement.conf` | Configuration SSH durcie |
| `01-amorcage.yml` | Clé SSH de déploiement, gel des mises à jour |
| `02-docker.yml` | Dépôt Docker signé, Docker Engine et plugin Compose épinglés |
| `03-gitea.yml` | Dépôt et démarrage de la pile, compte administrateur |
| `04-durcissement.yml` | SSH par clé seule, root interdit, pare-feu nftables |
| `site.yml` | Enchaîne les quatre playbooks dans l'ordre : déploiement complet en une commande |
| `preuves/` | Traces d'exécution T00 à T11 (voir le compte rendu) |
| `schemas/` | Topologie |
| `.env.example` | Modèle documenté des variables locales |
| `.gitignore` | Exclut `.env`, `.vault-pass*`, clés, `collections/`, `journal/` |
| `COMPTE-RENDU.docx` | Compte rendu de la PoC |
| `COMPTE-RENDU.pdf` | Compte rendu de la PoC, lisible directement sur GitHub |

### 5.3 Installer la collection du projet

```bash
ansible-galaxy collection install -r requirements.yml
ansible-galaxy collection list community.docker
```
Contrôle : `3.13.10` dans `./collections` (trouvée en premier), `3.4.7` dans `/usr/lib/python3/...` (non utilisée).

```bash
ansible --version | grep 'config file'   # /home/debian/poc-gitea/ansible.cfg
ansible-inventory --graph                # @poc contient poc-cible
```

---

## 6. Préparer la connexion et les secrets

L'opérateur crée lui-même **ses propres** éléments secrets : sa clé SSH, son mot de passe de coffre, ses secrets applicatifs et son fichier `.env`. Aucun secret de l'autrice n'est transmis : chaque reconstruction est indépendante.

### 6.1 Clé de déploiement

```bash
ssh-keygen -t ed25519 -C "machine-ansible"    # emplacement par défaut, phrase de passe vide
```

### 6.2 Établir la confiance envers la cible

```bash
ssh debian@192.168.122.100
```
**Comparer l'empreinte affichée à celle relevée en 3.5.** Si elles correspondent, répondre `yes`, puis `Ctrl+C` à la demande de mot de passe.

Contrôle (`ssh-keygen -lF 192.168.122.100`) : l'empreinte enregistrée est la bonne.

> `host_key_checking` reste activé : Ansible refuse une cible dont l'empreinte est inconnue ou a changé.

### 6.3 Générer son propre coffre

Le fichier `group_vars/poc/vault.yml` fourni est chiffré avec le mot de passe de coffre de l'autrice, **qui n'est pas transmis**. Chaque opérateur génère son propre mot de passe de coffre et ses propres secrets applicatifs, puis remplace le coffre localement.

**1. Mot de passe du coffre**, aléatoire, dans un fichier lisible par le seul opérateur (`umask 077` fixe les droits dès la création) :

```bash
umask 077
head -c 32 /dev/urandom | base64 > ~/.vault-pass-poc-gitea
umask 022
ls -l ~/.vault-pass-poc-gitea                       # -rw-------
export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault-pass-poc-gitea
```

**2. Secrets applicatifs**, générés et chiffrés directement par un tube : ils ne passent jamais en clair sur le disque ni à l'écran.

```bash
DB=$(head -c 24 /dev/urandom | base64 | tr -d '/+=')
ADM=$(head -c 24 /dev/urandom | base64 | tr -d '/+=')
printf -- '---\nvault_gitea_db_password: "%s"\nvault_gitea_admin_password: "%s"\n' "$DB" "$ADM" \
  | ansible-vault encrypt --output group_vars/poc/vault.yml
unset DB ADM
```

Les caractères `/`, `+` et `=` sont retirés car ils posent problème dans une chaîne de connexion à la base.

Contrôles :

```bash
head -1 group_vars/poc/vault.yml                                  # $ANSIBLE_VAULT;1.1;AES256
ansible-vault view group_vars/poc/vault.yml | grep -c '^vault_'   # 2
```

> **Important**
> - Procédure valable sur une **cible neuve** : PostgreSQL ne fixe le mot de passe de la base qu'à sa première initialisation. Sur une cible dont le volume `db-data` existe déjà, supprimer d'abord les volumes (`down --volumes`, section 9).
> - Ne pas commiter ce nouveau `vault.yml` dans le dépôt d'origine : c'est une copie locale propre à l'opérateur.
> - Dans une équipe qui exploite **la même** instance, les secrets sont au contraire partagés, idéalement via un gestionnaire de secrets d'entreprise avec un accès nominatif. Changer le mot de passe du coffre : `ansible-vault rekey group_vars/poc/vault.yml`.

### 6.4 Fichier d'environnement local

```bash
cp .env.example .env
chmod 600 .env
nano .env
```

| Variable | Valeur |
|---|---|
| `POC_CIBLE_MDP` | Mot de passe du compte de l'image (`debian`) – utilisé **une seule fois** par `01-amorcage.yml` |
| `ANSIBLE_VAULT_PASSWORD_FILE` | `~/.vault-pass-poc-gitea` |

Charger le fichier **dans chaque nouvelle session** :

```bash
cd ~/poc-gitea
set -a; . ./.env; set +a
```

Contrôles :

```bash
git status --short                                  # .env n'apparaît pas
env | grep -c '^POC_'                               # 1 (on compte, on n'affiche pas)
ansible poc -m ansible.builtin.debug -a "msg='db={{ gitea_db_password | length }} admin={{ gitea_admin_password | length }}'"
# deux longueurs d'environ 30 caractères : le coffre s'ouvre, les valeurs ne sont pas affichées
```

> Ne pas lancer `ansible-inventory --host poc-cible` ni `-vvv` une fois `.env` chargé : ils afficheraient les secrets déchiffrés.

---

## 7. Déployer

**Déploiement complet en une commande** (le `.env` doit être chargé) :

```bash
ansible-playbook site.yml
```

`site.yml` enchaîne `01` à `04` dans l'ordre. Sur une cible déjà conforme, attendu : `changed=0` et `skipped=1` (création de l'admin). Les sections ci-dessous détaillent chaque playbook, utilisable aussi séparément, avec ses contrôles.

Chaque playbook se lance **deux fois** : la seconde exécution doit afficher `changed=0` (idempotence).

### 7.1 Amorçage

```bash
ansible poc -m ansible.builtin.ping          # avant : UNREACHABLE, Permission denied (publickey,password)
ansible-playbook 01-amorcage.yml             # attendu : changed=2
ansible-playbook 01-amorcage.yml             # attendu : changed=0
```
Contrôle, **dans une nouvelle session sans `.env` chargé** (`env | grep -c ^POC_` → `0`) :
```bash
ansible poc -m ansible.builtin.ping          # SUCCESS, "ping": "pong" : l'authentification se fait par clé
```

### 7.2 Docker

```bash
ansible-playbook 02-docker.yml               # attendu : changed=3 sur cible neuve (clé, dépôt, paquets)
ansible-playbook 02-docker.yml               # attendu : changed=0
```
Contrôles :
```bash
ansible poc -b -m ansible.builtin.command -a "docker compose version"    # v2.40.3
ansible poc -m ansible.builtin.command -a "systemctl is-active docker"   # active
ansible poc -m ansible.builtin.command -a "id debian"                    # pas de groupe docker
```

### 7.3 Pile Gitea

```bash
ansible-playbook 03-gitea.yml                # attendu : changed=5
ansible-playbook 03-gitea.yml                # attendu : changed=0, création de l'admin en "skipping"
```
Contrôles :
```bash
curl -s http://192.168.122.100/api/healthz   # "status": "pass"
ansible poc -b -m ansible.builtin.command -a "docker compose --project-directory /opt/gitea ps"
```

Accès web : `http://192.168.122.100` depuis le navigateur du PC hôte. Identifiant `poc-admin` ; mot de passe généré en 6.3, à lire **sur machine-ansible uniquement**, sans capture : `ansible-vault view group_vars/poc/vault.yml`.

### 7.4 Durcissement (SSH et pare-feu)

```bash
ansible-playbook 04-durcissement.yml         # attendu : changed=5 (SSH, règles, service, handlers "Recharger sshd" et "Recharger nftables")
ansible-playbook 04-durcissement.yml         # attendu : changed=0, aucun handler
```
Contrôles :
```bash
ansible poc -b -m ansible.builtin.shell -a "sshd -T | grep -E '^(passwordauthentication|permitrootlogin)'"
# passwordauthentication no / permitrootlogin no
ssh -o PreferredAuthentications=none -o BatchMode=yes debian@192.168.122.100
# Permission denied (publickey)   <- le mot "password" a disparu
ansible poc -b -m ansible.builtin.command -a "nft list tables"
# tables de Docker (ip nat, ip filter...) ET inet filtre
```

> En cas de perte d'accès SSH, la **console GNS3** de la cible reste disponible : `sudo nft delete table inet filtre` rétablit l'accès.

---

## 8. Vérifier le cloisonnement

Depuis **deux points d'observation** : `poste-client` et `machine-ansible`.

| Test | Depuis `poste-client` (.11) | Depuis `machine-ansible` (.10) |
|---|---|---|
| `nmap -Pn -p 22,80,3000,5432 192.168.122.100` | 22 **filtered**, 80 open, 3000 filtered, 5432 filtered | 22 open, 80 open, 3000 filtered, 5432 filtered |
| `ssh -o ConnectTimeout=5 debian@192.168.122.100` | `Connection timed out` | connexion par clé |
| `curl -s -o /dev/null -w "%{http_code}\n" http://192.168.122.100/` | `200` | `200` |
| `ping -c 2 192.168.122.100` | réponses | réponses |

Les refus sont journalisés sur la cible (échantillonnés à 5 par minute) :

```bash
ansible poc -b -m ansible.builtin.shell -a "journalctl -k --no-pager | grep nft-refuse | tail -5"
# ex. : nft-refuse ... SRC=192.168.122.11 ... DPT=22
```

> Le port 80 reste ouvert alors qu'aucune règle `input` ne l'autorise : un port publié par Docker est traduit (DNAT) puis routé par la chaîne `forward`. C'est pour cette raison que le pare-feu n'utilise pas `flush ruleset`, qui effacerait les règles de Docker.

---

## 9. Remise à zéro

| Objectif | Commande | Effet sur les données |
|---|---|---|
| Arrêter la pile | `ansible poc -b -m ansible.builtin.command -a "docker compose --project-directory /opt/gitea down"` | Conteneurs et réseaux supprimés, **volumes conservés** |
| Rejouer | `ansible-playbook 03-gitea.yml` | Pile recréée, dépôts et comptes retrouvés |
| Effacer les données | `... docker compose --project-directory /opt/gitea down --volumes` | **Destruction** de `db-data`, `gitea-data`, `gitea-config` |
| Revenir à l'état initial du labo | Restaurer le snapshot GNS3 `00-Etat initial` | Restaure **tous** les nœuds, y compris `machine-ansible` : **sauvegarder le dépôt avant** |
| Repartir d'une cible neuve | Nouveau nœud depuis le template, sections 3 puis 6.2 et 7 | Méthode recommandée pour rejouer la PoC (éprouvée : ≈ 30 min, preuves T10) |

Sur une cible recréée, l'empreinte SSH change et Ansible la refuse (comportement voulu). Avant de rejouer :

```bash
ssh-keygen -R 192.168.122.100       # retirer l'ancienne empreinte
ssh debian@192.168.122.100          # comparer la nouvelle à celle relevée dans la console, puis accepter
```

Sauvegarder le dépôt depuis le PC hôte (le mot de passe du coffre, hors du dossier du projet, se copie à part ; sans lui, le coffre ne peut plus être ouvert) :

```bash
scp -r debian@192.168.122.10:~/poc-gitea ~/sauvegarde-poc-gitea-AAAA-MM-JJ
scp debian@192.168.122.10:~/.vault-pass-poc-gitea ~/sauvegarde-poc-gitea-AAAA-MM-JJ/
```

---

## 10. Dépannage

| Symptôme | Cause probable | Correction |
|---|---|---|
| `ip -br addr` n'affiche que `lo` | Carte e1000 : pas de pilote dans le noyau cloud | Carte `virtio-net-pci` dans GNS3 (VM arrêtée) |
| `ifup: unknown interface enp2s0` | Aucune configuration pour cette interface, ou nom erroné (`ens4`) | Relever le nom avec `ip -br link`, refaire 3.6 |
| `networking.service` en `FAILED` au démarrage | Un bloc d'interface inexistante est actif | `grep` de la section 3.6, recommenter le bloc en trop |
| `df -h /` reste à 1,9G | Partition non agrandie | `growpart /dev/sda 1` puis `resize2fs /dev/sda1` |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Machine recréée (nouvelle empreinte) | Vérifier l'empreinte, puis `ssh-keygen -R <adresse>` |
| `No inventory was parsed` | Commande lancée hors de `~/poc-gitea` | `cd ~/poc-gitea` |
| `Attempting to decrypt but no vault secrets found` | `.env` non chargé | `set -a; . ./.env; set +a` |
| `01-amorcage.yml` échoue sur l'`assert` | `POC_CIBLE_MDP` non chargé | Charger `.env` |
| `you must install the sshpass program` | `sshpass` absent | `sudo apt install -y sshpass` |
| `Could not get lock /var/lib/dpkg/lock-frontend` | Mise à jour automatique en cours | Attendre (`sudo fuser /var/lib/dpkg/lock-frontend`) puis relancer |
| Pile `unhealthy` ou API de santé en échec | Gitea ne joint pas la base | `ansible poc -b -m ansible.builtin.command -a "docker compose --project-directory /opt/gitea logs --tail 40"` |
| Commandes collées mal exécutées | Collage en bloc dans la console GNS3, ou commandes qui changent de machine (`exit`, `ssh`) | Travailler en SSH ; coller ces lignes une par une |

---

## 11. Versions de référence

| Composant | Version |
|---|---|
| Debian | 12.6 (bookworm), noyau `6.1.0-22-cloud-amd64` |
| ansible-core | 2.14.18 (paquet Debian), Python 3.11.2 |
| ansible.posix | 1.5.4 |
| community.docker | **3.13.10** (`requirements.yml`) |
| Docker Engine | `5:29.10.1-1~debian.12~bookworm` |
| containerd.io | `2.4.2-4~debian.12~bookworm` |
| docker-compose-plugin | `2.40.3-1~debian.12~bookworm` (Compose v2) |
| Image Gitea | `gitea/gitea:1.27.3-rootless` – `sha256:1c17ecaead42eb3b5391553d8708103a4beb0e86edf5b9ebc1eb269c318845f2` |
| Image PostgreSQL | `postgres:18.7-alpine` – `sha256:0115267ab5a509022df9319c77be365cef335adb71556c75f60f5360ee247e71` |
| git | 2.39.5 |
| nmap | 7.93 |

Les versions de Docker et des images sont épinglées dans `group_vars/poc/vars.yml`. Les paquets du système de base, eux, ne sont pas figés : ils suivent le dépôt Debian du jour de la reconstruction. Docker est installé depuis le dépôt officiel `download.docker.com`, dont la clé n'est acceptée que pour ce dépôt (`signed-by`).
