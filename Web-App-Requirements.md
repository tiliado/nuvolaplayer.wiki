A particular Nuvola™ app may require certain technologies to run properly. The [genuine flatpak builds of Nuvola Apps™](https://nuvola.tiliado.eu) should satisfy all requirements ([please create a bug report otherwise](https://github.com/tiliado/nuvolaplayer/issues/new)). If you use a third-party package, your distributor should provide you with installation instructions (ideally by setting `"requirements_help_url"` in [the branding](https://github.com/tiliado/nuvolaplayer#branding)).

* **Feature[Flash]** - [Adobe Flash plugin](https://get.adobe.com/flashplayer/) is required.
* **Feature[MSE]** - Media Source Extension feature is required. Build [WebKitGTK+](https://webkitgtk.org/) with `-DENABLE_MEDIA_SOURCE=ON` and Nuvola with `--webkitgtk-supports-mse`.
* **Feature[EME]** - Encrypted Media Extension feature is required. Currently not supported.
* **Codec[MP3]** - A MP3 decoder for [GStreamer](https://gstreamer.freedesktop.org/) is required. It should be included in `gstreamer-plugins-bad` or `gstreamer-plugins-ugly` suite.
* **Codec[H264]** - A H264 decoder for [GStreamer](https://gstreamer.freedesktop.org/) is required. FIXME: How to install it?
* **WebKitGTK[X.Y.Z]** - A particular version of [WebKitGTK+](https://webkitgtk.org/) is required.