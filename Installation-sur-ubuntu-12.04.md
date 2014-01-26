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

Se connecter avec postgres et créer un nouveau rôle:
    
    sudo -i -u postgres
    postgres@vps45540:~$ createuser -P <rôle>
    Shall the new role be a superuser? (y/n) n
    Shall the new role be allowed to create databases? (y/n) y
    Shall the new role be allowed to create more new roles? (y/n) y

créer une nouvelle base de donnée: 

    createdb -O <rôle> -E UTF8 <base = rôle>

Tester:
    psql -U <rôle>

### Installer rvm

Tout ce passe avec l'utilisateur prod

    \curl -sSL https://get.rvm.io | bash
    source /home/prod/.rvm/scripts/rvm

Avec admin: 

    sudo ln -sf /proc/self/fd /dev/fd
    sudo adduser prod sudo
L'ajout de prod aux sudoers et momentané. Il permet à RVM de faire un `apt-get update`

Avec prod:

    rvm install 2.1.0
    rvm user --default ruby

Avec admin pour enlever prod des sudoers:

    sudo deluser prod sudo

### Installation de passenger

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 561F9B9CAC40B2F7
    sudo apt-get install apt-transport-https ca-certificates
    sudo vi /etc/apt/sources.list.d/passenger.list
    sudo chown root: /etc/apt/sources.list.d/passenger.list
    sudo chmod 600 /etc/apt/sources.list.d/passenger.list
    sudo apt-get update
    sudo apt-get install libapache2-mod-passenger

### Déploiment de rails

Avec admin:

    sudo mkdir /www
    sudo chmod 755 /www
    sudo chown prod:prod /www

Configurer 
    
    sudo cp default default.bak
    sudo echo
    sudo vi /etc/apache2/sites-available/default

Avec prod:

    cd /www
    