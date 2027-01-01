# General settings

The purpose of this screen is to configure the general settings of the uHistorian gateway, including the customer references (customer name, site details, etc.), the external communication links, the device monitoring (*watchdog*) and certain uHistorian usage parameters. Interfaces (MQTT, OPC-UA, OpenWeather) are configured on the [Interfaces](../interfaces/index.md) page. The **Data sources** menu is described on its [own page](sources-de-donnees.md).

![Screenshot](../../assets-en/parametres-generaux/image-20220418-150658.png){ width=387 }

## Step-by-step guide

The functions for configuring the settings are as follows:

- [Site definition and details](#site-definition-and-details)

- [Email configuration](#email-configuration)

- [System operating error notifications (watchdog)](#system-operating-error-notifications-watchdog)

- [List of recipients](#list-of-recipients)

    - [Notification provider](#notification-provider)

    - [Receive notifications with Pushover](#receive-notifications-with-pushover)

    - [Remove a recipient](#remove-a-recipient)

## Site definition and details

This section lets you define the site and its details.

![Screenshot](../../assets-en/parametres-generaux/image-20220418-151703.png){ width=340 }

1.  Click the Site section in the menu on the left;

2.  Fill in the fields requested on screen;

3.  Enter the Longitude and Latitude coordinates in decimal format;

4.  The "Tag prefix" field is made up of a maximum of 5 characters, which are added at the start of every tag created in "automatic" mode;

5.  The maximum number of devices and the maximum number of tags that the gateway can host are also displayed on screen;

6.  **Always click the save button to record the changes you made on the screen**.

## Email configuration

![Screenshot](../../assets-en/parametres-generaux/image-20220419-010419.png){ width=340 }

These fields contain the email sending settings.

1.  Email from: the sender's email address. Use an address that really exists, because some servers may reject the emails sent;

2.  SMTP Server: the SMTP mail server that relays the emails sent;

3.  SMTP Port: the SMTP communication port. The supported ports are 465 and 587;

4.  SMTP User: the name of the SMTP user account;

5.  SMTP Password: the password of the SMTP user;

6.  **Always click the save button to record the changes you made on the screen.**

## System operating error notifications (watchdog)

This section, **WatchDog** in the menu on the left, lets you configure the Watchdog. This function monitors communication with the active devices and the updating of the tags. It notifies the contacts whose **Send Mess Error** box is checked.

![WatchDog section of the Settings page](../../assets-en/parametres-generaux/watchdog.png){ width=700 }

1.  **Subject**: subject of the email sent by the Watchdog;

2.  **Message**: content of this email;

3.  **SMS Topic**: text of the SMS message;

4.  **Execution Frequency**: age, in minutes, from which a device or a tag is considered in fault. It is also the time between two reminders;

5.  **Validate Devices**: monitors the devices. You may want to stop this monitoring if they are on the cellular network or if no device is installed;

6.  **Validate Tag**: monitors the measured and calculated tags, and those of the server (see [Server metrics](../maintenance/metriques-du-serveur.md)). A tag whose **Scan** is `Off` is not monitored;

7.  **Always click the save button to record the changes**, then ask technical support to restart the Watchdog: it reads these settings only when it starts.

For a fault, the Watchdog sends:

| Message | When |
|---|---|
| Alert | At the start of the fault, then when another tag or device goes into fault |
| Reminder | As long as the fault lasts, at the **Execution Frequency** |
| Return to normal | When no monitored tag is in fault any more. The same applies, separately, to the devices |

!!! info

    The return to normal message is always in English: `Tags back to NORMAL` or `Devices back to NORMAL`.

## List of recipients

This section, **Contacts** in the menu on the left, contains all the people who can receive the notifications and the Watchdog messages.

![Contacts section of the Settings page, with a Pushover contact](../../assets-en/parametres-generaux/contacts.png){ width=700 }

1.  To add a contact, click the **+** button. To edit a contact, click its row in the list. The fields appear below the list;

2.  Enter the **Name** and the **Email** address. If the person must not receive emails, leave the address empty;

3.  Check **Send Mess Error** if the person must receive the Watchdog messages;

4.  Choose the **Notification provider** (see below). The fields to fill in and the help change with this choice;

5.  Click the save button. The list is updated.

### Notification provider

The provider decides how the person is notified:

| Provider | To fill in | What the person receives |
|---|---|---|
| None (email only) | Email | An email |
| Name of a carrier, for example Bell Mobility, Fido, Koodo, Rogers or Telus | Cell phone | An SMS, sent through the carrier's gateway, and the email |
| Cellular modem of the server (`Modem cellulaire du serveur`) | Cell phone, 10 to 15 digits | An SMS sent by the modem of the server, without an email. The server must have a modem |
| Pushover | User key | A notification on the phone, and the email |

The **Cell phone** field shows `Required` when the provider needs it. Otherwise, it is optional.

### Receive notifications with Pushover

[Pushover](https://pushover.net) is an application for iPhone and Android. An urgent alert sounds until you acknowledge it.

1.  Install the Pushover application on the phone and create an account;

2.  On an iPhone, allow the **critical alerts** of Pushover so that an emergency sounds even in silent mode;

3.  On the Pushover site, copy the **User Key**: 30 letters and digits;

4.  In the details of the contact, choose `Pushover`, paste the key in **User key** and save.

The key is encrypted in the database. After that, the field stays empty: leaving it empty keeps the stored key, and typing a new key replaces it. Choosing another provider deletes the key when you save. The **Show the stored key** button asks again for the password of your uHistorian account.

!!! info

    The server must first be prepared for Pushover by technical support. The text of the alerts goes through the Internet and the Pushover servers.

The effect of the priority of a notification is described in [Messages received and priority](notifications-et-gestion-des-evenements.md#messages-received-and-priority).

### Remove a recipient

1.  To remove a recipient, choose them in the list;

2.  Click the **Delete** button (trash can) that appears in the recipient's edit section;

3.  A message is displayed to confirm the deletion; click **Confirm** or **Close**;

4.  Confirm deletes the recipient;

5.  Close cancels the deletion.
