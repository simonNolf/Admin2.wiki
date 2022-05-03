# Validations

- [x] L’analyse de sécurité est bien rédigée (clarté, mise en page, orthographe)
- [x] Le texte liste les risques de sécurité auxquels le service est vulnérable
- [x] Sur base des risques identifiés, le texte liste les contre-mesures possibles pour sécuriser le service
- [x] Le texte détaille et justifie les contre-mesures qui ont été mises en place
- [x] Le texte présente les configurations des contre-mesures mises en place
- [x] Les deux sites publics ne sont accessibles qu’en HTTPS avec des certificats valides
- [ ] Les fichiers des sites web sont adéquatement protégés (configuration des utilisateurs, droits d’accès etc.)
- [ ] La base de données n’est pas accessible, à part par l’administrateur et par le site web.
- [ ] Les permissions d’accès du serveur web à la base de données sont minimales
- [x] Les formulaires du site dynamique sont sécurisés (SQL Injection etc.)
- [ ] L'étudiant démontre qu'il comprend bien les concepts mis en oeuvre dans cette étape. 

# Risques de sécurité et contre-mesures

## Man in the middle
L'attaque se produit quand un attaquant arrive à se positionner comme relai entre le serveur et le client. À partir de ce moment l'attaquant peut récolter toutes les données échangées et même les altérées. Pour prévenir de cette attaque on peut mettre en place le protocole HTTPS qui permet d'avoir une authentification et un chiffrement des données échangées entre le serveur et le client.

## Attaque DDos
Une attaque DDos vise à ralentir voir stopper un service en le submergeant de requêtes. Cette attaque a bien évidemment un grand impacte pour l'entreprise car elle peut stopper son activité pendant un temps.

## Injection SQL
Les injection SQL sont des attaques très courantes et qui peuvent être destructrice si elles ne sont pas contrées. Heureusement il est relativement facile de s'en protéger grâce à des fonctions php comme `prepare()` et `bind_param()`.

## Base de données accéssible par Internet
Une attaque bruteforce sur la base de données pourrait compromettre les données de l'entreprise. C'est pourquoi il faut restreindre l'accès à la base de données le plus possible. On peut faire cela par la mise en place d'un firewall au niveau de la zone trusted, où se trouve la base de données.

# Configurations misent en place

## Man in the middle

* Créer les certificats ssl dans le dossier `/etc/ssl/certs/` : 
  * Générer une clef `openssl genrsa -out www.key 2048`
  * Générer une requête de certificat signé `openssl req -new -sha256 -key www.key -out www.csr -subj "/C=BE/ST=Brabant-wallon/L=Louvain-La-Neuve/O=Ephec/OU=IT/CN=www.l2-2.ephec-ti.be"`
  * Générer le certificat signé `openssl x509 -req -days 365 -in www.csr -signkey www.key -out www.crt`

* Configurer le fichier de configuration du site `/etc/apache2/sites-available/www.l2-2.ephec-ti.be.conf` : 
  * Ajouter le VirtualHost sur le port 443 : 
```
<VirtualHost *:443>
	#Adresse mail de l'administrateur
	ServerAdmin he201558@students.ephec.be
	#Nom du serveur
	ServerName www.l2-2.ephec-ti.be
	DocumentRoot /var/www/www.l2-2.ephec-ti.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
	
	SSLEngine on
	SSLCertificateFile /etc/ssl/certs/www.crt
	SSLCertificateKeyFile /etc/ssl/certs/www.key
</VirtualHost>
```
  * Rediriger les requêtes du port 80 vers le 443 : 
Dans le `<VirtualHost *:80>` supprimer la ligne `DocumentRoot /var/www/html/b2b.l2-2.ephec-ti.be/` et ajouter `Redirect permanent / https://www.l2-2.ephec-ti.be`.

* Activer ssl avec apache `a2enmod ssl` et appliquer les changements `service apache2 reload`

## Attaque DDos
Pour se proteger des attaques DDos on pourrait utiliser AWS Shield, une solution proposée par Amazon. Ou encore on pourrait utiliser un serveur proxy filtrant les requêtes vers notre serveur web.

## Injection SQL
Les instructions ajoutées ci-dessous permettent de formatter les données reçues pour éviter que SQL n'interprète un code donné par l'utilisateur.
```
$sql = "INSERT INTO objet (nom, prix) VALUES (?,?)";      # Requête SQL
$stmt= $db->prepare($sql);
$stmt->bind_param("si", $nom, $prix);                     # "si" indique le type des variables dans l'ordre, string et integer
$stmt->execute();					  # Execute la requête SQL
```

## Base de données accéssible par Internet
* Passer la base de données dans la Trusted Zone (server 176.96.231.179)
* Paramètres par défault `sudo ufw default deny incoming` `sudo ufw default allow outgoing`
* Ouvrir les ports utiles `sudo ufw allow 22` `sudo ufw allow from 176.96.231.179 to any port 3306` `sudo ufw allow from 127.0.0.1 to any port 3306`
* Lancer le firewall `sudo ufw enable`

# Source
* How to Protect Against DDoS Attacks. (2022). Retrieved 3 May 2022, from https://www.freecodecamp.org/news/protect-against-ddos-attacks/
* PHP mysqli prepare() Function. (2022). Retrieved 3 May 2022, from https://www.w3schools.com/php/func_mysqli_prepare.asp
* How To Set Up a Firewall with UFW on Ubuntu 20.04 | DigitalOcean. (2022). Retrieved 3 May 2022, from https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04
* Tutorial - Enable HTTPS on Apache [ Step by step ]. (2022). Retrieved 3 May 2022, from https://techexpert.tips/apache/enable-https-apache/
* How to enable HTTPS protocol with Apache 2 on Ubuntu 20.04. (2022). Retrieved 3 May 2022, from https://www.arubacloud.com/tutorial/how-to-enable-https-protocol-with-apache-2-on-ubuntu-20-04.aspx
*  (2022). Retrieved 3 May 2022, from https://www.youtube.com/watch?v=Ei-ah2ruEkM