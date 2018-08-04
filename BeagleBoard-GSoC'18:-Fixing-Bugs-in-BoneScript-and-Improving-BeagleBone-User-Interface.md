This is a Google Summer of Code 2018 project under [BeagleBoard.org Foundation](https://summerofcode.withgoogle.com/organizations/5740586020110336/) aimed at : 
1. **Fixing Bugs in BoneScript reported at [beagleboard/bonescript/issues]( https://github.com/beagleboard/bonescript/issues?q=is%3Aopen+is%3Aissue+label%3Agsoc-2018)**
2. **Improving the [Bone101 BeagleBone User Interface](http://jadonk.github.io/bone101/Support/bone101/UI/)**

## Project Details 

**Code** : [BoneScript](https://github.com/jadonk/bonescript) , [BeagleBone-UI](https://github.com/jadonk/bone101/tree/gh-pages/Support/bone101/UI) ([Live Preview](http://jadonk.github.io/bone101/Support/bone101/UI/))<br>
**Mentors** : Jason Kridner,  Anuj Deshpande, Michael Welling <br>
**GSoC Project Page** : https://summerofcode.withgoogle.com/dashboard/project/6558422816784384/overview/ <br>
**Project Final Video** : TBD <br>
**Project Intro Video** : https://www.youtube.com/watch?v=ZKOccMBiL5s <br>


## Introduction
[**BoneScript**](https://www.npmjs.com/package/bonescript) is an existing Node.js library specifically optimized for the Beagle family of boards and featuring familiar Arduino function calls, exported to the browser.The primary aim of this project is to solve most of the open issues reported and add new features which will improve the user experience.
The issues reported at [beagleboard/bonescript/issues]( https://github.com/beagleboard/bonescript/issues?q=is%3Aopen+is%3Aissue+label%3Agsoc-2018) have been categorized into : 
* [Feature Requests](https://github.com/vaishnav98/bone101/wiki/BeagleBoard-GSoC'18:-Fixing-Bugs-in-BoneScript-and-Improving-BeagleBone-User-Interface#feature-requests)
* [Suggestions/Improvements](https://github.com/vaishnav98/bone101/wiki/BeagleBoard-GSoC'18:-Fixing-Bugs-in-BoneScript-and-Improving-BeagleBone-User-Interface#suggestionsimprovements)
* [Bugs and Compatibility Issues](https://github.com/vaishnav98/bone101/wiki/BeagleBoard-GSoC'18:-Fixing-Bugs-in-BoneScript-and-Improving-BeagleBone-User-Interface#bugscompatibility-issues)

**Project Status**

| Feature Requests  | Suggestions/Improvements | Bugs/Compatibility Issues |
| -------------  | -------------  | ------------- |
| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) C Module Support  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) module.exports instead of exports  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) PWM UDEV delays |
| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Interchanging Analog/Digital Functions | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) [Explicit Sync/Async Functions](https://github.com/beagleboard/bonescript/issues/39)  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Spikes in PWM Output  |
| ![#f7ff28](https://placehold.it/15/f7ff28/000000?text=+) HCSR04 Sensor Support |![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Node-Style Callbacks | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Pin Mux Error |
| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Remote BoneScript Upload |![#00ff00](https://placehold.it/15/00ff00/000000?text=+)  Callback Documentation | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Handle debugfs not mounted  |
| ![#f7ff28](https://placehold.it/15/f7ff28/000000?text=+) Support for Snappy Ubuntu Core | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) [Use npm module `forever` to autoload](https://github.com/beagleboard/bonescript/issues/33)  | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) [SerialParsers Issue](https://github.com/beagleboard/bonescript/issues/25) |
| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Smooth PWM Output | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+)[ I2C Functions](https://github.com/beagleboard/bonescript/issues/28) | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) AnalogWrite Error  |
|![#00ff00](https://placehold.it/15/00ff00/000000?text=+) BeagleBlue Servo, IMU, BMP Support| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) TypeScript Definitions| ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) [Unable to unload conflicting slot](https://github.com/beagleboard/bonescript/issues/47)  |
| ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) [Blank EEPROM before writing](https://github.com/beagleboard/bonescript/issues/12) | | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+)[ Inverted PWM Polarity](https://github.com/beagleboard/bonescript/issues/37) |
| ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) [Stepper Motors](https://github.com/beagleboard/bonescript/issues/40) | | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) [Failed to find devicetree fragment bspwm](https://github.com/beagleboard/bonescript/issues/22) |
|  |  |  |
| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+)  **Fixed & Merged** | ![#f7ff28](https://placehold.it/15/f7ff28/000000?text=+) **Partially Fixed / Not Merged** | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+)  **Not Fixed**|

<br>

[**BeagleBone User Interface (BBUI)**](http://jadonk.github.io/bone101/Support/bone101/UI/) is a browser based interactive User Interface that allows a user to interact with a BeagleBone board with minimal to no coding experience, the BBUI features a drag and drop interface that allows a user to communicate to the board and use the ADC pins, digital (Inputs, Outputs, PWMs) pins, and the user LEDs on the board, the BBUI development was started from [Jason Kridner's](https://github.com/jadonk/) BBUI rewrite and from [this GSoC '16 Project](https://github.com/amragaey/bone101/wiki/BeagleBoard-GSoC'16:-Improving-Bone101-Experience).
<br>
<br>
![BeagleBone User Interface](https://github.com/vaishnav98/bone101/blob/gh-pages/static/images/bbui-screenshot.png)
<br>

## Fixing Bugs in BoneScript

[**BoneScript**](https://www.npmjs.com/package/bonescript) library even though being widely used by BeagleBone users has some bugs and unfinished features.The primary aim of this project was to solve most of the open issues reported and add more features which will improve the User Experience.The approach followed for solving the issues are briefly described under the following topics.

### Feature Requests

These are issues that deal with requests to add some additional features to BoneScript which improves the usability of the library. These issues come under this category :- 

* **Add C Module Support**
* **Interchanging Analog and Digital Functions**
* **HCSR04 UltraSound Sensor Support**
* **Remote BoneScript Upload**
* **Support for Snappy Ubuntu Core**
* **Smooth PWM Output**
* **BeagleBone Blue Servo, IMU, BMP Support**


### Suggestions/Improvements

* **module.exports instead of exports**
* **Node-style Callbacks**
* **Callback Documentation**
* **TypeScript Definition**

### Bugs/Compatibility Issues

* **PWM UDEV delays**
* **Spikes in PWM Output**
* **PinMux Errors**
* **Handle case when debugfs not mounted**
* **Analogwrite Error**

## Improving BeagleBone User Interface

### PocketBeagle Support
### BaconBits Support
### BeagleBone Blue Support

## Conclusion

## Additional Details

* [**Project Proposal**](https://www.elinux.org/BeagleBoard/GSoC/fix-bugs-bonescript)
* [**Weekly Project Report Thread**](https://groups.google.com/forum/#!topic/beagleboard-gsoc/s4DJe2uT2Ms)
* [**BeagleBone UI Test Video**](https://www.youtube.com/watch?v=beSEHp7i1MU)
* [**BeagleBone UI BeaglBone Blue Test Video**](https://www.youtube.com/watch?v=3E8CzQtrDGg)
* [**BeagleBone UI BaconBits Cape Prototype Test Video**](https://www.youtube.com/watch?v=T_o67CsHyF0)
* [**node-roboticscape Servo,IMU,BMP Test video**](https://www.youtube.com/watch?v=DJVYEqqzAJI)
* [**Creating BoneScript Snaps for Ubuntu Core**](https://github.com/vaishnav98/bb-blinkusr)
* [**BoneScript C Module Support : MRAA Examples**](https://github.com/vaishnav98/bone101/tree/gh-pages/examples/extras/C-modulesFromJS)
* [**BoneScript Smooth PWM Output Test Video**](https://www.youtube.com/watch?v=_CiSsroef18&feature=youtu.be)
* **IRC nickname**: vaishnav98_ (#beagle-gsoc, #beagle)
               