The goal of this page is to help you resolve common issues and avoid opening useless `Bug Report` (costly for you to open and for me to investigate). If you open a `Bug Report` please specify ALL the steps that you have verified as OK, and the one that is failing.

# Step 1: Minimum Requirements
The minimum config with which this component _may_ work.

## Step 1.1: Supported Android Phone App
This component is based on the protocol used by a list of Supported Android Phone Apps. You MUST be able to control your device with one of those App, or at least be sure the device provider specifies that one of those Supported Phone App can control your device.

If it is not the case, but you are __SURE__ a Phone App using BLE Advertising is controlling your device (doc to check a remote [here](https://github.com/NicoIIT/ha-ble-adv/wiki/How-to-know-if-my-Physical-Remote-is-using-BLE-Advertising-to-control-my-device), but it is the same for a Phone App), you can request for the [Support of this new App](https://github.com/NicoIIT/ha-ble-adv/issues/new?template=new_app.yml), but this is a very complex and time consuming step for both you and me, so be sure you really want to do so and be ready to spend a lot of time in testing and debugging.

## Step 1.2: Bluetooth Adapter
You can use 3 types of Bluetooth Adapter: HCI (Host Bluetooth), ESP (`ble_adv_proxy`) and Shelly.

### Step 1.2a: Using the Host Bluetooth Adapter
This is the easiest but it requires the following:
* Your HOST OS is Linux Based: the way we use the Bluetooth Stack is not available if your host is on macOS or Windows (and it will never be)
* You are NOT using a VM layer as the Bluetooth Adapter is not directly accessible in such setup
* You have a Bluetooth Adapter available on your Host (either directly or on a USB stick)
* Your HA is installed either:
    * using HASS OS (standard install)
    * using docker container with HA container installed as root user and network mode 'host' (direct access to host network). A workaround is available [here](https://github.com/NicoIIT/ha-ble-adv/wiki/Workaround-for-HA-non-'network_mode:-host'-or-non-root-installations) in case your HA container is not root or cannot access the host network directly, but it can be difficult to put in place.

Please note the fact your Host Bluetooth adapter is detected and able to listen to commands does NOT mean it is able to emit commands and then control your Device.

If your base HA install does not follow those requirements then you cannot use the Host Bluetooth Adapter, but you can still use the second option with a `ble_adv_proxy`.

### Step 1.2b: Using a `ble_adv_proxy`
This requires to have an ESP32 and install on it a `ble_adv_proxy`. Please be sure you managed to create a `ble_adv_proxy` following the dedicated [doc](https://github.com/NicoIIT/esphome-ble_adv_proxy?tab=readme-ov-file#esphome-custom-component-ble_adv_proxy), and that you linked it to your Home Assistant.

Just for the dyslexic people let me specify a `bluetooth_proxy` is NOT a `ble_adv_proxy`: it does not support some features required for this component to work.

With your ESPHome device named `esp-proxy`, you should see the following log either:
* a few seconds after HA start if you added `ble_adv:` to your HA configuration.yaml or you created an integration already
* when starting a config flow for the first time
```
2025-07-26 13:39:38.055 INFO (MainThread) [custom_components.ble_adv.adapters] [esp-proxy] Connected
```

If it is not the case then there is an issue in between HA and your ESPHome device, please check ESPHome doc to ensure your component is linked to HA.

Note that the discovery of the `ble_adv_proxy` is based on the `text_sensor` named 'ble_adv_proxy_name' created by the component and appearing in the Diagnostics sensors of the ESPHome Node in HA. The ID of this sensor must NEVER be modified (the format 'sensor.(\w+)_ble_adv_proxy_name' is a key to detect the proxy), and the sensor must NOT be disabled.

### Step 1.2c: Using a Shelly Device
This feature is officially available starting v2.2.9.

It requires a compatible Shelly Device:
* Added to HA as an official Shelly integration, and active.
* Have an internal Shelly firmware version at least 2.0.0
* Have the "Bluetooth Scanner" mode Active and working, see [HA Shelly Options](https://www.home-assistant.io/integrations/shelly/#options)

If your Shelly Device is not detected as a compatible Bluetooth Adapter, you can check the [Tool Diagnostic Dump](https://github.com/NicoIIT/ha-ble-adv/wiki/Diagnostic-Dumps#the-tool-generated-diagnostic-dump) and search for 'Discarded' log for the reason why.

> [!WARNING]
> Due to some technical limitations, the Shelly Bluetooth Adapter may NOT be able to control some devices, and this cannot be predicted as it mostly depends on the implementation on the Device side, and not the controlling Phone App / Remote...

In the details, it is not possible to specify the AD Flags in the message, which is not important in Standard Bluetooth, but given those devices are [not using standard Bluetooth](https://github.com/NicoIIT/ha-ble-adv/wiki/How-it-is-working), they may wait for some specific value in the message as the ones sent by phone Apps, which are not the ones sent by the Shelly adapter. In such case there is nothing to do: the recommendation is to use a `ble_adv_proxy` which is 100% compatible with all Devices.

## Step 1.3: Physical Configuration
Most of the issues are due to Bluetooth Range so for test purpose you should ensure that:
* You (and your phone) are located less than 2 meters away from the Bluetooth Adapter, and in direct view (no wall).
* The device you want to control is located less than 2 meters away from the Bluetooth Adapter, and in direct view (no wall).

> [!WARNING]
> Please be aware the Bluetooth Range of your Adapter is usually _very_ different in reception and in broadcast: it can listen to messages emitted 10 meters away and behind a wall, whereas sometimes the messages it broadcasts cannot be listened by a Device more than 2 or 3 meters away and with no obstacle. You can check the range of your Adapter in broadcast using this [procedure](https://github.com/NicoIIT/ha-ble-adv/wiki/Checking-the-range-of-a-Bluetooth-Adapter).

# Step 2: ha-ble-adv component Install
This is the step concerning the installation of the component using HACS. Nobody ever reported an issue at this step. In case you have issue at install time please refer to HACS doc.

# Step 3: Configuration Discovery and Validation
This is the step where you try to discover or manually enter configuration(s) of your device.

## Step 3.1: Adapter Discovery
If no adapter is found you have a problem in your setup, please recheck step 1.2.

If you still need some help then open a 'Config Flow Discovery' Issue, you can download the mandatory Diagnostic Dump in `Tools and Helpers-> Diagnostic Dump`

## Step 3.2: Device Discovery and validation
When using any of the discovery or install step that follow you will use advanced Home Assistant Config Flow features, in particular the [Progress Flow](https://developers.home-assistant.io/docs/data_entry_flow_index/#show-progress--show-progress-done) (based on Web Sockets and HA Events). If for some reason it is fully failing with Technical Error messages or infinite Spinner, it means something is broken with your Home Assistant instance and its communication with your Browser, and this can be diagnosed and solved checking these:
* Your browser: use a standard one such as Chrome and Firefox, and try to deactivate ALL extensions
* Your Reverse Proxy configuration (such as Nginx or Apache. If you do not know what it is forget about it): try a direct access without going via the proxy.
* Your other installed custom_components: try to deactivate ALL of them except `ble_adv`, some are know to cause issues as badly implemented

If the config flow is progressing OK, please check the relevant step either 3.2a or 3.2b

## Step 3.2a: Duplicate Config Flow
Please be sure the controller you want to duplicate the config from is properly controlling the device: if it is not the case then duplicating its config is useless...

### Step 3.2a.1: Discovery 
If no configuration is discovered when you press the button of the controller:
* If the controller you want to duplicate is a Supported Phone App then you probably have a technical issue with your Bluetooth Adapter. Please re check the Step 1.3 and provide the result in any Issue you would open or the issue will be rejected imediately.
* If the controller you want to duplicate is a Physical Remote then it is possible that it is not supported yet, you can request to have it supported via the dedicated [New Physical Remote Feature Request](https://github.com/NicoIIT/ha-ble-adv/issues/new?template=new_remote.yml).

### Step 3.2a.2: Validation

If one or several configurations are detected but that none of them are making the light blink, then it is probably a Bluetooth Range issue. In order to avoid useless complex investigations by the maintainer, please re check the Step 1.3 and provide the result in any Issue you would open or the issue will be rejected imediately.

Another possible cause is if you use a Shelly Bluetooth Adapter and that the Device is not supporting it (see warning in step 1.2c).

## Step 3.2b: Pairing Flow
There is no miracle here: if you do not know what App to select in the list, then you should not be there... Any Issue open using the Pair Flow without specifying the Phone App will be immediately rejected.

If you are sure that the selected App can control your device, but the pairing failed, please ensure you are following the Pairing procedure properly and retry.

If it still does not work then it is probably a Bluetooth Range issue. In order to avoid useless complex investigations by the maintainer, please re check the Step 1.3 and provide the result in any Issue you would open or the issue will be rejected imediately.

## Step 3.3: Device unique_id
The software is built ensuring an integration is not emitting the same command than another integration. As a consequence if one try to add an integration with the same (codec/id/index) parameters than another existing one, then it is rejected with the error:
```
A device with the same (codec / id / index) is already configured.
```
So if you faced this issue, first delete the previous integration using those parameters before creating a new one. 

If no existing integration exists with the same parameters then it means it is a cache issue and a restart of Home Assistant will solve the issue.

If you voluntarily have 2 different devices using the same parameters (and then controlled by the same Phone App panel) then you should use the same Home Assistant integration to control them. In case you want to control them by different Bluetooth Adapter then you can select several Bluetooth Adapters in the Technical Parameters even if it is STRONGLY DISCOURAGED (see 4.5 / 4.6)

Finally you may try to Duplicate the config of the MASTER Panel of a phone app allowing to control several device at once, which is not supported for the Duplicate Flow: use ONLY the panel allowing the exclusive control of the device.

# Step 4: Issues after integration creation
From there the relevant configuration was detected and the integration was created. Please note that if you created your integration without managing to make the light blink at validation time it means you answered `yes` to the question `Did the light blink?` whereas it was not the case: I cannot do anything for you, I am not a psychiatrist.

In case you want to modify the configuration then follow the [configuration guide](https://github.com/NicoIIT/ha-ble-adv/wiki/Configuration-Guide#options-for-each-integration).

### 4.1. When I perform changes very fast on the light or fan, sometimes the command is not taken into account
Some devices are not available to receive commands while they are still processing one. You can increase the 'Minimum Duration' in between 2 commands in the 'Technical' part of the configuration to be sure we will wait this delay before sending new commands to the Device.

### 4.2. When I change the color of my Cold / Warm White light from COLD to WARM in HA, it results in the reversed action on the device
The issue is probably that your device has been wrongly assembled (White and Yellow lights are inverted) and it is then answering the revert way it should to Cold / Warm / K+ / K- commands, whatever if they are coming from a Remote, a Phone App or HA.

There is an option to specify your Device is wrongly answering to commands: modify the entity parameters and check the box "Reverse Cold / Warm"

### 4.3. When I switch OFF my entity, the device fully resets its state to the default and is then not aligned with HA state when I switch it back ON (color, brightness, fan direction, ...)
You can force the re send of the HA state when the entity is switched ON: modify the entity parameters and check the box "Force (...) refresh when switched ON".

Please note this will send several distinct commands very fast when the entity is switched ON: depending on your device it may be too fast, see 4.1.

Please also note some Fan does not support the re send of the same state for oscillation or direction (act as _toggle_) resulting in direction / oscillation changed on each 'switch ON' if those options are activated: this is the main reason why those options are not activated by default. If your Fan does not support it there is nothing I can do for you, simply do not use it.

### 4.4. Why should I choose / test different configs while the Phone Application does not need to do so but manages to make it work?
We could indeed broadcast ALL possible messages from all configs as what is done by Phone applications, but it is useless as only ONE effectively controls the device. The goal here is to be smarter than Phone apps and:
* avoid polluting the Bluetooth network with hundreds of useless messages
* improve the response time by emitting immediately the message that will work instead of emitting 3 or 4 useless ones before

### 4.5. I have several 'ble_adv_proxy' / Bluetooth adapters but I am forced to choose one and only one for my device, why I cannot use ALL?
First of all it is only a matter of choosing the best adapter at config time, so not a big deal. This is done for those reasons:
* Same as 4.4: we optimize a maximum the Bluetooth network and we try to avoid polluting it with useless messages.
* The synchronization in between the Phone App / Physical remote and the HA State is done by listening to the messages emitted, so to keep them in sync we have to be sure those messages are listened by BOTH the Bluetooth adapter and the device, and this is most ensured when only one Bluetooth adapter is considered, and if possible when it is near the device (in the same room at least).
* The device may be reached by several commands coming from several adapters and may act in a stupid may, as for instance considering 2 ON commands coming from different places are in fact a first ON/OFF toggle followed by another ON/OFF toggle from another controller (and then accepted) and then resulting in ON then immediate OFF...

### 4.6. But I have a _smart_ setup and I _need_ several adapters for an integration
First of all, this is a **BAD** idea, there is no point in doing so without drawbacks as highlighted in 4.4 and 4.5. But if you think it is the best configuration for you, who am I to prevent you from doing it... You can select several adapters in the `Technical Parameters` section of the setup.

Still in this case:
* no help will be provided
* no `Bug Report` will be accepted
* no `Feature request` such as 'I am still forced to select one adapter at config time, please let me select more' will be accepted

### 4.7. When I perform a change on HA, it is not taken into account by the phone app
Well the main issue here is that those devices are never sending anything to any controller: they are just listening to commands. The consequence is that each individual controller is controlling the device in a standalone way (the remote does not update the Phone App state for instance).

Still, this HA component is smarter than other controllers and able to listen to commands sent from the Phone App, or from the Remote if it is linked, and update its state accordingly.

### 4.8. This integration is causing issues with other Bluetooth / BLE integrations
Well ... Sh*** happens ... Only one has been [reported](https://github.com/NicoIIT/ha-ble-adv/discussions/69) so far (and without confirmation it is effectively the problem).

Still when using the very low level interfaces of the Host Bluetooth Stack there could be bad interactions with other components using the Bluetooth Stack. Unfortunately nothing can be done to correct this as there is no other way to have it work, so if you face such issues I would advise NOT to use the Bluetooth Stack of the Host(and even fully deactivate it, see 4.10) but to use a `ble_adv_proxy` as Bluetooth Adapter, this will guarantee there is no such bad interactions.

### 4.9. I have streaming Warning whereas everything is OK
You may face issues for example with HA Bluetooth integration resetting your HCI Bluetooth adapter and triggering a WARNING in `ble_adv.adapter` module such as this one:

```
2026-03-14 05:17:34.766 WARNING (MainThread) [custom_components.ble_adv.adapters] Manager Refresh - Event: 0x0006
```

This indicates a problem: your adapter is not available during a small elapsed, but it may stream due to recurrent adapter reset by HA Bluetooth (see [issue](https://github.com/NicoIIT/ha-ble-adv/issues/211))

Still if you think this is not a problem you can deactivate this log using a [log filter](https://www.home-assistant.io/integrations/logger/#log-filters):

```yaml
logger:
  filters:
    custom_components.ble_adv.adapters:
      - "Manager Refresh - Event: 0x0006"
```

Please note this solution is a standard HA Logger feature and it can be adapted to any streaming log you want to remove.

### 4.10. My Bluetooth hci adapters are logging warnings and errors while I am not using them (I have a proxy)
The Bluetooth adapters of the Host are sometimes very unstable and going in looping errors after a few hours / days, leading to this integration logging Warning or Errors while trying to recover them, and most of the time a reboot of the host is needed to fully recover. 

If you are not using them as you have (much more stable) esp based proxy up and running, then you can simply deactivate them fully for this integration by configuration, see global option `ignored_adapters` in the [main Configuration](https://github.com/NicoIIT/ha-ble-adv/wiki/Configuration-Guide#global-options).

### 4.11. I do not like the Fan / Light UI, what can I do ?
The Fan and Light UIs are the standard ones for HA and are automatically adapted by the HA Front-end to the options of the entities **with no possibility for this integration to modify this behavior**, in particular:
* The Fan Speed choice for a 3 levels fan is a list of 4 Buttons
* The Fan Speed choice for a 6 levels fan is a (0-100) Slider
* The CWW Light is presented with 2 sliders (one for Brightness, one for Color) and not with a Circle

Those are the standard default UIs implemented by HA with base Entities, but HA provides dashboards with a very high level of possible customization, in particular you can build Custom Cards to interact with an entity if you are not happy with the default one. This is out of scope of this integration, but you can find an example [here](https://gist.github.com/NicoIIT/6e6ce6b7a23670ecb1b6b1f356b1b1bc).

### 4.12. Working with a Wall Switch
If you want a Wall Switch to control your Fan / Light, you may face major issues, and as the topic is quite complex a [dedicated wiki](https://github.com/NicoIIT/ha-ble-adv/wiki/Wall-Switches) is available.

### 4.13. Coping with de-synchronized states
Your install may have frequent de-synchronization in between the HA entities state and the effective Device state. This can be due to:
* An external controller not configured as 'supplementary controller' (see Configuration Guide) and whose actions are then not taken into account by HA
* A wall switch cutting the power supply of the Device (not recommended), leading to device HA entities not synchronized when this switch is used

It is recommended to correct those problems in order to always have HA entities state aligned with physical Device state. 

If it is not possible (or you do not want to put it in place) you may face issues as HA would not send commands if it detects there is nothing to be done, for instance it will not send the command to switch OFF if the HA entity state is already OFF. This is done in order to optimize the commands sent and have the device react faster by processing only the commands it needs. Still if you want to bypass this optimization you can change this in the [Entity Options](https://github.com/NicoIIT/ha-ble-adv/wiki/Configuration-Guide#configure-lights--fans) for 'Turn ON' and 'Turn OFF' commands.

Even if everything is properly setup, it can happen the ON/OFF state of your HA integration and the Device is de-synchronized, it can be due to a command "lost" or BLE interference or whatever. The symptom is that the ON/OFF commands have the reversed effect on the Device. In such case you can easily re-synchronize the 2 states by performing a ON or OFF command while the HA integration is offline:
* Switch the config switch "No Command Mode" to ON (all changes done on HA are NOT sent to the Device)
* Change the state of the Device in HA
* Switch BACK the config switch "No Command Mode" to OFF (all changes done on HA are now sent to the Device)

### 4.14. I only have ON/OFF Button for Fan / Light
Well in fact no, the standard HA UI shows _only_ ON/OFF button in the Device Page:

<img width="325" height="223" alt="Entities" src="https://github.com/user-attachments/assets/3ac14aee-61c0-480e-ab61-b7104b65898e" />

But if you click on the Entity Name (surrounded in red) you can access the Full UI:

<img width="561" height="738" alt="image" src="https://github.com/user-attachments/assets/f996ed66-b0cb-4b95-9835-74dec1ebd60f" />
<img width="562" height="685" alt="image" src="https://github.com/user-attachments/assets/6a8f9f58-3a84-4da5-bece-be219f40d4e9" />

### 4.15 I have a Zhimei_fan_vx codec and the ON / OFF of the main light is reversed
Well you should _**REALLY**_ first check the chapter 4.13 as it is probably your main issue. If you still have an issue after that then it can be a problem of your device using reversed command for the main Light ON and OFF.

You can invert the commands sent by HA by reconfiguring your device(see configuration guide) and in the 'Technical' part select the **_Translator Set_** that reverts the ON / OFF. The same can be done in the Supplementary Controller options if needed.

### 4.16 I cannot download the Diagnostic Dump
Since HA 2026.8.3 (at least), the call to an external link (used by the Config Flow to download the Diagnostic Dump) must use a complete url, and not a relative url. The problem is that as integration owner we have no knowledge of it, and we can only rely on the URL provided by HA using the standard `get_url` feature.

If you are behind a proxy, this feature relies on the fact you properly configured at least the [external_url](https://www.home-assistant.io/integrations/homeassistant/#external_url). An upgrade to this component version 2.2.15 minimum is also needed.
