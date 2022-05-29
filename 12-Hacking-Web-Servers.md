## Tâche 1 : Collecte d'informations à l'aide de Ghost Eye 
Ghost Eye est un outil de collecte d'informations écrit en Python 3. Pour fonctionner, Ghost Eye n'a besoin que d'un domaine ou d'une adresse IP. Ghost Eye peut fonctionner avec n'importe quelle distribution Linux si elle prend en charge Python 3.

Ghost Eye rassemble des informations telles que la recherche Whois, la recherche DNS, EtherApe, l'analyse de port Nmap, la capture d'en-tête HTTP, le test de détournement de clic, le scanner Robots.txt, la capture de lien, la recherche d'emplacement IP et le traceroute. 

`pip3 install -r requirements.txt`

`tapez python3 ghost_eye.py et appuyez sur Entrée . `

`Effectuons une recherche Whois. Tapez 1 pour l' Entrez votre choix : et appuyez sur Entrée . `

`Tapez Certifiedhacker.com dans le Enter Domain or IP Address : et appuyez sur Enter `

`Effectuons une recherche DNS sur Certifiedhacker.com. Dans le champ Entrez votre choix , tapez 2 et appuyez sur Entrée pour effectuer une recherche DNS. `

`Le Entrer le domaine ou l'adresse IP s'affiche ; tapez certificatehacker.com et appuyez sur Entrée . `

`Maintenant, effectuez le test de détournement de clic . Tapez 6 dans le Entrez votre choix et appuyez sur Entrée . `

## Tâche 2 : effectuer une reconnaissance de serveur Web à l'aide de Skipfish 
Skipfish est un outil de reconnaissance de la sécurité d'une application Web active (déployée sur un serveur Web). Il prépare un sitemap interactif pour le site ciblé en effectuant une analyse récursive et des sondes basées sur un dictionnaire. La carte résultante est ensuite annotée avec la sortie d'un certain nombre de contrôles de sécurité actifs (mais, espérons-le, non perturbateurs). Le rapport final généré par l'outil est destiné à servir de base aux évaluations professionnelles de la sécurité des applications Web. 

`tapez skipfish -o /root/test -S /usr/share/skipfish/dictionaries/complete.wl http://[IP Address of Windows Server 2016]:8080 et appuyez sur Entrée . `
## Tâche 3 : Empreinte d'un serveur Web à l'aide de l'outil httprecon
httprecon est un outil d'empreintes digitales avancées pour les serveurs Web. Cet outil effectue des attaques par capture de bannière, une énumération de code d'état et une analyse de l'ordre des en-têtes sur son serveur Web cible.
![image](https://user-images.githubusercontent.com/66558590/170875246-d4122f66-effc-4425-bf76-1479d9ebaaf9.png)

## Tâche 4 : Empreinte d'un serveur Web à l'aide d'ID Serve
![image](https://user-images.githubusercontent.com/66558590/170875267-ebde9509-842e-42ef-9cd9-b3244ba7f993.png)

## Tâche 5 : Empreinte d'un serveur Web à l'aide de Netcat et de Telnet
Netcat

Netcat est un utilitaire de mise en réseau qui lit et écrit des données sur des connexions réseau à l'aide du protocole TCP/IP. C'est un outil "back-end" fiable utilisé directement ou piloté par d'autres programmes et scripts. C'est aussi un outil de débogage et d'exploration du réseau.

Telnet

Telnet est un protocole réseau client-serveur. Il est largement utilisé sur Internet ou les réseaux locaux. Il fournit la session de connexion pour un utilisateur sur Internet. Le terminal unique relié à un autre ordinateur émule avec Telnet. 

`tapez nc -vv www.moviescope.com 80 et appuyez sur Entrée .`

`Maintenant, tapez GET / HTTP/1.0 et appuyez Entrée . `

`Maintenant, effectuez une capture de bannière à l'aide de telnet. Dans la fenêtre du terminal, tapez telnet www.moviescope.com 80 et appuyez sur Entrée . `

`Maintenant, tapez GET / HTTP/1.0 et appuyez Entrée .`

## Tâche 6 : Énumérer les informations du serveur Web à l'aide du moteur de script Nmap (NSE) 
Nmap, avec le moteur de script Nmap, peut extraire de nombreuses informations précieuses du serveur Web cible. En plus des commandes Nmap, Nmap Scripting Engine (NSE) fournit des scripts qui révèlent diverses informations utiles sur le serveur Web cible à un attaquant. 

`Énumérez les répertoires utilisés par les serveurs Web et les applications Web, dans la fenêtre du terminal. Tapez nmap -sV --script=http-enum [site Web cible] et appuyez sur Entrée . `

L'étape suivante consiste à découvrir les noms d'hôte qui résolvent le domaine ciblé.

`tapez nmap --script hostmap-bfk -script-args hostmap-bfk.prefix=hostmap- www.goodshopping.com et appuyez sur Entrée . `

`Effectuez une trace HTTP sur le domaine ciblé. Dans la fenêtre du terminal, tapez nmap --script http-trace -d www.goodshopping.com et appuyez sur Entrée`

Ce script détectera un serveur vulnérable qui utilise la méthode TRACE en envoyant une requête HTTP TRACE indiquant si la méthode est activée ou non.

`Maintenant, vérifiez si le pare-feu d'application Web est configuré sur l'hôte ou le domaine cible. Dans la fenêtre du terminal, tapez nmap -p80 --script http-waf-detect www.goodshopping.com et appuyez sur Entrée . `

Cette commande analysera l'hôte et tentera de déterminer si un serveur Web est surveillé par un IPS, un IDS ou un WAF. 

## Tâche 7 : Empreinte digitale du serveur Web Uniscan dans Parrot Security
Uniscan est un outil d'empreinte digitale de serveur polyvalent qui exécute non seulement des commandes simples telles que ping, traceroute et nslookup, mais effectue également des vérifications statiques, dynamiques et de stress sur un serveur Web. Outre l'analyse des sites Web, uniscan effectue également des recherches automatisées sur Bing et Google sur les adresses IP fournies. Uniscan prend toutes ces données et les combine dans un fichier de rapport complet pour l'utilisateur. 

* tapez uniscan -u http://10.10.10.16:8080/CEH -q

* Maintenant, exécutez uniscan en utilisant deux options ensemble. Ici -w et -e sont utilisés ensemble pour activer la vérification des fichiers (fichiers robots.txt et sitemap.xml ). Dans la terminal , tapez uniscan -u http://10.10.10.16:8080/CEH -we et appuyez Entrée pour lancer l'analyse.
 
* Maintenant, utilisez l'option de test dynamique en donnant la commande -d . Tapez uniscan -u http://10.10.10.16:8080/CEH -d et appuyez sur Entrée pour démarrer une analyse dynamique sur le serveur Web. 

## Tâche 1 : cracker les informations d'identification FTP à l'aide d'une attaque par dictionnaire

`type hydra -L /home/attacker/Desktop/Wordlists/Usernames.txt -P /home/attacker/Desktop/Wordlists/Passwords.txt ftp://[IP Address of Windows 10] and press Enter.`



