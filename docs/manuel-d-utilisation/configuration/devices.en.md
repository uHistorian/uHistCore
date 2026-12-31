# Devices

A device is an electronic unit that captures signals directly (e.g. 4-20 mA, voltage, etc.) or connects to measurement sensors (e.g. humidity, temperature, etc.). uHistorian accepts devices of any brand, for example those from Yoctopuce or sensors that publish their measurements over MQTT. Please refer to the section on uHistorian devices for more information.

Once a device is connected to your wireless or wired network, or directly to the gateway, it must be added in the configuration application so that the gateway can acquire its data.

The following screen gives an overview of the device management display.

[![Devices page, with the list, a device and one of its sensors](../../assets-en/devices/devices-overview.png){ width=700 }](../../assets-en/devices/devices-overview.png)

The device configuration features are:

- Lets you register devices in uHistorian, whatever their brand.

- 4 device types available by default:

    - MQTT

    - YoctoWifi (wireless)

    - YoctoEthernet (wired)

    - YoctoCellular (cellular)

- Sensors must be added according to the type of components installed in the device.

!!! info

    Some devices are configured automatically when they first connect, with their sensors and tags. This is the case for MQTT devices and for devices with an automatic identification feature (e.g. YoctoHub boards). An automatically configured device is active but **not approved**: it still has to be checked, given a meaningful description and approved.

    For MQTT, this automatic configuration requires an interface in `autodevice` mode ("Interfaces" page). `DeviceSections`, on each topic of its configuration, sets how many topic sections form the device name (1 by default). For example, with `DeviceSections` set to 3, the topic `uhist/devices/esp32/temp` gives the device `uhist.devices.esp32`.

    The tag is created without a device if the topic does not have enough sections, if the sensor name is longer than 50 characters, or if the maximum number of devices is reached.

- The device must be given a description and a unique identifier.

- The parameters of each sensor must be confirmed and each sensor must be given a name (the name should be descriptive to make it easy to find).

## Step-by-step guide

The functions for configuring a device are as follows.

- [Activate a device](#activate-a-device)

- [Add a new device](#add-a-new-device)

- [Edit an existing device](#edit-an-existing-device)

- [Add a sensor to an existing device](#add-a-sensor-to-an-existing-device)

- [Edit an existing sensor](#edit-an-existing-sensor)

- [Remove an existing device](#remove-an-existing-device)

- [Remove a sensor from an existing device](#remove-a-sensor-from-an-existing-device)

- [Search for a device or a sensor](#search-for-a-device-or-a-sensor)

## Activate a device

To activate or deactivate a device:

1.  Choose the device in the list on the left;

2.  Click the **Active** checkbox to activate (checked) or deactivate the device, then click the floppy disk icon to save:

![Active check box and save button of a device](../../assets-en/devices/device-active.png){ width=700 }

!!! info

    When a device is deactivated, the tags of its sensors are set to "Scan Off": uHistorian stops collecting their data and stops monitoring whether the device is online. When the device is activated again, the tags of its sensors are set back to "Scan On".

## Add a new device

1.  Open the configuration application and click the **Devices** button to access the list of devices configured in the uHistorian gateway;

2.  To add a new device, click the "+" button at the bottom of the device tree:

    ![Button that adds a device, below the list](../../assets-en/devices/device-add-button.png){ width=382 }

3.  The function displays empty fields in the right-hand panel for configuring the new device;

4.  Enter a meaningful description;

5.  Enter the device identifier, unique for each device (e.g. its serial number or network name);

6.  Enter the manufacturer, if needed;

7.  Choose the device type;

8.  In the IP address field, enter the IP address that was assigned to the device when it was configured (see the device configuration utility), if it has one;

9.  Enter the MAC address, if needed. It can be typed with or without separators (`AABBCCDDEEFF`, `AA-BB-CC-DD-EE-FF`): it is saved as `AA:BB:CC:DD:EE:FF`;

10. Check **Active** so that the device's data is collected, and **Approved** if the device has been checked;

11. Click the floppy disk icon at the top right of the panel to save the new device's information:

    ![Form of a new device and save button](../../assets-en/devices/device-save.png){ width=700 }

12. The new device appears in the device tree.

If a value is refused, the form stays on screen and the problem is shown in red:

![Errors shown in red above the form](../../assets-en/devices/device-form-error.png){ width=700 }

The possible messages are:

- The identifier is already in use.
- Invalid IP address.
- Invalid MAC address (a MAC address has 12 hexadecimal characters, 0 to 9 and A to F).

!!! info

    The "+" button is replaced by a "device limit reached" message when the maximum number of devices allowed by the licence is reached.

## Edit an existing device

1.  Click the device to edit;

2.  The device's parameters appear in the panel on the right side of the screen;

3.  Some device parameters, such as the description, can be changed without affecting how the device operates. However, other parameters, such as the IP address or the identifier, do affect how the device operates. The changes must be validated before they are saved. The fields of a device are described in the following table:

| Field             | Description                                                                                                                         |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Description       | Device description                                                                                                                  |
| Device identifier | Unique name of the device (e.g. serial number). For an automatically configured device, it is used to recognize the device: do not change it. |
| Manufacturer      | Brand of the device                                                                                                                 |
| Device type       | Connection type: MQTT, YoctoWifi (wireless), YoctoEthernet (wired), YoctoCellular (cellular)                                        |
| IP address        | Device IP address                                                                                                                   |
| MAC address       | Hardware address of the device                                                                                                      |
| Active            | Activation indicator: the device's data is collected and the device is monitored                                                    |
| Approved          | Indicates that a user has checked the device. The user and the approval date are shown below the form.                              |

Below the form are also the date of the device's last connection and the date of the last alert sent about it.

## Add a sensor to an existing device

1.  Select the device and click the add-sensor button located on the device's row on the right:

    ![Button that adds a sensor, on the row of the device](../../assets-en/devices/sensor-add-button.png){ width=382 }

2.  A new sensor named "Nouvelle sonde (*device*, *sensor*)" appears under the selected device;

3.  Click the new sensor and enter its parameters:

    ![Form of a sensor](../../assets-en/devices/sensor-form.png){ width=700 }

    1.  The sensor name (see the device documentation)

    2.  A description of the sensor

    3.  The sensor type

    4.  The unit of measure (e.g. °C, %RH, mA)

    5.  Notes, if needed

4.  **When finished, click the floppy disk icon at the top right of the sensor panel to save.**

## Edit an existing sensor

1.  Click the device containing the sensor to edit;

2.  Click a sensor under the device to edit its content. The same comments apply as for the device. The fields of a sensor are described in the following table:

| Field           | Description                                                                                         |
|-----------------|-----------------------------------------------------------------------------------------------------|
| Sensor name     | Name of the sensor. It must be unique. It can be changed: the tag stays linked to its sensor.       |
| Description     | Full description of the sensor                                                                      |
| Sensor type     | Type of sensor, chosen from the list of sensor types configured in uHistorian                       |
| Unit of measure | Unit of the measured value                                                                          |
| Notes           | Field for adding notes to the sensor                                                                |

!!! info

    For a sensor configured automatically over MQTT, the sensor name is the topic, with dots instead of slashes (e.g. `station.sht40.temperature`), and its device is named, by default, after the first section of the topic (e.g. `station`). You can rename the sensor: the tag stays linked to it and its history is kept.

## Remove an existing device

1.  To remove a device, select it and click the trash can in the device panel;

    ![Trash can of the device panel](../../assets-en/devices/device-trash.png){ width=700 }

2.  A message asks you to confirm the deletion of the device;

3.  Once confirmed, the device is removed and the display is refreshed;

4.  Note that if the device contains sensors, they are also deleted, and the tags that were linked to them are set to "Scan Off".

## Remove a sensor from an existing device

1.  To remove a sensor, select it and click the trash can in the sensor panel;

    ![Trash can of the sensor panel](../../assets-en/devices/sensor-trash.png){ width=700 }

2.  A message asks you to confirm the deletion of the sensor;

3.  Once confirmed, the sensor is removed and the display is refreshed;

4.  Note that if a tag is linked to this sensor, it is set to "Scan Off" and is no longer linked to the sensor.

!!! info

    For an MQTT device, a removed sensor is not created again automatically as long as its tag stays in "Scan Off". If the tag is set back to "Scan On", the sensor is created again when the next message arrives.

## Search for a device or a sensor

1.  Enter the device or sensor to find in the search box. The search value can be only part of the device or sensor description:

    ![Search for a device or a sensor](../../assets-en/devices/device-search.png){ width=382 }

2.  The device or sensor is automatically selected and its properties are displayed on screen.

3.  If nothing is found, nothing is selected.

4.  If several devices or sensors match the search, the first one in the list is selected and the others are displayed in red.

5.  Click the **X** button to clear the search.
