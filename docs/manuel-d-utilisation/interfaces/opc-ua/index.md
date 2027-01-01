# OPC-UA

OPC UA (*Unified Architecture*) est une norme d'échange de données industrielles, offerte par la plupart des automates programmables et des systèmes de supervision. uHistorian peut l'utiliser dans les deux sens :

- [OPC-UA - Client](opc-ua-client.md) : uHistorian **lit** les valeurs d'un serveur OPC UA et les enregistre dans des tags ;
- [OPC-UA - Serveur](opc-ua-serveur.md) : uHistorian **publie** ses tags, que d'autres logiciels peuvent lire.

![Logo de la fondation OPC](../../../assets/interfaces/opc-ua/opc-fondation.jpg){ width=241 }

Les deux se configurent dans la page [Interfaces](../index.md), avec la source de données `OPCUA`. C'est le mode qui les distingue :

| Mode | Rôle |
|---|---|
| `polling` | Client : lit les valeurs à intervalle régulier |
| `subscription` | Client : le serveur OPC UA envoie les changements de valeur |
| `server` | Serveur : publie les tags de uHistorian |

!!! warning

    Le chiffrement et les certificats OPC UA ne sont pas encore pris en charge (sécurité `None` seulement). Utiliser ces interfaces sur un réseau local de confiance, jamais directement sur Internet.
