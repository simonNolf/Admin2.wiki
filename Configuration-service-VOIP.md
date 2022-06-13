## organisation des fichiers 
Pour la configuration, nous avons décidé de diviser celle-ci en 4 : 
* sip.conf
* users.conf
* extensions.conf
* voicemail.conf

`sip.conf` et `users.conf` peuvent être fusionné en un seul fichier `sip.conf`. Cependant, pour rendre la compréhension plus simple, nous avons choisis de les séparés.
Les informations se trouvant dans `sip.conf`concernent les informations de base par rapport au service VOIP. Le fichier `users.conf` comprend toutes les informations relatives a chaque utilisateur, ainsi que le contexte auquel il doit se référer.
Ce contexte se trouve dans le fichier `extensions.conf` ainsi que tout le plan de numérotation.
Le fichier `voicemail.conf` quand à lui contient les informations sur la configuration ainsi que les boites mail utilisateurs.

### création des utlisateurs
dans `users.conf`

```
[123]                          ; Numéro SIP et Template utilisé
fullname = nom_utilisateur     ; Nom complet de l'utilisateur us
username = nom_utilisateur     ; Nom d'utilisateur
secret=mot_de_passe            ; Mot de passe
mailbox = 123                  ; N° de boîte vocale
context=test                   ; Contexte de lutilisateur
```

dans `extensions.conf`
```
[test]

exten => 123,1,Dial(SIP/${EXTEN},40)
exten => 123,2,Voicemail(${EXTEN}@test_vm)

exten => 123,1,Answer()
exten => 123,2,VoiceMailMain(${CALLERID(num)}@test_vm)

exten => 150,1,Goto(comptabilite-contexte,${EXTEN},1)
exten => 100,1,Goto(commerciaux-contexte,${EXTEN},1)
exten => 250,1,Goto(hangar-contexte,${EXTEN},1)
```
rajouter dans tout les autres contexte
`exten => 123,1,Goto(test,${EXTEN},1)`

dans `voicemail.conf`
```
[test_vm]
123 => code_pin,test
```

`SOA_externe` pour permettre à tout le monde de se connecter au serveur

```
sip	IN	A	176.96.231.177;
_sip._tcp	86400	IN	SRV	10	100	5060	sip
_sip._udp	86400	IN	SRV	10	100	5060	sip
```

## états actuels des configurations
ce qui fonctionne : 
* les appels de tout le monde vers tout le monde
* l'installation d'asterisk
* l'appel d'un utilisateur à sa boite vocale
* la redirection des appels vers la secretaire


ce qui ne fonctionne pas : 

* l'appel vers l'extérieur


