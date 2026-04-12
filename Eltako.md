# FSB14
Cover-actor with 2 channels
* Locate the aktor which have to be paired to HA (press the already working switch and it should blink)
* For channel 1 set the top rotary-knob to "180", for channel 2 set it to "200"
* Set the middle knob to "LRN", the FSB14 starts blinking and is in "learn"-mode
* Open the HA-device which should be paired and klick the "_pairing" button.
* The blinking actor should stop after some seconds.
* Switch back the middle knob to were it was (for me it was 0)
# F4SR14-LED
4 channel light-actuator
* Locate the module which have to be paired to HA (press the already working switch and it should blink)
* Set the channel you want to pair with with the bottom rotary-knob (1-4)
* Set the middle knob to "LRN", the FSR14 starts blinking and is in "learn"-mode for the selected channel
* (the top rotary-knob seems to be not relevant)
* Open the HA-device which should be paired and klick the "_pairing" button.
* The blinking actor should stop after some seconds.
* Switch back the middle knob to were it was (for me it was 3) and set the buttom-knob to where it was (for me it was "Auto")
# FSR61
In-wall light-actuator
* Set the button knob to 40 (direction key)
* Set the top knob to "LRN", the FSR61 is in "learn"-mode
* Open the HA-device which should be paired and klick the "_pairing" button.
* The blinking actor should stop after some seconds.
* Switch back the knobs to where they were
* To get the actual state of the Light the acknowlege-telegram have to be enabled
  * Set the top knob to CLR
  * (in less thant 10 seconds) Turn the button knob 3 times counter clockwise to the end
  * LED should be 2 seconds solid on and then off
# FSB61
0. Make sure that confirmation telegrams are enabled on your FSB61. If needed, have a look at your user manual for the procedure. Otherwise, you won't get any feedback from the cover and this won't work.
1. In the device file, add the following lines:
```
[myFSB61]
address = 0xYYYYYYYY # address of your FSB61
model = eltako/FSB61
sender = 0xFFXXXXXX # base id of your EnOcean transceiver + unique offset
```
2. Restart the addon to add your device and open the device page. You should have something like this:
![image](https://private-user-images.githubusercontent.com/73297795/293577248-ececaa3b-0370-45ba-b60a-961285881409.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTI3NDE3MTcsIm5iZiI6MTc1Mjc0MTQxNywicGF0aCI6Ii83MzI5Nzc5NS8yOTM1NzcyNDgtZWNlY2FhM2ItMDM3MC00NWJhLWI2MGEtOTYxMjg1ODgxNDA5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA3MTclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNzE3VDA4MzY1N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTUwY2RjYTEzODZmMDVjY2ZiOTcyYjFlZmMyMmEzY2I4MTBhZTQ2MDEzMWJlMzJjNjllY2Y5N2M2OWNhZmZjMzAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.60sXo3l2NOZo8YxEIWLbdkxnCtVFHFyy2nqcCuUm2eA)
3. Put the FSB61 into PC pairing mode (lower rotary = MAX, upper rotary = LRN). The FSB61 LED should start blinking.
4. Go to the HA device page of your FSB61 and click the `pairing` button. The FSB61 led should stop blinking indicating pairing success.
5. Set the FSB61 rotary switches back to your required working configuration.
6. Set `shut_time` to the time in seconds (adjustable by steps of 100 ms) necessary to move the cover from TOP position to BOTTOM position.
7. That's it.
# FUD61 and FLD61
```
[myFUD61]
address = 0xYYYYYYYY # address of your FUD61
model = eltako/FUD61
sender = 0xFFXXXXXX # base id of your EnOcean transceiver + unique offset
```
# FUD14
* For pairing it's needed to set the upper rotary switch to PCT and the middle rotary switch to LRN
```
[myFud14]
address = 0xYYYYYYYY # address of you FUD14
sender  = 0xFFXXXXXX # unique id of the usb300 + offset
model = eltako/fud14
```
# FSR14-4x and FSR14-2x
* Pairing works identically with the F4SR14-LED described above
```
[myFSR14]
address = 0xYYYYYYYY # address of you FSR14
sender  = 0xFFXXXXXX # unique id of the usb300 + offset
model = eltako/fsr14
```
# FUTH65D, FUTH55D and FUTH55ED
FUTHXD devices provides 3 services : control, heating and hygrostat. Both services are provided by different Enocean addresses and therefore are seen as 2 separate devices in HA. Both services requires separate teachin (please refer to Eltako user manual to initiate pairing procedure on the device). It is not possible to set the humidity treshold nor the night temperature delta. When setting a setpoint temperature from HA, the FUTH is blocked until 1 hour or if you send a setpoint temperature of 0 from HA.
```
[myFUTH_control]
address = 0xYYYYYYYY # base-ID of the device + 01
model = eltako/futh65d_control

[myFUTH_heating]
address = 0xYYYYYYYY # base-ID of the device + 01
model = eltako/futh65d_heating

[myFUTH_hygrostat]
address = 0xYYYYYYYY # base-ID of the device + 12
model = eltako/futh65d_hygro
```
# FAM14
**This is from the excellent post by [@tbarbette](https://github.com/tbarbette) in [mak-gitdev/HA_enoceanmqtt#16](https://github.com/mak-gitdev/HA_enoceanmqtt/discussions/16) (https://github.com/mak-gitdev/HA_enoceanmqtt/discussions/16#discussioncomment-6281088).**

-------
First launch the enoceanmqtt with the default enoceanmqtt.conf correctly configured but don't bother adding buttons or else. The idea is to recover the baseid of your USB300 in the MQTT integration.

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/8c54334c-b7e1-4baf-b381-6726f6172c1e)

You'll have normally one device, look for that : 

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/dec602c5-4f70-44e5-a44c-3ebfa6f7fef2)

And get the base id there :

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/ad4551f6-cd48-439e-8eb5-43e409450710)


Then, with the base ID you can invent some sender IDs to create virtual switch buttons, exactly like the physical ones you probably have.
Add the following for each light (yes, it will be long). My base id is 0xFFEDA9XX. I used the number of my relays as last digits.

```
[relay/PorchLight]
address = 0xFFFFFFFF
sender = 0xFFEDA921
rorg    = 0xF6
func    = 0x02
type     = 0x01
virtual = 1
```

Then, the button will appear in Home Assistant.

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/6b7ec83c-88b3-4e0f-90e0-79a1b4399836)

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/9ef39654-e3dd-4d30-88d4-ee47f10622ab)

A0, A1, B0, B1 are basically like pressing the 4 buttons of the physical switches.
You can start the learning process on your F4SR14-LED like the physical switches, one by one. Yes it's long and painful.

Basically now it should work, but the buttons are not very convenient... So what you want is to create virtual "template" switch. But first, for those button to reflect the state of your light, you want also to integrate the feedback from the FAM14. After actionning each interruptor (virtual or physical), you'll get a message in "response" to the  switch being pressed in the enoceanmqtt log. 

Why? Even if you manage to record the state when you interact with relays from HA, the physical buttons are still there and you want their feedback too.

Create "state" entities in enoceanmqtt.conf with the address, one by one:

```
[relay_state/Porch]
rorg    = 0xf6
func = 0x02
type = 0x01
address = 0xFFE80D01
```
The funny part is that it's the same device type. The reason is the FAM14 basically echo the datagram with the current state of the relay. So it appears as a switch... But it actually reflects the state of the relay :) 

Okay, you get the "actioner", and the "state", let's build a nice button out of that :

```
switch:
  - platform: template                                                                                                                                                                                                                                        
     switches:
      porch_light:                                                                                                                                                                                                                                                        
        friendly_name: Porch power
        value_template: "{{ is_state('binary_sensor.e2m_relay_state_porch_bo_pressed', 'on') }}"
        turn_on:
          - service: select.select_option
            data:
              option: AO
            target:
              entity_id: select.e2m_relay_porchlight_action
        turn_off:
          - service: select.select_option
            data:
              option: AI
            target:
              entity_id: select.e2m_relay_porchlight_action
```

And tadaaam :

![image](https://github.com/mak-gitdev/HA_enoceanmqtt/assets/248961/cf004ce2-3d23-45d6-aee4-9df3c29d48da)


A bit painfull to create 24 relays, but once done it works like a charm :) 

# FDH62NP
Use EEP F6-02-01 to monitor FDH62NP state.

```
[myFDH62NP]
address = 0xXXXXXXXX
rorg = 0xF6
func = 0x02
type = 0x01
```
# FJ62 and TF61J
Both `eltako/fj62` and `eltako/tf61j` are available.

```
[myFJ62]
address = 0xXXXXXXXX
model = eltako/fj62
sender = 0xFFXXXXXX # base id of your EnOcean transceiver + unique offset
```
Once device is created, `shut_time` entity must be set with the time it took to completly shut the cover. This is mandatory in order the set position command can work correctly.