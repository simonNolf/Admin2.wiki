## Besoins techniques

* Mise en place d'un serveur Web pour un site de vente en ligne ainsi qu'un site vitrine.
* Base de donnée MySql et backend en PHP.
* un SOA

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles

* A. Apache : Logiciel de serveur web open-source avec sa première version sortie il y a plus de 20 ans
* B. Nginx : Logiciel de serveur web plus populaire qu'Apache actuellement ( avant, utilisé en simple complément à Apache )


## Comparatif

critères | Open source | Compatibilité avec PHP | traffic supporté | configuration
-------- | ----------- | ---------------------- | ---------------- | -------------
Apache	| 1 | 2 | 3 | 4 
Nginx |	1 | 2 | 3 | 4 


# Choix, descriptif précis et justification de la solution

### site vitrine

Comme demandé  par le client, le site vitrine sera créé avec les langages HTML et CSS

### site de vente en ligne

le langage utilisé pour le développement de celui-ci sera le PHP car c'est imposé dans le cahier des charge.

### base de données

la base de donnée sera faite en MySQL comme cela est inposé par le cahier des charges

### serveur web

Apache 2 sera utilisé car elle est suffisante pour les besoin de notre client que ce soit au niveau traffic  ainsi que au niveau des performances. la configuration de Apache est également facile. De plus, la documentation est assez consaquente également. le troubleshooting sera également vachement facilité grace aux différents scripts déja existants.

## Emplacement

![Schéma Entreprise](https://github.com/simonNolf/Admin2/blob/main/Schema_entreprise.png)

nous aurons le serveur web qui se trouvera dans la DMZ afin qu'elle soit accessible de l'intérieur et de l'extérieur sans compromettre la sécurité de l'entreprise. 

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