# Utilisation de Docker
Lors de ce projet, nous avons utilisé l'outil Docker. Chaque service que nous avons mis en place a été implémenté sous forme de container Docker.
Nous avons pour ce faire construit des images docker à l'aide de Dockerfile que nous avons définis nous-même et grâces à ces images, nous avons construit des containers Docker qui permettent de faire tourner les différents services de notre projet.

L'avantage de Docker est de s'approcher du principe de virtualisation de service tout en étant beaucoup plus léger. Le container ne contient pas tout un système d'exploitation, mais le minimum d'éléments nécessaire afin de faire tourner le service hébergé dans le container. Cette caractéristique permet de rendre les applications très facilement portable d'une machine à un autre. [1]

# Construction de Dockerfile
Le fichier Dockerfile va contenir les différentes instructions qui doivent être exécutée lors de la création d'une image. Voici une liste des instructions les plus utilisée pour notre projet. [2]
* FROM nous indique l'image sur laquelle nous voulons nous basé pour construire notre image Docker:
   * `FROM debian:9`

* L'instruction COPY est utilisée pour copier des fichier ou dossier vers une destination dans le container
  * `COPY /directory/testfile.conf /etc/service/`

* L'instruction RUN est utilisée pour exécuter une commande lors de la création du container.
  * `RUN apt update && apt upgrade`

* L'instruction CMD définit une commande à exécuter lors de l'exécution du container. Un seul CMD peut être exécuter par Dockerfile, si plusieurs sont présent, seul le dernier sera pris en compte.
  * `CMD ping google.com `

* L'instruction WORKDIR va définir le répertoire de travail au sein du container. Il spécifie l'emplacement ou les données éventuellement récoltées par le container.
  * `WORKDIRE /app/` 

# Commande liée à Docker 
* `docker build -t nomimage:latest ./chemin/vers/Dockerfile`  
   * Cette commande va permettre de construire l'image sur base d'un fichier Dockerfile
   * L'agument -t indique que l'on souhaite préciser le nom d'une image

* `docker run -idt --name nomContainer -p portcontainer:porthôte image:latest`  [3]
   * Cette commande va permettre la construction d'un container sur base d'une image existante
   * Les arguments -idt vont permettre de lancer le container en mode détaché, c'est à dire que le container va se lancer et tourner en arrière plan tout en laissant la possibilité à l'utilisateur de continuer à travailler
   * L'agument --name va permettre de nommer le container
   * L'agument -p permet de spécifié le ou les ports utilisé par le container  et les ports de la machine hôte. ex pour http: -p 80:80
   * Mettre l'argument -rm va indiquer que l'on souhaite supprimer le container dès son arrêt. 
   * Utiliser un agrument -network va permettre de lié le container au network docker créé précédemment
   * L'argument -volume va permettre de lier et de monter un volume existant dans le container

* `Docker ps -a`
   * Cette commande va lister les containers 
   * L'agument -a indique que l'on souhaite lister tout les containers existants

![putty_gIcaXlVIf4](https://user-images.githubusercontent.com/55548308/172621692-c7793d68-a024-40de-9f6d-47d025546523.png)

* `Docker stop nomconatainer` && `docker start nomContainer`
   * Ces commandes vont permettre d'arrêter/lancer un container docker

* `Docker rm nomContainer` && `docker rmi nomImage`
   * Ces commandes vont supprimer un container ou une image
   * Pour être supprimé, un container doit être supprimé.

* `Docker logs nomContainer`
   * Cette commande va renvoyer les logs du container
   * Particulièrement utile pour déterminer les raisons pour lesquelles un container ne démarre pas correctement.

* `Docker inspect nomContainer`
   * Cette commande fourni des informations détaillées sur un objet Docker (container - network - volume).

# Exemple de service mis sous Docker
Voici l'exemple du contenu d'un Dockerfile que j'ai créé afin de mettre un place un serveur web avec apache2.

![image](https://user-images.githubusercontent.com/55548308/172624847-e56f0a3e-c4b2-492a-929d-134235670302.png)

On peut voir sur l'image ci-dessous que le container est bien lancé pour le serveur WEB.

![image](https://user-images.githubusercontent.com/55548308/172625177-934da3fa-4c8e-4792-877a-3afe2b861470.png)



# Sources
* Les bénéfices de Docker. (n.d.). Versusmind. [https://versusmind.eu/blog/les-benefices-de-docker#:~:text=Docker%20à%20l'avantage%20d,le%20déploiement%20de%20ses%20applications.](https://versusmind.eu/blog/les-benefices-de-docker#:~:text=Docker%20%C3%A0%20l'avantage%20d,le%20d%C3%A9ploiement%20de%20ses%20applications.) [1]

* Dockerfile Explained with Examples of all Instructions. (n.d.). Learnitguide.net. https://www.learnitguide.net/2018/06/dockerfile-explained-with-examples.html [2]

* docker run. (n.d.). Docker Documentation. https://docs.docker.com/engine/reference/commandline/run/ [3]

