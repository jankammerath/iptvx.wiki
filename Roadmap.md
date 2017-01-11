This page describes the development roadmap and the result of each milestone. It is also to help keep the functionality of each iteration to the limits defined here and ensure the development of the application remains focused.

## Alpha 0.1 - "Prototype"

* Take source video and html file from _argv_
* Play the defined local video file
* Overlay the webkit snapshot/cast of the html file
* Output it on the SDL window

## Alpha 0.2 - "Prototype to Product"

* Playback of HTTP streams and files
* Implement _libconfig_ for configuration
* Configuration through _config file_ or _argv_
* Handle multiple streams and apps in parallel
* Display in SDL window becomes optional
* Ability to configure default stream for SDL window
* Each stream output can also be a local file

## Alpha 0.3 - "Product Basics"
* JS API to video player for info and control
* Control of application through STDIN