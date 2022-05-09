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