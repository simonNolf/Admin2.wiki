## Organisation des configurations
chaque dossier fait référence à ce pour quoi il est créé.

![image](https://user-images.githubusercontent.com/63592563/172422229-653b0f3b-d69e-4b7a-a234-1f8f491349d1.png)

* `SOA-interne` pour tout ce qui est en rapport avec le SOA-interne
* `Samba` pour tout ce qui concerne le partage de fichiers
* `intranet` tout ce qui est en rapport avec l'intranet
* `resolver` résolveur du DNS interne
* `user` configuration des différents utilisateurs

## Maintenance
### Mettre à jour les différents services
installer : 
``
relancer le service 
``
commande poour lancer 
* ``
* ``
mettre à jour le service : 
1. arrêter le service
2. mettre a jour les paquets (`apt-get update`, `apt-get upgrade`)

## Ajout d'un quelconque service

