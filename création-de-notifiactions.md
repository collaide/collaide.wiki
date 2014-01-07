# Organisation du code

## La gestion des notifications sont séparées en deux parties:

1. Dans le dossier observer, qui regroupe tous les observers pour collaide. Plus d'[infos sur les observers](http://api.rubyonrails.org/v3.2.13/classes/ActiveRecord/Observer.html)
2. Dans le dossier notification qui regroupe tous les textes des notifications.

## Une classe dans le dossier notifications hérite de ` NotificationsSystem::AbstractClass `

Ces classes ont deux buts:

1. Permettre la création d'une nouvelle notification. Pour ce faire, nous appelons la méthode: ` perform_later ` de la classe. Cette méthode vient de la classe ` NotificationsSystem::AbstractClass `
2. contenir des méthodes d'instances qui sont appelées pour l'affichage des notifications et qui renvoient un texte 

## Un observer permet d'enregistrer les notifications d'un modèle particulier

Pour enregistrer une nouvelle notification voici le code: `MaClasseDeNotification#perform_later(:la_méthode_contenant_le_texte_de_la_notification, [les_paramètres_de_la_méthode], <pour qui elle doit être créée>)` le dernier paramètres peut être données de ces manières:

    user: id_d_utilisateur
    users: <tableau d'id de plusieurs utilisateurs>
    user_role: <un type de rôle, par exemple :admin>
    user_roles: <plusieurs types de rôles>

Suivant la valeur du dernier paramètres la notification est crées pour un ou plusieurs utilisateurs. Quand un utilisateur est connecté, et affiche une notification, la méthode correspondant à la notification est appelée automatiquement et les valeurs des paramètres de la méthode sont celles du tableau passé en deuxième argument de la méthode ` perform_later `

**ATTENTION** si dans le deuxième paramètre de la méthode `perform_later` le tableau contient deux valeurs, alors la méthode correspondant à la notification devra elle aussi être déclarée avec deux paramètres.

## Exemple

Consulter les fichiers suivants :

1.  