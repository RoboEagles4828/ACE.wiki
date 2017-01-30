We use the CMUCam5 aka Pixy for vision.
More information can be found [here](http://www.cmucam.org/projects/cmucam5).

# Config
1. Open Pixymon and connect through USB
2. Reset settings to default
3. Increase signature 1's range to 7 or higher
4. Brightness: `cam_setBrightness(26)`
5. Exposure: `cam_setECV(52738)`
6. White Balance: `cam_setWBV(8017984)`
7. Pan Servo: `rcs_setPos(1,400)`
8. Tilt Servo: `rcs_setPos(1,700)`

#API
* get white balance : `cam_getWBV()`
* set white balance : `cam_setWBV(INT32 wbv)`
* get exposure value: `cam_getECV()`
* set exposure value: `cam_setECV(INT32 exposure)`
* get brightness    : `cam_getBrightness()`
* set brightness    : `cam_setBrightness(INT8 brightness)`