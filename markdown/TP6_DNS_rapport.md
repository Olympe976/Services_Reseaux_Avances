# TP-6 : Mise en place d’un service DNS

## Travail à faire

Binômes · Domaine : `groupeX.lab` · Réseau : `192.168.X.0/24`

Machines : ns1 (.10, primaire), ns2 (.11, secondaire), dhcp (.5, Kea), srv-web (.20, SSH + noVNC), client1 (DHCP).

1. **Cache récursif.** Installez BIND9 sur ns1 avec un redirecteur et une ACL limitée au LAN. Lancez deux fois le même `dig` et comparez le *Query time*.
2. **Zone directe.** Créez les enregistrements SOA, NS, A (toutes les machines), CNAME (ssh, novnc → srv-web), MX et TXT. Validez avec `named-checkzone`, testez avec `dig`, puis connectez-vous par nom en SSH et noVNC.
3. **Zone inverse.** Créez les PTR des machines fixes et testez avec `dig -x`.
4. **Intégration Kea.** Distribuez par DHCP les serveurs DNS et le `domain-name`. Vérifiez sur client1, puis testez `ping srv-web` (nom court).
5. **Secondaire.** Configurez ns2 en secondaire avec `allow-transfer` et `notify`. Modifiez la zone en incrémentant le serial et vérifiez la propagation. Tentez un AXFR depuis le client. Arrêtez ns1 et vérifiez que la résolution fonctionne toujours.
6. **Sécurisation.** Protégez le transfert de zone par une clé TSIG, masquez la version de BIND, filtrez le port 53 TCP/UDP et analysez les journaux.

## Environnement de travail

Le sujet prévoit cinq machines. Le TP a été réalisé seul, avec deux VM VirtualBox existantes et une troisième obtenue par clonage. Les rôles ont donc été regroupés :

| VM | Rôle(s) | Adresse(s) sur le LAN intnet |
|---|---|---|
| `amo-srv1` (Ubuntu Desktop) | ns1, dhcp (Kea), srv-web | 192.168.10.10, 192.168.10.5, 192.168.10.20 |
| `amo-cl2` (Ubuntu Server, clone) | ns2 | 192.168.10.11 (fixe) |
| `amo-srv2` (Ubuntu Server) | client1 | 192.168.10.50 (DHCP, réservation Kea) |

Domaine : `groupe10.lab`. Réseau : `192.168.10.0/24`. Chaque VM garde une seconde carte (NAT ou pont) pour l’accès Internet.

### Configuration de la carte LAN des VM serveur

Sur les deux VM Ubuntu Server, la carte `enp0s8` (réseau interne) n’était pas configurée. Pour ne pas modifier le fichier netplan existant, on a ajouté un fichier séparé `/etc/netplan/60-lan.yaml` : IP fixe 192.168.10.11 sur `amo-cl2`, et DHCP sur `amo-srv2`.

#### Pour amo-cl2

![Fichier netplan 60-lan.yaml sur amo-cl2](images/TP6/02-netplan-amo-cl2.png)

![Adresse 192.168.10.11 sur amo-cl2](images/TP6/03-ip-amo-cl2.png)

#### Pour amo-srv2

![Fichier netplan 60-lan.yaml sur amo-srv2](images/TP6/04-netplan-amo-srv2.png)

![Adresse obtenue par DHCP sur amo-srv2](images/TP6/05-ip-amo-srv2.png)

### Adressage d’amo-srv1

L’adresse de la carte LAN passe de 192.168.10.1 à 192.168.10.10, et deux adresses sont ajoutées (.5 et .20) pour représenter les machines dhcp et srv-web. La modification est faite dans la connexion NetworkManager `tp-dhcp`, pour qu’elle soit permanente.

![Adresses .10, .5 et .20 sur amo-srv1](images/TP6/06-adresses-amo-srv1.png)

On redémarre ensuite Kea et on vérifie son statut.

![Redémarrage et statut de Kea](images/TP6/07-redemarrage-kea.png)

## Étape 1 : Installer BIND9 sur ns1 avec un redirecteur et une ACL limitée au LAN

La configuration de la séance précédente (domaine `glsi.local`) a d’abord été sauvegardée dans `/etc/bind.bak-glsi`, puis ses zones ont été retirées de `named.conf.local`.

Le fichier `/etc/bind/named.conf.options` a été réécrit :

```
acl "lan" {
    127.0.0.1;
    192.168.10.0/24;
};
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.10.10; };
    listen-on-v6 { none; };
    allow-query { lan; };
    recursion yes;
    allow-recursion { lan; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    dnssec-validation auto;
};
```

- une ACL nommée `lan` regroupe la machine locale et le réseau 192.168.10.0/24 ;
- le serveur n’écoute que sur 127.0.0.1 et sur 192.168.10.10, l’adresse du rôle ns1 ;
- les requêtes et la récursion sont réservées à l’ACL `lan`, pour que le serveur ne serve pas de relais ouvert ;
- les requêtes vers l’extérieur sont transmises aux redirecteurs 8.8.8.8 et 1.1.1.1.

La syntaxe est validée avec `named-checkconf`, puis le service est redémarré.

![Validation avec named-checkconf et redémarrage de BIND](images/TP6/08-named-checkconf-redemarrage.png)

![Statut du service BIND](images/TP6/09-statut-bind.png)

**Problème :** `ss -tulnp` montrait que BIND écoutait aussi sur toutes les adresses IPv6 de la machine, y compris celles des cartes NAT et host-only. En effet, `listen-on` ne concerne que l’IPv4.

**Solution :** ajout de `listen-on-v6 { none; };`. BIND n’écoute plus que sur 127.0.0.1:53 et 192.168.10.10:53.

![BIND n’écoute plus que sur 127.0.0.1 et 192.168.10.10](images/TP6/10-ecoute-bind.png)

**Test du cache :** la même requête `dig @192.168.10.10 www.esp.sn` est lancée deux fois depuis le client. La première prend 215 ms, car ns1 doit interroger un redirecteur. La seconde prend 2 ms : la réponse vient du cache de ns1, et le délai restant correspond au trajet sur le réseau local.

Le TTL passe de 86400 à 86377 secondes, soit exactement les 23 secondes écoulées entre les deux requêtes : c’est le temps restant avant que l’entrée ne soit supprimée du cache. Le drapeau `ra` et la réponse obtenue depuis le client confirment que la récursion est autorisée pour le LAN.

![Première requête dig : 215 ms](images/TP6/11-dig-premiere-requete.png)

![Seconde requête dig servie par le cache : 2 ms](images/TP6/12-dig-requete-en-cache.png)

## Étape 2 : Zone directe groupe10.lab

> Créez les enregistrements SOA, NS, A (toutes les machines), CNAME (ssh, novnc → srv-web), MX et TXT. Validez avec `named-checkzone`, testez avec `dig`, puis connectez-vous par nom en SSH et noVNC.

La zone est déclarée dans `/etc/bind/named.conf.local`, avec ns1 comme serveur primaire (`type master`) :

```
zone "groupe10.lab" {
    type master;
    file "/etc/bind/zones/db.groupe10.lab";
};
```

Le fichier `/etc/bind/zones/db.groupe10.lab` contient :

- le SOA, avec un numéro de série au format AAAAMMJJnn (`2026121601`), qui devra être augmenté à chaque modification ;
- deux NS, ns1 et ns2 ;
- un A pour chaque machine du plan d’adressage ;
- deux CNAME, `ssh` et `novnc`, alias de `srv-web` ;
- un MX de priorité 10 vers `srv-web`. Un MX doit pointer vers un nom qui possède un enregistrement A, jamais vers un alias ;
- un TXT descriptif.

```
$TTL 86400
@   IN  SOA  ns1.groupe10.lab. admin.groupe10.lab. (
             2026121601 ; Serial
             3600       ; Refresh
             900        ; Retry
             604800     ; Expire
             3600 )     ; Negative Cache TTL
; Serveurs de noms
@        IN  NS     ns1.groupe10.lab.
@        IN  NS     ns2.groupe10.lab.
; Messagerie et texte
@        IN  MX 10  srv-web.groupe10.lab.
@        IN  TXT    "TP DNS groupe10 L3 GLSI ESP UCAD"
; Machines
ns1      IN  A      192.168.10.10
ns2      IN  A      192.168.10.11
dhcp     IN  A      192.168.10.5
srv-web  IN  A      192.168.10.20
client1  IN  A      192.168.10.50
; Alias
ssh      IN  CNAME  srv-web
novnc    IN  CNAME  srv-web
```

La zone est validée avec `named-checkzone` (`loaded serial 2026121601`, `OK`), puis BIND est redémarré. Le journal confirme que la zone est chargée et que BIND envoie déjà des notifications aux serveurs déclarés en NS.

![Validation de la zone directe avec named-checkzone](images/TP6/13-named-checkzone-directe.png)

![Journal : zone chargée et notifications envoyées](images/TP6/14-journal-zone-chargee.png)

Depuis le client, `dig @192.168.10.10 srv-web.groupe10.lab` renvoie 192.168.10.20 avec le drapeau `aa` (*authoritative answer*) : ns1 répond en tant que serveur faisant autorité, et non depuis son cache. Les CNAME, NS, MX et TXT renvoient bien les valeurs attendues.

![dig srv-web.groupe10.lab avec le drapeau aa](images/TP6/15-dig-srv-web.png)

![Requêtes CNAME, NS, MX et TXT](images/TP6/16-dig-cname-ns-mx-txt.png)

**Connexion SSH par nom.** Comme Kea distribue encore d’anciens serveurs DNS, le client est temporairement configuré pour utiliser ns1 avec `resolvectl`. Cette commande ne modifie aucun fichier :

```bash
sudo resolvectl dns enp0s8 192.168.10.10
sudo resolvectl domain enp0s8 '~groupe10.lab'
```

Le domaine de routage `~groupe10.lab` envoie vers ns1 uniquement les noms de ce domaine, et le reste continue de passer par le DNS de la connexion Internet. `resolvectl query ssh.groupe10.lab` confirme que le système résout le nom en 192.168.10.20, via le CNAME `srv-web.groupe10.lab`.

![Configuration de resolvectl sur le client](images/TP6/17-resolvectl-config-client.png)

![resolvectl query ssh.groupe10.lab](images/TP6/18-resolvectl-query-ssh.png)

La commande `ssh mahuna@ssh.groupe10.lab` ouvre ensuite une session sur le serveur. L’empreinte ED25519 affichée à la première connexion (`SHA256:AvJ4cej1...`) est identique à celle relevée sur `amo-srv1`, et `hostname` renvoie `amo-srv1` : le nom mène bien à la bonne machine.

![Connexion SSH par nom](images/TP6/19-ssh-par-nom.png)

**Connexion noVNC par nom.** Le serveur VNC et noVNC ne démarrent pas automatiquement. On les relance sur `amo-srv1`.

![Relance du serveur VNC](images/TP6/20-relance-vnc.png)

![Relance de noVNC](images/TP6/21-relance-novnc.png)

Depuis le client, `curl -I http://novnc.groupe10.lab:6080/vnc.html` renvoie `HTTP/1.1 200 OK`, avec l’en-tête `Server: WebSockify` : la page noVNC est accessible par son nom.

![curl vers novnc.groupe10.lab](images/TP6/22-curl-novnc-par-nom.png)

Comme le client n’a pas d’interface graphique, l’affichage est vérifié depuis Windows avec un tunnel SSH qui passe par le client :

```bash
ssh -L 6080:novnc.groupe10.lab:6080 mahuna@192.168.1.47
```

Le nom `novnc.groupe10.lab` est résolu par `amo-srv2`, via ns1. Le navigateur de Windows ouvre ensuite `http://localhost:6080/vnc.html`.

![Tunnel SSH vers novnc.groupe10.lab](images/TP6/23-tunnel-ssh-novnc.png)

**Problème :** la connexion aboutit, mais l’écran reste noir. Le journal VNC montre une image d’une seule couleur unie : le bureau XFCE ne s’affiche pas, car il entre en conflit avec la session GNOME ouverte sur la console de la VM (problème déjà rencontré lors du [TP VNC](TP3_VNC_rapport.md)).

**Solution :** déconnexion de la session graphique locale d’`amo-srv1`. Le bureau s’affiche alors normalement dans noVNC.

![Bureau affiché dans noVNC](images/TP6/24-bureau-novnc.png)

## Étape 3 : Zone inverse 10.168.192.in-addr.arpa

La zone inverse permet de retrouver un nom à partir d’une adresse IP. Son nom est l’adresse du réseau écrite à l’envers, suivie de `.in-addr.arpa`. Elle est déclarée dans `named.conf.local` (`type master`) et décrite dans `/etc/bind/zones/db.192.168.10`.

`named.conf.local` :

```
zone "10.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.10";
};
```

`db.192.168.10` :

```
$TTL 86400
@   IN  SOA  ns1.groupe10.lab. admin.groupe10.lab. (
             2026121601 ; Serial
             3600       ; Refresh
             900        ; Retry
             604800     ; Expire
             3600 )     ; Negative Cache TTL
@    IN  NS   ns1.groupe10.lab.
@    IN  NS   ns2.groupe10.lab.
5    IN  PTR  dhcp.groupe10.lab.
10   IN  PTR  ns1.groupe10.lab.
11   IN  PTR  ns2.groupe10.lab.
20   IN  PTR  srv-web.groupe10.lab.
```

Chaque enregistrement PTR associe le dernier octet d’une adresse au nom complet de la machine. Seules les machines à adresse fixe sont déclarées : dhcp (.5), ns1 (.10), ns2 (.11) et srv-web (.20). Le client, qui obtient son adresse par DHCP, n’a pas de PTR.

La zone est validée avec `named-checkzone 10.168.192.in-addr.arpa ...` (`OK`), puis le service est redémarré.

![Validation de la zone inverse](images/TP6/25-named-checkzone-inverse.png)

![Redémarrage de BIND](images/TP6/26-redemarrage-bind-inverse.png)

Depuis le client, `dig -x 192.168.10.20` renvoie `srv-web.groupe10.lab.` avec le drapeau `aa`. Les adresses .5, .10 et .11 renvoient respectivement dhcp, ns1 et ns2. Une adresse sans PTR (192.168.10.127) renvoie `NXDOMAIN` : la zone ne répond que pour les adresses déclarées.

![dig -x 192.168.10.20](images/TP6/27-dig-x-srv-web.png)

![Résolution inverse des autres adresses et NXDOMAIN](images/TP6/28-dig-x-autres-adresses.png)

## Étape 4 : Intégration avec Kea (DHCP)

Le serveur Kea mis en place lors du [TP DHCP](TP5_DHCP_rapport.md) distribuait encore les options de l’ancien environnement. La configuration est d’abord sauvegardée (`kea-dhcp4.conf.bak-tp5`), puis trois modifications sont apportées à `/etc/kea/kea-dhcp4.conf` :

- **interface d’écoute :** `enp0s8/192.168.10.5`, l’adresse du rôle dhcp. Kea n’ouvre plus qu’un point d’écoute ;
- **options distribuées :** les serveurs DNS deviennent ns1 et ns2 (192.168.10.10 et 192.168.10.11). Le domaine (`domain-name`) et la liste de recherche (`domain-search`) deviennent `groupe10.lab`. L’option `routers` est supprimée, ce qui corrige le problème de double route par défaut ;
- **réservation :** le nom associé à la MAC du client devient `client1`.

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [
        "enp0s8/192.168.10.5"
      ]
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
          {
            "pool": "192.168.10.100 - 192.168.10.200"
          }
        ],
        "option-data": [
          {
            "name": "domain-name-servers",
            "data": "192.168.10.10, 192.168.10.11"
          },
          {
            "name": "domain-name",
            "data": "groupe10.lab"
          },
          {
            "name": "domain-search",
            "data": "groupe10.lab"
          }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:a7:82:6c",
            "ip-address": "192.168.10.50",
            "hostname": "client1"
          }
        ]
      }
    ]
  }
}
```

La syntaxe est validée avec `kea-dhcp4 -t`, puis le service est redémarré.

![Validation de la configuration Kea](images/TP6/29-kea-test-config.png)

![Redémarrage de Kea](images/TP6/30-kea-redemarrage.png)

**Vérification sur le client.** La demande DHCP est relancée avec `sudo networkctl reconfigure enp0s8`. Le client garde l’adresse 192.168.10.50 (réservation), et sa table de routage ne contient plus qu’une seule route par défaut, celle de la connexion Internet.

![Adresse et routes du client après la nouvelle demande DHCP](images/TP6/31-client-adresse-routes.png)

**Problème :** `resolvectl status` affichait encore le DNS et le domaine réglés à la main à l’étape 2. Les réglages faits avec `resolvectl` restent prioritaires, même après une nouvelle demande DHCP.

**Solution :** `sudo resolvectl revert enp0s8` efface ces réglages, puis la demande DHCP est relancée. Le client utilise alors les valeurs fournies par Kea : serveurs DNS 192.168.10.10 et 192.168.10.11, domaine de recherche `groupe10.lab`, confirmé par `networkctl status`.

**Test du nom court.** `ping -c 3 srv-web` est complété automatiquement en `srv-web.groupe10.lab` (192.168.10.20), avec 0 % de perte : le domaine de recherche distribué par DHCP est bien pris en compte.

![ping du nom court srv-web](images/TP6/32-ping-nom-court.png)

## Étape 5 : Serveur secondaire ns2

BIND est installé sur `amo-cl2` (ns2, 192.168.10.11). Son fichier `named.conf.options` reprend celui de ns1, avec deux différences : l’écoute sur 192.168.10.11, et `allow-transfer { none; }`, pour que ns2 ne redistribue pas les zones qu’il reçoit. La récursion est nécessaire sur ns2, car Kea le distribue comme second serveur DNS : il doit pouvoir résoudre aussi les noms Internet si ns1 tombe.

```
acl "lan" {
    127.0.0.1;
    192.168.10.0/24;
};
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.10.11; };
    listen-on-v6 { none; };
    allow-query { lan; };
    recursion yes;
    allow-recursion { lan; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    allow-transfer { none; };
    dnssec-validation auto;
};
```

![Configuration de BIND sur ns2](images/TP6/33-bind-ns2-options.png)

Côté ns1, chaque zone reçoit trois directives : `allow-transfer { 192.168.10.11; }` (seul ns2 peut obtenir une copie), `notify yes` et `also-notify { 192.168.10.11; }` (ns2 est prévenu de chaque modification). Un `dig AXFR` lancé depuis ns2 renvoie les 13 enregistrements de la zone, transférés en TCP.

```
zone "groupe10.lab" {
    type master;
    file "/etc/bind/zones/db.groupe10.lab";
    allow-transfer { 192.168.10.11; };
    notify yes;
    also-notify { 192.168.10.11; };
};
zone "10.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.10";
    allow-transfer { 192.168.10.11; };
    notify yes;
    also-notify { 192.168.10.11; };
};
```

![Autorisation des transferts sur ns1](images/TP6/34-config-transfert-ns1.png)

![dig AXFR depuis ns2 : 13 enregistrements](images/TP6/35-axfr-depuis-ns2.png)

Côté ns2, les deux zones sont déclarées en `type slave`, avec ns1 comme serveur primaire. Le journal confirme les deux transferts (`Transfer status: success`). ns2 répond avec le drapeau `aa` et le même serial que ns1. Il résout aussi les noms Internet.

```
zone "groupe10.lab" {
    type slave;
    file "/var/cache/bind/db.groupe10.lab";
    masters { 192.168.10.10; };
};
zone "10.168.192.in-addr.arpa" {
    type slave;
    file "/var/cache/bind/db.192.168.10";
    masters { 192.168.10.10; };
};
```

![Redémarrage de BIND sur ns2 et premiers transferts](images/TP6/36-redemarrage-ns2-transferts.png)

![Journal de ns2 : transferts réussis](images/TP6/37-journal-transferts-ns2.png)

![ns2 répond avec le drapeau aa](images/TP6/38-dig-ns2-aa.png)

![Serial de ns2 et résolution d’un nom Internet](images/TP6/39-ns2-serial-internet.png)

**Propagation.** Sur ns1, on ajoute l’alias `www → srv-web` et on passe le serial à `2026121602`, puis on recharge la zone avec `rndc reload groupe10.lab`.

![Ajout de l’alias www et nouveau serial](images/TP6/40-modification-zone-serial.png)

![Rechargement de la zone avec rndc reload](images/TP6/41-rndc-reload.png)

Le journal de ns2 montre, dans la même seconde, la réception du NOTIFY venant de 192.168.10.10 et le transfert de la nouvelle version (14 enregistrements). Le client obtient le nouveau serial et le nouvel alias en interrogeant ns2. Sans l’augmentation du serial, ns2 aurait gardé l’ancienne version.

![Journal de ns2 : NOTIFY et transfert](images/TP6/42-journal-notify-ns2.png)

![Le client obtient le nouveau serial depuis ns2](images/TP6/43-client-nouveau-serial.png)

**AXFR depuis le client.** `dig AXFR` vers ns1 et vers ns2 renvoie `Transfer failed`. Le journal de ns1 enregistre le refus : `zone transfer 'groupe10.lab/AXFR/IN' denied`, venant de 192.168.10.50.

![AXFR refusé depuis le client](images/TP6/44-axfr-client-refuse.png)

![Journal de ns1 : transfert refusé](images/TP6/45-journal-axfr-refuse.png)

**Panne de ns1.** BIND est arrêté sur ns1, et le cache du client est vidé. Une requête directe vers ns1 échoue (`connection refused`), mais `ping srv-web` fonctionne toujours. `resolvectl` montre que le client a basculé automatiquement sur `Current DNS Server: 192.168.10.11`.

![Arrêt de BIND sur ns1](images/TP6/46-arret-ns1.png)

![Le client bascule sur ns2](images/TP6/47-basculement-ns2.png)

## Étape 6 : Sécurisation

### Prérequis : l’heure des serveurs

Une signature TSIG contient l’heure à laquelle le message a été signé. Le serveur qui la reçoit la refuse si l’écart avec sa propre horloge dépasse 5 minutes. Les horloges de ns1 et ns2 sont donc vérifiées avec `timedatectl` avant de configurer TSIG.

![Heure de ns1](images/TP6/48-heure-ns1.png)

![Heure de ns2](images/TP6/49-heure-ns2.png)

**Problème :** ns1 était synchronisé par NTP, mais pas ns2. En lançant la commande au même moment sur les deux machines, ns2 avait environ 3 min 30 s de retard sur ns1. C’est sous la limite de TSIG, mais l’horloge aurait continué à dériver.

**Solution :** activation de la synchronisation NTP sur ns2 avec `sudo timedatectl set-ntp true`. `timedatectl` affiche ensuite `System clock synchronized: yes` et `NTP service: active`.

![Synchronisation NTP activée sur ns2](images/TP6/50-ntp-ns2-active.png)

### Protection des transferts par TSIG

Avec un `allow-transfer` basé sur l’adresse IP, une machine qui usurperait l’adresse de ns2 pourrait obtenir la zone. TSIG ajoute une clé secrète partagée : chaque transfert est signé, et ns1 refuse toute demande non signée.

La clé est générée sur ns1 avec `tsig-keygen -a hmac-sha256 cle-ns1-ns2`, et enregistrée dans `/etc/bind/tsig.key` (propriétaire root, groupe bind, droits 640). Le secret n’est donc lisible ni par les autres utilisateurs, ni dans `named.conf.local`.

![Génération de la clé TSIG](images/TP6/51-generation-cle-tsig.png)

![Droits du fichier tsig.key](images/TP6/52-droits-cle-tsig.png)

Le fichier est inclus dans la configuration (`include`), et `allow-transfer` devient `{ key cle-ns1-ns2; }` dans les deux zones.

![Configuration TSIG sur ns1](images/TP6/53-config-tsig-ns1.png)

Après rechargement, la même demande d’AXFR depuis ns2, sans clé, est refusée (`Transfer failed`) : l’adresse IP seule ne suffit plus.

![Rechargement de ns1](images/TP6/54-rechargement-tsig.png)

![AXFR sans clé refusé](images/TP6/55-axfr-sans-cle-refuse.png)

La clé est recopiée à l’identique sur ns2, avec les mêmes droits. Un AXFR signé à la main renvoie la zone complète, suivie d’un enregistrement TSIG : c’est la signature de la réponse de ns1, vérifiée avec succès (`NOERROR`).

![AXFR signé avec la clé TSIG](images/TP6/56-axfr-signe.png)

Enfin, dans `named.conf.local` de ns2, la directive `server 192.168.10.10 { keys { cle-ns1-ns2; }; };` signe automatiquement tous les échanges de ns2 avec ns1. Un transfert forcé (`rndc retransfer groupe10.lab`) montre dans le journal `connected using 192.168.10.10#53 TSIG cle-ns1-ns2`, puis `Transfer status: success`.

![Directive server sur ns2](images/TP6/57-config-server-ns2.png)

![Transfert forcé signé par TSIG](images/TP6/58-retransfer-tsig.png)

### Masquage de la version

Par défaut, BIND indique son numéro de version exact à qui le demande (requête `version.bind` en classe CHAOS). Cette information aide un attaquant à chercher les failles connues de cette version. L’option `version "non disponible";` est ajoutée dans `named.conf.options` sur ns1 et ns2. Depuis le client, `dig @<serveur> version.bind CHAOS TXT +short` renvoie désormais `"non disponible"` pour les deux serveurs.

![Masquage de la version (1)](images/TP6/59-masquage-version-1.png)

![Masquage de la version (2)](images/TP6/60-masquage-version-2.png)

![Masquage de la version (3)](images/TP6/61-masquage-version-3.png)

![Masquage de la version (4)](images/TP6/62-masquage-version-4.png)

### Filtrage du port 53

Le pare-feu `ufw` est activé sur ns1 et ns2, avec une politique par défaut qui refuse tout le trafic entrant et autorise le trafic sortant (les réponses aux requêtes émises par le serveur restent acceptées). SSH (22/tcp) est ouvert en premier, pour ne pas perdre l’accès d’administration. Le port 53 est ouvert en UDP (requêtes) et en TCP (transferts de zone, réponses volumineuses), uniquement depuis le LAN 192.168.10.0/24. Sur ns1, le DHCP (67/udp, sur `enp0s8`) et noVNC (6080/tcp, depuis le LAN) restent ouverts.

![Règles ufw (1)](images/TP6/63-regles-ufw-1.png)

![Règles ufw (2)](images/TP6/64-regles-ufw-2.png)

![Règles ufw (3)](images/TP6/65-regles-ufw-3.png)

Après activation, le client résout toujours via ns1 et ns2, et le transfert signé entre ns1 et ns2 réussit à travers les deux pare-feu. BIND n’écoute déjà que sur le LAN (`listen-on`) : le pare-feu constitue une seconde barrière, indépendante de la configuration de BIND (défense en profondeur).

![Résolution depuis le client avec le pare-feu actif](images/TP6/66-resolution-avec-pare-feu.png)

![Transfert signé à travers les pare-feu](images/TP6/67-transfert-avec-pare-feu.png)

Pour vérifier le filtrage, une requête DNS est envoyée depuis Windows, qui est relié à ns1 par le réseau host-only (hors LAN) : `Resolve-DnsName srv-web.groupe10.lab -Server 192.168.56.107`. Elle échoue (délai expiré).

![Requête DNS depuis Windows bloquée](images/TP6/68-requete-windows-bloquee.png)

Le journal du noyau montre que chaque tentative a été bloquée par `ufw`. Windows a réessayé plusieurs fois, avec deux ports source différents, et tous les paquets ont été rejetés.

![Journal du noyau : paquets bloqués par ufw](images/TP6/69-journal-ufw-block.png)

### Analyse des journaux

BIND écrit ses événements dans le journal système (`journalctl -u named`). L’enregistrement de chaque requête est activé temporairement avec `rndc querylog on`.

Chaque ligne indique alors l’adresse du client, le nom demandé, le type d’enregistrement et des drapeaux : `+` pour la récursion demandée, `E(0)` pour EDNS, `K` pour la présence d’un cookie DNS. Il est désactivé ensuite (`rndc querylog off`), car il produirait un volume important en production.

Un filtrage du journal de la journée (`denied`, `TSIG`, `notify`, `timed out`) retrace la sécurisation :

- le refus de l’AXFR demandé par le client (192.168.10.50) ;
- le refus de l’AXFR demandé par ns2 (192.168.10.11) sans clé, juste après l’activation de TSIG ;
- les transferts suivants de ns2, acceptés et identifiés par `key cle-ns1-ns2` et `TSIG cle-ns1-ns2`.

Côté pare-feu, le journal du noyau (`journalctl -k`) enregistre les paquets refusés par `ufw` (`[UFW BLOCK]`), avec l’interface d’entrée, l’adresse source et le port visé, comme vu plus haut.

![Filtrage du journal de BIND](images/TP6/70-analyse-journaux.png)
