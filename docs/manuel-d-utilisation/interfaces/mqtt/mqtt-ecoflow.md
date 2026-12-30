# MQTT - EcoFlow

Le mode `ecoflow` de l'interface MQTT reçoit les données de batteries EcoFlow (ex. Delta 2) par le broker d'EcoFlow, sur Internet, et les enregistre dans des tags.

L'ajout d'une instance, le mot de passe et les boutons du service sont décrits dans la page [Interfaces](../index.md) ; les notions de broker et de topic, dans la page [MQTT](index.md).

## Avant de commencer

Il faut avoir :

- l'**accès développeur** d'EcoFlow, à demander (voir ci-dessous) ;
- le **compte MQTT** et son **mot de passe**, obtenus avec cet accès (le compte commence par `open-`). Ce ne sont pas ceux de l'application mobile ;
- le **numéro de série** de chaque batterie ;
- le nom de la donnée à lire dans chaque batterie, par exemple `outputWatts`.

### Obtenir l'accès développeur et les numéros de série

1.  Ouvrir la plateforme de développeur d'EcoFlow, <https://developer.ecoflow.com/us>, cliquer sur **Become a Developer** et demander l'accès avec le compte EcoFlow auquel les batteries sont liées ;

2.  Une fois l'accès accordé, créer les clés `accessKey` et `secretKey` sur la plateforme. Les garder secrètes : elles donnent accès aux batteries. Elles ne s'inscrivent pas dans uHistorian ;

3.  Avec ces clés, faire les deux requêtes suivantes à l'API d'EcoFlow :

    | Requête | Ce qu'elle donne |
    |---|---|
    | `/iot-open/sign/device/list` | Les batteries du compte. Le **numéro de série** est dans `sn` |
    | `/iot-open/sign/certification` | Le **compte MQTT** (`certificateAccount`) et son **mot de passe** (`certificatePassword`) |

La façon de faire ces requêtes est expliquée dans la [documentation d'EcoFlow](https://developer.ecoflow.com/us/document/introduction) (en anglais), à la page **General Information** : sections *HTTP access steps*, *Query the user's bound device list* et *MQTT certificate acquisition*.

!!! note

    - La liste ne contient que les batteries liées directement au compte, pas celles qu'un autre utilisateur a partagées ;
    - Le numéro de série seul se trouve aussi dans l'application EcoFlow. L'accès développeur reste nécessaire pour le compte MQTT.

## Configuration

Choisir la source de données `MQTT` et le mode `ecoflow`.

[![Formulaire d'une instance EcoFlow](../../../assets/interfaces/mqtt/mqtt-ecoflow.png){ width=1000 }](../../../assets/interfaces/mqtt/mqtt-ecoflow.png)

Exemple, où `NUMERO_DE_SERIE_1` et `NUMERO_DE_SERIE_2` sont à remplacer par les numéros de série des appareils :

```json
{
    "Broker": "mqtt.ecoflow.com",
    "Port": 8883,
    "TLS": 1,
    "User": "open-xxxxxxxx",
    "Devices": [
        {
            "DeviceID": "NUMERO_DE_SERIE_1",
            "DeviceName": "Delta2",
            "Topic": "/open/{user}/NUMERO_DE_SERIE_1/quota",
            "MetricName": "outputWatts",
            "MetricUnit": "W"
        },
        {
            "DeviceID": "NUMERO_DE_SERIE_2",
            "DeviceName": "Delta2_Garage",
            "Topic": "/open/{user}/NUMERO_DE_SERIE_2/quota",
            "MetricName": "outputWatts",
            "MetricUnit": "W"
        }
    ]
}
```

Garder `Broker`, `Port` et `TLS` tels quels, et ne pas ajouter `CACert`. Dans `User`, inscrire le compte MQTT fourni par EcoFlow ; son mot de passe se saisit dans le panneau **Mot de passe**.

Chaque élément de `Devices` est un appareil :

| Clé | Obligatoire | Description |
|---|---|---|
| `DeviceID` | Oui | Numéro de série de l'appareil, identique à celui du topic |
| `DeviceName` | Oui | Nom de l'appareil, repris dans le nom du tag : lettres sans accent, chiffres, `.` `_` `-`, sans espace |
| `Topic` | Oui | `/open/{user}/<numéro de série>/quota`. Laisser `{user}` tel quel : il est remplacé par le compte |
| `MetricName` | Oui | Donnée à enregistrer. Un appareil sans `MetricName` est ignoré |
| `MetricUnit` | Non | Unité inscrite dans le tag à sa création, par exemple `W` |

!!! info

    - Une instance lit **une seule donnée par appareil**. Pour en lire une autre, ajouter une deuxième instance avec un autre `MetricName` ;
    - Seules les données générales de l'appareil (messages `pdStatus` d'EcoFlow), comme `outputWatts`, peuvent être lues ;
    - La puissance (`outputWatts`) est fournie par la Delta 2, mais pas par la River 2 pour l'instant.

## Les tags créés

Le tag est créé à la réception de la première valeur :

`UH:EcoFlow-<DeviceName>-<numéro de série>-<MetricName>.pv`

Par exemple : `UH:EcoFlow-Delta2-NUMERO_DE_SERIE_1-outputWatts.pv`.

- Si on change `DeviceName` après la création du tag, celui-ci garde son nom et continue de recevoir ses valeurs ;
- Un tag à **Scan** `Off` n'est pas mis à jour. Après l'avoir remis à `On`, redémarrer le service de l'instance ;
- Si tous les tags de l'instance sont à **Scan** `Off` au démarrage, le service s'arrête : il n'a rien à lire.

## Problèmes fréquents

| Situation | Cause probable |
|---|---|
| Le service s'arrête au démarrage | Compte ou mot de passe refusé par EcoFlow (voir la page **Messages**) |
| Le service est en marche, mais aucun tag n'est créé | Appareil éteint ou hors ligne, `DeviceID` différent du numéro de série du topic, `MetricName` inexact, ou donnée que ce modèle de batterie ne fournit pas (ex. `outputWatts` pour une River 2) |
| « Tag not created » dans la page **Messages** | `DeviceName` contient un espace, un accent ou un autre caractère refusé |
