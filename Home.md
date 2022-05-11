# Module 02: Footprinting and Reconnaissance
## Atelier 1 : Effectuez une empreinte via les moteurs de recherche 
### Tâche 1 : Recueillir des informations à l'aide des techniques avancées de piratage de Google
Le piratage Google avancé fait référence à l'art de créer des requêtes complexes sur les moteurs de recherche en utilisant des opérateurs Google avancés pour extraire des informations sensibles ou cachées sur une entreprise cible à partir des résultats de recherche Google. Cela peut fournir des informations sur les sites Web vulnérables à l'exploitation. 

**intitle:login site:eccouncil.org** : Cette commande de recherche utilise intitle et site de Google, qui limitent les résultats aux pages du eccouncil.org contenant les  pages de connexion (login).

**EC-Council filetype:pdf** :Ici, le type de fichier pdf est recherché pour l'organisation cible EC-Council.

**cache ** :Cet opérateur vous permet de visualiser la version en cache de la page Web. [cache:www.eccouncil.org]- La requête renvoie la version en cache du site Web www.eccouncil.org 

**allinurl **: cet opérateur limite les résultats aux pages contenant tous les termes de requête spécifiés dans l'URL. [allinurl : EC-Council career] : la requête renvoie uniquement les pages contenant les mots "EC-Council" et "career" dans l'URL.

**inurl **: Cet opérateur limite les résultats aux pages contenant le mot spécifié dans l'URL [inurl: copy site:www.eccouncil.org]—La requête renvoie uniquement les pages du site EC-Council dans lesquelles l'URL contient le mot "copy"

**allintitle** : cet opérateur limite les résultats aux pages contenant tous les termes de la requête spécifiés dans le titre. [allintitle: detect malware]—La requête renvoie uniquement les pages contenant les mots "detect" et "malware" dans le titre

**inanchor **: cet opérateur limite les résultats aux pages contenant les termes de requête spécifiés dans le texte d'ancrage sur les liens vers la page. [Anti-virus inanchor:Norton]—La requête renvoie uniquement les pages avec un texte d'ancrage sur les liens vers les pages contenant le mot « Norton » et la page contenant le mot « Anti-virus »

**allinanchor**  : cet opérateur limite les résultats aux pages contenant tous les termes de requête spécifiés dans le texte d'ancrage sur les liens vers la page. [allinanchor : meilleur fournisseur de services cloud] : la requête renvoie uniquement les pages dans lesquelles le texte d'ancrage des liens vers les pages contient les mots « meilleur », « cloud », « service » et « fournisseur »

**lien** : cet opérateur recherche des sites Web ou des pages contenant des liens vers le site Web ou la page spécifié(e). [link:www.eccouncil.org]—Trouve les pages qui pointent vers la page d'accueil d'EC-Council

**related** : Cet opérateur affiche les sites Web similaires ou liés à l'URL spécifiée. [connexe : www.eccouncil.org] : Query fournit à la page de résultats du moteur de recherche Google des sites Web similaires à eccouncil.org

**info** : cet opérateur trouve des informations pour la page Web spécifiée. [info:eccouncil.org]—La requête fournit des informations sur la page d'accueil www.eccouncil.org

**emplacement** : Cet opérateur trouve des informations pour un emplacement spécifique. [emplacement : EC-Council] : la requête vous donne des résultats basés sur le terme EC-Council 

### Tâche 2 : recueillir des informations à partir des moteurs de recherche vidéo
Les moteurs de recherche vidéo sont des moteurs de recherche basés sur Internet qui parcourent le Web à la recherche de contenu vidéo. Ces moteurs de recherche fournissent soit la fonctionnalité de téléchargement et d'hébergement du contenu vidéo sur leurs propres serveurs Web, soit ils peuvent analyser le contenu vidéo, qui est hébergé en externe.

Ici, nous effectuerons une recherche vidéo avancée et une recherche d'image inversée à l'aide du moteur de recherche YouTube et de l'outil d'analyse vidéo Youtube DataViewer. 

* https://citizenevidence.amnestyusa.org/ (Youtube DataViewer)
* https://tineye.com/ (Reverse Image Search)
* https://images.search.yahoo.com/ (Yahoo Image Search)
* https://video.search.yahoo.com (Yahoo Video Search)
* https://video.google.com (Google videos)
* https://www.videoreverser.com/ (VideoReverser.com )

### Tâche 3 : recueillir des informations à partir des moteurs de recherche FTP
Les moteurs de recherche FTP (File Transfer Protocol) sont utilisés pour rechercher des fichiers situés sur les serveurs FTP ; ces fichiers peuvent contenir des informations précieuses sur l'organisation cible. De nombreuses industries, institutions, entreprises et universités utilisent des serveurs FTP pour conserver des archives de fichiers volumineux et d'autres logiciels partagés entre leurs employés. Les moteurs de recherche FTP fournissent des informations sur les fichiers et répertoires critiques, y compris des informations précieuses telles que les stratégies commerciales, les documents fiscaux, les dossiers personnels des employés, les dossiers financiers, les logiciels sous licence et d'autres informations confidentielles.

Ici, nous utiliserons le moteur de recherche FTP de l'indexeur FTP NAPALM pour extraire des informations FTP critiques sur l'organisation cible. 
https://www.searchftps.net/ (FTP Indexer)
### Tâche 4 : recueillir des informations à partir des moteurs de recherche IoT
Les moteurs de recherche IoT parcourent Internet à la recherche d'appareils IoT accessibles au public. Ces moteurs de recherche fournissent des informations cruciales, y compris le contrôle des systèmes SCADA (Supervisory Control and Data Acquisition), des systèmes de contrôle du trafic, des appareils électroménagers connectés à Internet, des appareils industriels, des caméras de vidéosurveillance, etc.

Ici, nous rechercherons des informations sur tout appareil IoT vulnérable dans l'organisation cible à l'aide du moteur de recherche Shodan IoT.
 
https://www.shodan.io/

## Atelier 2 : Réaliser une empreinte via des services Web
### Tâche 1 : Trouver les domaines et sous-domaines de l'entreprise à l'aide de Netcraft
Les domaines et sous-domaines font partie de l'infrastructure réseau critique de toute organisation. Les domaines de premier niveau (TLD) et les sous-domaines d'une entreprise peuvent fournir de nombreuses informations utiles telles que l'historique de l'organisation, les services et produits, et les informations de contact. Un site Web public est conçu pour montrer la présence d'une organisation sur Internet et est accessible gratuitement.

Ici, nous allons extraire les domaines et sous-domaines de l'entreprise à l'aide du service Web Netcraft. 

https://www.netcraft.com  

Vous pouvez également utiliser des outils tels que Sublist3r (https://www.kali.org/tools/sublist3r/), Pentest-Tools Find Subdomains (https://pentest-tools.com), etc. pour identifier les domaines et sous-domaines de tout site Web cible. 

### Tâche 2 : Recueillir des informations personnelles à l'aide du service de recherche de personnes en ligne PeekYou
Les services de recherche de personnes en ligne, également appelés sites Web d'archives publiques, sont utilisés par de nombreuses personnes pour trouver des informations personnelles sur d'autres personnes ; ces services fournissent des noms, adresses, coordonnées, date de naissance, photographies, vidéos, profession, détails sur la famille et les amis, profils de réseaux sociaux, informations sur la propriété et antécédents facultatifs sur les vérifications judiciaires.

Ici, nous recueillerons des informations sur une personne de l'organisation cible en effectuant une recherche de personnes à l'aide du service de recherche de personnes en ligne PeekYou. 

https://www.peekyou.com

Vous pouvez également utiliser pipl (https://pipl.com), Intelius (https://www.intelius.com), BeenVerified (https://www.beenverified.com), etc., qui sont des services de recherche de personnes pour recueillir des renseignements personnels sur les employés clés de l'organisation cible.

### Tâche 3 : Rassemblez une liste de diffusion à l'aide de theHarvester 
Les e-mails sont des sources de messagerie cruciales pour l'échange d'informations. L'identifiant de messagerie est considéré par la plupart des gens comme l'identification personnelle des employés ou des organisations. Ainsi, la collecte des identifiants de messagerie du personnel critique est l'une des tâches clés des pirates éthiques.

Ici, nous rassemblerons la liste des identifiants de messagerie liés à une organisation cible à l'aide de l'outil Harvester.

theHarvester : Cet outil rassemble les e-mails, les sous-domaines, les hôtes, les noms des employés, les ports ouverts et les bannières de différentes sources publiques telles que les moteurs de recherche, les serveurs de clés PGP et la base de données informatique SHODAN, et utilise Google, Bing, SHODAN, etc. pour extraire des informations précieuses du domaine cible. Cet outil est destiné à aider les pirates éthiques et les pentester dans les premières étapes de l'évaluation de la sécurité à comprendre l'empreinte de l'organisation sur Internet. Il est également utile pour quiconque souhaite savoir quelles informations organisationnelles sont visibles pour un attaquant. 

* https://www.kali.org/tools/theharvester/
* https://github.com/laramies/theHarvester

### Tâche 4 : Recueillir des informations à l'aide de la recherche Web profonde et sombre
Le Web profond se compose de pages Web et de contenus qui sont masqués et non indexés et qui ne peuvent pas être localisés à l'aide d'un navigateur Web et de moteurs de recherche traditionnels. Il est accessible par des moteurs de recherche tels que Tor Browser et The WWW Virtual Library. Le dark web ou dark net est un sous-ensemble du deep web, où n'importe qui peut naviguer de manière anonyme sans être tracé. La recherche sur le Web profond et sombre peut fournir des informations critiques telles que les détails de la carte de crédit, les informations sur les passeports, les détails de la carte d'identité, les dossiers médicaux, les comptes de médias sociaux, les numéros de sécurité sociale (SSN), etc. 

https://www.torproject.org/
http://www.vlib.org/

*     The Hidden Wiki est un site oignon qui fonctionne comme un service Wikipédia de sites Web cachés. (http://zqktlwi4fecvo6ri.onion/wiki/index.php/Main_Page)

*     FakeID est un site oignon pour créer de faux passeports (http://fakeidskhfik46ux.onion/)

*     Le Paypal Cent est un site oignon qui vend des comptes PayPal avec de bons soldes (http://nare7pqnmnojs2pg.onion/) 

Vous pouvez également utiliser des outils tels que ExoneraTor (https://metrics.torproject.org), le moteur de recherche OnionLand (https://onionlandsearchengine.com), etc. pour effectuer une navigation Web profonde et sombre. 

### Tâche 5 : Déterminer le système d'exploitation cible via l'empreinte passive 
Les informations sur le système d'exploitation sont cruciales pour tout pirate éthique. Les pirates éthiques peuvent acquérir des détails sur le système d'exploitation exécuté sur la machine cible en exécutant diverses techniques d'empreinte passive.

Ici, nous allons collecter des informations sur le système d'exploitation cible via une empreinte passive à l'aide du service Web Censys. 

https://censys.io/domain?q=
## Atelier 3 Effectuez une empreinte via des sites de réseaux sociaux 
En tant que hacker éthique professionnel, lors de la collecte d'informations, vous devez collecter des informations personnelles sur les employés occupant des postes critiques dans l'organisation cible. par exemple, le responsable de la sécurité de l'information, l'architecte de la sécurité ou l'administrateur réseau. En faisant une empreinte via les sites de réseaux sociaux, vous pouvez extraire des informations personnelles telles que le nom, le poste, le nom de l'organisation, l'emplacement actuel et les diplômes. De plus, vous pouvez trouver des informations professionnelles telles que l'entreprise ou l'entreprise, l'emplacement actuel, le numéro de téléphone, l'identifiant de messagerie, les photos, les vidéos, etc. Les informations recueillies peuvent être utiles pour effectuer de l'ingénierie sociale et d'autres types d'attaques avancées.

### Tâche 1 : Recueillir les informations sur les employés de LinkedIn à l'aide de theHarvester 
LinkedIn est un site de réseautage social pour les professionnels de l'industrie. Il relie les ressources humaines du monde pour favoriser la productivité et le succès. Le site contient des informations personnelles telles que le nom, le poste, le nom de l'organisation, l'emplacement actuel, les diplômes, etc.

Ici, nous allons recueillir des informations sur les employés (nom et fonction) d'une organisation cible qui sont disponibles sur LinkedIn à l'aide de l'outil Harvester. 

` theHarvester -d eccouncil -l 200 -b linkedin `
### Tâche 2 : Recueillir des informations personnelles sur divers sites de réseaux sociaux à l'aide de Sherlock 

Sherlock est un outil basé sur python qui est utilisé pour recueillir des informations sur une personne cible sur divers sites de réseaux sociaux. Sherlock recherche un grand nombre de sites de réseaux sociaux pour un utilisateur cible donné, localise la personne et affiche les résultats avec l'URL complète liée à la personne cible.

https://github.com/sherlock-project/sherlock 
Vous pouvez également utiliser des outils tels que Social Searcher (https://www.social-searcher.com), UserRecon (https://github.com/vijaysahuofficial/UserReCon), etc. pour recueillir des informations supplémentaires relatives à l'entreprise cible et à ses employés à partir des réseaux sociaux. sites de mise en réseau. 

### Tâche 3 : Recueillir des informations à l'aide de Followerwonk 
Followerwonk est un outil en ligne qui vous aide à explorer et à développer votre graphe social, en approfondissant les analyses de Twitter ; par exemple, Qui sont vos abonnés ? Où sont-ils situés ? Quand tweetent-ils ? Cela peut être utilisé pour recueillir des informations Twitter sur n'importe quelle organisation ou individu cible.

https://followerwonk.com/analyze 💯 
Vous pouvez également utiliser Hootsuite (https://hootsuite.com), Sysomos (https://www.sysomos.com), etc. pour recueillir des informations supplémentaires relatives à l'entreprise cible et à ses employés à partir des sites de réseaux sociaux. 

## Atelier 4 : Réaliser une empreinte de site Web 
### Tâche 1 : recueillir des informations sur un site Web cible à l'aide de l'utilitaire de ligne de commande Ping 
Ping est un utilitaire d'administration réseau utilisé pour tester l'accessibilité d'un hôte sur un réseau IP et mesurer le temps d'aller-retour pour les messages envoyés de l'hôte d'origine à un ordinateur de destination. La commande ping envoie une demande d'écho ICMP à l'hôte cible et attend une réponse ICMP. Au cours de ce processus de demande-réponse, ping mesure le temps entre la transmission et la réception, appelé temps d'aller-retour, et enregistre toute perte de paquets. La commande ping aide à obtenir des informations sur le domaine et l'adresse IP du site Web cible. 

https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ping 

### Tâche 2 : recueillir des informations sur un site Web cible à l'aide de Central Ops
CentralOps (centralops.net) est un scanner de réseau en ligne gratuit qui examine les domaines et les adresses IP, les enregistrements DNS, traceroute, nslookup, les recherches whois, etc. 

https://centralops.net/co/

### Tâche 3 : Extraire les données d'une entreprise à l'aide de Web Data Extractor 
L'extraction de données Web est le processus d'extraction de données à partir de pages Web disponibles sur le site Web de l'entreprise. Les données d'une entreprise telles que les coordonnées (e-mail, téléphone et fax), les URL, les balises méta (titre, description, mot-clé) pour la promotion du site Web, les annuaires, la recherche sur le Web, etc. sont des sources d'informations importantes pour un pirate éthique. Les araignées Web (également appelées robot d'indexation Web ou robot Web) telles que Web Data Extractor effectuent des recherches automatisées sur le site Web cible et extraient les informations spécifiées du site Web cible.

Ici, nous allons collecter les données de l'entreprise cible à l'aide de l'outil Web Data Extractor.

http://www.webextractor.com/ 👍 

Vous pouvez également utiliser d'autres araignées Web telles que ParseHub (https://www.parsehub.com), SpiderFoot (https://www.spiderfoot.net), etc. pour extraire les données de l'organisation cible.
### Tâche 4 : Mettre en miroir un site Web cible à l'aide de HTTrack Web Site Copier 
La mise en miroir de sites Web est le processus de création d'une réplique ou d'un clone du site Web d'origine. cette mise en miroir du site Web vous aide à bien empreinter le site Web sur votre système local et vous permet de télécharger un site Web dans un répertoire local, d'analyser tous les répertoires, HTML, images, flash, vidéos et autres fichiers du serveur sur votre ordinateur.

Vous pouvez dupliquer des sites Web à l'aide d'outils de mise en miroir de sites Web tels que HTTrack Web Site Copier. HTTrack est un utilitaire de navigateur hors ligne qui télécharge un site Web depuis Internet vers un répertoire local, crée tous les répertoires de manière récursive et transfère le code HTML, les images et d'autres fichiers du serveur Web vers un autre ordinateur.

Ici, nous utiliserons l'outil HTTrack Web Site Copier pour refléter l'intégralité du site Web de l'organisation cible, le stocker sur le lecteur système local et parcourir le site Web local pour identifier les exploits et les vulnérabilités possibles. 

https://www.httrack.com/page/1/fr/index.html

### Tâche 5 : Rassembler une liste de mots à partir du site Web cible à l'aide de CeWL
Les mots disponibles sur le site Web cible peuvent révéler des informations critiques qui peuvent aider à effectuer une exploitation ultérieure. CeWL est une application ruby ​​qui est utilisée pour explorer une URL cible donnée à une profondeur spécifiée, éventuellement en suivant des liens externes, et renvoie une liste de mots uniques qui peuvent être utilisés pour déchiffrer les mots de passe.

* https://www.kali.org/tools/cewl/
* https://github.com/digininja/CeWL

* `cewl -d 2 -m 5 www.certifiedhacker.com`
* `cewl -w wordlist.txt -d 2 -m 5 www.certifiedhacker.com`
-d représente la profondeur pour parcourir le site Web (ici, 2 ) et -m représente la longueur minimale des mots (ici, 5 ).
-w - Ecrit la sortie dans le fichier (ici, wordlist.txt )
## Atelier 5 : Réaliser l'empreinte des e-mails 
En tant que hacker éthique professionnel, vous devez être en mesure de suivre les e-mails d'individus (employés) d'une organisation cible pour collecter des informations critiques qui peuvent aider à élaborer une stratégie de piratage efficace. Le suivi des e-mails vous permet de collecter des informations telles que les adresses IP, les serveurs de messagerie, les détails du système d'exploitation, la géolocalisation, les informations sur les fournisseurs de services impliqués dans l'envoi du courrier, etc. En utilisant ces informations, vous pouvez effectuer de l'ingénierie sociale et d'autres attaques avancées.

### Tâche 1 : recueillir des informations sur une cible en suivant les e-mails à l'aide d'eMailTrackerPro
L'en-tête de l'e-mail est un élément crucial de tout e-mail et il est considéré comme une excellente source d'informations pour tout pirate éthique lançant des attaques contre une cible. Un en-tête de courrier électronique contient les détails de l'expéditeur, les informations de routage, le schéma d'adressage, la date, le sujet, le destinataire, etc. De plus, l'en-tête de courrier électronique aide les pirates éthiques à tracer le chemin de routage emprunté par un courrier électronique avant de le remettre au destinataire.

Ici, nous allons recueillir des informations en analysant l'en-tête de l'e-mail à l'aide de eMailTrackerPro. 

http://www.emailtrackerpro.com/

Vous pouvez également utiliser des outils de suivi des e-mails tels qu'Infoga (https://github.com/m4ll0k/Infoga), Mailtrack (https://mailtrack.io), etc. pour suivre un e-mail et extraire des informations cibles telles que l'identité de l'expéditeur, le serveur de messagerie, le nom de l'expéditeur. Adresse IP, emplacement, etc.

## Atelier 6 : Effectuez une empreinte Whois
Au cours du processus d'empreinte, il est important de collecter des informations sur l'adresse IP cible et le domaine obtenus lors des étapes précédentes de collecte d'informations. En tant que hacker éthique professionnel ou testeur d'intrusion, vous devriez être en mesure d'effectuer une empreinte Whois sur la cible ; cette méthode fournit des informations sur le domaine cible telles que le propriétaire, son bureau d'enregistrement, les détails d'enregistrement, le serveur de noms, les informations de contact, etc. À l'aide de ces informations, vous pouvez créer une carte du réseau de l'organisation, effectuer des attaques d'ingénierie sociale et obtenir des détails internes du réseau.
### Tâche 1 : effectuer une recherche Whois à l'aide de DomainTools
Ici, nous rassemblerons des informations sur la cible en effectuant une recherche Whois à l'aide de DomainTools. 
https://whois.domaintools.com/

Vous pouvez également utiliser d'autres outils de recherche Whois tels que SmartWhois (https://www.tamos.com), Batch IP Converter (http://www.sabsoft.com), etc. pour extraire des informations Whois cibles supplémentaires.
## Atelier 7 : effectuer une empreinte DNS 
En tant que hacker éthique professionnel, vous devez rassembler les informations DNS d'un domaine cible obtenues lors des étapes précédentes. Vous devez effectuer une empreinte DNS pour collecter des informations sur les serveurs DNS, les enregistrements DNS et les types de serveurs utilisés par l'organisation cible. Les données de zone DNS incluent les noms de domaine DNS, les noms d'ordinateur, les adresses IP, les serveurs de messagerie de domaine, les enregistrements de service et bien plus encore sur un réseau cible.

À l'aide de ces informations, vous pouvez déterminer les principaux hôtes connectés au réseau et effectuer des attaques d'ingénierie sociale pour recueillir encore plus d'informations. 
### Tâche 1 : collecte des informations DNS à l'aide de l'utilitaire de ligne de commande nslookup et de l'outil en ligne
nslookup est un utilitaire de ligne de commande d'administration réseau, généralement utilisé pour interroger le DNS afin d'obtenir un mappage de nom de domaine ou d'adresse IP ou pour tout autre enregistrement DNS spécifique. Cet utilitaire est disponible à la fois en tant qu'utilitaire de ligne de commande et application Web.

Ici, nous allons effectuer la collecte d'informations DNS sur les organisations cibles à l'aide de l'utilitaire de ligne de commande nslookup et de l'application Web NSLOOKUP. 

* https://gist.github.com/eguyd/b87528d0863bd59c0907e9cdc708b38e 
* http://www.kloth.net/services/nslookup.php
### Tâche 2 : effectuer une recherche DNS inversée à l'aide de la vérification de domaine IP inversée et de DNSRecon
La recherche DNS est utilisée pour trouver les adresses IP pour un nom de domaine donné, et l'opération DNS inverse est effectuée pour obtenir le nom de domaine d'une adresse IP donnée.

Ici, nous effectuerons une recherche DNS inversée à l'aide de l'outil de vérification inversée du domaine IP de votre signal pour trouver les autres domaines/sites qui partagent le même serveur Web que notre serveur cible.

Ici, nous effectuerons également une recherche DNS inversée à l'aide de DNSRecon sur la plage IP afin de localiser un enregistrement DNS PTR pour ces adresses IP. 

https://www.kali.org/tools/dnsrecon/
https://www.yougetsignal.com/tools/web-sites-on-web-server/
`dnsrecon -r  IP-range`

## Atelier 8 : Réaliser une empreinte réseau 
Avec l'adresse IP, le nom d'hôte et le domaine obtenus lors des étapes précédentes de collecte d'informations, en tant que pirate éthique professionnel, votre prochaine tâche consiste à effectuer une empreinte réseau pour collecter les informations liées au réseau d'une organisation cible telles que la plage de réseau, traceroute, TTL valeurs, etc. Ces informations vous aideront à créer une carte du réseau cible et à effectuer une attaque man-in-the-middle.
### Tâche 1 : Localiser la plage réseau 
Les informations sur la portée du réseau aident à créer une carte du réseau cible. À l'aide de la plage réseau, vous pouvez collecter des informations sur la structure du réseau et sur les machines actives des réseaux. En outre, cela aide également à identifier la topologie du réseau et à accéder au dispositif de contrôle et au système d'exploitation utilisés dans le réseau cible.

Ici, nous allons localiser la portée du réseau à l'aide de l'outil de recherche de la base de données ARIN Whois

https://www.arin.net/about/welcome/region

### Tâche 2 : effectuer un traçage réseau sur des machines Windows et Linux 
La route est le chemin parcouru par le paquet réseau entre la source et la destination. Le traçage réseau est un processus d'identification du chemin et des hôtes situés entre la source et la destination. Le traçage réseau fournit des informations critiques telles que l'adresse IP des hôtes situés entre la source et la destination, ce qui vous permet de cartographier la topologie du réseau de l'organisation. Traceroute peut être utilisé pour extraire des informations sur la topologie du réseau, les routeurs de confiance, les emplacements de pare-feu, etc.

Ici, nous allons effectuer un traçage réseau en utilisant à la fois des machines Windows et Linux. 

**Windows**
`tracert /? `
`tracert -h 5 www.certifiedhacker.com`

**Linux**
`traceroute www.certifiedhacker.com`
Vous pouvez également utiliser d'autres outils de traceroute tels que VisualRoute (http://www.visualroute.com), Traceroute NG (https://www.solarwinds.com), etc. pour extraire des informations supplémentaires sur le réseau de l'organisation cible. 

### Atelier 9 : Réaliser une empreinte à l'aide de divers outils d'empreinte 
Scénario de laboratoire

Les informations recueillies lors des étapes précédentes peuvent ne pas être suffisantes pour révéler les vulnérabilités potentielles de la cible. Il pourrait y avoir plus d'informations disponibles qui pourraient aider à trouver des failles dans la cible. En tant que pirate informatique éthique, vous devez rechercher autant d'informations que possible sur la cible à l'aide de divers outils. Cette activité de laboratoire montrera quelles autres informations vous pouvez extraire de la cible à l'aide de divers outils d'empreinte. 

### Tâche 1 : Empreinte d'une cible à l'aide de Recon-ng
https://www.blackhillsinfosec.com/wp-content/uploads/2019/11/recon-ng-5.x-cheat-sheet-Sheet1-1.pdf
### Task 2: Footprinting a Target using Maltego
Maltego est un outil d'empreinte utilisé pour recueillir un maximum d'informations à des fins de piratage éthique, de criminalistique informatique et de pentesting. Il fournit une bibliothèque de transformations pour découvrir des données provenant de sources ouvertes et visualise ces informations sous forme de graphique, adapté à l'analyse des liens et à l'exploration de données. Maltego vous fournit une interface graphique qui rend la visualisation de ces relations instantanée et précise, et permet même de voir les connexions cachées.

Ici, nous rassemblerons une variété d'informations sur l'organisation cible utilisant Maltego. 
https://docs.maltego.com/support/home
### Tâche 3 : Empreinte d'une cible à l'aide d'OSRFramework 
OSRFramework est un ensemble de bibliothèques utilisées pour effectuer des tâches Open Source Intelligence. Ils incluent des références à de nombreuses applications différentes liées à la vérification des noms d'utilisateur, aux recherches DNS, à la recherche de fuites d'informations, à la recherche approfondie sur le Web, à l'extraction d'expressions régulières et bien d'autres. Il fournit également un moyen de faire ces requêtes graphiquement ainsi que plusieurs interfaces avec lesquelles interagir, telles que OSRFConsole ou une interface Web. 

https://github.com/i3visio/osrframework
https://www.kali.org/tools/osrframework/

`usufy.py -n [nom d'utilisateur ou nom de profil cible] -p [plate-forme cible] `
`domainfy.py -n [Nom de domaine] -t all`

* searchfy.py - Rassemble des informations sur les utilisateurs sur les pages de réseaux sociaux.
* mailfy.py - Rassemble des informations sur les comptes de messagerie
* phonefy.py - Vérifie l'existence d'une série de téléphones donnée
* entify.py - Extrait les entités à l'aide d'expressions régulières à partir des URL fournies 

### Tâche 4 : Empreinte d'une cible à l'aide de BillCipher
BillCipher est un outil de collecte d'informations pour un site Web ou une adresse IP. À l'aide de cet outil, vous pouvez collecter des informations telles que la recherche DNS, la recherche Whois, la recherche GeoIP, la recherche de sous-réseau, le scanner de port, les liens de page, le transfert de zone, l'en-tête HTTP, etc. Ici, nous utiliserons l'outil BillCipher pour créer une URL de site Web cible. 

https://github.com/bahatiphill/BillCipher
Vous pouvez également utiliser des outils d'empreinte tels que Recon-Dog (https://github.com/s0md3v/ReconDog), Th3Inspector (https://github.com/Moham3dRiahi/Th3inspector), Raccoon (https://github.com), Orb (https:/ /github.com), etc. pour recueillir des informations supplémentaires liées à l'entreprise cible

### Tâche 5 : Empreinte d'une cible à l'aide du cadre OSINT
OSINT Framework est un cadre de collecte de renseignements open source qui aide les professionnels de la sécurité à effectuer une empreinte et une reconnaissance automatisées, des recherches OSINT et la collecte de renseignements. Il se concentre sur la collecte d'informations à partir d'outils ou de ressources gratuits. Ce cadre comprend une interface Web simple qui répertorie divers outils OSINT classés par catégorie et s'affiche sous la forme d'une arborescence OSINT sur l'interface Web.

Le cadre OSINT comprend les indicateurs suivants avec les outils disponibles :

    (T) - Indique un lien vers un outil qui doit être installé et exécuté localement
    (D) - Google Dork
    (R) - Nécessite une inscription
    (M) - Indique une URL qui contient le terme de recherche et l'URL elle-même doit être modifiée manuellement

Ici, nous utiliserons le cadre OSINT pour explorer les catégories d'empreinte et les outils associés. 
https://osintframework.com/ 







