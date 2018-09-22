**Nuvola App Developer Kit** (Nuvola ADK) is a Flatpak runtime for the development of Web App scripts for the Nuvola Apps runtime. (There is the [Nuvola Core Developer Kit](https://github.com/tiliado/nuvolaplayer/wiki/Nuvola-Core-Developer-Kit) for the development of Nuvola itself).

The Nuvola ADK

* contains a development version of Nuvola Apps including all dependencies;
* contains Nuvola SDK, the build system for web app scripts;
* is based on the same GNOME SDK runtime as the Nuvola Apps flatpak package for end users;
* is easy to install;
* and is mostly isolated from your system.

Changelog
---------

In case you come here again later, this will help you to find out what has changed since then.

* **September 15th, 2018:** Flatpak packaging of Nuvola ADK has changed. You may need to update your Bash aliases.
* **June 4th, 2018:** The fact that you need to enter the Nuvola ADK environment before using `nuvolasdk` and `nuvolaruntime` commands is now explicitly written.
* **February 11th, 2018:**
  - A `nuvolaruntime` command is now used to load a web app script from the current directory. Previously, `nuvola -a ...` was used to load scripts.
  - Both *stable* and *master* branches of ADK contain [ValaCEF](https://github.com/tiliado/valacef) and Nuvola with an experimental Chromium-based engine.
  - Both *stable* and *master* branches of ADK include [JavaScript Standard Code Style](https://standardjs.com/) checker (a command `standard`).
  - The WebKitGTK-based engine in both *stable* and *master* branches of ADK no longer supports MSE.
* **January 19th, 2018:** 
  - Nuvola uses GNOME Platform 3.26.
  - The *master* branch of ADK contains [ValaCEF](https://github.com/tiliado/valacef) and Nuvola with an experimental Chromium-based engine.
  - The *master* branch of ADK includes [JavaScript Standard Code Style](https://standardjs.com/) checker (a command `standard`).
  - The WebKitGTK-based engine in the *master* branch of ADK no longer supports MSE.

Stable or Master Branch
-----------------------

* You should install the **stable branch** unless you are absolutely sure that you need new features from the master branch.
* The master branch currently adds following stuff:
  - ~~An experimental Chromium-based engine supporting MSE, Flash & Widevine plugins.~~ In stable since 2018-02-11.
  - ~~The WebKitGTK-based engine no longer supports MSE.~~ In stable since 2018-02-11.
  - ~~[JavaScript Standard Code Style](https://standardjs.com/) checker (a command `standard`).~~ In stable since 2018-02-11.
  - ~~Packages contain WebKitGTK with enabled **Media Source Extension (MSE)** for Flash-free playback.~~ Already in stable.
  - ~~Packages contain a newer version of GStreamer, which is necessary for a proper MSE support in WebKitGTK.~~ Already in stable.
  - ~~Packages contain GStreamer libav plugin and FFMPEG with the **H264 codec**, which is necessary for this format to be supported with MSE.~~ Already in stable.
  - ~~Nuvola is built with `--webkittk-supports-mse` flag to enable MSE support.~~ Already in stable.

Questions & Feedback
--------------------

Having trouble? Are these instructions confusing? Do have a question? We'd like to help! [Post a question in the nuvola-player-devel mailing list](https://groups.google.com/d/forum/nuvola-player-devel).

Installation
-----------

* [Install Flatpak and XDG Desktop Portal](https://nuvola.tiliado.eu/#!nuvola!ubuntu!)
* Add GNOME SDK repository and install GNOME Platform & SDK:

````
flatpak remote-add --from gnome https://sdk.gnome.org/gnome.flatpakrepo
flatpak install gnome org.gnome.Platform//3.28
flatpak install gnome org.gnome.Sdk//3.28
````

* Add Nuvola Flatpak repository: `flatpak remote-add --from nuvola https://dl.tiliado.eu/flatpak/nuvola.flatpakrepo`
* Then install Nuvola ADK from the stable branch - `flatpak install nuvola eu.tiliado.NuvolaAdk//stable`
* or from the master branch - `flatpak install nuvola eu.tiliado.NuvolaAdk//master`

Running and set-up
------------------

### Prepare your working directory

By default, flatpak applications don't have access to your home directory. Therefore, it is necessary to mount your working directory inside Nuvola Adk. These instructions assume that your working directory is `~/projects/nuvola-apps`. Change this path according to your needs.

```
mkdir -p ~/projects/nuvola-apps
cd ~/projects/nuvola-apps
echo "Hello :-)" > hello.txt
```

### Set Bash aliases and launch the ADK

It is convenient to set following aliases (e.g. in `~/.bash_aliases`):

```
alias nuvola-adk="flatpak run --filesystem=~/projects/nuvola-apps eu.tiliado.NuvolaAdk"
alias nuvola-adk-terminal="flatpak run --command=lxterminal --filesystem=~/projects/nuvola-apps eu.tiliado.NuvolaAdk"

```

In a new shell (or after `source ~/.bash_aliases`), you can type

  * `nuvola-adk` to launch Bash from Nuvola ADK environment but in the current terminal emulator,
  * or `nuvola-adk-terminal` to launch LxTerminal inside Nuvola ADK environment.

It might be helpful to configure Bash in the ADK:

```
$ nano ~/.bashrc
# Change prompt
export PS1="\$? \A \[\e[33m\]\w\[\e[m\]\n\\$ "
# History - ignore duplicates and commands with leading spaces
HISTCONTROL=ignoreboth

$ . ~/.bashrc
```

### Running Nuvola SDK

I recommend going through [Service Integration Tutorial](https://tiliado.github.io/nuvolaplayer/development/apps/tutorial.html), which provides information on how to use Nuvola SDK and to create web app scripts.

  * Enter the the Nuvola ADK environment first, e.g. with the `nuvola-adk` alias.
  * Type `nuvolasdk --help` to see available commands.
  * Then use `nuvolasdk` as you need.

Running Nuvola Apps
-------------------

  * Enter the the Nuvola ADK environment first, e.g. with the `nuvola-adk` alias.
  * Type `nuvolaruntime -D` to run a web app script from the current directory.
  * Type `nuvolaruntime -D -a ~/projects/nuvola-apps/MY-APP` to run an app with from the `~/projects/nuvola-apps/MY-APP` directory.
  * Use `export NUVOLA_USE_CEF=true` if you wish to set the Chromium engine as the default.