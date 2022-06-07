# Risque de sécurité
## Attaque DDOS 
Les attaques par déni de services distribué (DDOS) visent à perturber le bon fonctionnement des services d'une organisation afin de rendre ces services indisponibles. Le principe de c'est attaque est d'envoyé un nombre de requêtes afin de surcharger et saturer le service visé. Les attaques DOS vont interrompre un service en particulier tandis que les attaques DDOS vont faire tomber des infrastructures entières. [1]

## Attaque brute force
Le principe d'une attaque brute force est de deviner un nom d'utilisateur, mot de passe, ou clé de chiffrement en essayant un maximum de combinaison possible. La durée de craquage de mot de passe dépend de sa longueurs et de sa complexité. Les algorithmes de brutes forces actuels vont réussir à craquer un mot de passe simple en quelques seconde contre plusieurs années pour un mot de passe long et complexe. [2]

## Malware
Un malware est un logiciel malveillant créé pour endommager ou exploiter un logiciel ou un composant matériel. ce terme est utilisé de manière générique pour les virus, ransomware (logiciel demandant des rançons), logiciels espions (spyware), un cheval de Troie, etc. Les malwares peuvent permettre aux pirates de pénétrer et de se propager dans un système afin de perturber le bon fonctionnement des services et du matériel, voler des données ou rediriger vers certains sites malveillants. [3]

## Man in the Middle
Le principe de l'attaque Man in the Middle est de s'introduire entre deux entités communicantes afin d'intercepter, d'altérer cette communication ou de voler des données. L'attaquant reste parfois passif entre les deux entités communicantes, ce qui lui permet d'écouter la communication et ainsi voler les données ou espionner une organisation. L'attaquant peut également se faire passer pour une des deux entités afin d'altérer ou de rediriger la communication. [4]

# Contres mesures
Afin de se prémunir contre ces différents type d'attaques, il est possible de mettre en place les choses suivantes:
* L'utilisation de mots de passe forts.
* Mettre en place des connexion par clé SSH et modifié les port d'écoute par défaut de SSH.
* Désactiver la possibilité de se connecter avec le login root sur les VPS.
* N'accorder que les permissions indispensables aux utilisateurs.
* Mise en place de FailToBan.
* Mise en place de firewall.
* Mettre à jour les serveurs régulièrement afin de bénéficié des derniers patch de sécurité.
* Chiffrer le transfert de données
* Désactiver les ports inutilisés
* Mettre en place un antivirus

# Contre mesure mise en place


# Sources
* DDoS : définition, spécificités et protection. (n.d.). OVHcloud. [https://www.ovhcloud.com/fr/security/anti-ddos/ddos-definition/#:~:text=Une%20attaque%20par%20déni%20de,la%20concurrence%20ou%20le%20profit.](https://www.ovhcloud.com/fr/security/anti-ddos/ddos-definition/#:~:text=Une%20attaque%20par%20d%C3%A9ni%20de,la%20concurrence%20ou%20le%20profit.) [1]

* Qu'est-ce qu'une attaque par force brute? (n.d.). www.kaspersky.fr. https://www.kaspersky.fr/resource-center/definitions/brute-force-attack [2]

* Belcic, J. R. &. I. (2022, February 14). Qu’est-ce qu’un malware ? Le guide ultime sur les malwares. Qu’est-ce qu’un malware ? Le guide ultime sur les malwares. https://www.avg.com/fr/signal/what-is-malware [3]

* Définition | Attaque man-in-the-middle - Attaque de l’homme du milieu - MITM | Futura Tech. (n.d.). Futura. https://www.futura-sciences.com/tech/definitions/cybersecurite-attaque-man-in-middle-10048/  [4]