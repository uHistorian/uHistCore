# Dataview on iPhone

Dataview on iOS (iPhone) lets you view your data and get the full value from it. The application works anywhere you can connect to the Internet or to your company's local network, and lets you view one tag at a time over a period of 2 hours to 5 days.

!!! info

    The application is available in French only for now. The names on the screens are given in French, with their translation.

## Step-by-step guide

The functions of the application are as follows:

- [Installation](#installation)

- [Connection settings](#connection-settings)

    - [The uHistorian gateway is not responding](#the-uhistorian-gateway-is-not-responding)

- [Navigation](#navigation)

## Installation

The application is called **uHistorian Dataview**. It is in a test period and is not yet available in the App Store: you install it with **TestFlight**, Apple's application for test versions.

1.  Ask your uHistorian administrator for an invitation;

2.  Install **TestFlight** from the App Store;

3.  On the iPhone, open the invitation and accept it;

4.  In TestFlight, tap **Install** next to uHistorian Dataview;

5.  When the installation is finished, open the application.

!!! info

    A test version expires 90 days after it is released. If the application no longer opens, install the latest version from TestFlight.

## Connection settings

The first time you run the application, you must fill in the fields that let you configure it.

![Connection screen](../../assets/dataview-sur-iphone/connexion.png){ width=250 }

1.  Enter the URL of the uHistorian gateway in the **Passerelle** (gateway) field. This address will be given to you by the uHistorian administrator and starts with `https://`;

    ![Screenshot](../../assets-en/dataview-sur-iphone/image-20220526-191708.png){ width=1237 }

2.  In the **Port** field, enter the data access port number of the gateway: `443`, unless the uHistorian administrator gives you another one. It is not the port of the website (`8443`);

3.  In the **Utilisateur** (user) field, enter your user code assigned to you by the uHistorian administrator;

4.  Finally, in the **Mot de passe** (password) field, enter your password, which was also assigned to you by the uHistorian administrator;

5.  When all the fields are filled in, you are ready to connect:

    ![Connection screen filled in with examples](../../assets/dataview-sur-iphone/connexion-remplie.png){ width=250 }

6.  Tap the **Connecter** (connect) button and the application establishes the connection to the gateway (delay of 2 to 10 seconds);

7.  A welcome message appears below the **Connecter** button and takes you to the main display of the application;

8.  An error message may also appear on the connection display. In that case, read the message carefully and follow the instructions. In most cases, a mistake has slipped into the connection parameters. Correct the mistake and tap the **Connecter** button again. If the error persists, contact your uHistorian administrator.

!!! info

    All the connection parameters are saved on your iPhone, and you will not need to enter them again the next time you run the application.

### The uHistorian gateway is not responding

The application displays "La passerelle uHistorian ne répond pas".

Check in this order:

1.  The port: `443` for the application. Port `8443` is the one of the website and does not work here;

2.  The gateway address: it starts with `https://` and is a name or an address written in the certificate of the server;

3.  The certificate: it must be installed on the iPhone and full trust must be turned on. See [Website certificate](../maintenance/certificat-du-site-web.md#installing-the-certificate-on-an-iphone);

4.  The network: open the uHistorian site in Safari on the iPhone. If it does not open, the iPhone cannot reach the server. Check the Wi-Fi, or try the IP address of the server instead of its name.

## Navigation

After the application is installed, you can start it and connect to the uHistorian gateway.

1.  The application opens on the list of tag groups that were configured in the uHistorian database ([Tag Groups](../configuration/groupes-de-tags.md)), under **Groupes de Tags** (1);

    ![Main screen: tag groups (1) and tag list (2)](../../assets/dataview-sur-iphone/ecran-principal.png){ width=250 }

2.  You can scroll the list by moving your finger over it from top to bottom or from bottom to top;

3.  Choose a tag group and its tags appear in the list at the bottom, **Liste des Tags** (2);

4.  Each tag entry shows:

    1.  The name of the tag;

    2.  Its current value;

    3.  The timestamp of the last reading;

5.  Tap a tag in the list and tap the Chart button to display the hourly chart of the tag:

    ![Selected tag (1) and Chart button (2)](../../assets/dataview-sur-iphone/bouton-graphique.png){ width=250 }

6.  The **Graphe** (chart) screen appears and shows the curve for the last 2 hours:

    ![Graphe screen: tag name (1), period (2), curve (3) and back arrow (4)](../../assets/dataview-sur-iphone/graphique.png){ width=250 }

7.  The screen shows:

    - \(1\) the name of the tag;

    - \(2\) the choice of the period: 2 hours, 8 hours, or 1 to 5 days (`jr` means day);

    - \(3\) the curve of the tag's values. Slide your fingers on the curve to zoom;

    - \(4\) the back arrow;

8.  Tap the arrow at the top left to return to the main screen;

9.  Tap the Tag properties button to view the various properties of the selected tag:

    ![Selected tag (1) and Properties button (2)](../../assets/dataview-sur-iphone/bouton-proprietes.png){ width=250 }

10. The **Tag Détails** (tag details) screen appears and shows the parameters of the tag. They are described in the [Tags](../configuration/tags.md) page:

    ![Tag Détails screen](../../assets/dataview-sur-iphone/details-du-tag.png){ width=250 }

11. Tap the arrow at the top left to return to the main screen;

12. Tap the Exit button to quit the application:

    ![Exit button](../../assets/dataview-sur-iphone/bouton-sortir.png){ width=250 }

13. You are back at the home screen:

    ![Connection screen filled in with examples](../../assets/dataview-sur-iphone/connexion-remplie.png){ width=250 }
