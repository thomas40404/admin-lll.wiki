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

La forêt `g4.lab` contient donc **deux domaines** : `g4.lab` (racine) et `child.g4.lab` (enfant).

### Mise en place de l'infrastructure

Le TP demande un second contrôleur de domaine et deux domaines dans la forêt. DC1 existait déjà (TP03). DC2 est une nouvelle VM ; DC3 réutilise la VM client du TP03 comme contrôleur d'un domaine enfant.

#### DC2 : second contrôleur de `g4.lab`

1. **VM** `VMServeur2` (VM 302, nœud hyps0401) : UEFI (OVMF), q35, TPM v2.0, 2 cœurs, 4096 Mo, disque VirtIO SCSI de 50 Go sur LVM-SAN, ISO Windows Server 2025 et virtio-win attachées. Carte réseau : bridge `vmNet`, **VLAN 40**, pare-feu Proxmox décoché.
2. **Windows** : « Standard Evaluation (Desktop Experience) », pilote `viostor` chargé pendant l'installation, puis `virtio-win-gt-x64.msi` pour le pilote réseau.
3. **Réseau** : IP statique 10.4.0.11/24, passerelle 10.4.0.254, DNS 10.4.0.10 (DC1).
4. **SSH**, pour piloter la VM depuis le Mac :
   ```powershell
   Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
   Set-Service sshd -StartupType Automatic
   Start-Service sshd
   Set-NetFirewallRule -Name OpenSSH-Server-In-TCP -Profile Any -Enabled True
   ```
5. **Renommage, rôles et promotion** :
   ```powershell
   Rename-Computer -NewName DCWS0402 -Restart
   Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
   $mdp  = Read-Host "Mot de passe G4\Administrator" -AsSecureString
   $cred = New-Object System.Management.Automation.PSCredential("G4\Administrator", $mdp)
   Install-ADDSDomainController -DomainName "g4.lab" -InstallDns:$true -Credential $cred -SafeModeAdministratorPassword $mdp -Force
   ```
   La machine redémarre seule. Le mot de passe DSRM (mode de restauration des services d'annuaire) a été défini avec la même valeur que celui de l'administrateur.
6. **DNS et réplication** : chaque DC a l'autre en DNS préféré et sa propre adresse (127.0.0.1) en secondaire. Pour propager les enregistrements du nouveau DC :
   ```powershell
   ipconfig /registerdns
   nltest /dsregdns
   repadmin /syncall /AdeP
   ```
7. **Contrôle** :
   ```powershell
   Get-ADDomainController -Filter * | Select Name, Domain, IPv4Address, IsGlobalCatalog
   repadmin /replsummary
   ```
   DC1 et DC2 sont tous deux catalogues globaux, et la réplication affiche **0 échec**.

#### DC3 : premier contrôleur du domaine enfant `child.g4.lab`

Le client du TP03 (VM 301) a été promu, plutôt que de créer une quatrième VM.

1. **Réseau** : la VM a été déplacée du VLAN 41 vers le **VLAN 40** (Proxmox > Hardware > Network Device > VLAN Tag 40), car depuis le VPN ni le VLAN 41 ni sa passerelle n'étaient joignables (voir la section « Problèmes rencontrés »). IP statique 10.4.0.100/24, passerelle 10.4.0.254, DNS 10.4.0.10 et 10.4.0.11 (puis 10.4.0.10 et 127.0.0.1 après la promotion). SSH activé comme pour DC2.
2. **Renommage et promotion en domaine enfant** :
   ```powershell
   Rename-Computer -NewName DCWS0403 -Restart
   Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
   $mdp  = Read-Host "Mot de passe G4\Administrator" -AsSecureString
   $cred = New-Object System.Management.Automation.PSCredential("G4\Administrator", $mdp)
   Install-ADDSDomain -NewDomainName "child" -ParentDomainName "g4.lab" -NewDomainNetbiosName "CHILD" -DomainType ChildDomain -InstallDns:$true -CreateDnsDelegation:$true -DnsDelegationCredential $cred -Credential $cred -SafeModeAdministratorPassword $mdp -Force
   ```
3. **Après la promotion** : redémarrage de DC3 et ouverture d'une **nouvelle session** (le jeton de sécurité de l'ancienne session date d'avant la création du domaine). La réplication des partitions de la forêt vers DC3 a ensuite été forcée avec le compte `G4\Administrator`, qui est membre d'Enterprise Admins :
   ```powershell
   repadmin /replicate DCWS0403 DCWS0401 "CN=Configuration,DC=g4,DC=lab" /u:G4\Administrator /pw:<mot de passe>
   repadmin /replicate DCWS0403 DCWS0401 "CN=Schema,CN=Configuration,DC=g4,DC=lab" /u:G4\Administrator /pw:<mot de passe>
   ```
   (puis la même chose depuis DCWS0402).
4. **Contrôle** :
   ```powershell
   Get-ADForest | Select Domains, SchemaMaster, DomainNamingMaster
   Get-ADDomain -Server DCWS0403.child.g4.lab | Select DNSRoot, PDCEmulator, RIDMaster, InfrastructureMaster
   repadmin /replsummary
   ```
   La forêt contient `child.g4.lab` et `g4.lab`, les trois rôles du domaine enfant sont sur DCWS0403, et la réplication affiche **0 échec** sur les trois DC.

#### État de départ des rôles

| Rôle | Détenteur au départ |
|---|---|
| Schema Master, Domain Naming Master (forêt) | DCWS0401 |
| PDC Emulator, RID Master, Infrastructure Master de `g4.lab` | DCWS0401 |
| PDC Emulator, RID Master, Infrastructure Master de `child.g4.lab` | DCWS0403 |

Pour pouvoir isoler chaque scénario, les 5 rôles de la forêt et de `g4.lab` ont d'abord été transférés sur DC2, depuis DC1 avec `G4\Administrator` (un transfert lancé depuis DC3 avec `child\administrator` est refusé) :

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DCWS0402 -OperationMasterRole SchemaMaster,DomainNamingMaster,PDCEmulator,RIDMaster,InfrastructureMaster -Confirm:$false
netdom query fsmo
```

```
Schema master               DCWS0402.g4.lab
Domain naming master        DCWS0402.g4.lab
PDC                         DCWS0402.g4.lab
RID pool manager            DCWS0402.g4.lab
Infrastructure master       DCWS0402.g4.lab
```

### Rappel : les 5 rôles FSMO

FSMO signifie *Flexible Single Master Operations*. Ce sont des opérations qu'un seul DC peut réaliser à un moment donné, pour éviter les conflits.

| Rôle | Portée | Ce qu'il gère |
|---|---|---|
| Schema Master | 1 par forêt | Les modifications du schéma AD (classes et attributs) |
| Domain Naming Master | 1 par forêt | L'ajout et la suppression de domaines et de partitions d'application |
| RID Master | 1 par domaine | La distribution des lots de RID (la partie unique des SID) aux DC |
| PDC Emulator | 1 par domaine | Les mots de passe (réplication urgente), le verrouillage des comptes, l'heure du domaine, l'édition par défaut des GPO |
| Infrastructure Master | 1 par domaine | La mise à jour des références vers des objets d'autres domaines |

### Méthode suivie pour chaque scénario

1. Transfert du rôle testé sur **DC1** (`Move-ADDirectoryServerOperationMasterRole`), puis contrôle avec `netdom query fsmo`.
2. Arrêt de DC1 (`Stop-Computer -ComputerName DCWS0401 -Force`), puis contrôle avec `Test-Connection`.
3. Test de l'opération **depuis DC2**.
4. Redémarrage de DC1 (via Proxmox) et vérification.

Toutes les commandes ont été lancées en SSH sur DC2 (`ssh Administrator@g4.lab@10.4.0.11`), sauf les captures graphiques, faites via la console Proxmox.

---

## 2. Scénario 1 – Schema Master

**Étapes**
1. Schema Master placé sur DC1, puis DC1 éteint.
2. Depuis DC2, dans **ADSI Edit** (connexion au contexte *Schema*), tentative de création d'un nouvel attribut.

**Observation**
La création échoue avec l'erreur **0x202b** (*A referral was returned from the server*).

> 📸 *Capture : `netdom query fsmo` avec le Schema Master sur DC1*
> 📸 *Capture : erreur 0x202b dans ADSI Edit*

**Pourquoi ?**
Le schéma n'est modifiable que sur le DC qui détient le rôle Schema Master. DC2 ne peut pas faire la modification lui-même : il renvoie la demande (« referral ») vers le Schema Master. Celui-ci étant éteint, aucune modification du schéma n'est possible. Le reste de l'AD (connexions, création d'utilisateurs…) fonctionne normalement.

---

## 3. Scénario 2 – Domain Naming Master

**Étapes**
1. Avec DC1 allumé : nettoyage d'une ancienne partition de test (`ntdsutil … delete nc DC=testfsmo3,DC=g4,DC=lab`). Cette suppression nécessite elle aussi le Domain Naming Master.
2. Domain Naming Master transféré sur DC1 :
   ```
   Domain naming master        DCWS0401.g4.lab
   ```
3. DC1 éteint.
4. Depuis DC2, tentative d'ajout d'une nouvelle partition à la forêt (même mécanisme qu'un ajout de domaine : création d'un objet *crossRef* dans `CN=Partitions`) :
   ```powershell
   ntdsutil "partition management" "connections" "connect to server DCWS0402" "quit" "create nc DC=testfsmo4,DC=g4,DC=lab DCWS0402.g4.lab" "quit" "quit"
   ```
5. Vérification graphique dans **Active Directory Domains and Trusts**, puis *Operations Master…*

**Observation**
```
ldap_add_ext_sW error 0x1(1 (Operations Error).
Ldap extended error message is 000006BA: SvcErr: DSID-07020423, problem 5005 (UNABLE_TO_PROCEED), data 0
Win32 error returned is 0x6ba(The RPC server is unavailable.)
```
Dans *Active Directory Domains and Trusts*, la fenêtre Operations Master indique : *« The current operations master is offline. The role cannot be transferred. »* Le bouton **Change…** est grisé.

**Test témoin (DC1 allumé, rôle sur DC1)**
Pour vérifier que l'échec vient bien de l'arrêt de DC1 et pas de la commande, la même création de partition a d'abord été lancée avec DC1 **allumé** et le Domain Naming Master sur DC1. Elle réussit, tout comme la suppression qui suit :
```
adding object DC=testfsmo,DC=g4,DC=lab
The operation was successful. The partition has been marked for removal from the enterprise.
```

![Domain Naming Master sur DC1](images/tp04-s2-01-netdom-dnm-dc1.png)

![Erreur ntdsutil](images/tp04-s2-02-ntdsutil-erreur.png)

![Operations Master hors ligne](images/tp04-s2-03-domains-trusts-operations-master.png)

**Pourquoi la création échoue ?**
L'ajout d'un domaine ou d'une partition à la forêt doit être validé par le Domain Naming Master, qui garantit que chaque nom est unique dans la forêt. DC2 doit le contacter par RPC, ce qui échoue (`RPC server is unavailable`) : l'opération est refusée. Les domaines existants continuent de fonctionner normalement.

---

## 4. Scénario 3 – RID Master

**Étapes**
1. RID Master transféré sur DC1.
2. État du lot de RID de DC2 avant le test (`dcdiag /test:ridmanager /v`) :
   ```
   * DCWS0401.g4.lab is the RID Master
   * rIDAllocationPool is 1600 to 2099
   * rIDNextRID: 1601
   ```
3. DC1 éteint.
4. Création de 10 utilisateurs sur DC2 :
   ```powershell
   1..10 | % { New-ADUser -Name "ridtest$_" -SamAccountName "ridtest$_" -Path "OU=users,OU=G4,DC=g4,DC=lab" -AccountPassword $pw -Enabled $true -Server DCWS0402 }
   ```
5. Nouveau contrôle avec `dcdiag /test:ridmanager /v`.

**Observation**
- Les 10 utilisateurs sont **créés sans erreur**. Leurs SID se terminent par **1602 à 1611**.
- `dcdiag` montre que le RID Master est injoignable :
   ```
   [DCWS0401] DsBindWithSpnEx() failed with error 1722, The RPC server is unavailable.
   DCWS0402 failed test RidManager
   ```

![RID Master sur DC1](images/tp04-s3-01-netdom-rid-dc1.png)

![Lot de RID de DC2 avant le test](images/tp04-s3-02-dcdiag-rid-avant.png)

![DC1 éteint](images/tp04-s3-03-dc1-eteint.png)

![10 utilisateurs créés](images/tp04-s3-04-ridtest-sid.png)

![RID Master injoignable](images/tp04-s3-05-dcdiag-rid-apres.png)

**Pourquoi la création n'échoue pas (tout de suite) ?**
Chaque DC reçoit d'avance un **lot de 500 RID** du RID Master. DC2 possédait le lot 1600-2099 : il a pu attribuer les RID 1602 à 1611 seul, sans contacter le RID Master.

Les créations ne commencent à échouer que lorsque le lot est épuisé. Un DC redemande normalement un nouveau lot quand il en a consommé la moitié. Si le RID Master reste indisponible, le DC finit par ne plus pouvoir créer **aucun** objet de sécurité (utilisateur, groupe, ordinateur). La panne est donc **silencieuse et différée**.

---

## 5. Scénario 4 – PDC Emulator

**Étapes**
1. PDC Emulator transféré sur DC1.
2. État avant le test :
   - version du mot de passe de `ridtest1` sur DC2 : **2** (`repadmin /showobjmeta … | findstr unicodePwd`) ;
   - source de temps de DC2 : `be.pool.ntp.org` (`w32tm /query /source`).
3. DC1 éteint.
4. Changement du mot de passe de `ridtest1` sur DC2 :
   ```powershell
   Set-ADAccountPassword -Identity ridtest1 -Reset -NewPassword (...) -Server DCWS0402
   ```
5. Tentative de propagation (`repadmin /syncall DCWS0402 DC=g4,DC=lab /P`) et vérification avec `dcdiag /test:knowsofroleholders`.
6. Redémarrage de DC1 et vérification de la version du mot de passe sur DC1.

**Observation**
- Le changement de mot de passe **réussit** sur DC2 : `unicodePwd` passe en **version 3**.
- La propagation vers DC1 échoue :
   ```
   Error contacting server ... 1722 (0x6ba): The RPC server is unavailable.
   Warning: DCWS0401 is the PDC Owner, but is not responding to DS RPC
   DCWS0402 failed test KnowsOfRoleHolders
   ```
- Après le redémarrage de DC1, le mot de passe y apparaît en **version 3**, avec DCWS0402 comme origine du changement.

![PDC sur DC1](images/tp04-s4-01-netdom-pdc-dc1.png)

![Mot de passe version 2 et source de temps](images/tp04-s4-02-pwd-v2-w32tm.png)

![Changement de mot de passe sur DC2](images/tp04-s4-03-pwd-v3-dc2.png)

![Échec de propagation vers le PDC](images/tp04-s4-04-propagation-echec.png)

![Version 3 reçue par DC1](images/tp04-s4-05-pwd-v3-dc1.png)

**Pourquoi les changements de mot de passe peuvent poser problème ?**
Normalement, tout changement de mot de passe est **transmis en urgence au PDC Emulator**. Quand un utilisateur se trompe de mot de passe sur un autre DC (pas encore à jour), ce DC revérifie auprès du PDC avant de refuser la connexion. Sans PDC :
- un utilisateur qui vient de changer son mot de passe peut être **refusé** par un DC qui ne connaît que l'ancien ;
- le **verrouillage des comptes** n'est plus centralisé ;
- la console GPMC n'a plus son DC par défaut pour **éditer les GPO** ;
- dans une configuration par défaut, le domaine perd sa **source d'heure** (et Kerberos tolère 5 minutes d'écart au maximum). Dans notre cas, la GPO NTP du TP03 fait synchroniser les DC sur `be.pool.ntp.org`, ce qui limite cet impact.

---

## 6. Scénario 5 – Infrastructure Master

**Étapes**
1. Infrastructure Master transféré sur DC1 (le RID Master reste sur DC2 : un déplacement entre domaines exige le RID Master du domaine source).
2. Vérification de la Corbeille AD : **désactivée** (`EnabledScopes {}`). Le rôle d'Infrastructure Master est donc pleinement actif.
3. Création de l'utilisateur `infratest` dans g4.lab et du groupe local de domaine `DL_InfraTest` dans g4.lab, avec `infratest` comme membre.
4. DC1 éteint.
5. Déplacement de `infratest` de **g4.lab** vers **child.g4.lab** :
   ```powershell
   Move-ADObject -Identity "CN=infratest,OU=users,OU=G4,DC=g4,DC=lab" -TargetPath "CN=Users,DC=child,DC=g4,DC=lab" -Server "DCWS0402.g4.lab" -TargetServer "DCWS0403.child.g4.lab"
   ```
6. Contrôle de l'attribut `member` du groupe, en PowerShell puis dans **ADSI Edit**.
7. Redémarrage de DC1 et nouveau contrôle.

**Observation**
- Le déplacement réussit : `infratest` se trouve dans `CN=Users,DC=child,DC=g4,DC=lab` avec un **nouveau SID** (celui du domaine child).
- La valeur stockée dans le groupe de g4.lab est une **référence fantôme** au nom abîmé :
   ```
   CN=infratest\0ACNF:2bfed1b6-ec76-4df9-9403-ce9d8d150145,CN=Users,DC=child,DC=g4,DC=lab
   ```
- Dans ADSI Edit, l'éditeur de l'attribut `member` affiche pourtant `infratest – child.g4.lab/Users`. Il **résout** la référence en interrogeant le catalogue global, qui connaît le nouvel emplacement.
- Après le redémarrage de DC1, la référence est **corrigée** :
   ```
   CN=infratest,CN=Users,DC=child,DC=g4,DC=lab
   ```

![Infrastructure Master sur DC1](images/tp04-s5-01-netdom-infra-dc1.png)

![DC1 éteint](images/tp04-s5-02-dc1-eteint.png)

![Déplacement et référence fantôme](images/tp04-s5-03-move-reference-fantome.png)

![Attribut member dans ADSI Edit](images/tp04-s5-04-adsiedit-member.png)

**Pourquoi les références ne sont pas mises à jour ?**
Un groupe qui contient un objet d'un autre domaine ne stocke qu'une référence (un « fantôme ») vers cet objet. C'est l'Infrastructure Master qui compare régulièrement ces fantômes avec le catalogue global et les corrige quand l'objet est renommé ou déplacé. Pendant la panne, personne ne fait ce travail : la référence reste dans un état incorrect.

L'effet est peu visible dans notre infrastructure, car **tous les DC sont catalogues globaux** : ils connaissent déjà tous les objets de la forêt, et les outils affichent la bonne information. Si la Corbeille AD était activée, chaque DC gérerait lui-même ces références et le rôle n'aurait plus d'impact.

---

## 7. Failover : transfert de 2 rôles vers le second DC

Rôles choisis : **PDC Emulator** et **RID Master**, transférés de DC1 vers DC2.

**Avant :**
```
PDC                         DCWS0401.g4.lab
RID pool manager            DCWS0401.g4.lab
Infrastructure master       DCWS0401.g4.lab
```
**Commande :**
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DCWS0402 -OperationMasterRole PDCEmulator,RIDMaster -Confirm:$false
repadmin /syncall /AdeP
netdom query fsmo
```
**Après :**
```
PDC                         DCWS0402.g4.lab
RID pool manager            DCWS0402.g4.lab
Infrastructure master       DCWS0401.g4.lab
```
Le transfert s'est fait sans interruption de service, les deux DC étant en ligne.

![Avant le failover](images/tp04-failover-01-avant.png)

![Après le failover](images/tp04-failover-02-apres.png)

---

## 8. Questions

### 1. Quels sont les impacts de la panne de chaque rôle FSMO ?

| Rôle | Impact immédiat | Impact à terme |
|---|---|---|
| **Schema Master** | Aucun pour les utilisateurs | Impossible d'étendre le schéma (installation d'Exchange, ajout d'attributs, montée de niveau fonctionnel…) |
| **Domain Naming Master** | Aucun pour les utilisateurs | Impossible d'ajouter ou de supprimer un domaine ou une partition d'application dans la forêt |
| **RID Master** | Aucun tant que les DC ont des RID en réserve | Une fois leur lot épuisé, les DC ne peuvent plus créer d'utilisateurs, de groupes ni d'ordinateurs. Les déplacements d'objets entre domaines sont aussi impossibles |
| **PDC Emulator** | Le plus visible : échecs de connexion après un changement de mot de passe, verrouillage des comptes non centralisé, édition des GPO perturbée | Dérive de l'heure si le PDC est la source de temps du domaine, ce qui peut casser l'authentification Kerberos (5 minutes d'écart maximum) |
| **Infrastructure Master** | Aucun si tous les DC sont catalogues globaux ou si la Corbeille AD est activée | Sinon, les références vers des objets d'autres domaines (membres de groupes) ne sont plus mises à jour après un renommage ou un déplacement |

### 2. Quelles stratégies mettre en place pour limiter ces impacts ?

- **Avoir au moins deux DC par domaine**, pour pouvoir transférer les rôles rapidement. Les placer sur des **hyperviseurs différents** (dans notre cluster, DC1 et DC2 tournent tous deux sur hyps0401 : une panne de ce nœud les arrêterait tous les deux).
- **Transférer les rôles avant toute maintenance planifiée** (redémarrage, mise à jour), au lieu de laisser un rôle sur un DC éteint.
- **Surveiller les rôles** : `dcdiag`, `netdom query fsmo` et `repadmin /replsummary` lancés régulièrement, avec des alertes en cas d'échec.
- **Bien placer les rôles** : le PDC sur le DC le plus fiable et le mieux connecté, configuré sur une source NTP externe fiable ; l'Infrastructure Master sur un DC qui n'est pas catalogue global, ou faire de tous les DC des catalogues globaux.
- **Activer la Corbeille AD**, ce qui supprime la dépendance à l'Infrastructure Master et permet de restaurer des objets supprimés.
- **Sauvegarder l'état système** des DC et tester la restauration. Ne jamais restaurer un DC à partir d'un snapshot de VM sans précaution, sous peine de corrompre la réplication (« USN rollback »).
- **Documenter une procédure de transfert et de saisie** des rôles (voir ci-dessous), pour que n'importe quel administrateur puisse réagir vite.

---

## 9. Procédure : transférer les rôles FSMO d'un DC à un autre

### Prérequis
- Être membre de **Domain Admins** (rôles de domaine), d'**Enterprise Admins** (Domain Naming Master) et de **Schema Admins** (Schema Master).
- Les deux DC doivent être **en ligne** et répliquer correctement.

### Étape 1 – Vérifier l'état de départ
```powershell
netdom query fsmo
repadmin /replsummary      # 0 échec attendu
```

### Étape 2 – Transférer les rôles

**Méthode PowerShell (recommandée)** – remplacer `DC_CIBLE` par le nom du DC qui doit recevoir les rôles :
```powershell
# Un ou plusieurs rôles au choix :
Move-ADDirectoryServerOperationMasterRole -Identity DC_CIBLE -OperationMasterRole PDCEmulator,RIDMaster -Confirm:$false

# Les 5 rôles d'un coup :
Move-ADDirectoryServerOperationMasterRole -Identity DC_CIBLE -OperationMasterRole SchemaMaster,DomainNamingMaster,PDCEmulator,RIDMaster,InfrastructureMaster -Confirm:$false
```

**Méthode graphique**

| Rôle | Console | Chemin |
|---|---|---|
| RID, PDC, Infrastructure | Active Directory Users and Computers (`dsa.msc`) | Clic droit sur le domaine, *Change Domain Controller…* (choisir DC_CIBLE), puis clic droit sur le domaine, *Operations Masters…*, onglet du rôle, *Change* |
| Domain Naming Master | Active Directory Domains and Trusts (`domain.msc`) | Clic droit sur la racine, *Change Active Directory Domain Controller…* (DC_CIBLE), puis clic droit, *Operations Master…*, *Change* |
| Schema Master | Active Directory Schema (enregistrer d'abord la console avec `regsvr32 schmmgmt.dll`, puis l'ajouter dans `mmc`) | Clic droit, *Change Active Directory Domain Controller…* (DC_CIBLE), puis clic droit, *Operations Master…*, *Change* |

### Étape 3 – Vérifier le résultat
```powershell
repadmin /syncall /AdeP
netdom query fsmo          # les rôles doivent apparaître sur DC_CIBLE
dcdiag /test:knowsofroleholders
```

### Cas particulier – le DC détenteur est définitivement hors service (saisie)
Si l'ancien détenteur ne reviendra **jamais**, on **saisit** le rôle au lieu de le transférer :
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DC_CIBLE -OperationMasterRole <rôle> -Force
```
ou avec ntdsutil : `ntdsutil` → `roles` → `connections` → `connect to server DC_CIBLE` → `quit` → `seize <rôle>`.

⚠️ Après une saisie, l'ancien DC **ne doit jamais être remis en ligne** tel quel (surtout pour les rôles Schema, Domain Naming et RID, au risque d'avoir deux détenteurs). Il faut le supprimer de l'AD (nettoyage des métadonnées) et le réinstaller.

---

## 10. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| La config de `VMServeur2` affichait `bridge=migration`, `tag=41`, `firewall=1` | Mauvais bridge et mauvais VLAN, pare-feu Proxmox actif | Bridge `vmNet`, VLAN 40, pare-feu décoché |
| Pas d'accès réseau correct sur DC2 | Passerelle saisie à `10.4.0.1` | Passerelle `10.4.0.254` (pfSense, VLAN 40) |
| `Connection refused` en SSH, ping sans réponse | `sshd` non installé ou non démarré ; le pare-feu Windows bloque l'ICMP | Installer OpenSSH Server, `Start-Service sshd`, tester le port 22 plutôt que le ping |
| Règle pare-feu SSH : « Cannot create a file when that file already exists » | La règle `OpenSSH-Server-In-TCP` existait déjà | `Set-NetFirewallRule -Name OpenSSH-Server-In-TCP -Profile Any -Enabled True` |
| Promotion de DC2 : « The user name or password is incorrect » | L'objet `$cred` ne contenait pas le même mot de passe que celui du compte (mot de passe mal saisi au `Read-Host`) | Recréer `$cred`, le valider avec `net use \\10.4.0.10\IPC$ /user:G4\Administrator`, puis relancer la promotion |
| `repadmin` : erreur 1908 « Could not find the domain controller » après la promotion | Enregistrements DNS du nouveau DC pas encore propagés | DNS croisés entre DC1 et DC2, `ipconfig /registerdns`, `nltest /dsregdns`, `repadmin /syncall /AdeP`, patienter quelques minutes |
| `repadmin` : erreur 1722 « RPC server is unavailable » juste après un redémarrage | Les services du DC finissaient de démarrer (les ports 135, 389 et 445 répondaient) | Attendre 2 à 3 minutes puis relancer la synchronisation |
| Client (VLAN 41) injoignable en SSH depuis le Mac (VPN) | Le VLAN 41 et sa passerelle ne répondaient pas au ping ; aucune ligne de blocage dans les logs du pare-feu pfSense, donc le filtrage se fait en amont | Déplacer la VM dans le VLAN 40, comme DC1 et DC2 |
| `Move-ADDirectoryServerOperationMasterRole` : « Access is denied » | Commande lancée sur DC3 avec `child\administrator`, qui n'est ni Schema Admins ni Enterprise Admins | Lancer la commande sur DC1 ou DC2 avec `G4\Administrator` |
| `repadmin /syncall` sur DC3 : erreurs 5 « Access is denied » et 8440 | Session ouverte avant la promotion : son jeton de sécurité était obsolète | Redémarrer DC3, ouvrir une nouvelle session, utiliser `/u:G4\Administrator` pour les partitions de la forêt |
| `repadmin /syncall` sur DC3 : erreur 8453 « Replication access was denied » | `child\administrator` ne peut pas forcer une synchronisation entre deux DC du domaine parent | Lancer la commande avec `G4\Administrator`, ou depuis DC1 |
| `repadmin /syncall` : erreur 8452 sur `DC=child,DC=g4,DC=lab` | La partition du domaine enfant n'est pas répliquée sur les DC de `g4.lab` | Normal, rien à corriger |
| Compteur 1908 qui reste dans `repadmin /replsummary` | Ce sont les échecs passés, qui restent affichés jusqu'à une nouvelle réplication réussie | Forcer la réplication avec `repadmin /replicate`, le compteur retombe à 0 |
| `Get-ADDomain` affiche `g4.lab` et `netdom query fsmo` échoue sur DC3 | La session `G4\Administrator` interroge son propre domaine par défaut | `Get-ADDomain -Server DCWS0403.child.g4.lab` et `netdom query fsmo /domain:child.g4.lab` |
| Scénario 2 : `ntdsutil create nc` réussit alors qu'il devait échouer | DC1 était encore allumé, ou le rôle était resté sur DC2 : le transfert vers DC1 avait été lancé après l'arrêt de DC1 | Respecter l'ordre : **transférer le rôle sur DC1, vérifier avec `netdom query fsmo`, puis éteindre DC1**, et contrôler qu'il ne répond plus (`Test-NetConnection 10.4.0.10 -Port 389`) |
| `ntdsutil` : « Error parsing Input » | Les commandes de `ntdsutil` ont été tapées dans PowerShell au lieu de son invite | Tout passer en une seule ligne : `ntdsutil "partition management" "connections" "connect to server …" "quit" "create nc …" "quit" "quit"` |

---

## 11. État final

- Les 5 rôles du domaine g4.lab sont sur **DCWS0402** ; les rôles de child.g4.lab restent sur DCWS0403.
- Partitions de test `testfsmo*`, comptes et groupes de test supprimés.
- Ancien objet ordinateur `DCWS0403` (l'ancien client) supprimé de l'OU Computers de g4.lab.
- Fuseau horaire des 3 DC corrigé (*Romance Standard Time*, Bruxelles).
- Réplication saine : `repadmin /replsummary` indique **0 échec** sur les 3 DC.

![État final des rôles](images/tp04-final-01-netdom.png)

> 📸 *Capture à ajouter : `repadmin /replsummary` final (0 échec)*