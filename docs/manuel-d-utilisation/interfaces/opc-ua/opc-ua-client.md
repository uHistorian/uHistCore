# OPC-UA - Client

L'interface OPC-UA Client lit les données d'un serveur OPC UA et les enregistre dans des tags de uHistorian.

Une instance se connecte à **un seul** serveur OPC UA : il faut donc une instance par serveur à lire. L'ajout d'une instance, le mot de passe et les boutons du service sont décrits dans la page [Interfaces](../index.md).

Les sections de cette page sont les suivantes :

- [Configuration de l'instance](#configuration-de-linstance)

- [Configuration des tags](#configuration-des-tags)

    - [Adresse OPC UA](#adresse-opc-ua)

    - [À savoir](#a-savoir)

- [Problèmes fréquents](#problemes-frequents)

- [Essais avec un simulateur](#essais-avec-un-simulateur)

## Configuration de l'instance

Choisir la source de données `OPCUA`, puis le mode :

- `polling` : l'interface lit tous ses tags à chaque période (`ScanRate`) ;
- `subscription` : l'interface s'abonne aux tags et le serveur OPC UA envoie les changements. Une valeur qui ne change pas est quand même réécrite à chaque période : l'archivage et les totalisateurs fonctionnent comme en mode `polling`.

[![Formulaire d'une instance OPC-UA Client](../../../assets/interfaces/opc-ua-client/opcua-client-formulaire.png){ width=1000 }](../../../assets/interfaces/opc-ua-client/opcua-client-formulaire.png)

Exemple :

```json
{
    "ServerUrl": "opc.tcp://serveur-opc:4840/",
    "Username": "compte_opc",
    "ScanRate": 1000
}
```

| Clé | Obligatoire | Description |
|---|---|---|
| `ServerUrl` | Oui | Adresse du serveur OPC UA : `opc.tcp://<nom ou adresse IP>:<port>[/chemin]` |
| `Username` | Non | Compte sur le serveur OPC UA ; son mot de passe se saisit dans le panneau **Mot de passe**. Sans `Username`, la connexion est anonyme : le serveur doit l'accepter |
| `ScanRate` | Non | Période en millisecondes, de 100 à 3 600 000 (1000 par défaut) |
| `SecurityMode` | Non | `None` seulement |

C'est uHistorian qui se connecte au serveur OPC UA : ce dernier doit être joignable depuis le serveur uHistorian.

## Configuration des tags

Contrairement à MQTT et à OpenWeather, cette interface ne crée pas de tags. Une fois l'instance enregistrée, créer un tag pour chaque valeur à lire :

1.  Aller dans la page [Tags](../../configuration/tags.md) et créer un nouveau tag ;

2.  Dans l'onglet **Général**, entrer les paramètres du tag et choisir `OPCUA` dans **Data Source** ;

3.  Choisir l'instance dans la liste **Interface** ;

4.  Entrer l'**Adresse OPC UA** de la valeur sur le serveur (voir ci-dessous) ;

5.  Mettre **Scan** à `On` : seuls ces tags sont lus ;

6.  Entrer les autres paramètres dans les onglets **Signal** et **Archive** ;

7.  Cliquer sur le bouton de sauvegarde.

[![Onglet Général d'un tag OPC UA](../../../assets/interfaces/opc-ua-client/opcua-client-tag.png){ width=1000 }](../../../assets/interfaces/opc-ua-client/opcua-client-tag.png)

### Adresse OPC UA

| Format | Exemple |
|---|---|
| NodeId | `ns=3;i=1004`, `ns=2;s=Temperature_01` |
| NodeId avec le nom complet de l'espace de noms : reste valide si le serveur change ses numéros | `nsu=http://www.prosysopc.com/OPCUA/SimulationNodes/;i=1004` |
| Chemin depuis `Objects` (ancien format) | `2:Realtimedata,2:Tag13` |

Le NodeId se lit dans un client OPC UA, comme Prosys OPC UA Browser, dans les attributs de la valeur. L'adresse compte au plus 100 caractères.

### À savoir

- Un tag ajouté, modifié ou mis à **Scan** `Off` est pris en compte en moins d'une minute, sans redémarrer le service ;
- Les valeurs sont enregistrées comme des nombres. Un booléen devient 0 ou 1 ; un texte est ignoré ;
- Une valeur que le serveur déclare de mauvaise qualité n'est pas enregistrée ;
- Une adresse introuvable est signalée une fois dans la page **Messages**. Les autres tags continuent d'être lus ;
- Si l'instance est supprimée, ses tags ne sont plus lus : leur choisir une autre instance dans la liste **Interface**.

## Problèmes fréquents

| Situation | Cause probable |
|---|---|
| Le service s'arrête au démarrage | Configuration invalide, ou compte ou connexion anonyme refusés par le serveur OPC UA (voir la page **Messages**) |
| Le service est en marche, mais aucune valeur n'arrive | Serveur OPC UA injoignable (l'interface réessaie toutes les 10 secondes), adresse inexacte ou **Scan** à `Off` |

## Essais avec un simulateur

On peut essayer l'interface avec un simulateur de serveur OPC UA. Nous recommandons **Prosys OPC UA Simulation Server**, disponible sur <https://www.prosysopc.com/>.

![Fenêtre du simulateur Prosys](../../../assets/interfaces/opc-ua-client/prosys-simulateur.png){ width=600 }

1.  Installer et démarrer le simulateur sur un poste du réseau ;

2.  Copier l'adresse **Connection Address (UA TCP)** dans `ServerUrl`. Remplacer le nom du poste par son adresse IP si le serveur uHistorian ne le trouve pas ;

3.  Ouvrir le port du simulateur (53530) dans le pare-feu du poste ;

4.  Créer un tag avec l'adresse d'une valeur simulée, par exemple `ns=3;i=1001` (`Counter`) ou `ns=3;i=1004` (`Sinusoid`). Dans le simulateur, l'adresse se lit à la ligne **NodeId** de l'onglet **Objects**, après avoir sélectionné la valeur :

    [![NodeId de la valeur Counter dans le simulateur Prosys](../../../assets/interfaces/opc-ua-client/prosys-nodeid.png){ width=1000 }](../../../assets/interfaces/opc-ua-client/prosys-nodeid.png)

5.  Démarrer l'instance, puis vérifier dans Dataview ou dans la page **Tags** que la valeur change comme dans le simulateur.
