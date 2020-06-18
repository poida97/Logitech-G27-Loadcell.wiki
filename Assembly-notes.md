Assembly Notes

Tested on G27, also likely to work with G25 and G29/G290
![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/81XCDKEBFNL._AC_SL1500_.jpg)

Load Cell amplifier. Later builds did not have two variable resistors as they were found to not give any significant benefit.
![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_085628.jpg)

Remove screws from the base
![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_191352.jpg)

Load Cell mount - to replace the original spring bottom housing
![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_204439.jpg)

Top spacer/spring consisting of bolt, washer, rubber hose, washer. The rubber hose works as a spring to give a small amount of pedal movement, to simulate brake line flex.
![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_204425.jpg)

Bottom spacer consisting of spacer, bolt and nut. The nut should be adjusted to vary the height of the pedal.
![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_204428.jpg)

All mechanical components
![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_204421.jpg)

![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_204626.jpg)

![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_204700.jpg)



Assembling into pedal. Note use of clutch spring. The original brake spring was moved across to the clutch to make the clutch feel heavier. The clutch spring is used to ensure that there is no force on the load cell when the pedal pressure is released.
![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_215042.jpg)

![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_215105.jpg)

![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_220148.jpg)


Completed installation. Note the original potentiometer is not connected to anything. Instead the pot wires are connected to the load cell amplifier.

When installing the wiring, make sure to not short out wires, always insulate connections with heat-shrink. Also take care in mounting the amplifier board, as the connections can short out on the back of the board if it is mounted directly to the steel pedal base. 

It is a good idea to glue the jumper wires in place to stop them from working loose.

The electrical connections should be made as follows:

* Load Cell Red wire to Amplifier board J1 terminal 3.3V
* Load Cell Black wire to Amplifier board J1 terminal  V+
* Load Cell White wire to Amplifier board J1 terminal  V-
* Amplifier board J1 terminal GND not connected.

* Amplifier board J2 terminal 3.3V to Logitech pedal harness Red wire
* Amplifier board J2 terminal Brake to Logitech pedal harness White wire
* Amplifier board J2 terminal Clutch not connected
* Amplifier board J2 terminal GND to Logitech pedal harness Black wire

The R_GAIN trimpot is used to adjust the amount of force needed on the pedal to produce a given output. If you install the amplifier board inside the Logitech pedal base then you will need to pull the pedal base apart in order to make further adjustments. On the other hand if you have removed the bare pedal assemblies from the base and custom installed them into your sim rig, then the trimpot adjuster might be more accessible. Either way, you should find that using a multimeter to set a resistance of about 400 Ohms will be close to what you need, and you will not need to access the adjustment again.

You should also keep in mind that each time that the PC is powered up, or the Logitech wheel USB cable is connected to the PC, the wheel will recalibrate itself by spinning left and right through the full range. The same is also true for the pedals, and the first time that each of the pedals are pressed and released, this calibrates the full range of each pedal. So you should make sure to push each pedal as far as you normally would when racing.

![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_225929.jpg)

![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200507_230430.jpg)


Load cell amp, spring bottom housing with load cell fitted, and spacer.
![](https://github.com/poida97/Logitech-G27-Loadcell/blob/master/IMG_20200610_152057.jpg)