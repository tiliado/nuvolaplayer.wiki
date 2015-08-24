_Bug reporting is **a dialog between an user** who experiences an issue with Nuvola Player **and the developer** who tries to identify the cause of the issue in order to fix it._

Check for duplicates
--------------------

Before reporting a new bug:

* Visit Nuvola Player's profile at [Google+](https://plus.google.com/b/110794636546911932554/110794636546911932554/posts), [Facebook](https://www.facebook.com/nuvolaplayer) or [Twitter](https://twitter.com/NuvolaPlayer) to check out recent announcements. Some of them might be related to your issue.
* Take a look at [Nuvola Player Documentation](http://tiliado.github.io/nuvolaplayer/documentation/) and [a list of known issues](https://github.com/tiliado/nuvolaplayer/wiki/Known-Issues).
* Browse [a list of currently opened issues](https://github.com/tiliado/nuvolaplayer/issues).

How to report a bug
-------------------

1. Register [a GitHub account](https://github.com/join) unless you already have one.
2. [Create a new issue in the Nuvola Player issue tracker](https://github.com/tiliado/nuvolaplayer/issues/new).
3. Choose a short, but descriptive title (one or two sentences):
  - Bad: "Dialog crashes." What dialog? When is it happening?
  - Good: "Nuvola Player crashes when Preferences dialog is opened."
  - Bad: "Rdio doesn't work." What exactly doesn't work? What was your expectation?
  - Good: "Radio does not respond to toolbar actions (play/pause)"
  - Bad: "Media keys support" What's wrong with the media keys support?
  - Good: "Nuvola Player doesn't respond to media keys when Google Chrome is running"
  - Bad: "It doesn't work" Honestly, are you kidding me?
  - Good: "Nuvola Player doesn't launch after upgrade to version 1.2.3"
4. Add basic information about your system, Nuvola Player version and logs (see bellow).
5. Respond to additional questions from the developer. Your bug report might be closed otherwise.

Basic Information
-----------------

All bug reports should contain following basic information. You have to be familiar with a terminal (command line window) in order to continue.

* [What is a terminal and how do I open and use it?](http://askubuntu.com/questions/38162/what-is-a-terminal-and-how-do-i-open-and-use-it)

### Your System

1. Your Linux distribution and its version, e.g. "Ubuntu 14.04".
   - You can use commands `lsb_release -a` or `cat /etc/issue /etc/*release` to obtain this information.
   - *Note that not all Linux distributions are officially supported by the Nuvola Player team. Status of current support is limited by [project funding](https://tiliado.eu/nuvolaplayer/funding/).*
2. Architecture of your system, e.g. "i686", "x86_64".
   - You can use a command `uname -m` to obtain this information.
3. Desktop environment you use.
   - e.g. Unity (default in Ubuntu), GNOME (default in Fedora or Ubuntu GNOME), XFCE (default in Xubuntu), KDE (default in Kubuntu), Pantheon (default in elementaryOS), ...
   - *Note that not all desktop environments are officially supported by the Nuvola Player team. Status of current support is limited by [project funding](https://tiliado.eu/nuvolaplayer/funding/).*

### Your Nuvola Player Instance

1. Specify precise version of Nuvola Player, e.g. "Nuvola Player 3 Beta 3.0.0+201504291825.56d3dbd".
   - You can find this information in the About dialog (Menu → About).
   - You can use a command `nuvolaplayer3 --version` to obtain this information.
2. Provide information about origin of your Nuvola Player instance, i.e. where did you install it from.
   - E.g. Ubuntu/Debian/Fedora repository at Tiliado.eu (stable or development?), Arch Linux AUR build (provide link), custom build from source code (provide build options you have used)
   - *Note that support for unofficial builds (those not coming from Ubuntu/Debian/Fedora repository at Tiliado.eu) might be limited.*

### Steps to Reproduce the Issue

Precisely describe

1. what steps you performed
2. what happened
3. what you expected

### Debugging Output

1. Run command `nuvolaplayer3 --debug` in terminal.
2. If there is a line "Nuvola Player 3 Beta instance is already running and will be activated", close all Nuvola Player instances and return to the step 1.
3. Perform all steps that leads to your issue.
4. Quit Nuvola Player.
5. Copy the complete output from terminal and attach it to the bug report using [Github Gist service](https://gist.github.com/). Other paste services are useless as the logs gets deleted over time.

Extra information
-----------------

### WebKitGtk MiniBrowser

You may be asked to try to reproduce the issue in WebKitGtk MiniBrowser. In that case, run following command (in Debian/Ubuntu), type address of your streaming service and check whether the issue is reproducible.

 
* `/usr/lib/x86_64-linux-gnu/webkit2gtk-4.0/MiniBrowser` (64bit system)
* `/usr/lib/i386-linux-gnu/webkit2gtk-4.0/MiniBrowser` (32bit system)
