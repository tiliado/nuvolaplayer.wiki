Flash Plugin
============

Ubuntu 14.04
------------

1. Make sure you have enabled component "multiverse" in your APT sources list (TODO: screenshot).
2. Install package "flashplugin-installer".

Debian Jessie and Sid
---------------------

1. Make sure you have enabled component "non-free" in your APT sources list (e.g. /etc/apt/sources.list).
2. Install package "flashplugin-nonfree".
3. It may be also necessary to run a command "update-flashplugin-nonfree --install" as root.

Fedora 20
---------

### Recommended instructions:
Follow instructions in article [How to install Adobe Flash on Fedora?](https://ask.fedoraproject.org/en/question/10217/how-to-install-adobe-flash-on-fedora/).

### Alternative instructions:
1. Visit [Adobe Flash plugin installation page](http://get.adobe.com/flashplayer/otherversions/).
2. Select operating system "Linux (32-bit)" or "Linux (64-bit)".
3. Select version "Flash Player 11.2 for other Linux (.rpm) 64-bit" or "Flash Player 11.2 for other Linux (.rpm) 64-bit".
4. Click button "Download now".
5. Install the downloaded package.

Other distributions
-------------------

Other distributions are not officially supported by Nuvola Player project. Refer to community documentation of your distribution to get help with Flash plugin installation.

HTML5 Audio (MP3)
=================

Fedora 20
---------

Fedora 20 doesn't contain necessary MP3 audio decoder package in its repositories, so it cannot be installed automatically during installation of Nuvola Player. You have to manually install packages from a third party repository as described bellow.

1. Install RPM Fusion repository (run as root)
    ~~~~
    yum localinstall --nogpgcheck \
    http://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-stable.noarch.rpm \
    http://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-stable.noarch.rpm
    ~~~~
    
2. Install GStreamer plugins to provide MP3 format support (run as root)
    ~~~~
    yum install gstreamer1-{libav,plugins-{good,ugly,bad-free}}
    ~~~~