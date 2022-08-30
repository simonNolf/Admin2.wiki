# Risques de sécurité et contre-mesures

## Général
Les service internes sont vulnérables à une intrusion dans le réseaux depuis l'extérieur. Pour éviter cela il suffit de mettre un firewall qui n'ouvre que les ports nécessaires aux ip nécessaires.

## SOA Interne
Le SOA Interne est vulnérable au DNS Cache poisoning et DNS Spoofing. Ces deux attaques consistent à rediriger les utilisateurs vers les mauvais serveurs, la première en changeant le cache du serveur DNS et la deuxième en se faisant passer pour le serveur DNS. Pour s'en prévenir on peut mettre en place le DNSSEC et garder la version de bind à jour.

## ERP Web
Comme pour le serveur Web, le serveur ERP Web est vulnérable au Man in the middle. Il faut donc mettre en place HTTPS via un certificat valide.

## Samba (serveur de fichiers)
Il faut définir des restrictions sur l'accès des fichiers en fonction des utilisateurs/départements qui accèdent à la ressource. On peut gérer les droits d'accès dans la configuration de samba grâce au utilisateurs et groupes systèmes.

# Configurations misent en place

## Général
Pour le firewall nous avons choisi ufw. Nous avons ouvert seulement le port 22 pour la connection ssh avec fail2ban pour éviter une intrusion par bruteforce et le port 3306 pour la base de données, il n'accepte que les requêtes de l'ip du serveur web et des services internes.

Commandes pour mettre en place le firewall :
* `sudo ufw allow 22`
* `sudo ufw allow from 188.166.60.206 to any port 3306` 
* `sudo ufw allow from 206.189.57.193 to any port 3306` 
* `sudo ufw enable`

## SOA Interne
Dans le but de se protéger de plusieurs problèmes de sécurité liés au protocole DNS, nous avons mis en place DNSsec ainsi que la désactivation du transfert de zone. <br><br>
**1. Pour empêcher le transfert de zone avec bind, nous avons ajouté la commande suivante dans le fichier named.conf.options**

> `allow-transfer { none; };`

**2. Dans ce même fichier nous allons ajouter ces deux lignes afin d'activer DNSsec.**

> `dnssec-enable yes;`<br>
> `dnssec-validation auto;`

## ERP Web

`a2enmod ssl` et `service apache2 restart`

`openssl req -new -x509 -subj "/C=BE/ST=Brabant-wallon/L=Louvain-La-Neuve/O=Ephec/OU=IT/CN=www.intranet.woodytoys" -days 365 -nodes -out /etc/ssl/certs/intranet.crt -keyout /etc/ssl/private/intranet.key`

On redirige les requêtes http en https et on active le ssl tout en indiquant le chemin des clés et certificats.
```
<VirtualHost *:80>
	Redirect permanent / https://intranet.woodytoys
</VirtualHost>

<VirtualHost *:443>

        ServerAdmin root.l2-2.ephec-ti.be.
        ServerName intranet.woodytoys
        ServerAlias www.intranet.woodytoys
        DocumentRoot /var/www/html
        ErrorLog ${APACHE_LOG_DIR}/error.log

        <Directory "/var/www/html">
               <RequireAny>

                        Require ip 192.168.0.0/24
                        Require ip 192.168.1.0/24
                        Require ip 192.168.2.0/24
                        Require ip 182.168.3.0/24
                        Require ip 192.168.4.0/24

               </RequireAny>
        </Directory>
	SSLEngine on
	SSLCertificateFile /etc/ssl/certs/intranet.crt
	SSLCertificateKeyFile /etc/ssl/private/intranet.key
</VirtualHost>
```

## Samba (serveur de fichiers)
* Ajouter des groupes systèmes (un par département) avec la commande `groupadd <nom>`.
* Ajouter des utilisateurs systèmes avec la commande `useradd -p <mot de passe> <nom>`.
* Atrribuer un groupe aux utilisateurs avec la commande `usermod -aG <nom groupe> <nom utilisateur>`.
* Ajouter les droits d'accès à certains groupes/utilisateurs avec les instructions `read list = ` et `write list =` dans le smb.conf.


# À approfondir
## DNSSec sur le SOA interne
Dans les options du named.conf, rajouter : 
```
dnssec-enable yes;
dnssec-validation yes;
dnssec-lookaside auto;
```
Ensuite, dans le dossier `/etc/bind/keys`, créer les clés de zones `dnssec-keygen -f KSK -a RSASHA256 -b 2048 -n ZONE intranet.woodytoys` et clés `dnssec-keygen -a RSASHA256 -b 2048 -n ZONE intranet.woodytoys`.

Inclure les clés dans le fichier de zone `db.intranet.woodytoys` avec `$INCLUDE "/etc/bind/keys/intranet.woodytoys.ksk.key";
$INCLUDE "/etc/bind/keys/intranet.woodytoys.zsk.key";`.

Signer la zone avec la commande `dnssec-signzone -A -3 23e41d951dc1d750 -N INCREMENT -o intranet.woodytoys -t ../db.intranet.woodytoys`.
Je reçois l'erreur 
```
dnssec-signzone: warning: dns_dnssec_keylistfromrdataset: error reading ./Kintranet.woodytoys.+008+47659.private: file not found
dnssec-signzone: warning: dns_dnssec_keylistfromrdataset: error reading ./Kintranet.woodytoys.+008+19274.private: file not found
DNSKEY is not signed (keys offline or inactive?)
Zone verification failed (failure)
Signatures generated:                        0
Signatures retained:                         0
Signatures dropped:                          0
Signatures successfully verified:            0
Signatures unsuccessfully verified:          0
Signing time in seconds:                 0.008
Signatures per second:                   0.000
Runtime in seconds:                      0.020
```

Sinon la commande est sensé générer un fichier de zone signé et il suffit juste de faire pointer la zone vers le fichier signé dans le `named.conf`.
