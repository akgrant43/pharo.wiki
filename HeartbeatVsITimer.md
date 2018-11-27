Windows and Mac use a threaded heartbeat (only).

Linux:

TL;DR; Use the heartbeat VM, don't worry about the itimer VM.

Due to need to configure privileges, Linux has had both a itimer VM and a threaded heartbeat VM.  Pharo 7 switched the default from itimer to threaded.  Discussions on the topic may be found at:

* https://github.com/OpenSmalltalk/opensmalltalk-vm/releases/tag/r3732
* http://forum.world.st/Unix-heartbeat-thread-vs-itimer-tt4928943.html
* http://forum.world.st/Iceberg-with-SSH-on-Linux-td4940436.html


Related issues:

* https://pharo.fogbugz.com/f/cases/19890/Linux-Heartbeat-VM-text-and-instructions
* https://pharo.fogbugz.com/f/cases/19891/
