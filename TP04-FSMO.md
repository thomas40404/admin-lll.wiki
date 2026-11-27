# TP04 – Active Directory : les rôles FSMO

- Charlier Thomas
- Sofiane Amqrane

> Ce wiki a été rédigé avec l'aide de l'assistant Claude (Anthropic). Les manipulations réalisées, les captures d'écran et les erreurs rencontrées sont ceux des étudiants ; Claude a servi à les guider pas à pas et à mettre en forme ce rapport.

## 1. Environnement

| Machine | VM Proxmox | IP | Domaine | Rôle |
|---|---|---|---|---|
| DCWS0401 (DC1) | 300 – VMServeur | 10.4.0.10 | g4.lab | DC + catalogue global |
| DCWS0402 (DC2) | 302 – VMServeur2 | 10.4.0.11 | g4.lab | DC + catalogue global |
| DCWS0403 (DC3) | 301 – VMClient | 10.4.0.100 | child.g4.lab | DC du domaine enfant + catalogue global |

La forêt contient **deux domaines** : `g4.lab` (racine) et `child.g4.lab` (enfant).

### Mise en place

**DC2** (second contrôleur de `g4.lab`) : VM `VMServeur2` (VM 302, hyps0401) configurée comme les autres VM Windows (OVMF, q35, TPM 2.0, 2 cœurs, 4 Go, disque VirtIO de 50 Go sur LVM-SAN), bridge `vmNet`, **VLAN 40**, pare-feu Proxmox décoché. Windows Server 2025 avec les pilotes VirtIO, IP statique 10.4.0.11/24 (passerelle 10.4.0.254, DNS 10.4.0.10), puis :

```powershell
# SSH, pour piloter la VM depuis le Mac
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Set-Service sshd -StartupType Automatic; Start-Service sshd
Set-NetFirewallRule -Name OpenSSH-Server-In-TCP -Profile Any -Enabled True

# Renommage et promotion
Rename-Computer -NewName DCWS0402 -Restart
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
$mdp  = Read-Host "Mot de passe G4\Administrator" -AsSecureString
$cred = New-Object System.Management.Automation.PSCredential("G4\Administrator", $mdp)
Install-ADDSDomainController -DomainName "g4.lab" -InstallDns:$true -Credential $cred -SafeModeAdministratorPassword $mdp -Force
```

Ensuite, DNS croisés (chaque DC a l'autre en préféré et 127.0.0.1 en secondaire), puis `ipconfig /registerdns`, `nltest /dsregdns` et `repadmin /syncall /AdeP`. Contrôle avec `Get-ADDomainController -Filter *` (les deux sont catalogues globaux) et `repadmin /replsummary` (0 échec).

**DC3** (domaine enfant) : le client du TP03 (VM 301) est promu, plutôt que de créer une quatrième VM. Il est déplacé dans le **VLAN 40** (depuis le VPN, le VLAN 41 n'était pas joignable), avec l'IP 10.4.0.100/24 et SSH activé comme sur DC2. Puis, avec les mêmes `$mdp` et `$cred` :

```powershell
Rename-Computer -NewName DCWS0403 -Restart
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Install-ADDSDomain -NewDomainName "child" -ParentDomainName "g4.lab" -NewDomainNetbiosName "CHILD" -DomainType ChildDomain -InstallDns:$true -CreateDnsDelegation:$true -DnsDelegationCredential $cred -Credential $cred -SafeModeAdministratorPassword $mdp -Force
```

Après la promotion, DC3 est redémarré et une **nouvelle session** est ouverte (l'ancienne a un jeton antérieur au domaine). La réplication des partitions de la forêt est forcée avec `G4\Administrator` : `repadmin /replicate DCWS0403 DCWS0401 "CN=Configuration,DC=g4,DC=lab" /u:G4\Administrator /pw:<mot de passe>`, puis pareil pour `CN=Schema,CN=Configuration,DC=g4,DC=lab`.

**État de départ** : DC1 détient les 5 rôles de la forêt et de `g4.lab`, DC3 ceux de `child.g4.lab`. Pour isoler chaque scénario, les 5 rôles de la forêt et de `g4.lab` sont d'abord transférés sur DC2 (commande en section 9).

### Rappel : les 5 rôles FSMO

FSMO (*Flexible Single Master Operations*) : opérations qu'un seul DC peut réaliser à la fois, pour éviter les conflits.

| Rôle | Portée | Ce qu'il gère |
|---|---|---|
| Schema Master | forêt | Les modifications du schéma AD (classes et attributs) |
| Domain Naming Master | forêt | L'ajout et la suppression de domaines et de partitions |
| RID Master | domaine | La distribution des lots de RID (partie unique des SID) |
| PDC Emulator | domaine | Mots de passe (réplication urgente), verrouillage des comptes, heure, édition des GPO |
| Infrastructure Master | domaine | Les références vers des objets d'autres domaines |

### Méthode suivie pour chaque scénario

1. Transfert du rôle testé sur **DC1** (`Move-ADDirectoryServerOperationMasterRole`), contrôle avec `netdom query fsmo`.
2. Arrêt de DC1 (`Stop-Computer -ComputerName DCWS0401 -Force`), contrôle avec `Test-NetConnection 10.4.0.10 -Port 389`.
3. Test de l'opération **depuis DC2** (SSH : `ssh Administrator@g4.lab@10.4.0.11`, sauf les captures graphiques faites via la console Proxmox).
4. Redémarrage de DC1 (Proxmox) et vérification.

---

## 2. Scénario 1 – Schema Master

**Étapes** : Schema Master sur DC1, DC1 éteint, puis depuis DC2 création d'un attribut dans **ADSI Edit** (contexte *Schema*).

**Observation** : la création échoue avec l'erreur **0x202b** (*A referral was returned from the server*).

> 📸 *Capture : `netdom query fsmo` avec le Schema Master sur DC1*
> 📸 *Capture : erreur 0x202b dans ADSI Edit*

**Pourquoi ?** Le schéma n'est modifiable que sur le détenteur du rôle. DC2 renvoie donc la demande (« referral ») vers le Schema Master, éteint : aucune modification n'est possible. Le reste de l'AD fonctionne normalement.

---

## 3. Scénario 2 – Domain Naming Master

**Étapes**
1. Domain Naming Master transféré sur DC1, puis DC1 éteint.
2. Depuis DC2, ajout d'une partition à la forêt (même mécanisme qu'un ajout de domaine : création d'un objet *crossRef*) :
   ```powershell
   ntdsutil "partition management" "connections" "connect to server DCWS0402" "quit" "create nc DC=testfsmo4,DC=g4,DC=lab DCWS0402.g4.lab" "quit" "quit"
   ```
3. Vérification dans **Active Directory Domains and Trusts** > *Operations Master…*

**Test témoin** (DC1 allumé, rôle sur DC1) : la création de partition et sa suppression réussissent (`adding object DC=testfsmo,DC=g4,DC=lab`, puis `The operation was successful`). L'échec vient donc bien de l'arrêt de DC1.

**Observation**
```
ldap_add_ext_sW error 0x1(1 (Operations Error).
Ldap extended error message is 000006BA: SvcErr: DSID-07020423, problem 5005 (UNABLE_TO_PROCEED), data 0
Win32 error returned is 0x6ba(The RPC server is unavailable.)
```
La fenêtre Operations Master indique : *« The current operations master is offline. The role cannot be transferred. »* Le bouton **Change…** est grisé.

![Domain Naming Master sur DC1](images/tp04-s2-01-netdom-dnm-dc1.png)

![Erreur ntdsutil](images/tp04-s2-02-ntdsutil-erreur.png)

![Operations Master hors ligne](images/tp04-s2-03-domains-trusts-operations-master.png)

**Pourquoi ?** L'ajout d'un domaine ou d'une partition doit être validé par le Domain Naming Master, qui garantit l'unicité des noms dans la forêt. DC2 ne peut pas le joindre (`RPC server is unavailable`) : l'opération est refusée. Les domaines existants continuent de fonctionner.

---

## 4. Scénario 3 – RID Master

**Étapes**
1. RID Master sur DC1. Lot de RID de DC2 avant le test (`dcdiag /test:ridmanager /v`) : `rIDAllocationPool is 1600 to 2099`, `rIDNextRID: 1601`.
2. DC1 éteint, puis création de 10 utilisateurs sur DC2 :
   ```powershell
   1..10 | % { New-ADUser -Name "ridtest$_" -SamAccountName "ridtest$_" -Path "OU=users,OU=G4,DC=g4,DC=lab" -AccountPassword $pw -Enabled $true -Server DCWS0402 }
   ```
3. Nouveau `dcdiag /test:ridmanager /v`.

**Observation**
- Les 10 utilisateurs sont **créés sans erreur** (SID se terminant par **1602 à 1611**).
- `dcdiag` montre le RID Master injoignable : `DsBindWithSpnEx() failed with error 1722, The RPC server is unavailable.` puis `DCWS0402 failed test RidManager`.

![RID Master sur DC1](images/tp04-s3-01-netdom-rid-dc1.png)

![Lot de RID de DC2 avant le test](images/tp04-s3-02-dcdiag-rid-avant.png)

![DC1 éteint](images/tp04-s3-03-dc1-eteint.png)

![10 utilisateurs créés](images/tp04-s3-04-ridtest-sid.png)

![RID Master injoignable](images/tp04-s3-05-dcdiag-rid-apres.png)

**Pourquoi la création n'échoue pas (tout de suite) ?** Chaque DC reçoit d'avance un **lot de 500 RID**. DC2 avait le lot 1600-2099 : il a attribué les RID 1602 à 1611 sans contacter le RID Master. Un DC redemande un lot quand il a consommé la moitié du sien ; si le RID Master reste indisponible, il finit par ne plus pouvoir créer **aucun** utilisateur, groupe ni ordinateur. La panne est **silencieuse et différée**.

---

## 5. Scénario 4 – PDC Emulator

**Étapes**
1. PDC Emulator sur DC1. Avant le test : version du mot de passe de `ridtest1` sur DC2 = **2** (`repadmin /showobjmeta … | findstr unicodePwd`), source de temps de DC2 = `be.pool.ntp.org` (`w32tm /query /source`).
2. DC1 éteint, changement du mot de passe de `ridtest1` sur DC2 (`Set-ADAccountPassword -Identity ridtest1 -Reset … -Server DCWS0402`).
3. Tentative de propagation (`repadmin /syncall DCWS0402 DC=g4,DC=lab /P`) et `dcdiag /test:knowsofroleholders`.
4. Redémarrage de DC1 et vérification de la version du mot de passe sur DC1.

**Observation**
- Le changement **réussit** sur DC2 : `unicodePwd` passe en **version 3**.
- La propagation vers DC1 échoue : `1722 (0x6ba): The RPC server is unavailable`, `Warning: DCWS0401 is the PDC Owner, but is not responding to DS RPC`, `DCWS0402 failed test KnowsOfRoleHolders`.
- Après le redémarrage de DC1, le mot de passe y apparaît en **version 3**, avec DCWS0402 comme origine.

![PDC sur DC1](images/tp04-s4-01-netdom-pdc-dc1.png)

![Mot de passe version 2 et source de temps](images/tp04-s4-02-pwd-v2-w32tm.png)

![Changement de mot de passe sur DC2](images/tp04-s4-03-pwd-v3-dc2.png)

![Échec de propagation vers le PDC](images/tp04-s4-04-propagation-echec.png)

![Version 3 reçue par DC1](images/tp04-s4-05-pwd-v3-dc1.png)

**Pourquoi les changements de mot de passe posent problème ?** Tout changement est **transmis en urgence au PDC Emulator**, et un DC qui reçoit un mauvais mot de passe revérifie auprès du PDC avant de refuser la connexion. Sans PDC :
- un utilisateur qui vient de changer son mot de passe peut être **refusé** par un DC qui ne connaît que l'ancien ;
- le **verrouillage des comptes** n'est plus centralisé, et GPMC perd son DC par défaut pour **éditer les GPO** ;
- le domaine peut perdre sa **source d'heure** (Kerberos tolère 5 minutes d'écart). Ici, la GPO NTP du TP03 synchronise les DC sur `be.pool.ntp.org`, ce qui limite l'impact.

---

## 6. Scénario 5 – Infrastructure Master

**Étapes**
1. Infrastructure Master sur DC1 (le RID Master reste sur DC2 : un déplacement entre domaines exige le RID Master du domaine source). La Corbeille AD est **désactivée** (`EnabledScopes {}`), le rôle est donc pleinement actif.
2. Création de l'utilisateur `infratest` et du groupe local de domaine `DL_InfraTest` dans g4.lab, avec `infratest` comme membre.
3. DC1 éteint, puis déplacement de `infratest` de **g4.lab** vers **child.g4.lab** :
   ```powershell
   Move-ADObject -Identity "CN=infratest,OU=users,OU=G4,DC=g4,DC=lab" -TargetPath "CN=Users,DC=child,DC=g4,DC=lab" -Server "DCWS0402.g4.lab" -TargetServer "DCWS0403.child.g4.lab"
   ```
4. Contrôle de l'attribut `member` du groupe (PowerShell et **ADSI Edit**), puis après redémarrage de DC1.

**Observation**
- Le déplacement réussit : `infratest` est dans `CN=Users,DC=child,DC=g4,DC=lab` avec un **nouveau SID**.
- Le groupe de g4.lab contient une **référence fantôme** au nom abîmé : `CN=infratest\0ACNF:2bfed1b6-ec76-4df9-9403-ce9d8d150145,CN=Users,DC=child,DC=g4,DC=lab`.
- ADSI Edit affiche pourtant `infratest – child.g4.lab/Users` : il **résout** la référence via le catalogue global.
- Après le redémarrage de DC1, la référence est **corrigée** : `CN=infratest,CN=Users,DC=child,DC=g4,DC=lab`.

![Infrastructure Master sur DC1](images/tp04-s5-01-netdom-infra-dc1.png)

![DC1 éteint](images/tp04-s5-02-dc1-eteint.png)

![Déplacement et référence fantôme](images/tp04-s5-03-move-reference-fantome.png)

![Attribut member dans ADSI Edit](images/tp04-s5-04-adsiedit-member.png)

**Pourquoi ?** Un groupe qui contient un objet d'un autre domaine ne stocke qu'une référence (un « fantôme »). L'Infrastructure Master la compare régulièrement au catalogue global et la corrige quand l'objet est renommé ou déplacé : pendant la panne, personne ne le fait. L'effet est peu visible ici car **tous nos DC sont catalogues globaux** (ils connaissent déjà tous les objets) ; avec la Corbeille AD activée, le rôle n'aurait plus d'impact.

---

## 7. Failover : transfert de 2 rôles vers DC2

Rôles choisis : **PDC Emulator** et **RID Master**, de DC1 vers DC2, les deux DC étant en ligne.

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DCWS0402 -OperationMasterRole PDCEmulator,RIDMaster -Confirm:$false
repadmin /syncall /AdeP
netdom query fsmo
```

| | PDC | RID | Infrastructure |
|---|---|---|---|
| Avant | DCWS0401 | DCWS0401 | DCWS0401 |
| Après | **DCWS0402** | **DCWS0402** | DCWS0401 |

Le transfert se fait sans interruption de service.

![Avant le failover](images/tp04-failover-01-avant.png)

![Après le failover](images/tp04-failover-02-apres.png)

---

## 8. Questions

### 1. Impact de la panne de chaque rôle

| Rôle | Impact immédiat | Impact à terme |
|---|---|---|
| **Schema Master** | Aucun | Plus d'extension du schéma (Exchange, nouveaux attributs, montée de niveau fonctionnel) |
| **Domain Naming Master** | Aucun | Plus d'ajout ni de suppression de domaine ou de partition |
| **RID Master** | Aucun tant que les DC ont des RID en réserve | Une fois le lot épuisé, plus de création d'utilisateurs, groupes ni ordinateurs ; déplacements entre domaines impossibles |
| **PDC Emulator** | Le plus visible : échecs de connexion après un changement de mot de passe, verrouillage non centralisé, édition des GPO perturbée | Dérive de l'heure si le PDC est la source de temps (Kerberos : 5 minutes max) |
| **Infrastructure Master** | Aucun si tous les DC sont catalogues globaux ou si la Corbeille AD est activée | Références inter-domaines (membres de groupes) non mises à jour |

### 2. Stratégies pour limiter ces impacts

- **Au moins deux DC par domaine**, sur des **hyperviseurs différents** (ici DC1 et DC2 sont tous deux sur hyps0401 : une panne de ce nœud les arrêterait ensemble).
- **Transférer les rôles avant toute maintenance planifiée**, au lieu de laisser un rôle sur un DC éteint.
- **Surveiller** `dcdiag`, `netdom query fsmo` et `repadmin /replsummary`, avec alertes en cas d'échec.
- **Bien placer les rôles** : PDC sur le DC le plus fiable, avec une source NTP externe ; Infrastructure Master hors catalogue global, ou tous les DC en catalogue global.
- **Activer la Corbeille AD** : plus de dépendance à l'Infrastructure Master, et restauration possible des objets supprimés.
- **Sauvegarder l'état système** et tester la restauration ; ne jamais restaurer un DC depuis un simple snapshot de VM (risque d'« USN rollback »).
- **Documenter** les procédures de transfert et de saisie (section suivante).

---

## 9. Procédure : transférer les rôles FSMO d'un DC à un autre

**Prérequis** : être membre de **Domain Admins** (rôles de domaine), **Enterprise Admins** (Domain Naming Master) et **Schema Admins** (Schema Master) ; les deux DC en ligne et répliquant correctement. Lancer les commandes sur un DC du domaine racine avec `G4\Administrator` (un compte du domaine enfant est refusé pour les rôles de forêt).

**1. Vérifier l'état de départ**
```powershell
netdom query fsmo
repadmin /replsummary      # 0 échec attendu
```

**2. Transférer** (remplacer `DC_CIBLE` par le DC qui reçoit les rôles)
```powershell
# Un ou plusieurs rôles au choix
Move-ADDirectoryServerOperationMasterRole -Identity DC_CIBLE -OperationMasterRole PDCEmulator,RIDMaster -Confirm:$false

# Les 5 rôles d'un coup
Move-ADDirectoryServerOperationMasterRole -Identity DC_CIBLE -OperationMasterRole SchemaMaster,DomainNamingMaster,PDCEmulator,RIDMaster,InfrastructureMaster -Confirm:$false
```

Méthode graphique :

| Rôle | Console | Chemin |
|---|---|---|
| RID, PDC, Infrastructure | Users and Computers (`dsa.msc`) | *Change Domain Controller…* (DC_CIBLE), puis clic droit sur le domaine > *Operations Masters…* > *Change* |
| Domain Naming Master | Domains and Trusts (`domain.msc`) | *Change Active Directory Domain Controller…* (DC_CIBLE), puis *Operations Master…* > *Change* |
| Schema Master | Active Directory Schema (`regsvr32 schmmgmt.dll`, puis l'ajouter dans `mmc`) | *Change Active Directory Domain Controller…* (DC_CIBLE), puis *Operations Master…* > *Change* |

**3. Vérifier**
```powershell
repadmin /syncall /AdeP
netdom query fsmo          # les rôles doivent être sur DC_CIBLE
dcdiag /test:knowsofroleholders
```

**Cas particulier : le détenteur est définitivement hors service (saisie)**
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DC_CIBLE -OperationMasterRole <rôle> -Force
```
ou `ntdsutil` > `roles` > `connections` > `connect to server DC_CIBLE` > `quit` > `seize <rôle>`.

⚠️ Après une saisie, l'ancien DC **ne doit jamais être remis en ligne** tel quel (risque de deux détenteurs, surtout pour Schema, Domain Naming et RID) : supprimer ses métadonnées de l'AD et le réinstaller.

---

## 10. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| `VMServeur2` : `bridge=migration`, `tag=41`, `firewall=1` ; passerelle saisie à `10.4.0.1` | Mauvais bridge, VLAN, pare-feu et passerelle | Bridge `vmNet`, VLAN 40, pare-feu décoché, passerelle `10.4.0.254` |
| SSH : `Connection refused`, ping sans réponse | `sshd` non démarré ; le pare-feu Windows bloque l'ICMP | Installer et démarrer OpenSSH Server, tester le port 22 plutôt que le ping ; si la règle existe déjà : `Set-NetFirewallRule -Name OpenSSH-Server-In-TCP -Profile Any -Enabled True` |
| Client (VLAN 41) injoignable depuis le Mac (VPN) | Aucune ligne de blocage dans les logs pfSense : le filtrage est en amont | Déplacer la VM dans le VLAN 40 |
| Promotion de DC2 : « user name or password is incorrect » | `$cred` construit avec un autre mot de passe que celui du compte | Recréer `$cred`, le valider avec `net use \\10.4.0.10\IPC$ /user:G4\Administrator` |
| `repadmin` : erreur 1908, puis 1722 juste après une promotion ou un redémarrage | Enregistrements DNS du nouveau DC pas encore propagés, services en cours de démarrage | DNS croisés, `ipconfig /registerdns`, `nltest /dsregdns`, `repadmin /syncall /AdeP`, patienter 2 à 3 minutes |
| 1908 qui reste dans `repadmin /replsummary` | Compteur historique, effacé par la prochaine réplication réussie | Forcer avec `repadmin /replicate` |
| `Access is denied` ou `8453` sur DC3 (transfert de rôle, `repadmin /syncall`) | Compte `child\administrator` (ni Schema Admins ni Enterprise Admins), ou session ouverte avant la promotion (jeton obsolète) | Lancer la commande avec `G4\Administrator`, depuis DC1 ou DC2 ; redémarrer DC3 et ouvrir une nouvelle session |
| `repadmin` : erreur 8452 sur `DC=child,DC=g4,DC=lab` | La partition du domaine enfant n'est pas répliquée sur les DC de `g4.lab` | Normal, rien à corriger |
| `netdom query fsmo` échoue sur DC3 ; `Get-ADDomain` affiche `g4.lab` | La session `G4\Administrator` interroge son propre domaine par défaut | `Get-ADDomain -Server DCWS0403.child.g4.lab` et `netdom query fsmo /domain:child.g4.lab` |
| Scénario 2 : `create nc` réussit alors qu'il devait échouer | DC1 encore allumé, ou rôle resté sur DC2 (transfert lancé après l'arrêt de DC1) | **Transférer le rôle sur DC1, vérifier avec `netdom query fsmo`, puis éteindre DC1**, et contrôler qu'il ne répond plus |
| `ntdsutil` : « Error parsing Input » | Commandes `ntdsutil` tapées dans PowerShell | Tout passer sur une seule ligne : `ntdsutil "partition management" "connections" … "quit" "quit"` |

---

## 11. État final

- Les 5 rôles de `g4.lab` et de la forêt sont sur **DCWS0402** ; ceux de `child.g4.lab` restent sur DCWS0403.
- Partitions, comptes et groupes de test supprimés ; ancien objet ordinateur du client supprimé de l'OU Computers de g4.lab ; fuseau horaire des 3 DC corrigé (*Romance Standard Time*).
- Réplication saine : `repadmin /replsummary` indique **0 échec** sur les 3 DC.

![État final des rôles](images/tp04-final-01-netdom.png)

> 📸 *Capture à ajouter : `repadmin /replsummary` final (0 échec)*
