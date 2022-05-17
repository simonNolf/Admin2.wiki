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

Ajoute, modifier, supprimer ces lignes permettra d'ajouter modifier ou supprimer un utilisateur.

## Extensions - extensions.sip

Pour ajouter, modifier, supprimer une extension, il faut aller effectuer des modifications sur le code ci-dessous

`; --- extension---`<br>
`[NomExtension]` <br>
`exten => 150,1,Answer`  ;--- Définit le numéro de l'extension, <br>
`same => n,Dial(SIP/${EXTEN},15)     ;Dial(type/identifier, timeout, options) <br>
`same => n,VoiceMail(${EXTEN}@comptabilitevm)`<br>
`same => n,Hangup`<br>

`; --- comptabilite access voicemail` <br>
`exten => *150,1,VoiceMailMain(150@comptabilitevm);checkvoicemail`<br>
`same => n,Hangup` <br>

`;--- allow other extensions ` -> Permet d'autoriser d'autres extensions à joindre celle ci-dessus <br>
`exten => 50,1,Goto(secretariat,${EXTEN},1)**` <br>
`exten => 100,1,Goto(directeur,${EXTEN},1)**` <br>
`exten => 200,1,Goto(atelier,${EXTEN},1)` <br>

# Maintenance du service
`apt-get update && upgrade` Mettre à jour le serveur contenant le service <br>
`show sip service` Voir le statut du service <br>
`service asterisk start` Démarrer le service <br>
`service asterisk stop` Arrêter le service <br>
`sip reload` relancer le service <br>
`asterisk -r` Se connecter à la console asterisk <br>
`sip show peers` Lister les entités existante dans le service [3] <br>
`core show channels` Voir les communications en cours [3] <br>
`astérisque -vvvc` Permet de diagnostiquer les problèmes au démarrage du service [4]  <br>

# TroubleShouting  _a retravailler_
## Troubleshooting des applications SIP [5]
* Vérifier les ports d'écoute dans la configuration _préciser_
* Utilisez `netstat -an` pour voir les ports d'écoute.
* Vérifiez si les hôtes virtuels sont définis _c'st quoi un hote virtuel_
* Vérifiez si des alias d'hôte sont définis. 

## Troubleshooting des paquets rejetés [5] _parler des logs_
Lors d'un échange, il arrive que le serveur SIP rejette des paquets. En voici les raisons: <br>
* `Overloaded `- Le conteneur SIP est surchargé ou le serveur proxy SIP rejette des paquets car il approche d'une condition de surcharge.
* `InvalidPartitionID `– L'ID de partition n'est pas valide.
* `AppServerNotAvailable `– Un serveur d'applications n'est pas disponible pour traiter les paquets.
* `NotCompliant `- Le message SIP n'est pas conforme au protocole SIP.
* `ConnectionLost: (Inbound/Outbound)` - Une connexion réseau a été perdue ou la route réseau n'est pas valide.


# Sources
* https://www.voip-info.org/asterisk-sip-type/ [1]
* https://www.voip-info.org/asterisk-config-sipconf/ [2]
* https://www.provya.net/?d=2015/06/24/08/18/10-asterisk-les-commandes-utiles-pour-asterisk [3]
* https://wiki.asterisk.org/wiki/display/AST/Troubleshooting [4]
* https://www.ibm.com/docs/en/was-nd/8.5.5?topic=support-troubleshooting-session-initiation-protocol-sip-applications [5]
