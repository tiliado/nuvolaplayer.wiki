NVidia Proprietary Drivers
--------------------------

Flatpak supports many but not all versions of nvidia driver. The key is to have matching versions on your system as well as corresponding nvidia flatpak runtime.

 1. Find out the name of **GNOME Stable Runtimes remote**. It is printed in the first column (`gnome` in the example bellow).
    
        $ flatpak remote-list --show-details | grep gnome
        gnome  Gnome Stable Runtimes http://sdk.gnome.org/repo/ 1 system

 2. Then list available **Platform.GL.nvidia runtimes**:
    
 
        $ flatpak remote-ls gnome | grep nvidia
        org.freedesktop.Platform.GL.nvidia-304-134
        org.freedesktop.Platform.GL.nvidia-304-135
        org.freedesktop.Platform.GL.nvidia-340-101
        org.freedesktop.Platform.GL.nvidia-340-102
        org.freedesktop.Platform.GL.nvidia-367-57 
        org.freedesktop.Platform.GL.nvidia-370-28 
        org.freedesktop.Platform.GL.nvidia-375-26 
        org.freedesktop.Platform.GL.nvidia-375-39 
        org.freedesktop.Platform.GL.nvidia-378-13 
        org.freedesktop.Platform.GL.nvidia-381-09 
        org.freedesktop.Platform.GL.nvidia-381-22

 3. Find out the version of nvidia driver on your system. It's `381.22` in the example bellow and the corresponding nvidia flatpak runtime is `...GL.nvidia-381-22` (a dot replaced with a dash).
    
        $ cat /sys/module/nvidia/version
        381.22

 4. Now let's make sure that the version on your system matches the version of the nvidia driver flatpak runtime.
      - If there is a nvidia flatpak runtime that matches the version of your system nvidia driver, install it:
            
            $ flatpak install gnome org.freedesktop.Platform.GL.nvidia-381-22

      - If the version of your system nvidia driver is higher than any of the available nvidia flatpak runtimes, [ask flatpak developers to create a runtime for the new nvidia driver](https://github.com/flatpak/flatpak/issues/new).
      - Otherwise, please upgrade the driver on your system to the latest version that is supported by flatpak (`381.22` in the example above) and install the corresponding flatpak runtime (see the first bullet point above).