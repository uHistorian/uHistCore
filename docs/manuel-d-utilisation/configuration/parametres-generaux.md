# Paramètres généraux

Le but de l'écran est de configurer les paramètres généraux de la passerelle uHistorian incluant les références du client (nom du client, coordonnées du site, etc.), les liens de communication externes, la surveillance des dispositifs (*watchdog*) et certains paranmètre d’utilisation de uHistorian. Les interfaces (MQTT, OPC-UA, OpenWeather) se configurent dans la page [Interfaces](../interfaces/index.md). Le menu **Sources de données** est décrit dans sa [propre page](sources-de-donnees.md).

![Capture d’écran](../../assets/parametres-generaux/image-20220418-150658.png){ width=387 }

## Guide étape par étape

Les fonctions pour la configuration des paramètres de sont les suivantes:

- [Définition et coordonnées du site](#definition-et-coordonnees-du-site)

- [Configuration courriel](#configuration-courriel)

- [Notifications sur les erreurs de fonctionnement du système (watchdog)](#notifications-sur-les-erreurs-de-fonctionnement-du-systeme-watchdog)

- [Liste des destinataires](#liste-des-destinataires)

    - [Fournisseur de notifications](#fournisseur-de-notifications)

    - [Recevoir les notifications avec Pushover](#recevoir-les-notifications-avec-pushover)

    - [Retirer un destinataire](#retirer-un-destinataire)

## Définition et coordonnées du site

Cette section permet de définir le site ainsi que ses coordonnées.

![Capture d’écran](../../assets/parametres-generaux/image-20220418-151703.png){ width=340 }

1.  Cliquer sur la section Site dans le menu de gauche;

2.  Remplir les champs demandé à l'écran;

3.  Entrer les coordonnées Longitude et Latitude en format décimal;

4.  Le champ “Tag préfixe” est composé d’un maximum de 5 caractères et sont apposés au début de chaque tag créé en mode “automatique”;

5.  Le nombre de dispositifs maximum et le nombre de tag maximum qui peuvent être hébergés par la passerelle sont également affichés à l'écran;

6.  **Toujours cliquer sur le bouton de sauvegarde pour enregistrer les changements que vous avez apporter à l'écran**.

## Configuration courriel

![Capture d’écran](../../assets/parametres-generaux/image-20220419-010419.png){ width=340 }

Ces champs contiennent les paramètres d'envois de courriel.

1.  Courriel de:  L'adresse courriel de l'expéditeur.  Mettre une adresse qui existe réellement, car il se peut que certains serveurs rejettent les courriels envoyés;

2.  SMTP Serveur:  Serveur de courriel SMTP qui relai les courriels envoyés;

3.  SMTP Port:  Port de communication SMTP. Les ports supportés sont 465 ety 587;

4.  SMTP Utilisateur:  Nom du compte utilisateur SMTP;

5.  SMTP Mot de passe:  Mot de passer de l'utilisateur SMTP;

6.  **Toujours cliquer sur le bouton de sauvegarde pour enregistrer les changements que vous avez apporter à l'écran.**

## Notifications sur les erreurs de fonctionnement du système (watchdog)

Cette section, **WatchDog** dans le menu de gauche, permet de configurer le Watchdog. Cette fonction surveille la communication avec les dispositifs actifs et la mise à jour des tags. Elle avertit les contacts dont la case **Envoyer Mess Erreur** est cochée.

![Section WatchDog de la page Paramètres](../../assets/parametres-generaux/watchdog.png){ width=700 }

1.  **Objet** : sujet du courriel envoyé par le Watchdog ;

2.  **Message** : contenu de ce courriel ;

3.  **SMS Topic** : texte du message SMS ;

4.  **Fréquence d'exécution** : âge, en minutes, à partir duquel un dispositif ou un tag est considéré en panne. C'est aussi le délai entre deux rappels ;

5.  **Valider Dispositifs** : surveille les dispositifs. On peut vouloir cesser cette surveillance s'ils sont sur le réseau cellulaire ou si aucun dispositif n'est installé ;

6.  **Valider Tags** : surveille les tags mesurés et calculés, et ceux du serveur (voir [Métriques du serveur](../maintenance/metriques-du-serveur.md)). Un tag dont le **Scan** est à `Off` n'est pas surveillé ;

7.  **Toujours cliquer sur le bouton de sauvegarde pour enregistrer les changements**, puis demander au support technique de redémarrer le Watchdog : il lit ces réglages à son démarrage seulement.

Pour une panne, le Watchdog envoie :

| Message | Quand |
|---|---|
| Alerte | Au début de la panne, puis quand un autre tag ou dispositif tombe en panne |
| Rappel | Tant que la panne dure, selon la **Fréquence d'exécution** |
| Retour à la normale | Quand plus aucun tag surveillé n'est en panne. Il en va de même, à part, pour les dispositifs |

!!! info

    Le message de retour à la normale est toujours en anglais : `Tags back to NORMAL` ou `Devices back to NORMAL`.

## Liste des destinataires

Cette section, **Contacts** dans le menu de gauche, contient toutes les personnes qui peuvent recevoir les notifications et les messages du Watchdog.

![Section Contacts de la page Paramètres, avec un contact Pushover](../../assets/parametres-generaux/contacts.png){ width=700 }

1.  Pour ajouter un contact, cliquer sur le bouton **+**. Pour modifier un contact, cliquer sur sa ligne dans la liste. Les champs apparaissent sous la liste ;

2.  Entrer le **Nom** et l'adresse **Courriel**. Pour que la personne ne reçoive pas de courriel, laisser l'adresse vide ;

3.  Cocher **Envoyer Mess Erreur** si la personne doit recevoir les messages du Watchdog ;

4.  Choisir le **Fournisseur de notifications** (voir ci-dessous). Les champs à remplir et l'aide changent selon ce choix ;

5.  Cliquer sur le bouton de sauvegarde. La liste est mise à jour.

### Fournisseur de notifications

Le fournisseur décide de la façon dont la personne est avertie :

| Fournisseur | À remplir | Ce que la personne reçoit |
|---|---|---|
| Aucun (courriel seulement) | Courriel | Un courriel |
| Nom d'un opérateur, par exemple Bell Mobility, Fido, Koodo, Rogers ou Telus | Cellulaire | Un SMS, envoyé par la passerelle de l'opérateur, et le courriel |
| Modem cellulaire du serveur | Cellulaire, de 10 à 15 chiffres | Un SMS envoyé par le modem du serveur, sans courriel. Le serveur doit avoir un modem |
| Pushover | Clé utilisateur | Une notification sur le téléphone, et le courriel |

Le champ **Cellulaire** indique `Obligatoire` quand le fournisseur en a besoin. Sinon, il est facultatif.

### Recevoir les notifications avec Pushover

[Pushover](https://pushover.net) est une application pour iPhone et Android. Une alerte urgente y sonne jusqu'à ce qu'on la confirme.

1.  Installer l'application Pushover sur le téléphone et créer un compte ;

2.  Sur l'iPhone, autoriser les **alertes critiques** de Pushover pour qu'une urgence sonne même en mode silencieux ;

3.  Sur le site de Pushover, copier la clé **User Key** : 30 lettres et chiffres ;

4.  Dans la fiche du contact, choisir `Pushover`, coller la clé dans **Clé utilisateur** et sauvegarder.

La clé est chiffrée dans la base de données. Ensuite, le champ reste vide : le laisser ainsi garde la clé enregistrée, et y écrire une nouvelle clé la remplace. Choisir un autre fournisseur efface la clé à la sauvegarde. Le bouton **Afficher la clé enregistrée** redemande le mot de passe de votre compte uHistorian.

!!! info

    Le serveur doit d'abord être préparé pour Pushover par le support technique. Le texte des alertes passe par Internet et par les serveurs de Pushover.

L'effet de la priorité d'une notification est décrit dans [Messages reçus et priorité](notifications-et-gestion-des-evenements.md#messages-recus-et-priorite).

### Retirer un destinataire

1.  Pour retirer un destinataire, le choisir dans la liste;

2.  Cliquer sur le bouton **Effacer** (poubelle) qui apparaît dans la section d'édition du destinataire;

3.  Un message seras affiché pour confirmer l'effacement, cliquer sur **Confirmer** ou **Fermer**;

4.  Confirmer effaceras le destinataire;

5.  Fermer annuleras l'effacement.
