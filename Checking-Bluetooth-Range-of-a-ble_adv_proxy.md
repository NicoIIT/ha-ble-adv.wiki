> [!WARNING]
> DEPRECATED - Please use https://github.com/NicoIIT/ha-ble-adv/wiki/Checking-the-range-of-a-Bluetooth-Adapter

# Purpose
A common issue is that the ESP32 hosting a `ble_adv_proxy` may not be working or would have a very limited Bluetooth range that does not reach the device, and it could be quite difficult to investigate. What we propose here is to generate a fake BLE ADV message from HA, check that it is reaching the `ble_adv_proxy` and the device by using a phone next to the device to listen to BLE ADV messages using `BLE Scanner` phone Application.

# Step 1: Install the Phone Application

Application "BLE Scanner" (from Bluepixel Technlogies)

# Step 2: Start it and accept the authorizations. 

After one minute the scanner should have discovered most of your Bluetooth devices, even the ones of your neighbours:

![BLE Scanner_01](https://github.com/user-attachments/assets/e71bf98c-6286-4445-874a-e46cd0f63545)

# Step 3: Check your ESP32 config logs (flagged with [C]) to find the ESP32 BLE MAC Address

The ESP config logs are logged each time your start logs or you restart your ESP32.

<img width="510" height="60" alt="ESP32_BLE_MAC" src="https://github.com/user-attachments/assets/b2b7bc22-81a3-485b-a3ee-ce9d9af8475c" />

So for me it is: `24:DC:C3:C2:15:DE`

# Step 4: Send a fake BLE ADV message from HA

To do so we will use the [HA Developper Tools](https://www.home-assistant.io/docs/tools/dev-tools/).

Go to "Actions" and find the esphome action ending with `_adv_svc` and corresponding to your ESPHome bluetooth proxy. For example my ESPHome bluetooth proxy is named `esp-leds-proxy` and the action is then `esphome.esp_leds_proxy_adv_svc`:

<img width="1426" height="565" alt="ha_action" src="https://github.com/user-attachments/assets/71ee1fa7-383e-4352-9b64-3b75aade648a" />

Enter the parameters:
* raw: 03031234
* duration: 200

When pressing on "Perform Action" button, a Fake BLE ADV message is generated and sent to the `ble_adv_proxy` to be emitted. It can be re emitted if needed by simply re pressing the button.

# Step 5: Check the ESP32 DEBUG Logs

If the ESP32 received the action request, it should produce the following log, which indicates it will emit the BLE ADV:
```shell
[17:45:10][D][ble_adv_proxy:072]: send adv - 03031234
```

If you can see this logs it means your `ble_adv_proxy` is properly connected to HA. If it is not the case then check ESPHome help to now how to do so.

# Step 6: Check the BLE Scanner

If your phone is in the Bluetooth Range of the ESP32, on the `BLE Scanner` Phone App, you should see a new device appearing with the BLE MAC Address of your ESP32 retrieved at step 3:

![BLE Scanner_02](https://github.com/user-attachments/assets/8b57f58d-8fd0-49de-96a9-25f7f3330c8b)

If it is the case then the ESP32 hardware and software are working OK

Note It will go shaded after 1 or 2 seconds (as the ESP32 started the advertising and stopped it after the duration of 200ms).

If you click on it you will see the details with the message we sent:
![BLE Scanner_RawData](https://github.com/user-attachments/assets/91ff0e98-cbd3-4b4b-83c6-fed4663bc330)

# Step 7: Check near the device

Put your phone near the device and repeat the Step 4, but with another 'raw' parameter, for example 03031111 (you can change only the last 4 digits, keep the same length and start 0303).

Check if the "BLE Scanner" is detecting the new message.

If it is the case then the device is in the Bluetooth Range of the ESP32!


