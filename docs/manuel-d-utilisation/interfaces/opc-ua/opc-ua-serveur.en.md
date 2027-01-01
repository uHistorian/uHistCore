# OPC-UA - Server

The OPC-UA Server interface publishes the value of all the active tags (**Scan** set to `On`) of uHistorian, whatever their source. An OPC UA client can read them or subscribe to them, but not change them: they are **read-only**.

Adding an instance, the password and the service buttons are described on the [Interfaces](../index.md) page.

The sections of this page are as follows:

- [Configuration of the instance](#configuration-of-the-instance)

- [Connecting a client](#connecting-a-client)

- [Testing with an OPC UA client on Windows](#testing-with-an-opc-ua-client-on-windows)

- [Common problems](#common-problems)

## Configuration of the instance

Choose the `OPCUA` data source and the `server` mode. A single instance is enough.

[![Form of the OPC-UA Server instance](../../../assets-en/interfaces/opc-ua-serveur/opcua-serveur-formulaire.png){ width=1000 }](../../../assets-en/interfaces/opc-ua-serveur/opcua-serveur-formulaire.png)

Example:

```json
{
    "Endpoint": "opc.tcp://0.0.0.0:48410/uhistorian/",
    "Username": "opc_account",
    "ScanRate": 1000
}
```

| Key | Required | Description |
|---|---|---|
| `Endpoint` | Yes | Listening address: `opc.tcp://0.0.0.0:<port>/<path>/`. Keep `0.0.0.0`: the server then answers on all its network addresses |
| `Username` | No | Account that the clients must provide; its password is typed in the **Password** panel. Anonymous connections are then refused. Without `Username`, all the clients connect anonymously |
| `ScanRate` | No | Update period of the published values, in milliseconds, from 100 to 3,600,000 (1000 by default) |
| `SecurityMode` | No | `None` only |

A tag that is added, or whose **Scan** is changed, is published or removed automatically, without restarting the service.

## Connecting a client

| Client setting | Value |
|---|---|
| Address | `opc.tcp://<address of the uHistorian server>:48410/uhistorian/` (the port and the path of the `Endpoint`) |
| Security | `None` |
| Authentication | The account and the password of the instance, or anonymous if it has no account |

All the tags are in the **Objects | uHObject** folder and have their uHistorian name. A tag that has not received any value yet is published with the status `BadWaitingForInitialData`.

!!! warning

    The port of the server must be open in the firewall of the uHistorian server: contact technical support. The exchanges are not encrypted: do not make this port accessible from the Internet.

## Testing with an OPC UA client on Windows

We recommend **Prosys OPC UA Browser**, available at <https://www.prosysopc.com/>. Other clients also work, such as the one from [Integration Objects](https://www.integrationobjects.com).

1.  Create a connection to the address of the previous table, with the security `None`;

2.  Provide the account and the password of the instance, if it has one;

3.  Open **Objects | uHObject**: all the active tags appear:

    [![uHistorian tags in Prosys OPC UA Browser](../../../assets/interfaces/opc-ua-serveur/prosys-browser.png){ width=1000 }](../../../assets/interfaces/opc-ua-serveur/prosys-browser.png)

4.  Select the tags to follow: their values and their time are updated.

## Common problems

| Situation | Probable cause |
|---|---|
| The client does not connect | Service stopped, port closed in the firewall, or wrong address (do not use `0.0.0.0` in the client) |
| The client is refused | Wrong account or password, anonymous connection although the instance has an account, or security other than `None` |
| A tag does not appear | Its **Scan** is set to `Off` |
