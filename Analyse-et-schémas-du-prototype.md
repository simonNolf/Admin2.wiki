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