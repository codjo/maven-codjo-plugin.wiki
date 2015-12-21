Plugin regroupant les aides au développement AGF dont l'aide contextuelle et la customization IDEA.<br/>

Liste des goals :
* ```codjo:help``` : Fournit une aide contextuelle, à exécuter dans le répertoire d'un projet ou de ses modules.
* ```codjo:idea-customizer``` : règles les paramètres standard de développement du projet courant.
* ```codjo:idea-glue``` : permet de lier des projets dans un même projet IntelliJ.
* ```codjo:switch-to-snapshot``` : ouverture de chantier sur une librairie ou un plugin (bascule en version SNAPSHOT dans le super-pom), à jouer dans le pom parent.
* ```codjo:rollback-snapshot``` : rollback d'une ouverture de chantier sur une librairie ou un plugin (bascule en version SNAPSHOT dans le super-pom), à jouer dans le pom parent.
* ```codjo:switch-to-release``` : remplace toutes les occurences des librairies en snapshot par leur version stabilisée attendue.
* ```codjo:release``` : remplace toutes les occurences des librairies en snapshot par leur version stabilisée attendue, puis génère un fichier ```release.properties``` pour éviter de saisir les versions lors du ```release:perform```.
* ```codjo:update-confluence-before-release``` : met à jour la page confluence du framework pour signaler que la stabilisation du framework est en cours.
* ```codjo:update-confluence-after-release``` : met à jour confluence pour prendre en compte la dernière version du framework (sauf la page du coordinateur).
* ```codjo:send-announcement-to-teams``` : envoye un mail d'annonce à toutes les équipes en début ou fin de stabilisation du framework.
* ```codjo:switch-to-parent-snapshot``` : bascule la version du parent en SNASPHOT.
* ```codjo:switch-to-parent-release``` : bascule la version du parent vers la dernière version stable déployée.
* ```codjo:find-release-version``` : récupère et contrôle la cohérence de la dernière version stable déployée du super-pom.


## Changelog

