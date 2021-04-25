# Fonctionnalités de l'application

## Inscription :
- formulaire simple et rapide à compléter – la photo de profil sera éventuellement ajoutée en éditant celui-ci plus tard
- tous les champs sont vérifiés et un message approprié est affiché dès qu'une erreur ou un caractère non autorisé est détecté
- mot de passe fort avec confirmation qui subira un hash avant insertion dans la base de données.
- vérification de l'unicité du nom d'utilisateur

## Liste :  
Ici, dans l'ordre chronologique, toutes les publications des utilisateurs avec :
- un aperçu du texte
- la photo de profil de l'auteur et son nom que l'on peut cliquer pour accéder au profil (en utilisant le bouton de retour à la liste de ce dernier, on reviendra au niveau de cette publication)
- la date et l'heure au format français
- un bouton pour la visualiser (en utilisant le bouton de retour à la liste de celle-ci, on reviendra à son niveau)
- le nombre de commentaires et de "J'aime" s'il y en a : en cliquant dessus on affiche la publication également, mais la liste concernée est déjà affichée

En cliquant sur le bouton "Liste" du menu, on revient toujours au sommet de cette dernière.


## Publication :
En consultant une publication, on peut voir celle-ci et tous les commentaires la concernant.

Pour la publication, on a :
- la photo de profil de l'auteur et son nom que l'on peut cliquer pour accéder au profil
- la date et l'heure au format français
- l'icône "J'aime" indiquant si c'est déjà le cas ou non : on change l'état pour son contraire à chaque clic
- si elle a été modifiée – en cliquant sur cette mention on verra s'afficher la date et l'heure de la dernière modification
- si l'on est l'auteur, un bouton pour modifier et un pour supprimer – demandant confirmation par la suite
- un petit panneau de boutons pour : commenter, retourner à la liste, voir le profil ou, si l'on est l'auteur, éditer la publication
- le nombre de "J'aime" et de commentaires : s'il y en a, la liste concernée s'affiche et disparait alternativement à chaque clic, et en cliquant les noms on peut consulter le profil puis revenir directement à la publication

Pour chacun des commentaires, on a :
- la photo de profil de l'auteur et son nom que l'on peut cliquer pour accéder au profil
- la date et l'heure au format français
- s'il a été modifié – en cliquant sur cette mention on verra s'afficher la date et l'heure de la dernière modification
- si l'on est l'auteur, un bouton pour modifier et un pour supprimer – demandant confirmation par la suite
Les emojis sont acceptés dans le corps des messages et la rubrique "A propos de moi" du profil.

## Profil :
On y trouve évidemment les informations renseignées par l'utilisateur, avec sa photo de profil ou l'image par défaut, ainsi que la liste de toutes ses publications sous forme d'aperçu.  
Depuis là on peut accéder à la liste des utilisateurs et aller à leur profil en cliquant sur leur nom, ou utiliser une fenêtre de recherche – avec suggestion de correspondances partielles et autocomplétion.
Si l'on venait d'une publication, un bouton apparait pour y retourner directement.
Si l'on consulte son propre profil, on peut l'éditer et accéder aux paramètres.
### Edition :
- on peut ajouter une photo de profil, puis la changer ou l'effacer pour revenir à l'image par défaut, indépendamment du reste du profil
### Paramètres :
- changement du mot de passe
- changement du nom d'utilisateur – celui-ci est immédiatement modifié partout où il peut apparaître
- suppression du compte – toutes les données seront effacées, sauf les commentaires pour lesquels le nom d'utilisateur sera remplacé par "Utilisateur désinscrit"

## Modération :
Lors de la connexion avec un profil "Modérateur", un bouton Admin apparait dans le menu et donne accès à toutes les contributions des utilisateurs depuis la dernière déconnection.  
Pour chaque publication ou commentaire, un bouton permet de modérer ou rétablir : en cas de modération, l'élément concerné n'est pas effacé, mais le contenu n'est plus visible et remplacé par la mention "Contenu masqué suite à modération". Si c'est une publication, elle restera dans la liste mais ne sera plus accessible, sauf pour l'auteur ou le modérateur – le fait que celui-ci ne puisse les effacer ou supprimer un compte est un choix de conception.

## Notifications :
L'utilisateur est notifié en cas de commentaire ou de like sur l'une de ses publications. En cliquant dessus, il est amené directement à cette dernière et la notification disparait de la liste.  
Il l'est également si l'un de ses commentaires ou l'une de ses publications a été modéré : la notification reste présente tant que l'élément n'a pas été effacé ou la modération levée.  

-------------------------------

Bien que s'efforçant d'être assez complète, cette "notice" n'est pas totalement détaillée, par exemple en ce qui concerne l'affichage des boutons et la navigation, réfléchie pour être suffisamment facile et intuitive, mais qu'il est difficile de décrire entièrement ici sans allonger et alourdir encore cette section. 