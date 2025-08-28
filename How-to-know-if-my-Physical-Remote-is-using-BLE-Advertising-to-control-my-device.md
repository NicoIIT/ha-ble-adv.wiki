# Purpose
Some people have 'old' devices controlled only by a physical remote not recognized by the `ha-ble-adv` integration, and as they lost the user guide or have not found the reference of their device on google, they do not know if the remote is using a `BLE Advertising` protocol (potentially) supported by this app or another not supported protocol (standard Bluetooth, RF, IR ...). The goal of this procedure is to provide them with a way to guess this by listening to the BLE Advertising traffic with Home Assistant directly.

# Problematic
In standard Bluetooth, the BLE Advertising is used by Bluetooth Devices to advertise their existence and the services they support. The manufacturer of our devices kind of hacked this feature in order to broadcast commands directly and avoid a more complex full Bluetooth Connection support...

# The included Listening Tool
A `Tools and Helpers` menu is available directly in the Integration `Add Device` Menu:

<img width="605" height="370" alt="image" src="https://github.com/user-attachments/assets/d238e143-24ee-4cad-9b86-64e2e3fe2f3e" />


Click on it and then on `Listen BLE ADV` and you will reach this listening window:

<img width="411" height="332" alt="image" src="https://github.com/user-attachments/assets/519ee65d-866b-4b90-b512-9c1a57ec776f" />


If you press a button within the 10 seconds, the window will immediately update with the raw BLE Advertising it produced. There can be one or several:

<img width="607" height="352" alt="image" src="https://github.com/user-attachments/assets/f490dca1-e19c-4396-8f90-2f654cec1b9e" />


If nothing is captured when you press a button on the remote then it means your remote does not use BLE Advertising and then this integration cannot do anything for you.

Please note that you may see some BLE Advertising appearing without any action on the Remote: it can happen the BLE Advertising produced by your other Bluetooth devices in the range is not filtered out by the integration, so just ignore those ones.

# Request for the support of your remote
Once you are 100% sure your remote is using BLE Advertising, you can fill a COMPLETE [request for the support of a new Physical Remote](https://github.com/NicoIIT/ha-ble-adv/issues/new?template=new_remote.yml). 

This will take time for you to fill it properly (10 to 30 min to capture the output of all buttons) and for me to decode the protocol and implement it in the integration (a few hours to a few days of work, with no guarantee...) so be SURE you will be ready to spend a bit of your time to provide additional info if needed and to perform tests!


