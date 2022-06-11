# Configuration
Afin de configurer les services internes:
1. Cloner le repository GitHub.
2. Naviguer dans le dossier /Admin2/Trusted Zone/Services interne/
3. Lancer le docker-compose.yml (`docker-compose up -d`)

# Vérifications
Afin de vérifier les configurations, il faut entrer dans un des container utilisateur et taper les commandes suivantes

## SOA interne

* `dig @192.168.0.1 ns.intranet.woodytoys`
* `dig @192.168.0.1 www.intranet.woodytoys`
* `dig @192.168.0.1 samba.intranet.woodytoys`

Résultats attendus:

![putty_th1JmSopOT](https://user-images.githubusercontent.com/55548308/173190429-df7b395b-ff31-43d7-8136-153a75dfed40.png)


![putty_wp1lbDSE2a](https://user-images.githubusercontent.com/55548308/173190455-dbd91ae1-9e88-42a9-ae08-7804d1912ced.png)

## Zone reverse

* `dig -x 192.168.0.1`
* `dig -x 192.168.0.3`
* `dig -x 192.168.0.4`

Résultats attendus: 

![image](https://user-images.githubusercontent.com/55548308/173190573-acf93c91-48c6-4ccb-ada3-c79aa212bbcb.png)

## Accès au site web

* `lynx www.l2-2.ephec-ti.be`
![image](https://user-images.githubusercontent.com/55548308/173192132-c3b13c64-d1a4-47f5-aefb-5ff1547e220c.png)

* `lynx 192.168.0.3`
![image](https://user-images.githubusercontent.com/55548308/173192205-1ef8f48c-18df-4d9d-8cce-01783ab1d796.png)

## Accès à Samba

* `smbclient \\192.168.0.4\shared -U root`

![image](https://user-images.githubusercontent.com/55548308/173194896-381c1a62-90f2-4036-8ed3-278bdb645c51.png)
