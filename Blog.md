# Introduction à Pollenisator 

![Pollenisator](uploads/ede258cc984566d6132c452f23577366/Pollenisator.png)

Pollenisator est un projet de recherche et développement chez AlgoSecure qui a progressé au cours des dernières années pour répondre à nos besoins. Parce que nous pensons qu'il peut aider à répondre aux vôtres et ainsi participer à la sécurité du plus grand nombre, nous avons décidé de le rendre open source.

Le projet *pollenisator* a pour but de simplifier le processus d'un pentest collaboratif. Il répond à des problématiques que chaque auditeur de sécurité a déjà rencontrées : où en sont mes scans, que font mes collègues pentesters, quels défauts sont présents, j'aurais du lancer ce scan avant... Tout cela depuis une interface graphique permettant de rapidement parcourir l'ensemble des menus et données.

![User_interface](uploads/8e2b1a66388f131742f13b5531839ce2/User_interface.png)

## Installer Pollenisator

L'architecture est assez simple: 
* Serveur: Installer une base MongoDB et un serveur SFTP
* Client: Installer python et les dépendances du projet. 
* Worker: Installer python et les outils de pentest de votre choix OU docker.

La procédure d'installation est décrite entièrement dans le wiki de la page github.

## Paramétrage des commandes

Maintenant que pollenisator est installé, on peut commencer à le paramétrer.

Lancer pollenisator simplement avec la commande : `python3 pollenisator.py`

Vous devriez être présenté une interface de connexion dans laquelle vous devez rentrer les informations de connexion au serveur.
![Connection_dialog](uploads/1fda739b7647e99f304386dfab67c260/connection_dialog.png)

Lors de la première connexion, une popup vous permet de pré-remplir une base de commande. Pour voir les commandes ajoutées, cliquez simplement sur le bouton "Commands" et dérouler le premier noeud de l'arbre

![Command_insert](uploads/1e347ab021bb0090d9a58a4b819e82c0/command_insert.png)

Le principe de base de Pollenisator est de pré-rentrer des lignes de commandes qui vont appeler des outils à votre place automatiquement en respectant certains paramètres. Par conséquent vous pouvez remplacer toutes les commandes par celles de votre choix et en ajouter de nouvelles.


## Paramétrage du pentest
 
Une fois les commandes de votre choix préparées, il ne reste qu'à démarrer un pentest. En cliquant sur File->New database, une interface vous permettant de renseigner le périmètre, le type de pentest et les pentesteurs apparaît.

![New_database](uploads/93e6d3d8b123f1b3dc3e1e5ed222a498/create_new_database.png)

Les périmètres peuvent être plusieurs choses : Une plage d'ip, une ip ou un domaine.
Les cases à cocher sous le formulaire vous permettent de contrôler si les nouveaux domaines identifiés seront inclus dans le périmètre.

Une fois la base de données créée, vous pouvez voir le résultat dans la vue principale de l'application : Un noeud "wave", un noeud "Interval" et un ou plusieurs noeud(s) "scope" sont renseignés.
Vérifiez en cliquant sur le noeud "Wave" quels outils vont être lancés. Les outils pré-cochés sont ceux correspondant au type de pentest indiqué.

![Wave_edit](uploads/803423ce0473d9a6a52557ad31964c84/wave_edit.png)

## Lancer un scan automatique

Chaque commande renseignée sera instancié sous forme de "Tool" qui est associé à un "Scope", une "IP" ou un "Port" selon son paramétrage. Un outil de reconnaissance réseau comme nmap est considéré comme niveau "network" et va donc être associé à un "scope".

Une des forces de Pollenisator et le scan automatique. L'orchestrateur celery intégré dans pollenisator va repartir les commandes renseignées parmi les Worker. Pour lancer un worker avec les outils correspondant aux commandes pré-installés il vous suffit de démarrer le docker fournit dans le dossier Worker.
Une fois le worker démarré, il apparaît dans l'onglet "Scan" de l'interface graphique. Une fois qu'un worker est dans la liste, vous pourrez démarrer un scan automatique en cliquant sur le bouton "Auto Scan".

![scan_auto](uploads/a1d196aa5ccc82628446fe79266d5121/scan.png)

Les outils vont se lancer progressivement et vous pourrez suivre l'avancée des résultats de plusieurs façons :

* Les outils dans la vue principale vont changer d'icône
* L'onglet "Dashboard" offre un récapitulatif du pentest
* Les plugins remontent des flags comme ToDo, P0wned, Intéressant lorsqu'un résultat est pertinent ou demande une analyse humaine.

## Terminal

Les commandes pré-existantes sont nécessaires pour gagner du temps sur les cas génériques. Il est toutefois utile de pouvoir utiliser ses outils depuis la ligne de commande avec des options particulières. Pour cela, vous pouvez utiliser gnome-terminal, xterm ou xfce4-terminal ou bien encore renseigner votre terminal préféré dans les options de pollenisator (il faut indiquer que le terminal lance le fichier bashrc setupTerminalForPentest.sh par exemple avec l'option --rcfile de xterm et gnome-terminal et exécuter un terminal de type bash). Ensuite vous pouvez cliquer sur l'onglet Terminal pour le voir s'ouvrir:

![pollex](uploads/82b9fb6c34ff7b2d6e8433404399fe7f/pollex.png)

Comme indiqué il vous suffira alors de préfixé les commandes que vous voulez chargé dans pollenisator avec 'pollex'.
Si un plugin reconnaît l'outil qui est lancé, ce plugin sera exécuté (par exemple "pollex nmap 10.0.0.0/24" fera le scan nmap et importera le résultat dans la base). Si l'outil est inconnu des plugins, il sera exécuté avec le plugin par défaut qui redirige la sortie standard dans un fichier et créé un outil quand même dans la vue principale de pollenisator afin de logguer son heure de début et fin d'exécution.

## Intéragir avec la treeview

Pour faciliter le travail collaboratif plusieurs actions sont possibles depuis la vue principale.
* Cacher des noeuds
* Tagger des noeuds
* Exporter les données des noeuds selectionnés.
* Naviguer avec les flèches ou Shift+flèches
* Supprimer des noeuds avec la touche 'Suppr'
...


## Rapports

Une liste de défaut est remplie par les plugins ou par les auditeurs dans l'onglet "Report".

![Report](uploads/c662d1be91f4f5f513c4d90a0cdfc48d/reporting.png)

Ces défauts peuvent être exportées au format Excel, Word et PowerPoint.

## Mot de la fin

Faire les pentests par équipe a toujours été un atout considérable pour AlgoSecure, cet outil permet de faciliter cette démarche et nous allons continuer à l'améliorer avec une v2 prévue et une architecture repensée.
Si vous rencontrez des bugs ou que vous souhaitez des features supplémentaires, nous vous invitons à créer une *issue* sur notre le lien github.

