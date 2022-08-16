## Organisation des configurations
Chaque dossier fait référence à ce pour quoi il est créé.

![image](https://user-images.githubusercontent.com/63592563/172422229-653b0f3b-d69e-4b7a-a234-1f8f491349d1.png)

* `SOA_interne` pour tout ce qui est en rapport avec le SOA-interne
* `Samba` pour tout ce qui concerne le partage de fichiers
* `intranet` tout ce qui est en rapport avec l'intranet
* `resolver` résolveur du DNS interne
* `user` configuration des différents utilisateurs

### [intranet](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/intranet)
tout les fichiers utiles pour la configuration de l'intranet

### [resolver](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/resolver)
tout les fichiers pour le résolveur

### [Samba](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/Samba)
* [shares.conf](https://github.com/simonNolf/Admin2/blob/main/Trusted%20Zone/Services%20interne/Samba/shares.conf] : 
définit les fichiers publics et protégés
* [smb.conf](https://github.com/simonNolf/Admin2/blob/main/Trusted%20Zone/Services%20interne/Samba/smb.conf) : contient toute la configuration de Samba

### [SOA_interne](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/SOA_interne)
tout ce qui est en rapport avec le DNS interne

### [user](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/user)
 * [atelier](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/user/atelier) : permet de créer l'utilisateur atelier
 * [commerciaux](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/user/commerciaux) : permet de créer l'utilisateur commerciaux
 * [compta](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/user/compta) : permet de créer l'utilisateur compta
 * [direction](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/user/direction) : permet de créer l'utilisateur direction
 * [secretariat](https://github.com/simonNolf/Admin2/tree/main/Trusted%20Zone/Services%20interne/user/secretariat) : permet de créer l'utilisateur secretariat

## Maintenance

### Mettre à jour les différents services

installer : 

`apt-get install <nom_du_service>`

mettre à jour : 

`service <nom_du_service> stop`

`apt-get update`

`apt-get upgrade`

`service <nom_du_service> start`

## arrive d'un nouvel employé

création d'un nouvel utilisateur au moyen d'un dossier et d'un `Dockerfile`


attribuer une ip dans le `docker-compose` dans les services

```
atelier2:
    build:
      context: ./user/atelier2
      dockerfile: Dockerfile
    networks:
      local_network:
        ipv4_address: 192.168.0.XXX
    container_name: atelier2
```


* Ajouter également dans le network

```
net_nouveau:
    ipam:
      driver: default
      config:
        - subnet: 192.168.X.0/24
          gateway: 192.168.X.1
```

* Ajouter le sous-réseau dans les  `allow-query` dans le `named.conf` du **SOA-interne**

`192.168.X.0/24 // nouveauNetwork`

* Faire de même dans au niveau du `allow-recursion` dans le `named.conf` du **resolveur**

* Et enfin, mettre le sous-réseau dans le require du fichier `intranet.conf`

### nouveau service

*  créer le dossier du service avec le `dockerfile` et les fichiers de configuration nécéssaire au service

* Ajouter les instructions de création automatique dans le `docker-compose`

`nouveau_service:
    build:
      context: ./nouveau_service
      dockerfile: Dockerfile
    networks:
      local_network:
        ipv4_address: 192.168.0.X
    container_name: nouveau_service`

* Ensuite, dans le **SOA_interne** rajouter l'entrée dans le fichier de zone `db.intranet.woodytoys`

`NOUVEAU_SERVICE IN A 192.168.0.X`

* Dans le **reverse_proxy**, rajouter également l'entrée

`X  IN  PTR nouveau_service.intranet.woodytoys.`

## TroubleShooting

* vérifier l'ouverture du port 139 pour Samba

* vérifier l'accès a Samba `smbclient \\192.168.0.4\shared -U root`

* vérifier l'accès au site web `lynx www.l2-2.ephec-ti.be`

* problème d'accès car oubli d'une ligne dans les fichiers named.conf au niveau des `allow-recusrion, allow-query`

* tester la connexion au SOA interne au moyen d'un ping depuis l’intérieur et depuis l'extérieur si accessible que de l’intérieur: OK

## erreurs fréquentes

* problème d'accès car oubli d'une ligne dans les fichiers named.conf au niveau des `allow-recusrion, allow-query`

* mauvaise allocation de volumes

* oubli de mettre en ligne le service bind9

* le partage des fichiers samba n'est pas correct

* ... 



