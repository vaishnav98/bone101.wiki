This is a Google Summer of Code 2018 project under [BeagleBoard.org Foundation](https://summerofcode.withgoogle.com/organizations/5740586020110336/) aimed at : 
1. **Fixing Bugs in BoneScript reported at [beagleboard/bonescript/issues]( https://github.com/beagleboard/bonescript/issues?q=is%3Aopen+is%3Aissue+label%3Agsoc-2018)**
2. **Improving the [Bone101 BeagleBone User Interface](http://jadonk.github.io/bone101/Support/bone101/UI/)**

## Project Details 

**Code** : [BoneScript](https://github.com/jadonk/bonescript) , [BeagleBone-UI](https://github.com/jadonk/bone101/tree/gh-pages/Support/bone101/UI) ([Live Preview](http://jadonk.github.io/bone101/Support/bone101/UI/))<br>
**Mentors** : Jason Kridner,  Anuj Deshpande, Michael Welling <br>
**GSoC Project Page** : https://summerofcode.withgoogle.com/dashboard/project/6558422816784384/overview/ <br>
**Project Final Video** : https://youtu.be/94XxXs0rb7E <br>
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

## Trying Out the Project

### BoneScript
 To try out the changes included in latest BoneScript `beta` release(only a subset of changes), perform :
 
```
    sudo npm install --unsafe-perm -g bonescript@beta
```

To try out the entire set of changes made, perform :

```
    sudo npm install --unsafe-perm -g vaishnav98/bonescript#gsoc18
```

### BeagleBone-UI

To try out the live demo , head over to [**BeagleBone UI**](https://jadonk.github.io/bone101/Support/bone101/UI/)

To Serve the  Project locally, 
```
     git clone https://github.com/vaishnav98/bone101
     cd bone101
     jekyll serve

Navigate to the BeagleBone-UI from the bone101 landing page
```
## Fixing Bugs in BoneScript

[**BoneScript**](https://www.npmjs.com/package/bonescript) library even though being widely used by BeagleBone users has some bugs and unfinished features.The primary aim of this project was to solve most of the open issues reported and add more features which will improve the User Experience.The approach followed for solving the issues are briefly described under the following topics(_title for each issue links to the corresponding issue reported & the solution links to the corresponding merged pull request/commit_).

### Feature Requests

These are issues that deal with requests to add some additional features to BoneScript which improves the usability of the library. These issues come under this category :- 

* [**Add C Module Support**](https://github.com/beagleboard/bonescript/issues/13) - This issue relates with adding support for C Modules that are compiled on the target without writing separate bindings for each function.<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/170) - External C module support was achieved in BoneScript using [ffi library](https://www.npmjs.com/package/ffi) , the documentation for the newly exposed functions and some examples are available [**here**](https://github.com/jadonk/bone101/tree/gh-pages/examples/extras/C-modulesFromJS) (also see [**here**](http://beagleboard.github.io/bone101/Support/BoneScript/loadCModule/))
* [**Interchanging Analog and Digital Functions**](https://github.com/beagleboard/bonescript/issues/17) - This issue relates to adding features that make the user possible to use digital write/read functions on PWM/Analog pins and similarly analog read/write on digital pins.<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/171) ([also #162](https://github.com/jadonk/bonescript/pull/162)) - The solution was implemented as described in the issue itself: 
```
digitalRead on AIN: if value > 0.5 then return HIGH, otherwise return LOW
analogRead on DIN: return 0 or 1 depending on digital state
digitalWrite on PWM: set duty cycle to 0 or 1
analogWrite on DOUT: if value > 0.5 then set to HIGH, otherwise set to LOW
```
* [**HCSR04 UltraSound Sensor Support**](https://github.com/beagleboard/bonescript/issues/32) - This issue deals with adding support for HCSR04 UltraSound Sensor in BoneScript.<br>
[**Solution**](https://github.com/vaishnav98/bonescript/blob/pru-support/src/pru.js) - The issue was not completely solved as a working PRU firmware for acquiring HCSR04 sensor readings could not be found, however a general PRU firmware Loading support for BoneScript was added, the documentation for the newly exposed functions and examples are available [here](https://github.com/vaishnav98/bonescript_pruexamples).

* [**Remote BoneScript Upload**](https://github.com/beagleboard/bonescript/issues/49) - This issue deals with adding support for remotely uploading BoneScript code to the board in a secure manner.<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/175) - The Remote Script upload solution was implemented making use of the already existing BoneScript RPC Server, also a socket.io middleware based hash challenge authentication was implemented for a secure solution.The secure server can be started by creating a configuration file at the path `/etc/default/bonescript` with the following contents :  
```
{
 "hash": true,
 "passphrase":"9f735e0df9a1ddc702bf0a1a7b83033f9f7153a00c29de82cedadc9957289b05"(replace with your password hash SHA256),
 "port": 8000 ,
 "directory": "/usr/share/bone101"
 }
(or)
{
 "hash": false,
 "passphrase":"testpassword"(replace with your password),
 "port": 8000 ,
 "directory": "/usr/share/bone101"
 }
```
An example for making remote BoneScript calls and starting the secure server is demonstrated [**here**](https://github.com/vaishnav98/bonescript/blob/master/test/test-rpc_secure.js)

* [**Support for Snappy Ubuntu Core**](https://github.com/beagleboard/bonescript/issues/48) - This issue relates to providing steps for installing BoneScript on Snappy Ubuntu Core and providing instructions for creating BoneScript projects as [Snap](https://snapcraft.io/) Packages.<br>
[**Solution**](https://github.com/vaishnav98/bb-blinkusr) - Steps for installing BoneScript and creating BoneScript Snaps on Snappy Ubuntu core were provided and tested on these images for the BeagleBone ( [Ubuntu Core 16](https://github.com/vaishnav98/bb-blinkusr) , [Ubuntu 18.04 ROS Image](https://rcn-ee.net/rootfs/bb.org/testing/2018-06-17/bionic-ros-iot/) )

* [**Smooth PWM Output**](https://github.com/beagleboard/bonescript/issues/30) - This issue relates to fixing the slight disturbances in PWM output(sudden zero duty cycle writes) that occurs while sweeping PWM frequencies.<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/171) - The disturbances in PWM Output was fixed and a demonstration video for the PWM output before and after the changes is available [**here**](https://www.youtube.com/watch?v=_CiSsroef18&feature=youtu.be)

* [**BeagleBone Blue Servo, IMU, BMP Support**](https://github.com/jadonk/bonescript/issues/177) - This issue relates to adding support for using BeagleBone Blue I/O through BoneScript.<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/178) - Support for BeagleBone Blue Servos, IMU and BMP was implemented in BoneScript after fixing the build issues and adding the additional  bindings to [node-roboticscape](https://github.com/jadonk/node-roboticscape/pull/5) . A video demonstrating the new features is available [**here**](https://www.youtube.com/watch?v=DJVYEqqzAJI)

### Suggestions/Improvements

These are issues that deal with suggestion/improvements tp the library. These issues come under this category :- 

* [**module.exports instead of exports**](https://github.com/beagleboard/bonescript/issues/24) - This issue deals with replacing the use of exports alias in BoneScript with module.exports <br>
[**Solution**](https://github.com/jadonk/bonescript/pull/166) - Replaced the use of exports with module.exports as suggested in the issue.

* [**Node-style Callbacks**](https://github.com/beagleboard/bonescript/issues/38) - This issue deals with supporting Node-Style Error first callbacks in BoneScript instead of the old style single object callbacks. <br>
[**Solution**](https://github.com/jadonk/bonescript/pull/174) - Added support for Node-Style error first callbacks and also retained backward compatibility for old-style callbacks by choosing the callback type based on `callback.length` property.

* [**Callback Documentation**](https://github.com/beagleboard/bonescript/issues/42) - This issue deals with standardizing the BoneScript callback functions and adding proper documentation for the callbacks. <br>
[**Solution**](https://github.com/jadonk/bone101/commit/26929563c5297c842c86192154f421e497eb2066) - After adding the support for Node-Style Callbacks, the bone101 BoneScript Documentation was modified to include a detailed documentation of the supported new style callbacks.

* [**TypeScript Definition**](https://github.com/beagleboard/bonescript/issues/46) - This issue deals with adding TypeScript definitions for BoneScript methods.<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/176) - Starting from the TypeScript definitions written by the issue reporter, some modifications were made and the  definitions were bundled with BoneScript.

### Bugs/Compatibility Issues

* [**PWM UDEV delays**](https://github.com/beagleboard/bonescript/issues/44) - This issue deals with PWM failing in User mode due to delay in setting up permissions by Udev .<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/173) - Using async.js methods the corresponding file with permission issue was accessed continously until no `EACCES` error was thrown, the solution works well after an average of five repeated access on the file.

* [**Spikes in PWM Output**](https://github.com/beagleboard/bonescript/issues/26) - This issue deals with the occurrence of random spikes in PWM output when writing zero duty cycle PWM to a pin.<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/171) - when writing zero duty/frequency PWM to a pin, the output of the pin was disabled so as to suppress any occurrence of spikes in output.The spikes in PWM Output was fixed and a demonstration video for the PWM output before and after the changes is available [**here**](https://www.youtube.com/watch?v=_CiSsroef18&feature=youtu.be)

* [**PinMux Errors**](https://github.com/beagleboard/bonescript/issues/34) - This issue deals with some errors in PinMux defintions of a pin(P8_40) in BoneScript.<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/164) - The errors in the  pinmux defintions for the pin was corrected after cross-checking with the [AM3358 Manual](http://www.ti.com/lit/ds/symlink/am3358.pdf).

* [**Handle case when debugfs not mounted**](https://github.com/beagleboard/bonescript/issues/16) - This issue deals with getPinMode() failing to fetch mux details when debugfs is not mounted.<br>
[**Solution**](https://github.com/jadonk/bonescript/pull/169) - The issue was fixed by executing the corresponding mount command on getPinMode() call, if debugfs was not already mounted.

* [**Analogwrite Error**](https://github.com/beagleboard/bonescript/issues/43) - This issue partially relates to analogWrite() failling due to Udev delays issue and was fixed when the Udev issue was fixed.


## Improving BeagleBone User Interface

[ BeagleBone User Interface](https://jadonk.github.io/bone101/Support/bone101/UI/) is a browser based interactive interface that helps users to interact with a BeagleBone with minimal to no coding experience.The BBUI features a drag and drop interface that helps the user to play with the ADC pins, digital (inputs, outputs, pwms) pins, and the user LEDs on the board, it also features a Graph drawing interface that plots the  live status of the pins.Currently the BeagleBone UI Supports BeagleBone Black, BeagleBone Blue, PocketBeagle, BeagleBone Green and PocketBeagle with BaconBits Cape.A demonstration video of the BeagleBone User Interface is available [**here**](https://www.youtube.com/watch?v=beSEHp7i1MU)

![bbui](https://user-images.githubusercontent.com/37137606/43690176-44a2d254-9923-11e8-9928-c56dc0105bea.png)
<br>
[**See BBUI Code Documentation here**](https://github.com/vaishnav98/bone101/blob/gh-pages/Support/bone101/UI/README.md)
### PocketBeagle Support

The BeagleBone User Interface currently supports the ADC pins, digital (inputs, outputs, pwms) pins, and the user LEDs on the PocketBeagle board:
![pbui](https://user-images.githubusercontent.com/37137606/43690242-9bd9a07e-9924-11e8-9c5c-17d69d3e20e2.png)

### BaconBits Support
The BeagleBone User Interface currently supports the RGB LED and Thumbwheel(other than the above listed PocketBeagle Support) on a PocketBeagle board with Baconbits Cape:
![bacon](https://user-images.githubusercontent.com/37137606/43690258-e06abd4a-9924-11e8-8708-736b207ef82d.png)
### BeagleBone Blue Support
The BeagleBone User Interface currently supports the user LEDs, Servos, Motors on the BeagleBone Blue board:
![blue](https://user-images.githubusercontent.com/37137606/43690266-05a4ddf2-9925-11e8-82da-485b64dfc680.png)
## Conclusion

I would like to thank all the Mentors and Org Admins under BeagleBoard.org Foundation, specially Jason Kridner for the continued support and guidance to improve the project.This project has been a wonderful learning experience for me, some of the goals of the project has not been achieved completely and i hope to contribute to achieve those goals and also work on the main stretch goal of the project (improving Blockly BoneScript) after GSoC.Also would like to thank Google for putting up such a wonderful opportunity for students. 

## Additional Details

* [**Project Proposal**](https://www.elinux.org/BeagleBoard/GSoC/fix-bugs-bonescript)
* [**Weekly Project Report Thread**](https://groups.google.com/forum/#!topic/beagleboard-gsoc/s4DJe2uT2Ms)
* [**BBUI Code Documentation**](https://github.com/vaishnav98/bone101/blob/gh-pages/Support/bone101/UI/README.md)
* [**BeagleBone UI Test Video**](https://www.youtube.com/watch?v=beSEHp7i1MU)
* [**BeagleBone UI BeaglBone Blue Test Video**](https://www.youtube.com/watch?v=3E8CzQtrDGg)
* [**BeagleBone UI BaconBits Cape Prototype Test Video**](https://www.youtube.com/watch?v=T_o67CsHyF0)
* [**node-roboticscape Servo,IMU,BMP Test video**](https://www.youtube.com/watch?v=DJVYEqqzAJI)
* [**Creating BoneScript Snaps for Ubuntu Core**](https://github.com/vaishnav98/bb-blinkusr)
* [**BoneScript C Module Support : MRAA Examples**](https://github.com/vaishnav98/bone101/tree/gh-pages/examples/extras/C-modulesFromJS)
* [**BoneScript Smooth PWM Output Test Video**](https://www.youtube.com/watch?v=_CiSsroef18&feature=youtu.be)
* **IRC nickname**: vaishnav98_ (#beagle-gsoc, #beagle)
               