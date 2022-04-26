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
Apache	| maintenu par la fondation de Apache et Open source [2] | l'installation pour PHP se fait en 7 étapes [3] | l'optimiation est possible [1] | pour la configuration peu d'étapes sont requises [6]
Nginx |	oui [5] | nécéssite une manipulation de fichiers au niveau de la source afin de configurer [7] | oui | peu d'étapes également [4]
lighttpd | | oui grace a FastCGI [8]| | 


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



## Sources
* [1] Ubiq BI. 2022. How To Increase Apache Requests Per Second - Ubiq BI. [online] Available at: https://ubiq.co/tech-blog/increase-apache-requests-per-second/#:~:text=By%20default%2C%20Apache%20Request%20limit,per%20second%2C%20without%20any%20modification. [Accessed 29 March 2022].
* [2] Group, D., 2022. Welcome! - The Apache HTTP Server Project. [online] Httpd.apache.org. Available at: https://httpd.apache.org/ [Accessed 29 March 2022].
* [3] Php.net. 2022. PHP: Apache 2.x sur les systèmes Unix - Manual. [online] Available at: https://www.php.net/manual/fr/install.unix.apache2.php [Accessed 29 March 2022].
* [4] Ubuntu. 2022. Install and configure Nginx | Ubuntu. [online] Available at: https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview [Accessed 29 March 2022].
* [5] Fr.wikipedia.org. 2022. NGINX — Wikipédia. [online] Available at: https://fr.wikipedia.org/wiki/NGINX [Accessed 29 March 2022].
* [6] Ubuntu. 2022. Install and Configure Apache | Ubuntu. [online] Available at: https://ubuntu.com/tutorials/install-and-configure-apache#1-overview [Accessed 29 March 2022].
* [7] Php.net. 2022. PHP: Nginx 1.4.x sur les systèmes Unix - Manual. [online] Available at: https://www.php.net/manual/fr/install.unix.nginx.php [Accessed 29 March 2022].
* [8] Contributeurs aux projets Wikimedia. (2006, September 28). lighttpd — Wikipédia. Wikipédia, l'encyclopédie libre. https://fr.wikipedia.org/wiki/Lighttpd
* [9] lighttpd. (n.d.). Download million images for free. https://stringfixer.com/fr/Lighttpd