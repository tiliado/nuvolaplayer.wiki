Available Libraries
-------------------

Distribution      | Vala     | GLib     | GTK+      | WebKitGTK+
------------------|----------|----------|-----------|-----------------------------
Ubuntu 14.04      |~~0.22.1~~|~~2.40.2~~|~~3.10.8~~ |~~2.4.8~~
Ubuntu 15.04      |  0.26.2  |  2.44.1  |  3.14.13  |**2.6.2**
Ubuntu 15.10      |  0.28.1  |  2.46.1  |  3.16.7   |  2.8.5
Ubuntu 16.04      |  0.30.1  |  2.48.0  |  3.18.9   |  2.12.5
Debian 8 Jessie   |**0.26.1**|**2.42.1**|**3.14.5** |**2.6.2**
Debian 9 Stretch* |  0.30.0  |  2.46.2  |  3.18.6   |  2.10.4
Debian Sid*       |  0.30.0  |  2.46.2  |  3.18.6   |  2.10.5
Fedora 23         |  0.30.0  |  2.45.6  |  3.17.7   |  2.9.90
Fedora 24         |  0.32.1  |  2.48.2  |  3.20.9   |  2.12.5
Arch Linux*       |  [0.32.1](https://www.archlinux.org/packages/extra/x86_64/vala/) |  [2.48.2](https://www.archlinux.org/packages/core/x86_64/glib2/)  |  [3.20.9](https://www.archlinux.org/packages/extra/x86_64/gtk3/)   |  [2.12.5](https://www.archlinux.org/packages/extra/x86_64/webkit2gtk/)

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
