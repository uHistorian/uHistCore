# MQTT

MQTT is a lightweight messaging protocol, widely used by IoT devices. A device **publishes** its measurements on a server, the **broker**, under an address called a **topic**, for example `station/sht40/temperature`. The MQTT interface subscribes to topics and records the values received in tags, which it creates itself.

An instance connects to **only one** broker. Adding an instance, the password and the service buttons are described on the [Interfaces](../index.md) page.

The sections of this page are as follows:

- [The modes](#the-modes)

- [Configuration](#configuration)

- [Topics](#topics)

- [The tags created](#the-tags-created)

- [Autodevice mode](#autodevice-mode)

    - [DeviceSections](#devicesections)

    - [Good to know](#good-to-know)

- [Topics shared between instances](#topics-shared-between-instances)

- [Common problems](#common-problems)

## The modes

| Mode | Use |
|---|---|
| `generic` | Creates a tag for each topic received |
| `autodevice` | Like `generic`, and also creates the device and the sensor of each topic (see [Autodevice mode](#autodevice-mode)) |
| `ecoflow` | For EcoFlow batteries (see [MQTT - EcoFlow](mqtt-ecoflow.md)) |

In the `generic` and `autodevice` modes, each message must contain **a single number**, for example `21.5`. A message that contains text or JSON is ignored.

## Configuration

[![Form of an MQTT instance](../../../assets-en/interfaces/mqtt/mqtt-formulaire.png){ width=1000 }](../../../assets-en/interfaces/mqtt/mqtt-formulaire.png)

Example:

```json
{
    "Broker": "mqtt.example.com",
    "Port": 8883,
    "TLS": 1,
    "User": "mqtt_account",
    "Devices": [
        {"DeviceID": "station", "DeviceName": "Weather station", "Topic": "station/#"}
    ]
}
```

| Key | Required | Description |
|---|---|---|
| `Broker` | Yes | Name or IP address of the broker. `localhost` for a broker installed on the uHistorian server |
| `Port` | Yes | Port of the broker: usually `8883` with TLS, `1883` without TLS |
| `TLS` | Yes | `1`: encrypted connection; `0`: not encrypted |
| `CACert` | No | Location, on the uHistorian server, of the authority certificate of a broker that has its own certificate (e.g. `/etc/mosquitto/certs/ca.crt`). Leave it out for a public broker |
| `User` | No | Account on the broker; its password is typed in the **Password** panel. Without `User`, the connection is anonymous: the broker must accept it |
| `Devices` | Yes | List of the topics to receive (at least one) |

With `CACert`, `Broker` must be one of the names or addresses written in the certificate of the broker.

Each item of `Devices` contains:

| Key | Required | Description |
|---|---|---|
| `DeviceID` | Yes | Identifier of the item, different for each one |
| `DeviceName` | No | Descriptive name |
| `Topic` | Yes | Topic to receive, with or without wildcards |
| `DeviceSections` | No | `autodevice` mode only (see [DeviceSections](#devicesections)) |

!!! info

    Despite its name, an item of `Devices` is a **topic to receive**, not a device. A single item, such as `station/#`, can cover several devices.

## Topics

A topic is made of sections separated by `/`. Two wildcards let you receive several topics at once:

| Wildcard | Meaning | Example | Receives |
|---|---|---|---|
| `+` | One section, whichever it is | `cottage/+/temp` | `cottage/livingroom/temp`, `cottage/kitchen/temp` |
| `#` | Everything that follows (at the end only) | `cottage/#` | All the topics that start with `cottage/` |

`#` alone receives all the topics that the account is allowed to read.

## The tags created

The tag is created when the first message of a topic is received. Its name is the topic, with `/` changed to `:`, between `UH:` and `.pv`:

| Topic | Tag |
|---|---|
| `station/sht40/temperature` | `UH:station:sht40:temperature.pv` |
| `cottage/livingroom/temp` | `UH:cottage:livingroom:temp.pv` |

The topic is written in the **Instrument Tag** field: it links the tag to its messages, so do not change it. You can complete the other fields on the [Tags](../../configuration/tags.md) page, for example the description and the unit.

- A topic must contain only letters without accents, digits and `.` `:` `_` `-` between the `/`, and have at most 100 characters. Otherwise, the tag is not created and the **Messages** page says so;
- If a device changes its topic, a new tag is created. The old one keeps its history, but no longer receives values;
- To stop recording a topic, set **Scan** to `Off` for its tag. If you delete the tag, it is created again at the next message.

## Autodevice mode

In addition to the tag, the `autodevice` mode creates on the [Devices](../../configuration/devices.md) page:

- the **device**, named after the first sections of the topic;
- the **sensor**, which has the complete topic as its name, with dots instead of the `/`;
- the link between the tag and the sensor.

uHistorian then monitors the device and can report that it no longer communicates. The device is created active, but **not approved**: check it, then approve it.

[![Form of an instance in autodevice mode](../../../assets-en/interfaces/mqtt/mqtt-autodevice.png){ width=1000 }](../../../assets-en/interfaces/mqtt/mqtt-autodevice.png)

### DeviceSections

`DeviceSections` is the number of sections of the topic, starting from the first one, that form the name of the device. Without this key, it is 1.

To choose it, count the sections up to and including the one that identifies what the device must represent: an appliance, a room, etc.

| Topic received | `DeviceSections` | Device | Sensor |
|---|---|---|---|
| `station/sht40/temperature` | absent or 1 | `station` | `station.sht40.temperature` |
| `station/sht40/temperature` | 2 | `station.sht40` | `station.sht40.temperature` |
| `cottage/livingroom/temp` | 2 | `cottage.livingroom` | `cottage.livingroom.temp` |
| `uhist/devices/esp32/temp` | 3 | `uhist.devices.esp32` | `uhist.devices.esp32.temp` |
| `cottage/temp` | 2 | none: no section is left for the measurement | none |

**Example 1: one device per room**

```json
"Devices": [
    {"DeviceID": "cottage", "DeviceName": "Cottage", "Topic": "cottage/#", "DeviceSections": 2}
]
```

`cottage/livingroom/temp` and `cottage/livingroom/humidity` give the device `cottage.livingroom`, with two sensors. `cottage/kitchen/temp` gives the device `cottage.kitchen`.

**Example 2: a general rule and an exception**

```json
"Devices": [
    {"DeviceID": "all", "DeviceName": "All topics", "Topic": "#"},
    {"DeviceID": "appliances", "DeviceName": "Appliances", "Topic": "uhist/devices/#", "DeviceSections": 3}
]
```

`station/sht40/temperature` gives the device `station`, and `uhist/devices/esp32/temp` gives the device `uhist.devices.esp32`. When a topic matches several items, **the most specific one** decides, whatever their order.

### Good to know

- Set `DeviceSections` before starting the instance: the value applies only to the tags that do not have a sensor yet;
- To move a tag that is already linked: correct `DeviceSections`, restart the service, delete the sensor on the **Devices** page, then set **Scan** back to `On` for the tag. The sensor is created again in the right place at the next message, and the history of the tag is kept;
- You can rename a sensor without breaking the link with its tag. Do not change the identifier of the device;
- The tag is created and updated, but without a device, if the topic does not have enough sections, if the name of the sensor is longer than 50 characters or if the maximum number of devices is reached. The **Messages** page says so once per topic;
- A `generic` instance can be switched to `autodevice` mode: change the mode, save and restart. The active tags keep their name and their history, and are linked to their sensor at the next message.

## Topics shared between instances

A topic should be received by only one instance, because both would write to the same tag.

| Case | What the page does |
|---|---|
| Same broker, and at least one of the two instances is in `autodevice` mode | Saving is refused as long as both are active: separate the topics or deactivate one instance |
| Same broker, two `generic` instances | No message: make sure that the topics are different |
| Different brokers | The configuration is saved, with a warning if some topics may overlap. With `#`, the warning is normal; the topics published on the two brokers only have to be different |

!!! warning

    Before you make an instance inactive, stop its service. Otherwise, it keeps receiving the messages until it stops.

## Common problems

| Situation | Probable cause |
|---|---|
| The service stops at start-up | Account or password refused by the broker, `CACert` not found, or topics shared with another instance. See the **Messages** page |
| The service is running, but no tag is created | Wrong topic, account not allowed to read this topic, or message that is not a number |
| A tag is no longer updated | **Scan** set to `Off`, or topic changed in the device |

If the broker is unavailable, the interface tries again by itself until it answers.
