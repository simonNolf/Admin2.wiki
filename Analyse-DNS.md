# Besoin Technique
* Mise en place d'un DNS externe ( Le service DNS externe répond aux requêtes Internet externes concernant les noms et adresses d'hôtes externes de votre société )

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* A. Bind9 : le serveur DNS le plus utilisé sur Internet [1]
* B. CoreDNS : serveur dns rapide [2]
* C. PowerDNS : serveur dns de qualité et utilisé par des entreprises du monde entier [3]
* D. DNSmasq : serveur dns léger conçu pour fournir des services dns [4]
### Comparatif
Solution | Licence | Fonction(s) | Autre
 ------- | ------- | ----------- | ----- |
Bind9  [1]| ISC | SOA externe, SOA interne, Résolveur | Le plus utilisé actuellement et mis à jour régulièrement, documentation complète, solution à certains problème facilement trouvable suite à la communauté d'utilisateurs très large
CoreDNS  [2]| Licence sous Apache | SOA interne, SOA externe | Moins utilisé en général car cela demande des connaissances en GO (language) [5].
PowerDNS  [3]| Licence sous GNU GPL | SOA interne, SOA externe | Un des premiers fournisseur DNS et mis à jour régulièrement, fais également office d'API et d'outil de débogage. Mais pas d'hébergement DNS
DNSmasq  [4]| Licence sous GNU | Résolveur seulement | Assez simple à configurer, de plus il n'y a qu'un seul fichier de configuration, mais technologie ancienne et impossible d'utiliser le service en tant que SOA, fournit que en IPV6


### Choix de la solution
Nous avons choisi de travailler avec Bind9 pour les raisons suivantes;

* Serveur DNS qui est encore dans les plus utilisez à l'échelle mondiale actuellement.
* Les serveurs BIND9 peuvent être récursifs, c’est-à-dire interroger tour à tour les serveurs DNS nécessaires jusqu'à obtenir la réponse, et la transmettre à leur client. Dans le cas contraire (par défaut), le serveur DNS délègue la résolution du nom de domaine à un autre serveur DNS. [1]
* BIND, contrairement à beaucoup d'autres logiciels qui sépare les deux services, il peut être utilisé à la fois comme serveur de noms faisant autorité et comme serveur de noms récursif. 
* Il possède aussi différentes fonctionnalités avancées comme les transferts IPv6, DNSSEC, TIG,... .
* Grâce aux nombreuses évolutions, BIND est utilisables sur de nombreuses plates-formes.

# Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :

* Installer le package Bind9 ( sudo apt-get install bind9 dnsutils )
* Création des fichiers de zone en fonction des données de notre domaine
* Intégrer dans ces fichiers, les MX, NS, CNAME, A
* Inclure cette configuration du domaine dans la liste des domaines bind9
* Tester avec "dig 'ip' "

### Intégration du service
Comme le montre le schéma ci-dessous, le serveur DNS public se trouvera dans la zone DMZ car il doit être accessible de l'extérieur afin de recevoir les requêtes DNS des clients

![Schéma Entreprise](https://github.com/simonNolf/Admin2/blob/main/Schema_entreprise.png)

# Sources
* Documentation de bind9 sur le site Ubuntu: https://doc.ubuntu-fr.org/bind9 [1]
* Documentation officielle de CoreDNS: https://coredns.io/manual/toc/ [2]
* Documentation officielle de PowerDNS: https://doc.powerdns.com/ [3]
* Documentation de DNSMasq: https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html [4]
* https://www.citethisforme.com/harvard/source-type [5]
