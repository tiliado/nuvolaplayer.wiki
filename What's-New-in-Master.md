This page describes what is new in the master branch of the Nuvola Apps flatpak repository (especially in Nuvola CDK & ADK) compared to the stable branch of the repository. If you want to test any of the new features, make sure to append `//master` to the `flatpak install ...` command, e.g. `flatpak instal nuvola eu.tiliado.NuvolaAdk//master`.

Nuvola Apps, Nuvola CDK and Nuvola ADK
--------------------------------------

* Packages contain a development version of WebKitGTK (2.15.4) with enabled **Media Source Extension (MSE)** for Flash-free playback.
* Packages contain a development version of GStreamer (git master), which is necessary for a proper MSE support in WebKitGTK.
* Packages contain GStreamer libav plugin and FFMPEG with the **H264 codec**, which is necessary for this format to be supported with MSE.

Nuvola Apps, Nuvola ADK
-----------------------

* Nuvola is built with `--webkittk-supports-mse` flag to enable MSE support.