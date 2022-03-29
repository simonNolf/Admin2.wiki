## Besoins techniques
Le client a besoin d'un serveur Web pour la revente de ses produits, d'un outil ERP Web accessible via le réseau interne , ainsi qu'un site web public pour la présentation des produits en vente de même qu'un service B2B pour les autres entreprises.

Les besoins technique sont les suivants:

* Mise en place d'un serveur Web qui sera utilisé pour la vente des produits WoodyToys
* Base de donnée MySql et backend en PHP.

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles

* A. Apache : Logiciel de serveur web open-source avec sa première version sortie il y a plus de 20 ans
* B. Nginx : Logiciel de serveur web plus populaire qu'Apache actuellement ( avant, utilisé en simple complément à Apache )
* C. Lighttpd : Logiciel de serveur Web sécurisé, rapide et flexible

## Comparatif

Solution | Utilisation | Autres
-------- | ----------- | ------ 
Apache	| Utilisation d'apache en parallèle avec Nginx	|Configuration rapide. Alimente environ 46% des sites web, un des services web les plus fiables et ancien. Apache utilise une approche axée sur les processus et crée un nouveau thread pour chaque requête. Configuration de sécurité assez simple et protection contre DDOS et attaque de force brute intégré au lancement du serveur
Nginx |	Avant, Nginx était un complément à Apache, maintenant c'est un serveur web complet |	Utilise une approche évènementielle, donc plus rapide car traite plus de requête en même temps (environ 2 fois plus rapide selon les tests). Nginx est considéré comme plus sécurisé que Apache.
Lighttpd | Configuration simple pour des pages statiques | Rapide et sécurisé , peu de documentation, problème de stabilité

# Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous choisissons d'utiliser Apache, car même si Nginx dépasse Apache en terme de traitement de requêtes par seconde, la documentation d'Apache est extrêmement complète suite au fait que celui-ci soit utilisé depuis beaucoup plus de temps, et de plus, sa fiabilité est excellente selon les avis utilisateurs. De plus, le fait qu'apache dispose d'une communauté assez importante facilite le fait de trouver rapidement une solution à un problème.

## Emplacement

![Schéma Entreprise](https://github.com/simonNolf/Admin2/blob/main/Schema_entreprise.png)

nous aurons le serveur web qui se trouvera dans la DMZ afin qu'elle soit accessible de l'extérieur sans compromettre la sécurité de l'entreprise woddytoys. 

## Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :

* [ ] Voir si la pré-configuation du serveur convient
* [ ] Installation de Apache
* [ ] Configurer les différents fichiers
* [ ] Mise en place de https
* [ ] Intégrer une base de donnée Mysql
* [ ] Configurer un backend en PHP pour la communication site web/db
## Risques
La configuration d'un serveur Apache comprend certains risques d'attaques

-Piratage (redirection des requêtes vers sites pirates) -Man in the middle => fuite d'information

## Solutions
* Utilisation de HTTPS pour sécuriser le serveur Web
* Limiter le serveur interne (intranet) à certaines adresses IP

## Sources
* Comparatif Apache vs Nginx 2020 Points Forts et Faibles. Lequel choisir. (n.d.). Tophebergeur Blog. https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/
* Lighttpd vs Nginx: What You Need to Know. (n.d.). Developers, Designers & Freelancers – FreelancingGig. https://www.freelancinggig.com/blog/2017/05/25/lighttpd-vs-nginx-need-know/

* The Battle of the Web Servers: Apache Vs Nginx Vs Lighttpd. (n.d.). Detechter. https://detechter.com/the-battle-of-the-web-servers-apache-vs-nginx-vs-lighttpd-2/