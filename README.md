# Services Réseaux Avancés - Travaux pratiques

**Université Cheikh Anta Diop**  
**École Supérieure Polytechnique**  
**Département Génie Informatique**  
**L3 GLSI A**  
**Année universitaire : 2026-2027**  
**Enseignant :** Dr Keba GUEYE

## Membres du binôme

- Mahuna Olympe ATCHATIN
- Adja Sira Diop

## Liste des TP

| N° | Titre | Réalisé par | Rapport |
|---|---|---|---|
| 1 | Mise en place du protocole SSH | Mahuna Olympe ATCHATIN, Adja Sira Diop | [TP1_SSH_rapport.md](markdown/TP1_SSH_rapport.md) |
| 2 | Configuration et utilisation de Remote Desktop Protocol (RDP) | Mahuna Olympe ATCHATIN | [TP2_RDP_rapport.md](markdown/TP2_RDP_rapport.md) |
| 3 | Configuration et utilisation de VNC | Mahuna Olympe ATCHATIN | [TP3_VNC_rapport.md](markdown/TP3_VNC_rapport.md) |
| 4 | Mise en place d’un accès noVNC via un navigateur web | Mahuna Olympe ATCHATIN | [TP4_noVNC_rapport.md](markdown/TP4_noVNC_rapport.md) |
| 5 | Mise en place d’un serveur DHCP (Kea) | Mahuna Olympe ATCHATIN | [TP5_DHCP_rapport.md](markdown/TP5_DHCP_rapport.md) |
| 6 | Mise en place d’un service DNS (BIND9) | Mahuna Olympe ATCHATIN | [TP6_DNS_rapport.md](markdown/TP6_DNS_rapport.md) |

## Organisation du dépôt

- `markdown/TPn_<SUJET>_rapport.md` : rapport du TP n
- `markdown/images/TPn/` : captures d'écran du TP n
- `config/<service>/` : fichiers de configuration des services

## Fichiers de configuration

| Fichier dans le dépôt | Service | Machine et rôle | Chemin d’origine sur la machine |
|---|---|---|---|
| [config/dhcp-kea/kea-dhcp4.conf](config/dhcp-kea/kea-dhcp4.conf) | DHCP (Kea) | amo-srv1 / dhcp 192.168.10.5 | `/etc/kea/kea-dhcp4.conf` |
| [config/dns-bind/ns1-primaire/named.conf.options](config/dns-bind/ns1-primaire/named.conf.options) | DNS (BIND9), serveur primaire | amo-srv1 / ns1 192.168.10.10 | `/etc/bind/named.conf.options` |
| [config/dns-bind/ns1-primaire/named.conf.local](config/dns-bind/ns1-primaire/named.conf.local) | DNS (BIND9), serveur primaire | amo-srv1 / ns1 192.168.10.10 | `/etc/bind/named.conf.local` |
| [config/dns-bind/ns1-primaire/zones/db.groupe10.lab](config/dns-bind/ns1-primaire/zones/db.groupe10.lab) | DNS (BIND9), zone directe `groupe10.lab` | amo-srv1 / ns1 192.168.10.10 | `/etc/bind/zones/db.groupe10.lab` |
| [config/dns-bind/ns1-primaire/zones/db.192.168.10](config/dns-bind/ns1-primaire/zones/db.192.168.10) | DNS (BIND9), zone inverse `10.168.192.in-addr.arpa` | amo-srv1 / ns1 192.168.10.10 | `/etc/bind/zones/db.192.168.10` |
| [config/dns-bind/ns2-secondaire/named.conf.options](config/dns-bind/ns2-secondaire/named.conf.options) | DNS (BIND9), serveur secondaire | amo-cl2 / ns2 192.168.10.11 | `/etc/bind/named.conf.options` |
| [config/dns-bind/ns2-secondaire/named.conf.local](config/dns-bind/ns2-secondaire/named.conf.local) | DNS (BIND9), serveur secondaire | amo-cl2 / ns2 192.168.10.11 | `/etc/bind/named.conf.local` |
| [config/acces-ssh/sshd_config](config/acces-ssh/sshd_config) | SSH (OpenSSH) | amo-srv1 (toutes ses adresses) / srv-web 192.168.10.20 dans le TP DNS | `/etc/ssh/sshd_config` |

Le mot de passe de la base Kea est masqué (`********`) et la clé TSIG (`/etc/bind/tsig.key`) n’est pas versionnée.
Les fichiers sont mis à jour à chaque TP, et l’historique Git garde les versions précédentes.
