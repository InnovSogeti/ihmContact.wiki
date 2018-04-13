# IHM Contact

## Architecture logicielle : 
- PHP
- HTML5
- BootStrap

## Environnement dévelopement :

### Si vous utilisez wamp sous windows 10 : 
Pour démarrer WAMP sous windows, il faut stopper le service windows qui utilise dejà le port 80. Pour ça : utiliser la commande suivante dans une console admin :

prompt> **net stop WAS**

### Utilisation des vhost:
**Interet :** Faire pointer Apache sur plusieurs projet et les exposer avec des alias propre à chaque projet.

**Modop :**
1. Il faut rajouter un virtualhost dans le fichier ...\[apache_repo]\conf\extra\httpd-vhosts.conf

_exemple :_

> <VirtualHost *:80>
>   ServerName localhost
>   ServerAlias appcontact.local
>   DocumentRoot "C:/Users/bheurtau/Documents/Stages/apiContact/ihmContact"
>   <Directory "C:/Users/bheurtau/Documents/Stages/apiContact/ihmContact/">
>     Options +Indexes +Includes +FollowSymLinks +MultiViews
>     AllowOverride All
>     Require local
>   </Directory>
> </VirtualHost>

2. Il faut rajouter le host dans le fichier hosts (c:\Windows\System32\drivers\etc\hosts)

_exemple :_

127.0.0.1       appcontact.local