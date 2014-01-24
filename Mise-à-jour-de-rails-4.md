### En plus de tout ce qui est dit sur les guides de ruby on rails

1. Il faut déclarer une méthode privée dans chaque modèle quand on veut faire un create ou update, cette méthode doit passer les bon arguments au modèle (regarder le guide strong_attributes de rails et le contrôleur document)
**A cause d'un problème de compatibilité avec cancan (bientôt corrigé d'après les auteurs), la màthode doit être déclarée nomdumodule_nomducontroller_params**
2. Il y a encore beaucoup d'erreur, quasiment toutes viennent du fait de champs inexistants ou mal nommés dans les tables. Le mieux serait d'écrire des test unitaires pour tester les relations de modèles.
3. Il y a une nouvelle task : `rake db:recreate` qui supprime la base de donnée, la crée, fait les migrations et la remplit de quelques données (regarder db/seed.rb)
4. Si rails_admin plante, c'est à cause de liaisons mal faites.