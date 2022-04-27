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