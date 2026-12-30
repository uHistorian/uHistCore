# OPC-UA

OPC UA (*Unified Architecture*) is an industrial data exchange standard, offered by most programmable controllers and supervision systems. uHistorian can use it in both directions:

- [OPC-UA - Client](opc-ua-client.md): uHistorian **reads** the values of an OPC UA server and records them in tags;
- [OPC-UA - Server](opc-ua-serveur.md): uHistorian **publishes** its tags, which other software can read.

![Logo of the OPC Foundation](../../../assets-en/opc-ua/opc-fondation.jpg){ width=241 }

Both are configured on the [Interfaces](../index.md) page, with the `OPCUA` data source. The mode makes the difference:

| Mode | Role |
|---|---|
| `polling` | Client: reads the values at regular intervals |
| `subscription` | Client: the OPC UA server sends the value changes |
| `server` | Server: publishes the uHistorian tags |

!!! warning

    OPC UA encryption and certificates are not supported yet (security `None` only). Use these interfaces on a trusted local network, never directly on the Internet.
