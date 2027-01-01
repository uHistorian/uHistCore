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

Each measurement has its own axis, in the same colour as its curve. Two curves at the same height therefore do not have the same value: read each one on its own axis. Check the scale too: a curve that seems to jump may have changed by only a fraction of a percent. To compare the percentages with each other, clear **Multi. Y axis**.

!!! warning

    This display is shared. Do not click **Save** after trying something: the change would apply to all users.

The six tags are also gathered in the **uHistorian Server** tag group, so that you can add them to another display.

!!! info

    The names of the display, the tag group and the notifications are set when uHistorian is installed, in French or in English. They do not follow the language of the user. On a server installed in French, the display and the group are named **Serveur uHistorian**, and the names of the notifications start with **Serveur :**.

### Interpret the curves

| What you see | What it means |
|---|---|
| Short processor peak | Normal |
| Processor or memory close to 100% for a long time | Overloaded server. Contact technical support |
| Memory that rises for days without going down | Keep an eye on it. If it gets close to 90%, contact technical support |
| Disk usage that rises slowly | Normal: the history is building up. Keep an eye on it from 80% |
| Long straight line, at the same time, on the processor and the memory | No measurement during this period: the server or the service was stopped. Dataview connects the last point to the next one |

## Receive an alert

Four notifications are supplied. They are **inactive and have no contact** at first: no alert is sent until you activate them.

![The four server notifications, inactive](../../assets-en/metriques-du-serveur/notifications-serveur.png){ width=234 }

| Notification | Condition | Delay |
|---|---|---|
| Server: disk almost full | Disk usage above 90% | None |
| Server: disk filling up | Disk usage above 80% | None |
| Server: high RAM usage | Memory above 90% | 10 minutes |
| Server: high CPU usage | Processor above 90% | 15 minutes |

With a delay, the condition is checked a second time at the end of the delay. The alert is sent only if the condition is still true, which avoids alerts for a short peak. On the **Notifications** page, the **Delay** field is in seconds: 600 for 10 minutes, 900 for 15 minutes.

To activate an alert:

1.  Open the **Notifications** page of the configuration and click the notification. To find it, type `Server` in the search field;

2.  To the right of **Contacts List**, choose a contact and click the **+** button next to the name. Repeat for each person to notify. The **+** in the list on the left does something else: it adds a condition;

3.  Check the **Active** box;

4.  Click the **Save** button. The icon of the notification turns green.

Each contact receives the alert in the way chosen in their details: email, SMS or Pushover (see [List of recipients](../configuration/parametres-generaux.md#list-of-recipients)).

They receive one message when the limit is exceeded, then another when it returns to normal. To receive reminders in between, check **Resend**: a reminder is then sent at each check. The **Frequency** is one minute at first: increase it before checking **Resend**.

The thresholds and the delays can be changed like those of any other notification: see [Notifications and event management](../configuration/notifications-et-gestion-des-evenements.md).

## Know when the measurements stop

If the measurements stop, the values stay frozen and the four notifications no longer see any change. The Watchdog is what reports the tags that are no longer updated. On the **Settings** page:

1.  In the **WatchDog** section, check **Validate Tag**;

2.  Check the **Execution Frequency**, in minutes: it is the age from which a value is considered too old. The alert is therefore sent after this time;

3.  Click the **Save** button;

4.  In the **Contacts** section, check **Send Mess Error** for each person to notify, and save;

5.  Ask technical support to restart the Watchdog: it reads the settings of the **WatchDog** section only when it starts.

The Watchdog then sends:

| Message | When |
|---|---|
| Alert | Some tags are no longer up to date. Another alert is sent if a new tag is added |
| Reminder | The fault is still going on, at the same **Execution Frequency** |
| Return to normal | All the monitored tags are up to date again |

!!! info

    - **Validate Tag** also monitors the measured and calculated tags, not only those of the server. The return to normal therefore waits until all these tags are up to date;
    - Before a planned stop, set the **Scan** of the six tags to `Off` (see [Stop scanning](../configuration/tags.md#stop-scanning)), then set it back to `On` afterwards.

!!! warning

    The Watchdog runs on the same server: it cannot report that the server itself has stopped.

## Common problems

| Problem | What to do |
|---|---|
| The Watchdog does not report that the measurements have stopped | Check **Validate Tag** and **Send Mess Error**, then ask technical support to restart the Watchdog |
| The return to normal never arrives | Another monitored tag is not up to date. Find it on the [Messages](../configuration/messages.md) page, or set its **Scan** to `Off` if it is no longer used |
| The old tags, such as `UH:pctCPU.pv`, are gone | They were renamed. Their history is kept under the new name, such as `UH:SRV:CpuPct.pv` |
| The **uHistorian Server** display or the `UH:SRV` tags do not exist | Check first whether the display has its French name, **Serveur uHistorian**. Otherwise, the metrics are not installed on this server: contact technical support |
| None of the six measurements is up to date | Contact technical support |
| Only one measurement is not up to date | On the [Tags](../configuration/tags.md) page, check that the tag is set to **Scan On** and that its **Instrument Tag** is the part of the name between `UH:SRV:` and `.pv`, for example `CpuPct`. It is case-sensitive |

!!! info

    A server tag can be renamed, but neither its **Data Source** nor its **Instrument Tag** must be changed: its values would no longer be updated.
