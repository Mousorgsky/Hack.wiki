## Tâche 1 : effectuer une inondation MAC à l'aide de macof 
macof est un outil Unix et Linux qui fait partie de la collection dsniff. Il inonde le réseau local d'adresses MAC et d'adresses IP aléatoires, provoquant l'échec et l'ouverture de certains commutateurs en mode répétitif, facilitant ainsi le reniflage. Cet outil inonde les tables CAM du commutateur (131 000 par minute) en envoyant des entrées MAC falsifiées. Lorsque la table MAC se remplit, le commutateur se transforme en une opération de type concentrateur où un attaquant peut surveiller les données diffusées.
`macof -i eth0 -n 10 `

-i : spécifie l'interface et -n : spécifie le nombre de paquets à envoyer (ici, 10 ).

Vous pouvez également cibler un seul système en exécutant la commande macof -i eth0 -d [Adresse IP cible] ( -d : spécifie l'adresse IP de destination).
## Tâche 2 : effectuer une attaque par famine DHCP à l'aide de Yersinia
Yersinia est un outil réseau conçu pour tirer parti des faiblesses de différents protocoles réseau tels que DHCP. Il prétend être un cadre solide pour analyser et tester les réseaux et systèmes déployés.

`Tapez yersinia -I et appuyez sur Entrée pour ouvrir Yersinia en mode interactif. `

`Pour supprimer la fenêtre de notification , appuyez sur n'importe quelle touche, puis appuyez sur h pour obtenir de l'aide`

`Pour supprimer la fenêtre de notification , appuyez sur n'importe quelle touche, puis appuyez sur h pour obtenir de l'aide. `

`Appuyez sur q pour quitter les options d'aide. `

`Appuyez sur F2 pour sélectionner le mode DHCP. En mode DHCP, Champs STP dans la section inférieure de la fenêtre se transforment en Champs DHCP , comme indiqué dans la capture d'écran.`

`Appuyez sur x pour lister les options d'attaque disponibles. `

`Le du panneau d'attaque apparaît ; appuyez sur 1 pour lancer une attaque par famine DHCP. `

## Tâche 3 : Effectuer l'empoisonnement ARP à l'aide d'arpspoof 
L'usurpation d'identité ARP est une méthode d'attaque d'un LAN Ethernet. L'usurpation ARP réussit en remplaçant l'adresse IP de l'ordinateur de l'attaquant par l'adresse IP de l'ordinateur cible. Une requête ARP falsifiée et un paquet de réponse trouvent une place dans le cache ARP cible dans ce processus. Comme la réponse ARP a été falsifiée, l'ordinateur de destination (cible) envoie les trames à l'ordinateur de l'attaquant, où l'attaquant peut les modifier avant de les envoyer à la machine source (Utilisateur A) dans une attaque MITM.

arpspoof redirige les paquets d'un hôte cible (ou de tous les hôtes) sur le LAN destinés à un autre hôte sur le LAN en forgeant des réponses ARP. C'est un moyen extrêmement efficace de renifler le trafic sur un commutateur. 

` arpspoof -i eth0 -t 10.10.10.1 10.10.10.10 `

(Ici, 10.10.10.10 est l'adresse IP du système cible [ Windows 10 ], et 10.10.10.1 est l'adresse IP du point d'accès ou de la passerelle)

` arpspoof -i eth0 -t 10.10.10.10 10.10.10.1 `

Grâce à la commande ci-dessus, le système hôte informe le système cible ( 10.10.10.10 ) qu'il s'agit du point d'accès ( 10.10.10.1 ). 

## Tâche 4 : Effectuez une attaque de type Man-in-the-Middle (MITM) à l'aide de Caïn et Abel 
![image](https://user-images.githubusercontent.com/66558590/170920921-f43610cd-0bc5-4b94-83c7-919573949108.png)
![image](https://user-images.githubusercontent.com/66558590/170920936-f0d352f1-fc12-46b1-b8ab-f6225441aed1.png)
![image](https://user-images.githubusercontent.com/66558590/170920945-482ebcd5-df48-4d08-be4b-a2799dde7c7f.png)
![image](https://user-images.githubusercontent.com/66558590/170920956-19f06cd1-4126-4a69-b770-bca3417ccbd6.png)
![image](https://user-images.githubusercontent.com/66558590/170920965-eaca7a67-70bc-462e-89a1-b1f4839d1db8.png)
![image](https://user-images.githubusercontent.com/66558590/170920976-eaa464d6-237f-4d58-93c7-10533755606d.png)
![image](https://user-images.githubusercontent.com/66558590/170920996-a4921083-21e6-4e46-bba4-9b30fe16085e.png)
![image](https://user-images.githubusercontent.com/66558590/170921008-3a011b5a-932e-4593-a324-2c635370d5ed.png)
![image](https://user-images.githubusercontent.com/66558590/170921027-5445219c-fdff-464f-8217-0bbb85072a87.png)
![image](https://user-images.githubusercontent.com/66558590/170921039-c3d9edb5-2080-4fb9-9dd6-d13d7c03aaff.png)
![image](https://user-images.githubusercontent.com/66558590/170921056-9c1c4788-844e-431b-95e7-338767e082c0.png)
![image](https://user-images.githubusercontent.com/66558590/170921087-d5aab4b7-48d7-497d-ad86-1e6df5c4f3e3.png)

https://gbhackers.com/man-in-the-middle-attack-with-cain-and-abel-tool/

## Tâche 5 : usurper une adresse MAC à l'aide de TMAC et SMAC 
![image](https://user-images.githubusercontent.com/66558590/170870249-2ec117ce-9837-4aa3-8702-271dab918275.png)

https://assiste.com/Logitheque/SMAC.html
## Tâche 2 : Analyser un réseau à l'aide de l'analyseur de protocole réseau Omnipeek 
OmniPeek Network Analyzer offre une visibilité en temps réel et une analyse experte de chaque partie du réseau cible. Il effectue des analyses, explore et corrige les goulots d'étranglement des performances sur plusieurs segments de réseau. Il comprend des plug-ins analytiques qui fournissent des capacités de visualisation et de recherche ciblées. 

## Tâche 3 : Analyser un réseau à l'aide de l'analyseur de paquets SteelCentral 
SteelCentral Packet Analyzer fournit une console graphique pour l'analyse de paquets à grande vitesse. Il capture des téraoctets de données de paquets traversant le réseau, les lit et les affiche dans une interface graphique. Il peut analyser des enregistrements de plusieurs gigaoctets à partir de fichiers de trace présentés localement ou sur des sondes SteelCentral NetShark distantes (physiques, virtuelles ou intégrées sur SteelHeads), sans transfert de fichiers volumineux, pour identifier les problèmes de réseau anormaux ou diagnostiquer et résoudre les problèmes complexes de performances du réseau et des applications. jusqu'au niveau du bit

https://www.riverbed.com/in/trialdownloads.html

## Tâche 1 : Détecter l'empoisonnement ARP dans un réseau commuté 
## Tâche 2 : Détecter les attaques ARP à l'aide de XArp
XArp est une application de sécurité qui détecte les attaques basées sur ARP. Il détecte les attaques réseau critiques que les pare-feu ne peuvent pas couvrir. Il utilise des techniques avancées pour détecter les attaques ARP comme l'usurpation d'ARP. Cette application filtre l'ensemble du sous-réseau pour les attaques ARP en utilisant différents niveaux de sécurité et des possibilités de réglage fin. Un réseau local soumis à des attaques ARP inspecte chaque paquet ARP et signale les attaques contre des machines distantes. 

## Tâche 3 : détecter le mode promiscuité à l'aide de Nmap et de NetScanTools Pro
Le mode promiscuité permet à un périphérique réseau d'intercepter et de lire chaque paquet réseau qui arrive dans son intégralité. Le renifleur bascule la carte réseau d'un système en mode promiscuité, de sorte qu'il écoute toutes les données transmises sur son segment. Un renifleur peut surveiller en permanence tout le trafic réseau vers un ordinateur via la carte réseau en décodant les informations encapsulées dans le paquet de données. Le mode promiscuité dans le réseau peut être détecté à l'aide de divers outils.

`nmap --script=sniffer-detect [Target IP Address/ IP Address Range]`


