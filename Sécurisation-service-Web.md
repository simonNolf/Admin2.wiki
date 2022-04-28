# Validations

- [ ] L’analyse de sécurité est bien rédigée (clarté, mise en page, orthographe)
- [x] Le texte liste les risques de sécurité auxquels le service est vulnérable
- [ ] Sur base des risques identifiés, le texte liste les contre-mesures possibles pour sécuriser le service
- [ ] Le texte détaille et justifie les contre-mesures qui ont été mises en place
- [ ] Le texte présente les configurations des contre-mesures mises en place
- [ ] Les deux sites publics ne sont accessibles qu’en HTTPS avec des certificats valides
- [ ] Les fichiers des sites web sont adéquatement protégés (configuration des utilisateurs, droits d’accès etc.)
- [ ] La base de données n’est pas accessible, à part par l’administrateur et par le site web.
- [ ] Les permissions d’accès du serveur web à la base de données sont minimales
- [ ] Les formulaires du site dynamique sont sécurisés (SQL Injection etc.)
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


## Attaque DDos


## Injection SQL


## Base de données accéssible par Internet
* Passer la base de données dans la Trusted Zone (server 176.96.231.179)
* Paramètres par défault `sudo ufw default deny incoming` `sudo ufw default allow outgoing`
* Ouvrir les ports utiles `sudo ufw allow 22` `sudo ufw allow from 176.96.231.179 to any port 3306` `sudo ufw allow from 127.0.0.1 to any port 3306`
* Lancer le firewall `sudo ufw enable`

