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

The idea is globally the same than with a smart device not cutting the power supply of the device, but more complex to put in place with automation allowing to synchronize states / save states / act on any device entity state change (need release v1.2.9 minimum) ... 

An example Blueprint is available [here](https://github.com/NicoIIT/ha-blueprints/blob/main/switch_ble_adv_with_power_cut.yaml), well documented, it _should_ work but it has not been tested with a real switch effectively cutting the power supply of a Device.

It may be needed to setup the Technical Parameter `Force Send` to True for the Device to have it properly resend up to date commands on Switch ON, see [Configuration Guide](https://github.com/NicoIIT/ha-ble-adv/wiki/Configuration-Guide#technical-parameters).