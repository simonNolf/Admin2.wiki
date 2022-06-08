## Mettre à jour et configurer un VPS
### Mise à jour d'Ubuntu

Tout d'abord il faut mettre à jour les packets avec `sudo apt update && sudo apt upgrade -y` puis reboot `sudo reboot`.

Ensuite utiliser `sudo do-release-upgrade -d` pour lancer le programme d'update d'Ubuntu et dire oui à toutes les questions posées par le programme.

Une fois l'installation terminée et le VPS relancé on peut vérifier la version d'Ubuntu avec `lsb_release -a`

### Mise à jour des packets

Lancer la commande `apt update` pour mettre à jour la liste des packets disponibles et leur mise à jour. Et lancer `sudo apt update -y` pour appliquer la mise à jour des packets.

### Ajouter un utilisateur

Pour plus de sécuriter il faut éviter d'avoir que l'utilisateur root sur le VPS. Pour créer un nouvel utilisateur on peut le faire à l'installation d'Ubuntu ou par après en ligne de commande avec soit `sudo adduser [username]` ce qui demande directement le mot de passe et crée le dossier home pour l'utilisateur, soit `sudo useradd [username]` et `sudo passwd [username]` si on a pas besoin de dossier home.

Ensuite utiliser `sudo usermod -a -G sudo [username]` pour ajouter l'utilisateur au sudoers.

Dans le cas de notre prototype, nous avons utilisé l'utilisateur ayant déjà été crée au préalable par nos professeur qui appartient au groupe des sudoers.

### Installation de Docker

Commandes : 
* `sudo apt install docker.io` pour installer docker
* `sudo groupadd docker` pour ajouter un groupe système docker
* `sudo gpasswd -a $USER docker` ajouter l'utilisateur au groupe docker ce qui permet d'utiliser docker sans être super utilisateur
* Si besoin on peut installer docker-compose avec `sudo apt install docker-compose`

## Déploiement des services
Les commandes indiquées ci-dessous permettent de déployer les services à partir des configurations présentent dans notre github. Les chemins présent dans les commandes considère que le github à été cloné dans le dossier home de l'utilisateur courant.

### DNS

`docker build -t dns ~/Admin2/DMZ/SOA-externe/`

`docker run -tid -p 53:53/udp -p 53:53/tcp -p 953:953/udp -p 953:953/tcp --name dns dns`

### Web

`docker build -t web ~/Admin2/DMZ/Web-public/`

`docker run -tid -p 80:80/tcp -p 443:443/tcp --name web web`

Pour la base de données

`docker build -t db "~/Admin2/Trusted Zone/database/"`

`docker run -tid -p 3306/tcp --name db db`

### Mail

`docker build -t mail ~/Admin2/DMZ/Mail/`

`docker run -tid -p 25:25/tcp -p 143:143/tcp --name mail mail`

### VoIP

`docker build -t voip ~/Admin2/DMZ/VOIP/`

`docker run -it -p 5060:5060/udp -p 19000-19500:19000-19500/udp --name voip voip`

### Services internes

`cd "~/Admin2/Trusted Zone/Services interne/"`

`docker-compose up -d`

### Explication des commandes

Pour les services se trouvant dans un docker-compose.yml on peut les lancer avec une simple commande `docker-compose up -d`.

Pour les autres services il faut créer l'image docker `docker build -t [image-name] [dockerfile-path]` puis créer et lancer le container avec `docker run -tid -p [container-port]:[host-machine-port] --name [container-name] [image-name]`.

On peut vérifier que le docker est bien lancé avec `docker ps` et l'état des docker en général avec `docker ps -a`.

## Organisation du groupe

Pour l'organisation on a utiliser discord pour se mettre au courant des avancées de chacun et s'entraider au cas où l'un d'entre nous était bloqué. On a chacun mis en place un plan de travail prévoyant quand chaque étape du projet allait être terminée permettant que chacun ait toujours du travail sans bloquer les autres. On peut retrouver la répartition du travail ici https://github.com/simonNolf/Admin2/wiki. On voit que toutes les sécurisations ce font bien après les dates de finition des configurations.

Pour améliorer l'organisation du groupe on aurait dû mieux respecter le plan de travail et en cas de retard prévoir une seconde dead-line pour nous motiver à avancer et éviter de trainer. On aurait aussi dû se faire des comptes rendus plus souvent en dehors des cours.


## Bibliographie
* Comment mettre à jour Ubuntu : https://www.linuxtechi.com/upgrade-ubuntu-20-04-to-ubuntu-22-04/