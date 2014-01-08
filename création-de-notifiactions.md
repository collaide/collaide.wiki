# Organisation du code

## La gestion des notifications sont séparées en deux parties:

1. Dans le dossier observer, qui regroupe tous les observers pour collaide. Plus d'[infos sur les observers](http://api.rubyonrails.org/v3.2.13/classes/ActiveRecord/Observer.html)
2. Dans le dossier notification qui regroupe tous les textes des notifications.

## Une classe dans le dossier notifications hérite de ` NotificationsSystem::AbstractClass `

Ces classes ont deux buts:

1. Permettre la création d'une nouvelle notification. Pour ce faire, nous appelons la méthode: ` perform_later ` de la classe. Cette méthode vient de la classe ` NotificationsSystem::AbstractClass `
2. contenir des méthodes d'instances qui sont appelées pour l'affichage des notifications et qui renvoient un texte 

## Un observer permet d'enregistrer les notifications d'un modèle particulier

Pour enregistrer une nouvelle notification voici le code: 

`MaClasseDeNotification#perform_later(
    :la_méthode_contenant_le_texte_de_la_notification, 
    [les_paramètres_de_la_méthode], 
    <pour qui elle doit être créée>
)` 

le dernier paramètres peut être données de ces manières:

    user: id_d_utilisateur
    users: <tableau d'id de plusieurs utilisateurs>
    user_role: <un type de rôle, par exemple :admin>
    user_roles: <plusieurs types de rôles>

Suivant la valeur du dernier paramètres la notification est crées pour un ou plusieurs utilisateurs. Quand un utilisateur est connecté, et affiche une notification, la méthode correspondant à la notification est appelée automatiquement et les valeurs des paramètres de la méthode sont celles du tableau passé en deuxième argument de la méthode ` perform_later `

**ATTENTION** si dans le deuxième paramètre de la méthode `perform_later` le tableau contient deux valeurs, alors la méthode correspondant à la notification devra elle aussi être déclarée avec deux paramètres.

## Exemple

Consulter les fichiers suivants :

1. observers/document_observer.rb
2. notifications/document_notification.rb
3. model/user_notification
4. views/static_pages/home.html.haml lignes 19-26
5. config/application.rb ligne 66 !!! **Permet d'enregistrer un nouvel observer** !!!

## Note

### Resque
L'enregistrement de notifications dans la bd peut être lourd et demander beaucoup de temps de calcul. C'est pourquoi j'utilise [resque](https://github.com/resque/resque/tree/1-x-stable) qui permet de ne pas bloquer la requête de l'utilisateur et de le faire plus tard. Avec resque, ce qui est important est d'enregistrer des types simples (entier, string, etc), mais si possible, peu de tableau et pas d'objets. C'est pourquoi, dans le deuxième paramètre de la méthode ` perform_later `, il ne faut passer que des type simples. Par exemple, Il faut passer l'id d'un utilisateur et ensuite aller chercher cet utilisateur dans la bd à l'affichage de la notification et non pas passer l'instance de l'utilisateur en paramètre. C'est plus rapide et plus économique.

### Resque-mailer
L'envoi d'email se fait aussi en différé.

Regarder le dépôt github de [resque-mailer](https://github.com/zapnap/resque_mailer) et le fichier `mailers/user_notification_mailer.rb`

### Resque-web
Pour visualiser les tâches effectuées par resque et celle à faire, on peut utiliser [resque-web](https://github.com/resque/resque-web)

### Lancement de resque

Pour lancer resque:

1. une fois [redis](http://redis.io) installé, le lancer
2. exécuter le script collaide/start_workers.sh
3. lancer resque-web (pas obligatoire, mais peut être très utile). Si resque-web affiche une erreur très moche, aller lire en détail l'erreur dans la bd redis. On peut aller le lire depuis le site du serveur resque-web sous l'onglet keys. Il faut un peu chercher, mais on trouve.

Sur le serveur de prod. les points 1 et 2 sont faits, mais pas le 3 pour économiser de la ram.