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
FUTHXD devices provides 2 services : heating and hygrostat. Both services are provided by different Enocean addresses and therefore are seen as 2 separate devices in HA. Both services requires separate teachin (please refer to Eltako user manual to initiate pairing procedure on the device). It is not possible to set the humidity treshold.
```
[myFUTH_heating]
address = 0xYYYYYYYY # base-ID of the device + 01
model = eltako/futh65d_heating

[myFUTH_hygrostat]
address = 0xYYYYYYYY # base-ID of the device + 12
model = eltako/futh65d_hygro
```
Setpoint temperature is taken into account by the FUTH model +/- 3°C compared to actual setpoint. If you want the FUTH to take the exact value, you have to push the button "priority_temperature" after each setpoint change.