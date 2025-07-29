A small guide to detail all options:
* Global Options
* Options at each integration level

# Global Options
Those options can be defined in the [HA Configuration.yaml](https://www.home-assistant.io/docs/configuration/):
```
ble_adv:
# No options for now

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

## Configure another controller
In this part you can link a supplementary controller to your HA integration, usually a Physical Remote.

Linking a supplementary controller will ensure that any action done by this controller will be listened by the integration and the entities state will be updated accordingly: this way the state of the entities in HA is always accurate!

## Technical Parameters
Here you can modify the technical parameters of the integration:
* The list of Bluetooth Adapters linked to this integration. Selecting several adapter is possible but __STRONGLY DISCOURAGED__: you can check the [troubleshooting guide](https://github.com/NicoIIT/ha-ble-adv/wiki/Troubleshooting-Guide#46-but-i-have-a-smart-setup-and-i-need-several-adapters-for-an-integration) if you want to know why. In particular no support will be provided if you do so.
* The 'Minimum Duration': the minimum time (in milliseconds) in between 2 distinct commands sent to the device. It is quite high by default because some devices are simply discarding commands if sent too fast. You can try to reduce it to have successive commands more reactive but usually this will have as consequences some lost commands.
* The 'Interval' / 'Repetition': Each command is advertised by the given adapter(s) (3 * 'Repetitions') times, at given 'Interval' (ms). If your light is sometimes missing some commands you can try to increase those parameters.

