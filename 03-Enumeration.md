## Atelier 1 : effectuer une énumération NetBIOS 
En tant que hacker éthique professionnel ou testeur d'intrusion, votre première étape dans l'énumération d'un système Windows consiste à exploiter l'API NetBIOS. L'énumération NetBIOS vous permet de collecter des informations sur la cible, telles qu'une liste d'ordinateurs appartenant à un domaine cible, des partages sur des hôtes individuels du réseau cible, des stratégies, des mots de passe, etc. Ces données peuvent être utilisées pour sonder les machines plus en détail. informations sur le réseau et les ressources de l'hôte. 
**Présentation de l'énumération NetBIOS **
NetBIOS signifie Network Basic Input Output System. Windows utilise NetBIOS pour le partage de fichiers et d'imprimantes. Un nom NetBIOS est un nom d'ordinateur unique attribué aux systèmes Windows, composé d'une chaîne ASCII de 16 caractères qui identifie le périphérique réseau sur TCP/IP. Les 15 premiers caractères sont utilisés pour le nom de l'appareil et le 16e est réservé au service ou au type d'enregistrement de nom.

Le service NetBIOS est facilement ciblé, car il est simple à exploiter et fonctionne sur les systèmes Windows même lorsqu'il n'est pas utilisé. L'énumération NetBIOS permet aux attaquants de lire ou d'écrire sur un système informatique distant (selon la disponibilité des partages) ou de lancer une attaque par déni de service (DoS). 
### Tâche 1 : Effectuer l'énumération NetBIOS à l'aide des utilitaires de ligne de commande Windows
Nbtstat aide à résoudre les problèmes de résolution de noms NETBIOS. La commande nbtstat supprime et corrige les entrées préchargées à l'aide de plusieurs commutateurs sensibles à la casse. Nbtstat peut être utilisé pour énumérer des informations telles que les statistiques du protocole NetBIOS sur TCP/IP (NetBT), les tables de noms NetBIOS pour les ordinateurs locaux et distants et le cache de noms NetBIOS.

L'utilisation du réseau connecte un ordinateur à une ressource partagée ou le déconnecte de celle-ci. Il affiche également des informations sur les connexions informatiques.

Ici, nous utiliserons les utilitaires de ligne de commande Nbtstat et Net use Windows pour effectuer l'énumération NetBIOS sur le réseau cible
`nbtstat -a [adresse IP de la machine distante]`
Dans cette commande, -a affiche la table des noms NetBIOS d'un ordinateur distant.
`nbtstat -c `
Dans cette commande, -c répertorie le contenu du cache de noms NetBIOS de l'ordinateur distant.
` net use`
### Tâche 2 : Effectuer l'énumération NetBIOS à l'aide de l'énumérateur NetBIOS
NetBIOS Enumerator est un outil qui permet l'utilisation du support réseau à distance et de plusieurs autres techniques telles que SMB (Server Message Block). Il est utilisé pour énumérer des détails tels que les noms NetBIOS, les noms d'utilisateur, les noms de domaine et les adresses MAC pour une plage d'adresses IP donnée.

Ici, nous allons utiliser l'énumérateur NetBIOS pour effectuer l'énumération NetBIOS sur le réseau cible. 
Download http://nbtenum.sourceforge.net/

### Tâche 3 : Effectuer l'énumération NetBIOS à l'aide d'un script NSE
NSE permet aux utilisateurs d'écrire (et de partager) des scripts simples pour automatiser une grande variété de tâches de mise en réseau. Les scripts NSE peuvent être utilisés pour découvrir les partages NetBIOS sur le réseau. À l'aide du script nbstat NSE, par exemple, vous pouvez récupérer les noms NetBIOS et les adresses MAC de la cible. De plus, l'augmentation de la verbosité vous permet d'extraire tous les noms liés au système.

Ici, nous allons exécuter le script nbstat pour énumérer des informations telles que le nom de l'ordinateur et l'utilisateur connecté. 
` nmap -sV -v --script nbstat.nse [Target IP Address]`
-sV détecte les versions de service, -v active la sortie détaillée (c'est-à-dire inclut tous les hôtes et ports dans la sortie) et --script nbtstat.nse effectue l'énumération NetBIOS.

`nmap -sU -p 137 -script nbstat.nse [Target IP Address] `
-sU effectue une analyse UDP, -p spécifie le port à analyser et --script nbtstat.nse effectue l'énumération NetBIOS.

D'autres outils peuvent également être utilisés pour effectuer une énumération NetBIOS sur le réseau cible, tels que Global Network Inventory (http://www.magnetosoft.com), Advanced IP Scanner (http://www.advanced-ip-scanner.com), Hyena (https://www.systemtools.com) et Nsauditor Network Security Auditor (https://www.nsauditor.com). 

## Atelier 2 : effectuer une énumération SNMP 
En tant que hacker éthique professionnel ou testeur d'intrusion, votre prochaine étape consiste à effectuer une énumération SNMP pour extraire des informations sur les ressources réseau (telles que les hôtes, les routeurs, les périphériques et les partages) et les informations réseau (telles que les tables ARP, les tables de routage, les périphériques- informations spécifiques et statistiques de trafic).

À l'aide de ces informations, vous pouvez analyser davantage la cible à la recherche de vulnérabilités sous-jacentes, élaborer une stratégie de piratage et lancer des attaques. 
**Présentation de l'énumération SNMP**

SNMP (Simple Network Management Protocol) est un protocole de couche application qui s'exécute sur UDP (User Datagram Protocol) et maintient et gère les routeurs, les concentrateurs et les commutateurs sur un réseau IP. Les agents SNMP s'exécutent sur des périphériques réseau sur les réseaux Windows et UNIX.

L'énumération SNMP utilise SNMP pour créer une liste des comptes d'utilisateurs et des périphériques sur un ordinateur cible. SNMP utilise deux types de composants logiciels pour la communication : l'agent SNMP et la station de gestion SNMP. L'agent SNMP est situé sur le périphérique réseau et la station de gestion SNMP communique avec l'agent. 

### Tâche 1 : effectuer une énumération SNMP à l'aide de snmp-check 
snmp-check est un outil qui énumère les périphériques SNMP, affichant la sortie dans un format simple et convivial. La communauté par défaut utilisée est "public". En tant que pirate informatique éthique ou testeur d'intrusion, il est impératif que vous trouviez les chaînes de communauté par défaut pour l'appareil cible et que vous les corrigiez.

Ici, nous allons utiliser l'outil snmp-check pour effectuer une énumération SNMP sur l'adresse IP cible 

_Avant de commencer l'énumération SNMP, nous devons d'abord découvrir si le port SNMP est ouvert. SNMP utilise le port 161 par défaut ; pour vérifier si ce port est ouvert, nous allons d'abord exécuter l'analyse de port Nmap_

`nmap -sU -p 161 [Target IP address]`
-sU effectue une analyse UDP et -p spécifie le port à analyser.

` snmp-check [Target IP Address]`
### Tâche 2 : Effectuer une énumération SNMP à l'aide de SoftPerfect Network Scanner 

SoftPerfect Network Scanner peut cingler les ordinateurs, analyser les ports, découvrir les dossiers partagés et récupérer pratiquement toutes les informations sur les périphériques réseau via WMI (Windows Management Instrumentation), SNMP, HTTP, SSH et PowerShell.

Le programme analyse également les services distants, les registres, les fichiers et les compteurs de performances. Il peut rechercher un port défini par l'utilisateur et signaler s'il est ouvert, et est capable de résoudre les noms d'hôte ainsi que de détecter automatiquement votre plage d'adresses IP locales et externes. SoftPerfect Network Scanner offre des options de filtrage et d'affichage flexibles et peut exporter les résultats NetScan vers une variété de formats, de XML à JSON. De plus, il prend en charge l'arrêt à distance et Wake-On-LAN.

Ici, nous allons utiliser SoftPerfect Network Scanner pour effectuer une énumération SNMP sur un système cible

https://www.softperfect.com/products/networkscanner/

Vous pouvez également utiliser d'autres outils d'énumération SNMP tels que Network Performance Monitor (https://www.solarwinds.com), OpUtils (https://www.manageengine.com), PRTG Network Monitor (https://www.paessler. com), Engineer's Toolset (https://www.solarwinds.com) et WhatsUp® Gold (https://www.ipswitch.com) pour effectuer une énumération SNMP sur le réseau cible. 

## Atelier 3 : effectuer une énumération LDAP 
En tant que pirate éthique professionnel ou testeur d'intrusion, la prochaine étape après l'énumération SNMP consiste à effectuer une énumération LDAP pour accéder aux listes d'annuaires dans Active Directory ou d'autres services d'annuaire. Les services d'annuaire fournissent des informations structurées de manière hiérarchique et logique sur les composants d'un réseau, des listes d'imprimantes aux répertoires de messagerie d'entreprise. En ce sens, ils s'apparentent à l'organigramme d'une entreprise.

L'énumération LDAP vous permet de recueillir des informations sur les noms d'utilisateur, les adresses, les détails du service, les noms de serveur, etc. 

**Présentation de l'énumération LDAP**

LDAP (Lightweight Directory Access Protocol) est un protocole Internet permettant d'accéder à des services d'annuaire distribués sur un réseau. LDAP utilise DNS (Domain Name System) pour des recherches rapides et une résolution rapide des requêtes. Un client démarre une session LDAP en se connectant à un DSA (Directory System Agent), généralement sur le port TCP 389, et envoie une demande d'opération au DSA, qui répond ensuite. Le BER (Basic Encoding Rules) est utilisé pour transmettre des informations entre le client et le serveur. On peut interroger anonymement le service LDAP pour obtenir des informations sensibles telles que les noms d'utilisateur, les adresses, les détails du service et les noms de serveur. 
### Tâche 1 : effectuer l'énumération LDAP à l'aide de l'explorateur Active Directory (explorateur AD) 
Active Directory Explorer (AD Explorer) est un visualiseur et un éditeur avancés d'Active Directory (AD). Il peut être utilisé pour naviguer facilement dans une base de données AD, définir des emplacements favoris, afficher les propriétés et les attributs des objets sans avoir à ouvrir de boîtes de dialogue, modifier les autorisations, afficher le schéma d'un objet et exécuter des recherches sophistiquées qui peuvent être enregistrées et réexécutées.

Ici, nous allons utiliser l'explorateur AD pour effectuer une énumération LDAP sur un domaine AD et modifier les comptes d'utilisateurs du domaine. 

https://docs.microsoft.com/en-us/sysinternals/downloads/adexplorer 

Vous pouvez également utiliser d'autres outils d'énumération LDAP tels que Softerra LDAP Administrator (https://www.ldapadministrator.com), LDAP Admin Tool (https://www.ldapsoft.com), LDAP Account Manager (https://www. ldap-account-manager.org), Recherche LDAP (https://securityxploded.com) et JXplorer (http://www.jxplorer.org) pour effectuer une énumération LDAP sur la cible. 

## Atelier 4 : effectuer une énumération NFS 
En tant que hacker éthique professionnel ou testeur d'intrusion, la prochaine étape après l'énumération LDAP consiste à effectuer une énumération NFS pour identifier les répertoires exportés et extraire une liste des clients connectés au serveur, ainsi que leurs adresses IP et les données partagées qui leur sont associées.

Après avoir collecté ces informations, il est possible d'usurper les adresses IP cibles pour obtenir un accès complet aux fichiers partagés sur le serveur. 

**Présentation de l'énumération NFS**

NFS (Network File System) est un type de système de fichiers qui permet aux utilisateurs d'ordinateurs d'accéder, de visualiser, de stocker et de mettre à jour des fichiers sur un serveur distant. Ces données distantes sont accessibles par l'ordinateur client de la même manière qu'elles sont accessibles sur le système local. 

### Tâche 1 : effectuer une énumération NFS à l'aide de RPCScan et de SuperEnum
RPCScan communique avec les services RPC (appel de procédure à distance) et vérifie les erreurs de configuration sur les partages NFS. Il répertorie les services RPC, les points de montage et les répertoires accessibles via NFS. Il peut également répertorier de manière récursive les partages NFS. SuperEnum inclut un script qui effectue une énumération de base de tout port ouvert, y compris le port NFS (2049).

Ici, nous utiliserons RPCScan et SuperEnum pour énumérer les services NFS exécutés sur la machine cible. 
`nmap -p 2049 [Adresse IP cible]`

https://github.com/p4pentest/SuperEnum
https://github.com/hegusung/RPCScan
`python3 rpc-scan.py [Adresse IP cible] --rpc `
_--rpc : liste les RPC (portmapper) ; l'adresse IP cible peut différer dans votre environnement de laboratoire._

## Atelier 5 : effectuer une énumération DNS 
En tant que hacker éthique professionnel ou testeur d'intrusion, la prochaine étape après l'énumération NFS consiste à effectuer l'énumération DNS. Ce processus génère des informations telles que les noms de serveur DNS, les noms d'hôte, les noms de machine, les noms d'utilisateur, les adresses IP et les alias attribués dans un domaine cible. 

**Présentation de l'énumération DNS**

Les techniques d'énumération DNS sont utilisées pour obtenir des informations sur les serveurs DNS et l'infrastructure réseau de l'organisation cible. L'énumération DNS peut être effectuée à l'aide des techniques suivantes :

    Zone transfer
    DNS cache snooping
    Marche de zone DNSSEC
### Tâche 1 : Effectuer l'énumération DNS à l'aide du transfert de zone
e transfert de zone DNS est le processus de transfert d'une copie du fichier de zone DNS du serveur DNS principal vers un serveur DNS secondaire. Dans la plupart des cas, le serveur DNS maintient un serveur de secours ou secondaire pour la redondance, qui contient toutes les informations stockées sur le serveur principal.

Si le paramètre de transfert DNS est activé sur le serveur DNS cible, il fournira des informations DNS ; sinon, il renverra une erreur indiquant qu'il a échoué ou refuse le transfert de zone.

Ici, nous allons effectuer l'énumération DNS via le transfert de zone en utilisant l'outil dig (systèmes basés sur Linux) et nslookup (systèmes basés sur Windows). 

`dig ns [Target Domain]`
Dans cette commande, ns renvoie les serveurs de noms dans le résultat
`dig @[[NameServer]] [[Target Domain]] axfr`
Dans cette commande, axfr récupère les informations de zone.
_Après avoir récupéré les informations du serveur de noms DNS, l'attaquant peut utiliser l'un des serveurs pour tester si le DNS cible autorise ou non les transferts de zone. Dans ce cas, les transferts de zone ne sont pas autorisés pour le domaine cible ; c'est pourquoi la commande a abouti au message : Échec du transfert. Un testeur d'intrusion doit tenter des transferts de zone DNS sur différents domaines de l'organisation cible._

* nslookup 
* set querytype=soa
* Tapez le domaine cible
set querytype=soa définit le type de requête sur l'enregistrement SOA (Start of Authority) pour récupérer des informations administratives sur la zone DNS du domaine cible Certifiedhacker.com .

En nslookup mode interactif ls -d [Name Server] (dans cet exemple, le nom est ns1.bluehost.com )
Dans cette commande, ls -d demande un transfert de zone du serveur de noms spécifié.

### Tâche 2 : Effectuer l'énumération DNS à l'aide de DNSSEC Zone Walking
La marche de zone DNSSEC est une technique d'énumération DNS utilisée pour obtenir les enregistrements internes du serveur DNS cible si la zone DNS n'est pas correctement configurée. Les informations de zone énumérées peuvent vous aider à créer une carte du réseau hôte.

Il existe divers outils de parcours de zone DNSSEC qui peuvent être utilisés pour énumérer les fichiers d'enregistrement DNS du domaine cible.

Ici, nous utiliserons l'outil DNSRecon pour effectuer l'énumération DNS via la marche de zone DNSSEC.

`dnsrecon -h`
` dnsrecon -d [Target domain] -z`
Dans cette commande, -d spécifie le domaine cible et -z spécifie que le parcours de zone DNSSEC doit être effectué avec une énumération standard.
_À l'aide de l'outil DNSRecon, l'attaquant peut énumérer les enregistrements DNS généraux pour un domaine donné (MX, SOA, NS, A, AAAA, SPF et TXT). Ces enregistrements DNS contiennent des signatures numériques basées sur la cryptographie à clé publique pour renforcer l'authentification dans le DNS._

Vous pouvez également utiliser d'autres outils d'énumération DNS tels que LDNS (https://www.nlnetlabs.nl), nsec3map (https://github.com), nsec3walker (https://dnscurve.org) et DNSwalk (https: //github.com) pour effectuer l'énumération DNS sur le domaine cible. 

### Atelier 6 : effectuer une énumération RPC, SMB et FTP 
En tant que pirate éthique ou testeur d'intrusion, vous devez utiliser différentes techniques d'énumération pour obtenir autant d'informations que possible sur les systèmes du réseau cible. Ce laboratoire démontrera diverses techniques d'extraction d'informations détaillées pouvant être utilisées pour exploiter les vulnérabilités sous-jacentes des systèmes cibles et pour lancer d'autres attaques. 

Aperçu des autres techniques de dénombrement

Outre les méthodes d'énumération couvertes jusqu'à présent (NetBIOS, SNMP, LDAP, NFS et DNS), diverses autres techniques telles que l'énumération RPC, SMB et FTP peuvent être utilisées pour extraire des informations réseau détaillées sur la cible.

    * Énumération RPC : L'énumération des terminaux RPC permet d'identifier les services vulnérables sur ces ports de service
    * Énumération SMB  : l'énumération des services SMB permet la capture de bannières, qui obtient des informations telles que les détails du système d'exploitation et les versions des services en cours d'exécution.
    * Énumération FTP : L'énumération des services FTP donne des informations sur le port 21 et tous les services FTP en cours d'exécution ; ces informations peuvent être utilisées pour lancer diverses attaques telles que le rebond FTP, la force brute FTP et le reniflage de paquets

### Tâche 1 : Effectuer une énumération SMB à l'aide de NetScanTools Pro 
NetScanTools Pro est une collection intégrée d'utilitaires de collecte d'informations Internet et de dépannage réseau pour les professionnels du réseau. L'utilitaire facilite la recherche d'adresses IPv4/IPv6, de noms d'hôte, de noms de domaine, d'adresses e-mail et d'URL liés au système cible.

Ici, nous utiliserons l'outil NetScanTools Pro pour effectuer l'énumération SMB. 
https://www.netscantools.com/nstpromain.html

### Tâche 2 : effectuer une énumération RPC, SMB et FTP à l'aide de Nmap 
Nmap est un utilitaire utilisé pour la découverte du réseau, l'administration du réseau et l'audit de sécurité. Il est également utilisé pour effectuer des tâches telles que l'inventaire du réseau, la gestion du calendrier de mise à niveau des services et la surveillance de la disponibilité des hôtes ou des services.

Ici, nous utiliserons Nmap pour effectuer l'énumération RPC, SMB et FTP. 

`nmap -p 21,445 [Target IP Address]`
`nmap -T4 -A [Target IP Address]`
_Dans cette commande, -T4 spécifie le modèle de synchronisation (le nombre peut être compris entre 0 et 5) et -A spécifie une analyse agressive. L'option d'analyse agressive prend en charge la détection du système d'exploitation (-O), l'analyse de version (-sV), l'analyse de script (-sC) et le traceroute (--traceroute)._

## Atelier 7 : effectuer une énumération à l'aide de divers outils d'énumération
Les détails obtenus dans les étapes précédentes peuvent ne pas révéler toutes les vulnérabilités potentielles du réseau cible. Il peut y avoir plus d'informations disponibles qui pourraient aider les attaquants à identifier les failles à exploiter. En tant que pirate informatique éthique, vous devez utiliser une gamme d'outils pour trouver autant d'informations que possible sur les systèmes du réseau cible. Cette activité de laboratoire démontrera d'autres outils d'énumération pour extraire encore plus d'informations sur le système cible.

### Tâche 1 : Énumérer les informations à l'aide de l'inventaire du réseau mondial 
Global Network Inventory est utilisé comme analyseur d'audit dans des environnements sans déploiement et sans agent. Il analyse un ou plusieurs ordinateurs par plage IP ou domaine, tel que défini par le fichier hôte Global Network Inventory.

Ici, nous utiliserons l'inventaire du réseau mondial pour énumérer divers types de données à partir d'une plage d'adresses IP cible ou d'une adresse IP unique. 

https://magnetosoft.com/product-global-network-inventory/

### Tâche 2 : Énumérer les ressources réseau à l'aide d'Advanced IP Scanner 
Advanced IP Scanner fournit différents types d'informations sur les ordinateurs d'un réseau cible. Le programme affiche tous les périphériques réseau, vous donne accès aux dossiers partagés, fournit un contrôle à distance des ordinateurs (via RDP et Radmin) et peut même éteindre les ordinateurs à distance.

Ici, nous utiliserons Advanced IP Scanner pour énumérer les ressources réseau du réseau cible. 

https://www.advanced-ip-scanner.com/fr/

### Tâche 3 : Énumérer les informations des hôtes Windows et Samba à l'aide d'Enum4linux
Enum4linux est un outil pour énumérer les informations des systèmes Windows et Samba. Il est utilisé pour l'énumération des partages, la récupération de la politique de mot de passe, l'identification des systèmes d'exploitation distants, la détection si les hôtes se trouvent dans un groupe de travail ou un domaine, la liste des utilisateurs sur les hôtes, la liste des informations d'appartenance à un groupe, etc.

Ici, nous allons utiliser Enum4Linux pour effectuer une énumération sur un hôte Windows et un hôte Samba. 

`enum4linux -u martin -p apple -n [Target IP Address] `
Dans cette commande, -u utilisateur spécifie le nom d'utilisateur à utiliser et -p pass spécifie le mot de passe.

https://www.kali.org/tools/enum4linux/
https://github.com/CiscoCXSecurity/enum4linux
