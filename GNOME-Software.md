GNOME Software should be the preferred way to install flatpaks. Unfortunately, flatpak support is not mature enough yet.

Bugs
----
  * [Flatpak backend doesn't seem to install related refs](https://bugzilla.gnome.org/show_bug.cgi?id=778598) - GNOME Software doesn't install nvidia GL drivers and WebKitGTK crashes as a result!
  * [Handle per-user and system wide app installation](https://bugzilla.gnome.org/show_bug.cgi?id=768760) - An user cannot choose whether a new installation should be system or user-wide.
  * [flatpak: No error reported when a runtime isn't found](https://bugzilla.gnome.org/show_bug.cgi?id=777657)
  * [whole update fails if a runtime's update URI returns 404](https://bugzilla.gnome.org/show_bug.cgi?id=769541)
  * [Doesn't detect when installing a Flatpak that's already installed](https://bugzilla.gnome.org/show_bug.cgi?id=778082)
  * TODO: Create a bug report about system & flatpak updates failing terribly behind HTTP proxy

Testing
-------

  * Can GNOME Software update both user and system installations? 