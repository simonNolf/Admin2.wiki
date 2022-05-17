## Communication
Pour ce qui est de la communication nous avons un groupe discord par lequel on communique afin de se maintenir au courant de l'avancement de chacun. tout au long du projet.
Nous avons organisé des appels entre nous lorsque le cours ne se faisait pas en distanciel comme durant les congés de Carnaval ainsi que celui de Pâques.

## Bonnes Pratiques
Pour ce qui est de l'utilisation de github, tout le monde push sur la branche main car a priori, il m'y aura jamais de conflit car tout le monde travaille sur les fichiers relatif au service auquel il s'est attribué. Evidemment pour ce qui est de la configuration du DNS, une fois qu'il est configuré, il n'est plus censé être modifié par celui qui a setup le DNS.
Au niceau des commit soit le nom est explicite, soit si un seul document est modifié, le nom du commit est généralement `update nom_du_fichier`.

## méthode de développement
POur ce qui est du développement des configuration, les configurations se font d'abord en local, puis, elle sont push sur github et enfin grace a un `git pull` sur le VPS récupérées et ainsi le docker est crée pour le service en question. Une fois que la config est faite la partie debug commence. 
## schéma
![image](https://user-images.githubusercontent.com/63592563/168807515-73409c6c-61f5-4b76-8414-3a27a40e76f1.png)

## organisation des fichiers
AU point de vue de l'organisation des fichiers, nous avons créer un dossier `Trusted Zone` pour tout ce qui se trouve dans la trusted zone sur notre schéma [shéma de l'entreprise](https://github.com/simonNolf/Admin2/wiki/Sch%C3%A9ma-entreprise) ainsi que le dossier `DMZ` dans lequel se trouve également tout ce qui doit s'y trouver sur le schéma.

## état d'avancement
Actuellement (17-05-2022)
les analyses DNS, WEB et MAIL sont validées.
les services WEB, et DNS sont validé et déploiés ausini que documenté.
Le service VOIP rencontre un problème pour la connexion au softphone.

#démarrage des services
Pour ce qui est du nommage des différents composants docker nous avons mis en place un nommage.
pour les images, nous les appellons `nom_du_service + im`
Pour les container, nous les appelons `nom_du_service + CT`
POur construire une image, il fat donc utilisé la commande docker suivante :
`docker build -t nom_image .` le point signifiant le chemin d'accès au dockerfile.
Pour construire un container :
`ocker run -tid -p [port_conteneur]:[port_machine_hôte] --name [nom_du_conteneur] [nom_image]`
Pour lancer le container si on feut y accéder en CLI :
`docker exec -it [nom_du_container] bash`