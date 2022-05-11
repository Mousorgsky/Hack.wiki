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


