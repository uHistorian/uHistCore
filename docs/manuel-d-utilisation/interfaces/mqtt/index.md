# MQTT

MQTT est un protocole de messagerie léger, très utilisé par les appareils IoT. Un appareil **publie** ses mesures sur un serveur, le **broker**, sous une adresse appelée **topic**, par exemple `station/sht40/temperature`. L'interface MQTT s'abonne à des topics et enregistre les valeurs reçues dans des tags, qu'elle crée elle-même.

Une instance se connecte à **un seul** broker. L'ajout d'une instance, le mot de passe et les boutons du service sont décrits dans la page [Interfaces](../index.md).

Les sections de cette page sont les suivantes :

- [Les modes](#les-modes)

- [Configuration](#configuration)

- [Les topics](#les-topics)

- [Les tags créés](#les-tags-crees)

- [Mode autodevice](#mode-autodevice)

    - [DeviceSections](#devicesections)

    - [À savoir](#a-savoir)

- [Topics communs entre instances](#topics-communs-entre-instances)

- [Problèmes fréquents](#problemes-frequents)

## Les modes

| Mode | Utilisation |
|---|---|
| `generic` | Crée un tag pour chaque topic reçu |
| `autodevice` | Comme `generic`, et crée aussi le dispositif et la sonde de chaque topic (voir [Mode autodevice](#mode-autodevice)) |
| `ecoflow` | Pour les batteries EcoFlow (voir [MQTT - EcoFlow](mqtt-ecoflow.md)) |

En modes `generic` et `autodevice`, chaque message doit contenir **un seul nombre**, par exemple `21.5`. Un message qui contient du texte ou du JSON est ignoré.

## Configuration

[![Formulaire d'une instance MQTT](../../../assets/interfaces/mqtt/mqtt-formulaire.png){ width=1000 }](../../../assets/interfaces/mqtt/mqtt-formulaire.png)

Exemple :

```json
{
    "Broker": "mqtt.exemple.com",
    "Port": 8883,
    "TLS": 1,
    "User": "compte_mqtt",
    "Devices": [
        {"DeviceID": "station", "DeviceName": "Station météo", "Topic": "station/#"}
    ]
}
```

| Clé | Obligatoire | Description |
|---|---|---|
| `Broker` | Oui | Nom ou adresse IP du broker. `localhost` pour un broker installé sur le serveur uHistorian |
| `Port` | Oui | Port du broker : habituellement `8883` avec TLS, `1883` sans TLS |
| `TLS` | Oui | `1` : connexion chiffrée ; `0` : non chiffrée |
| `CACert` | Non | Emplacement, sur le serveur uHistorian, du certificat d'autorité d'un broker qui a son propre certificat (ex. `/etc/mosquitto/certs/ca.crt`). À omettre pour un broker public |
| `User` | Non | Compte sur le broker ; son mot de passe se saisit dans le panneau **Mot de passe**. Sans `User`, la connexion est anonyme : le broker doit l'accepter |
| `Devices` | Oui | Liste des topics à recevoir (au moins un) |

Avec `CACert`, `Broker` doit être un des noms ou une des adresses inscrits dans le certificat du broker.

Chaque élément de `Devices` contient :

| Clé | Obligatoire | Description |
|---|---|---|
| `DeviceID` | Oui | Identifiant de l'élément, différent pour chacun |
| `DeviceName` | Non | Nom descriptif |
| `Topic` | Oui | Topic à recevoir, avec ou sans jokers |
| `DeviceSections` | Non | Mode `autodevice` seulement (voir [DeviceSections](#devicesections)) |

!!! info

    Malgré son nom, un élément de `Devices` est un **topic à recevoir**, pas un dispositif. Un seul élément, comme `station/#`, peut couvrir plusieurs appareils.

## Les topics

Un topic est formé de sections séparées par `/`. Deux jokers permettent d'en recevoir plusieurs à la fois :

| Joker | Signification | Exemple | Reçoit |
|---|---|---|---|
| `+` | Une section, n'importe laquelle | `chalet/+/temp` | `chalet/salon/temp`, `chalet/cuisine/temp` |
| `#` | Tout ce qui suit (à la fin seulement) | `chalet/#` | Tous les topics qui commencent par `chalet/` |

`#` seul reçoit tous les topics que le compte a le droit de lire.

## Les tags créés

Le tag est créé à la réception du premier message d'un topic. Son nom est le topic, où `/` devient `:`, entre `UH:` et `.pv` :

| Topic | Tag |
|---|---|
| `station/sht40/temperature` | `UH:station:sht40:temperature.pv` |
| `chalet/salon/temp` | `UH:chalet:salon:temp.pv` |

Le topic est inscrit dans le champ **Instrument Tag** : c'est lui qui relie le tag à ses messages, ne pas le modifier. On peut compléter les autres champs dans la page [Tags](../../configuration/tags.md), par exemple la description et les unités.

- Un topic ne doit contenir que des lettres sans accent, des chiffres et `.` `:` `_` `-` entre les `/`, et compter au plus 100 caractères. Sinon, le tag n'est pas créé et la page **Messages** l'indique ;
- Si un appareil change de topic, un nouveau tag est créé. L'ancien garde son historique, mais ne reçoit plus de valeurs ;
- Pour cesser d'enregistrer un topic, mettre son tag à **Scan** `Off`. Si on efface le tag, il est recréé au prochain message.

## Mode autodevice

En plus du tag, le mode `autodevice` crée dans la page [Dispositifs](../../configuration/devices.md) :

- le **dispositif**, nommé d'après les premières sections du topic ;
- la **sonde**, qui porte le topic complet, avec des points au lieu des `/` ;
- le lien entre le tag et la sonde.

uHistorian surveille ensuite le dispositif et peut signaler qu'il ne communique plus. Le dispositif est créé actif, mais **non approuvé** : le vérifier, puis l'approuver.

[![Formulaire d'une instance en mode autodevice](../../../assets/interfaces/mqtt/mqtt-autodevice.png){ width=1000 }](../../../assets/interfaces/mqtt/mqtt-autodevice.png)

### DeviceSections

`DeviceSections` est le nombre de sections du topic, à partir de la première, qui forment le nom du dispositif. Sans cette clé, c'est 1.

Pour le choisir, compter les sections jusqu'à celle, comprise, qui identifie ce que le dispositif doit représenter : un appareil, une pièce, etc.

| Topic reçu | `DeviceSections` | Dispositif | Sonde |
|---|---|---|---|
| `station/sht40/temperature` | absent ou 1 | `station` | `station.sht40.temperature` |
| `station/sht40/temperature` | 2 | `station.sht40` | `station.sht40.temperature` |
| `chalet/salon/temp` | 2 | `chalet.salon` | `chalet.salon.temp` |
| `uhist/devices/esp32/temp` | 3 | `uhist.devices.esp32` | `uhist.devices.esp32.temp` |
| `chalet/temp` | 2 | aucun : il ne reste pas de section pour la mesure | aucune |

**Exemple 1 : un dispositif par pièce**

```json
"Devices": [
    {"DeviceID": "chalet", "DeviceName": "Chalet", "Topic": "chalet/#", "DeviceSections": 2}
]
```

`chalet/salon/temp` et `chalet/salon/humidite` donnent le dispositif `chalet.salon`, avec deux sondes. `chalet/cuisine/temp` donne le dispositif `chalet.cuisine`.

**Exemple 2 : une règle générale et une exception**

```json
"Devices": [
    {"DeviceID": "tous", "DeviceName": "Tous les topics", "Topic": "#"},
    {"DeviceID": "appareils", "DeviceName": "Appareils", "Topic": "uhist/devices/#", "DeviceSections": 3}
]
```

`station/sht40/temperature` donne le dispositif `station`, et `uhist/devices/esp32/temp` donne le dispositif `uhist.devices.esp32`. Lorsqu'un topic correspond à plusieurs éléments, **le plus précis** décide, quel que soit leur ordre.

### À savoir

- Régler `DeviceSections` avant de démarrer l'instance : la valeur ne s'applique qu'aux tags qui n'ont pas encore de sonde ;
- Pour déplacer un tag déjà lié : corriger `DeviceSections`, redémarrer le service, supprimer la sonde dans la page **Dispositifs**, puis remettre le tag à **Scan** `On`. La sonde est recréée au bon endroit au prochain message et l'historique du tag est gardé ;
- On peut renommer une sonde sans couper le lien avec son tag. Ne pas modifier l'identifiant du dispositif ;
- Le tag est créé et mis à jour, mais sans dispositif, si le topic n'a pas assez de sections, si le nom de la sonde dépasse 50 caractères ou si le nombre maximal de dispositifs est atteint. La page **Messages** l'indique une fois par topic ;
- Une instance `generic` peut passer en mode `autodevice` : changer le mode, enregistrer et redémarrer. Les tags actifs gardent leur nom et leur historique, et sont liés à leur sonde au prochain message.

## Topics communs entre instances

Un même topic ne devrait être reçu que par une seule instance, car les deux écriraient dans le même tag.

| Cas | Comportement de la page |
|---|---|
| Même broker, et au moins une des deux instances est en mode `autodevice` | L'enregistrement est refusé tant que les deux sont actives : séparer les topics ou désactiver une instance |
| Même broker, deux instances `generic` | Pas de message : s'assurer que les topics sont différents |
| Brokers différents | La configuration est enregistrée, avec un avertissement si des topics peuvent se croiser. Avec `#`, il est normal ; il suffit que les topics publiés sur les deux brokers soient différents |

!!! warning

    Avant de rendre une instance inactive, arrêter son service. Sinon, il continue de recevoir les messages jusqu'à son arrêt.

## Problèmes fréquents

| Situation | Cause probable |
|---|---|
| Le service s'arrête au démarrage | Compte ou mot de passe refusé par le broker, `CACert` introuvable, ou topics communs avec une autre instance. Voir la page **Messages** |
| Le service est en marche, mais aucun tag n'est créé | Topic inexact, compte sans droit de lecture sur ce topic, ou message qui n'est pas un nombre |
| Un tag ne se met plus à jour | **Scan** à `Off`, ou topic changé dans l'appareil |

Si le broker est indisponible, l'interface réessaie d'elle-même jusqu'à ce qu'il réponde.
