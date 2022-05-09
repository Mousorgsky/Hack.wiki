# Welcome to the ceh-pratical wiki!
##  Module 02: Footprinting and Reconnaissance
### Tâche 1 : Recueillir des informations à l'aide des techniques avancées de piratage de Google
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


