HA_enoceanmqtt is just an Home Assistant overlay for [enoceanmqtt](https://github.com/embyt/enocean-mqtt).   
This overlay is in charge of automatically creating and managing your devices using MQTT devices in Home Assistant.  
At startup, all specified devices are created or updated in Home Assistant such that you can directly interact with the device.  
Your devices will be available in Home Assistant under the MQTT integration's devices and entities.  

For enoceanmqtt to handle your device, you have to manually declare it in your configuration file or device configuration file for addon users. Devices can be declared via EEP or model 
For that, adapt the [example file](https://github.com/ChristopheHD/HA_enoceanmqtt-addon/blob/master/addon/enoceanmqtt.devices.sample).
Device configuration using EEP:
```
[<your_device_name>]
address = <your_device_address>
rorg = <your_device_rorg>
func = <your_device_func>
type = <your_device_type>
```
Device configuration using model
```
[<your_device_name>]
address = <your_device_address>
model = <your_device_model>
```
Compatible EEP and device model can be found [here](https://github.com/ChristopheHD/HA_enoceanmqtt-addon/wiki/Supported-devices).

<b>Your device name shall contain neither spaces nor special characters, with the exception of `_`, `-` and `/`.</b>   
**Tip**: You can use `/` in your device name, e.g. `[lights/livingroom]`, to group your devices by type when exploring MQTT messages. The `/` character will be converted to `_` in the device name reported in Home Assistant (`lights_livingroom`).

Refer to [[Finding your device ID]] to know how to find your device address.