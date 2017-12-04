This page covers the configuration and setup of channels for iptvx. All these channels and their configuration is held in the channels.conf file as described on the [[Configuration]] page. A simple file with only one channel would look like the following.

```
channels = ({
	default = true,
	name = "My Channel",
	url = "http://myprovider.tld/mychannel.m3u8",
	logoFile = "mychannel.svg",
	epgUrl = "http://myprovider.tld/xmltv/mychannel_%Y-%m-%d.xml"
});
```

All channels are sorted the way they are sorted within this channels.conf file. Based on libconfig, it follows the pattern `channels = ({channel1},{channel2},{channel3});` and in your own interest you should keep it clean and readable. A more complex channel can also look like the following example.

```
channels = ({
	default = true,
	name = "My Complicated Channel",
	urlShell = "getchannel mycomplicatedchannel",
	logoFile = "mycomplicatedchannel.svg",
	epgShell = "getxmltv mycomplicatedchannel",
	epgFile = "mycomplicatedchannel_%Y-%m-%d.xml"
});
```

The above channel uses shell scripts to retrieve the channel url and the epg data. This was implemented to support more complex streaming or data sources that the basic implementation of iptvx might not support. For this channel iptvx will execute the shell command in _urlShell_ and expects that to output the streaming URL to _STDOUT_. The same applies to _epgShell_ where that script or application is expected to output all XMLTV-compliant XML-data to _STDOUT_ which is then sotred in the file defined in _epgFile_ within the _epg_ subdirectory of the _data_ directory.

## Channel configuration

As seen above, there are a number of ways to configure a channel. The basic and simplest version is to define the URL of the streaming video/ audio source and the URL of the XMLTV file for the EPG. In this section you will find an explanation of all possible configuration settings and when to use or avoid them.

### default
A simple boolean (_true_ or _false_) value that indicates whether this is channel iptvx shall show upon start. It is practically the default channel.

`default = true`

### name
The visual name of the channel to be used in the user interface, the channel list and any other situation to identify the channel itself. It can be any value, but certain characters might cause trouble.

`name = "My Channel"`

### logoFile
Filename of the image file that represents the channel logo and can be found in the data directory within the _logo_ subdirectory. Any images that can be displayed by a WebKit-browser are ok, but it is highly recommended to use SVG vector images or at least PNG images for better quality. Non-SVG images that are too large can dramatically impact the overall performance of the application as it needs to constantly render the images.

`logoFile = "mychannel.svg"`

### url
Defines the URL of the video/audio stream that represents the channel. It is a simple text value that is passed to the underlying VLC library to play the stream. The decision was made for [LibVLC](https://wiki.videolan.org/LibVLC/) not just because it is easy to implement and provides great support, but also because it supports a massive amount of streaming services, codecs and formats. If VLC on your system plays your streaming URL, then it is almost certain that iptvx will do as well. The intended use of iptvx is primarily HTTP, but it is flexbile to support any URL that VLC accepts.

`url = "http://myprovider.tld/mychannel.ts"`

### urlShell
Is the same as _url_ with the exception that its value is supposed to be a shell script or application that returns the streaming URL as output on _STDOUT_. The executed script needs to terminate in order for iptvx to continue and finish reading the _STDOUT_ output. No other output and no new-line output shall be returned by this script. In the below example the script _getchannel_ is called and gets the parameter _mychannel_ passed. Technically iptvx uses _popen_, _fgets_ and _pclose_ to execute, read _STDOUT_ and close the process when finished. The _urlShell_ setting is only used by iptvx when the _url_ value of the channel is not present, otherwise when _url_ is present the setting _urlShell_ will be ignored.

`urlShell = "getchannel mychannel"`