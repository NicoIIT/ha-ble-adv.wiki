We all want to be able to control our Smart Ceiling Fan / Lamp Devices thanks to Wall Switches, it is much more user-friendly than having to find the remote or even use the HA App:
* When you enter a room, you just want to press a button to have your device starting the way you like, or as it was the last time you switched it OFF
* When you leave a room, you just want to press a button to switch OFF everything

Still there is a problematic: you usually have one Wall Switch, whereas the remote has between 10 to 15 buttons... There is absolutely no chance you can control the same way your device with a standard wall switch than with the remote: you will have to make choices.

# Using standard Wall Switch (Not Smart)
You just use the standard wall switch to cut the power supply of your device, and the result is not very good... The main reason is that when you switch it OFF, you cut the power supply of the device, and then:
1. It looses the previous state of all its entities, so when powered ON it setups a default state (Fan OFF, Light FULL white)
2. HA is not informed of this (switch OFF or ON) and then has de-synchronized states and cannot put in place mitigation actions
3. The Remote is no more working when the switch is OFF as the device is not powered

This is clearly not a recommended setup!

# Using Smart Switches
Yeah, a better idea! But which ones and how many? Well it depends what you want to control:
* If you want to control EVERYTHING (Fan On/Off/Speed, Light ON/OFF/Brightness/Color, ...) then you need to have very smart switches to do so but it is possible. Or replace the wall switch by the Remote...
* If you just want to control the On/Off of each entity, then the best is to have one On/Off smart switch per entity, or use a smart button with different triggers (single press / double press / long press) and use one trigger for each entity
* If you want to control only the global On/Off with one smart switch only, here we need to think about it!

I will not detail here the 2 first solutions, it is just a matter of synchronizing a smart switch state with an entity state in HA and I am sure one can find info for this by a quick search on his preferred search engine.

## Using a unique Smart Switch NOT cutting the power supply of the device
Yeah, yeah, yeah, I am hearing you scream to hell: "The switch should work even if HA is down!" and it is not the case using this kind of solution. Fine. But you still have a remote so you still have a solution in case HA is down, and if you tell me you never use your remote, then it means you have no Fan, no light Brightness / color (or you do not use them) and then yes, this kind of solution is not done for you, check the next ones.

In order to cover most needs and have a highly customizable solution, an helper [Blueprint](https://github.com/NicoIIT/ha-blueprints/blob/main/switch_multi_fixed_restored_scene.yaml) has been developed. It is based on 2 Optional parts (at least one should be defined still...):
* A "Fixed [Scene](https://www.home-assistant.io/docs/scene/)" defining the entities and their state to be setup on Switch ON, with then always the same values.
* A list of "Restored Entities" which state will be captured in an internal dynamic Scene at Switch OFF, and then restored at Switch ON

WARN: as per those definitions, the "Fixed Scene" and the "Restored Entities" cannot use common Entities...

In order to define the Fixed Scene, you can use the [Scene Editor](https://www.home-assistant.io/docs/scene/editor/) to start with, but I recommend to finish in yaml directly as the UI can be tricky to use and produces lots of Garbage...

In the details, the automation is triggered when the wall switch is pressed / toggled and processes as such:
* If at least one entity part of the "Fixed Scene" OR "Restored Entities" is ON:
   * We consider this is a global "Switch OFF" action
   * The state of the "Restored Entities" is saved in an internal dynamic Scene
   * All entities are switched OFF
* Else (all entities part of the "Fixed Scene" and "Restored Entities" are OFF):
   * We consider this is a global "Switch ON" action
   * The "Fixed Scene" is applied
   * All "Restored Entities" are restored as they were at last switch OFF thanks to the internal dynamic scene

Side Notes:
* you can define entities with a state OFF in the Fixed Scene so that they are taken into account in the "Switch OFF" case, but always OFF on Switch ON.
* the internal dynamic scene will be lost at HA Restart / Scenes Reload so on next switch ON after a HA restart the "Restored Entities" will not be restored. Another solution only based on ON/OFF state is covered by this [Blueprint](https://github.com/NicoIIT/ha-blueprints/blob/main/switch_multi_restore.yaml).

## Using a unique Smart Switch cutting the power supply of the device
This kind of solution is from far the more complex to put in place, it is not perfect, but it answers the need of "The switch should work even if HA is down!". I personally discourage it given its complexity and its drawbacks.

So how to do that? Well the drawbacks of cutting the power supply of the device have been listed in the chapter "Using a standard wall switch", we can mitigate them thanks to the fact the wall switch is smart.

Still there will ALWAYS be some drawbacks at switch ON (whatever the solution chosen) when the device is powered ON:
* It needs some time to start, maybe 1 or 2 seconds, and during this elapsed it CANNOT receive commands
* It will always start with a default state, usually Main Light 100% Brightness with neutral White, and then even if you re send commands quickly to change this afterwards you will always see this default state first, and it could look like a flash at night.
* The solution may require to setup some potentially impacting Options on your entities such as "Forced Turn ON" or "Force Color / Brightness refresh on start, see [Configuration Guide - Entities](https://github.com/NicoIIT/ha-ble-adv/wiki/Configuration-Guide#configure-lights--fans).

The idea is globally the same than with a smart device not cutting the power supply of the device, but more complex to put in place with automation allowing to synchronize states / save states / act on any device entity state change (need release v1.3.0 minimum) ... 

An example Blueprint is available [here](https://github.com/NicoIIT/ha-blueprints/blob/main/switch_ble_adv_with_power_cut.yaml), well documented, it _should_ work but it has not been tested with a real switch effectively cutting the power supply of a Device.

# Examples
In all examples, the device `my_device` is composed of 3 entities:
* a fan `fan.my_device_main_fan`
* a main light `light.my_device_main_light`
* a secondary light `light.my_device_second_light`

When needed by Blueprints, the `device_id` parameter is the id of the device to be controlled, it is much more easy to find it using the Graphical UI to create Automation from a Blueprint.

The Device Technical Parameter `Force Send` can be recommended in some examples, see [Configuration Guide](https://github.com/NicoIIT/ha-ble-adv/wiki/Configuration-Guide#technical-parameters)

## Examples for Button NOT cutting Power Supply of the Device
The controlling wall switch `button.my_button` is either:
* a button: the `press` action triggers the automation
* a switch used as a toggle: the change from "on" to "off" or the reverse triggers the automation

Common behavior:
* If all referenced entities are OFF, a press on the button is considered as a "Switch ON"
* If at least one referenced entity is ON, a press on the button is considered as a "Switch OFF"

The behavior of the different examples only differs on what is restored at Switch ON.

Blueprint used: [NicoIIT/switch_multi_fixed_restored_scene.yaml](https://github.com/NicoIIT/ha-blueprints/blob/main/switch_multi_fixed_restored_scene.yaml)

This Blueprint is not specific or linked to a BLE ADV device: it is standard and can apply to whatever entity list.

### Example 1.1: Full Restore as it was at switch OFF, with Fallback Scene

Behavior at Switch ON: 
* All restored entities are restored as they were on last switch OFF, with their last brightness / color setup.
* If no restored scene found (after HA restart for example), apply Fallback Scene

Drawbacks:
* If only the Fan was ON at switch OFF, only the Fan will be ON at switch ON, which can be a problem at night...

Automation example as seen in automation.yaml:

```
  alias: Full Restore
  description: ''
  use_blueprint:
    path: NicoIIT/switch_multi_fixed_restored_scene.yaml
    input:
      button_switch: button.my_button
      restored_entities:
      - light.my_device_main_light
      - light.my_device_second_light
      - fan.my_device_main_fan
      fixed_scenes_as_fallback: true
      fixed_scenes:
      - scene.my_fallback_scene
```
With Scene in scene.yaml:

```
  name: My Fallback Scene
  entities:
    light.my_device_main_light:
      state: 'on'
  metadata: {}

```

### Example 1.2: Fixed Scene and Partial Restore

Behavior at Switch ON:
* The Fixed Scene is applied
* All restored entities are restored as they were on last switch OFF, with their last brightness / color setup.

Automation example as seen in automation.yaml (at switch ON: Main Light always ON / Second Light always OFF / Fan restored):

```
  alias: Fixed and Partial Restore
  description: ''
  use_blueprint:
    path: NicoIIT/switch_multi_fixed_restored_scene.yaml
    input:
      button_switch: button.my_button
      restored_entities:
      - fan.my_device_main_fan
      fixed_scenes:
      - scene.my_fixed_scene
```
With Scene in scene.yaml:

```
  name: My Fixed Scene
  entities:
    light.my_device_main_light:
      state: 'on'
    light.my_device_second_light:
      state: 'off'
  metadata: {}

```


## Examples for Switch cutting Power Supply of the Device
The controlling wall switch is a switch `switch.my_switch`: when pressed it is going to state "on", and going back to state "off" when pressed again.

Common behavior: 
* the state of the switch is synchronized with the states of the entities: OFF if all entities are OFF, ON if at least one entity is ON
* when HA or a synchronized remote is used to switch ON an entity, the switch is also switched ON and only the switched ON entity is ON

The behavior of the different examples only differs on what is restored at switch 'Switch ON'.

Blueprint used: [NicoIIT/switch_ble_adv_with_power_cut.yaml](https://github.com/NicoIIT/ha-blueprints/blob/main/switch_ble_adv_with_power_cut.yaml)

This Blueprint can only be used with a BLE ADV Device (needs ha-ble-adv v1.3.0 minimum as it includes `Device Trigger` feature and entity options to Force the send of commands even if no change detected).

[Entity options](https://github.com/NicoIIT/ha-ble-adv/wiki/Configuration-Guide#configure-lights--fans) needed depending on the actions of your device on power supply cut:
* If your device changes Light Brightness / Color: 'Refresh Color / Brightness at light level'
* If your device changes Light State : 
   * if it switches it ON  by default: Command always sent - 'Turn OFF'
   * if it switches it OFF by default: Command always sent - 'Turn ON'
* If your device changes Fan State:
   * if it switches it ON  by default: Command always sent - 'Turn OFF'
   * if it switches it OFF by default: Command always sent - 'Turn ON'

### Example 2.1: Default Setup

Behavior at Switch ON: 
* All entities of the Device are restored as they were on last switch OFF, with their last brightness / color setup.
* If no entity is ON after restore (lost restore data after HA restart), all Light Entities are switched ON with their last brightness / color setup.

Drawbacks:
* If only the Fan was ON at switch OFF, only the Fan will be ON at switch ON, which can be a problem at night...

Automation example as seen in automation.yaml:

```
  alias: 'Default Setup'
  description: ''
  use_blueprint:
    path: NicoIIT/switch_ble_adv_with_power_cut.yaml
    input:
      button_switch: switch.my_switch
      device_id: 20ef9dac0d8cee7eb9fd7563fa1ada9b
      default_scenes: []
      delay_on:
        hours: 0
        minutes: 0
        seconds: 1
        milliseconds: 0
      fixed_scenes: []
```

### Example 2.2: Customized Default Setup

Globally same as previous, but the default behavior is customized by the "Default Scenes"

Behavior at Switch ON: 
* All entities of the Device are restored as they were on last switch OFF, with their last brightness / color setup.
* If no entity is ON after restore (lost restore data after HA restart), the "Default Scenes" are applied
* If no entity is ON after that, all Light Entities are switched ON with their last brightness / color setup.

Drawbacks:
* If only the Fan was ON at switch OFF, only the Fan will be ON at switch ON, which can be a problem at night...

Automation: same as 2.1 with specified "Default Scene".

Example default Scene in scene.yaml with only Main Light is switched ON, with last brightness / color:

```
  name: My Default Scene
  entities:
    light.my_device_main_light:
      state: 'on'
  metadata: {}

```

Example default Scene in scene.yaml with Main Light with forced brightness / color and Second Light switched ON with last parameters:

```
  name: My Default Scene
  entities:
    light.my_device_main_light:
      brightness: 8
      color_temp_kelvin: 2000
      state: 'on'
    light.my_device_second_light:
      state: 'on'
  metadata: {}

```

### Example 2.3: Partial or Full Fixed Scene
A fixed Scene is specifying the behavior at switch ON, it must define at least one entity with state ON.

Behavior at Switch ON: 
* The Fixed Scene is applied
* All entities of the Device not defined in the Fixed Scene are restored as they were on last switch OFF, with their last brightness / color setup.

Automation: same as 2.1 with specified "Fixed Scene".

Example Partial Fixed Scene in scene.yaml with only Main Light is switched ON, with last brightness / color, Fan and second light state restored:

```
  name: My Partial Fixed Scene
  entities:
    light.my_device_main_light:
      state: 'on'
  metadata: {}

```

Example Full Fixed Scene in scene.yaml, Main Light with forced brightness / color, Second Light and Fan always OFF (not restored):

```
  name: My Full Fixed Scene
  entities:
    light.my_device_main_light:
      brightness: 8
      color_temp_kelvin: 2000
      state: 'on'
    light.my_device_second_light:
      state: 'off'
    fan.my_device_main_fan:
      state: 'off'
  metadata: {}

```