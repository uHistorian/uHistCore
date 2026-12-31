# Métriques du serveur

uHistorian mesure chaque minute l'état du serveur sur lequel il est installé : processeur, mémoire et disque. Ces mesures sont enregistrées dans six tags, comme celles d'un dispositif. On peut donc les voir dans Dataview et recevoir une alerte, par exemple avant que le disque soit plein.

Il n'y a rien à configurer pour les mesures : elles sont prises automatiquement. Seules les alertes sont à activer.

Les sections de cette page sont les suivantes :

- [Les six mesures](#les-six-mesures)

- [Voir les mesures dans Dataview](#voir-les-mesures-dans-dataview)

    - [Interpréter les courbes](#interpreter-les-courbes)

- [Recevoir une alerte](#recevoir-une-alerte)

- [Savoir si les mesures s'arrêtent](#savoir-si-les-mesures-sarretent)

- [Problèmes courants](#problemes-courants)

## Les six mesures

| Tag | Mesure | Unité |
|---|---|---|
| `UH:SRV:CpuPct.pv` | Utilisation du processeur, en moyenne depuis la mesure précédente | % |
| `UH:SRV:RamPct.pv` | Mémoire utilisée | % |
| `UH:SRV:DiskTotal.pv` | Taille totale du disque | Go |
| `UH:SRV:DiskUsed.pv` | Espace disque utilisé | Go |
| `UH:SRV:DiskFree.pv` | Espace disque libre | Go |
| `UH:SRV:DiskPct.pv` | Utilisation du disque | % |

!!! info

    - Seul le disque principal du serveur est mesuré. Un disque ajouté ailleurs ne l'est pas ;
    - L'espace utilisé et l'espace libre, additionnés, donnent un peu moins que la taille totale. C'est normal : le système garde une réserve.

## Voir les mesures dans Dataview

1.  Ouvrir [Dataview](../visualisation/dataview-sur-web.md) ;

2.  Dans la liste des affichages, choisir **Serveur uHistorian** ;

3.  Choisir la période. Une semaine ou un mois montre mieux la progression du disque.

[![Affichage Serveur uHistorian dans Dataview, avec les six mesures](../../assets/metriques-du-serveur/dataview-serveur.png){ width=700 }](../../assets/metriques-du-serveur/dataview-serveur.png)

Chaque mesure a son propre axe, de la même couleur que sa courbe. Vérifier l'échelle avant de conclure : une courbe qui semble bondir peut n'avoir varié que d'une fraction de pour cent.

Les six tags sont aussi réunis dans le groupe de tags **Serveur uHistorian**, pour les ajouter à un autre affichage.

### Interpréter les courbes

| Ce qu'on voit | Ce que cela veut dire |
|---|---|
| Courte pointe du processeur | Normal |
| Processeur ou mémoire près de 100 % pendant longtemps | Serveur surchargé. Communiquer avec le support technique |
| Utilisation du disque qui monte lentement | Normal : l'historique s'accumule. À surveiller à partir de 80 % |
| Longue ligne droite, au même moment, sur le processeur et la mémoire | Aucune mesure pendant cette période : le serveur ou le service était arrêté. Dataview relie le dernier point au suivant |

## Recevoir une alerte

Quatre notifications sont fournies. Elles sont **inactives et sans destinataire** au départ : aucune alerte n'est envoyée tant qu'on ne les active pas.

![Les quatre notifications du serveur, inactives](../../assets/metriques-du-serveur/notifications-serveur.png){ width=234 }

| Notification | Condition | Délai |
|---|---|---|
| Serveur : disque presque plein | Disque utilisé à plus de 90 % | Aucun |
| Serveur : disque à surveiller | Disque utilisé à plus de 80 % | Aucun |
| Serveur : mémoire saturée | Mémoire à plus de 90 % | 10 minutes |
| Serveur : processeur saturé | Processeur à plus de 90 % | 15 minutes |

Avec un délai, la condition est vérifiée une seconde fois à la fin du délai. L'alerte est envoyée seulement si elle est encore vraie, ce qui évite les alertes pour une courte pointe.

Pour activer une alerte :

1.  Ouvrir la page **Notifications** de la configuration et cliquer sur la notification ;

2.  Choisir un destinataire dans la liste et cliquer sur le bouton **+** à côté de la liste ;

3.  Cocher la case **Actif** ;

4.  Cliquer sur le bouton **Sauvegarder**. L'icône de la notification devient verte.

Les seuils et les délais peuvent être changés comme ceux de toute autre notification : voir [Notifications et gestion des événements](../configuration/notifications-et-gestion-des-evenements.md).

## Savoir si les mesures s'arrêtent

Si les mesures s'arrêtent, les valeurs restent figées et les quatre notifications ne voient plus rien changer. C'est le Watchdog qui le signale, si l'option **Valider Tags** est cochée dans la section du Watchdog : voir [Paramètres généraux](../configuration/parametres-generaux.md).

Le Watchdog répète son alerte tant que les mesures ne reprennent pas.

!!! warning

    Le Watchdog fonctionne sur le même serveur : il ne peut pas signaler l'arrêt du serveur lui-même.

## Problèmes courants

| Problème | Que faire |
|---|---|
| L'affichage **Serveur uHistorian** ou les tags `UH:SRV` n'existent pas | Les métriques ne sont pas installées sur ce serveur. Communiquer avec le support technique |
| Aucune des six mesures n'est à jour | Communiquer avec le support technique |
| Une seule mesure n'est pas à jour | Dans la page [Tags](../configuration/tags.md), vérifier que le tag est à **Scan On** et que son **Instrument Tag** est la partie du nom située entre `UH:SRV:` et `.pv`, par exemple `CpuPct`. Respecter les majuscules |

!!! info

    Un tag du serveur peut être renommé, mais il ne faut pas changer son **Instrument Tag** : c'est lui qui indique quelle mesure enregistrer.
