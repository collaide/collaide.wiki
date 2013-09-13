J'ai créé trois méthodes pour faciliter l'insertion des meta keywords et description ainsi que pour donner un titre à la page.

Par défaut, le titre sera la valeur de app_name:, les mots-clés la valeure de default_key_words: et la description de default_meta_description:

Pour chaque page, les trois méthodes iront vérifier si il n'y a pas une valeur (yml) qui a pour nom 'module.controller.action.title_page' 'controller.action.title_page' 'controller.title_page' 'module.title_page' 'module.controller.title_page'

Si plusieurs valeurs sont trouvées, elles seront ajoutés à la suite suivant leur niveau d'imbrication (le plus haut en premier).

Pour encore ajouter des valeurs, on peut utiliser content_for (dans la vue ou le contrôleur). la valeur de content_for sera ajoutée tout à la fin.

exemple:

la page index de document/documents est appelée:
le fichier yml est comme suit:
`
document:

  documents:

  title_page: Documents scolaires

  index:

     title_page: Tous
` 

dans Document::DocumentsController#index:

...
 
content_for(:title, "page #{params[page]}") unless params...

...

Au final, le titre sera: collaide - Documents scolaires - Tous et si la page 2 ou plus est séléctionnée :
collaide - Document scolaires - Tous - page 2

# Pigé ?