The [Grove Shield FeatherWing](https://www.adafruit.com/product/4309) pinouts do not exactly match the pinouts from the Huzzah Feather:

![pinouts](https://github.com/Quitania/kohlenstoffdioxid/blob/master/docs/pinouts.png "Pinouts")

One difference is particular problematic: D9 and CHPD. The specification for the Huzzah Feather states that the CHPD (EN) pin must be pulled high or the board resets. 
The shield connects the pin to GND however. See [this issue](https://github.com/tamberg/fhnw-iot/issues/1) for a list of solutions.

Our result:

![result](https://github.com/Quitania/kohlenstoffdioxid/blob/master/docs/featherwing.png "Result")