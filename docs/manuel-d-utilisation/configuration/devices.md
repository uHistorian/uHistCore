# Dispositifs

Un dispositif est un appareil électronique qui permet la capture de signaux directement (ex. : 4-20 mA, tension, etc.) ou de se raccorder à des sondes de mesure (ex. : humidité, température, etc.). uHistorian accepte les dispositifs de toutes les marques, par exemple ceux de Yoctopuce ou les capteurs qui publient leurs mesures par MQTT. Veuillez consulter la section sur les dispositifs uHistorian pour plus d'information.

Une fois qu'un dispositif est raccordé à votre réseau sans fil ou câblé, ou directement à la passerelle, il faut l'ajouter dans l'application de configuration afin que la passerelle puisse en acquérir les données.

L'écran suivant donne un aperçu de l'affichage de gestion des dispositifs.

[![Page Dispositifs, avec la liste, un dispositif et une de ses sondes](../../assets/devices/devices-overview.png){ width=700 }](../../assets/devices/devices-overview.png)

Les caractéristiques de la configuration des dispositifs sont :

- Permet d'inscrire les dispositifs dans uHistorian, quelle que soit leur marque.

- 4 types de dispositifs offerts par défaut :

    - MQTT

    - YoctoWifi (sans fil)

    - YoctoEthernet (câblé)

    - YoctoCellular (cellulaire)

- Les sondes doivent être ajoutées selon le type de composants installés dans le dispositif.

!!! info

    Certains dispositifs sont configurés automatiquement lors de leur première connexion, avec leurs sondes et leurs tags. C'est le cas des dispositifs MQTT et des dispositifs dotés d'une identification automatique (ex. : cartes YoctoHub). Un dispositif configuré automatiquement est actif, mais **non approuvé** : il reste à le vérifier, à lui donner une description significative et à l'approuver.

    Pour MQTT, cette configuration automatique demande une interface en mode `autodevice` (page « Interfaces »). `DeviceSections`, sur chaque topic de sa configuration, donne le nombre de sections du topic qui forment le nom du dispositif (1 par défaut). Par exemple, avec `DeviceSections` à 3, le topic `uhist/devices/esp32/temp` donne le dispositif `uhist.devices.esp32`.

    Le tag est créé sans dispositif si le topic n'a pas assez de sections, si le nom de la sonde dépasse 50 caractères ou si le nombre maximal de dispositifs est atteint.

- Il faut donner une description et un identifiant unique au dispositif.

- Il faut confirmer les paramètres de chaque sonde et leur donner un nom (le nom doit être descriptif pour faciliter sa recherche).

## Guide étape par étape

Les fonctions pour la configuration d'un dispositif sont les suivantes.

- [Activer un dispositif](#activer-un-dispositif)

- [Insérer un nouveau dispositif](#inserer-un-nouveau-dispositif)

- [Éditer un dispositif existant](#editer-un-dispositif-existant)

- [Ajouter une sonde à un dispositif existant](#ajouter-une-sonde-a-un-dispositif-existant)

- [Éditer une sonde existante](#editer-une-sonde-existante)

- [Retirer un dispositif existant](#retirer-un-dispositif-existant)

- [Retirer une sonde d'un dispositif existant](#retirer-une-sonde-dun-dispositif-existant)

- [Rechercher un dispositif ou une sonde](#rechercher-un-dispositif-ou-une-sonde)

## Activer un dispositif

Pour activer ou désactiver un dispositif :

1.  Choisir le dispositif dans la liste de gauche ;

2.  Cliquer sur la case **Actif** pour activer (crochet) ou désactiver le dispositif, puis cliquer sur la disquette pour sauvegarder :

![Case Actif et bouton d'enregistrement d'un dispositif](../../assets/devices/device-active.png){ width=700 }

!!! info

    Lorsqu'un dispositif est désactivé, les tags de ses sondes passent en mode « Scan Off » : uHistorian cesse d'en faire la collecte de données et cesse de surveiller si le dispositif est en ligne ou non. Lorsqu'on le réactive, les tags de ses sondes repassent en mode « Scan On ».

## Insérer un nouveau dispositif

1.  Ouvrir l'application de configuration et cliquer sur le bouton **Dispositifs** pour avoir accès à la liste des dispositifs configurés au sein de la passerelle uHistorian ;

2.  Pour ajouter un nouveau dispositif, cliquer sur le bouton « + » situé au bas de l'arborescence des dispositifs :

    ![Bouton d'ajout d'un dispositif, sous la liste](../../assets/devices/device-add-button.png){ width=382 }

3.  La fonction affiche des champs vides dans le panneau de droite pour la configuration du nouveau dispositif ;

4.  Entrer une description significative ;

5.  Entrer l'identifiant du dispositif, unique pour chaque dispositif (ex. : son numéro de série ou son nom réseau) ;

6.  Entrer le fabricant, au besoin ;

7.  Choisir le type de dispositif ;

8.  Dans le champ Adresse IP, entrer l'adresse IP qui a été attribuée au dispositif lors de sa configuration (voir l'utilitaire de configuration du dispositif), s'il en a une ;

9.  Entrer l'adresse MAC, au besoin. Elle peut être saisie avec ou sans séparateurs (`AABBCCDDEEFF`, `AA-BB-CC-DD-EE-FF`) : elle est enregistrée au format `AA:BB:CC:DD:EE:FF` ;

10. Cocher **Actif** pour que les données du dispositif soient recueillies, et **Approuvé** si le dispositif a été vérifié ;

11. Cliquer sur la disquette en haut à droite du panneau pour sauvegarder l'information du nouveau dispositif :

    ![Formulaire d'un nouveau dispositif et bouton d'enregistrement](../../assets/devices/device-save.png){ width=700 }

12. Le nouveau dispositif apparaît dans l'arborescence des dispositifs.

Si une valeur est refusée, le formulaire reste affiché et le problème apparaît en rouge :

![Erreurs affichées en rouge au-dessus du formulaire](../../assets/devices/device-form-error.png){ width=700 }

Les messages possibles sont :

- « Cet identifiant est déjà utilisé. »
- « Adresse IP invalide. »
- « Adresse MAC invalide. » (une adresse MAC compte 12 caractères hexadécimaux, de 0 à 9 et de A à F)

!!! info

    Le bouton « + » est remplacé par le message « Limite de dispositifs atteinte » lorsque le nombre maximal de dispositifs prévu par la licence est atteint.

## Éditer un dispositif existant

1.  Cliquer sur le dispositif à modifier ;

2.  Les paramètres du dispositif apparaissent dans le panneau de droite de l'écran ;

3.  Il est possible de modifier certains paramètres du dispositif sans en affecter le fonctionnement, comme la description. Cependant, d'autres paramètres, comme l'adresse IP ou l'identifiant, ont un impact sur le fonctionnement du dispositif. Il faut valider les changements avant de les sauvegarder. La description des champs d'un dispositif est dans le tableau suivant :

| Champ                     | Description                                                                                                                                  |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Description               | Description du dispositif                                                                                                                    |
| Identifiant du dispositif | Nom unique du dispositif (ex. : numéro de série). Pour un dispositif configuré automatiquement, il sert à le reconnaître : ne pas le modifier. |
| Fabricant                 | Marque du dispositif                                                                                                                         |
| Type de dispositif        | Type de connexion : MQTT, YoctoWifi (sans fil), YoctoEthernet (câblé), YoctoCellular (cellulaire)                                           |
| Adresse IP                | Adresse IP du dispositif                                                                                                                     |
| Adresse MAC               | Adresse matérielle du dispositif                                                                                                             |
| Actif                     | Indicateur d'activation : les données du dispositif sont recueillies et le dispositif est surveillé                                          |
| Approuvé                  | Indicateur qu'un utilisateur a vérifié le dispositif. L'utilisateur et la date d'approbation sont affichés sous le formulaire.                |

Sous le formulaire, on trouve aussi la date de la dernière connexion du dispositif et celle de la dernière alerte envoyée à son sujet.

## Ajouter une sonde à un dispositif existant

1.  Sélectionner le dispositif et cliquer sur le bouton d'ajout de sonde situé à droite sur la ligne du dispositif :

    ![Bouton d'ajout d'une sonde, sur la ligne du dispositif](../../assets/devices/sensor-add-button.png){ width=382 }

2.  Une nouvelle sonde nommée « Nouvelle sonde (*dispositif*, *sonde*) » apparaît sous le dispositif sélectionné ;

3.  Cliquer sur la nouvelle sonde et entrer ses paramètres :

    ![Formulaire d'une sonde](../../assets/devices/sensor-form.png){ width=700 }

    1.  Le nom de la sonde (voir la documentation du dispositif)

    2.  Une description de la sonde

    3.  Le type de sonde

    4.  L'unité de mesure (ex. : °C, %HR, mA)

    5.  Des notes, au besoin

4.  **Lorsque terminé, cliquer sur la disquette en haut à droite du panneau de la sonde pour sauvegarder.**

## Éditer une sonde existante

1.  Cliquer sur le dispositif contenant la sonde à éditer ;

2.  Cliquer sur une sonde sous le dispositif pour en modifier le contenu. Les mêmes commentaires s'appliquent que pour le dispositif. La description des champs d'une sonde est dans le tableau suivant :

| Champ           | Description                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------|
| Nom sonde       | Nom de la sonde. Il doit être unique. On peut le modifier : le tag reste relié à sa sonde.    |
| Description     | Description complète de la sonde                                                              |
| Type sonde      | Type de sonde, choisi dans la liste des types de sondes configurés dans uHistorian           |
| Unité de mesure | Unité de la valeur mesurée                                                                    |
| Notes           | Champ qui permet d'ajouter des notes à la sonde                                               |

!!! info

    Pour une sonde configurée automatiquement par MQTT, le nom de la sonde est le topic, avec des points au lieu des barres obliques (ex. : `station.sht40.temperature`), et son dispositif porte, par défaut, le nom de la première section du topic (ex. : `station`). Vous pouvez renommer la sonde : le tag y reste relié et son historique est conservé.

## Retirer un dispositif existant

1.  Pour retirer un dispositif, le sélectionner et cliquer sur la poubelle du panneau du dispositif ;

    ![Poubelle du panneau du dispositif](../../assets/devices/device-trash.png){ width=700 }

2.  Un message demande de confirmer l'effacement du dispositif ;

3.  Une fois confirmé, le dispositif est retiré et l'affichage est rafraîchi ;

4.  Noter que si le dispositif contient des sondes, elles sont aussi effacées, et les tags qui leur étaient associés sont mis en mode « Scan Off ».

## Retirer une sonde d'un dispositif existant

1.  Pour retirer une sonde, la sélectionner et cliquer sur la poubelle du panneau de la sonde ;

    ![Poubelle du panneau de la sonde](../../assets/devices/sensor-trash.png){ width=700 }

2.  Un message demande de confirmer l'effacement de la sonde ;

3.  Une fois confirmé, la sonde est retirée et l'affichage est rafraîchi ;

4.  Noter que si un tag est associé à cette sonde, il est mis en mode « Scan Off » et n'est plus relié à la sonde.

!!! info

    Pour un dispositif MQTT, une sonde retirée n'est pas recréée automatiquement tant que son tag reste en mode « Scan Off ». Si on remet le tag en mode « Scan On », la sonde est recréée au prochain message reçu.

## Rechercher un dispositif ou une sonde

1.  Entrer dans la boîte de recherche le dispositif ou la sonde à trouver dans la liste. La valeur de recherche peut être seulement une partie de la description du dispositif ou de la sonde :

    ![Recherche d'un dispositif ou d'une sonde](../../assets/devices/device-search.png){ width=382 }

2.  Le dispositif ou la sonde est automatiquement sélectionné, et ses propriétés sont affichées à l'écran.

3.  Si rien n'est trouvé, rien n'est sélectionné.

4.  S'il y a plusieurs dispositifs ou sondes qui correspondent à la recherche, le premier de la liste est sélectionné et les autres sont affichés en rouge.

5.  Cliquer sur le bouton **X** pour effacer la recherche.
