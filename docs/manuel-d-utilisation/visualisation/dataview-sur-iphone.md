# Dataview sur iPhone

Dataview sur iOS (iPhone) vous permet de visualiser vos données et d'en tirer toute la valeur.  L'application fonctionne partout où on peut se connecter à Internet ou à votre réseau local d'entreprise et permet de visualiser un tag à la fois pour une période de 2 heures, 8 heures, 24 heures et 72 heures;

## Guide étape par étape

Les fonctions de l'application sont les suivantes:

## Installation à partir du App Store

La première étape dans l'utilisation de Dataview sur votre iPhone est l'installation à partir du App Store d'Apple.

1.  Cliquer l'icône App Store sur votre iPhone, cliquer sur le mode Rechercher et taper "simplicollect dataview" pour trouver l'application:

    ![Capture d’écran](../../assets/dataview-sur-iphone/image-20220526-191203.png){ width=102 }

2.  Cliquer sur le bouton Installer afin de charger et installer l'application:

3.  Lorsque l'installation est terminée, cliquer sur le bouton Démarrer pour exécuter l'application:

## Paramètres de connexion

La première fois que vous actionner l'application, il faut remplir les champs qui vous permettront de configurer l’application.

![Écran de connexion](../../assets/dataview-sur-iphone/connexion.png){ width=250 }

1.  Entrez l'adresse url de la passerelle uHistorian dans le champ Passerelle.  Cette adresse vous sera donnée par l'administrateur uHistorian et commence par `https://`;

    ![Capture d’écran](../../assets/dataview-sur-iphone/image-20220526-191708.png){ width=1237 }

2.  Entrez le numéro du port d'accès de données de la passerelle : `443`, sauf si l'administrateur uHistorian vous en donne un autre. Ce n'est pas le port du site web (`8443`);

3.  Dans le champ suivant, entrez votre code d'utilisateur qui vous a été attribué par l'administrateur uHistorian;

4.  Finalement, entrez votre mot de passe qui vous a également été attribué par l'administrateur uHistorian;

5.  Lorsque tous les champs sont entrés, vous êtes prêt à vous connecter:

    ![Écran de connexion rempli avec des exemples](../../assets/dataview-sur-iphone/connexion-remplie.png){ width=250 }

6.  cliquez sur le bouton **Connecter** et l'application établira la connexion à la passerelle (délais de 2 à 10 secondes);

7.  Un message de bienvenue apparait en dessous du bouton **Connecter** et vous dirigera vers l'affichage principal de l'application;

8.  Un message d'erreur peut également apparaitre sur l'affichage de connexion.  Dans ce cas, lire attentivement le message et suivre les instructions.  Dans la plupart des cas, une erreur s'est glissée dans les paramètres de connexion.  Corrigez l'erreur et cliquez de nouveau sur le bouton **Connecter**.  Si l'erreur persiste, faite à appel à votre administrateur uHistorian.

!!! info

    Tous les paramètres de connexion sont sauvegardés sur votre iPhone et vous n'aurez pas besoin de les entrer de nouveau la prochaine fois que vous exécutez l'application.

### « La passerelle uHistorian ne répond pas »

Vérifier dans l'ordre :

1.  Le port : `443` pour l'application. Le port `8443` est celui du site web et ne fonctionne pas ici ;

2.  L'adresse de la passerelle : elle commence par `https://` et c'est un nom ou une adresse inscrits dans le certificat du serveur ;

3.  Le certificat : il doit être installé sur l'iPhone et la confiance totale doit être activée. Voir [Certificat du site web](../maintenance/certificat-du-site-web.md#installer-le-certificat-sur-un-iphone) ;

4.  Le réseau : ouvrir le site uHistorian dans Safari sur l'iPhone. S'il ne s'ouvre pas, l'iPhone n'atteint pas le serveur. Vérifier le Wi-Fi, ou essayer l'adresse IP du serveur au lieu de son nom.

## Navigation

Après que l'application est installée, on peut la démarrer et se connecter à la passerelle uHistorian.

1.  L'application s'ouvre sur la liste des groupes de tags qui ont été configurés dans la base de données uHistorian ([Groupes de Tags](../configuration/groupes-de-tags.md)) (1);

    ![Écran principal : groupes de tags (1) et liste des tags (2)](../../assets/dataview-sur-iphone/ecran-principal.png){ width=250 }

2.  On peut faire défiler la liste en déplaçant son doigt sur la liste de haut en bas ou de bas en haut;

3.  Choisir un groupe de tags. Ses tags apparaissent dans la liste du bas (2);

4.  Chaque tag section montre:

    1.  Le nom du tag;

    2.  Sa valeur actuelle;

    3.  L'horodate de la dernière lecture;

5.  Cliquer sur un tag dans la liste et cliquer sur le bouton Graphique pour afficher le graphique horaire du tag:

    ![Tag choisi (1) et bouton Graphique (2)](../../assets/dataview-sur-iphone/bouton-graphique.png){ width=250 }

6.  L'écran avec les données du tag apparait et montre la courbe pour les 2 dernières heures:

    ![Capture d’écran](../../assets/dataview-sur-iphone/image2018-5-30-20-17-51.webp){ width=108 }

7.  L'écran montre plusieurs informations:

    - \(1\) le nom du tag

    - \(2\) la valeur actuelle

    - \(3\) un indicateur qui montre si le tag est hors limite (voir configuration des limites dans la section Tag de SC-Config à ce lien)

    - \(4\) le graphique des valeurs du tag

    - \(5\) sélecteur de fourchette de temps pour 2 heures, 8 heures, 24 heures et 72 heures

    - \(6\) un bouton pour rafraichir les données de l'écran

8.  Cliquer sur la flèche en haut à gauche pour revenir à l'écran principal;

9.  Cliquer sur le bouton Propriétés du tag afin de visualiser les différentes propriétés du tag sélectionné:

    ![Tag choisi (1) et bouton Propriétés (2)](../../assets/dataview-sur-iphone/bouton-proprietes.png){ width=250 }

10. L'affichage qui apparait montre tous les paramètres du tag:

    ![Capture d’écran](../../assets/dataview-sur-iphone/image2018-5-30-20-24-49.webp){ width=250 }

11. Cliquer sur la flèche en haut à gauche pour revenir à l'écran principal;

12. Cliquer sur le bouton de Sortir pour quitter l'application:

    ![Bouton Sortir](../../assets/dataview-sur-iphone/bouton-sortir.png){ width=250 }

13. On est de retour à l'écran d'accueil:

    ![Écran de connexion rempli avec des exemples](../../assets/dataview-sur-iphone/connexion-remplie.png){ width=250 }
