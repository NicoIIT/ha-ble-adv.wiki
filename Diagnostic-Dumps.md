When you have an issue with this component, the simple fact to say "it does not work" will not help resolving it: the maintainer needs A LOT of info in order to understand where the problem is and possibly correct it. He could request this info one by one but it would be a huge loss of time for everyone, that is why HA invented the "Diagnostic Dump": this is a downloadable Json file containing tons of info on your system that are needed for the maintainer to investigate.

There are 3 different types of diagnostic dump produced by this component, containing different info:

1. The Standard HA Diagnostic Dump
2. The Config Flow generated Diagnostic Dump
3. The Tool generated Diagnostic Dump

## The Standard HA Diagnostic Dump
This one is provided by HA directly, you can check [here](https://www.home-assistant.io/integrations/diagnostics/) how to obtain it.

Content:
* HA info
* `ble_adv` software info (version, ...)
* Bluetooth Adapter(s) info (type, health, last logs, ...)
* Integration info (codecs, configuration, options, entities, ...)
* Last BLE ADV messages exchanged (received and sent)

It is the most complete dump but it can only be accessed **when an integration is created**. 
Please note it loses most of its interest if you created an integration whereas it is not controlling your device... In such case the Config Flow dump is much more interesting (see next section).

## The Config Flow generated Diagnostic Dump
It can be accessed when you try a config flow, for example the "Duplicate Config" flow, but that no configurations are discovered, or no configuration managed to control your device: in such case you will have the option to "Open Issue", and then to "Download Diagnostic Dump":

<img width="566" height="265" alt="image" src="https://github.com/user-attachments/assets/0fe4efa6-9095-42ed-bb6e-25efaf8a91f7" />
<img width="554" height="178" alt="image" src="https://github.com/user-attachments/assets/71505f88-ec76-4a88-8db2-b3719c0b9def" />


Content:
* HA info
* `ble_adv` software info (version, ...)
* Bluetooth Adapter(s) info (type, health, last logs, ...)
* Last BLE ADV messages exchanged (received and sent)
* Config Flow steps info (message listened and sent, codec identified, messages sent while attempting to make light blink, ...)

It is needed in order **to diagnose why the config flow is failing**.

## The Tool generated Diagnostic Dump
It can be accessed via the "Tools and Helpers" section, then "Diagnostic Dump":

<img width="557" height="317" alt="image" src="https://github.com/user-attachments/assets/f1b6fab2-7be9-4cbd-938c-8341495d30f9" />
<img width="565" height="315" alt="image" src="https://github.com/user-attachments/assets/3ec14a90-e1e2-4d93-ad0b-0aafdf7cc66a" />

Content:
* HA info
* `ble_adv` software info (version, ...)
* Bluetooth Adapter(s) info (type, health, last logs, ...)
* Last BLE ADV messages exchanged (received and sent)

It is only useful in case there is **an issue with the Adapters** and that no config flow can be started (no adapter detected).
