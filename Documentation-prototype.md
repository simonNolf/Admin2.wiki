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

### Installation de Docker

Commandes : 
* `sudo apt install docker.io` pour installer docker
* `sudo groupadd docker` pour ajouter un groupe système docker
* `sudo gpasswd -a $USER docker` ajouter l'utilisateur au groupe docker ce qui permet d'utiliser docker sans être super utilisateur
* Si besoin on peut installer docker-compose avec `sudo apt install docker-compose`

## Déploiement des services

Pour les services se trouvant dans un docker-compose.yml on peut les lancer avec une simple commande `docker-compose up`.

Pour les autres services il faut créer l'image docker `docker build -t [image-name] [dockerfile-path]` puis créer et lancer le container avec `docker run -tid -p [container-port]:[host-machine-port] --name [container-name] [image-name]`.

On peut vérifier que le docker est bien lancé avec `docker ps`.

## Organisation du groupe

Pour l'organisation on a utiliser discord pour se mettre au courant des avancées de chacun et s'entraider au cas où l'un d'entre nous était bloqué. On a chacun mis en place un plan de travail prévoyant quand on compte terminer les étapes du projet.

Pour améliorer l'organisation du groupe on aurait dû mieux respecter le plan de travail et en cas de retard prévoir une seconde dead-line.


## Bibliographie
* Comment mettre à jour Ubuntu : https://www.linuxtechi.com/upgrade-ubuntu-20-04-to-ubuntu-22-04/