# Purpose
A common issue is that the Bluetooth adapter used may not be working or would have a very limited Bluetooth range that does not reach the device, and it could be quite difficult to investigate. What we propose here is to generate BLE ADV messages from HA and check that it is reaching the device by using a phone next to the device to listen to BLE ADV messages using `BLE Scanner` phone Application.

# Step 1: Install the Phone Application

Application "BLE Scanner" (from Bluepixel Technologies)

# Step 2: Start it and accept the authorizations. 

After one minute the scanner should have discovered most of your Bluetooth devices, even the ones of your neighbours:

![BLE Scanner_01](https://github.com/user-attachments/assets/e71bf98c-6286-4445-874a-e46cd0f63545)

# Step 3: Check your Bluetooth Adapter MAC Adress and Name
You can find it in any Diagnostic Dump, such as this one (for a HCI adapter, but it is the same for other adapter types):
```json
  "coordinator": {
    "bt_managers": {
      "hci": {
        "adapters": {
          "hci/24:DC:C3:C2:15:DE": {
            "type": "BluetoothHCIAdapter",
            "mac": "24:DC:C3:C2:15:DE",
            "available": true,
            "queue": 1,
            "dequeueing": true,

```

For this example it is `24:DC:C3:C2:15:DE`, and the adapter id (or name) is `hci/24:DC:C3:C2:15:DE`

# Step 4: Send a fake BLE ADV message from HA

To do so we will use the [HA Developper Tools](https://www.home-assistant.io/docs/tools/dev-tools/). If you have no `ble_adv` integration configured yet you will first need to add an empty `ble_adv:` to your [HA Configuration.yaml](https://www.home-assistant.io/docs/configuration/) and restart your HA:
```
ble_adv:

```

Go to "Actions" and find the `ble_adv.inject_raw` action:
<img width="1407" height="839" alt="image" src="https://github.com/user-attachments/assets/2d2248b8-fc8c-457e-8033-6578f665343c" />


Enter the parameters:
* Adapter ID: hci/24:DC:C3:C2:15:DE
* Raw BLE ADV: 03031234
* Repeat: 10

When pressing on "Perform Action" button, a Fake BLE ADV message is emitted. It can be re emitted if needed by simply re pressing the button.

# Step 5: Check the BLE Scanner

If your phone is in the Bluetooth Range of the Bluetooth Adapter, on the `BLE Scanner` Phone App, you should see a new device appearing with the BLE MAC Address of your adapter retrieved at step 3:

![BLE Scanner_02](https://github.com/user-attachments/assets/8b57f58d-8fd0-49de-96a9-25f7f3330c8b)

If it is the case then the Bluetooth Adapter hardware and software are working OK!

Note It will go shaded after 1 or 2 seconds (as HA started the advertising and stopped it after the duration of 10 * 20ms).

If you click on it you will see the details with the message we sent:
![BLE Scanner_RawData](https://github.com/user-attachments/assets/91ff0e98-cbd3-4b4b-83c6-fed4663bc330)

# Step 7: Check near the device

Put your phone near the device (less than 10cm) and repeat the Step 4, but with another 'Raw BLE ADV' parameter, for example 03031111 (you can change only the last 4 digits, keep the same length and start 0303).

Check if the "BLE Scanner" is detecting the new message.

If it is the case then the device is in the Bluetooth Range of the Bluetooth Adapter used!
If not then your Bluetooth Adapter is too far from the Device to control it.

Please note that even if the "BLE Scanner" is detecting the message, it does not always mean the Device will detect it as its capabilities may be less important than your Phone's ones, so it is also important to check that the RSSI is not higher than -90 dbm.


