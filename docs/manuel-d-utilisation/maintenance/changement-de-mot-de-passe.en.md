# Changing a password

Each user can change their own password from the uHistorian home page.

The sections of this page are as follows:

- [Changing your password](#changing-your-password)

- [Password rules](#password-rules)

- [Resetting a lost password](#resetting-a-lost-password)

## Changing your password

1.  At the top of the home page, click **Password**.

    ![Home page, Password button](../../assets-en/changement-de-mot-de-passe/accueil.png){ width=720 }

2.  Enter the new password in **Password**, then enter it a second time in **Confirm Password**.

    ![New password form](../../assets-en/changement-de-mot-de-passe/nouveau-mot-de-passe.png){ width=720 }

3.  Click **Apply**.

Once the new password has been saved, the application returns to the home page.

## Password rules

The password must:

- contain at least 8 characters;
- not be made up of digits only;
- not be a commonly used password;
- not be too similar to the username, first name or last name.

If a rule is not met, or if the two passwords are different, a message in red says so and the old password stays in effect.

![Message shown when the passwords don't match](../../assets-en/changement-de-mot-de-passe/message-erreur.png){ width=720 }

## Resetting a lost password

A lost password, even an administrator's, is reset directly on the uHistorian Linux server. You need an account that is allowed to use `sudo`; otherwise, contact technical support.

1.  Open a session on the server, for example with SSH.

2.  Go to the web site folder:

    ```bash
    cd /UHist/WEB/UHist
    ```

3.  Run the following command, replacing `username` with the username of the account:

    ```bash
    sudo -u www-data /UHist/WEB/venv/bin/python manage.py changepassword username
    ```

4.  Enter the new password, then enter it again. Nothing is displayed while you type; this is normal. The same rules apply.

5.  The message `Password changed successfully` confirms the change. The user can sign in right away with the new password.
