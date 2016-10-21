# FILTRER LE TRAFIC VIA LE FIREWALL
## Installer iptables qui permettra de configurer le firewall Linux
`sudo apt-get install iptables`
## Créer son script
`nano /etc/init.d/firewall`
faites un copier coller de ce [lien](https://github.com/jayce-b/wiki/blob/master/firewall) dans votre fichier firewall via nano/vim/emacs

**ATTENTION**_veillez à ne pas vous bloquer les accès si vous travaillez sur une machine distante_

##Démarrer le firewall
`sudo chmod +x /etc/init.d/firewall`
`/etc/init.d/firewall`

chargement de ce script au démarrage de la machine afin d'avoir une protection après un reboot

`sudo update-rc.d firewall defaults`


# Éviter les intrusions avec IDS (Intrusion Detection System) et IPS (Intrusion Prevention System)

`sudo apt-get install portsentry`

`nano /usr/local/psionic/portsentry/portsentry.conf` ou `nano /etc/portsentry/portsentry.conf`

Commentez les lignes `KILL_HOSTS_DENY`

Décommentez la ligne `KILL_ROUTE="/sbin/iptables -I INPUT -s $TARGET$ -j DROP"`

`portsentry –audp`

`portsentry –atcp`

## RK hunter (rootkit et backdoors)

`apt-get install rkhunter`

`nano /etc/default/rkhunter`

REPORT_EMAIL : indiquez un mail pour recevoir des alertes de Rkhunter.

- CRON_DAILY_RUN : mettez « yes » pour une vérification quotidienne de votre machine via un cron.

## Surveiller les logs

`/var/log/auth.log` qui contient toutes les tentatives d’accès au serveur. Il peut être utile de filtrer le contenu, par exemple : cat /var/log/auth.log | grep authentication failure ;

`/var/log/message` et `/var/log/syslog` contient un peu de tout (erreurs, bugs, informations, etc) ;

`/var/log/rkhunter` pour voir les rapports quotidien de Rkhunter. Faites attention aux erreurs trouvées, ce n’est pas bon signe (même si le risque de faux positifs existe ici).

### Logwatch sera également utile

`sudo apt-get install logwatch`
`nano /usr/share/logwatch/default.conf/logwatch.conf`

Spécifiez l’option « MailTo » car logwatch envoie ses résumés de logs par mail.
Il va normalement s’exécuter tous les jours (ls -l /etc/cron.daily/ | grep logwatch pour s’en assurer).

## Tester la sûreté de son serveur avec NMAP

`sudo apt-get nmap`

une fois installé faire un scan le moins discret possible avec cette commande : `nmap -v ip/ounomdelamachine`

_Si vous avez pris des mesures pour bloquer (au mieux) le scan de port, il est conseillé dans un premier temps de les désactiver le temps du scan (car un port ouvert sans que vous le sachiez est une faille), et dans un second temps de jouer avec nmap pour voir si vos règles sont efficaces ou pas (par exemple avec les options -sS, -sN ou -sI, cf le manuel)._


#[Tuto plus complet sur OpenClassRooms](https://openclassrooms.com/courses/securiser-son-serveur-linux)