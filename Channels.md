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
Default is a simple boolean (_true_ or _false_) value that indicates whether this is channel iptvx shall show upon start. It is practically the default channel.

`default = true`