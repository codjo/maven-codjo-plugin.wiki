{excerpt}
Plugin regroupant les aides au développement AGF dont l'aide contextuelle et la customization IDEA.{excerpt}
Liste des goals :
* ```agf:help``` : Fournit une aide contextuelle, à exécuter dans le répertoire d'un projet ou de ses modules.
* ```agf:idea-customizer``` : règles les paramètres standard de développement du projet courant.
* ```agf:idea-glue``` : permet de lier des projets dans un même projet IntelliJ.
* ```agf:switch-to-snapshot``` : ouverture de chantier sur une librairie ou un plugin (bascule en version SNAPSHOT dans le super-pom), à jouer dans le pom parent.
* ```agf:rollback-snapshot``` : rollback d'une ouverture de chantier sur une librairie ou un plugin (bascule en version SNAPSHOT dans le super-pom), à jouer dans le pom parent.
* ```agf:switch-to-release``` : remplace toutes les occurences des librairies en snapshot par leur version stabilisée attendue.
* ```agf:release``` : remplace toutes les occurences des librairies en snapshot par leur version stabilisée attendue, puis génère un fichier ```release.properties``` pour éviter de saisir les versions lors du ```release:perform```.
* ```agf:update-confluence-before-release``` : met à jour la page confluence du framework pour signaler que la stabilisation du framework est en cours.
* ```agf:update-confluence-after-release``` : met à jour confluence pour prendre en compte la dernière version du framework (sauf la page du coordinateur).
* ```agf:send-announcement-to-teams``` : envoye un mail d'annonce à toutes les équipes en début ou fin de stabilisation du framework.
* ```agf:switch-to-parent-snapshot``` : bascule la version du parent en SNASPHOT.
* ```agf:switch-to-parent-release``` : bascule la version du parent vers la dernière version stable déployée.
* ```agf:find-release-version``` : récupère et contrôle la cohérence de la dernière version stable déployée du super-pom.


## Changelog

