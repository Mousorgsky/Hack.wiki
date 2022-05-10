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