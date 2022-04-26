_Rédigée par Simon Magnes_

# Organisation des fichiers
Dans le dossier VOIP de notre projet se trouve l'arborescence suivante: <br>
* Le Dockerfile pour créer le container
* Le dossier config qui contient les différents fichiers de configuration
   * extensions.conf - fichier qui permet de gérer les postes de téléphonie
   * sip.conf - fichier qui permet de créer des utilisateurs
   * voicemail.conf - Fichier qui permet de paramétrer le répondeur vocal

![unknown](https://user-images.githubusercontent.com/55548308/165326624-af4d0a01-9d5a-41b6-b35b-dd2819eee103.png)

# Ajouter - Modifier - Supprimer un élément dans le service:
## Un utilisateur - sip.conf
Un utilisateur est définit par les lignes suivantes: <br>
**type=friend** -> Définit le type d'utilisateur (user - si uniquement appelé, peer - si uniquement appelant, friend - appelant et appelé)[1]<br>
**host=dynamic** ->  IP, domaine ou le nom d'hôte du serveur SIP [2] - dynamique signifie qu'il le trouve via le DHCP<br>
**fullname=name** -> Définit le nom complet de l'utiliateur <br>
**username=user** -> Définit le nom d'utilisateur <br>
**context=contextname** -> Nom du contexte définit dans extensions.conf<br>
**secret=xxxxxxxxx** -> Mot de passe de l'utilisateur [2]<br>
**callerid="id"** -> "informations d'identification de l'appelant" [2]<br>

Ajoute, modifier, supprimer ces lignes permettra d'ajouter modifier ou supprimer un utilisateur.


# Sources
* https://www.voip-info.org/asterisk-sip-type/ [1]
* https://www.voip-info.org/asterisk-config-sipconf/ [2]
