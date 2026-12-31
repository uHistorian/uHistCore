# OPC-UA - Client

The OPC-UA Client interface reads the data of an OPC UA server and records it in uHistorian tags.

An instance connects to **only one** OPC UA server: you therefore need one instance per server to read. Adding an instance, the password and the service buttons are described on the [Interfaces](../index.md) page.

The sections of this page are as follows:

- [Configuration of the instance](#configuration-of-the-instance)

- [Configuration of the tags](#configuration-of-the-tags)

    - [OPC UA address](#opc-ua-address)

    - [Good to know](#good-to-know)

- [Common problems](#common-problems)

- [Testing with a simulator](#testing-with-a-simulator)

## Configuration of the instance

Choose the `OPCUA` data source, then the mode:

- `polling`: the interface reads all its tags at each period (`ScanRate`);
- `subscription`: the interface subscribes to the tags and the OPC UA server sends the changes. A value that does not change is still written again at each period: archiving and totalizers work as in `polling` mode.

[![Form of an OPC-UA Client instance](../../../assets-en/interfaces/opc-ua-client/opcua-client-formulaire.png){ width=1000 }](../../../assets-en/interfaces/opc-ua-client/opcua-client-formulaire.png)

Example:

```json
{
    "ServerUrl": "opc.tcp://opc-server:4840/",
    "Username": "opc_account",
    "ScanRate": 1000
}
```

| Key | Required | Description |
|---|---|---|
| `ServerUrl` | Yes | Address of the OPC UA server: `opc.tcp://<name or IP address>:<port>[/path]` |
| `Username` | No | Account on the OPC UA server; its password is typed in the **Password** panel. Without `Username`, the connection is anonymous: the server must accept it |
| `ScanRate` | No | Period in milliseconds, from 100 to 3,600,000 (1000 by default) |
| `SecurityMode` | No | `None` only |

uHistorian is the one that connects to the OPC UA server: the latter must be reachable from the uHistorian server.

## Configuration of the tags

Unlike MQTT and OpenWeather, this interface does not create tags. Once the instance is saved, create a tag for each value to read:

1.  Go to the [Tags](../../configuration/tags.md) page and create a new tag;

2.  In the **General** tab, enter the parameters of the tag and choose `OPCUA` in **Data Source**;

3.  Choose the instance in the **Interface** list;

4.  Enter the **OPC UA address** of the value on the server (see below);

5.  Set **Scan** to `On`: only these tags are read;

6.  Enter the other parameters in the **Signal** and **Archive** tabs;

7.  Click the save button.

[![General tab of an OPC UA tag](../../../assets-en/interfaces/opc-ua-client/opcua-client-tag.png){ width=1000 }](../../../assets-en/interfaces/opc-ua-client/opcua-client-tag.png)

### OPC UA address

| Format | Example |
|---|---|
| NodeId | `ns=3;i=1004`, `ns=2;s=Temperature_01` |
| NodeId with the full name of the namespace: remains valid if the server changes its numbers | `nsu=http://www.prosysopc.com/OPCUA/SimulationNodes/;i=1004` |
| Path from `Objects` (old format) | `2:Realtimedata,2:Tag13` |

You can read the NodeId in an OPC UA client, such as Prosys OPC UA Browser, in the attributes of the value. The address has at most 100 characters.

### Good to know

- A tag that is added, changed or set to **Scan** `Off` is taken into account in less than a minute, without restarting the service;
- The values are recorded as numbers. A boolean becomes 0 or 1; a text is ignored;
- A value that the server declares to be of bad quality is not recorded;
- An address that cannot be found is reported once on the **Messages** page. The other tags continue to be read;
- If the instance is deleted, its tags are no longer read: choose another instance for them in the **Interface** list.

## Common problems

| Situation | Probable cause |
|---|---|
| The service stops at start-up | Invalid configuration, or account or anonymous connection refused by the OPC UA server (see the **Messages** page) |
| The service is running, but no value arrives | OPC UA server unreachable (the interface tries again every 10 seconds), wrong address or **Scan** set to `Off` |

## Testing with a simulator

You can test the interface with an OPC UA server simulator. We recommend **Prosys OPC UA Simulation Server**, available at <https://www.prosysopc.com/>.

![Window of the Prosys simulator](../../../assets/interfaces/opc-ua-client/prosys-simulateur.png){ width=600 }

1.  Install and start the simulator on a computer of the network;

2.  Copy the **Connection Address (UA TCP)** to `ServerUrl`. Replace the name of the computer with its IP address if the uHistorian server cannot find it;

3.  Open the port of the simulator (53530) in the firewall of the computer;

4.  Create a tag with the address of a simulated value, for example `ns=3;i=1001` (`Counter`) or `ns=3;i=1004` (`Sinusoid`). In the simulator, the address is on the **NodeId** line of the **Objects** tab, after you select the value:

    [![NodeId of the Counter value in the Prosys simulator](../../../assets/interfaces/opc-ua-client/prosys-nodeid.png){ width=1000 }](../../../assets/interfaces/opc-ua-client/prosys-nodeid.png)

5.  Start the instance, then check in Dataview or on the **Tags** page that the value changes as in the simulator.
