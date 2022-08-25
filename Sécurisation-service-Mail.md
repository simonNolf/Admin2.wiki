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
Pour le SPAM, nous allons utiliser Spamassassin.
Pour le reste, nous allons utiliser SPF, DKIM et DMARK qui permettent de tout faire.

Pour installer Spamassassin, il suffit d'ajouter dans le Dockerfile 
```
RUN apt-get install spamassassin spamc -y
RUN groupadd spamd
RUN useradd -g spamd -s /usr/sbin/nologin -d /var/log/spamassassin -m spamd
COPY spammassassin/spamassassin /etc/default/spamassassin
```
ensuite, démarrer le service 

`service spamassassin start`

* se rendre ensuite dans la configuration de postfix et éditer le fichier `/etc/postfix/master.cf`
> ajouter les lignes suivanes a la fin du fichier
```
spamassassin unix - n n - - pipe user=spamd argv=/usr/bin/spamc -f -e
/usr/sbin/sendmail -oi -f sender{recipient}
```
> redémarrer Postfix
`service postfix restart`

Pour DKIM 
```
RUN apt-get install opendkim opendkim-tools -y
RUN mkdir /etc/opendkim
RUN opendkim-genkey -s dkimkey -d l2-2.ephec-ti.be
RUN chown opendkim:opendkim dkimkey.private
```

## Identification des risques résiduels (non-couverts par des contre-mesures)

