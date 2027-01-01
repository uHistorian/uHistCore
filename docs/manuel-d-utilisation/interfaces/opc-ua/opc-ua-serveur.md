# OPC-UA - Serveur

L'interface OPC-UA Serveur publie la valeur de tous les tags actifs (**Scan** à `On`) de uHistorian, quelle que soit leur source. Un client OPC UA peut les lire ou s'y abonner, mais pas les modifier : ils sont en **lecture seule**.

L'ajout d'une instance, le mot de passe et les boutons du service sont décrits dans la page [Interfaces](../index.md).

Les sections de cette page sont les suivantes :

- [Configuration de l'instance](#configuration-de-linstance)

- [Connexion d'un client](#connexion-dun-client)

- [Essais avec un client OPC UA sur Windows](#essais-avec-un-client-opc-ua-sur-windows)

- [Problèmes fréquents](#problemes-frequents)

## Configuration de l'instance

Choisir la source de données `OPCUA` et le mode `server`. Une seule instance suffit.

[![Formulaire de l'instance OPC-UA Serveur](../../../assets/interfaces/opc-ua-serveur/opcua-serveur-formulaire.png){ width=1000 }](../../../assets/interfaces/opc-ua-serveur/opcua-serveur-formulaire.png)

Exemple :

```json
{
    "Endpoint": "opc.tcp://0.0.0.0:48410/uhistorian/",
    "Username": "compte_opc",
    "ScanRate": 1000
}
```

| Clé | Obligatoire | Description |
|---|---|---|
| `Endpoint` | Oui | Adresse d'écoute : `opc.tcp://0.0.0.0:<port>/<chemin>/`. Garder `0.0.0.0` : le serveur répond alors sur toutes ses adresses réseau |
| `Username` | Non | Compte que les clients doivent fournir ; son mot de passe se saisit dans le panneau **Mot de passe**. Les connexions anonymes sont alors refusées. Sans `Username`, tous les clients se connectent de façon anonyme |
| `ScanRate` | Non | Période de mise à jour des valeurs publiées, en millisecondes, de 100 à 3 600 000 (1000 par défaut) |
| `SecurityMode` | Non | `None` seulement |

Un tag ajouté, ou dont on change **Scan**, est publié ou retiré automatiquement, sans redémarrer le service.

## Connexion d'un client

| Paramètre du client | Valeur |
|---|---|
| Adresse | `opc.tcp://<adresse du serveur uHistorian>:48410/uhistorian/` (le port et le chemin de l'`Endpoint`) |
| Sécurité | `None` |
| Authentification | Le compte et le mot de passe de l'instance, ou anonyme si elle n'a pas de compte |

Tous les tags sont dans le dossier **Objects | uHObject** et portent leur nom uHistorian. Un tag qui n'a encore reçu aucune valeur est publié avec le statut `BadWaitingForInitialData`.

!!! warning

    Le port du serveur doit être ouvert dans le pare-feu du serveur uHistorian : communiquer avec le support technique. Les échanges ne sont pas chiffrés : ne pas rendre ce port accessible depuis Internet.

## Essais avec un client OPC UA sur Windows

Nous recommandons **Prosys OPC UA Browser**, disponible sur <https://www.prosysopc.com/>. D'autres clients fonctionnent aussi, comme celui d'[Integration Objects](https://www.integrationobjects.com).

1.  Créer une connexion vers l'adresse du tableau précédent, avec la sécurité `None` ;

2.  Fournir le compte et le mot de passe de l'instance, s'il y en a un ;

3.  Ouvrir **Objects | uHObject** : tous les tags actifs apparaissent :

    [![Tags de uHistorian dans Prosys OPC UA Browser](../../../assets/interfaces/opc-ua-serveur/prosys-browser.png){ width=1000 }](../../../assets/interfaces/opc-ua-serveur/prosys-browser.png)

4.  Sélectionner les tags à suivre : leurs valeurs et leur heure se mettent à jour.

## Problèmes fréquents

| Situation | Cause probable |
|---|---|
| Le client ne se connecte pas | Service arrêté, port fermé dans le pare-feu, ou adresse inexacte (ne pas utiliser `0.0.0.0` dans le client) |
| Le client est refusé | Compte ou mot de passe inexact, connexion anonyme alors que l'instance a un compte, ou sécurité autre que `None` |
| Un tag n'apparaît pas | Son **Scan** est à `Off` |
