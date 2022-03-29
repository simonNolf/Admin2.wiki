# Besoins Techniques
Il est nécessaire de prévoir un serveur mail.<br>
Ce serveur mail devra être capable de gérer les échanges de mails avec les 3 protocoles suivants: SMTP, POP3, IMAP.<br>
Le MTA s'occupe du transfert de mails entre la machine cliente et le serveur ainsi qu'éventuellement les serveurs eux mêmes.<br>
Le MDA se charge de télécharger les mails depuis le serveur vers la machine cliente.<br>

La société Woodytoys possède deux adresses mail de références.
* L'adresse mail du secrétariat: contact@tl2-2.ephec-ti.be
* L'adresse mail des commerciaux: b2b@tl2-2.ephec-ti.be

En plus de ces deux adresses mail, chaque employé se voit attribuer une adresse mail professionnelle: nom.prenom@woodytoys.be

# Solutions possibles
## SMTP
 * **Postfix :** Il se charge de la livraison de courriers électroniques et a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail. Il est le serveur de courriel par défaut dans plusieurs systèmes de type UNIX, comme Mac OS X, NetBSD3, diverses distributions GNU/Linux, etc. Postfix permet de gérer presque tous les cas d'une utilisation professionnelle. Il permet d'éviter bon nombre de spams sans même devoir scanner les contenus de message.

* **Sendmail :** Sendmail est un serveur de messagerie électronique dont le code source est ouvert. Il se charge de la livraison et de l'envoi de courriers électroniques. Sendmail est très critiqué pour sa lenteur, sa complexité et sa maintenance difficile en comparaison d'autres Mail Transfer Agents (MTA) tels que Postfix. Toutefois, il est longtemps resté le MTA le plus populaire sur Internet.

* **Exim :** Exim, suit le modèle selon lequel a été conçu Sendmail, où un programme unique contrôle toutes les fonctionnalités du MTA. Exim est hautement configurable : il possède des fonctionnalités manquantes dans les autres serveurs de courriel. Il a toujours eu des fonctions substantielles de gestion de la politique de flux des courriers, permettant à l'administrateur de décider qui envoie ou fait passer du courriel à travers le système. Dans la version 4.x, ceci est devenu plus mature avec un système basé sur des ACL qui autorise un contrôle très pointu et flexible. L'intégration d'un cadre pour le filtrage du contenu, apparu dans les versions 4.x, autorise l'intégration plus facile de mesures anti-spam et anti-virus, ce qui rend Exim adapté au respect de diverses politiques de messagerie électronique.

## POP3 et IMAP
* **Dovecot :** Dovecot est un serveur IMAP et POP3 pour les systèmes d'exploitation Unix et dérivés, conçu avec comme premier but la sécurité. Son service IMAP est le plus utilisé dans le monde. Il est simple d'utilisation et rapide à configurer.

## Comparatif

| Solution | Gratuit | OS | Protocole | Avantages | inconvénient | 
|---|---|---|---|---|---|
| Postfix| Oui | Linux <br> MacOS | SMTP |  serveur de messagerie orienté sécurité <br> Bonne documentation <br> configuration simple | Personnalisation difficile |
| Sendmail | Oui | Linux | SMTP | Configuration simple <br> flexible | Faiblement sécurisé |
| Exim | Oui | Linux <br> MacOS <br> Windows | SMTP <br> IMAP <br> POP3 | hautement configurable <br> Performant| Faible documentation <br> Plus difficile à mettre en place |
| Dovecot| Oui | Linux <br> MacOS | IMAP <br> POP3| Utilisé en complément de Postfix <br> Axé sur la sécurité|  |

## Choix technologique
Nous avons choisit d'utiliser Postfix car il permet une forte sécurisation. Grâce à la grande communauté présente et active sur internet, Postix offre une large documentation, ce qui nous aidera lors de l'implémentation.<br>
Postfix ne s'occupant que du protocole SMTP, il nous faut également un service pour s'occuper des protocoles IMAP et POP.<br>
Pour ceux-ci nous avons choisit de travailler avec Dovecot car il complète bien le service Postif. Très populaire, sa sécurité comprend plusieurs protocoles dont SSL.

# Eléments de configuration
* Installation et configuration du serveur mail Postfix (SMTP) et Dovecot (POP3/IMAP)
* Définir un nom de domaine pour le service mail.
* Attribution des adresses mails pour les employés et les différents services.
* Stocker les informations d'accès des utilisateurs dans la base de données (adresses mail, mots de passe cryptés,..).
* Tester l'envoi et la bonne réception d'un mail en local et en externe.
* Chiffrement du mail lors de l'envoi et de sa réception.
*Mettre en place un filtre anti-spam (SpamAssassin).

# Intégration du service
Le serveur mail se trouvera dans la zone DMZ car il doit être accessible de l'extérieur.
 
![Schéma Entreprise](https://github.com/simonNolf/Admin2/blob/main/Schema_entreprise.png)

# Sources
* https://fr.wikipedia.org/wiki/Postfix
* https://doc.ubuntu-fr.org/postfix
* https://fr.wikipedia.org/wiki/Sendmail
* https://www.proofpoint.com/fr/products/email-protection/open-source-email-solution
* https://www.exim.org/
* https://fr.wikipedia.org/wiki/Exim
* https://www.dovecot.org/
* https://fr.wikipedia.org/wiki/Dovecot
* https://techno.firenode.net/article.sh?id=d20190323192829416
