Your iptvx installation comes with a number of different configuration options. There are key files in your system's configuration paths to instruct iptvx on how to behave, where to obtain files and what to do. The following directories can contain iptvx configuration files and these files are also taken in the following order or priorities.

1. Users' home under _~user/.iptvx/_ 
2. Your system config dir under _/etc/iptvx/_
3. The _cfg/_ directory in the working directory

In short that means if iptvx cannot find a user configuration file, it will use the system-wide configuration file and if that is not present it will check the current working directory. The third option was mainly used for development purposes.