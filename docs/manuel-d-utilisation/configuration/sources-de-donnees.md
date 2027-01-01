# Sources de données

La source de données d'un tag indique d'où viennent ses valeurs : la sonde d'un dispositif, un calcul, une interface comme MQTT, ou un programme extérieur à uHistorian. Elle se choisit dans la fiche du tag, dans la liste **Data Source** (voir [Tags](tags.md)).

Cette page montre les sources disponibles et permet d'en ajouter. La plupart des sites n'ont rien à y changer : les sources fournies avec uHistorian suffisent.

Les sections de cette page sont les suivantes :

- [La liste des sources](#la-liste-des-sources)

- [Les sources fournies](#les-sources-fournies)

- [Ajouter une source](#ajouter-une-source)

- [Modifier une source](#modifier-une-source)

- [Supprimer une source](#supprimer-une-source)

- [Messages d'erreur](#messages-derreur)

## La liste des sources

1.  Cliquer sur **Paramètres** dans le menu principal. Il faut avoir accès à la configuration ;

2.  Cliquer sur **Sources de données** dans le menu de gauche.

[![Liste des sources de données dans la page Paramètres](../../assets/sources-de-donnees/sources-liste.png){ width=700 }](../../assets/sources-de-donnees/sources-liste.png)

| Colonne | Signification |
|---|---|
| ID | Numéro de la source, donné par uHistorian |
| Nom | Nom affiché dans la liste **Data Source** d'un tag. Cliquer sur la ligne pour ouvrir la source |
| Description | Texte libre qui explique la source |
| Interface | `Oui` si la source est un type d'interface, qui se configure dans la page [Interfaces](../interfaces/index.md) |
| Service systemd | Programme du serveur qui produit les valeurs, s'il y en a un |
| Tags | Nombre de tags qui utilisent la source |
| Instances | Nombre d'instances d'interface de ce type |

## Les sources fournies

| Source | D'où viennent les valeurs | Réservée |
|---|---|---|
| `Device` | Sondes des [dispositifs](devices.md) | Oui |
| `Calculated` | [Équation](tags.md#onglet-calcul) calculée à partir d'autres tags | Oui |
| `External` | Programme extérieur à uHistorian, qui écrit lui-même les valeurs | Non |
| `Totalizer` | [Total](tags.md#onglet-totalisateur) d'un autre tag (quotidien, mensuel, etc.) | Oui |
| `OPCUA` | Serveur OPC UA, par l'interface [OPC-UA](../interfaces/opc-ua/index.md) | Oui |
| `MQTT` | Broker MQTT, par l'interface [MQTT](../interfaces/mqtt/index.md) | Oui |
| `OpenWeather` | Conditions météo, par l'interface [OpenWeather](../interfaces/openweather.md) | Oui |
| `ServerMetrics` | État du serveur uHistorian : voir [Métriques du serveur](../maintenance/metriques-du-serveur.md) | Oui |

Une source **réservée** est utilisée par les programmes de uHistorian, qui la cherchent par son nom. Elle ne peut être ni renommée ni supprimée.

## Ajouter une source

Ajouter une source est utile pour distinguer les tags remplis par un programme extérieur, par exemple ceux d'un logiciel de laboratoire, au lieu de tous les classer sous `External`.

1.  Cliquer sur le bouton **Ajouter**, sous la liste ;

2.  Entrer le **Nom** (obligatoire, 20 caractères au maximum) et, au besoin, une **Description** ;

3.  Cliquer sur **Enregistrer**. La source apparaît dans la liste et peut être choisie dans la fiche d'un tag.

![Formulaire d'une nouvelle source de données](../../assets/sources-de-donnees/source-nouvelle.png){ width=700 }

!!! info

    Une source ajoutée ici sert seulement à classer des tags : elle n'apporte aucune valeur par elle-même. C'est le programme extérieur qui écrit les valeurs. Pour ajouter un nouveau type d'interface, communiquer avec le support technique.

## Modifier une source

1.  Cliquer sur la source dans la liste. Ses détails apparaissent sous la liste ;

2.  Faire les changements et cliquer sur **Enregistrer**.

![Détails d'une source réservée](../../assets/sources-de-donnees/source-reservee.png){ width=700 }

Les champs modifiables dépendent de la source :

| Source | Champs modifiables |
|---|---|
| Non réservée (`External` et les sources ajoutées) | Nom et description |
| Réservée | Description |
| Réservée, de type interface (`OPCUA`, `MQTT`, `OpenWeather`) | Description et service systemd |

!!! warning

    Le **Service systemd** d'une interface sert à nommer le service des nouvelles instances. Ne le changer qu'à la demande du support technique. Les instances existantes gardent leur service.

## Supprimer une source

Seule une source non réservée, qu'aucun tag ni aucune instance n'utilise, peut être supprimée.

1.  Cliquer sur la source dans la liste ;

2.  Cliquer sur **Supprimer** et confirmer.

Si la source est utilisée, le bouton est remplacé par « Suppression impossible », avec le nombre de tags et d'instances. Donner d'abord une autre source à ces tags, dans la page [Tags](tags.md).

## Messages d'erreur

| Message | Que faire |
|---|---|
| « Ce nom est réservé à uHistorian. » | Choisir un autre nom que ceux des sources réservées |
| « Une source de données porte déjà ce nom. » | Choisir un autre nom. Les majuscules ne comptent pas : `Laboratoire` et `laboratoire` sont le même nom |
| « Forme attendue : nom@.service » | Corriger le **Service systemd**, par exemple `uhmqtt@.service` |
