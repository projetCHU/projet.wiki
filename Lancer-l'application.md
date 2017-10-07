# Prérequis

Avant toute chose, vérifiez que les paquets suivants sont installés sur votre machine en entrant ces commandes dans le terminal \: <br>
`sudo apt-get install php7.0`<br>
`sudo apt-get install php-xml`<br>
`sudo apt-get install git`<br>

# Lancer l'application

Dans un premier temps, ouvrez votre terminal et cloner le repository git à l'endroit de votre choix \: <br>
`git clone git@github.com:projetCHU/projet.git`<br><br>

Déplacez vous dans le dossier du projet \: <br>
`cd projet`<br><br>

Installez toutes les dépendances \: <br>
`php composer.phar update`

Lancez le serveur web \: <br>
`php bin/console server:start`<br><br>

Ouvrez votre navigateur internet et entrez l'URL suivante dans la barre d'URL \: <br>
`http://localhost:8000/`<br><br>

Voilà, vous êtes désormais dans l'application.

