## Identification des risques
* *spam*:  envoi de courrier de manière intempestive afin de saturer la boite mail.
* *Phishing* : envoi de mail avec un lien malveillant afin de recueillir des information sur l'utilisateur.
* *Man in the middle* : récupération et redirection du traffic de la boite mail.
* *spoofing* : usurpation d'identité.
* *DDOS* : surcharge du serveur mail afin de le mettre hors service.

## Contre-mesures contrant les risques identifiés
* utiliser Spamassassin afin d'éliminer les SPAMS.
* chiffrer les serveurs mail avec TLS pour les rendres sécurisés.
* utiliser fail2ban afin d'éviter le DDOS et donc limiter les machines pouvant se connecter.
* mettre à jour régulièrement le service.
* vérifier le reverse DNS
* utiliser SPF(authentifiction mail), DKIM(authentification du nom de domaine) et DMARK(informer les autres domaines de la politique d'authentifications des messages).

## Choix des contre-mesures et justification.

Chiffrement des communications :

Pour chiffrer les communications, TLS a été intégré au projet. TLS (Transport Layer Security) est un protocole de sécurité qui permet la confidentialité des données échangées, l'intégrité des données échangées et l'authentification du serveur

Pour l'intégrer, il faut rajouter ces lignes de code et générer un certificat et une clé SSL

```
#SSL/TLS

smtpd_use_tls = yes

smtpd_tls_auth_only = yes

#offrir tls sans obligation

_smtp_tls_security_level = may _

smtpd_tls_security_level = may

smtpd_tls_cert_file=/etc/ssl/certs/woodymail.pem

smtpd_tls_key_file=/etc/ssl/private/woodymail.pem

smtpd_tls_session_cache_database = btree:/var/lib/postfix/smtpd_scache

smtp_tls_session_cache_database = btree:/var/lib/postfix/smtp_scache

smtpd_tls_session_cache_timeout = 3600s
```

**config TLS** 
ajouter ces lignes la a la fin du fichier `master.cf` de postfix
```
#SSL/TLS
smtpd_use_tls = yes
smtpd_tls_auth_only = yes
#offrir tls sans obligation
smtp_tls_security_level = may 
smtpd_tls_security_level = may
smtpd_tls_cert_file=/etc/ssl/certs/woodymail.pem
smtpd_tls_key_file=/etc/ssl/private/woodymail.pem
smtpd_tls_session_cache_database = btree:/var/lib/postfix/smtpd_scache
smtp_tls_session_cache_database  = btree:/var/lib/postfix/smtp_scache
smtpd_tls_session_cache_timeout = 3600s

smtpd_tls_CApath = /etc/ssl/certs
```

**SPF** : Ajout des RR dans le DNS

@ IN TXT "v=spf1 include:mail.l2-2.ephec-ti.be ip4: -all"

DMARC : Les RR ont été enregistrés dans le DNS.

DKIM : Les RR suivants ont été enregistrés dans le DNS.

dkimkey._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa; " "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA3d5PvPbNq9CWbCpT70Fqxxe58AT/of9PBLPKPfwM6i20FXj48BrDjCpzlkyaErs/aIVCjAuADmCkGUNVedaOVLQE3r2jXBYplwPt0B037o3autKe6+em61weUN0OWqAcsBMgjnjOjjX6gf0F8cj9ZNtmNWzB3Vsb6V0ocSsUQ9dtgmnrJKj16wt5V83QjF2t1WqTVvOD0oLcPx" "PKmLmWaSd05dRTczJ9HY5l15aZQkhEkDAti6aONotKzEyVHZY1+B2Q69Rns+XNNoTb78GjhazXBbNB7cZ4Q/RXzxQpQWXlYSmb2+7D9QziXl6i/gfhQxwGHIKYBdLuH7fKDd4DNQIDAQAB" ) ;

installation de OpenDKIM:

```
apt-get install opendkim opendkim-tools -y
mkdir /etc/opendkim
opendkim-genkey -s dkimkey -d l2-2.ephec-ti.be
chown opendkim:opendkim dkim.private
```

### Installation et configuration de spamassassin:

```
apt-get install spammassassim spamc -y
groupadd spamd
useradd -g spamd -s /usr/sbin/no login -d /var/log/spamassassin -m spamd
```
copier le fichier spammassassin
[lien vers config spam assassin](https://github.com/simonNolf/Admin2/tree/main/DMZ/Mail/spamassassin)

