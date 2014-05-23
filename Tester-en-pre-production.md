On peut tester en local avec la même configuration que le serveur de production grâce à [vagrant](http://www.vagrantup.com)

1. installer [vagrant](http://docs.vagrantup.com/v2/getting-started/index.html)
2. être dans le répertoire de base de collaide
2. télécharger la bonne box ` vagrant box add precise_server https://dl.dropboxusercontent.com/u/65867831/package.box`
4. lancer la commande ` vagrant up `
5. une fois le système lancé, visiter la page localhost:3333
6. une fois fini ` vagrant halt `

pour accéder au serveur virtualisé ` vagrant ssh `. La config est la même excepté les mots de passe pour mandrillap et postgres. L'utilisateur qui peut exécuter ruby est prod. Pour se connecter avec prod:

1. depuis la machine virtuelle: `sudo -i -u prod`
2. depuis la machine hôte: `ssh -p prod@localhost`

Le mot de passe pour prod est grimpe. Pour vagrant est vagrant. Les mots de passe pour la bdd et les mails: `/usr/local/env_vars_collaide`

chaque changement dans le répertoire de collaide de la machine hôte est pris en compte dans le répertoire `/vagrant` de la machine virtuelle. Dossier partagé.

Pour configurer, changer la limite de la mémoire, cf répertoire de collaide / Vagrantfile et lancer la commande ` vagrant reload `

Demande-moi pour avoir la base de donnée de la mise en ligne.