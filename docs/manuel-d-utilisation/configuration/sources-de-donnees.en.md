# Data sources

The data source of a tag tells where its values come from: the sensor of a device, a calculation, an interface such as MQTT, or a program outside uHistorian. It is chosen in the details of the tag, in the **Data Source** list (see [Tags](tags.md)).

This page shows the available sources and lets you add new ones. Most sites have nothing to change here: the sources supplied with uHistorian are enough.

The sections of this page are as follows:

- [The list of sources](#the-list-of-sources)

- [The supplied sources](#the-supplied-sources)

- [Add a source](#add-a-source)

- [Edit a source](#edit-a-source)

- [Delete a source](#delete-a-source)

- [Error messages](#error-messages)

## The list of sources

1.  Click **Settings** in the main menu. You need access to the configuration;

2.  Click **Data sources** in the menu on the left.

[![List of the data sources on the Settings page](../../assets-en/sources-de-donnees/sources-liste.png){ width=700 }](../../assets-en/sources-de-donnees/sources-liste.png)

| Column | Meaning |
|---|---|
| ID | Number of the source, assigned by uHistorian |
| Name | Name shown in the **Data Source** list of a tag. Click the row to open the source |
| Description | Free text that explains the source |
| Interface | `Yes` if the source is a type of interface, which is configured on the [Interfaces](../interfaces/index.md) page |
| systemd service | Server program that produces the values, if there is one |
| Tags | Number of tags that use the source |
| Instances | Number of interface instances of this type |

## The supplied sources

| Source | Where the values come from | Reserved |
|---|---|---|
| `Device` | Sensors of the [devices](devices.md) | Yes |
| `Calculated` | [Equation](tags.md#tab-calculation) computed from other tags | Yes |
| `External` | Program outside uHistorian, which writes the values itself | No |
| `Totalizer` | [Total](tags.md#tab-totalizer) of another tag (daily, monthly, etc.) | Yes |
| `OPCUA` | OPC UA server, through the [OPC-UA](../interfaces/opc-ua/index.md) interface | Yes |
| `MQTT` | MQTT broker, through the [MQTT](../interfaces/mqtt/index.md) interface | Yes |
| `OpenWeather` | Weather conditions, through the [OpenWeather](../interfaces/openweather.md) interface | Yes |
| `ServerMetrics` | State of the uHistorian server: see [Server metrics](../maintenance/metriques-du-serveur.md) | Yes |

A **reserved** source is used by the uHistorian programs, which look it up by its name. It can be neither renamed nor deleted.

## Add a source

Adding a source is useful to tell apart the tags filled by an outside program, for example those of laboratory software, instead of putting them all under `External`.

1.  Click the **Add** button, below the list;

2.  Enter the **Name** (required, 20 characters at most) and, if needed, a **Description**;

3.  Click **Save**. The source appears in the list and can be chosen in the details of a tag.

![Form of a new data source](../../assets-en/sources-de-donnees/source-nouvelle.png){ width=700 }

!!! info

    A source added here is only used to classify tags: it does not bring any value by itself. The outside program writes the values. To add a new type of interface, contact technical support.

## Edit a source

1.  Click the source in the list. Its details appear below the list;

2.  Make the changes and click **Save**.

![Details of a reserved source](../../assets-en/sources-de-donnees/source-reservee.png){ width=700 }

The fields that can be changed depend on the source:

| Source | Fields that can be changed |
|---|---|
| Not reserved (`External` and the sources you added) | Name and description |
| Reserved | Description |
| Reserved, of the interface type (`OPCUA`, `MQTT`, `OpenWeather`) | Description and systemd service |

!!! warning

    The **systemd service** of an interface is used to name the service of new instances. Change it only at the request of technical support. The existing instances keep their service.

## Delete a source

Only a source that is not reserved, and that no tag and no instance uses, can be deleted.

1.  Click the source in the list;

2.  Click **Delete** and confirm.

If the source is in use, the button is replaced by "Cannot be deleted", with the number of tags and instances. First give these tags another source, on the [Tags](tags.md) page.

## Error messages

| Message | What to do |
|---|---|
| "This name is reserved for uHistorian." | Choose a name other than those of the reserved sources |
| "A data source already has this name." | Choose another name. Upper and lower case do not matter: `Laboratory` and `laboratory` are the same name |
| "Expected form: name@.service" | Correct the **systemd service**, for example `uhmqtt@.service` |
