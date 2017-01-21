This page describes the development roadmap and the result of each milestone. It is also to help keep the functionality of each iteration to the limits defined here and ensure the development of the application remains focused.

## Alpha 0.1 - "Prototype"
**Finalised on 2017-01-21**
* Take source video and html file from _argv_
* Play the defined local video file
* Overlay the webkit snapshot/cast of the html file
* Output it on the window

## Alpha 0.2 - "Prototype to Product"

* Playback of HTTP streams and files
* Implement _libconfig_ for configuration
* Configuration through _config file_ or _argv_
* Handle multiple streams and apps in parallel
* Display in window becomes optional
* Ability to configure default stream for window
* Each stream output can also be a local file

## Alpha 0.3 - "Product Basics"

* Playlists can be configured for a stream
* JS-API object and information on playlist and playback
* JS-API to switch app, stream, playlist
* JS-API able to query any URL (no domain restriction)
* JS-API able to manipulate configuration
* SDL-window user input redirected to WebKit or JS-API
* Control of application through STDIN
* Playback of Shell or other Application STDOUT
* Streams can be displayed and/ or recorded to disk

## Alpha 0.4 - "Product Finalisation"

* Configurable internal web server for streaming
* HTTP streaming to clients with _m3u8_ playlists
* Basic configuration and tv JS app