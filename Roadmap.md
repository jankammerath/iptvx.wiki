This page describes the development roadmap and the result of each milestone. It is also to help keep the functionality of each iteration to the limits defined here and ensure the development of the application remains focused.

## Alpha 0.1 - "Prototype"
**Finalised on 2017-01-21**
* Take source video and html file from _argv_
* Play the defined local video file
* Overlay the webkit snapshot/cast of the html file
* Output it on the window

## Alpha 0.2 - "Prototype to Product"
**Finalised on 2017-01-22**
* Playback of HTTP streams and files
* Implement _libconfig_ for configuration
* Configuration through _config file_
* SDL-window user input redirected to WebKit

## Alpha 0.3 - "Product Basics"

* TV channels can be configured through config file
* EPG can be loaded from XMLTV files
* JS-API object with media info and EPG
* Playback of Shell or other Application STDOUT
* Streams can be displayed and/ or recorded to disk

## Alpha 0.4 - "Product Finalisation"

* Configurable internal web server for streaming
* HTTP streaming to clients with _m3u8_ playlists
* Basic configuration and tv JS app