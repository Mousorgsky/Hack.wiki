## Tâche 1 : prendre le contrôle d'une machine victime à l'aide du cheval de Troie njRAT RAT
[https://github.com/TheC0mpany/NjRat-0.7D-Green-Edition-by-im523](njRat)

1-Utiliser le port par défaut 5552

![image](https://user-images.githubusercontent.com/66558590/170864033-0d587b96-faca-4ac5-89fc-4ea258337480.png)

2- L'interface graphique njRAT apparaît ; cliquez sur le Builder situé dans le coin inférieur gauche de l'interface graphique pour configurer les détails de l'exploit.

3-La boîte de dialogue Générateur s'affiche entrez l'adresse IP de la Windows 10 (machine attaquante) dans le Host , cochez l'option Registy StarUp , laissez les autres paramètres par défaut et cliquez sur Build.

![image](https://user-images.githubusercontent.com/66558590/170864330-90c72983-df23-49b8-9c51-f899725e4d3c.png)


4-Là **Enregistrer sous** apparaît ; spécifiez un emplacement pour stocker le serveur, renommez-le et cliquez sur Enregistrer (mal.exe)

5-Double-cliquez sur le serveur (mal.exe) pour exécuter cet exécutable malveillant sur la machine victime.

6-Une connexion va s'afficher dans votre njrat et vous pourrai effectuer toute sorte d'actions

![image](https://user-images.githubusercontent.com/66558590/170864514-9b99af62-09fc-4b85-bd03-d049c688e041.png)


## Tâche 2 : masquer un cheval de Troie à l'aide de SwayzCryptor et le rendre indétectable par divers programmes antivirus 

![image](https://user-images.githubusercontent.com/66558590/170864710-fdfaa05b-2217-4d8b-a866-8fa326f4143c.png)

https://github.com/Samsar4/Ethical-Hacking-Labs/blob/master/6-Malware/3-Obfuscating-Trojan-SwayzCryptor.md

## Tâche 3 : Créer un serveur à l'aide de l'outil ProRat 

1-Cliquez sur Créer , puis cliquez sur l'option Créer un serveur ProRat (342 Kbayt) pour créer un serveur ProRat. 

![image](https://user-images.githubusercontent.com/66558590/170864906-580a07dd-caed-483a-80a4-ddb583eab3b5.png)


2-La fenêtre Créer un serveur s'affiche. Dans Notifications , laissez les paramètres par défaut.

![image](https://user-images.githubusercontent.com/66558590/170864976-f4b68b2b-4bfc-4442-acd9-e137f5ed5b46.png)

3-Cliquez sur le Paramètres généraux pour configurer des fonctionnalités telles que le port , passe , nom de la victime et le numéro de port . Dans cet atelier, les paramètres par défaut sont choisis. Notez le passe du serveur 

4-Décochez les options en surbrillance sous le Nom de la victime , comme indiqué dans la capture d'écran.

![image](https://user-images.githubusercontent.com/66558590/170865016-42e90037-0e66-404f-bc76-ca57bdd58fb8.png)

5-Cliquez sur le Lier au fichier pour lier le serveur à un fichier. Nous utilisons un .jpg pour lier le serveur.

6-Choisiser une images 

7-Sous Select Server Extension , assurez-vous que la EXE (Has icon support) est cochée. 

![image](https://user-images.githubusercontent.com/66558590/170865125-7440aa05-7175-40b7-a4e9-e6731aacd631.png)

8-Cliquez sur le Icône du serveur bouton Sous Icône du serveur , sélectionnez n'importe quelle icône, puis cliquez sur Créer un serveur . 

9-Envoyer le fichier malveillant à la victime. Une fois qu'elle clic sur le fichier ok, mentionner l'ip de la victime le port et mot de passe ainsi vous vous connecter à la cible et vous faite ce que bon vous semble

## Tâche 4 : créer un serveur cheval de Troie à l'aide du cheval de Troie Theef RAT 
1-Double-cliquez sur Server210.exe pour exécuter le cheval de Troie sur la machine victime. 

![image](https://user-images.githubusercontent.com/66558590/170865426-5e786b19-3bfc-4849-b530-368be222e07e.png)

2- double-cliquez sur Client210.exe pour accéder à distance à la machine victime. 

3-Entrez l'adresse IP de la machine cible (ici, Windows Server 2016 ) dans le IP ( 10.10.10.16 ), et laissez les Port et FTP définis par défaut ; cliquez sur Connecter .

![image](https://user-images.githubusercontent.com/66558590/170865513-4909a72f-5085-45fb-8948-813514b2a5cc.png)

## Tâche 1 : Créer un virus à l'aide de l'outil JPS Virus Maker et infecter le système cible 

![image](https://user-images.githubusercontent.com/66558590/170865616-c12870fd-e158-401f-b6cf-983f43d460f2.png)

2-Assurez-vous que le Aucun est sélectionné pour spécifier l'événement déclencheur lorsque le virus doit commencer à attaquer le système après sa création. 

3- Maintenant, avant de cliquer sur Créer un virus ! , cliquez sur l'icône représentant une flèche vers la droite dans le volet droit de la fenêtre pour configurer les options antivirus. 

![image](https://user-images.githubusercontent.com/66558590/170865668-cf3f3010-f66d-4621-98ab-fd145bd1ac43.png)

![image](https://user-images.githubusercontent.com/66558590/170865692-62fbcdd5-17bf-4423-84cf-e490006d42e9.png)

4- Transmet le virus à la cible pour double clique 

## Tâche 2 : effectuer une recherche de chaînes à l'aide de BinText 

BinText est un extracteur de texte qui peut extraire du texte de n'importe quel fichier. Il inclut la possibilité de trouver du texte ASCII brut, du texte Unicode et des chaînes de ressources, fournissant des informations utiles pour chaque élément. 

![image](https://user-images.githubusercontent.com/66558590/170865798-95ad02fb-5659-4533-bed1-3cb0a966562c.png)


* Le type de chaîne est désigné par une lettre colorée à gauche de la liste. Les chaînes ANSI sont marquées d'un « A » vert, les chaînes Unicode (double octet ANSI) ont un « U » rouge et les chaînes de ressources ont un « R » bleu.

* "File pos" est la position HEX à laquelle se trouve le texte dans le fichier.

* "Mem pos" si le fichier est un fichier Win32 PE (comme les EXE et DLL Win95), il s'agit de l'adresse HEX à laquelle le texte est référencé dans la mémoire au moment de l'exécution, comme déterminé par sa table de sections.

* "ID" est l'ID de ressource de chaîne décimale ou 0 s'il ne s'agit pas d'une chaîne de ressource. 

## Tâche 3 : Identifier les méthodes d'empaquetage et d'obscurcissement à l'aide de PEid 

PEid est un outil gratuit qui fournit des détails sur les fichiers exécutables Windows. Il peut identifier les signatures associées à plus de 600 packers et compilateurs différents. Cet outil affiche également le type de packer utilisé pour compresser un programme. 

![image](https://user-images.githubusercontent.com/66558590/170865875-5daf77f4-e21b-477d-88f4-e9c3c37dd977.png)


## Tâche 4 : Rechercher les informations sur l'exécutable portable (PE) d'un fichier exécutable de logiciel malveillant à l'aide de l'explorateur PE 

PE Explorer vous permet d'ouvrir, d'afficher et de modifier une variété de différents types de fichiers exécutables Windows 32 bits (également appelés fichiers PE) allant des contrôles courants tels que EXE, DLL et ActiveX à des types moins familiers tels que SCR (économiseurs d'écran), CPL (Control Panel Applets), SYS, MSSTYLES, BPL, DPL, etc. (y compris les fichiers exécutables qui s'exécutent sur la plate-forme MS Windows Mobile). 

1-Ouvrir l'appli et choisir le malware ensuite défiler entre les options:

![image](https://user-images.githubusercontent.com/66558590/170865963-2cb5ebd7-7016-4ddc-80f9-7b8b2b371cc8.png)


## Tâche 5 : Identifier les dépendances de fichiers à l'aide de Dependency Walker 

L'outil Dependency Walker répertorie tous les modules dépendants d'un fichier exécutable et construit des diagrammes arborescents hiérarchiques. Il enregistre également toutes les fonctions que chaque module exporte et appelle. En outre, il détecte de nombreux problèmes d'application courants tels que les modules manquants et non valides, les incompatibilités d'importation et d'exportation, les erreurs de dépendance circulaire, les modules de machine incompatibles et les échecs d'initialisation de module. 

1-Ouvrir l'app et importer le malware 

![image](https://user-images.githubusercontent.com/66558590/170866034-e7724095-555d-4fc2-8042-f23fa72cdd43.png)

## Tâche 6 : Effectuez le désassemblage des logiciels malveillants à l'aide d'IDA et d'OllyDbg 

IDA En tant que désassembleur, IDA explore les programmes binaires, dont le code source peut ne pas être disponible, pour créer des cartes de leur exécution. Le but principal d'un désassembleur est d'afficher les instructions réellement exécutées par le processeur dans une représentation symbolique appelée "langage d'assemblage". Cependant, dans la vraie vie, les choses ne sont pas toujours simples. Le code hostile ne coopère généralement pas avec l'analyste. Les virus, les vers et les chevaux de Troie sont souvent blindés et obscurcis ; en tant que tels, des outils plus puissants sont nécessaires. Le débogueur d'IDA complète les capacités d'analyse statique du désassembleur. En permettant à un analyste d'effectuer une seule étape dans le code étudié, le débogueur contourne souvent l'obfuscation. Il permet d'obtenir des données que le désassembleur statique plus puissant pourra traiter en profondeur.

![image](https://user-images.githubusercontent.com/66558590/170866136-003c4b83-2b4a-4f66-913d-70c70f1a8366.png)

![image](https://user-images.githubusercontent.com/66558590/170866157-6c86c121-c515-4a96-a2cc-9eda632664dc.png)

OllyDbg OllyDbg est un débogueur qui met l'accent sur l'analyse du code binaire, ce qui est utile lorsque le code source n'est pas disponible. Il trace les registres, reconnaît les procédures, appelle les commutateurs API, les tables, les constantes et les chaînes, et localise les routines à partir de fichiers objets et de bibliothèques. 

![image](https://user-images.githubusercontent.com/66558590/170866227-6944e526-1fa9-4396-94aa-985e3001dec4.png)

## Tâche 1 : effectuer la surveillance des ports à l'aide de TCPView et de CurrPorts 

TCPView TCPView est un programme Windows qui affiche les listes détaillées de tous les points de terminaison TCP et UDP sur le système, y compris les adresses locales et distantes, et l'état des connexions TCP. Il fournit un sous-ensemble du programme Netstat fourni avec Windows. Le téléchargement de TCPView inclut Tcpvcon, une version en ligne de commande avec la même fonctionnalité. Lorsque TCPView s'exécute, il énumère tous les points de terminaison TCP et UDP actifs, résolvant toutes les adresses IP en leurs versions de nom de domaine.

![image](https://user-images.githubusercontent.com/66558590/170866358-851f952d-4ec9-4658-b582-16881eca9ea8.png)

Ports actuels CurrPorts est un logiciel de surveillance de réseau qui affiche une liste de tous les ports TCP/IP et UDP actuellement ouverts sur un ordinateur local. Pour chaque port de la liste, des informations sur le processus qui a ouvert le port sont également affichées, y compris le nom du processus, le chemin complet du processus, les informations de version du processus (nom du produit, description du fichier, etc.), l'heure à laquelle le processus a été créé et l'utilisateur qui l'a créé.

De plus, CurrPorts vous permet de fermer les connexions TCP indésirables, de tuer le processus qui a ouvert les ports et d'enregistrer les informations de port TCP/UDP dans un fichier HTML, un fichier XML ou un fichier texte délimité par des tabulations.

CurrPorts marque également automatiquement les ports TCP/UDP suspects appartenant à des applications non identifiées (applications sans informations de version ni icônes) en rose. 

![image](https://user-images.githubusercontent.com/66558590/170866382-59128cb1-a238-4f52-a98c-ad954fac3f5e.png)


## Tâche 2 : Effectuer la surveillance des processus à l'aide de Process Monitor 

Process Monitor est un outil de surveillance pour Windows qui affiche le système de fichiers en temps réel, le registre et l'activité des processus et des threads. Il combine les fonctionnalités de deux utilitaires Sysinternals hérités, Filemon et Regmon. Il ajoute une liste complète d'améliorations, notamment un filtrage riche et non destructif, des propriétés d'événement complètes telles que les ID de session et les noms d'utilisateur, des informations de processus fiables, des piles de threads complètes avec prise en charge intégrée des symboles pour chaque opération et une journalisation simultanée dans un fichier. Les caractéristiques uniques de Process Monitor en font un utilitaire de base dans le dépannage du système et vital pour la boîte à outils de chasse aux logiciels malveillants. 

![image](https://user-images.githubusercontent.com/66558590/170866442-433b3976-7247-4c91-9f1b-b3abc9482ca1.png)

## Tâche 3 : Effectuer la surveillance du registre à l'aide de Regshot et de jv16 PowerTools 

Les outils de surveillance du registre tels que Regshot et jv16 PowerTools offrent un moyen simple d'effectuer la tâche intéressante de suivi des modifications du registre, ce qui s'avère utile pour le dépannage et la surveillance des modifications en arrière-plan.

Regshot Regshot est un utilitaire de comparaison de registre qui permet de comparer les modifications apportées aux entrées de registre après l'installation ou la désinstallation d'un programme ou la modification manuelle du registre. Le but de cet utilitaire est de comparer votre registre à deux points distincts en prenant un instantané du registre avant et après l'ajout, la suppression ou la modification de tout programme ou paramètre.

![image](https://user-images.githubusercontent.com/66558590/170866508-1a344c35-605e-4799-a797-bde715c6a81c.png)

![image](https://user-images.githubusercontent.com/66558590/170866543-9ad39da4-0dbe-41c2-b498-69857e80a430.png)

![image](https://user-images.githubusercontent.com/66558590/170866560-381b17e6-0ba9-4f16-9457-99acd5cda9a3.png)

Outils électriques jv16 jv16 PowerTools est un logiciel utilitaire système pour PC qui fonctionne en nettoyant les fichiers et les données inutiles, en nettoyant le registre Windows, en corrigeant automatiquement les erreurs système et en appliquant une optimisation à votre système. Il permet à l'utilisateur de scanner et de surveiller le registre.

De plus, jv16 aide à détecter les entrées de registre créées par des logiciels malveillants. La fonction "Nettoyer et accélérer mon ordinateur" du nettoyeur de registre dans jv16 PowerTools est une solution pour corriger les erreurs de registre et les erreurs système, nettoyer les restes de registre, ainsi que gérer les fichiers inutiles tels que les anciens fichiers journaux et les fichiers temporaires. 

![image](https://user-images.githubusercontent.com/66558590/170866621-7ffb8ed5-bbc2-4015-8459-21fb16ace740.png)

![image](https://user-images.githubusercontent.com/66558590/170866685-a8024b8b-6318-414f-8aa0-e14b89ad9321.png)

![image](https://user-images.githubusercontent.com/66558590/170866654-868ffa7c-1fff-45af-8dec-c57661bba2bc.png)


## Tâche 4 : effectuer la surveillance des services Windows à l'aide du gestionnaire de services Windows (SrvMan) 

HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services Ces services malveillants s'exécutent sous le compte SYSTEM ou un autre compte privilégié, qui offre plus d'accès par rapport aux comptes d'utilisateurs réguliers, ce qui les rend plus dangereux que les logiciels malveillants et le code exécutable courants. Les attaquants tentent également de dissimuler leurs actions en nommant les services malveillants avec des noms similaires aux services Windows authentiques pour éviter la détection.

Vous pouvez tracer les services malveillants initiés par le fichier suspect lors de l'analyse dynamique à l'aide d'outils de surveillance des services Windows tels que Windows Service Manager (SrvMan), qui peut détecter les modifications des services et rechercher les services Windows suspects.

SrvMan possède à la fois des modes GUI et ligne de commande. Il peut également être utilisé pour exécuter des applications Win32 arbitraires en tant que services (lorsqu'un tel service est arrêté, la fenêtre principale de l'application se ferme automatiquement). 

![image](https://user-images.githubusercontent.com/66558590/170866780-d81f0bd9-a63f-4977-bcc3-a7962e005557.png)

## Tâche 5 : Effectuer la surveillance du programme de démarrage à l'aide d'Autoruns pour Windows et WinPatrol 

Autoruns pour Windows Cet utilitaire peut démarrer automatiquement l'emplacement de n'importe quel moniteur de démarrage, afficher les programmes configurés pour s'exécuter lors du démarrage ou de la connexion du système et afficher les entrées dans l'ordre dans lequel Windows les traite. Dès que ce programme est inclus dans le dossier de démarrage, Run, RunOnce et d'autres clés de registre, les utilisateurs peuvent configurer Autoruns pour afficher d'autres emplacements, notamment les extensions du shell Explorer, les barres d'outils, les objets d'assistance du navigateur, les notifications Winlogon et les services de démarrage automatique. L'option Masquer les entrées Microsoft signées d'Autoruns aide l'utilisateur à zoomer sur les images tierces à démarrage automatique qui s'ajoutent au système des utilisateurs, et elle prend en charge la consultation des images à démarrage automatique configurées pour d'autres comptes configurés sur le système.

![image](https://user-images.githubusercontent.com/66558590/170866879-f73719eb-50d5-4c48-8404-6f1af53750ed.png)

WinPatrol WinPatrol fournit à l'utilisateur 14 onglets différents pour aider à surveiller le système et ses fichiers. Cet utilitaire de sécurité donne à l'utilisateur la possibilité de rechercher des programmes qui s'exécutent en arrière-plan d'un système afin que l'utilisateur puisse regarder de plus près et contrôler l'exécution de programmes légitimes et malveillants. 

![image](https://user-images.githubusercontent.com/66558590/170866919-2fea86e9-94c7-4750-859d-91bdfc2ece87.png)

## Tâche 6 : Effectuer la surveillance de l'installation à l'aide de Mirekusoft Install Monitor 

Mirekusoft Install Monitor surveille automatiquement ce qui est placé sur votre système et vous permet de le désinstaller complètement. Install Monitor fonctionne en surveillant quelles ressources telles que les fichiers et le registre sont créées lors de l'installation d'un programme. Il fournit des informations détaillées sur le logiciel installé, y compris l'espace disque, le processeur et la mémoire utilisés par vos programmes. Il fournit également des informations sur la fréquence d'utilisation des différents programmes. Une arborescence de programmes est un outil utile qui peut vous montrer quels programmes ont été installés ensemble.

![image](https://user-images.githubusercontent.com/66558590/170866975-c04b23c0-13a2-4aeb-b823-e9e2c9f2ef71.png)

## Tâche 7 : effectuer la surveillance des fichiers et des dossiers à l'aide de PA File Sight

![image](https://user-images.githubusercontent.com/66558590/170867064-4127db63-333e-4f22-bbdb-e9cc954ab5e0.png)

## Tâche 8 : effectuer la surveillance des pilotes de périphérique à l'aide de DriverView et de Driver Reviver 
DriverView L'utilitaire DriverView affiche une liste de tous les pilotes de périphérique actuellement chargés sur le système. Pour chaque pilote de la liste, des informations supplémentaires sont affichées, telles que l'adresse de chargement du pilote, la description, la version, le nom du produit et le développeur.

Rénovateur de pilote Sans pilotes appropriés, les ordinateurs commencent à mal se comporter. Parfois, la mise à jour des pilotes à l'aide de méthodes conventionnelles peut être une tâche ardue. Les pilotes obsolètes sont plus vulnérables au piratage et peuvent entraîner une brèche dans le système. Driver Reviver fournit un moyen efficace d'analyser votre PC pour identifier les pilotes obsolètes. Driver Reviver peut rapidement et facilement mettre à jour ces pilotes pour restaurer les performances optimales de votre PC et de son matériel et prolonger sa durée de vie. 

## Tâche 9 : effectuer une surveillance DNS à l'aide de DNSQuerySniffer 

DNSQuerySniffer est un utilitaire de renifleur de réseau qui affiche les requêtes DNS envoyées sur votre système. Pour chaque requête DNS, les informations suivantes sont affichées : nom d'hôte, numéro de port, ID de requête, type de requête (A, AAAA, NS, MX et autres types), heure de la requête, temps de réponse, durée, code de réponse, nombre d'enregistrements , et le contenu des enregistrements DNS renvoyés. Vous pouvez facilement exporter les informations de requête DNS dans un fichier CSV, délimité par des tabulations, XML ou HTML, ou copier les requêtes DNS dans le presse-papiers, puis les coller dans Excel ou dans un autre tableur. 




