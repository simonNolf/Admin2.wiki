# Répartition des services
Nous avons décidés de séparer nos différents services en trois zone, la DMZ accéssible depuis Internet, la zone Interne qui est accéssible que depuis le réseau interne de l'entreprise et la zone Client représentant les ordinateurs des différents sous-réseaux de l'entreprises (Atelier, Compta, Secrétariat, Direction, Commerciaux).

La répartition dans nos VPS est celle-ci : 
* VPS Séverin : Zone DMZ
* VPS Simon M. : Zone Client
* VPS Simon N. : Zone Interne

# Transposition du prototype dans la réalité
Dans la réalité, les serveur de la DMZ seraient relié au routeur de l'entreprise, Les serveurs de la Trusted Zone seraient relié au firewall de même que le réseau client. Le firewall bloquerait toute tentative d'intrusion de l'extérieur, seule la DMZ serait accéssible.

Étant donné que l'entreprise ne veut pas utiliser docker pour la mise en fonction de ses services, on peut imaginer plusieurs solution pour les mettre en place. Soit via des serveurs séparés pour chaque service permettant une meilleure indépendance entre les services. Soit par l'achat d'un serveur puissant permettant de lancer tous les services sur un même OS (pas propre) ou le subdiviser en machine virtuelle par service via proxmox, permettant un monitoring intégré des services et un coût de maintenance matérielle moins élevé sur la durée.

Pour que les configurations soient transposable à la réalité il faudrait à priori juste changé les adresses IP indiquées.

Pour ce qui est de la limitation des choix posés par le prototypage nous n'en avons pas trouvé.

# Schéma du prototype
![schéma prototype](https://github.com/simonNolf/Admin2/blob/main/Prototype/Sch%C3%A9ma%20prototype.png)

La DMZ est représentée par un réseau docker (172.16.1.0/24) avec chaque conteneur ayant une ip et chaque conteneur tournant un service. Tous les ports utilisés par les conteneurs de la DMZ sont mappés au port du VPS et sont donc ouvert sur internet. La DMZ se trouve sur un VPS séparé de l'intranet et les réseaux clients. L'intranet possède lui aussi son réseau docker (192.168.0.0/24) avec chaque conteneur possèdant sont ip propre. Les ip commencent par 192.168.0.2 car l'ip 192.168.0.1 est réservée par la gateway. Enfin chaque réseau client est représenté par un conteneur(=ordinateur) dans le réseau. L'intranet n'est accéssible que par les réseaux clients. Aucun port de l'intranet n'est mappé vers le VPS, donc le seul port ouvert du VPS est le port 22.
