- Charlier Thomas
- Sofiane Amqrane

> La partie pratique de ce wiki (sections 1 à 8), y compris la description et l'analyse des captures d'écran, a été mise en forme avec l'aide de l'assistant Claude (Anthropic), à partir des manipulations, des sorties de commandes et des captures d'écran des étudiants. La synthèse théorique (section 9) est à rédiger par les étudiants, voir la section 11.

# TP05 : Supervision SNMP avec LibreNMS

## 1. Objectif

Installer un serveur **LibreNMS**, lui faire superviser les deux hyperviseurs Proxmox du groupe (`hyps0401` et `hyps0402`) en SNMP, capturer le trafic SNMP avec Wireshark, puis documenter le tout de façon à ce qu'un débutant puisse reproduire l'infrastructure avec ce seul document.

**Prérequis** : accès au Proxmox `hyps0401` (shell root), accès VPN depuis le poste de travail, VLAN 40 (`10.4.0.0/24`) opérationnel derrière pfSense.

## 2. Infrastructure

### 2.1 Machines

| Élément | Valeur |
|---|---|
| Serveur de supervision | Conteneur LXC **102** `librenms`, hébergé sur `hyps0401` |
| Système | Debian 13 « trixie », conteneur non privilégié |
| Ressources | 2 cœurs, 2 Go de RAM, 512 Mo de swap, disque de 16 Go sur `LVM-SAN` |
| Réseau du LXC | Bridge `vmNet`, **VLAN 40**, IP `10.4.0.20/24`, passerelle `10.4.0.254` (pfSense), DNS `10.4.0.10` |
| Hôte supervisé 1 | `hyps0401`, interface de gestion `vmbr0` : `172.31.80.4/24` |
| Hôte supervisé 2 | `hyps0402`, interface de gestion `vmbr0` : `172.31.80.104/24` |
| Pare-feu | pfSense `fwns0401`, interface sur le réseau de gestion : `172.31.80.204` |

### 2.2 Schéma

```
 Poste (VPN) ──► http://10.4.0.20          interface web LibreNMS

  VLAN 40 (10.4.0.0/24)                      réseau de gestion (172.31.80.0/24)
 ┌────────────────────┐    10.4.0.254     ┌───────────┐  172.31.80.204  ┌─────────────────────┐
 │ LXC 102  LibreNMS  │ ────────────────► │  pfSense  │ ──────────────► │ hyps0401 172.31.80.4│
 │ 10.4.0.20          │   requêtes SNMP   │ fwns0401  │                 │ hyps0402 .80.104    │
 │                    │ ◄──────────────── │           │ ◄────────────── │  (agent snmpd)      │
 └────────────────────┘   UDP 161         └───────────┘   réponses      └─────────────────────┘
```

LibreNMS (le *manager*) interroge les agents `snmpd` des Proxmox sur le port UDP 161. Les réponses reviennent par le même chemin (voir la section 7 : une route de retour a dû être ajoutée).

### 2.3 Choix : LXC plutôt que VM

L'énoncé autorise plusieurs méthodes (paquets sur une distribution Linux, conteneur Docker, adaptation de l'OVA). Nous avons choisi un **conteneur LXC** : plus léger qu'une VM et sans réglage particulier (le nesting n'est nécessaire que pour Docker). LibreNMS y est installé en natif, sans Docker.

## 3. Création du conteneur et installation de LibreNMS

Le conteneur a été créé avec le script communautaire « **LibreNMS LXC** » (projet *community-scripts / ProxmoxVE*). Le script crée le conteneur Debian 13 et installe LibreNMS et ses dépendances ; nous avons ensuite **vérifié chaque composant** à la main.

La commande est à lancer dans le shell du Proxmox qui héberge le conteneur (`hyps0401`) :

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/librenms.sh)"
```

![Page du script communautaire LibreNMS](images/tp05-script-communautaire.png)

Le script propose les paramètres du conteneur (mode avancé) : type non privilégié, ressources, bridge `vmNet`, IP `10.4.0.20/24`. Voici le récapitulatif affiché avant la création :

![Récapitulatif de la configuration du conteneur](images/tp05-lxc-resume.png)

Déroulement de la création (téléchargement du modèle Debian 13, création du conteneur 102, test du réseau) :

![Création du conteneur par le script](images/tp05-creation-lxc.png)

### 3.1 Configuration du conteneur

Le récapitulatif ne montre pas le VLAN ni la passerelle, il faut donc les contrôler sur `hyps0401` :

```bash
pct config 102
```

Lignes importantes de la sortie :

```
cores: 2
memory: 2048
rootfs: LVM-SAN:vm-102-disk-0,size=16G
net0: name=eth0,bridge=vmNet,gw=10.4.0.254,hwaddr=BC:24:11:A3:F6:E4,ip=10.4.0.20/24,ip6=auto,tag=40,type=veth
nameserver: 10.4.0.10
unprivileged: 1
features: keyctl=1
```

Points à contrôler : `tag=40` (VLAN), `gw=10.4.0.254` (passerelle) et l'absence de `firewall=1` (pare-feu Proxmox désactivé sur cette interface).

### 3.2 Vérification du réseau du conteneur

Entrer dans le conteneur avec `pct enter 102`, puis :

```bash
ping -c 2 10.4.0.254      # passerelle pfSense
ping -c 2 8.8.8.8         # accès Internet
ping -c 2 debian.org      # résolution DNS
```

```
64 bytes from 10.4.0.254: icmp_seq=1 ttl=64 time=0.357 ms
64 bytes from 10.4.0.254: icmp_seq=2 ttl=64 time=0.332 ms
2 packets transmitted, 2 received, 0% packet loss

64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=2.96 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=116 time=2.95 ms
2 packets transmitted, 2 received, 0% packet loss

64 bytes from 151.101.66.132: icmp_seq=1 ttl=54 time=5.66 ms
64 bytes from 151.101.66.132: icmp_seq=2 ttl=54 time=5.57 ms
2 packets transmitted, 2 received, 0% packet loss
```

### 3.3 Vérification de LibreNMS

```bash
ls /opt/librenms
systemctl status nginx mariadb --no-pager
```

```
alerts.php             config                doc                  misc                              poller.php         services-wrapper.py
app                    config.php.default    html                 mkdocs.yml                        poller-wrapper.py  snmpd.conf.example
artisan                config_to_json.php    includes             package.json                      publiccode.yml     snmp-scan.py
AUTHORS.md             CONTRIBUTING.md       irc.php              package-lock.json                 README.md          snmptrap.php
billing-calculate.php  cronic                lang                 phpstan-baseline-deprecated.neon  rector.php         storage
bootstrap              daily.php             LibreNMS             phpstan-deprecated.neon           renamehost.php     syslog.php
cache                  daily.sh              librenms-service.py  phpstan-legacy.neon               requirements.txt   tests
CHANGELOG.md           database              licenses             phpstan.neon                      resources          validate.php
check-services.php     delhost.php           LICENSE.txt          phpunit.xml                       routes             vendor
CODE_OF_CONDUCT.md     discovery.php         lnms                 ping.php                          rrd                vite.config.mjs
composer.json          discovery-wrapper.py  logs                 pint.json                         scripts
composer.lock          dist                  mibs                 poll-billing.php                  SECURITY.md
```

```
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-30 15:21:48 CET; 6min ago
   Main PID: 31540 (nginx)
[...]
● mariadb.service - MariaDB 11.8.9 database server
     Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-30 15:20:52 CET; 7min ago
   Main PID: 29989 (mariadbd)
[...]
```

L'interface web répond sur `http://10.4.0.20` :

![Page de connexion de LibreNMS](images/tp05-librenms-login.png)

### 3.4 Composants installés

>  **Partie faite par les etudiants** :
>
> ```bash
> systemctl list-units --type=service --state=running | grep -E "nginx|php|mariadb|snmp"
> id librenms
> cat /etc/cron.d/librenms
> ls /etc/nginx/sites-enabled/ /etc/nginx/conf.d/
> ```
>
> | Composant | Rôle dans LibreNMS |
> |---|---|
> | nginx | Serveur web qui héberge l'interface graphique de LibreNMS et traite les requêtes HTTP/HTTPS. |
> | PHP (php-fpm) | Exécute le code PHP de LibreNMS côté serveur et génère les pages dynamiques de l'interface web. |
> | MariaDB | Base de données qui stocke les informations sur les équipements surveillés. |
> | Utilisateur `librenms` |Compte système dédié à LibreNMS, utilisé pour exécuter les scripts et gérer les fichiers de l'application avec les bonnes permissions. |
> | Tâche planifiée (cron) | Automatise l'exécution périodique des tâches de LibreNMS, notamment la collecte des données,. |
> | RRD (`/opt/librenms/rrd`) | Stocke les données historiques de supervision sous forme de fichiers Round Robin Database (RRD). |

### 3.5 Compte d'administration

D'après la page du script, les identifiants de l'administrateur sont enregistrés dans `~/librenms.creds` à l'intérieur du conteneur (`cat ~/librenms.creds`). Nous avons de notre côté créé notre compte en ligne de commande (la commande demande un mot de passe) :

```bash
su librenms -s /bin/bash -c "cd /opt/librenms && ./lnms user:add admin --role=admin"
```

## 4. Configuration de l'agent SNMP sur les hyperviseurs

À faire sur **chaque** Proxmox (`hyps0401`, puis `hyps0402`).

### 4.1 Installation et sauvegarde

```bash
apt install -y snmpd
cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak
```

Les erreurs `401 Unauthorized` d'`apt update` sur `enterprise.proxmox.com` sont sans rapport (dépôts payants).

### 4.2 Configuration par défaut

```bash
grep -v '^#' /etc/snmp/snmpd.conf | grep -v '^$'
```

```
sysLocation    Sitting on the Dock of the Bay
sysContact     Me <me@example.org>
sysServices    72
master  agentx
agentaddress  127.0.0.1,[::1]
view   systemonly  included   .1.3.6.1.2.1.1
view   systemonly  included   .1.3.6.1.2.1.25.1
rocommunity  public default -V systemonly
rocommunity6 public default -V systemonly
rouser authPrivUser authpriv -V systemonly
includeDir /etc/snmp/snmpd.conf.d
```

Deux problèmes pour notre usage :

1. L'agent n'écoute que sur `127.0.0.1` : LibreNMS ne pourrait jamais le joindre.
2. `rocommunity public default -V systemonly` accepterait la community `public` depuis **n'importe quelle adresse**, et la vue `systemonly` ne montre que la branche `system` : trop peu pour LibreNMS (interfaces, CPU, mémoire, disques).

### 4.3 Modifications

On désactive les anciennes lignes et on ajoute les nôtres. Remplacer `<COMMUNITY>` par la community choisie (différente de `public`) et l'adresse d'écoute par celle du nœud (`172.31.80.4` pour `hyps0401`, `172.31.80.104` pour `hyps0402`) :

```bash
sed -i -E 's/^(agentaddress|rocommunity)/#\1/' /etc/snmp/snmpd.conf
cat >> /etc/snmp/snmpd.conf <<'EOF'

# Labo 5 - SNMP v2c pour LibreNMS (10.4.0.20)
agentaddress udp:127.0.0.1:161,udp:172.31.80.4:161
rocommunity <COMMUNITY> 10.4.0.20
EOF
diff /etc/snmp/snmpd.conf.bak /etc/snmp/snmpd.conf
```

```
49c49
< agentaddress  127.0.0.1,[::1]
---
> #agentaddress  127.0.0.1,[::1]
71,72c71,72
< rocommunity  public default -V systemonly
< rocommunity6 public default -V systemonly
---
> #rocommunity  public default -V systemonly
> #rocommunity6 public default -V systemonly
89a90,93
>
> # Labo 5 - SNMP v2c pour LibreNMS (10.4.0.20)
> agentaddress udp:127.0.0.1:161,udp:172.31.80.4:161
> rocommunity <COMMUNITY> 10.4.0.20
```

- `agentaddress` : l'agent écoute sur l'adresse de gestion en plus de `127.0.0.1`.
- `rocommunity <COMMUNITY> 10.4.0.20` : lecture seule, **uniquement pour les requêtes venant de `10.4.0.20`** (LibreNMS), et **sans** `-V systemonly` pour donner accès à tout l'arbre.

La community réelle n'est volontairement pas publiée dans les blocs de texte de ce wiki.

### 4.4 Redémarrage et contrôle

```bash
systemctl restart snmpd
systemctl status snmpd --no-pager | head -5
ss -ulpn | grep 161
```

```
● snmpd.service - Simple Network Management Protocol (SNMP) Daemon.
     Loaded: loaded (/usr/lib/systemd/system/snmpd.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-01 11:50:49 CET; 16ms ago
 Invocation: 8179ea8f59c44924acce18167de4b208
   Main PID: 4870 (snmpd)
UNCONN 0      0        172.31.80.4:161       0.0.0.0:*    users:(("snmpd",pid=4870,fd=7))
UNCONN 0      0          127.0.0.1:161       0.0.0.0:*    users:(("snmpd",pid=4870,fd=6))
```

Sur `hyps0402`, la première ligne `UNCONN` affiche `172.31.80.104:161`.

### 4.5 Test depuis le conteneur

```bash
pct exec 102 -- snmpwalk -v2c -c <COMMUNITY> 172.31.80.4 1.3.6.1.2.1.1
```

Extrait de la sortie (la branche `system`) :

```
iso.3.6.1.2.1.1.1.0 = STRING: "Linux hyps0401 7.0.2-6-pve #1 SMP PREEMPT_DYNAMIC PMX 7.0.2-6 (2026-05-20T08:55Z) x86_64"
iso.3.6.1.2.1.1.2.0 = OID: iso.3.6.1.4.1.8072.3.2.10
iso.3.6.1.2.1.1.3.0 = Timeticks: (281475) 0:46:54.75
iso.3.6.1.2.1.1.5.0 = STRING: "hyps0401"
[...]
```

Test équivalent sur le second nœud, depuis `hyps0401` car le conteneur y est hébergé :

```bash
pct exec 102 -- snmpwalk -v2c -c <COMMUNITY> 172.31.80.104 1.3.6.1.2.1.1.5.0
```

```
iso.3.6.1.2.1.1.5.0 = STRING: "hyps0402"
```

## 5. Route de retour sur les Proxmox

Pour que les réponses SNMP reviennent vers `10.4.0.20` par pfSense, chaque Proxmox doit connaître le réseau `10.4.0.0/24` (voir la section 7 pour l'explication du problème) :

```bash
ip route add 10.4.0.0/24 via 172.31.80.204 dev vmbr0
```

Cette route disparaît au redémarrage. Pour la rendre permanente, ajouter une ligne `post-up` dans le bloc `vmbr0` de `/etc/network/interfaces` (`replace` plutôt que `add`, pour éviter une erreur si la route existe déjà) :

```bash
cp /etc/network/interfaces /etc/network/interfaces.bak
sed -i '/^iface vmbr0 inet static/a\     post-up ip route replace 10.4.0.0/24 via 172.31.80.204 dev vmbr0' /etc/network/interfaces
grep -n -A9 'iface vmbr0' /etc/network/interfaces
ifreload -a -s      # vérifie seulement la syntaxe
```

```
25:iface vmbr0 inet static
26-     post-up ip route replace 10.4.0.0/24 via 172.31.80.204 dev vmbr0
27-     address 172.31.80.4/24
28-     gateway 172.31.80.254
29-     bridge-ports nic0
30-     bridge-stp off
31-     bridge-fd 0
warning: vmbr0: bridge-fd: value of out range "0": valid attribute range: 2-255
warning: san: bridge-fd: value of out range "0": valid attribute range: 2-255
warning: san: bridge inherits mtu from its ports. There is no need to assign mtu on a bridge
warning: migration: bridge-fd: value of out range "0": valid attribute range: 2-255
warning: vmNet: bridge-fd: value of out range "0": valid attribute range: 2-255
```

Les avertissements `bridge-fd` et ceux sur `san` figurent dans la configuration standard de Proxmox et sont sans conséquence ; aucune erreur ne concerne la ligne `post-up`. La même modification est faite sur `hyps0402` (adresse `172.31.80.104/24`).

## 6. Ajout des hôtes dans LibreNMS

Menu **Devices > Add Device**, pour chaque hôte :

| Champ | Valeur |
|---|---|
| Hostname | `172.31.80.4`, puis `172.31.80.104` |
| Credentials | **Create New Secret** (la première fois), puis **Use Existing Secret** |
| Secret Description | `labo4-snmp` |
| Secret Type | `SNMP v1/v2c Community` |
| Community | la community configurée dans `snmpd.conf` |
| Settings | valeurs par défaut (v2c, UDP, port 161, timeout 1, retries 5) |
| Validate on add | activé |

Formulaire d'ajout (section « Credentials » sur « Attempt Defaults » et paramètres SNMP par défaut) :

![Formulaire d'ajout d'un appareil](images/tp05-ajout-parametres.png)

Après l'ajout, forcer le premier cycle si l'on ne veut pas attendre les 5 minutes de l'interrogation automatique. Dans le conteneur :

```bash
su librenms -s /bin/bash -c "cd /opt/librenms && ./discovery.php -h 172.31.80.104"
su librenms -s /bin/bash -c "cd /opt/librenms && ./lnms device:poll 172.31.80.104"
```

Résultat : les deux hôtes sont **verts** dans la liste (13 métriques pour `hyps0401`, 12 pour `hyps0402`).

![Liste des appareils supervisés dans LibreNMS](images/tp05-librenms-appareils.png)

Page **Health > Memory** : LibreNMS affiche la mémoire physique, virtuelle, les tampons, le cache et le swap des deux hôtes.

![Mémoire des deux hyperviseurs dans LibreNMS](images/tp05-librenms-memoire.png)

**Ce que montrent ces captures**

- **Liste des appareils** : `hyps0401` (`172.31.80.4`, Id 1, 13 métriques) et `hyps0402` (`172.31.80.104`, Id 2, 12 métriques) ont tous deux une barre verte, c'est-à-dire qu'ils répondent. LibreNMS a identifié automatiquement le système (`proxmox pve 7.0.2-6-pve`, plateforme « Generic x86 64-bit »), relevé la durée de fonctionnement (environ 2 semaines et 20 heures) et la localisation lue dans `snmpd.conf` (« Sitting on the Dock of the Bay », valeur d'exemple du fichier par défaut).
- **Mémoire** : pour chaque hôte, LibreNMS affiche la mémoire physique, la mémoire virtuelle, les tampons, le cache, la mémoire partagée et le swap. `hyps0401` utilise 12,42 Gio sur 15,62 Gio de mémoire physique (80 %), 93 % de mémoire virtuelle et 190 Mio de swap sur 896 Mio (21 %). `hyps0402` utilise 1,75 Gio de mémoire physique (11 %), 55 % de mémoire virtuelle et n'utilise pas son swap (0 %).

>  **Partie faite par les etudiants** :`hyps0401` est le nœud le plus chargé : les VM 300, 301 et 302 (Vm windows Serveur) y tournent, ainsi que le conteneur LibreNMS. Sur `hyps0401`, 80 % de mémoire physique utilisée et 21 % de swap sont le signe d'une mémoire qui commence à manquer, et les 93 % de mémoire virtuelle (mémoire physique plus swap) montrent qu'il reste peu de marge. `hyps0402`, à 11 %, a près de 14 Gio libres. Ses 46 % de « cached memory » ne sont pas du gaspillage : Linux utilise la RAM libre comme cache disque et la restitue dès qu'un programme en a besoin. Pour un administrateur, cette vue permet de repérer un hôte proche de la saturation avant que les VM ne ralentissent, et de décider par exemple de migrer une VM vers l'autre nœud du cluster, plutôt que de le découvrir au moment de la panne.

## 7. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| `snmpwalk ... system` : `Unknown Object Identifier (Sub-id not found: (top) -> system)` | Le paquet `snmp` de Debian ne contient pas les fichiers **MIB** : le nom `system` ne peut pas être traduit en numéro | Utiliser directement l'OID numérique `1.3.6.1.2.1.1` (ou installer `snmp-mibs-downloader`) |
| `snmpwalk` : `Timeout: No Response`, alors que `snmpd` tourne et écoute sur `172.31.80.4:161` | **Routage asymétrique** : voir détail ci-dessous | Route vers `10.4.0.0/24` via pfSense (section 5) |
| `tcpdump` voit les requêtes arriver, mais LibreNMS ne reçoit rien | `tcpdump` capture avant le filtrage ; la réponse partait vers une mauvaise passerelle | Idem |
| Doute sur un NAT de pfSense (la source vue par `snmpd` pourrait être l'IP de pfSense) | Hypothèse à vérifier | Capture : la source reste `10.4.0.20`, il n'y a pas de NAT ; `rocommunity` peut donc être limité à `10.4.0.20` |
| `Validation Failed` dans LibreNMS : `No reply using credential "Default SNMP v2c #1"` | « Attempt Defaults » essaie la community `public`, que nous avons désactivée | Choisir **Create New Secret** avec notre community |
| `Never polled` (appareil rouge) juste après l'ajout | Le premier cycle d'interrogation (5 min) n'était pas passé | Forcer avec `lnms device:poll` |
| `No ports found for device ..., discovery needs to be run first` | Les interfaces n'ont pas encore été découvertes | Lancer `./discovery.php -h <hôte>` puis relancer le polling |
| `su: user librenms does not exist` ; `pct: command not found` | Commande lancée sur le mauvais système : l'utilisateur `librenms` et `/opt/librenms` n'existent que dans le LXC, la commande `pct` seulement sur le Proxmox | Vérifier le prompt (`root@librenms` ou `root@hyps0401`) avant de taper |
| `scp` depuis le poste de travail : `Connection refused` vers `172.31.80.4:22` | Connexion SSH refusée depuis le VPN vers ce réseau (cause exacte non identifiée, probablement un filtrage) | Passer par un serveur HTTP temporaire dans le LXC (section 8) |

Validation refusée dans LibreNMS (credential par défaut) et appareil « Never polled » juste après l'ajout :

![Validation Failed dans LibreNMS](images/tp05-validation-echec.png)

![Appareil jamais interrogé](images/tp05-appareil-never-polled.png)

### Détail : le routage asymétrique

1. Depuis le LXC, `snmpwalk` expire. Pourtant `snmpd` écoute bien, et une capture sur `hyps0401` montre à la fois la requête **et** la réponse qui repart :

   ```bash
   timeout 15 tcpdump -ne -i any udp port 161
   ```

   ```
   11:51:43.891213 vmbr0 In  ifindex 6 bc:24:11:97:55:5d ethertype IPv4 (0x0800), length 92: 10.4.0.20.42719 > 172.31.80.4.161:  C="<COMMUNITY>" GetNextRequest(26)  .1.3.6.1.2.1.1
   11:51:43.891646 vmbr0 Out ifindex 6 bc:24:11:59:96:f2 ethertype IPv4 (0x0800), length 183: 172.31.80.4.161 > 10.4.0.20.42719:  C="<COMMUNITY>" GetResponse(116)  .1.3.6.1.2.1.1.1.0="Linux hyps0401 7.0.2-6-pve #1 SMP PREEMPT_DYNAMIC PMX 7.0.2-6 (2026-05-20T08:55Z) x86_64"
   ```

2. La route utilisée par le Proxmox pour joindre `10.4.0.20`, avant correction :

   ```bash
   ip route get 10.4.0.20
   ```

   ```
   10.4.0.20 via 172.31.80.254 dev vmbr0 src 172.31.80.4 uid 0
       cache
   ```

   La réponse part donc vers la passerelle par défaut `172.31.80.254`, qui ne connaît pas `10.4.0.0/24`. La requête, elle, était arrivée par pfSense (adresse MAC `bc:24:11:97:55:5d`) : l'aller et le retour ne passent pas par le même chemin.

3. Correction : une route statique `10.4.0.0/24 via 172.31.80.204` (adresse de pfSense sur le réseau de gestion, relevée dans le TP01). Le `snmpwalk` répond ensuite immédiatement.

## 8. Captures de trafic SNMP

### 8.1 Méthode (v2c)

Sur `hyps0401`, capturer le trafic sur `vmbr0` pendant un `snmpwalk` lancé depuis le conteneur :

```bash
timeout 20 tcpdump -ni vmbr0 -w /root/snmp-v2c.pcap udp port 161 &
sleep 1; pct exec 102 -- snmpwalk -v2c -c <COMMUNITY> 172.31.80.4 1.3.6.1.2.1.1
ls -l /root/snmp-v2c.pcap
```

`tcpdump` écrit par blocs : il faut attendre la fin des 20 secondes avant de vérifier la taille du fichier (juste après la capture, il faisait 0 octet). Une fois terminé :

```
-rw-r--r-- 1 tcpdump tcpdump 8996 Dec  1 12:38 /root/snmp-v2c.pcap
```

Récupération du fichier sur le poste de travail (SSH étant refusé, on passe par un serveur HTTP temporaire dans le LXC) :

```bash
# sur hyps0401
pct exec 102 -- mkdir -p /tmp/share
pct push 102 /root/snmp-v2c.pcap /tmp/share/snmp-v2c.pcap
pct exec 102 -- python3 -m http.server 8080 --directory /tmp/share
```

```bash
# sur le poste de travail (VPN actif)
curl -o ~/Downloads/snmp-v2c.pcap http://10.4.0.20:8080/snmp-v2c.pcap
```

Puis sur `hyps0401` : `Ctrl+C` pour arrêter le serveur et `pct exec 102 -- rm -rf /tmp/share`. Le fichier (8996 octets) est ouvert dans Wireshark avec le filtre `snmp`.

### 8.2 Captures commentées

Les captures montrent la community en clair : c'est précisément ce qu'elles illustrent.

<!-- À vérifier avant le rendu : la requête et la réponse doivent former la même paire (champs « Response In » / « Response To » : même numéro de trame). -->

**Requête `get-next-request`**

![Paquet SNMP, requête](images/tp05-wireshark-requete.png)

![En-tête IP de la requête](images/tp05-wireshark-ip.png)

*Ce que montrent ces captures* : la première est le paquet de requête dans le panneau « Simple Network Management Protocol » de Wireshark. On y lit `version: v2c (1)`, le champ `community` avec la community **en clair**, le type de message `data: get-next-request (1)` et le lien `[Response In: 10]`, qui renvoie vers la trame contenant la réponse. La seconde est un extrait de l'en-tête IPv4 : `Time to Live: 63`, `Protocol: UDP (17)` (ligne surlignée) et la somme de contrôle de l'en-tête (`0xac38`, validation désactivée par Wireshark).

> **Partie faite par les etudiants** : La version (`v2c`) et la community sont de simples champs du paquet, lisibles sans aucun déchiffrement : en SNMP v1 et v2c, l'« authentification » consiste à envoyer un mot de passe en clair dans chaque requête, que l'agent compare à celui qu'il connaît.  Les paquets sont Enovyé en UDP car si un paquet n'est aps reçu cela n'a pas d'impacte grave le graphique affichera le paquet suivant et le risque de coruption est minime dans un LAN et on gagne les echanges court de UDP l'absence de hand shake et peu couteux en bande passante pour questionner plusieurs equipement sur le reseau
>
> Le TTL vaut 63 : un hôte Linux émet ses paquets avec un TTL de 64 et chaque routeur traversé le diminue de 1. La requête a donc franchi exactement un routeur, pfSense, ce qui correspond au schéma de la section 2 (le LXC est dans le VLAN 40, `hyps0401` dans le réseau de gestion). La réponse, émise directement par `hyps0401`, part avec un TTL de 64.
>


**Réponse `get-response`**

![Paquet SNMP, réponse](images/tp05-wireshark-reponse.png)

*Ce que montre cette capture* : la trame 72, une réponse de `hyps0401` vers `10.4.0.20`. Les couches Frame, Ethernet II et IPv4 sont repliées ; le bloc UDP est déplié et indique le port source 161 (le port de l'agent SNMP), le port destination 60305 (port éphémère choisi par le client), une longueur de 57 octets dont 49 octets de données (`UDP payload`), et le temps écoulé depuis le paquet précédent (61 microsecondes). Le bloc SNMP indique `version: v2c (1)`, la community en clair, le type `data: get-response (2)`, le lien `[Response To: 71]` vers la requête correspondante et le temps de réponse de l'agent (`[Time: 61.000 microseconds]`).

>  Wireshark associe la réponse à sa requête grâce à l'identifiant de requête (`request-id`), recopié à l'identique par l'agent, et aux mêmes adresses et ports pris en sens inverse. C'est ce qui produit les liens `[Response To: 71]` et `[Response In: …]` et le calcul du temps de réponse (61 microsecondes ici : l'agent répond presque instantanément). La réponse part du port 161, le port fixe et connu de l'agent, vers le port éphémère (60305) choisi par le client pour sa requête : le couple adresse et port du client avec celui de l'agent identifie l'échange.
>
> Côté sécurité, ce paquet contient la community en clair, et les autres réponses de la même capture contiennent des informations sur le système (nom de la machine, version du noyau `7.0.2-6-pve`, durée de fonctionnement). Un attaquant qui capture ce trafic apprend donc à la fois de quoi accéder à l'agent et quel logiciel tourne, ce qui l'aide à chercher des failles connues. Comme nous avons donné accès à tout l'arbre MIB (sans `-V systemonly`) pour que LibreNMS puisse superviser, une community volée donnerait aussi accès aux interfaces, aux processus et aux disques. Avec une community en lecture/écriture, elle permettrait même de modifier la configuration, d'où l'intérêt de rester en lecture seule.


## 9. Synthèse théorique
**Partie entierement réalisée par les etudiants**


### 9.1 OID et MIB

> Un OID est un identifiant unique qui désigne une information d'un équipement réseau (nom de l'equipement, utilisaation de la RAM,...), organisé en arbre pour classer les informations.
> Une MIB est un dictionnaire qui associe les OID à des noms et descriptions (ex. sysName = nom de l'équipement), défini par l'IETF ou les constructeurs.

### 9.2 Authentification et community

> Une community SNMP est un mot de passe partagé utilisé en SNMPv1 et v2c pour authentifier les requêtes (ex. public), transmis en clair dans le trafic réseau.
> Le mode lecture seule (RO) permet uniquement de consulter les informations, tandis que le mode lecture/écriture (RW) permet également de modifier la configuration de l'équipement (ex. changer une valeur SNMP).
> Utiliser la community 'public' est dangereux car il est connu par défaut ; nous avons donc limité les sources autorisées, choisi la lecture seule et utilisé un nom différent de public, mais ces protections ne suffisent pas contre quelqu'un qui capture le trafic, car il peut récupérer la community en clair et l'utiliser. Il faudrait utiliser la V3

### 9.3 Les avantages de SNMPv3

> SNMPv3 permet de contrôler les droits individuellement selon les utilisateurs (accès en lecture seule ou à certaines informations), mais nécessite davantage de configuration (utilisateurs, mots de passe, algorithmes) et peut poser des problèmes de compatibilité avec certains anciens équipements ou logiciels de supervision. (Nous ne l'avons pas mis en place lors du TP)

> En SNMPv3, il existe trois niveaux de sécurité : noAuthNoPriv (aucune authentification ni chiffrement), authNoPriv (authentification mais données lisibles) et authPriv (authentification et chiffrement des échanges).



### 9.4 Les traps SNMP

> Une trap SNMP est un message d'alerte envoyé spontanément par un équipement réseau vers le serveur de supervision, généralement sur le port UDP 162 (un switch signale une panne d'interface).
> Normalement LibreNMS interoge les equipements regulièrement mais ici c'est une alerte envoyée par l'équipement lorsque cela ce produit pour gagner du temps, il demande un accusé de reception par le serveur LibreNMS

## 10. Bibliographie
**Partie entierement réalisée par les etudiants**


- Documentation LibreNMS, *Adding a Device* : https://docs.librenms.org/Support/Adding-a-Device/
- Documentation LibreNMS, installation avec Docker (consultée pour comparer les méthodes) : https://docs.librenms.org/Installation/Docker
- Documentation LibreNMS, exemples de configuration SNMP : https://github.com/librenms/librenms/blob/master/doc/Support/SNMP-Configuration-Examples.md
- Script communautaire « LibreNMS LXC » : https://community-scripts.org/scripts/librenms
- Page de manuel `snmpd.conf(5)`



## 11. Utilisation de l'intelligence artificielle exprimée par l'intelligence

L'assistant Claude (Anthropic) a été utilisé pour :

- expliquer les notions (modèle manager/agent, OID, community) au fil du TP ;
- guider pas à pas la mise en place et le dépannage (notamment le routage asymétrique et les erreurs de validation dans LibreNMS) ;
- mettre en forme la partie pratique de ce wiki, décrire le contenu des captures d'écran et rédiger leur analyse (sections 6 et 8.2).

Les manipulations et les captures d'écran sont celles des étudiants.


