# TP-5 : Mise en place d’un serveur DHCP

![Logo UCAD](images/TP5/01-logo-ucad.png)

**Université Cheikh Anta Diop**  
**École Supérieure Polytechnique**  
**Département Génie Informatique**  
**Année universitaire 2026-2027**  
**Licence Génie Logiciel et Systèmes d’Information (LGLSI, 3e année)**  
**Services Réseaux Avancés**  
**Travaux pratiques**

## Informations

- **Classe :** L3 GLSI A
- **Étudiant :** Mahuna Olympe ATCHATIN
- **Enseignant :** Dr Keba GUEYE

## Environnement de travail

### Machines utilisées

| Élément | Détail |
|---|---|
| VM serveur | Ubuntu Desktop 24.04 (hôte `amo-srv1`) |
| Serveur DHCP | Kea DHCPv4 2.4.1, Kea Control Agent 2.4.1 |
| Base de données | MariaDB 10.11.14 |
| VM cliente | Ubuntu Server (hôte `amo-srv2`), MAC `08:00:27:a7:82:6c` |
| Carte 2 des deux VM (`enp0s8`) | Réseau interne VirtualBox « intnet » : réseau du TP (serveur en 192.168.10.1/24) |
| Carte 1 du serveur (`enp0s3`) | NAT, uniquement pour l’accès Internet (installation des paquets) |
| Carte 3 du serveur (`enp0s9`) | Réseau privé hôte (192.168.56.107), pour l’accès SSH depuis Windows |
| Carte 1 du client (`enp0s3`) | Accès par pont, uniquement pour l’installation de dhclient |

### Plan d’adressage DHCP

| Paramètre | Valeur |
|---|---|
| Subnet | 192.168.10.0/24 |
| Passerelle (option `routers`) | 192.168.10.1 |
| Pool d’adresses | 192.168.10.100 à 192.168.10.200 |
| Réservation | 192.168.10.50 pour la MAC `08:00:27:a7:82:6c` (`client-glsi`) |
| Serveurs DNS | 1.1.1.1, 8.8.8.8 |
| Nom de domaine | glsi.local |
| Durée du bail | 3600 s (renouvellement à 900 s, rebind à 1800 s) |
| Stockage des baux | memfile (questions 1 à 4), puis MariaDB, base `kea` (question 5) |
| API REST | `http://127.0.0.1:8000`, utilisateur `kea-api` |

## 1. Installer kea-dhcp4-server et configurer un subnet avec un pool d’adresses et une réservation par adresse MAC

### Installation

```bash
sudo apt install kea-dhcp4-server kea-admin mariadb-server -y
```

![Installation de Kea et MariaDB](images/TP5/02-installation-kea.png)

```bash
kea-dhcp4 -V
```

![Version de Kea](images/TP5/03-version-kea.png)

### Configurer un subnet avec un pool d’adresses et une réservation par adresse MAC

Avant de configurer Kea, on attribue au serveur l’adresse 192.168.10.1/24 sur sa carte `enp0s8`, reliée au réseau interne. Kea ne distribue des adresses que sur une interface qui appartient au subnet qu’il gère.

```bash
sudo ip addr add 192.168.10.1/24 dev enp0s8
```

![Attribution de l’adresse 192.168.10.1 au serveur](images/TP5/04-adresse-ip-serveur.png)

#### Récupérer l’adresse MAC du client

On relève l’adresse MAC de la carte réseau du client (commande `ip link`). Cette adresse identifie le poste de façon unique et sert de clé pour la réservation.

![Adresse MAC du client](images/TP5/05-mac-client.png)

#### Modifier le fichier de configuration de Kea

On adapte le fichier `/etc/kea/kea-dhcp4.conf` fourni en cours. L’interface d’écoute passe de `enp0s3` (NAT) à `enp0s8` (réseau interne). Le subnet 192.168.10.0/24 distribue les adresses du pool 192.168.10.100 à 192.168.10.200, avec comme options la passerelle, les serveurs DNS et le nom de domaine. On ajoute une réservation qui attribue toujours l’adresse 192.168.10.50 à la MAC du client. Cette adresse est choisie hors du pool pour éviter tout conflit.

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s8" ]
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [
          { "pool": "192.168.10.100 - 192.168.10.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "glsi.local" }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:a7:82:6c",
            "ip-address": "192.168.10.50",
            "hostname": "client-glsi"
          }
        ]
      }
    ]
  }
}
```

## 2. Valider la syntaxe (`kea-dhcp4 -t`) puis redémarrer le service

Tester la configuration :

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Relancer le service :

```bash
sudo systemctl restart kea-dhcp4-server
systemctl status kea-dhcp4-server
```

La syntaxe du fichier est validée avec `kea-dhcp4 -t`, qui analyse la configuration sans démarrer le serveur. Une fois le test réussi, on redémarre le service pour appliquer la nouvelle configuration. La commande `systemctl status` confirme que le service est actif et qu’il écoute sur l’interface `enp0s8`.

![Test de la configuration et redémarrage du service](images/TP5/06-test-config-redemarrage.png)

**Problème rencontré :** après le redémarrage du service, Kea était actif mais ne distribuait aucune adresse. Les journaux affichaient les messages `DHCPSRV_OPEN_SOCKET_FAIL` (« the interface enp0s8 has no usable IPv4 addresses configured ») et `DHCPSRV_NO_SOCKETS_OPEN`. La commande `ip a show enp0s8` a confirmé que la carte n’avait plus d’adresse IPv4.

**Cause :** l’adresse 192.168.10.1 avait été ajoutée avec `ip addr add`, une configuration temporaire. Sur Ubuntu Desktop, les cartes réseau sont gérées par NetworkManager. Sa connexion automatique sur `enp0s8` cherchait un serveur DHCP et, n’en trouvant pas, a réinitialisé la carte, ce qui a effacé l’adresse ajoutée manuellement.

**Solution :** on a créé dans NetworkManager une connexion dédiée avec une adresse fixe, puis on l’a activée :

```bash
sudo nmcli con add type ethernet ifname enp0s8 con-name tp-dhcp ipv4.method manual ipv4.addresses 192.168.10.1/24
sudo nmcli con up tp-dhcp
```

L’adresse est désormais gérée par NetworkManager et reste en place, même après un redémarrage. Comme Kea ne détecte les interfaces qu’au démarrage, on a ensuite redémarré le service.

![Connexion NetworkManager avec adresse fixe](images/TP5/07-connexion-networkmanager.png)

![Service Kea actif sur enp0s8](images/TP5/08-kea-actif-enp0s8.png)

## 3. Depuis un poste client, provoquer une demande d’adresse et observer le cycle DORA avec Wireshark (filtre bootp)

On installe Wireshark sur le serveur.

![Installation de Wireshark](images/TP5/09-installation-wireshark.png)

![Version de Wireshark installée](images/TP5/10-version-wireshark.png)

On lance une capture Wireshark sur l’interface `enp0s8` du serveur, avec le filtre `bootp`. Depuis le client, on déclenche une demande d’adresse avec `dhclient`. La capture montre les quatre étapes du cycle DORA :

- **Discover :** le client, qui n’a pas encore d’adresse, diffuse une demande en broadcast (0.0.0.0 vers 255.255.255.255) pour trouver un serveur DHCP.
- **Offer :** le serveur Kea (192.168.10.1) propose une adresse au client, avec les options du subnet (passerelle, DNS, domaine).
- **Request :** le client demande officiellement l’adresse proposée.
- **ACK :** le serveur confirme l’attribution et le bail démarre (durée de 3600 secondes).

![Capture Wireshark du cycle DORA](images/TP5/11-capture-dora-wireshark.png)

![Demande d’adresse avec dhclient côté client](images/TP5/12-dhclient-client.png)

![Adresse 192.168.10.50 obtenue par le client](images/TP5/13-ip-client-attribuee.png)

### Analyse du cycle DORA

| Étape | Émetteur → Destinataire | Adresses IP | Rôle |
|---|---|---|---|
| Discover | Client → tous | 0.0.0.0 → 255.255.255.255 | Le client cherche un serveur DHCP |
| Offer | Serveur → client | 192.168.10.1 → 192.168.10.50 | Le serveur propose une adresse |
| Request | Client → tous | 0.0.0.0 → 255.255.255.255 | Le client accepte l’offre |
| ACK | Serveur → client | 192.168.10.1 → 192.168.10.50 | Le serveur confirme le bail |

#### Côté client (`amo-srv2`)

- Au départ, le client n’a pas d’adresse IP. Il émet donc avec l’adresse source 0.0.0.0, et en broadcast (255.255.255.255) puisqu’il ne connaît pas encore le serveur.
- Il utilise le port UDP 68 et s’adresse au port 67 du serveur.
- Il s’identifie par son adresse MAC (`08:00:27:a7:82:6c`) et par un identifiant de transaction (Transaction ID). Cet identifiant est le même pour les 4 messages, ce qui permet de les relier entre eux.
- Le Request est lui aussi envoyé en broadcast. Ainsi, s’il y avait plusieurs serveurs DHCP sur le réseau, tous sauraient quelle offre a été retenue.
- Après l’ACK, le client configure l’adresse 192.168.10.50 sur sa carte `enp0s8` et enregistre le bail dans `/var/lib/dhcp/dhclient.leases`.

#### Côté serveur (`amo-srv1`, Kea)

- Kea écoute sur l’interface `enp0s8` (192.168.10.1), port 67.
- À la réception du Discover, il lit la MAC du client et cherche d’abord une réservation correspondante. Comme elle existe, il propose 192.168.10.50 au lieu de prendre une adresse dans le pool.
- L’Offer contient l’adresse proposée ainsi que les options du subnet : passerelle (192.168.10.1), serveurs DNS (1.1.1.1 et 8.8.8.8), nom de domaine (glsi.local) et durée du bail.
- À la réception du Request, Kea enregistre le bail dans sa base (le fichier `/var/lib/kea/kea-leases4.csv`) puis envoie l’ACK.

## 4. Vérifier que le poste dont la MAC est réservée reçoit systématiquement l’adresse fixée

Pour vérifier la réservation, on libère l’adresse du client (`dhclient -r`), on supprime son fichier de bail, puis on relance une demande complète (`dhclient -v`). On répète l’opération plusieurs fois : à chaque fois, le client obtient 192.168.10.50. Côté serveur, le journal de Kea (lignes `DHCP4_LEASE_ALLOC`) et le fichier de baux `/var/lib/kea/kea-leases4.csv` confirment que l’adresse 192.168.10.50 est toujours attribuée à la MAC `08:00:27:a7:82:6c`.

### Côté client

![Libération et nouvelle demande d’adresse côté client](images/TP5/14-liberation-renouvellement-client.png)

![Le client obtient toujours 192.168.10.50](images/TP5/15-adresse-reservee-client.png)

### Côté serveur

![Journal de Kea et fichier des baux](images/TP5/16-journal-baux-serveur.png)

## 5. Basculer le backend vers MySQL (`kea-admin db-init`) et interroger les baux actifs via l’API REST (`lease4-get-all`)

### Passer le stockage des baux sur MySQL

#### Créer la base de données `kea` et l’utilisateur `kea`

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'passer123';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
USE kea;
```

![Création de la base et de l’utilisateur kea](images/TP5/17-creation-base-kea.png)

```sql
SET GLOBAL log_bin_trust_function_creators=1;
SHOW VARIABLES LIKE 'log_bin_trust_function_creators';
```

![Activation de log_bin_trust_function_creators](images/TP5/18-log-bin-trust-function-creators.png)

#### Importer le schéma

La commande `kea-admin db-init` crée dans la base `kea`, vide jusque-là, toute la structure nécessaire à Kea : les tables (dont `lease4`, qui stocke les baux IPv4), les triggers et les procédures stockées, ainsi qu’une table de version. Elle exécute pour cela le script `/usr/share/kea/scripts/mysql/dhcpdb_create.mysql` fourni avec Kea. La version du schéma obtenue (19.0) correspond à celle attendue par Kea 2.4.1.

![Initialisation du schéma avec kea-admin db-init](images/TP5/19-kea-admin-db-init.png)

#### Modifier la configuration de Kea pour utiliser MySQL

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s8" ]
    },
    "lease-database": {
      "type": "mysql",
      "name": "kea",
      "user": "kea",
      "password": "passer123",
      "host": "localhost",
      "port": 3306
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [
          { "pool": "192.168.10.100 - 192.168.10.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "glsi.local" }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:a7:82:6c",
            "ip-address": "192.168.10.50",
            "hostname": "client-glsi"
          }
        ]
      }
    ]
  }
}
```

#### Tester la nouvelle configuration puis relancer le service

**Problème rencontré :** après le passage au backend MySQL, le test de syntaxe (`kea-dhcp4 -t`) réussissait, mais le service refusait de démarrer. Le journal (`journalctl -u kea-dhcp4-server`) affichait l’erreur « Unable to open database: Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (13) ».

![Erreur de connexion au socket MySQL](images/TP5/20-erreur-socket-mysql.png)

**Analyse :** le test de syntaxe ne se connecte pas à la base, il ne pouvait donc pas détecter ce problème. Le code 13 signifie « permission refusée ». Avec `host: localhost`, Kea se connecte à MariaDB par un fichier socket local, et le service Kea, qui tourne avec un utilisateur restreint, n’avait pas le droit d’y accéder. La commande `kea-admin`, lancée en root avec `sudo`, n’était pas concernée.

**Solution :** dans le bloc `lease-database`, on remplace `"host": "localhost"` par `"host": "127.0.0.1"`. La connexion passe alors par le réseau local (TCP, port 3306) au lieu du socket. Après redémarrage, le service est actif et le journal confirme l’ouverture de la base MySQL (`DHCPSRV_MYSQL_DB`).

![Service Kea actif avec le backend MySQL](images/TP5/21-kea-actif-mysql.png)

#### Créer un nouveau bail et vérifier qu’il est bien écrit dans MySQL

![Bail enregistré dans la table lease4](images/TP5/22-bail-dans-mysql.png)

### Interroger les baux via l’API REST

Le serveur `kea-dhcp4` ne peut pas être interrogé directement en HTTP. Pour consulter les baux par une API REST, Kea utilise une architecture en trois éléments :

- **L’agent de contrôle (`kea-ctrl-agent`) :** un service séparé qui reçoit les requêtes HTTP au format JSON, par défaut sur le port 8000. Il ne gère pas les baux lui-même : il transmet les commandes au serveur DHCP. Sur cette version d’Ubuntu, son accès est protégé par un identifiant (`kea-api`) et un mot de passe.
- **Le socket de contrôle :** un fichier de communication local entre l’agent et `kea-dhcp4`. Il doit être déclaré avec le même chemin dans la configuration des deux services.
- **Le hook `lease_cmds` :** une bibliothèque d’extension chargée par `kea-dhcp4`. Elle ajoute les commandes de gestion des baux, dont `lease4-get-all`, qui renvoie la liste de tous les baux IPv4 actifs.

#### Installation de l’agent de contrôle

![Installation de kea-ctrl-agent](images/TP5/23-installation-ctrl-agent.png)

L’installation de `kea-ctrl-agent` demande de configurer l’authentification de l’API. Sur cette version d’Ubuntu, l’agent exige par défaut un identifiant et un mot de passe. On choisit l’option `configured_password` : l’utilisateur est `kea-api`, et le mot de passe est enregistré dans le fichier `/etc/kea/kea-api-password`.

![Choix du mode d’authentification de l’API](images/TP5/24-authentification-api-1.png)

![Configuration du mot de passe de l’API](images/TP5/25-authentification-api-2.png)

#### Ajouter le socket de contrôle et le hook `lease_cmds` dans la configuration de kea-dhcp4

On ajoute dans `kea-dhcp4.conf` un socket de contrôle de type `unix` (`/run/kea/kea4-ctrl-socket`), qui permet à l’agent de transmettre des commandes à `kea-dhcp4`. On ajoute aussi le hook `libdhcp_lease_cmds.so`, qui apporte les commandes de gestion des baux, dont `lease4-get-all`. Après le test de syntaxe, on redémarre le service, qui est actif.

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s8" ]
    },
    "lease-database": {
      "type": "mysql",
      "name": "kea",
      "user": "kea",
      "password": "passer123",
      "host": "127.0.0.1",
      "port": 3306
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },
    "hooks-libraries": [
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
    ],
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [
          { "pool": "192.168.10.100 - 192.168.10.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "glsi.local" }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:a7:82:6c",
            "ip-address": "192.168.10.50",
            "hostname": "client-glsi"
          }
        ]
      }
    ]
  }
}
```

Ensuite, on vérifie le fichier de configuration et on relance le service.

![Test de la configuration et redémarrage de Kea](images/TP5/26-test-config-redemarrage-hook.png)

#### Démarrer l’agent

La commande `ls -l /run/kea/` confirme que `kea-dhcp4` a créé le socket `kea4-ctrl-socket` (type `s`). La configuration par défaut de l’agent convenait déjà : écoute HTTP sur 127.0.0.1:8000, authentification basic avec l’utilisateur `kea-api`, et le même socket vers `kea-dhcp4`. On redémarre l’agent pour qu’il prenne en compte le socket. Son statut est actif, et ses journaux confirment l’écoute HTTP sur 127.0.0.1.

![Socket de contrôle et démarrage de l’agent](images/TP5/27-demarrage-agent.png)

#### Interroger les baux avec l’API

On envoie à l’agent, avec `curl`, une requête HTTP POST authentifiée (utilisateur `kea-api`) qui contient la commande `lease4-get-all` pour le service `dhcp4`. L’agent la transmet à `kea-dhcp4` par le socket de contrôle. Grâce au hook `lease_cmds`, `kea-dhcp4` lit les baux dans la base MySQL et renvoie la réponse en JSON.

La réponse (`result` 0, « 1 IPv4 lease(s) found ») contient un bail actif : l’adresse 192.168.10.50 attribuée à la MAC `08:00:27:a7:82:6c`, avec le nom `client-glsi` défini dans la réservation et une durée de validité de 3600 secondes. Ce résultat confirme à la fois la réservation par adresse MAC, le stockage des baux dans MySQL et le bon fonctionnement de l’API REST.

![Réponse de l’API REST à lease4-get-all](images/TP5/28-api-lease4-get-all.png)
