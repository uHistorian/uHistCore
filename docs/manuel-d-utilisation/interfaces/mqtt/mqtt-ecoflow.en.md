# MQTT - EcoFlow

The `ecoflow` mode of the MQTT interface receives the data of EcoFlow batteries (e.g. Delta 2) through the EcoFlow broker, over the Internet, and records it in tags.

Adding an instance, the password and the service buttons are described on the [Interfaces](../index.md) page; the broker and the topics are explained on the [MQTT](index.md) page.

The sections of this page are as follows:

- [Before you begin](#before-you-begin)

    - [Get developer access and the serial numbers](#get-developer-access-and-the-serial-numbers)

- [Configuration](#configuration)

- [The tags created](#the-tags-created)

- [Common problems](#common-problems)

## Before you begin

You need:

- EcoFlow **developer access**, which you must request (see below);
- the **MQTT account** and its **password**, obtained with this access (the account starts with `open-`). They are not those of the mobile app;
- the **serial number** of each battery;
- the name of the data to read in each battery, for example `outputWatts`.

### Get developer access and the serial numbers

1.  Open the EcoFlow developer platform, <https://developer.ecoflow.com/us>, click **Become a Developer** and request access with the EcoFlow account to which the batteries are linked;

2.  Once access is granted, click **IoT Background**, then **Create AccessKey**. The eye to the right of **SecretKey** shows it:

    [![Access keys on the EcoFlow developer platform](../../../assets/interfaces/mqtt/ecoflow-cles.png){ width=1000 }](../../../assets/interfaces/mqtt/ecoflow-cles.png)

    Keep these two keys secret: they give access to the batteries. They are not entered in uHistorian;

3.  On a Windows computer, open **PowerShell**, paste the following script into it and press **Enter**;

4.  Enter the **AccessKey** and the **SecretKey** when asked.

``` { .powershell .copy }
& {
    $api = 'https://api.ecoflow.com'
    $accessKey = (Read-Host 'AccessKey').Trim()
    $secure = Read-Host 'SecretKey' -AsSecureString
    $secretKey = (New-Object Net.NetworkCredential '', $secure).Password.Trim()

    function Get-EcoFlow($path) {
        $nonce = Get-Random -Minimum 100000 -Maximum 999999
        $time = [DateTimeOffset]::UtcNow.ToUnixTimeMilliseconds()
        $text = "accessKey=$accessKey&nonce=$nonce&timestamp=$time"
        $hmac = New-Object Security.Cryptography.HMACSHA256
        $hmac.Key = [Text.Encoding]::UTF8.GetBytes($secretKey)
        $hash = $hmac.ComputeHash([Text.Encoding]::UTF8.GetBytes($text))
        $sign = [BitConverter]::ToString($hash).Replace('-', '').ToLower()
        $headers = @{ accessKey = $accessKey; nonce = "$nonce"; timestamp = "$time"; sign = $sign }
        $answer = Invoke-RestMethod -Uri "$api$path" -Headers $headers
        if ($answer.code -ne '0') { throw "EcoFlow: $($answer.message) (code $($answer.code))" }
        $answer.data
    }

    'Batteries of the account:'
    Get-EcoFlow '/iot-open/sign/device/list' | Format-Table sn, deviceName, online | Out-String
    'MQTT account:'
    Get-EcoFlow '/iot-open/sign/certification' | Format-List certificateAccount, certificatePassword, url, port | Out-String
}
```

The script saves nothing. It shows:

| Result | What to enter in uHistorian |
|---|---|
| `sn` | The **serial number** of each battery: `DeviceID` and `Topic` |
| `certificateAccount` | The **MQTT account**: `User` |
| `certificatePassword` | The **password** of the MQTT account: **Password** panel |

The password stays visible on the screen: close the PowerShell window after copying it.

!!! note

    - The list contains only the batteries linked directly to the account, not those shared by another user;
    - The serial number is also in the EcoFlow mobile app, in the settings of the battery, among the specifications, just below the name of the battery. Developer access is still required for the MQTT account;
    - The script uses the requests *Query the user's bound device list* and *MQTT certificate acquisition*, described in the [EcoFlow documentation](https://developer.ecoflow.com/us/document/introduction), on the **General Information** page.

## Configuration

Choose the `MQTT` data source and the `ecoflow` mode.

[![Form of an EcoFlow instance](../../../assets-en/interfaces/mqtt/mqtt-ecoflow.png){ width=1000 }](../../../assets-en/interfaces/mqtt/mqtt-ecoflow.png)

Example, where `SERIAL_NUMBER_1` and `SERIAL_NUMBER_2` must be replaced with the serial numbers of the batteries:

```json
{
    "Broker": "mqtt.ecoflow.com",
    "Port": 8883,
    "TLS": 1,
    "User": "open-xxxxxxxx",
    "Devices": [
        {
            "DeviceID": "SERIAL_NUMBER_1",
            "DeviceName": "Delta2",
            "Topic": "/open/{user}/SERIAL_NUMBER_1/quota",
            "MetricName": "outputWatts",
            "MetricUnit": "W"
        },
        {
            "DeviceID": "SERIAL_NUMBER_2",
            "DeviceName": "Delta2_Garage",
            "Topic": "/open/{user}/SERIAL_NUMBER_2/quota",
            "MetricName": "outputWatts",
            "MetricUnit": "W"
        }
    ]
}
```

Keep `Broker`, `Port` and `TLS` as they are, and do not add `CACert`. In `User`, enter the MQTT account provided by EcoFlow; its password is typed in the **Password** panel.

Each item of `Devices` is a battery:

| Key | Required | Description |
|---|---|---|
| `DeviceID` | Yes | Serial number of the battery, identical to the one in the topic |
| `DeviceName` | Yes | Name of the battery, used in the name of the tag: letters without accents, digits, `.` `_` `-`, no spaces |
| `Topic` | Yes | `/open/{user}/<serial number>/quota`. Leave `{user}` as is: it is replaced with the account |
| `MetricName` | Yes | Data to record. A battery without `MetricName` is ignored |
| `MetricUnit` | No | Unit written in the tag when it is created, for example `W` |

!!! info

    - An instance reads **only one item of data per battery**. To read another one, add a second instance with another `MetricName`;
    - Only the general data of the battery (EcoFlow `pdStatus` messages), such as `outputWatts`, can be read;
    - The power (`outputWatts`) is provided by the Delta 2, but not by the River 2 for now.

## The tags created

The tag is created when the first value is received:

`UH:EcoFlow-<DeviceName>-<serial number>-<MetricName>.pv`

For example: `UH:EcoFlow-Delta2-SERIAL_NUMBER_1-outputWatts.pv`.

- If you change `DeviceName` after the tag is created, the tag keeps its name and continues to receive its values;
- A tag with **Scan** set to `Off` is not updated. After setting it back to `On`, restart the service of the instance;
- If all the tags of the instance have **Scan** set to `Off` at start-up, the service stops: it has nothing to read.

## Common problems

| Situation | Probable cause |
|---|---|
| The script answers "accessKey is invalid" | **AccessKey** wrong or deleted on the developer platform |
| The service stops at start-up | Account or password refused by EcoFlow (see the **Messages** page) |
| The service is running, but no tag is created | Battery turned off or offline, `DeviceID` different from the serial number of the topic, wrong `MetricName`, or data that this battery model does not provide (e.g. `outputWatts` for a River 2) |
| "Tag not created" on the **Messages** page | `DeviceName` contains a space, an accent or another refused character |
