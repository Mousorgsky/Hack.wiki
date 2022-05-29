## Tâche 1 : Détecter les intrusions à l'aide de Snort 
Snort est un système de détection d'intrusion réseau open source, capable d'effectuer une analyse du trafic en temps réel et une journalisation des paquets sur les réseaux IP. Il peut effectuer une analyse de protocole et une recherche / correspondance de contenu et est utilisé pour détecter une variété d'attaques et de sondes telles que les dépassements de tampon, les analyses de ports furtifs, les attaques CGI, les sondes SMB et les tentatives d'empreintes digitales du système d'exploitation. Il utilise un langage de règles flexible pour décrire le trafic à collecter ou à transmettre, ainsi qu'un moteur de détection qui utilise une architecture de plug-in modulaire. 

**Setup**
* Copy snort.conf from shared folder (Snort\snortrules\etc) to C:\Snort\etc.
* Copy so_rules folder from shared folder (Snort\snortrules) to C:\Snort.
* Copy preproc_rules folder from shared folder (Snort\snortrules) to C:\Snort.
* Copy rules folder from shared folder (Snort\snortrules) to C:\Snort.
* Go to folder C:\Snort\bin and open snort in cmd.
* Enter snort -W to view ethernet info. Default ethernet index is 1.
* Enter snort -dev -i 1 to enable Ethernet Driver.
* Open 2nd CMD Window. Leave the first one open.
* Ping a machine from the 2nd CMD window. Snort will generate some alerts in the first window, 
this means it is working.
* Close both cmd terminals

**Conf file Edit**
* Open C:\Snort\etc\snort.conf in Notepad++
* HOME_NET line (Line 45), replace any with the IP addresses of the machine on which Snort is 
running. Here 10.10.10.12
* RULE_PATH (Line 104). In Line 104 replace ../rules with C:\Snort\rules, in Line 105 ../so_rules
replace with C:\Snort\so_rules, and in Line 106 replace ../preproc_rules with 
C:\Snort\preproc_rules.
* Lines 109 and 110, replace ../rules with C:\Snort\rules.
* Open C:Snort\rules, create file white_list.rules and black_list.rules.
* Again, open snort.conf file.
* Dynamic preprocessor libraries (Line 243), replace /usr/local/lib/snort_dynamicpreprocessor/
with C:\Snort\lib\snort_dynamicpreprocessor.
* Base preprocessor (or dynamic) engine (Line 246); replace 
/usr/local/lib/snort_dynamicengine/libsf_engine.so with 
C:\Snort\lib\snort_dynamicengine\sf_engine.dll.
* Comment (#) Line 249.
* Comment (#) Lines 261-265.
* Line 325 delete lzma word.
* Remove \ on Line 504-509.
* Comment (#) Lines 504-509.
* Add C:\Snort\etc\classification.config  Line 531 and C:\Snort\etc\reference.config  Line 
532.
* Add output alert_fast: alerts.ids  Line 533.
* Now open Replace all and replace ipvar with var.
* Save the snort.conf file.


**ICMP Detection Rule**

Open C:\Snort\rules\icmp-info.rules.
* Type alert icmp $EXTERNAL_NET any -> $HOME_NET 10.10.10.12 (msg:"ICMP-INFO PING"; 
icode:0; itype:8; reference:arachnids,135; reference:cve,1999-0265; classtype:bad-unknown; 
sid:472; rev:7;) in Line 21.
* Save the file.

**Start Snort in IDS mode**
* Opne cmd in C:Snort and Type snort -iX -A console -c C:\Snort\etc\snort.conf -l C:\Snort\log -K 
ascii | here X=1 , l is small L

**Detection 
* Ping the snort machine and rules will be displayed in cmd

## Task 2: Detect Malicious Network Traffic using ZoneAlarm FREE FIREWALL 2019
ZoneAlarm FREE Firewall 2019 empêche les attaquants et les intrus d'accéder à votre système. Il gère et surveille tout le trafic entrant et sortant et protège le réseau des pirates, des logiciels malveillants et d'autres menaces en ligne qui mettent en danger la confidentialité du réseau, et surveille les programmes pour détecter les comportements suspects et arrêter les nouvelles attaques qui contournent la protection antivirus traditionnelle. Ce pare-feu empêche le vol d'identité en protégeant vos données et efface vos traces vous permettant de surfer sur le Web en toute confidentialité. De plus, il verrouille les attaquants, bloque les intrusions et rend votre PC invisible en ligne. De plus, il filtre les e-mails gênants et potentiellement dangereux. 

## Tâche 3 : Détecter le trafic réseau malveillant à l'aide de HoneyBOT 
HoneyBOT est un pot de miel à interaction moyenne pour Windows. Un pot de miel crée un environnement sûr pour capturer et interagir avec le trafic non sollicité sur un réseau. HoneyBOT est une solution facile à utiliser, idéale pour la recherche sur la sécurité des réseaux ou dans le cadre d'un IDS d'alerte précoce. 
## Tâche 1 : contourner le pare-feu Windows à l'aide des techniques d'évasion Nmap 
** analyse de port TCP SYN**

`nmap -sS 10.10.10.10 `

**balayage INTENSE**

`nmap -T4 -A 10.10.10.10 `
_
Ici, -T4 fait référence aux analyses de vitesse agressives (4) et le -A permet la détection du système d'exploitation, la détection de la version, l'analyse des scripts et le traceroute._

**Ping Sweep**
`découvrir les machines actives du réseau. Tapez nmap -sP 10.10.10.0/24 `

** Zombie Scan**

`nmap -sI 10.10.10.19 10.10.10.10 `

nmap -sI <Zombie IP> <Target IP>

## Tâche 2 : Contourner les règles de pare-feu à l'aide du tunnel HTTP/FTP 
La technologie de tunnellisation HTTP permet aux attaquants d'effectuer diverses tâches Internet malgré les restrictions imposées par les pare-feu. Cette méthode peut être mise en œuvre si la société cible dispose d'un serveur Web public avec le port 80 utilisé pour le trafic HTTP non filtré par son pare-feu. Cette technologie encapsule les données dans le trafic HTTP (port 80). De nombreux pare-feu n'examinent pas la charge utile d'un paquet HTTP pour confirmer qu'il est légitime, il est donc possible de tunnelliser le trafic via le port TCP 80.

HTTPort permet aux utilisateurs de contourner le proxy HTTP, qui bloque l'accès Internet aux e-mails, messageries instantanées, partage de fichiers P2P, ICQ, News, FTP, IRC, etc. Ici, le logiciel Internet est configuré, de sorte qu'il se connecte à un réseau local. PC comme s'il s'agissait du serveur distant requis ; HTTPort intercepte ensuite cette connexion et l'exécute via un tunnel via le proxy. HTTPort peut fonctionner sur des appareils tels que des proxys ou des pare-feu qui autorisent le trafic HTTP. Ainsi, HTTPort fournit un accès aux sites Web et aux applications Internet. HTTPort effectue la tunnellisation en utilisant l'un des deux modes suivants : le mode SSL/CONNECT et un hôte distant.

La méthode de l'hôte distant est capable de tunnelliser via n'importe quel proxy. HTTPort utilise un logiciel serveur spécial appelé HTTHost, qui est installé en dehors du réseau bloqué par le proxy. Il s'agit d'un serveur Web et, par conséquent, lorsque HTTPort crée un tunnel, il envoie une série de requêtes HTTP au HTTPHost. Le proxy répond comme si l'utilisateur naviguait sur un site Web et permet ainsi à l'utilisateur de le faire. HTTHost, à son tour, effectue sa moitié du tunneling et communique avec les serveurs cibles. Ce mode est beaucoup plus lent, mais fonctionne dans la majorité des cas et dispose d'un cryptage de données puissant qui rend inutile la journalisation par proxy. 

![image](https://user-images.githubusercontent.com/66558590/170874694-fceb2a1c-d6d3-437a-a0ae-90b1ff539411.png)
![image](https://user-images.githubusercontent.com/66558590/170874715-af0b6d2a-6333-406f-8039-1bf599ba4f5c.png)
![image](https://user-images.githubusercontent.com/66558590/170874787-aec28afa-cb9e-4530-91f7-6d590c4cb3f1.png)
![image](https://user-images.githubusercontent.com/66558590/170874846-30a69dff-03eb-480c-a1ae-7f69b645cab3.png)

