# WORK ON GOING

We all want to be able to control our Smart Ceiling Fan / Lamp Devices thanks to Wall Switches, it is much more user-friendly than having to find the remote or even use the HA App:
* When you enter a room, you just want to press a button to have your device starting the way you like, or as it was the last time you switched it OFF
* When you leave a room, you just want to press a button to switch OFF everything

Still there is a problematic: you usually have one Wall Switch, whereas the remote has between 10 to 15 buttons... There is absolutely no chance you can control the same way your device with a standard wall switch than with the remote: you will have to make choices.

# Using standard Wall Switch (Not Smart)
You just use the standard wall switch to cut the power of your device, and the result is not very good... The main reason is that when you switch it OFF, you cut the power of the device, and then:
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

# Using a unique Smart Switch NOT cutting the power of the device
Yeah, yeah, yeah, I am hearing you scream to hell: "The switch should work even if HA is down!" and it is not the case using this solution. Fine. But you still have a remote so you still have a solution in case HA is down, and if you tell me you never use your remote, then it means you have no Fan, no light Brightness / color (or you do not use them) and then yes, this solution is not done for you, check next one.

## Defined Scene at switch ON
The simplest solution by far, consisting in having the device entities always all switched OFF if at least on is ON, and started as a predefined scene if they are all OFF.

1. Define a fixed [scene](https://www.home-assistant.io/docs/scene/) with the state of your entities as you want them to be started
2. Define an automation triggered when the wall switch is pressed / toggled:
  * If at least one entity is ON:
    * We consider this is a global "Switch OFF" action
    * All entities are switched OFF
  * Else (all entities are OFF):
    * We consider this is a global "Switch ON" action
    * turn_on the fixed scene

TODO: add examples

## Restored scene (partially or fully) at switch ON
On switch ON you want to restore the state of the entities as they were when they were switched OFF, or at least the entities you want, and maybe some others forced ON.

The idea is to put in place an automation triggered when the wall switch is pressed / toggled:
* If at least one entity is ON:
   * We consider this is a global "Switch OFF" action
   * The state of the entities we want to restore is saved (in a dynamic `scene` for instance)
   * All entities are switched OFF
* Else (all entities are OFF):
   * We consider this is a global "Switch ON" action
   * All entities are restored as they were at switch OFF
   * Some entities are forced ON

This requires an important level of customization: some would probably like: 
* to always restore everything as it was at switch OFF (even if only the fan was ON at switch OFF and that then you enter the room by night?)
* to always switch ON some entities (the Main Light, as this is what people usually want pressing a wall switch)
* to never restore some entities (the Second Light? the Fan?).

TODO: add blueprint and example

# Using a unique Smart Switch cutting the power of the device
This solution is from far the more complex to put in place, it is not perfect, but it answers the need of "The switch should work even if HA is down!". I personally discourage it given its complexity and then I will not provide any further help than what follows.

So how to do that? Well the drawbacks of cutting the power of the device have been listed in the chapter "Using a standard wall switch", let's see if we can mitigate them thanks to the fact the wall switch is smart.

Still there will ALWAYS be some drawbacks at switch ON (whatever the solution chosen) when the device is powered ON:
* It needs some time to start, maybe 1 or 2 seconds, and during this elapsed it CANNOT receive commands
* It will always start with a default state, usually Main Light 100% Brightness with neutral White, and then even if you re send commands quickly to change this afterwards you will always see this default state first, and it could look like a flash at night.

## Defined Scene at switch ON
The idea is globally the same than with a smart device not cutting the power of the device.

1. Define a fixed [scene](https://www.home-assistant.io/docs/scene/) with the state of your entities as you want them to be started
2. Define an automation triggered when the wall switch is switched OFF:
    * All device entities are switched OFF, in order to align the HA state with the effective state
3. Define an automation triggered when the wall switch is switched ON:
    * Wait 1s or 2s (so that the device can start)
    * turn_on the fixed scene
4. Define an automation to workaround the fact the remote cannot work:
   When the remote is used while the Wall Switch is OFF, it still updates HA entities state (if synchronized) and then we can do something.
    * If the Wall Switch is OFF and one of the entities is switched ON, then Switch ON the wall switch (WARN: it will trigger automation3 and reset them to the fixed scene!)

TODO: add examples

## Restored scene (partially or fully) at switch ON
The worse... Not sure I will detail it one day...

TODO: detail it