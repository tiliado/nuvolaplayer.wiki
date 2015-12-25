**Nuvola Player 3 doesn't distribute web app integration scripts with its code, because they are maintained independently as subprojects in separate repositories.** This design decision allow us to update and release the integrations scripts more often then Nuvola Player core and with minimal overhead or to add a new web app script without a need for a new Nuvola Player release.

Available Web App Scripts
-------------------------

* [Deezer](https://github.com/tiliado/nuvola-app-deezer) - Jiří Janoušek
* [Google Play Music](https://github.com/tiliado/nuvola-app-google-play) - Jiří Janoušek
* [Grooveshark](https://github.com/tiliado/nuvola-app-grooveshark) - Jiří Janoušek
* [Jango](https://github.com/tiliado/nuvola-app-jango) - Stefano Bagnatica
* [Rdio](https://github.com/tiliado/nuvola-app-rdio) - Aaron Cripps
* [Spotify](https://github.com/tiliado/nuvola-app-spotify) - Michael Nye
* [This is My Jam](https://github.com/tiliado/nuvola-app-this-is-my-jam) - Jan Vlnas
* [Mixcloud](https://github.com/tiliado/nuvola-app-mixcloud) - Samuel Mansour
* [TuneIn](https://github.com/tiliado/nuvola-app-tunein) - Aurélien Jabot
* [Yandex Music](https://github.com/tiliado/nuvola-app-yandex-music) - Jiří Janoušek

Install Web App Script
----------------------

**Official** [Nuvola Player 3 repository](https://tiliado.eu/nuvolaplayer/repository/) provides packages of supported web app scripts with names starting with ``nuvolaplayer3-`` followed by name of the script, e.g. `nuvolaplayer3-google-play-music`. All available web app scripts are currently automatically installed when you install Nuvola Player in **Ubuntu**, **Debian** or **Fedora** :wink: However, they are not installed automatically in **Linux Mint** because it doesn't install recommended packages by default. You have to install package ``nuvolaplayer3-all-services`` manually.

If you use **unofficial** Nuvola Player 3 package and its maintainer doesn't provide packages for web app scripts, you have to install them manualy: Clone repositories linked above and follow instructions in file `README.md`.
