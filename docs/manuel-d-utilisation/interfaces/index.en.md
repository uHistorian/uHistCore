# Interfaces

An interface receives data from an outside source, or sends data to it, and runs continuously on the uHistorian server. The available interfaces are:

| Interface | Role |
|---|---|
| [MQTT](mqtt/index.md) | Receives the measurements published on an MQTT broker, for example by IoT devices |
| [MQTT - EcoFlow](mqtt/mqtt-ecoflow.md) | Receives the data of EcoFlow batteries |
| [OPC-UA](opc-ua/index.md) | Introduces the OPC UA standard and the difference between the client and the server |
| [OPC-UA - Client](opc-ua/opc-ua-client.md) | Reads the values of an OPC UA server, for example a programmable controller |
| [OPC-UA - Server](opc-ua/opc-ua-serveur.md) | Publishes the uHistorian tags to OPC UA clients |
| [OpenWeather](openweather.md) | Reads the weather conditions of one or more locations |

They are all configured in the same way, on the **Interfaces** page of the site. This page of the manual describes what they have in common; the settings specific to each one are on its own page.

!!! info

    The program of each interface is installed on the uHistorian server by technical support. After that, everything is done on the **Interfaces** page.

The sections of this page are as follows:

- [The list of interfaces](#the-list-of-interfaces)

- [Add an instance](#add-an-instance)

    - [The fields](#the-fields)

- [The configuration (JSON)](#the-configuration-json)

- [Password](#password)

- [Service](#service)

- [Edit an instance](#edit-an-instance)

- [Delete an instance](#delete-an-instance)

- [Monitor an interface](#monitor-an-interface)

## The list of interfaces

Click **Interfaces** in the main menu. You need access to the configuration.

Each row is an **instance**: one connection, with its configuration, its password and its own service on the server. You can have several instances of the same type, for example one per OPC UA server to read.

[![List of the instances on the Interfaces page](../../assets-en/interfaces/commun/interfaces-liste.png){ width=1000 }](../../assets-en/interfaces/commun/interfaces-liste.png)

| Column | Meaning |
|---|---|
| Name | Name of the instance. Click it to edit the instance |
| Source | Type of interface: `MQTT`, `OPCUA` or `OpenWeather` |
| Mode | How the instance works, depending on the type |
| Address | Broker, OPC UA server or weather locations |
| Service | Name of the service, its state ("running", "stopped", "failed") and whether it starts with the server ("starts at boot") |
| Active | Yes or No |
| Password | "set", "not set" or "none (anonymous)". The password itself is never shown in the list |

## Add an instance

1.  Click the **Add** button, below the list;

2.  Fill in the fields, the configuration and, if needed, the password (see the following sections);

3.  Click the **Save** button. If there is an error, nothing is saved and the problem is explained in red;

4.  Open the instance again from the list and, in the **Service** panel, click **Enable and start**.

[![Form of a new interface](../../assets-en/interfaces/commun/interface-nouvelle.png){ width=1000 }](../../assets-en/interfaces/commun/interface-nouvelle.png)

### The fields

| Field | Description |
|---|---|
| Instance name | Unique name, for example `MQTT_Cottage`: letters without accents, digits, `_` and `.` (not first). A name created before this rule can be kept as is |
| Data source | Type of interface (see [Data sources](../configuration/sources-de-donnees.md)). The choice brings up the possible modes and the help of the configuration |
| Mode | How the instance works, explained on the page of each interface |
| Active | `Yes` for an instance in use. An inactive instance cannot start |
| systemd service | Name of the service on the server. Leave it empty: it is derived from the name of the instance (e.g. `uhmqtt@MQTT_Cottage.service`) |
| Configuration (JSON) | Settings of the connection (see below) |
| Password | See [Password](#password) |

!!! warning

    The service finds its configuration by the name of the instance. Avoid renaming an instance that is already in service.

## The configuration (JSON)

The settings of the connection are written in JSON, a simple text format:

```json
{
    "Key1": "a text",
    "Key2": 1000,
    "List": [
        {"Name": "first"},
        {"Name": "second"}
    ]
}
```

- The whole is between braces `{ }`; a list is between square brackets `[ ]`;
- The names of the keys and the texts are between double quotes; numbers have none;
- A comma separates the items, with no comma after the last one;
- The keys are case-sensitive.

The help below the field lists the keys of the type of interface chosen. The easiest way is to copy the example from the page of the interface and adapt it.

When you save, the page checks the configuration. A writing error is explained with the line and the column to correct, for example:

> Invalid JSON: comma after the last element (line 4, column 22) — remove it.

## Password

The password (or the API key, for OpenWeather) is **never** written in the JSON configuration: the page refuses it. It is typed in the **Password** panel.

![Password panel](../../assets-en/interfaces/commun/interface-mot-de-passe.png){ width=460 }

1.  Type the password, then type it again in **Confirm**. The eye shows what was just typed;

2.  Click **Save** and confirm. The password is encrypted in the database;

3.  In the **Service** panel, click **Restart** so that the interface uses it.

Good to know:

- To keep the current password, leave both fields empty;
- Typing a password requires a secure connection (HTTPS) to the site;
- If the configuration names no account, the connection is anonymous and no password is accepted;
- The **Show the saved password** button asks again for the password of your uHistorian account. Each display is recorded in the log.

## Service

Each instance runs in its own service. The **Service** panel appears when you open an instance that is already saved. It shows the state of the service and lets you control it.

![Service panel](../../assets-en/interfaces/commun/interface-service.png){ width=460 }

| Button | Effect |
|---|---|
| Start | Starts the service now |
| Enable and start | Starts the service now and each time the server starts. This is the button to use for a new instance |
| Restart | Stops the service and starts it again |
| Stop | Stops the service: the interface no longer receives data |
| Enable at boot | The service will start with the server; it is not started now |
| Disable at boot | The service will not start again after a server restart |

!!! info

    The interface reads its configuration when it starts. After any change to the configuration or the password, click **Restart**.

After a start, the page watches the service for a few seconds. If the configuration, the account or the password is refused, the service stops at once and the page says so. It does not restart by itself: correct the problem, then click **Restart**.

## Edit an instance

1.  Click the name of the instance in the list;

2.  Make the changes and click **Save**;

3.  Open the instance again and click **Restart** in the **Service** panel.

## Delete an instance

Only an inactive instance can be deleted.

1.  Open the instance and, in the **Service** panel, click **Stop**, then **Disable at boot**;

2.  Set **Active** to `No` and click **Save**;

3.  Open the instance again and click **Delete**, at the bottom right;

4.  The page shows the number of tags linked to the instance. Click **Delete** to confirm or **Cancel**.

The configuration and the password are lost. The tags and their history are kept, but are no longer updated until another instance takes them over.

## Monitor an interface

- The **Interfaces** page shows the state of each service;
- The [Tags](../configuration/tags.md) page and Dataview show the values received. On the **Tags** page, the **Interface instance** list lets you show only the tags of one instance;
- The [Messages](../configuration/messages.md) page contains the starts and the errors of the interfaces. In the **Program** field, choose `<All types>`; the **Program** column then shows `MQTT`, `OPCUA` or `OpenWeather`.

| Situation | What to do |
|---|---|
| Service "failed", or stopped right after the start | Read the error on the **Messages** page, correct the configuration or the password, then **Restart** |
| Password "not set" | Type it in the **Password** panel, then **Restart** |
| Service "running", but no values | Check the address, the topics or the tags, and that **Scan** is `On` for the tags |
| "HTTPS is required to type a password" | Open the site with an `https://` address. If the browser shows a warning, see [Website certificate](../maintenance/certificat-du-site-web.md) |
| "unknown state", or no button in the **Service** panel | Contact technical support |
