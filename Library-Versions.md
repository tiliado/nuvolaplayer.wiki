Available Libraries
-------------------

Distribution      | GLib               | GTK+                  | WebKitGTK+
------------------|--------------------|-----------------------|-----------------------------
Ubuntu 14.04      | *2.40.2-0ubuntu1*  |**3.10.8-0ubuntu1.6**  | *2.4.8-1ubuntu1~ubuntu14.04.1*
Ubuntu 14.10      | 2.42.1-1~ubuntu1   | *3.12.2-0ubuntu15.3*  | *2.4.8-1ubuntu1~ubuntu14.10.1*
Ubuntu 15.04      | 2.44.1-1ubuntu1    | 3.14.13-0ubuntu1      | 2.6.2+dfsg1-4ubuntu1
Ubuntu 15.10*     | 2.45.4-2           | 3.16.6-1ubuntu1       | 2.8.4+dfsg1-1ubuntu1
Debian 8 Jessie   | 2.42.1-1           | 3.14.5-1              | 2.6.2+dfsg1-4
Debian 9 Stretch* | 2.44.1-1.1         | 3.16.6-1              | 2.8.4+dfsg1-1
Debian Sid*       | 2.44.1-1.1         | 3.16.6-1              | 2.8.5+dfsg1-2
Fedora 20         | **2.38.2-2.fc20**  | **3.10.9-2.fc20**     | **2.2.8-3.fc20**
Fedora 21         | 2.42.2-1.fc21      | 3.14.15-1.fc21        | 2.6.6-1.fc21
Fedora 22         | 2.44.1-1.fc22      | 3.16.6-1.fc22         | 2.8.5-1.fc22
Fedora 23*        | 2.45.6-1.fc23      | 3.17.7-1.fc23         | 2.9.90-1.fc23
Arch Linux*       | 2.44.1-1           | 3.16.6-1              | 2.8.5-1

- `*` - in development
- **bold** - the oldest library (major + minor)
- *italic* - the second oldest library (major + minor)

Fedora 20 Deprecation
---------------------

We could use these new APIs:

* [WebKitGTK+ 2.4](http://webkitgtk.org/reference/webkit2gtk/stable/api-index-2-4.html)
  - Support for multiple web processes.
  - DOM touch events support.
  - Plugins cache.
  - Process model API.
  - TLS errors API.
  - Lots of bugs fixed.

* [GLib 2.40](https://developer.gnome.org/glib/stable/api-index-2-40.html)
  - g_key_file_save_to_file, function in Key-value file parser
  - g_option_context_parse_strv, function in Commandline option parser 
  - GVariantDict, struct in GVariant, and related methods
  - g_variant_parse_error_print_context, function in GVariant

* [GIO 2.40](https://developer.gnome.org/gio/stable/api-index-2-40.html)
  - GApplication::handle-local-options, object signal in GApplication, and related API
  - GNotification, struct in GNotification, and related API
  - GSubprocess, struct in GSubprocess, and related API
