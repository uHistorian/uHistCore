# OpenWeather

L'interface OpenWeather lit les conditions météo actuelles auprès du service [OpenWeather](https://openweathermap.org), pour un ou plusieurs emplacements, et les enregistre dans des tags qu'elle crée elle-même.

L'ajout d'une instance, la saisie du mot de passe et les boutons du service sont décrits dans la page [Interfaces](index.md).

Les sections de cette page sont les suivantes :

- [Clé d'API](#cle-dapi)

- [Configuration](#configuration)

    - [Validation de la configuration](#validation-de-la-configuration)

- [Informations disponibles](#informations-disponibles)

- [Les tags créés](#les-tags-crees)

- [Une ou plusieurs instances ?](#une-ou-plusieurs-instances)

- [Problèmes fréquents](#problemes-frequents)

## Clé d'API

L'interface a besoin d'une clé d'API d'OpenWeather :

1.  Créer un compte sur <https://openweathermap.org> et y copier la clé d'API. Une nouvelle clé peut prendre quelques heures avant de fonctionner ;

2.  La saisir dans le panneau **Mot de passe** de l'instance, jamais dans la configuration JSON.

Il y a une clé par instance, partagée par tous ses emplacements. Si OpenWeather refuse la clé, l'interface s'arrête : saisir la bonne clé, puis cliquer sur **Redémarrer**.

## Configuration

Choisir la source de données `OpenWeather`. Le mode `default`, le seul possible, est choisi d'office.

[![Formulaire d'une instance OpenWeather](../../assets/interfaces/openweather/openweather-formulaire.png){ width=1000 }](../../assets/interfaces/openweather/openweather-formulaire.png)

Exemple avec deux emplacements :

```json
{
    "Interval": 300,
    "Locations": [
        {
            "Location": "Quebec",
            "Latitude": 46.81,
            "Longitude": -71.21,
            "Metrics": [
                {"Code": "Temp", "Name": "TemperatureActuelle", "Description": "Température actuelle"},
                {"Code": "Humidity", "Name": "HumiditeRelative"},
                {"Code": "Snow1h", "Name": "Neige1h"}
            ]
        },
        {
            "Location": "Montreal",
            "Latitude": 45.50,
            "Longitude": -73.57,
            "Metrics": [
                {"Code": "Pressure", "Name": "PressionAtm"}
            ]
        }
    ]
}
```

| Clé | Obligatoire | Description |
|---|---|---|
| `Interval` | Non | Secondes entre deux lectures : 300 par défaut, 60 au moins |
| `Locations` | Oui | Liste des emplacements (au moins un) |

Chaque emplacement de `Locations` contient :

| Clé | Obligatoire | Description |
|---|---|---|
| `Location` | Oui | Code de l'emplacement : lettres sans accent et chiffres, sans espace. Il doit être unique parmi **toutes** les instances OpenWeather, même inactives |
| `Latitude`, `Longitude` | Oui | Coordonnées en degrés décimaux, avec un point. Au Québec, la longitude est négative |
| `Metrics` | Oui | Informations à enregistrer (au moins une) |

Chaque information de `Metrics` contient :

| Clé | Obligatoire | Description |
|---|---|---|
| `Code` | Oui | Un des codes de la section [Informations disponibles](#informations-disponibles), une fois par emplacement |
| `Name` | Oui | Nom repris dans celui du tag : lettres sans accent et chiffres, unique dans l'emplacement |
| `Description` | Non | Description du tag. Par défaut, celle de la section [Informations disponibles](#informations-disponibles), suivie du code de l'emplacement |

### Validation de la configuration

La page vérifie les emplacements et les informations lorsqu'on clique sur **Enregistrer**. S'il y a une erreur, rien n'est enregistré et chaque problème est expliqué en rouge, avec l'emplacement et le numéro de l'information en cause. La numérotation commence à 0 : `Quebec, Metrics[0]` est la première information de `Quebec`.

| Élément | Règle |
|---|---|
| `Interval` | Nombre entier, 60 ou plus |
| `Location` | Lettres sans accent et chiffres seulement ; jamais deux fois, ni dans l'instance, ni dans une autre instance OpenWeather |
| `Latitude`, `Longitude` | Nombres sans guillemets, de -90 à 90 et de -180 à 180 |
| `Metrics` | Au moins une information par emplacement |
| `Code` | Un des codes de la section [Informations disponibles](#informations-disponibles), écrit exactement de la même façon (`Temp`, et non `temp`) ; une seule fois par emplacement |
| `Name` | Lettres sans accent et chiffres seulement ; une seule fois par emplacement |
| `Location` et `Name` | 89 caractères au plus ensemble |
| `Description` | Texte entre guillemets ; seuls les 100 premiers caractères sont gardés |
| Clé d'API | Refusée dans la configuration : la saisir dans le panneau **Mot de passe** |

Pour les doublons de `Location` et de `Name`, les majuscules ne comptent pas : `Quebec` et `QUEBEC` sont le même emplacement.

La page ne vérifie pas que les coordonnées sont celles du bon endroit, ni que la clé d'API est acceptée par OpenWeather.

## Informations disponibles

| `Code` | Information | Unité |
|---|---|---|
| `Temp` | Température | °C |
| `TempMin` | Température minimale | °C |
| `TempMax` | Température maximale | °C |
| `FeelsLike` | Température ressentie | °C |
| `Humidity` | Humidité relative | % |
| `Pressure` | Pression atmosphérique | kPa |
| `WindSpeed` | Vitesse du vent | km/h |
| `WindGust` | Rafales | km/h |
| `WindDir` | Direction du vent | degré |
| `Clouds` | Couverture nuageuse | % |
| `Visibility` | Visibilité | km |
| `Rain1h` | Pluie (1 h) | mm |
| `Snow1h` | Neige (1 h) | mm |

- `TempMin` et `TempMax` sont les extrêmes observés **en ce moment** dans la région, pas ceux de la journée ;
- `Rain1h` et `Snow1h` valent 0 lorsqu'il n'y a pas eu de pluie ou de neige dans l'heure ;
- Si OpenWeather ne donne pas une autre information, par exemple les rafales par vent faible, le tag garde sa dernière valeur.

## Les tags créés

Les tags sont créés au démarrage du service, avec l'unité du tableau précédent :

`UH:OW_<Location>_<Name>.ev`

Avec l'exemple ci-dessus :

| Tag | Information |
|---|---|
| `UH:OW_Quebec_TemperatureActuelle.ev` | Température |
| `UH:OW_Quebec_HumiditeRelative.ev` | Humidité relative |
| `UH:OW_Quebec_Neige1h.ev` | Neige (1 h) |
| `UH:OW_Montreal_PressionAtm.ev` | Pression atmosphérique |

- L'heure d'une valeur est celle de la mesure d'OpenWeather, qui publie environ toutes les 10 minutes. Un `Interval` plus court ne donne donc pas plus de valeurs ;
- Si on change `Location` ou `Name`, un nouveau tag est créé et l'ancien n'est plus mis à jour ;
- Si on retire un emplacement ou une information, ses tags et leur historique sont conservés ;
- Un emplacement déplacé d'une instance à une autre garde ses tags. Le retirer de la première avant de l'ajouter à la seconde ;
- Pour cesser d'enregistrer une information sans la retirer, mettre son tag à **Scan** `Off`, puis redémarrer le service.

## Une ou plusieurs instances ?

| Choix | Avantage |
|---|---|
| Plusieurs emplacements dans une instance | Un seul service et une seule clé à gérer |
| Une instance par emplacement | On peut en arrêter un ou changer sa clé sans toucher aux autres |

Chaque emplacement compte pour un appel à OpenWeather à chaque `Interval` : à 300 secondes, 288 appels par jour. Vérifier la limite d'appels de votre compte OpenWeather.

## Problèmes fréquents

| Situation | Cause probable |
|---|---|
| Le service s'arrête au démarrage | Clé d'API absente ou refusée (voir la page **Messages**) |
| Un seul emplacement n'est plus mis à jour | Coordonnées inexactes ou erreur passagère. Les autres emplacements continuent et l'interface réessaie à la lecture suivante |
| « « Location » … est déjà utilisé par l'interface … » à l'enregistrement | Une autre instance a un emplacement du même code |
