Bienvenue dans le wiki de Tim-sans-sommeil!

Je vais vous donner les instructions d'installation avec des captures d'écran.

1. Installer MAMP - C'est le serveur local dont nous allons tous nous servir puisqu'il est facile d'usage.
   Il y a une version Mac et une version Windows disponibles pour télécharger - https://www.mamp.info/en/downloads/

2. Quand MAMP est installé, rendez-vous sur la page d'accueil du serveur et cliquez sur TOOLS et ensuite PHPMYADMIN.
![](https://github.com/JoelTremblay/tim-sans-sommeil/blob/master/images/Capture%20d’écran%2C%20le%202020-09-18%20à%2015.09.51.png)

3. Cliquez ensuite sur l'onglet SQL et copiez-collez ce qui suit et cliquez GO (Vous créez essentiellement l'utilisateur mysql qui est utilisé pour se connecter à la base de données inclue dans le dépôt.)- 
CREATE USER 'admin'@'localhost' IDENTIFIED WITH mysql_native_password AS '';GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' REQUIRE NONE      WITH GRANT OPTION MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0;
![](https://github.com/JoelTremblay/tim-sans-sommeil/blob/master/images/Capture%20d’écran%2C%20le%202020-09-18%20à%2015.10.25.png)

4. Ensuite, clonez le dépôt du projet dans le dossier MAMP -> htdocs -> tim-sans-sommeil (local path) à partir de GitHub Desktop.
![](https://github.com/JoelTremblay/tim-sans-sommeil/blob/master/images/Capture%20d’écran%2C%20le%202020-09-18%20à%2015.21.01.png)

5. Dans votre dossier tim-sans-sommeil local, repérez le fichier wordpress-tim.sql. Retournez dans PHPMYADMIN -> IMPORT -> CHOISIR LE FICHIER.  Allez ensuite sélectionner la base de données wordpress-tim.sql. et cliquez sur GO. Vous remarquerez que la base de données wordpress-tim s'est installée avec toutes les tables requises.
![](https://github.com/JoelTremblay/tim-sans-sommeil/blob/master/images/Capture%20d’écran%2C%20le%202020-09-18%20à%2015.23.32.png)

6. Vous pouvez alors vous rendre sur la page d'accueil du serveur. Cliquez sur MY WEBSITE. Ensuite, sélectionnez tim-sans-sommeil. Vous devriez voir le site wordpress déjà installé et connecté à l'utilisateur WordPress = admin - mot de passe = admin123 
Vous devriez aussi voir que le thème tim-2020 est déjà installé et activé. 
![](https://github.com/JoelTremblay/tim-sans-sommeil/blob/master/images/Capture%20d’écran%2C%20le%202020-09-18%20à%2015.30.46.png)

7. Retournez ensuite dans GitHub Desktop. Il devrait déjà y avoir une branche development. Si vous souhaitez modifier du code, sélectionnez la branche development, **ne touchez pas au code en étant sur la branche master!!!** Créez une branche à partir de la branche development et choisissez development comme base. Restez sur la branche que vous avez créé dans GitHub Desktop. Vous pouvez alors modifier les fichiers sources sans affecter la branche master et development.
![](https://github.com/JoelTremblay/tim-sans-sommeil/blob/master/images/Capture%20d’écran%2C%20le%202020-09-18%20à%2015.35.12.png)

C'est tout!
