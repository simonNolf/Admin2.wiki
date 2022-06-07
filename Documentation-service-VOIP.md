_Rédigée par Simon Magnes_

# Organisation des fichiers
Dans le dossier VOIP de notre projet se trouve l'arborescence suivante: <br>
* Le Dockerfile pour créer le container
* Le dossier config qui contient les différents fichiers de configuration
   * extensions.conf - fichier qui contient le plan d'adressage
   * sip.conf - fichier qui permet de créer des utilisateurs
   * voicemail.conf - Fichier qui permet de paramétrer le répondeur vocal

![unknown](https://user-images.githubusercontent.com/55548308/165326624-af4d0a01-9d5a-41b6-b35b-dd2819eee103.png)

# Ajouter - Modifier - Supprimer un élément dans le service:
## Un utilisateur - sip.conf
Un utilisateur est définit par les lignes suivantes: <br>
_Identifiant []_
`type=friend` -> Définit le type d'utilisateur (user - si uniquement appelé, peer - si uniquement appelant, friend - appelant et appelé)[1]<br>
`host=dynamic` ->  IP, domaine ou le nom d'hôte du serveur SIP [2] - dynamique signifie qu'il le trouve via le DHCP<br>
`fullname=name `-> Définit le nom complet de l'utiliateur <br>
`username=user` -> Définit le nom d'utilisateur <br>
`context=contextname` -> Nom du contexte définit dans extensions.conf<br>
`secret=xxxxxxxxx `-> Mot de passe de l'utilisateur [2]<br>
`callerid="id"` -> "informations d'identification de l'appelant" [2]<br>

Lors de l'ajout d'un utilisateur:
* il faut aller dans le fichier sip.conf pour définit cet utilisateur avec les différents attribut qui lui sont nécessaire selon ces besoins, voir ci-dessus. Il faut également.
* Il faut aller dans le fichier extensions.conf, préciser pour cet utilisateur les actions qui seront effectuées
## Extensions - extensions.sip

`; --- extension---`<br>
`[NomExtension]` <br>
`exten => 150,1,Answer`=> Pour décrocher, <br>
`exten=> n,Dial(SIP/<utilisateur>,<numéro de poste>)`=> permet le transfert d'un appel <br>
`exten=> n,Hangup`=> Permet de terminer l'appel<br>

# Maintenance du service
`apt-get update && upgrade` Mettre à jour le serveur contenant le service <br>
`show sip service` Voir le statut du service <br>
`service asterisk start` Démarrer le service <br>
`service asterisk stop` Arrêter le service <br>
`sip reload` relancer le service <br>
`asterisk -r` Se connecter à la console asterisk <br>
`sip show peers` Lister les entités existantes dans le service [3] <br>
`core show channels` Voir les communications en cours [3] <br>
`astérisque -vvvc` Permet de diagnostiquer les problèmes au démarrage du service [4]  <br>

# TroubleShouting 
## Troubleshooting des applications SIP [5]
* Vérifier les logs:
   * `/var/log/asterisk` contient tout les logs
   * `/var/log/asterisk/cdr-csv` contient les logs des erreurs rencontré
* Utilisez `netstat -an` pour voir les ports d'écoute et vérifier si ces ports sont ouvert sur le serveur `netstat -plnut`.
* Vérifier les utilisateur connecter grâce à la commande `asterisk -rx 'sip show peers'`. Cette commande donnes les informations suivantes
   * le poste des utilisateurs
   * l'adresse IP des utilisateurs
   * L'état de l'utilisateur (si il est en communication ou non) 
   * La latence
* La commande `asterisk -rx core show channels` permet d'obtenir les informations suivantes sur les appels en cours
   * Qui est l'appelant
   * qui est l'appelé
   * Le nombre d'appel en cours
   * Le nombre d'appel qui a été effectué depuis que le service est UP
* La commande `asterisk -rx sip show channelstats` permet de savoir le nombre de paquets envoyés/reçus ainsi que le taux de pertes

## Troubleshooting des paquets rejetés [5] 
Lors d'un échange, il arrive que le serveur SIP rejette des paquets en indiquant un message d'erreur. En voici les raisons: <br>
* `Overloaded `- Le conteneur SIP est surchargé ou le serveur proxy SIP rejette des paquets car il approche d'une condition de surcharge.
* `InvalidPartitionID `– L'ID de partition n'est pas valide.
* `AppServerNotAvailable `– Un serveur d'applications n'est pas disponible pour traiter les paquets.
* `NotCompliant `- Le message SIP n'est pas conforme au protocole SIP.
* `ConnectionLost: (Inbound/Outbound)` - Une connexion réseau a été perdue ou la route réseau n'est pas valide.

# Erreurs Fréquentes:
* Le service n'est pas joignable car le port 560 n'est pas ouvert.
   * Le port 5060 doit être ouvert en TCP et en UDP dès la création du container
* Conflit d'adressage
   * Chaque utilisateur doit avoir une adresse SIP unique à l'intérieur du réseau. 
   * Il est possible de retirer les adresses non utilisées dans les softphone de l'entreprise afin de ne pas avoir de conflit.
* Le service semble tourner mais il est impossible de s'y connecter.
   * Vérifier que le serveur DNS est toujours actif et que la configuration pour la VoIP y est correcte 
* Le softphone est connecté, mais il est impossible d'appelé
   * Vérifier que le contexte de l'utilisateur correspond à celui de la redirection.

# Sources
* https://www.voip-info.org/asterisk-sip-type/ [1]
* https://www.voip-info.org/asterisk-config-sipconf/ [2]
* https://www.provya.net/?d=2015/06/24/08/18/10-asterisk-les-commandes-utiles-pour-asterisk [3]
* https://wiki.asterisk.org/wiki/display/AST/Troubleshooting [4]
* https://www.ibm.com/docs/en/was-nd/8.5.5?topic=support-troubleshooting-session-initiation-protocol-sip-applications [5]
