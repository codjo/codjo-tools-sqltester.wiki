{excerpt}Outil permettant de vérifier la cohérence du fichier ```livraison-sql.txt```.{excerpt}

### Fonctionnement
Pour pouvoir exécuter certains contrôles, cet outil se connecte sur la base de développement en utilisant le paramétrage présent dans le fichier ```database.properties``` généré dans le module sql du projet à tester (my_project\my_project-sql\target\test-classes\database.properties).

### Contrôles
* Sybase
**** Contrôle que les scripts spécifiés dans le fichier sont bien présents dans l'arborescence
**** Contrôle que le fichier ```grant.sql``` ne contient pas de "grant all" ni de "grant to public"
**** Contrôle que si le fichier contient des scripts de tables, de vues ou de procédures, le fichier ```grant.sql``` contient au moins un grant sur ces objets
**** Contrôle que si le fichier contient des scripts de drop de tables, de vues ou de procédures, le fichier ```grant.sql``` ne contient plus de grant sur ces objets
**** Contrôle que si le fichier contient des scripts de tables, il existe au moins un index sur ces objets
**** Contrôle que si le fichier contient des scripts de tables avec une colonne identity, il existe un script de gap associé
**** Contrôle que si le fichier contient des alters de tables, les objets dépendants sont bien relivrés
**** Exécution des scripts contenus dans le fichier

* MySQL
**** Contrôle que les scripts spécifiés dans le fichier sont bien présents dans l'arborescence
**** Contrôle que le fichier ```grant.sql``` ne contient pas de "grant all" ni de "grant to public"
**** Contrôle que si le fichier contient des scripts de tables, de vues ou de procédures, le fichier ```grant.sql``` contient au moins un grant sur ces objets
**** Contrôle que si le fichier contient des scripts de drop de tables, de vues ou de procédures, le fichier ```grant.sql``` ne contient plus de grant sur ces objets
**** Contrôle que si le fichier contient des scripts de tables, il existe au moins un index sur ces objets
**** Exécution des scripts contenus dans le fichier

* Oracle
**** Contrôle que les scripts spécifiés dans le fichier sont bien présents dans l'arborescence
**** Contrôle que le fichier ```grant.sql``` ne contient pas de "grant all" ni de "grant to public"
**** Contrôle que si le fichier contient des scripts de tables, de vues ou de procédures, le fichier ```grant.sql``` contient au moins un grant sur ces objets
**** Contrôle que si le fichier contient des scripts de drop de tables, de vues ou de procédures, le fichier ```grant.sql``` ne contient plus de grant sur ces objets
**** Contrôle que si le fichier contient des scripts de tables, il existe au moins un index sur ces objets
**** Exécution des scripts contenus dans le fichier

### Lancement
Cet outil peut être lancé :
* via IntelliJ en faisant un clique droit sur le fichier ```livraison-sql.txt``` puis en sélectionnant le menu Tools/Check SQL

![Alt attribute text Here](wiki/attachments/IntelliJtest.PNG) 

* via DOS en tapant la commande suivante : sqltester <chemin complet du fichier ```livraison-sql.txt```>

![Alt attribute text Here](wiki/attachments/Dostest.PNG) 

## Changelog

{blog-posts:labels=codjo-sqltester|content=titles|}