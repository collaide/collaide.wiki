# Organisation du code

## La gestion des notifications sont séparées en deux parties:

1. Dans le dossier observer, qui regroupe tous les observers pour collaide. Plus d'[infos sur les observers](http://api.rubyonrails.org/v3.2.13/classes/ActiveRecord/Observer.html)
2. Dans le dossier notification qui regroupe tous les textes des notifications.

## Une classe dans le dossier notifications hérite de ` NotificationsSystem::AbstractClass `

Ces classes ont deux buts:

1. Permettre la création d'une nouvelle notification. Pour ce faire, nous appelons la méthode: ` perform_later ` de la classe. Cette méthode vient de la classe ` NotificationsSystem::AbstractClass `
2. contenir des méthodes d'instances qui sont appelées pour l'affichage des notifications et qui renvoient un texte 

## Un observer permet d'enregistrer les notifications d'un modèle particulier

Pour enregistrer une nouvelle notification voici le code: `MaClasseDeNotification#perform_later(:la_méthode_contenant_le_texte_de_la_notification, [les_paramètres_de_la_méthode], pour qui elle doit être créée)`