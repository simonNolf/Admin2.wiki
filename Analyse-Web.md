## Besoins techniques

* Mise en place d'un serveur Web pour un site de vente en ligne ainsi qu'un site vitrine.
* Base de donnée MySql et backend en PHP.
* un SOA

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles

* A. Apache : Logiciel de serveur web open-source avec sa première version sortie il y a plus de 20 ans
* B. Nginx : Logiciel de serveur web plus populaire qu'Apache actuellement ( avant, utilisé en simple complément à Apache )


## Comparatif

critères | Open source | Compatibilité avec PHP | traffic supporté | configuration | chiffrement
-------- | ----------- | ---------------------- | ---------------- | ------------- | -----------
Apache	| maintenu par la fondation de Apache et Open source [2] | l'installation pour PHP se fait en 7 étapes [3] | supporte ~10 000 reqêtes pas seconde[1] | pour la configuration peu d'étapes sont requises [6] | un chiffrement fort est possible [12]
Nginx |	oui [5] | nécéssite une manipulation de fichiers au niveau de la source afin de configurer [7] | 512 a 1024 connexions [15] | peu d'étapes également [4] | let's encrypt est disponible [13]
lighttpd | oui [9] | oui grâce à FastCGI [8]| l'optimisation est possible [10] | peu de modules sont chargés par défaults [11] | l'ajout d'un certificat ssl est possible [14]


# Choix, descriptif précis et justification de la solution

### site vitrine

Comme demandé  par le client, le site vitrine sera créé avec les langages HTML et CSS

### site de vente en ligne

le langage utilisé pour le développement de celui-ci sera le PHP car c'est imposé dans le cahier des charge.

### base de données

la base de donnée sera faite en MySQL comme cela est inposé par le cahier des charges

### serveur web

Apache 2 sera utilisé car il est suffisant pour les besoin de notre client que ce soit au niveau traffic  ainsi que au niveau des performances des sites webs.. la configuration de Apache est également facile. De plus, la documentation est assez conséquente également. le troubleshooting sera également vachement facilité grâce aux différents scripts déjà existants.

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



## Sources
* [1]  Apache Traffic Server. (n.d.). Apache Traffic Server. https://trafficserver.apache.org/
* [2] Group, D., 2022. Welcome! - The Apache HTTP Server Project. [online] Httpd.apache.org. Available at: https://httpd.apache.org/ [Accessed 29 March 2022].
* [3] Php.net. 2022. PHP: Apache 2.x sur les systèmes Unix - Manual. [online] Available at: https://www.php.net/manual/fr/install.unix.apache2.php [Accessed 29 March 2022].
* [4] Ubuntu. 2022. Install and configure Nginx | Ubuntu. [online] Available at: https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview [Accessed 29 March 2022].
* [5] Fr.wikipedia.org. 2022. NGINX — Wikipédia. [online] Available at: https://fr.wikipedia.org/wiki/NGINX [Accessed 29 March 2022].
* [6] Ubuntu. 2022. Install and Configure Apache | Ubuntu. [online] Available at: https://ubuntu.com/tutorials/install-and-configure-apache#1-overview [Accessed 29 March 2022].
* [7] Php.net. 2022. PHP: Nginx 1.4.x sur les systèmes Unix - Manual. [online] Available at: https://www.php.net/manual/fr/install.unix.nginx.php [Accessed 29 March 2022].
* [8] Contributeurs aux projets Wikimedia. (2006, September 28). lighttpd — Wikipédia. Wikipédia, l'encyclopédie libre. https://fr.wikipedia.org/wiki/Lighttpd
* [9] lighttpd. (n.d.). Download million images for free. https://stringfixer.com/fr/Lighttpd
* [10] Docs TrafficShaping - Lighttpd - lighty labs. (n.d.). lighty labs. https://redmine.lighttpd.net/projects/1/wiki/docs_trafficshaping
* [11] https://doc.fedora-fr.org/wiki/Installation_et_configuration_de_lighttpd
* [12] Apache et le Chiffrement SSL/TLS - Serveur HTTP Apache Version 2.5. (n.d.). Welcome! - The Apache HTTP Server Project. https://httpd.apache.org/docs/trunk/fr/ssl/
* [13] Ludovic. (2015, November 28). Let's Encrypt: Configurez votre serveur NGINX pour activer le HTTPS. Geeek. https://www.geeek.org/https-configuration-nginx-letsencrypt-083/
* [14] Comment configurer SSL dans Lighttpd Server. (n.d.). Linuxteaching | Une collection d informations utiles sur le système d exploitation Linux et les nouvelles technologies. https://fr.linuxteaching.com/article/how_to_configure_ssl_in_lighttpd_server
* [15] How to fix NGINX : worker connections are not enough - Ubiq BI. (n.d.). Ubiq BI. https://ubiq.co/tech-blog/how-to-fix-nginx-worker-connections-are-not-enough/