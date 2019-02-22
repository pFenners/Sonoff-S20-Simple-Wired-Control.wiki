# Background
- I have an OX CNC machine the uses the xPRO v3 controller: https://github.com/Spark-Concepts/xPRO/wiki
- I wanted the xPRO to be able to turn on and off my Makita router and Dust Vac when a CNC job is started (both run off of 240v).

# Problem
- The xPRO v3 has spindle control but this is not capable of controlling mains powered devices without the use of an external relay
- The spindle control is by default PWM (on v3 of the controller) but my Makita is a simple on/off router

# Solution
My solution is to use two Sonoff S20's flash with custom firmware. Both will be connected to the xPRO controller and will be toggled on and off when the M03 and M05 g-code commands processed by the controller.

You can connect multiple S20's to the same pin on the xPRO to control multiple devices (in my case both the Router and Vac).

# Why use the Sonoff S20?
- I had some spare lying around (they are cheap).
- The have mains rated relays and handle loads up to 10A.
- There are plenty of guides around on how to customise them.
- They are enclosed so will keep me safely away from mains voltage.


How to
-------

https://github.com/Spark-Concepts/xPRO/wiki/3.-Updating-GRBL-Firmware#method-2-via-the-arduino-ide-all-platforms


Connect GND from the S20 to a GND pin on the xPRO
Connect the input pin on the S20 to the Coolant enable pin on the xPRO

