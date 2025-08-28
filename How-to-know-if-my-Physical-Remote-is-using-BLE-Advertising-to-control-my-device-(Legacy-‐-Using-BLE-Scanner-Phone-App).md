# LEGACY 
**The method is not really convenient and sometimes the Phone App failed in detecting BLE Advertising.**
**New method detailed [here](https://github.com/NicoIIT/ha-ble-adv/wiki/How-to-know-if-my-Physical-Remote-is-using-BLE-Advertising-to-control-my-device).**

# Purpose
Some people have 'old' devices controlled only by a physical remote not recognized by the `ha-ble-adv` integration, and as they lost the user guide or have not found the reference of their device on google, they do not know if the remote is using a `BLE Advertising` protocol (potentially) supported by this app or another not supported protocol (standard Bluetooth, RF, IR ...). The goal of this procedure is to provide them with a way to guess this by listening to the BLE Advertising traffic with a Phone Application.

In standard Bluetooth, the BLE Advertising is used by Bluetooth Devices to advertise their existence and the services they support. The manufacturer of our devices kind of hacked this feature in order to broadcast commands directly and avoid a more complex full Bluetooth Connection support...

The good news is that some Phone App exist in order to listen to those BLE Advertisements, the bad news is that it is mixed with legit Advertisements from other Bluetooth devices in your environment.


# Step 1: Install the Phone Application

Application "BLE Scanner" (from Bluepixel Technlogies)

# Step 2: Start it, accept the authorizations and wait for discovery. 

DO NOT USE YOUR REMOTE during this step, the goal is to gather the legit advertisements from all other Bluetooth Devices in the room in order to be able to distinguish them afterwards from the potential ones of the Remote.

After one minute the scanner should have discovered most of your (other) Bluetooth devices, even the ones of your neighbours:

<img width="400" src="https://github.com/user-attachments/assets/e71bf98c-6286-4445-874a-e46cd0f63545" />

# Step 3: Use your remote and check the result in the App

Press a button on your remote. If your remote is emitting BLE Advertising messages to control your device, you should see one (or two) new lines in the app corresponding to those messages. Sometimes the App does not see them, so just retry a few times to be sure.

<img width="400" src="https://github.com/user-attachments/assets/8b57f58d-8fd0-49de-96a9-25f7f3330c8b" />

Note the lines will go shaded after a few seconds (as the remote started the advertising and stopped it after a few seconds usually).

If you press again a button of your remote, they should go non shaded for a few seconds, and then shaded.

If you do not see any new line with this non shaded / shaded behavior, then your Remote is not using BLE Advertisements and this integration cannot do anything for you.

# Step 4: Request for the support of your remote
Once you are 100% sure your remote is using BLE Advertising, you can fill a COMPLETE [request for the support of a new Physical Remote](https://github.com/NicoIIT/ha-ble-adv/issues/new?template=new_remote.yml). 

This will take time for you to fill it properly (30 min to 1h) and for me to decode the protocol and implement it in the integration (a few hours to a few days of work, with no guarantee...) so be SURE you will be ready to spend a bit of your time to provide additional info if needed and to perform tests!


