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