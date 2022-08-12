Cette page décrit la configuration de l'environnement de développement du projet SymFE.

## Installation de Symfony

Avant d'installer Symfony, il faut d'abord installer le gestionnaire de dépôt Scoop. Scoop est disponible [ici](https://scoop.sh/).  
Après installation de Scoop, lancer l'installation de symfony via la commande suivante : `scoop install symfony-cli`

## Configuration de l'environnement

Environnement de développement intégré (IDE) utilisé : **VSCode**. VSCode est disponible [ici](https://code.visualstudio.com/).  

### Création d'un projet

Pour créer un projet symfony, il suffit de taper la commande suivante :   
`symfony new symfe --webapp`   
Cela utilise le logiciel **composer**, s'il faut le mettre à jour, il faut taper la commande suivante :   
`composer selfupdate`   
Après quelques minutes, le projet est créé.   
Une fois VSCode lancé sur le projet, il est possible de mettre son code sur un dépôt de type Github. 

### Publication sur Github

Cliquer sur l'onglet gestionnaire du code source puis sur Publier Branch.  
![Publier branch](https://github.com/carmodysan/symfe/blob/main/doc/img/001_Publier-branch.jpg)   
Si vous n'êtes pas déjà connecté à Github depuis VSCode, l'IDE va vous demander la connexion. Une fois connecté, il vous proposera de sélectionner un projet **public** ou **private**.   

### Test de bon fonctionnement

Il faut maintenant tester que le projet créé fonctionne correctement. Il faut lancer la commande suivante pour faire démarrer un web serveur :  
`symfony server:start --no-tls`  
Si tout s'est bien passé, le texte suivant s'affiche :   
![OK Web server listening](https://github.com/carmodysan/symfe/blob/main/doc/img/002_Webserver%20listening.jpg)   
Dans le navigateur web, afficher l'URL indiqué et visualiser la page d'accueil de symfony quand il n'y a aucun contrôleur d'enregistré.

### HTTPS

Avoir son serveur web en HTTPS, c'est quand même plus sympa. Symfony a pensé à tout et permet l'installation du HTTPS de manière aisée. La documentation se trouve [ici](https://symfony.com/doc/current/setup/symfony_server.html).  
On coupe le serveur web :   
`symfony server:stop`  
On installe la partie HTTPS (en gros installation d'un certificat auto-signé) :  
`symfony server:ca:install`   
On redémarrre le serveur web :   
`symfony server:start`   

### Heroku

Afin de tester son site _en vrai_, c'est plus intéressant de le déployer sur internet. Heroku est tout indiqué pour ce genre de tâche. La documentation se trouve [ici](https://devcenter.heroku.com/articles/deploying-symfony4). Sur Heroku, il faut créer une nouvelle **app**. Sur l'app nouvellement créée, dans l'onglet Deploy, il faut configurer le déploiement avec Github et mettre l'auto déploiement en route.   
Il faut modifier les variables d'environnement dans Heroku et en ajouter une qui se nomme **APP_ENV** avec la valeur **prod**.
Il faut également modifier la stack d'heroku et passer sur la dernière stack (à l'heure où j'écris ces lignes : Heroku-22).   
Il faut également ajouter le pack apache :   
`composer require symfony/apache-pack`   
Il faut ensuite créé un fichier Procfile à la racine de son projet en ajoutant le texte suivant :    
`web: heroku-php-apache2 public/`   
Normalement, une fois que tout s'est déployer sur Heroku, il est possible d'aller consulter l'URL créé pour l'occasion, ici : [https://symfe.herokuapp.com/](https://symfe.herokuapp.com/).
Comme nous n'avons pas encore mis de contrôleur, une erreur de symfony 404 est censée nous parvenir ! Cela indique que tout fonctionne correctement. La suite dans le prochain chapitre.

## Mise en place de la partie Front

Il faut suivre la procédure indiqué dans l'article [ici](https://symfony.com/doc/current/frontend/encore/installation.html). Puis [celle-ci](https://symfony.com/doc/current/frontend/encore/simple-example.html) pour la mise en place du serveur nodejs de développement.  
Enfin, sur Heroku, il faut penser à ajouter un buildpack (celui de node) avant d'uploader le code sur Github.  
**Bootstrap** : https://symfony.com/doc/current/frontend/encore/bootstrap.html   
Pour faire fonctionner bootstrap >5.x : `npm install @popperjs/core --save-dev`  
* Webpack Encore : `composer require symfony/webpack-encore-bundle`
* Bootstrap : `npm install bootstrap --save-dev`
* Sass Compiler : `npm install sass-loader@^13.0.0 sass --save-dev`