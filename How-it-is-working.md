## Our beloved Devices, Remotes and Phone Apps
Someone in China a few years ago found a _**STUPID**_ but cheap way to be able to control a device from a Phone App using Bluetooth but without the need to effectively _pair_ (I mean real Bluetooth Pairing) the phone or the remote with it. Instead he decided that he would use one of the feature of Official Bluetooth to broadcast commands, exactly as an IR Remote would do, but using _**Bluetooth Low Energy ADVertising**_ (BLE ADV).

### Why it is Stupid
Because BLE ADV is not done for that: it is done to braodcast a list of services available to control a Bluetooth LE Device. As such this list is static (not changing over time), and standard Bluetooth builds some processes around it, and it has consequences:
* We cannot use standard Bluetooth interfaces to handle this protocol as it would rework the messages (merge them, ...)
* The same message cannot be sent multiple times, as exact same BLE ADV messages are ignored by most Bluetooth implementations (considered already handled), so the message needs to be assigned a unique transaction number on each new command.
* The message is broadcasted BUT must command only one specific targeted device, so the device receiving it must know if this message is for itself or for another device. To do so it still have to agree on a kind of ID with its controller, added to each message. The consequence is that one still has to do a kind of Pairing to share this ID in between the Device and the Controller.
* There is no feedback: the Device NEVER publishes its state so in order to know the Device state one has to listen to ALL messages targeting the device and extrapolate its state, which can be quite a difficult process...

### Why it was cheap
Well because they probably could reuse the same command stack that was available previously with IR, wrapping it in a BLE ADV command and with such process they managed to communicate with the Device from a Phone App, without the need to develop a brand new Bluetooth LE standard protocol.

### Why they make it more and more complex
Over time, more and more actors implemented the same kind of hack, and each of them needed to protect their technology and be sure only their Phone App could be used to control their Device, so that they could license the use of it by Device Manufacturers. The consequence is that dozens of Phone Apps appeared, some more or less the copy of others but with different branding, some completely different and each of them having their own way to send commands in the 31 characters of a BLE ADV message.

### Codecs
A command to control a Device is something very basic: it is usually a command code (Change Fan Speed) and for some of them one or several parameters (Fan Speed 2), but the resulting BLE ADV command is a 31 characters long encrypted command.

In fact the process on a Remote or Phone App can be split into 3 distinct steps:
1. The basic command build: transform a User Interface action into a set of command code and parameters
2. Encrypt this command code and parameters, the ID, a transaction number and various other parameters in a 31 characters string
3. Broadcast this string in BLE ADV

On the Device side the process is the reverse:
1. Listen to BLE ADV messages
2. Decrypt the string and extract the command code and parameters
3. Transform those codes into actions to be applied to the Device

## How is this component working
This component implements the 3 steps in both direct and reverse way: 
* **_direct_**: as Phone Apps and Remote it is able to build a command, encrypt it and broadcast it using BLE ADV
* _**reverse**_: as the Device it is able to listen to BLE ADV messages, decrypt them and extract the command and parameters

### The BLE ADV listen / send
This component is using highly non standard Bluetooth Interfaces (HCI raw interface, `ble_adv_proxy`) in order to be able:
* to queue messages for a Device, customizing a max transmission rate, ...
* listen to BLE ADV messages

### The Encryption / Decryption
For each protocol it supports, this component is able:
* to fully decrypt a BLE ADV message into a command code and parameters, as well as other config parameters (unique ID, transaction number, ...)
* to fully encrypt the same set of config / command into a BLE ADV message

This allows for instance this component:
* to listen to the messages exchanged in between an already paired controller and a device, decrypt them and extract the config (ID, ...), and then be able to duplicate it: your HA integration will then be able to control the Device without the need to pair with it as it will have extracted the ID of an already paired device.
* to listen to commands emitted by other controllers and apply the change to HA entities


### The Translators
Each protocol is also using a _default_ set of translators, usually the ones used by the corresponding Phone App: it is a list of action trigger <-> command and parameters translators. In HA language a translator is _simply_ a set of automations.

Still there is a problem with this model as a Device may not react exactly the same way to a given command and parameters ... Some have color temperature reversed, some others have a specific Night Mode, some hijack some commands and make them do what they want. As a consequence this component also propose alternative **_Translator Sets_** for particular cases.

In a near future it may also propose you ways to build your own automations and then avoid the need for new Translator Set for each particular Device.
