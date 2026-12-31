# Certificat du site web

Le site uHistorian utilise une connexion sécurisée (HTTPS) avec un certificat autosigné, créé sur votre serveur. Tant que ce certificat n'est pas installé sur un poste, le navigateur affiche un avertissement, par exemple « Votre connexion n'est pas privée ».

Le certificat s'installe une seule fois par poste Windows.

## Récupérer le certificat

Le certificat est sur le serveur uHistorian :

`/etc/ssl/uhistorian/uhistorian.crt`

Si vous n'avez pas de compte sur le serveur, demandez le fichier et son empreinte à votre administrateur, puis passez à la vérification.

Sinon, ouvrir PowerShell sur le poste et copier le fichier dans le dossier **Téléchargements**, en remplaçant `<compte>` et `<serveur>` par votre compte et par l'adresse du serveur :

```powershell
scp "<compte>@<serveur>:/etc/ssl/uhistorian/uhistorian.crt" "$env:USERPROFILE\Downloads"
```

!!! warning "Ne jamais copier la clé privée"

    Le même dossier contient le fichier `uhistorian.key`. C'est la clé privée du serveur : elle ne doit jamais en sortir.

## Vérifier le certificat

Un certificat installé comme autorité de confiance est accepté par tout le poste. S'assurer d'abord que c'est bien celui du serveur.

1.  Sur le poste, afficher l'empreinte du fichier :

    ```powershell
    (Get-PfxCertificate "$env:USERPROFILE\Downloads\uhistorian.crt").Thumbprint
    ```

2.  Sur le serveur, afficher l'empreinte du certificat, ou la demander à l'administrateur :

    ```bash
    openssl x509 -in /etc/ssl/uhistorian/uhistorian.crt -noout -fingerprint -sha1
    ```

3.  Comparer les deux. Elles doivent être identiques, sans tenir compte des deux-points. Sinon, ne pas installer le certificat.

## Installer le certificat dans Windows

Il faut être administrateur du poste.

1.  Double-cliquer sur `uhistorian.crt`, puis cliquer sur **Installer un certificat** ;

2.  Choisir **Ordinateur local**, puis **Suivant** ;

3.  Choisir **Placer tous les certificats dans le magasin suivant**, puis **Parcourir** ;

4.  Choisir **Autorités de certification racines de confiance**, puis terminer l'assistant ;

5.  Fermer toutes les fenêtres du navigateur, puis ouvrir de nouveau le site uHistorian. L'avertissement ne doit plus apparaître.

!!! info "Firefox"

    Firefox peut demander sa propre importation : dans ses paramètres, chercher « certificats », cliquer sur **Afficher les certificats**, puis importer le fichier dans l'onglet **Autorités**.

## En cas de problème

| Problème | Solution |
|---|---|
| « Permission denied » pendant la copie | Vérifier le compte et le mot de passe. S'ils sont bons, demander le fichier à l'administrateur |
| L'avertissement reste après l'installation | Fermer complètement le navigateur, puis vérifier que le certificat est dans **Autorités de certification racines de confiance** |
| L'avertissement reste avec une adresse seulement | Le certificat ne vaut que pour les noms et les adresses qui y sont inscrits. Les voir en ouvrant le fichier, onglet **Détails**, champ **Autre nom de l'objet**, et utiliser l'un d'eux |
| L'avertissement revient sur tous les postes | Le certificat a peut-être expiré ou été remplacé. Récupérer le nouveau et l'installer |

Pour ajouter une adresse au certificat ou le renouveler, communiquer avec le support technique.
