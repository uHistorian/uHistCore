# OpenWeather

The OpenWeather interface reads the current weather conditions from the [OpenWeather](https://openweathermap.org) service, for one or more locations, and records them in tags that it creates itself.

Adding an instance, typing the password and the service buttons are described on the [Interfaces](index.md) page.

The sections of this page are as follows:

- [API key](#api-key)

- [Configuration](#configuration)

    - [Validation of the configuration](#validation-of-the-configuration)

- [Available information](#available-information)

- [The tags created](#the-tags-created)

- [One instance or several?](#one-instance-or-several)

- [Common problems](#common-problems)

## API key

The interface needs an OpenWeather API key:

1.  Create an account on <https://openweathermap.org> and copy the API key from it. A new key can take a few hours before it works;

2.  Type it in the **Password** panel of the instance, never in the JSON configuration.

There is one key per instance, shared by all its locations. If OpenWeather refuses the key, the interface stops: type the right key, then click **Restart**.

## Configuration

Choose the `OpenWeather` data source. The `default` mode, the only one possible, is selected automatically.

[![Form of an OpenWeather instance](../../assets-en/interfaces/openweather/openweather-formulaire.png){ width=1000 }](../../assets-en/interfaces/openweather/openweather-formulaire.png)

Example with two locations:

```json
{
    "Interval": 300,
    "Locations": [
        {
            "Location": "Quebec",
            "Latitude": 46.81,
            "Longitude": -71.21,
            "Metrics": [
                {"Code": "Temp", "Name": "CurrentTemperature", "Description": "Current temperature"},
                {"Code": "Humidity", "Name": "RelativeHumidity"},
                {"Code": "Snow1h", "Name": "Snow1h"}
            ]
        },
        {
            "Location": "Montreal",
            "Latitude": 45.50,
            "Longitude": -73.57,
            "Metrics": [
                {"Code": "Pressure", "Name": "AtmPressure"}
            ]
        }
    ]
}
```

| Key | Required | Description |
|---|---|---|
| `Interval` | No | Seconds between two readings: 300 by default, 60 at least |
| `Locations` | Yes | List of the locations (at least one) |

Each location of `Locations` contains:

| Key | Required | Description |
|---|---|---|
| `Location` | Yes | Code of the location: letters without accents and digits, no spaces. It must be unique among **all** the OpenWeather instances, even inactive ones |
| `Latitude`, `Longitude` | Yes | Coordinates in decimal degrees, with a decimal point. In Quebec, the longitude is negative |
| `Metrics` | Yes | Information to record (at least one item) |

Each item of `Metrics` contains:

| Key | Required | Description |
|---|---|---|
| `Code` | Yes | One of the codes of the [Available information](#available-information) section, once per location |
| `Name` | Yes | Name used in the name of the tag: letters without accents and digits, unique in the location |
| `Description` | No | Description of the tag. By default, the one of the [Available information](#available-information) section, followed by the code of the location |

### Validation of the configuration

The page checks the locations and the metrics when you click **Save**. If there is an error, nothing is saved and each problem is explained in red, with the location and the number of the item in question. The numbering starts at 0: `Quebec, Metrics[0]` is the first item of `Quebec`.

| Item | Rule |
|---|---|
| `Interval` | Whole number, 60 or more |
| `Location` | Letters without accents and digits only; never twice, either in the instance or in another OpenWeather instance |
| `Latitude`, `Longitude` | Numbers without quotes, from -90 to 90 and from -180 to 180 |
| `Metrics` | At least one item per location |
| `Code` | One of the codes of the [Available information](#available-information) section, written in exactly the same way (`Temp`, not `temp`); only once per location |
| `Name` | Letters without accents and digits only; only once per location |
| `Location` and `Name` | 89 characters at most together |
| `Description` | Text between quotes; only the first 100 characters are kept |
| API key | Refused in the configuration: type it in the **Password** panel |

For duplicates of `Location` and `Name`, upper and lower case make no difference: `Quebec` and `QUEBEC` are the same location.

The page does not check that the coordinates are those of the right place, or that the API key is accepted by OpenWeather.

## Available information

| `Code` | Information | Unit |
|---|---|---|
| `Temp` | Temperature | °C |
| `TempMin` | Minimum temperature | °C |
| `TempMax` | Maximum temperature | °C |
| `FeelsLike` | Feels-like temperature | °C |
| `Humidity` | Relative humidity | % |
| `Pressure` | Atmospheric pressure | kPa |
| `WindSpeed` | Wind speed | km/h |
| `WindGust` | Wind gusts | km/h |
| `WindDir` | Wind direction | degree |
| `Clouds` | Cloud cover | % |
| `Visibility` | Visibility | km |
| `Rain1h` | Rain (1 h) | mm |
| `Snow1h` | Snow (1 h) | mm |

- `TempMin` and `TempMax` are the extremes observed **right now** in the area, not those of the day;
- `Rain1h` and `Snow1h` are 0 when there was no rain or snow during the hour;
- If OpenWeather does not give another item, for example the gusts in light wind, the tag keeps its last value.

## The tags created

The tags are created when the service starts, with the unit of the previous table:

`UH:OW_<Location>_<Name>.ev`

With the example above:

| Tag | Information |
|---|---|
| `UH:OW_Quebec_CurrentTemperature.ev` | Temperature |
| `UH:OW_Quebec_RelativeHumidity.ev` | Relative humidity |
| `UH:OW_Quebec_Snow1h.ev` | Snow (1 h) |
| `UH:OW_Montreal_AtmPressure.ev` | Atmospheric pressure |

- The time of a value is that of the OpenWeather measurement, which is published about every 10 minutes. A shorter `Interval` therefore does not give more values;
- If you change `Location` or `Name`, a new tag is created and the old one is no longer updated;
- If you remove a location or an item, its tags and their history are kept;
- A location moved from one instance to another keeps its tags. Remove it from the first one before adding it to the second;
- To stop recording an item without removing it, set **Scan** to `Off` for its tag, then restart the service.

## One instance or several?

| Choice | Advantage |
|---|---|
| Several locations in one instance | Only one service and one key to manage |
| One instance per location | You can stop one or change its key without affecting the others |

Each location counts as one call to OpenWeather at each `Interval`: at 300 seconds, 288 calls per day. Check the call limit of your OpenWeather account.

## Common problems

| Situation | Probable cause |
|---|---|
| The service stops at start-up | API key missing or refused (see the **Messages** page) |
| Only one location is no longer updated | Wrong coordinates or temporary error. The other locations continue and the interface tries again at the next reading |
| "« Location » … is already used by the interface …" when saving | Another instance has a location with the same code |
