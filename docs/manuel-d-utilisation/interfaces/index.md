# Interfaces

Une interface reçoit des données d'une source extérieure, ou en transmet, et tourne en continu sur le serveur uHistorian. Les interfaces disponibles sont :

| Interface | Rôle |
|---|---|
| [MQTT](mqtt/index.md) | Reçoit les mesures publiées sur un broker MQTT, par exemple par des appareils IoT |
| [MQTT - EcoFlow](mqtt/mqtt-ecoflow.md) | Reçoit les données de batteries EcoFlow |
| [OPC-UA](opc-ua/index.md) | Présente la norme OPC UA et la différence entre le client et le serveur |
| [OPC-UA - Client](opc-ua/opc-ua-client.md) | Lit les valeurs d'un serveur OPC UA, par exemple un automate programmable |
| [OPC-UA - Serveur](opc-ua/opc-ua-serveur.md) | Publie les tags de uHistorian vers des clients OPC UA |
| [OpenWeather](openweather.md) | Lit les conditions météo d'un ou de plusieurs emplacements |

Toutes se configurent de la même façon, dans la page **Interfaces** du site. Cette page du manuel décrit ce qui leur est commun ; les réglages propres à chacune sont dans sa page.

!!! info

    Le programme de chaque interface est installé sur le serveur uHistorian par le support technique. Ensuite, tout se fait dans la page **Interfaces**.

Les sections de cette page sont les suivantes :

- [La liste des interfaces](#la-liste-des-interfaces)

- [Ajouter une instance](#ajouter-une-instance)

    - [Les champs](#les-champs)

- [La configuration (JSON)](#la-configuration-json)

- [Mot de passe](#mot-de-passe)

- [Service](#service)

- [Modifier une instance](#modifier-une-instance)

- [Supprimer une instance](#supprimer-une-instance)

- [Suivre une interface](#suivre-une-interface)

## La liste des interfaces

Cliquer sur **Interfaces** dans le menu principal. Il faut avoir accès à la configuration.

Chaque ligne est une **instance** : une connexion, avec sa configuration, son mot de passe et son propre service sur le serveur. On peut avoir plusieurs instances d'un même type, par exemple une par serveur OPC UA à lire.

[![Liste des instances dans la page Interfaces](../../assets/interfaces/commun/interfaces-liste.png){ width=1000 }](../../assets/interfaces/commun/interfaces-liste.png)

| Colonne | Signification |
|---|---|
| Nom | Nom de l'instance. Cliquer dessus pour la modifier |
| Source | Type d'interface : `MQTT`, `OPCUA` ou `OpenWeather` |
| Mode | Façon de fonctionner, selon le type |
| Adresse | Broker, serveur OPC UA ou emplacements météo |
| Service | Nom du service, son état (« en marche », « arrêté », « en échec ») et s'il démarre avec le serveur (« démarrage auto ») |
| Active | Oui ou Non |
| Mot de passe | « défini », « non défini » ou « aucun (anonyme) ». Le mot de passe lui-même n'est jamais affiché dans la liste |

## Ajouter une instance

1.  Cliquer sur le bouton **Ajouter**, sous la liste ;

2.  Remplir les champs, la configuration et, au besoin, le mot de passe (voir les sections suivantes) ;

3.  Cliquer sur le bouton **Enregistrer**. S'il y a une erreur, rien n'est enregistré et le problème est expliqué en rouge ;

4.  Rouvrir l'instance dans la liste et, dans le panneau **Service**, cliquer sur **Activer et démarrer**.

[![Formulaire d'une nouvelle interface](../../assets/interfaces/commun/interface-nouvelle.png){ width=1000 }](../../assets/interfaces/commun/interface-nouvelle.png)

### Les champs

| Champ | Description |
|---|---|
| Nom de l'instance | Nom unique, par exemple `MQTT_Chalet` : lettres sans accent, chiffres, `_` et `.` (pas en premier). Un nom créé avant cette règle peut être gardé tel quel |
| Source de données | Type d'interface (voir [Sources de données](../configuration/sources-de-donnees.md)). Le choix fait apparaître les modes possibles et l'aide de la configuration |
| Mode | Façon de fonctionner, expliquée dans la page de chaque interface |
| Active | `Oui` pour une instance utilisée. Une instance inactive ne peut pas démarrer |
| Service systemd | Nom du service sur le serveur. Le laisser vide : il est déduit du nom de l'instance (ex. `uhmqtt@MQTT_Chalet.service`) |
| Configuration (JSON) | Réglages de la connexion (voir ci-dessous) |
| Mot de passe | Voir [Mot de passe](#mot-de-passe) |

!!! warning

    Le service retrouve sa configuration par le nom de l'instance. Éviter de renommer une instance déjà en service.

## La configuration (JSON)

Les réglages de la connexion sont écrits en JSON, un format de texte simple :

```json
{
    "Cle1": "un texte",
    "Cle2": 1000,
    "Liste": [
        {"Nom": "premier"},
        {"Nom": "second"}
    ]
}
```

- Le tout est entre accolades `{ }` ; une liste est entre crochets `[ ]` ;
- Les noms de clés et les textes sont entre guillemets doubles ; les nombres n'en ont pas ;
- Une virgule sépare les éléments, sans virgule après le dernier ;
- Respecter les majuscules et les minuscules des clés.

L'aide sous le champ rappelle les clés du type d'interface choisi. Le plus simple est de copier l'exemple de la page de l'interface et de l'adapter.

À l'enregistrement, la page vérifie la configuration. Une erreur d'écriture est expliquée avec la ligne et la colonne à corriger, par exemple :

> JSON invalide : virgule en trop après le dernier élément (ligne 4, colonne 22) — la retirer.

## Mot de passe

Le mot de passe (ou la clé d'API, pour OpenWeather) ne s'écrit **jamais** dans la configuration JSON : la page le refuse. Il se saisit dans le panneau **Mot de passe**.

![Panneau Mot de passe](../../assets/interfaces/commun/interface-mot-de-passe.png){ width=460 }

1.  Taper le mot de passe, puis le taper de nouveau dans **Confirmer**. L'œil affiche ce qui vient d'être tapé ;

2.  Cliquer sur **Enregistrer** et confirmer. Le mot de passe est chiffré dans la base de données ;

3.  Dans le panneau **Service**, cliquer sur **Redémarrer** pour que l'interface l'utilise.

À savoir :

- Pour garder le mot de passe actuel, laisser les deux champs vides ;
- La saisie demande une connexion sécurisée (HTTPS) au site ;
- Si la configuration ne nomme aucun compte, la connexion est anonyme et aucun mot de passe n'est accepté ;
- Le bouton **Afficher le mot de passe enregistré** redemande le mot de passe de votre compte uHistorian. Chaque affichage est noté dans le journal.

## Service

Chaque instance tourne dans son propre service. Le panneau **Service** apparaît lorsqu'on ouvre une instance déjà enregistrée. Il montre son état et permet de le commander.

![Panneau Service](../../assets/interfaces/commun/interface-service.png){ width=460 }

| Bouton | Effet |
|---|---|
| Démarrer | Démarre le service maintenant |
| Activer et démarrer | Démarre le service maintenant et à chaque démarrage du serveur. C'est le bouton à utiliser pour une nouvelle instance |
| Redémarrer | Arrête et relance le service |
| Arrêter | Arrête le service : l'interface ne reçoit plus de données |
| Activer au démarrage | Le service partira avec le serveur, sans le démarrer maintenant |
| Désactiver au démarrage | Le service ne repartira pas après un redémarrage du serveur |

!!! info

    L'interface lit sa configuration au démarrage. Après toute modification de la configuration ou du mot de passe, cliquer sur **Redémarrer**.

Après un démarrage, la page surveille le service quelques secondes. Si la configuration, le compte ou le mot de passe est refusé, le service s'arrête aussitôt et la page l'indique. Il ne redémarre pas de lui-même : corriger, puis cliquer sur **Redémarrer**.

## Modifier une instance

1.  Cliquer sur le nom de l'instance dans la liste ;

2.  Faire les changements et cliquer sur **Enregistrer** ;

3.  Rouvrir l'instance et cliquer sur **Redémarrer** dans le panneau **Service**.

## Supprimer une instance

Seule une instance inactive peut être supprimée.

1.  Ouvrir l'instance et, dans le panneau **Service**, cliquer sur **Arrêter**, puis sur **Désactiver au démarrage** ;

2.  Mettre **Active** à `Non` et cliquer sur **Enregistrer** ;

3.  Rouvrir l'instance et cliquer sur **Supprimer**, en bas à droite ;

4.  La page indique le nombre de tags liés à l'instance. Cliquer sur **Supprimer** pour confirmer ou sur **Annuler**.

La configuration et le mot de passe sont perdus. Les tags et leur historique sont conservés, mais ne sont plus mis à jour tant qu'une autre instance ne les reprend pas.

## Suivre une interface

- La page **Interfaces** montre l'état de chaque service ;
- La page [Tags](../configuration/tags.md) et Dataview montrent les valeurs reçues. Dans la page **Tags**, la liste **Instance d'interface** permet de n'afficher que les tags d'une instance ;
- La page [Messages](../configuration/messages.md) contient les démarrages et les erreurs des interfaces. Dans le champ **Programme**, choisir `<Tous les types>` ; la colonne **Programme** indique ensuite `MQTT`, `OPCUA` ou `OpenWeather`.

| Situation | Que faire |
|---|---|
| Service « en échec » ou arrêté juste après le démarrage | Lire l'erreur dans la page **Messages**, corriger la configuration ou le mot de passe, puis **Redémarrer** |
| Mot de passe « non défini » | Le saisir dans le panneau **Mot de passe**, puis **Redémarrer** |
| Service « en marche », mais aucune valeur | Vérifier l'adresse, les topics ou les tags, et que **Scan** est à `On` pour les tags |
| « HTTPS requis pour saisir un mot de passe » | Ouvrir le site avec une adresse `https://`. Si le navigateur affiche un avertissement, voir [Certificat du site web](../maintenance/certificat-du-site-web.md) |
| « état inconnu », ou aucun bouton dans le panneau **Service** | Communiquer avec le support technique |
