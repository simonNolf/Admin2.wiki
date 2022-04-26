## Besoins techniques

### Cahier des Charges
Au niveau du service téléphonique, il faut concevoir un nouveau plan d’adressage en téléphonie IP reprenant les besoins suivant :

1. L’entreprise doit être accessible en VoIP depuis Internet, afin que des clients puissent la contacter. L’adresse de contact est contact@woodytoys.be. Les appels doivent aboutir sur le poste de la secrétaire.

2. Les employés de l’entreprise doivent pouvoir communiquer entre eux, à l’intérieur de l’entreprise, mais également depuis l’extérieur dans le cas des commerciaux qui sont souvent en déplacement. Les communications identifiées sont les suivantes :
   * Les ouvriers : Ils disposent d’un poste de téléphonie IP dans leur atelier et dans le hangar pour joindre les autres départements internes.
   * La secrétaire : Elle dispose d’un softphone, lui permettant de contacter n’importe qui.
   * Le service comptable : Il dispose d’un numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur.
   * Les commerciaux : Réunis dans un même bureau, ils peuvent joindre l’extérieur et tout le monde en interne à l’exception dudirecteur. Ils disposent de smartphones avec lesquels ils peuvent téléphoner en déplacement.
   * La direction : Un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur. Ce numéro ne peut pas être joint directement, les appels devant transiter préalablement par la secrétaire.

3. Les employés doivent pouvoir disposer d’une boîte vocale.

### Elements techniques

* Mise en place d'un serveur VoIP
* Mise en place d'un firewall afin de sécuriser le serveur
* Un plan de numérotation
* Connexion entre différents départements
* Connexion du réseau interne vers Internet et inversément
* Configuration du SOA-externe afin de permettre les connnexions du réseau publique vers certaines lignes internes (Ajout RR SRV dans le fichier de zones)
* Configuration d'un PABX qui permet de relier des lignes interne au réseau publique

## Solutions possibles
### Descriptions des solutions 

<details>
  <summary markdown="span">Asterisk</summary>
  C'est un autocommutateur téléphonique privé (PABX) libre et propriétaire (publié sous double licence GPLv2 ou commerciale6) pour systèmes GNU/Linux. Il permet la messagerie vocale, les files d'attente, les agents d'appels, les musiques d'attente et les mises en garde d'appels, la distribution des appels. Il est possible également d'ajouter l'utilisation des conférences par le biais de l'installation de modules supplémentaires.
</details>

<details>
  <summary markdown="span">Elastix</summary>
  C'est un logiciel d'autocommutateur téléphonique privé (PBX) ou IPBX, basé sur le logiciel libre Asterisk basé sur le logiciel 3CX (en). Il propose une solution globale comprenant une distribution Debian, le logiciel IPBX 3CX et une interface web de gestion.
</details>

<details>
  <summary markdown="span">Mumble</summary>
  C'est un logiciel libre de voix sur IP (VoIP), dont le principal usage est la communication. Mumble fonctionne sur Windows, Mac OS X, GNU/Linux, iOS et Android. Le serveur mumble peut potentiellement fonctionner sur tout système précédemment cité.
</details>

### Comparatif
<table>
<thead>
<tr>
<td><b>Solution </b></td>
<td><b>License</b></td>
<td><b>Protocol</b></td>
<td><b> Chiffrement </b></td>
<td><b> Taille </b></td>
<td><b> Documentation </b></td>
<td><b> Système supporté </b></td>
</tr>
</thead>

<tbody>
<tr>
<td>A. Asterisk PBX</td>
<td> Libre et propriétaire sous GPLv2 </td>
<td> SIP, H.323, IAX, MGCP, XMPP, google talk </td>
<td> TLS, SRTP </td>
<td> La capacité dépend du design du serveur. (augmentable avec rajout de serveurs) </td>
<td> Documentation extrêmement riche  </td>
<td>Linux, BSD, macOs, Solaris</td>


</tr>
<tr>
<td>B. Elastix </td>
<td> GPL (libre jusqu'à 2016, payant aujourd'hui </td>
<td> Sip, IAX, H.323, XMPP </td>
<td> TLS, SRTP </td>
<td> La capacité dépend du design du serveur. (augmentable avec rajout de serveurs) </td>
<td> Moyenne </td>
<td>Linux</td>


</tr>
<tr>
<td>C. Mumble</td>
<td> Logiciel libre </td>
<td> CELT, Speex, Opus </td>
<td> TLS</td>
<td> De particulier à petites et moyennes entreprises. (25-5000 utilisateurs) </td>
<td> Documentation riche  </td>
<td>Windows, Linux, MacOS, BSD</td>


</tbody>
</table>

# Choix, descriptif précis et justification de la solution 
Comme solution nous avons choisis Asterisk : 

 * Logiciel libre donc gratuit. 
 * L'un des logiciels de VOIP le plus utilisés au monde.
 * Extensible par des scripts ou des modules en langage Perl, C, Python, PHP, et Ruby. 
 * Documentation extrêmement riche.
 * Excellente stabilité.


# Éléments de configuration

## Etapes de configuration 

- [ ] Ajout du serveur VOIP dans le réseau externe
- [ ] Installation du logiciel asterisk
- [ ] Création et configuration des fichiers de bases : sip.conf , users.conf ,extensions.conf, voicemail.conf,rtp.conf
- [ ] Attributions d'un identifiant SIP à chaque poste
- [ ] Mise en liens de chaque département pour une communication interne


## Plan d'adressage 

Chaque département est séparé dans des groupes différents, cela nous permettra de gérer les différentes communications plus facilement.

Nous limitererons les appels en fonction des besoins décrits dans le cahier des charges. Par exemple, n'importe qui voudra contacter la direction devra passer par le secrétariat.

Lorsque un utilisateur voudra acceder à sa boite vocale, il devra simplement composer le numéro Sip reprit dans le plan.

<table border="1">
<thead>
<tr>
<th>Département</th>
<th>Type de machine</th>
<th>Numéro SIP</th>
</tr>
</thead>
<tbody>

<tr>
<td>HANGAR ouvrier</td>
<td>FIXE</td>
<td>500</td>
</tr>
<tr>
<td>COMMERCIAUX</td>
<td>smartphone</td>
<td>400</td>
</tr>
<tr>
<td>Les Comptables</td>
<td>FIXE</td>
<td>300</td>
</tr>
<tr>
<td>COMPTABLE 1</td>
<td>FIXE</td>
<td>301</td>
</tr>
<tr>
<td>COMPTABLE 2</td>
<td>FIXE</td>
<td>302</td>
</tr>

<tr>
<td>Directeur</td>
<td>FIXE</td>
<td>110</td>
</tr>
<tr>
<tr>
<td>Secrétaire</td>
<td>PC-SOFTFONE</td>
<td>120</td>
</tr>
<tr>
<td>Boîte-Vocale</td>
<td>-</td>
<td>centaine  + 99</td>
</tr>



</tbody>

</table>

## Sources
- Alternatives to Asterisk - VoIP-Info. (2022). Retrieved 19 April 2022, from [https://www.voip-info.org/asterisk-alternatives/](https://www.voip-info.org/asterisk-alternatives/)
- Home ⋆ Asterisk. (2022). Retrieved 26 April 2022, from [https://www.asterisk.org/](https://www.asterisk.org/)
- Mumble. (2022). Retrieved 26 April 2022, from [https://www.mumble.info/](https://www.mumble.info/)
- Elastix Setup Guide | WhichVoIP. (2022). Retrieved 26 April 2022, from [https://www.whichvoip.com/articles/elastix-setup-guide.htm](https://www.whichvoip.com/articles/elastix-setup-guide.htm)