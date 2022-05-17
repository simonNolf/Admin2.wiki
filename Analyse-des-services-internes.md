## Besoins Techniques
Pour les services internes, nous devons mettre en place:
* Un serveur DNS pour un SOA interne et un résolveur
* un gestionnaire de fichier afin de partager les fichiers entre les employés.
* Un serveur de base de données qui sera lié à la page php b2b et également à la page intranet.
* Des postes utilisateurs

## Identification et comparaison des solution possible.
## DNS
### Solutions possibles
* **Powerdns**: Powerdns est un produit divisé en trois logiciels open source vendu séparément les uns des autres. Nous avons un serveur dans récursif et celui-ci faisant autorité ainsi qu'un logiciel DNSDIST(améliorant la circulation). La société Powerdns fut fondée dans les années 90 et fait depuis 2015 parties d'Open-Xchange, une société de développement existant depuis 2005. [1]
* **Unbound**: résolveur DNS récursif, Unbound a été développé par "NLnet Labs, Verisign Inc., Nominet et Kire" et est apparu en 2007. Il est distribué sous licence BSD [2]
* **Bind**: selon Wikipédia, bind est apparu en 1984 et est actuellement développé par l'internet Systems Consortium. Il est le serveur DNS le plus utilisé sur internet (79% des serveurs en 2008).[3]

### Comparatif 
* Les trois logiciels sont Open Source et gratuit
* **Plates-formes**: BIND est prévu à l'origine pour toutes les plates-formes UNIX. Au fil du temps et après de nombreuses mises à jour, il est maintenant aussi utilisable sur toutes les plates-formes. Unbound lui aussi était prévu pour UNIX mais a évolué pour être utilisable sur Windows. Seul Powerdns n'est toujours qu'utilisable sur UNIX.
* **Serveur récursif et/ faisant autorité**: sur ce point, Unbound est désavantagé. Il est la seule des trois à ne faire que serveur récursif la ou les autres font aussi autorité. Sur les deux derniers, il y a un léger avantage pour BIND qui propose dès le début les deux types alors que Powerdns lui les propose aussi mais en deux versions séparées.
* **Interface d'utilisation**: Les trois technologies sont faites pour travailler en ligne de commande. Cependant, BIND possède aussi une interface web pour faciliter la gestion du serveur. Unbound aussi propose une autre interface. Ce qui fait que Powerdns est le seul obligeant l'utilisateur à maitriser l'interface en ligne de commande pour être utilisé.
* **Documentation**: Bind existe depuis très longtemps ce qui rend sa documentation et ses ressources beaucoup plus faciles à trouver mais aussi en plus grande quantité qu'Unbound. Sa communauté est aussi plus présente car BIND est sur encore une grande majorité des serveurs Web actuels. Unbound possède aussi une bonne documentation surtout lorsque nous le comparons à Powerdns qui semble être connu mais dont les ressources et autres documentations semblent impossibles à trouver.

### Choix de la solution
Nous avons choisi de travailler avec Bind9 pour les raisons suivantes;

* BIND, contrairement à beaucoup d'autres logiciels qui sépare les deux services, peut être utilisé à la fois comme serveur de noms faisant autorité et comme serveur de noms récursif. Comme énoncé dans les comparaisons, Powerdns en est capable aussi mais demandé l'achat de logiciels supplémentaire.
* Il possède aussi différentes fonctionnalités avancées comme les transferts IPv6(utilie pour le futur), DNSSEC(utile pour éviter les attaques ARP cache poisonning), TSIG, .
* Grâce aux nombreuses évolutions, BIND est utilisables sur de nombreuses plates-formes.


## partage de fichiers
* **Samba** : Samba permet d'avoir accès à d'autre machines tant qu'elle sont dans le même groupe. il est possible de le sécurisé.[4]
* **Syncthing** : Syncting est opensource, permet le cryptage, l’authentification, est mis a jour régulièrement.[5]
* **owncloud** : owncloud est opensource, en développement actif donc mis a jour régulièrement et se base sur un cloud public. il possède une version payante. malgré tout, la version gratuite suffit pour les besoins du client. [9]


### Choix de la solution
Nous allons utiliser Samba car il permet de sécuriser plus facilement les données des fichiers. De plus, il est également possible d'accéder aux fichiers partagé depuis son smartphone. les fichiers partagé sont mis sur un serveur a part, tout se stocke et se synchronise en temps réel sur les machines.

## Solution utilisée
* **DNS:** La solution utilisée est la même que pour le [SOA externe](https://github.com/MagnesSimon/AdminSystem2021/wiki/Analyse-service-DNS)
* **Intranet:** La solution utilisée est la même que pour le [site web ](https://github.com/MagnesSimon/AdminSystem2021/wiki/Analyse-service-Web)
* **partage de fichiers** : La solution choisi est Samba.

## schéma réseau
![](https://github.com/simonNolf/Admin2/raw/main/Schema_entreprise.png)

le serveur de partage de fichier se trouvera dans l'intranet afin de pouvoir y accéder depuis l'entreprise.

### Postes utilisateurs
Nous allons configurer des utilisateurs selon le plan d'adressage suivant:
| Département | sous réseau |
| -- | -- |
| Direction | 192.198.3.0/24 |
| Secrétariat| 192.168.1.0/24 |
| Compta | 192.168.2.0/24 |
| Atelier | 192.168.0.0/24 |

Les appareils de chaque département possèdent une ip selon leurs sous-réseau. _ex: le pc du directeur aura l'ip 192.168.3.1_

Pour chacun de ces département, il faut:
* [ ] Créer le poste utilisateur
* [ ] lui attribuer une adresse IP dans le sous-réseau du département
* [ ] Installer des outils pour les mails

## Sources

* [1] Welcome to PowerDNS. (n.d.). Welcome to PowerDNS. https://www.powerdns.com/
* [2] Contributeurs aux projets Wikimedia. (2018, May 4). Unbound — Wikipédia. Wikipédia, l'encyclopédie libre. https://fr.wikipedia.org/wiki/Unbound
* [3 BIND 9 Administrator Reference Manual — BIND 9 9.18.2 documentation. (n.d.). BIND 9 Administrator Reference Manual — BIND 9 9.18.2 documentation. https://bind9.readthedocs.io/en/v9_18_2/
* [4] samba [Wiki ubuntu-fr]. (n.d.). accueil [Wiki ubuntu-fr]. https://doc.ubuntu-fr.org/samba
* [5] Syncthing. (n.d.). Syncthing. https://syncthing.net/
* [6] MySQL :: Pourquoi MySQL? (n.d.). MySQL. https://www.mysql.com/fr/why-mysql/
* [7] Contributeurs aux projets Wikimedia. (2009, July 7). MariaDB — Wikipédia. Wikipédia, l'encyclopédie libre. https://fr.wikipedia.org/w/index.php?title=MariaDB&oldid=192179074
* [8] SQLite Home Page. (n.d.). SQLite Home Page. https://www.sqlite.org/index.html
* [9] OwnCloud vs. Nextcloud : comparatif des deux solutions de Cloud collaboratif en ligne. (n.d.). IONOS Digitalguide. https://www.ionos.fr/digitalguide/serveur/outils/owncloud-vs-nextcloud/


