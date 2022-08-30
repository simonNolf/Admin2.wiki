# Postfix
## main.cf
Contient tous les paramètres de Postfix.

```
myhostname = mail.l2-2.ephec-ti.be 
mydomain = l2-2.ephec-ti.be
myorigin = $mydomain
mydestination = $myhostname localhost.$mydomain localhost $mydomain
smtpd_banner = $myhostname ESMTP $mail_name
mynetworks = 192.168.0.0/24 127.0.0.0/8 [::1]/128
smtpd_relay_restrictions = permit_mynetworks, reject
maillog_file=/var/log/postfix.log
```

# À approfondir
## Connection pop et imap au serveur mail
Changer les addresses `@l2-2.ephec-ti.be` en `@mail.l2-2.ephec-ti.be` dans le .muttrc fonctionne.

Maintenant il y a un problème au niveau de l'authentification, dovecot compart le mot de passe en PLAINTEXT de l'utilisateur système avec le mot de passe crypté reçu (`CRYPT(compta) != 'compta', try PLAIN scheme instead`).

## Envoi de mail de l'intérieur vers l'extérieur

Voici le résultat de la commande tcpdump sur les port 25, 110 et 143 en très verbeux
```
root@cd2ac2baedab:/# tcpdump port 25 or port 143 or port 110 -vv
tcpdump: listening on eth0, link-type EN10MB (Ethernet), capture size 262144 bytes
10:19:30.351334 IP (tos 0x0, ttl 64, id 56460, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.58234 > rb-in-f27.1e100.net.smtp: Flags [S], cksum 0xa157 (incorrect -> 0x3549), seq 3591334890, win 64240, options [mss 1460,sackOK,TS val 4080557526 ecr 0,nop,wscale 7], length 0
10:19:31.379467 IP (tos 0x0, ttl 64, id 56461, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.58234 > rb-in-f27.1e100.net.smtp: Flags [S], cksum 0xa157 (incorrect -> 0x3145), seq 3591334890, win 64240, options [mss 1460,sackOK,TS val 4080558554 ecr 0,nop,wscale 7], length 0
10:19:33.395459 IP (tos 0x0, ttl 64, id 56462, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.58234 > rb-in-f27.1e100.net.smtp: Flags [S], cksum 0xa157 (incorrect -> 0x2965), seq 3591334890, win 64240, options [mss 1460,sackOK,TS val 4080560570 ecr 0,nop,wscale 7], length 0
10:19:37.491459 IP (tos 0x0, ttl 64, id 56463, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.58234 > rb-in-f27.1e100.net.smtp: Flags [S], cksum 0xa157 (incorrect -> 0x1965), seq 3591334890, win 64240, options [mss 1460,sackOK,TS val 4080564666 ecr 0,nop,wscale 7], length 0
10:19:45.683471 IP (tos 0x0, ttl 64, id 56464, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.58234 > rb-in-f27.1e100.net.smtp: Flags [S], cksum 0xa157 (incorrect -> 0xf964), seq 3591334890, win 64240, options [mss 1460,sackOK,TS val 4080572858 ecr 0,nop,wscale 7], length 0
10:19:49.389538 IP (tos 0x0, ttl 246, id 49853, offset 0, flags [none], proto TCP (6), length 44)
    clever.census.cyber.casa.49130 > cd2ac2baedab.imap2: Flags [S], cksum 0x7e10 (correct), seq 2928772699, win 14600, options [mss 1460], length 0
10:19:49.389583 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto TCP (6), length 44)
    cd2ac2baedab.imap2 > clever.census.cyber.casa.49130: Flags [S.], cksum 0xebc5 (incorrect -> 0xc2f5), seq 3514771361, ack 2928772700, win 64240, options [mss 1460], length 0
10:19:50.419494 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto TCP (6), length 44)
    cd2ac2baedab.imap2 > clever.census.cyber.casa.49130: Flags [S.], cksum 0xebc5 (incorrect -> 0xc2f5), seq 3514771361, ack 2928772700, win 64240, options [mss 1460], length 0
10:19:52.435478 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto TCP (6), length 44)
    cd2ac2baedab.imap2 > clever.census.cyber.casa.49130: Flags [S.], cksum 0xebc5 (incorrect -> 0xc2f5), seq 3514771361, ack 2928772700, win 64240, options [mss 1460], length 0
10:19:56.691490 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto TCP (6), length 44)
    cd2ac2baedab.imap2 > clever.census.cyber.casa.49130: Flags [S.], cksum 0xebc5 (incorrect -> 0xc2f5), seq 3514771361, ack 2928772700, win 64240, options [mss 1460], length 0
10:20:00.367736 IP (tos 0x0, ttl 64, id 36766, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.35568 > la-in-f27.1e100.net.smtp: Flags [S], cksum 0xd157 (incorrect -> 0x342f), seq 3995113166, win 64240, options [mss 1460,sackOK,TS val 1537137695 ecr 0,nop,wscale 7], length 0
10:20:01.395510 IP (tos 0x0, ttl 64, id 36767, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.35568 > la-in-f27.1e100.net.smtp: Flags [S], cksum 0xd157 (incorrect -> 0x302b), seq 3995113166, win 64240, options [mss 1460,sackOK,TS val 1537138723 ecr 0,nop,wscale 7], length 0
10:20:03.411720 IP (tos 0x0, ttl 64, id 36768, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.35568 > la-in-f27.1e100.net.smtp: Flags [S], cksum 0xd157 (incorrect -> 0x284b), seq 3995113166, win 64240, options [mss 1460,sackOK,TS val 1537140739 ecr 0,nop,wscale 7], length 0
10:20:04.883489 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto TCP (6), length 44)
    cd2ac2baedab.imap2 > clever.census.cyber.casa.49130: Flags [S.], cksum 0xebc5 (incorrect -> 0xc2f5), seq 3514771361, ack 2928772700, win 64240, options [mss 1460], length 0
10:20:07.443492 IP (tos 0x0, ttl 64, id 36769, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.35568 > la-in-f27.1e100.net.smtp: Flags [S], cksum 0xd157 (incorrect -> 0x188b), seq 3995113166, win 64240, options [mss 1460,sackOK,TS val 1537144771 ecr 0,nop,wscale 7], length 0
10:20:15.635479 IP (tos 0x0, ttl 64, id 36770, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.35568 > la-in-f27.1e100.net.smtp: Flags [S], cksum 0xd157 (incorrect -> 0xf88a), seq 3995113166, win 64240, options [mss 1460,sackOK,TS val 1537152963 ecr 0,nop,wscale 7], length 0
10:20:21.011534 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto TCP (6), length 44)
    cd2ac2baedab.imap2 > clever.census.cyber.casa.49130: Flags [S.], cksum 0xebc5 (incorrect -> 0xc2f5), seq 3514771361, ack 2928772700, win 64240, options [mss 1460], length 0
10:20:24.368074 IP (tos 0x0, ttl 64, id 35659, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.50182 > mail-ve1eur030036.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x1d95 (incorrect -> 0x2b0d), seq 2135647083, win 64240, options [mss 1460,sackOK,TS val 4087769630 ecr 0,nop,wscale 7], length 0
10:20:25.395462 IP (tos 0x0, ttl 64, id 35660, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.50182 > mail-ve1eur030036.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x1d95 (incorrect -> 0x270a), seq 2135647083, win 64240, options [mss 1460,sackOK,TS val 4087770657 ecr 0,nop,wscale 7], length 0
10:20:27.411467 IP (tos 0x0, ttl 64, id 35661, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.50182 > mail-ve1eur030036.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x1d95 (incorrect -> 0x1f2a), seq 2135647083, win 64240, options [mss 1460,sackOK,TS val 4087772673 ecr 0,nop,wscale 7], length 0
10:20:31.507460 IP (tos 0x0, ttl 64, id 35662, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.50182 > mail-ve1eur030036.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x1d95 (incorrect -> 0x0f2a), seq 2135647083, win 64240, options [mss 1460,sackOK,TS val 4087776769 ecr 0,nop,wscale 7], length 0
10:20:39.699457 IP (tos 0x0, ttl 64, id 35663, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.50182 > mail-ve1eur030036.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x1d95 (incorrect -> 0xef29), seq 2135647083, win 64240, options [mss 1460,sackOK,TS val 4087784961 ecr 0,nop,wscale 7], length 0
10:20:54.393441 IP (tos 0x0, ttl 64, id 15588, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.51680 > mail-am7eur030202.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x483b (incorrect -> 0xaaf0), seq 1406517824, win 64240, options [mss 1460,sackOK,TS val 1153578304 ecr 0,nop,wscale 7], length 0
10:20:55.411467 IP (tos 0x0, ttl 64, id 15589, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.51680 > mail-am7eur030202.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x483b (incorrect -> 0xa6f6), seq 1406517824, win 64240, options [mss 1460,sackOK,TS val 1153579322 ecr 0,nop,wscale 7], length 0
10:20:57.427469 IP (tos 0x0, ttl 64, id 15590, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.51680 > mail-am7eur030202.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x483b (incorrect -> 0x9f16), seq 1406517824, win 64240, options [mss 1460,sackOK,TS val 1153581338 ecr 0,nop,wscale 7], length 0
10:21:01.459482 IP (tos 0x0, ttl 64, id 15591, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.51680 > mail-am7eur030202.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x483b (incorrect -> 0x8f56), seq 1406517824, win 64240, options [mss 1460,sackOK,TS val 1153585370 ecr 0,nop,wscale 7], length 0
10:21:09.651530 IP (tos 0x0, ttl 64, id 15592, offset 0, flags [DF], proto TCP (6), length 60)
    cd2ac2baedab.51680 > mail-am7eur030202.inbound.protection.outlook.com.smtp: Flags [S], cksum 0x483b (incorrect -> 0x6f56), seq 1406517824, win 64240, options [mss 1460,sackOK,TS val 1153593562 ecr 0,nop,wscale 7], length 0
^C
27 packets captured
27 packets received by filter
0 packets dropped by kernel
```
Il y a bien une connection qui essaie de se faire mais il semble que la checksum est à chaque fois incorrecte.

## DNSSec interne
