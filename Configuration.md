Cette page décrit la configuration de l'environnement de développement du projet SymFE.

## Installation de Symfony

Avant d'installer Symfony, il faut d'abord installer le gestionnaire de dépôt Scoop. Scoop est disponible [ici](https://scoop.sh/).  
Après installation de Scoop, lancer l'installation de symfony via la commande suivante : `scoop install symfony-cli`

## Configuration de l'IDE

Environnement de développement intégré (IDE) utilisé : **VSCode**. VSCode est disponible [ici](https://code.visualstudio.com/).  

### Création d'un projet

Pour créer un projet symfony, il suffit de taper la commande suivante :   
`symfony new symfe --webapp`  
Après quelques minutes, le projet est créé.   
Une fois VSCode lancé sur le projet, il est possible de mettre son code sur un dépôt de type Github. 

### Publication sur Github

Cliquer sur l'onglet gestionnaire du code source puis sur Publier Branch.  
![Publier branch](https://github.com/carmodysan/symfe/blob/main/doc/img/01_Publier-branch.jpg)   
Si vous n'êtes pas déjà connecté à Github depuis VSCode, l'IDE va vous demander la connexion. Une fois connecté, il vous proposera de sélectionner un projet **public** ou **private**.   

### Test de bon fonctionnement
Il faut maintenant tester que le projet créé fonctionne correctement. Il faut lancer la commande suivante pour faire démarrer un web serveur :  
`symfony server:start --no-tls`  
Si tout s'est bien passé, le texte suivant s'affiche :   
![OK Web server listening](https://github.com/carmodysan/symfe/blob/main/doc/img/002_Webserver%20listening.jpg)   
Dans le navigateur web, afficher l'URL indiqué et visualiser la page d'accueil de symfony quand il n'y a aucun contrôleur d'enregistré.



