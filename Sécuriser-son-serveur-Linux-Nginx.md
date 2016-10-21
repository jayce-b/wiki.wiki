# FILTRER LE TRAFIC VIA LE FIREWALL
## Installer iptables qui permettra de configurer le firewall Linux
`sudo apt-get install iptables`
## Créer son script
`nano /etc/init.d/firewall`
faites un copier coller de ce [lien](https://github.com/jayce-b/wiki/blob/master/firewall) dans votre fichier firewall via nano/vim/emacs

**ATTENTION**_veillez à ne pas vous bloquer les accès si vous travaillez sur une machine distante_

##Démarrer le firewall
`chmod +x /etc/init.d/firewall`
`/etc/init.d/firewall`

chargement de ce script au démarrage de la machine afin d'avoir une protection après un reboot

`update-rc.d firewall defaults`


