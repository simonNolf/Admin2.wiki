## Besoins techniques
### Cahier des charges
Au niveau du service téléphonique, il nous faudra concevoir un nouveau plan d’adressage en téléphonie IP reprenant les besoins suivant :
1. L’entreprise doit être accessible en VoIP depuis Internet, afin que des clients puissent la contacter. L’adresse de contact est contact@woodytoys.be. Les appels doivent aboutir sur le poste de la secrétaire.
2. Les employés de l’entreprise doivent pouvoir communiquer entre eux, à l’intérieur de l’entreprise, mais également depuis l’extérieur dans le cas des commerciaux qui sont souvent en déplacement. Les communications identifiées sont les suivantes :
   * Les ouvriers : Ils disposent d’un poste de téléphonie IP dans leur atelier et dans le hangar pour joindre les autres départements internes.
   * La secrétaire : Elle dispose d’un PC sur lequel se trouve un softphone, lui permettant de contacter n’importe qui.
   * Le service comptable : Réparti dans deux bureaux, il dispose d’un numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur.
   * Les commerciaux : Réunis dans un même bureau, ils peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur. Ils disposent de smartphones avec lesquels ils peuvent téléphoner en déplacement.
   * La direction : Un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur. Ce numéro ne peut pas être joint directement, les appels devant transiter préalablement par la secrétaire.
3. Les employés doivent pouvoir disposer d’une boîte vocale.

### Éléments à mettre en place
* Un serveur VoIP
* Un plan de numérotation
* La connexion entre les différents départements
* La connexion entre le réseau interne et Internet
* Un firewall pour sécuriser le serveur

## Identification et comparaison des solutions possibles
* Asterisk
  
 Logiciel libre, il a de nombreuses fonctionnalités comme la messagerie vocale, les files d'attentes, les musiques d'attente ou encore la distribution des appels. Il est le logiciel IPBX libre le plus populaire [[3](https://github.com/simonNolf/Admin2/wiki/Analyse-service-VOIP#bibliographie)] et contient donc un grand nombre de documentation de source variée (officiel, forum, site, vidéo)[[9](https://github.com/simonNolf/Admin2/wiki/Analyse-service-VOIP#bibliographie)]. Asterisk est aussi à l'origine de nombreux fork comme FreePBX, Elastix et Issabel.

* Elastix/3cx

Basé sur Astérisk à ses débuts, il a su se démarquer en ajoutant des fonctionnalités notament en terme de drivers pour la compatibilité hardware. Il a 2 versions, Elastix 2.5 sous license GPL et Elastix 5.0 sous license propriétaire développée par 3cx.[[6](https://github.com/simonNolf/Admin2/wiki/Analyse-service-VOIP#bibliographie)][[7](https://github.com/simonNolf/Admin2/wiki/Analyse-service-VOIP#bibliographie)]

* SipXecs

Un des principaux compétiteurs de Astérisk également sous license libre. Développé par SIPfoundry. Il est fait pour tourner sur CentOS, RHEL ou des solutions cloud.[[1](https://github.com/simonNolf/Admin2/wiki/Analyse-service-VOIP#bibliographie)]

| Solution  | License | Documentation | Popularité | Flexibilité | Systèmes supportés |
|-----------|---------|---------------|------------|-------------|--------------------|
| Astérisk  | GPL     | Élevée        | Élevée     | Élevée      | Linux |
| Elastix   | GPL(v2.5) et Propiétaire(v5) | Élevée        | Élevée     | Élevée      | Linux |
| SipXecs   | GPL     | Moyenne       | Faible [[2](https://github.com/simonNolf/Admin2/wiki/Analyse-service-VOIP#bibliographie)] | Moyenne     | CentOS, RHEL et cloud |

## Solution choisie
La solution choisie est Asterisk. Étant open source et collaboratif [[4](https://github.com/simonNolf/Admin2/wiki/Analyse-service-VOIP#bibliographie)], de nombreuses fonctionnalités ont été ajoutées au fur et à mesure des années. Il comprend donc toute les fonctionnalitées demandées par notre client. D'ailleurs si un jour l'entreprise aurait besoin d'une nouvelle fonctionnalité il y aura de grandes chances qu'elles soient disponible avec Asterisk. Le logiciel est totalement gratuit et très flexible. Asterisk bénéficie aussi d'une grande documentation et d'une communauté relativement active.[[5](https://github.com/simonNolf/Admin2/wiki/Analyse-service-VOIP#bibliographie)]

## Étapes de configuration

* [ ] Installer d'Asterisk
* [ ] Configurer les fichiers sip.conf, extensions.conf, voicemail.conf
* [ ] Créer les postes utilisateurs
* [ ] Mettre en place les liaisons entre les départements
* [ ] Rendre accéssible le service pour l'extérieur

## Plan de numérotation
| Département | Numéros |
|-------------|---------|
| Atelier     | 549-599 |
| Hangar      | 500-549 |
| secrétaire  | 400-499 |
| Comptables  | 300     |
| Comptable 1 | 301-349 |
| Comptable 2 | 349-399 |
| Commerciaux | 200-299 |
| Directeur   | 100-199 |

## Schéma réseaux

https://github.com/simonNolf/Admin2/wiki/Sch%C3%A9ma-entreprise

## Bibliographie
* Comparaison de différents logiciels VOIP : https://www.voipreview.org/business-voip/best-open-source-pbx-software [1]
* Github SIPfoundry/sipxecs : https://github.com/SIPfoundry/sipxecs [2]
* Github Asterisk : https://github.com/asterisk/asterisk [3]
* Pull request Asterisk : https://gerrit.asterisk.org/q/status:open+-is:wip [4]
* Wikipedia Asterisk : https://fr.wikipedia.org/wiki/Asterisk_(logiciel) [5]
* Wikipedia 3CX : https://en.wikipedia.org/wiki/3CX [6]
* Wikipedia Elastix : https://en.wikipedia.org/wiki/Elastix [7]
* Wikipedia SipXecs : https://en.wikipedia.org/wiki/SipXecs [8]
* Recherche configuration Asterisk : https://duckduckgo.com/?q=asterisk+ipbx+configure&t=newext&atb=v318-1&ia=web [9]