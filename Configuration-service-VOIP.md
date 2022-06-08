## organisation des fichiers 
Pour la configuration, nous avons décidé de diviser celle-ci en 4 : 
* sip.conf
* users.conf
* extensions.conf
* voicemail.conf
`sip.conf` et `users.conf` peuvent être fusionné en un seul fichier `sip.conf`. Cependant, pour rendre la compréhension plus simple, nous avons choisis de les séparés.
Les informations se trouvant dans `sip.conf`concernent les informations de base par rapport au service VOIP. Le fichier `users.conf` comprend toutes les informations relatives a chaque utilisateur, ainsi que le contexte auquel il doit se référer.
Ce contexte se trouve dans le fichier `extensions.conf` ainsi que tout le plan de numérotation.
Le fichier `voicemail.conf` quand à lui contient les informations sur la configuration ainsi que les boites mail utilisateurs.

## états actuels des configurations
ce qui fonctionne : 
* les appels de tout le monde vers tout le monde
* l'installation d'asterisk
* l'appel d'un utilisateur à sa boite vocale

ce qui ne fonctionne pas : 

* la redirection des appels pour le directeur vers la secrétaire.


