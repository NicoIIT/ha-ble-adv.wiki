A small guide to detail all options:
* Global Options
* Options at each integration level

# Global Options
Those options can be defined in the [HA Configuration.yaml](https://www.home-assistant.io/docs/configuration/):
```
# For a STANDARD use, there is NO NEED to define ANY option. Still you can optimize your BLE network for your needs
ble_adv:
  # ignored_duration indicates how many milliseconds we ignore duplicated ADVs emitted by Bluetooth Devices
  # the higher it is the more it decreases the useless DEBUG logs, but the more you can miss useful ones...
  # ignored_duration: 60000

  # ignored_cids indicates a list of Company IDs to be ignored, as defined in Bluetooth Standard.
  # By default it contains all "Google LLC" and "Apple Inc." IDs to avoid catching all useless Phone BLE Advertising
  # it is better to use the ignored_macs if possible, but with some devices using random MAC it is not possible.
  # ignored_cids: [0xFEF3, 0xFEF4]

  # ignored_macs contains the list of MAC addresses to be ignored if they emit BLE Advertising
  # It mainly allows to avoid polluting DEBUG logs when activated, and avoid transactions in between ESP Proxy and HA
  # You can include there the MAC of your other Bluetooth devices, if they are FIXED, 
  # including the ones of the adapters (HCI and ble_adv_proxy)
  # ignored_macs: ['24:DC:C3:C2:15:DE', '48:45:20:37:67:BF']

  # ignored_adapters contains the list of adapters to be fully ignored by the integration: 
  # any adapter which name starts with one of the elements of the list is ignored
  # For example if you have a `ble_adv_proxy` and that you want to get ride of the errors produced
  # by the unstable Bluetooth Stack of the host, then you can ignore all those adapters that all start with 'hci':
  # ignored_adapters: ['hci']
  # If you want to ignore only one problematic adapter, just specify its full name:
  # ignored_adapters: ['hci/48:45:20:37:67:BF']
  

# Activating the debug logs for this component:
logger:
  default: info
  logs:
    custom_components.ble_adv: debug

```

# Options for each integration
Those options can be defined during the initial configuration flow, or after the integration creation using the `Reconfigure` flow:

1. Go to the BLE ADV Integration page: `my.home-assistant` [shortcut](https://my.home-assistant.io/redirect/integration/?domain=ble_adv) OR Settings -> Devices & Services -> Bluetooth Low Energy Advertising Controlled Devices
2. Click on the 3 dots at the end of the integration you want to modify and select option 'Reconfigure'.

You will be prompted with the following options:

<img width="544" height="341" alt="Base Configuration" src="https://github.com/user-attachments/assets/5f6518eb-562a-460d-a345-7b5026317654" />

You can modify what you want and click on `Finalize` when finished, you will be prompted with the following in case of success:

<img width="604" height="182" alt="Reconfigure Successful" src="https://github.com/user-attachments/assets/b72aa929-8bff-4069-af60-4f9fd7aa8ac8" />

If you do not see this window it means your changes were not saved.

## Configure Lights / Fans
Here you can configure the entities to be created for your integration. The available entities and options depends on your configuration, by default no entities is configured and at least one is needed to complete the setup.

Available entities:
* Light entities: main (usually CWW - Cold Warn White) / second (if available, usually RGB)
* Fan entity: main (if available, 3 or 6 speeds)

You just need to configure the entities that are effectively available on your device, select 'None' as entity type if not available (or if you do not want to create the corresponding entity in HA).

Main Options:
* Force 'xxx' at switch ON: this will ensure the given 'xxx' property is refreshed just after switch ON. It may be needed if your light lost it (due to power supply cut for example)
* Commands always sent even if nothing changed: the list of commands that are always sent to the device even if it seems useless. It could be needed in case of de-synchronization in between HA and your device.
  * Example 1 - the "Turn ON" is not selected (Default, Recommended): If the HA State of the light is ON, a Light 'Turn ON' on HA entity will do nothing as HA detects there is nothing to do (the HA Light entity is already ON). This is done to have faster response time from your device by avoiding the send of useless commands. 
  * Example 2 - the "Turn ON" is selected: if the HA state of the light is ON but de-synchronized with the Device that is OFF, then a 'Turn ON' command on HA Light entity with still send the 'Turn ON' command to the device, and then the light will be re synchronized.
  * Still it generates in most cases some useless commands and some Devices may NOT be happy AT all to re receive a 'Turn OFF' command while they are already OFF and could choose to 'Turn ON'... So be careful when activating these options: your device may not supports them.

Light Specific Options:
* _Minimum Brightness_: The minimum brightness level accepted by the HA UI and services. If a user is trying to setup a level lower than this value, the level is forced to this value. The goal is to avoid sending the device a value that it is not supporting, meaning that would switch off the device and lead to a device ON / OFF state different from the HA entity ON / OFF state. By default it is setup to 3% which should be OK for most devices but it can be lowered if the device supports it, or increased if needed.

## Configure other controllers
In this part you can link supplementary controllers to your HA integration, usually one or several Physical Remotes.

Linking a supplementary controller will ensure that any action done by this controller will be listened by the integration and the entities state will be updated accordingly: this way the state of the entities in HA is always accurate!

Options for each controller:
* **_Name_**: give it a friendly name to be used as referenced in this configuration for further updates.
* **_Translator Set_**: a different set of translators to be used for the remote.
* **_Controlling the Device_**: for some devices, setting up HA or a Phone App as controller will prevent the Remote to control the Device. With this option you can indicate that the Remote is NOT controlling the Device, and then that the commands it emits should also be re sent to the Device by HA

## Technical Parameters
Here you can modify the technical parameters of the integration:
* The list of **_Bluetooth Adapters_** linked to this integration. Selecting several adapter is possible but __STRONGLY DISCOURAGED__: you can check the [troubleshooting guide](https://github.com/NicoIIT/ha-ble-adv/wiki/Troubleshooting-Guide#46-but-i-have-a-smart-setup-and-i-need-several-adapters-for-an-integration) if you want to know why. In particular no support will be provided if you do so.
* _**Translator Set**_: the translator set to be used, as some codecs offer different sets of translators in order to adapt to Device that have some slightly different behaviors.
* The **_Minimum Duration_**: the minimum time (in milliseconds) in between 2 distinct commands sent to the device. It is quite high by default because some devices are simply discarding commands if sent too fast. You can try to reduce it to have successive commands more reactive but usually this will have as consequences some lost commands.
* The **_'Interval' / 'Repetition'_**: Each command is advertised by the given adapter(s) 'Repetitions' times, at given 'Interval' (ms). If your light is sometimes missing some commands you can try to increase those parameters.

