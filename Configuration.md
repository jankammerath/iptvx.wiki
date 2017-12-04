Your iptvx installation comes with a number of different configuration options. There are key files in your system's configuration paths to instruct iptvx on how to behave, where to obtain files and what to do. The following directories can contain iptvx configuration files and these files are also taken in the following order or priorities. As a side-note: iptvx uses libconfig and follows the [libconfig syntax](http://www.hyperrealm.com/libconfig/libconfig_manual.html#Configuration-Files).

1. Users' home under _~user/.iptvx/_ 
2. Your system config dir under _/etc/iptvx/_
3. The _cfg/_ directory in the working directory

In short that means if iptvx cannot find a user configuration file, it will use the system-wide configuration file and if that is not present it will check the current working directory. The third option was mainly used for development purposes. Default installations will always use the system-wide configuration and that is also the recommended approach.

## iptvx.conf

This file is the main application configuration file and contains all bits and pieces for the main application to run. Each installation comes with a standard configuration that should work out of the box. The order of the settings does not matter. The configuration file itself is documented and mostly self-explanatory.

### app

The app line defines the path where the HTML5/JavaScript/CSS frontend application code can be found in. This setting needs to point directly to the corresponding HTML-page that includes all the JS and CSS files.

`app = "/var/iptvx/app/app.html"`

### data

Defines where the EPG data and channel logos are stored in. The directory should contain an _epg_ and a _logo_ subdirectory. The _epg_ subdirectory needs to be write-enabled as the application stores all loaded epg files in there. 

`data = "/var/iptvx/data"`

### width and height

Define the width and the height of the window the application works in. The default value by the application _1280x720_ or 720p HD. If you want the window smaller or larger (e.g. 1080p or 2160p) you can define that with these variables.

`width = 1280`

`height = 720`

### fullscreen

The fullscreen settings can be _true_ or _false_ and defines whether the application starts in fullscreen or not. Please also see the [[Usage]] page on how to switch fullscreen during runtime. The default of this setting is _false_.

`fullscreen = false`

### epg_hours

Defines how many hours of EPG content will be stored on the local disk in the _epg_ directory. The default value is _72_, but it depends on your EPG provider on how many hours are generally provided and how it is configured in the _channels.conf_ configuration file. The more EPG data is stored and used, the slower the application will get as it needs to process and render all the epg information. Should you encounter performance issues, try lowering the value to _24_.

`epg_hours = 72`

## channels.conf

The channels.conf file is included by the iptvx.conf file with an _include_ directive at the end of it. You always need to ensure that this include directive exists. If you want each individual user in your system to also have individual channels.conf files, you need to provide them an individual iptvx.conf file as well. A simple file with only one channel would look like the following.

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