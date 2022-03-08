Besoins techniques
Il faut un serveur Web capable de stocker le code source des 3 sites de l'entreprise WoodyToys(ERP, le site vitrine et le site de vente). Ce serveur doit être capable de comprendre le protocole HTTP.

Le portail ainsi que le site de vente doit être accessible publiquement. Alors que l'ERP aura besoin d'une création d'accès liste car il ne peux être accessible que dans le réseau interne.

Une base de donnée afin de gérer les requêtes api

Comparatif
Apache
Avantages
gratuit et open-source
très puissant
facilement configurable même pour des configuration complexe
très bonne documentation
Inconvénients
gestion des requêtes sur base de processus : 1 thread par requête
grosse utilisation des ressources système
Nginx
Avantages
gratuit et open-source
faible utilisation des ressource système (ram/cpu)
facilement configurable
rapide et évolutif
cache et load-balancing
gestion des requêtes sur base d’événements
bonne documentation
Inconvénients
nécessite des modules supplémentaires pour certaines fonctionnalités plus complexes
Lighttpd
**avantages ** *
gratuit et open-source
très simple à configurer pour des pages statique
rapide et évolutif
** Inconvénients ** *
documentation moyenne
problème de stabilité
sources
Nginx vs Apache: Web Server Showdown, Kinsta (Tonino Jankov, Janvier 28, 2021) https://kinsta.com/blog/nginx-vs-apache/

Best Open Source Web Servers for Linux, Linushint (Nucuta - 2019) https://linuxhint.com/best_open_source_web_servers_linux/

Choix, descriptif et justification de la solution
Notre Choix
Nous avons choisis d'utiliser Apache comme serveur Web car il est encore très utilisé a l'heure actuelle, bien qu'il soit en concurrence avec Nginx actuellement, la documentation est encore très utile. Son indépendance vis-à-vis de module complémentaire le rend plus intéressant car il faudrait alors savoir les différents modules proposés et choisir parmi ceux proposés.