Auparavant, vous avez recueilli toutes les informations possibles sur la cible, telles que les informations sur l'organisation (informations sur les employés, les informations sur les partenaires, liens Web, etc.), les informations sur le réseau (domaines, sous-domaines, adresses IP, topologie du réseau, etc.) et les informations système. (détails du système d'exploitation, comptes d'utilisateurs, mots de passe, etc.).

Maintenant, en tant que pirate informatique éthique ou en tant que testeur d'intrusion (ci-après, testeur de stylo), votre prochaine étape consistera à effectuer une analyse de port et une analyse de réseau sur les adresses IP que vous avez obtenues lors de la phase de collecte d'informations. Cela vous aidera à identifier un point d'entrée dans le réseau cible.

L'analyse elle-même n'est pas l'intrusion réelle, mais une forme étendue de reconnaissance dans laquelle le pirate éthique et le testeur de stylo en apprennent davantage sur la cible, y compris des informations sur les ports et services ouverts, les systèmes d'exploitation et tout défaut de configuration. Les informations recueillies lors de cette reconnaissance vous aident à sélectionner des stratégies d'attaque contre le système ou le réseau cible.

C'est l'une des phases les plus importantes de la collecte de renseignements, qui vous permet de créer un profil de l'organisation cible. Au cours du processus d'analyse, vous essayez de collecter des informations, y compris les adresses IP spécifiques du système cible accessibles sur le réseau (hôtes en direct), les ports ouverts et les services respectifs s'exécutant sur les ports ouverts et les vulnérabilités des hôtes en direct. .

L'analyse des ports vous aidera à identifier les ports ouverts et les services exécutés sur des ports spécifiques, ce qui implique la connexion aux ports système TCP (Transmission Control Protocol) et UDP (User Datagram Protocol). L'analyse de port est également utilisée pour découvrir les vulnérabilités des services exécutés sur un port.

Les laboratoires de ce module vous donneront une expérience en temps réel de la collecte d'informations sur l'organisation cible à l'aide de diverses techniques d'analyse de réseau et d'analyse de port. 
## Atelier 1 : Effectuer la découverte d'hôtes
En tant que hacker éthique professionnel ou pentester, vous devriez être en mesure d'analyser et de détecter les systèmes/dispositifs de réseau actifs dans le réseau cible. Au cours de la phase d'analyse du réseau de l'évaluation de la sécurité, votre première tâche consiste à analyser les systèmes/périphériques réseau connectés au réseau cible dans une plage IP spécifiée et à vérifier les systèmes actifs dans le réseau cible. 
### Tâche 1 : Effectuer la découverte d'hôtes à l'aide de Nmap
Nmap est un utilitaire utilisé pour la découverte du réseau, l'administration du réseau et l'audit de sécurité. Il est également utilisé pour effectuer des tâches telles que l'inventaire du réseau, la gestion des calendriers de mise à niveau des services et la surveillance de la disponibilité des hôtes ou des services.

Ici, nous utiliserons Nmap pour découvrir une liste d'hôtes en direct dans le réseau cible. Nous pouvons utiliser Nmap pour analyser les hôtes actifs du réseau cible à l'aide de diverses techniques de découverte d'hôtes telles que l'analyse ping ARP, l'analyse ping UDP, l'analyse ping ICMP ECHO, le balayage ping ICMP ECHO, etc. 
` nmap -sn -PR [Target IP Address]`

_-sn : désactive l'analyse des ports et -PR : effectue une analyse ping ARP.L'analyse ping ARP sonde la demande ARP à l'hôte cible ; une réponse ARP signifie que l'hôte est actif._

`nmap -sn -PU [Target IP Address] `

_-PU : effectue l'analyse ping UDP._

_L'analyse ping UDP envoie des paquets UDP à l'hôte cible ; une réponse UDP signifie que l'hôte est actif. Si l'hôte cible est hors ligne ou inaccessible, divers messages d'erreur tels que "hôte/réseau inaccessible" ou "TTL dépassé" peuvent être renvoyés._

`nmap -sn -PE [Target IP Address]`

_-PE : effectue l'analyse ping ICMP ECHO._

 _L'analyse ping ICMP ECHO implique l'envoi de requêtes ICMP ECHO à un hôte. Si l'hôte cible est actif, il renverra une réponse ICMP ECHO. Cette analyse est utile pour localiser les périphériques actifs ou déterminer si l'ICMP traverse un pare-feu._

`nmap -sn -PE [Plage cible d'adresses IP]`

_Le balayage ping ICMP ECHO est utilisé pour déterminer les hôtes actifs à partir d'une plage d'adresses IP en envoyant des demandes ICMP ECHO à plusieurs hôtes. Si un hôte est actif, il renverra une réponse ICMP ECHO._ 

Scan ping d'horodatage ICMP

`nmap -sn -PP [adresse IP cible]`

_Balayage ping du masque d'adresse ICMP_

`nmap -sn -PM [adresse IP cible]`

_TCP SYN Ping Scan : Cette technique envoie des paquets TCP SYN vides à l'hôte cible, la réponse ACK signifie que l'hôte est actif._

`nmap -sn -PS [adresse IP cible]`

_TCP ACK Ping Scan : cette technique envoie des paquets TCP ACK vides à l'hôte cible ; une réponse RST signifie que l'hôte est actif._

`nmap -sn -PA [adresse IP cible]`

_IP Protocol Ping Scan : Cette technique envoie différents paquets de sonde de différents protocoles IP à l'hôte cible, toute réponse de n'importe quelle sonde indique qu'un hôte est actif._

https://nmap.org/man/fr/

### Tâche 2 : Effectuez la découverte de l'hôte à l'aide d'Angry IP Scanner 
Angry IP Scanner est un scanner de réseau open source et multiplateforme conçu pour analyser les adresses IP ainsi que les ports. Il envoie simplement un ping à chaque adresse IP pour vérifier si elle est active ; puis, éventuellement en résolvant son nom d'hôte, détermine l'adresse MAC, analyse les ports, etc. La quantité de données collectées sur chaque hôte peut être étendue avec des plugins.

Ici, nous utiliserons l'outil Angry IP Scanner pour découvrir les hôtes actifs dans le réseau cible.
 
https://angryip.org/

Vous pouvez également utiliser d'autres outils de balayage de ping tels que SolarWinds Engineer's Toolset (https://www.solarwinds.com), NetScanTools Pro (https://www.netscantools.com), Colasoft Ping Tool (https://www.colasoft .com), Visual Ping Tester (http://www.pingtester.net) et OpUtils (https://www.manageengine.com) pour découvrir les hôtes actifs dans le réseau cible.
 
## Atelier 2 : Effectuer la découverte de ports et de services 
En tant que hacker éthique professionnel ou pentester, la prochaine étape après la découverte des hôtes actifs dans le réseau cible consiste à rechercher les ports ouverts et les services exécutés sur les adresses IP cibles du réseau cible. Cette découverte des ports et des services ouverts peut être effectuée à l'aide de divers outils et techniques d'analyse de ports.

### Tâche 1 : Effectuer la découverte de ports et de services à l'aide de MegaPing 

MegaPing est une boîte à outils qui fournit des utilitaires essentiels aux spécialistes des systèmes d'information, aux administrateurs système, aux fournisseurs de solutions informatiques et aux particuliers. Il est utilisé pour détecter les hôtes actifs et les ports ouverts du système sur le réseau, et peut analyser l'ensemble de votre réseau et fournir des informations telles que les ressources partagées ouvertes, les ports ouverts, les services/pilotes actifs sur l'ordinateur, les entrées de registre clés, les utilisateurs et les groupes. , domaines de confiance, imprimantes, etc. Vous pouvez également effectuer diverses activités de dépannage réseau à l'aide d'utilitaires réseau intégrés tels que le nom de recherche DNS, les hôtes de liste DNS, Finger, le moniteur d'hôte, le scanner IP, le scanner NetBIOS, le ping, le scanner de port, le partage scanner, traceroute et whois.

Ici, nous utiliserons l'outil MegaPing pour rechercher les ports ouverts et les services exécutés sur la plage cible d'adresses IP. 

### Tâche 2 : Effectuer la découverte des ports et des services à l'aide de NetScanTools Pro 
NetScanTools Pro est une collection intégrée d'utilitaires qui rassemble des informations sur Internet et dépanne les réseaux pour les professionnels du réseau. Avec les outils disponibles, vous pouvez rechercher des adresses IPv4/IPv6, des noms d'hôte, des noms de domaine, des adresses e-mail et des URL sur le réseau cible.

Ici, nous utiliserons l'outil NetScanTools Pro pour découvrir les ports ouverts et les services exécutés sur la plage cible d'adresses IP. 

https://www.netscantools.com/
### Tâche 3 : Explorer diverses techniques d'analyse réseau à l'aide de Nmap 
Nmap est livré avec divers scripts intégrés qui peuvent être utilisés lors d'un processus d'analyse pour tenter de trouver les ports ouverts et les services exécutés sur les ports. Il envoie des paquets spécialement conçus à l'hôte cible, puis analyse les réponses pour atteindre son objectif. Nmap inclut de nombreux mécanismes d'analyse de ports (TCP et UDP), détection de système d'exploitation, détection de version, balayages de ping, etc.

Ici, nous utiliserons Nmap pour découvrir les ports ouverts et les services exécutés sur les hôtes actifs du réseau cible. 
`nmap -sT -v [Target IP Address] `

-sT : effectue le TCP connect/full open scan et -v : active la sortie détaillée (inclut tous les hôtes et ports dans la sortie).

_L'analyse de connexion TCP effectue une prise de contact à trois avec la machine cible. Dans la prise de contact à trois voies TCP, le client envoie un paquet SYN, que le destinataire accuse réception avec le paquet SYN+ACK. À son tour, le client accuse réception du paquet SYN+ACK avec un paquet ACK pour terminer la connexion. Une fois la poignée de main terminée, le client envoie un paquet RST pour mettre fin à la connexion._

`nmap -sS -v [Target IP Address]`

-sS : effectue le scan furtif/TCP semi-ouvert et -v : active la sortie détaillée (inclut tous les hôtes et ports dans la sortie).

L'analyse furtive consiste à réinitialiser brusquement la connexion TCP entre le client et le serveur avant la fin des signaux de prise de contact à trois voies, et donc à laisser la connexion à moitié ouverte. Cette technique d'analyse peut être utilisée pour contourner les règles de pare-feu, les mécanismes de journalisation et se cacher sous le trafic réseau. 

`nmap -sX -v [Target IP Address]`

-sX : effectue l'analyse de Noël et -v : active la sortie détaillée (inclut tous les hôtes et ports dans la sortie).

L'analyse Xmas envoie une trame TCP à un système cible avec les indicateurs FIN, URG et PUSH définis. Si la cible a ouvert le port, vous ne recevrez aucune réponse du système cible. Si la cible a fermé le port, vous recevrez une réponse du système cible avec un RST.

`nmap -sM -v [Target IP Address]`

-sM : effectue l'analyse TCP Maimon et -v : active la sortie détaillée (inclut tous les hôtes et ports dans la sortie).

Dans l'analyse TCP Maimon, une sonde FIN/ACK est envoyée à la cible ; s'il n'y a pas de réponse, le port est ouvert|filtré, mais si le paquet RST est envoyé en réponse, le port est fermé. 

`nmap -sA -v [Target IP Address]`

-sA : effectue l'analyse de la sonde du drapeau ACK et -v : active la sortie détaillée (inclut tous les hôtes et ports dans la sortie).
Le balayage de sonde d'indicateur ACK envoie un paquet de sonde ACK avec un numéro de séquence aléatoire ; aucune réponse implique que le port est filtré (un pare-feu avec état est présent) et une réponse RST signifie que le port n'est pas filtré. 

nmap -sU -v [Target IP Address]

-sU : effectue l'analyse UDP et -v : active la sortie détaillée (inclut tous les hôtes et ports dans la sortie).

L'analyse UDP utilise le protocole UDP au lieu de TCP. Il n'y a pas de poignée de main à trois pour l'analyse UDP. Il envoie des paquets UDP à l'hôte cible ; aucune réponse signifie que le port est ouvert. Si le port est fermé, un message ICMP port inaccessible est reçu. 

    Analyse d'en-tête IDLE/IPID : Une méthode d'analyse de port TCP qui peut être utilisée pour envoyer une adresse source usurpée à un ordinateur afin de découvrir quels services sont disponibles.

    `nmap -sI -v [adresse IP cible]`

    Analyse SCTP INIT  : un bloc INIT est envoyé à l'hôte cible ; une réponse de bloc INIT+ACK implique que le port est ouvert, et une réponse de bloc ABORT signifie que le port est fermé.

    `nmap -sY -v [adresse IP cible]`

    SCTP COOKIE ECHO Scan : Un bloc COOKIE ECHO est envoyé à l'hôte cible ; aucune réponse implique que le port est ouvert et la réponse ABORT Chunk signifie que le port est fermé.

    `nmap -sZ -v [adresse IP cible]` 

`nmap -sV [Target IP Address]`

-sV : détecte les versions de service.
La détection de version de service vous aide à obtenir des informations sur les services en cours d'exécution et leurs versions sur un système cible. L'obtention d'un numéro de version de service précis vous permet de déterminer les exploits auxquels le système cible est vulnérable.

`nmap -A [Sous-réseau cible]`

-A : active l'analyse agressive. L'option d'analyse agressive prend en charge la détection du système d'exploitation (-O), l'analyse de version (-sV), l'analyse de script (-sC) et le traceroute (--traceroute). Vous ne devez pas utiliser -A contre les réseaux cibles sans autorisation.

### Tâche 4 : Explorer diverses techniques de numérisation réseau à l'aide de Hping3
Hping2/Hping3 est un outil d'analyse de réseau et de création de paquets orienté ligne de commande pour le protocole TCP/IP qui envoie des requêtes d'écho ICMP et prend en charge les protocoles TCP, UDP, ICMP et raw-IP. À l'aide de Hping, vous pouvez étudier le comportement d'un hôte inactif et obtenir des informations sur la cible, telles que les services proposés par l'hôte, les ports prenant en charge les services et le système d'exploitation de la cible.

Ici, nous utiliserons Hping3 pour découvrir les ports ouverts et les services exécutés sur les hôtes actifs du réseau cible. 
`hping3 -A [Target IP Address] -p 80 -c 5`

Dans cette commande, -A spécifie la définition de l'indicateur ACK, -p spécifie le port à analyser (ici, 80 ) et -c spécifie le nombre de paquets (ici, 5 ).
L'analyse ACK envoie un paquet de sonde ACK à l'hôte cible ; aucune réponse signifie que le port est filtré. Si une réponse RST revient, cela signifie que le port est fermé. 

`hping3 -8 0-100 -S [Target IP Address] -V `

Dans cette commande, -8 spécifie un mode de scan, -p spécifie la plage de ports à scanner (ici, 0-100 ) et -V spécifie le mode verbeux.
L'analyse SYN traite principalement de trois des drapeaux : SYN, ACK et RST. Vous pouvez utiliser ces trois indicateurs pour collecter des informations illégales à partir de serveurs pendant le processus d'énumération. 

`hping3 -F -P -U [Target IP Address] -p 80 -c 5 `

Dans cette commande, -F spécifie la définition de l'indicateur FIN, -P spécifie la définition de l'indicateur PUSH, -U spécifie la définition de l'indicateur URG, -c spécifie le nombre de paquets (ici, 5 ) et -p spécifie le port à scanner ( ici, 80 ).
FIN, PUSH et URG analysent le port sur l'adresse IP cible. Si un port est ouvert sur la cible, vous recevrez une réponse. Si le port est fermé, Hping renverra une réponse RST. 

`hping3 --scan 0-100 -S [Target IP Address] `

Dans cette commande, --scan spécifie la plage de ports à analyser, 0-100 spécifie la plage de ports à analyser et -S spécifie la définition de l'indicateur SYN.
Dans le scan TCP furtif, les paquets TCP sont envoyés à l'hôte cible ; si une réponse SYN+ACK est reçue, cela indique que les ports sont ouverts. 


* Analyse ICMP : hping3 -1 [Adresse IP cible] -p 80 -c 5

* Analyse complète du sous-réseau pour l'hôte en direct : hping3 -1 [Sous-réseau cible] --rand-dest -I eth0

* Analyse UDP : hping3 -2 [Adresse IP cible] -p 80 -c 5 

## Atelier 3 : Effectuez la découverte du système d'exploitation 
En tant que hacker éthique professionnel ou pentester, la prochaine étape après avoir découvert les ports ouverts et les services exécutés sur la plage cible d'adresses IP consiste à effectuer la découverte du système d'exploitation. L'identification du système d'exploitation utilisé sur le système cible vous permet d'évaluer les vulnérabilités du système et les exploits qui pourraient fonctionner sur le système pour effectuer des attaques supplémentaires.

**Vue d'ensemble de la découverte du système d'exploitation/de l'acquisition de bannières**

La capture de bannière, ou empreinte digitale du système d'exploitation, est une méthode utilisée pour déterminer le système d'exploitation qui s'exécute sur un système cible distant.

Il existe deux types de techniques de détection de système d'exploitation ou de capture de bannière :

    **Saisie de bannière active** Des paquets spécialement conçus sont envoyés au système d'exploitation distant, et les réponses sont notées, qui sont ensuite comparées à une base de données pour déterminer le système d'exploitation. Les réponses des différents systèmes d'exploitation varient en raison des différences dans l'implémentation de la pile TCP/IP.

    **Saisie de bannière passive** Cela dépend de l'implémentation différentielle de la pile et des différentes manières dont un système d'exploitation répond aux paquets. La capture passive de bannières inclut la capture de bannières à partir de messages d'erreur, la détection du trafic réseau et la capture de bannières à partir d'extensions de page.

Des paramètres tels que TTL et la taille de la fenêtre TCP dans l'en-tête IP du premier paquet d'une session TCP jouent un rôle important dans l'identification du système d'exploitation exécuté sur la machine cible. Le champ TTL détermine la durée maximale pendant laquelle un paquet peut rester dans un réseau, et la taille de la fenêtre TCP détermine la longueur du paquet signalé. Ces valeurs diffèrent selon les systèmes d'exploitation : vous pouvez vous référer au tableau suivant pour connaître les valeurs TTL et la taille de la fenêtre TCP associées aux différents systèmes d'exploitation.  
![time](https://user-images.githubusercontent.com/66558590/167971977-760a533a-43a0-41fa-93b7-f535aee3bf96.png)

### Tâche 1 : Identifiez le système d'exploitation du système cible avec la durée de vie (TTL) et les tailles de fenêtre TCP à l'aide de Wireshark 
Wireshark est un analyseur de protocole réseau qui permet de capturer et de parcourir de manière interactive le trafic s'exécutant sur un réseau informatique. Il est utilisé pour identifier le système d'exploitation cible en reniflant/capturant la réponse générée par la machine cible à la machine à l'origine de la demande. De plus, vous pouvez observer les champs de taille de fenêtre TTL et TCP dans le paquet TCP capturé. À l'aide de ces valeurs, le système d'exploitation cible peut être déterminé.

Ici, nous utiliserons l'outil Wireshark pour effectuer la découverte du système d'exploitation sur le ou les hôtes cibles. 
* tapez ping 10.10.10.16 et appuyez sur Entrée . 
* développez le Internet Protocol Version 4 nœud Détails du paquet volet
* La valeur TTL est enregistrée sous la forme 128 , ce qui signifie que la réponse ICMP provient peut-être d'une machine Windows
* La valeur TTL est enregistrée sous la forme 64 , ce qui signifie que la réponse ICMP provient peut-être d'une machine basée sur Linux. 

### Tâche 2 : Effectuer la découverte du système d'exploitation à l'aide du moteur de script Nmap (NSE) 
Nmap, avec Nmap Script Engine (NSE), peut extraire des informations précieuses considérables du système cible. En plus des commandes Nmap, NSE fournit des scripts qui révèlent toutes sortes d'informations utiles du système cible. En utilisant NSE, vous pouvez obtenir des informations telles que le système d'exploitation, le nom de l'ordinateur, le nom de domaine, le nom de la forêt, le nom de l'ordinateur NetBIOS, le nom de domaine NetBIOS, le groupe de travail, l'heure système d'un système cible, etc.

Ici, nous utiliserons Nmap pour effectuer la découverte du système d'exploitation à l'aide du paramètre -A, du paramètre -O et de NSE. 

`nmap -A [Target IP Address]`

-A : pour effectuer un scan agressif.

_L'analyse prend environ 10 minutes._

`nmap -O [Target IP Address] `

-O : effectue la découverte du système d'exploitation.

`nmap --script smb-os-discovery.nse [Target IP Address] `

--script : spécifie le script personnalisé et smb-os-discovery.nse : tente de déterminer le système d'exploitation, le nom de l'ordinateur, le domaine, le groupe de travail et l'heure actuelle via le protocole SMB (ports 445 ou 139).

### Tâche 3 : Effectuer la découverte du système d'exploitation à l'aide de Unicornscan
Unicornscan est un outil de collecte et de reconnaissance d'informations réseau orienté ligne de commande basé sur Linux. Il s'agit d'un analyseur de ports TCP et UDP asynchrone et d'un récupérateur de bannières qui vous permet de découvrir les ports ouverts, les services, les valeurs TTL, etc. exécutés sur la machine cible. Dans Unicornscan, le système d'exploitation de la machine cible peut être identifié en observant les valeurs TTL dans le résultat de l'analyse acquise.

Ici, nous utiliserons l'outil Unicornscan pour effectuer la découverte du système d'exploitation sur le système cible. 

`unicornscan [Target IP Address] -Iv`

Dans cette commande, -I spécifie un mode immédiat et v spécifie un mode verbeux.

## Atelier 4 : Analyser au-delà de l'IDS et du pare-feu 
En tant que hacker éthique professionnel ou pentester, la prochaine étape après avoir découvert le système d'exploitation de la ou des adresses IP cibles consiste à effectuer une analyse du réseau sans être détecté par les périmètres de sécurité du réseau tels que le pare-feu et l'IDS. Les IDS et les pare-feux sont des mécanismes de sécurité efficaces ; cependant, ils ont encore des limites de sécurité. Vous devrez peut-être lancer des attaques pour exploiter ces limitations à l'aide de diverses techniques d'évasion IDS/pare-feu telles que la fragmentation des paquets, le routage source, l'usurpation d'adresse IP, etc. L'analyse au-delà de l'IDS et du pare-feu vous permet d'évaluer la sécurité de l'IDS et du pare-feu du réseau cible. 

Présentation de l'analyse au-delà de l'IDS et du pare-feu

Un système de détection d'intrusion (IDS) et un pare-feu sont les mécanismes de sécurité destinés à empêcher une personne non autorisée d'accéder à un réseau. Cependant, même les IDS et les pare-feu ont des limites de sécurité. Les pare-feu et les IDS visent à empêcher le trafic malveillant (paquets) d'entrer dans un réseau, mais certaines techniques peuvent être utilisées pour envoyer les paquets voulus à la cible et échapper aux IDS/pare-feu.

Techniques pour échapper à IDS/pare-feu :

    Fragmentation de paquets  : envoyez des paquets de sonde fragmentés à la cible prévue, qui les réassemble après avoir reçu tous les fragments

    Routage source : Spécifie le chemin de routage pour que le paquet malformé atteigne la cible prévue

    Manipulation du port source : manipulez le port source réel avec le port source commun pour échapper à l'IDS/au pare-feu

    adresse IP : génère ou spécifie manuellement les adresses IP des leurres afin que l'IDS/le pare-feu ne puisse pas déterminer l'adresse IP réelle

    adresse IP  : modifiez les adresses IP sources afin que l'attaque semble provenir de quelqu'un d'autre

    Création de paquets personnalisés  : envoyez des paquets personnalisés pour analyser la cible visée au-delà des pare-feu

    Randomisation de l'ordre des hôtes  : Analysez le nombre d'hôtes dans le réseau cible dans un ordre aléatoire pour analyser la cible prévue qui se trouve au-delà du pare-feu

    Envoi de sommes de contrôle incorrectes : envoyez les paquets avec des sommes de contrôle TCP/UPD incorrectes ou erronées à la cible prévue

    Serveurs proxy  : utilisez une chaîne de serveurs proxy pour masquer la source réelle d'une analyse et contourner certaines restrictions IDS/pare-feu

    Anonymiseurs  : utilisez des anonymiseurs qui leur permettent de contourner les censeurs d'Internet et d'échapper à certaines règles d'IDS et de pare-feu

### Tâche 1 : analysez au-delà de l'IDS/du pare-feu à l'aide de diverses techniques d'évasion 
Nmap offre de nombreuses fonctionnalités pour aider à comprendre les réseaux complexes avec des mécanismes de sécurité activés et prend en charge des mécanismes permettant de contourner les défenses mal implémentées. En utilisant Nmap, diverses techniques peuvent être mises en œuvre, qui peuvent contourner les mécanismes de sécurité IDS/pare-feu.

Ici, nous utiliserons Nmap pour échapper à IDS/pare-feu en utilisant diverses techniques telles que la fragmentation de paquets, la manipulation de port source, le MTU et le leurre d'adresse IP. 

`nmap -f [Target IP Address]`

-f est utilisé pour diviser le paquet IP en petits paquets de fragments.

La fragmentation des paquets fait référence à la division d'un paquet de sonde en plusieurs paquets plus petits (fragments) lors de son envoi vers un réseau. Lorsque ces paquets atteignent un hôte, les IDS et les pare-feu derrière l'hôte les mettent généralement tous en file d'attente et les traitent un par un. Cependant, étant donné que cette méthode de traitement implique une plus grande consommation de CPU ainsi que des ressources réseau, la configuration de la plupart des IDS lui fait ignorer les paquets fragmentés lors des analyses de port.

`nmap -g 80 [Target IP Address]`

Dans cette commande, vous pouvez utiliser l' -g ou --source-port pour effectuer la manipulation du port source.
La manipulation du port source fait référence à la manipulation des numéros de port réels avec des numéros de port communs pour échapper à l'IDS/au pare-feu : ceci est utile lorsque le pare-feu est configuré pour autoriser les paquets provenant de ports bien connus comme HTTP, DNS, FTP, etc. 

`nmap -mtu 8 [Target IP Address]`

Dans cette commande, -mtu : spécifie le nombre de Maximum Transmission Unit (MTU) (ici, 8 octets de paquets).
En utilisant MTU, des paquets plus petits sont transmis au lieu d'envoyer un paquet complet à la fois. Cette technique évite le mécanisme de filtrage et de détection activé dans la machine cible.

` nmap -D RND:10 [Target IP Address]`

Dans cette commande, -D : effectue un scan leurre et RND : génère une adresse IP aléatoire et non réservée.

### Tâche 2 : Créer des paquets personnalisés à l'aide de Colasoft Packet Builder pour analyser au-delà de l'IDS/du pare-feu 
Colasoft Packet Builder est un outil qui vous permet de créer des paquets réseau personnalisés pour évaluer la sécurité du réseau. Vous pouvez également sélectionner un paquet TCP à partir des modèles fournis et modifier les paramètres dans l'éditeur de décodeur, l'éditeur hexadécimal ou l'éditeur ASCII pour créer un paquet. Outre la création de paquets, Colasoft Packet Builder prend en charge l'enregistrement de paquets dans des fichiers de paquets et l'envoi de paquets sur le réseau.

Ici, nous utiliserons l'outil Colasoft Packet Builder pour créer des paquets TCP personnalisés afin d'analyser l'hôte cible en contournant l'IDS/pare-feu. 

https://www.colasoft.com/

### Tâche 3 : Créer des paquets UDP et TCP personnalisés à l'aide de Hping3 pour analyser au-delà de l'IDS/du pare-feu
Hping3 est un programme scriptable qui utilise le langage TCL, dans lequel les paquets peuvent être reçus et envoyés via une représentation binaire ou chaîne décrivant les paquets.

Ici, nous utiliserons Hping3 pour créer des paquets UDP et TCP personnalisés afin d'échapper à l'IDS/au pare-feu du réseau cible. 

`hping3 [Target IP Address] --udp --rand-source --data 500`

Ici, --udp spécifie l'envoi des paquets UDP à l'hôte cible, --rand-source active le mode source aléatoire et --data spécifie la taille du corps du paquet.

` hping3 -S [Adresse IP cible] -p 80 -c 5`

Ici, -S spécifie la requête TCP SYN sur la machine cible, -p spécifie l'affectation du port pour envoyer le trafic et -c est le nombre de paquets envoyés à la machine cible.

`hping3 [Target IP Address] --flood`

--flood : effectue l'inondation TCP.

### Tâche 4 : créer des paquets personnalisés à l'aide de Nmap pour analyser au-delà de l'IDS/du pare-feu 
Nmap est un outil d'analyse de réseau qui peut être utilisé pour envoyer des paquets de données personnalisés afin d'analyser l'hôte cible, contournant ainsi divers mécanismes de sécurité tels que l'IDS/pare-feu.

Ici, nous utiliserons Nmap pour effectuer diverses techniques d'analyse telles que l'ajout de données binaires personnalisées, l'ajout d'une chaîne personnalisée, l'ajout de données aléatoires, la randomisation de l'ordre des hôtes et l'envoi de mauvaises sommes de contrôle pour analyser l'hôte cible au-delà de l'IDS/du pare-feu. 

`nmap [Target IP Address] --data 0xdeadbeef `

Nmap utilise --data [chaîne hexadécimale] (ici, 0xdeadbeef ) pour envoyer les données binaires (o et 1) en tant que charges utiles dans les paquets envoyés pour analyser au-delà des pare-feu.

`nmap [Target IP Address] --data-string « Ph34r my l33t skills »`

Nmap utilise --data-string [string] (ici, " Ph34r my l33t skills ") pour envoyer une chaîne régulière en tant que charges utiles dans les paquets envoyés à la machine cible pour une analyse au-delà du pare-feu.

` nmap --data-length 5 [Target IP Address]`

Nmap utilise --data-length [len] (ici, 5 ) pour ajouter le nombre d'octets de données aléatoires à la plupart des paquets envoyés sans aucune charge utile spécifique au protocole.

`nmap --randomize-hosts [Target IP Address]`

Nmap utilise --randomize-hosts pour analyser le nombre d'hôtes dans le réseau cible dans un ordre aléatoire afin d'analyser la cible prévue qui se trouve au-delà du pare-feu.

`nmap --badsum [Target IP Address]`

Nmap utilise --badsum pour envoyer les paquets avec des sommes de contrôle TCP/UPD incorrectes ou fausses à la cible prévue afin d'éviter certains ensembles de règles de pare-feu.

Vous pouvez également utiliser d'autres outils de création de paquets tels que NetScanTools Pro (https://www.netscantools.com), Ostinato (https://www.ostinato.org) et WAN Killer (https://www.solarwinds.com ) pour créer des paquets personnalisés afin d'échapper aux mécanismes de sécurité.

## Atelier 5 : Dessiner des diagrammes de réseau 

Jusqu'à présent, vous avez recueilli des informations sur les ports ouverts, les services exécutés sur les ports, les détails du système d'exploitation, les détails des mécanismes de sécurité, etc. du réseau cible à l'aide de diverses techniques et outils d'analyse des ports et du réseau.

En tant que hacker éthique professionnel ou pentester, la dernière étape du processus de pénétration consiste à dessiner un diagramme de réseau qui aide à identifier la topologie ou l'architecture d'un réseau cible. Le diagramme de réseau aide également à tracer le chemin vers l'hôte cible dans le réseau et vous permet de comprendre la position des pare-feu, IDS, routeurs et autres dispositifs de contrôle d'accès.

En tant que hacker éthique professionnel ou testeur de plumes, vous devriez être en mesure de créer une représentation graphique de la topologie du réseau utilisée dans le réseau cible. Les diagrammes de réseau peuvent être utilisés pour lancer d'autres attaques sur le réseau cible. 

### Tâche 1 : Dessiner des diagrammes de réseau à l'aide de Network Topology Mapper
Network Topology Mapper découvre un réseau et produit un diagramme de réseau complet qui intègre les données de topologie OSI Layer 2 et Layer 3. Il détecte automatiquement les nouveaux périphériques et les modifications de la topologie du réseau, simplifie la gestion des stocks pour les actifs matériels et logiciels et répond aux besoins de création de rapports pour la conformité PCI et d'autres exigences réglementaires.

Ici, nous utiliserons Network Topology Mapper pour dessiner des diagrammes de réseau du réseau cible. 

https://www.solarwinds.com/fr/network-topology-mapper

Vous pouvez également utiliser d'autres outils de découverte de réseau tels que OpManager (https://www.manageengine.com), The Dude (https://mikrotik.com), NetSurveyor (http://nutsaboutnets.com), NetBrain (https: //www.netbraintech.com) et Spiceworks Network Mapping Tool (https://www.spiceworks.com) pour dessiner le diagramme de réseau du réseau cible. 

## Atelier 6 : Effectuer une numérisation réseau à l'aide de divers outils de numérisation

Les informations obtenues dans les étapes précédentes peuvent être insuffisantes pour révéler les vulnérabilités potentielles du réseau cible : il peut y avoir plus d'informations disponibles qui pourraient aider à trouver des failles dans le réseau cible. En tant que pirate informatique éthique et testeur de plumes, vous devez rechercher autant d'informations que possible sur les systèmes du réseau cible en utilisant divers outils d'analyse du réseau en cas de besoin. Ce laboratoire démontrera d'autres techniques/commandes/méthodes qui peuvent vous aider à extraire des informations sur les systèmes du réseau cible à l'aide de divers outils d'analyse.

### Tâche 1 : Analyser un réseau cible à l'aide de Metasploit
Metasploit Framework est un outil qui fournit des informations sur les vulnérabilités de sécurité du système de l'organisation cible et facilite les tests d'intrusion et le développement de signatures IDS. Il facilite les tâches des attaquants, des auteurs d'exploit et des auteurs de charge utile. Un avantage majeur du framework est l'approche modulaire, c'est-à-dire qu'il permet la combinaison de n'importe quel exploit avec n'importe quelle charge utile.

Ici, nous utiliserons Metasploit pour découvrir les hôtes actifs, les ports ouverts, les services en cours d'exécution et les détails du système d'exploitation des systèmes présents dans le réseau cible. 

* service postgresql start
* msfconsole
* db_status
* msfdb init 
* service postgresql restart
* msfconsole
* db_status
* Tapez nmap -Pn -sS -A -oX Test 10.10.10.0/24
* Une fois l'analyse terminée, Nmap affiche le nombre d'hôtes actifs dans le réseau cible
* tapez db_import Test
* Tapez hôtes
* Tapez services ou db_services
_En plus d'exécuter Nmap, il existe une variété d'autres analyseurs de ports disponibles dans le cadre Metasploit pour analyser les systèmes cibles._

* Tapez search portscan
* nous allons utiliser le auxiliaire/scanner/portscan/syn pour effectuer un scan SYN sur les systèmes cibles. Pour ce faire, tapez use auxiliaire/scanner/portscan/syn
* Modifier les config
*  tapez run
* Pour charger le auxiliaire/scanner/portscan/tcp , tapez use auxiliaire/scanner/portscan/tcp
* use auxiliaire/scanner/smb/smb_version
* use auxiliaire/scanner/ftp/ftp_version 

























