# Soft button
[Using the NodOn soft button (D2‐03‐0A)](https://github.com/ChristopheHD/HA_enoceanmqtt-addon/wiki/Using-the-NodOn-soft-button-%28D2%E2%80%9003%E2%80%900A%29)

# Repeater mode
You can activate repeater mode on some Nodon modules (1 actuator, 2 actuator and roller shutter).
To do so, you need to set an additional `enoceanmqtt.devices` entry with the same address as the module:
```
[repeater]
address         = 0xYYYYYYYY
model = nodon/repeater
```
This additional entry can have any name. `YYYYYYYY` is the device address.
Restart the addon after updating the configuration and the repeater configuration will be available in the device configuration section.

<img width="300" height="70" alt="image" src="https://github.com/user-attachments/assets/2475cc5c-c830-43ca-9826-30f9323da2e2" />

