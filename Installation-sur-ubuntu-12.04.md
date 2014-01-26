Toutes les informations suivantes sont pour l'installation d'un serveur. Au début on est connecté avec le compte root qui a tous les droits

### Créer un compte admin:

    adduser admin
    adduser admin sudo

### Créer un compte pour utiliser ruby:

    adduser prod

### Se connecter avec admin
Mettre à jour les paquets et leur liste et installer qqe paquets de base:

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install curl git-core build-essential zlib1g-dev libssl-dev libreadline6-dev gem libyaml-dev

### Installer postgresql

    sudo apt-get install postgresql
    sudo -i -u postgres

Vérifier l'encodage qui doit être en UTF-8 (nécessite d'être connecté avec l'utilisateur postgres)

    psql -l

Avec l'utilisateur admin:

    sudo vi /etc/postgresql/9.1/main/pg_hba.conf

Remplacer à la ligne 90 ` PEER ` par ` md5 ` et relancer postgres:

    sudo /etc/init.d/postgresql restart