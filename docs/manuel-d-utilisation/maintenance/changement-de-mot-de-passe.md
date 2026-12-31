# Changement de mot de passe

Chaque utilisateur peut changer son propre mot de passe à partir de la page d’accueil d’uHistorian.

Les sections de cette page sont les suivantes :

- [Changer son mot de passe](#changer-son-mot-de-passe)

- [Règles à respecter](#regles-a-respecter)

- [Réinitialiser un mot de passe perdu](#reinitialiser-un-mot-de-passe-perdu)

## Changer son mot de passe

1.  Dans le haut de la page d’accueil, cliquer sur **Mot de passe**.

    ![Page d’accueil, bouton Mot de passe](../../assets/changement-de-mot-de-passe/accueil.png){ width=720 }

2.  Entrer le nouveau mot de passe dans **Mot de passe**, puis l’entrer une deuxième fois dans **Confirme mot de passe**.

    ![Formulaire du nouveau mot de passe](../../assets/changement-de-mot-de-passe/nouveau-mot-de-passe.png){ width=720 }

3.  Cliquer sur **Appliquer**.

Quand le nouveau mot de passe est enregistré, l’application revient à la page d’accueil.

## Règles à respecter

Le mot de passe doit :

- contenir au moins 8 caractères ;
- ne pas être composé uniquement de chiffres ;
- ne pas être un mot de passe trop courant ;
- ne pas trop ressembler au nom d’utilisateur, au prénom ou au nom.

Si une règle n’est pas respectée, ou si les deux mots de passe sont différents, un message en rouge l’indique et l’ancien mot de passe reste en vigueur.

![Message affiché quand les mots de passe ne sont pas identiques](../../assets/changement-de-mot-de-passe/message-erreur.png){ width=720 }

## Réinitialiser un mot de passe perdu

Un mot de passe perdu, même celui d’un administrateur, se réinitialise directement sur le serveur Linux d’uHistorian. Il faut un compte qui a le droit d’utiliser `sudo` ; sinon, communiquez avec le support technique.

1.  Ouvrir une session sur le serveur, par exemple avec SSH.

2.  Aller dans le dossier du site web :

    ```bash
    cd /UHist/WEB/UHist
    ```

3.  Lancer la commande suivante, en remplaçant `utilisateur` par le nom d’utilisateur du compte :

    ```bash
    sudo -u www-data /UHist/WEB/venv/bin/python manage.py changepassword utilisateur
    ```

4.  Entrer le nouveau mot de passe, puis l’entrer de nouveau. Rien ne s’affiche pendant la saisie, c’est normal. Les mêmes règles s’appliquent.

5.  Le message `Password changed successfully` confirme le changement. L’utilisateur peut se connecter tout de suite avec le nouveau mot de passe.
