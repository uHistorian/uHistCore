# Server metrics

Every minute, uHistorian measures the state of the server it is installed on: processor, memory and disk. These measurements are recorded in six tags, like those of a device. You can therefore view them in Dataview and receive an alert, for example before the disk is full.

There is nothing to configure for the measurements: they are taken automatically. Only the alerts have to be activated.

The sections of this page are as follows:

- [The six measurements](#the-six-measurements)

- [View the measurements in Dataview](#view-the-measurements-in-dataview)

    - [Interpret the curves](#interpret-the-curves)

- [Receive an alert](#receive-an-alert)

- [Know when the measurements stop](#know-when-the-measurements-stop)

- [Common problems](#common-problems)

## The six measurements

| Tag | Measurement | Unit |
|---|---|---|
| `UH:SRV:CpuPct.pv` | Processor usage, averaged since the previous measurement | % |
| `UH:SRV:RamPct.pv` | Memory used | % |
| `UH:SRV:DiskTotal.pv` | Total disk size | GB |
| `UH:SRV:DiskUsed.pv` | Used disk space | GB |
| `UH:SRV:DiskFree.pv` | Free disk space | GB |
| `UH:SRV:DiskPct.pv` | Disk usage | % |

!!! info

    - Only the main disk of the server is measured. A disk added elsewhere is not;
    - The used space and the free space add up to a little less than the total size. This is normal: the system keeps a reserve.

## View the measurements in Dataview

1.  Open [Dataview](../visualisation/dataview-sur-web.md);

2.  In the list of displays, choose **uHistorian Server**;

3.  Choose the time span. A week or a month gives a better view of how the disk fills up.

[![uHistorian Server display in Dataview, with the six measurements](../../assets-en/metriques-du-serveur/dataview-serveur.png){ width=700 }](../../assets-en/metriques-du-serveur/dataview-serveur.png)

Each measurement has its own axis, in the same colour as its curve. Check the scale before drawing a conclusion: a curve that seems to jump may have changed by only a fraction of a percent.

The six tags are also gathered in the **uHistorian Server** tag group, so that you can add them to another display.

!!! info

    The names of the display, the tag group and the notifications are set when uHistorian is installed, in French or in English. They do not follow the language of the user. On a server installed in French, the display and the group are named **Serveur uHistorian**, and the names of the notifications start with **Serveur :**.

### Interpret the curves

| What you see | What it means |
|---|---|
| Short processor peak | Normal |
| Processor or memory close to 100% for a long time | Overloaded server. Contact technical support |
| Disk usage that rises slowly | Normal: the history is building up. Keep an eye on it from 80% |
| Long straight line, at the same time, on the processor and the memory | No measurement during this period: the server or the service was stopped. Dataview connects the last point to the next one |

## Receive an alert

Four notifications are supplied. They are **inactive and have no recipient** at first: no alert is sent until you activate them.

![The four server notifications, inactive](../../assets-en/metriques-du-serveur/notifications-serveur.png){ width=234 }

| Notification | Condition | Delay |
|---|---|---|
| Server: disk almost full | Disk usage above 90% | None |
| Server: disk filling up | Disk usage above 80% | None |
| Server: high RAM usage | Memory above 90% | 10 minutes |
| Server: high CPU usage | Processor above 90% | 15 minutes |

With a delay, the condition is checked a second time at the end of the delay. The alert is sent only if the condition is still true, which avoids alerts for a short peak.

To activate an alert:

1.  Open the **Notifications** page of the configuration and click the notification;

2.  Choose a recipient in the list and click the **+** button next to the list;

3.  Check the **Active** box;

4.  Click the **Save** button. The icon of the notification turns green.

The thresholds and the delays can be changed like those of any other notification: see [Notifications and event management](../configuration/notifications-et-gestion-des-evenements.md).

## Know when the measurements stop

If the measurements stop, the values stay frozen and the four notifications no longer see any change. The Watchdog is what reports it, if the **Validate Tags** option is checked in the Watchdog section: see [General settings](../configuration/parametres-generaux.md).

The Watchdog repeats its alert until the measurements resume.

!!! warning

    The Watchdog runs on the same server: it cannot report that the server itself has stopped.

## Common problems

| Problem | What to do |
|---|---|
| The **uHistorian Server** display or the `UH:SRV` tags do not exist | Check first whether the display has its French name, **Serveur uHistorian**. Otherwise, the metrics are not installed on this server: contact technical support |
| None of the six measurements is up to date | Contact technical support |
| Only one measurement is not up to date | On the [Tags](../configuration/tags.md) page, check that the tag is set to **Scan On** and that its **Instrument Tag** is the part of the name between `UH:SRV:` and `.pv`, for example `CpuPct`. It is case-sensitive |

!!! info

    A server tag can be renamed, but its **Instrument Tag** must not be changed: it tells which measurement to record.
