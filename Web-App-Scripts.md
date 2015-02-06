**Nuvola Player 3 doesn't distribute web app integration scripts with its code, because they are maintained independently as subprojects in separate repositories.** This design decision allow us to update and release the integrations scripts more often then Nuvola Player core and with minimal overhead or to add a new web app script without a need for a new Nuvola Player release.

Available Web App Scripts
-------------------------

* [Deezer](https://github.com/tiliado/nuvola-app-deezer) 2.2 - Jiří Janoušek
* [Google Play Music](https://github.com/tiliado/nuvola-app-google-play) 5.0 - Jiří Janoušek
* [Grooveshark](https://github.com/tiliado/nuvola-app-grooveshark) 4.0 - Jiří Janoušek
* [Jango](https://github.com/tiliado/nuvola-app-jango) 2.0 - Stefano Bagnatica
* [This is My Jam](https://github.com/tiliado/nuvola-app-this-is-my-jam) 2.0 - Jan Vlnas

Install Web App Script
----------------------

**Official** [Nuvola Player 3 repository](https://tiliado.eu/nuvolaplayer/repository/) provides packages of supported web app scripts with names starting with ``nuvolaplayer3-`` followed by name of the script, e.g. `nuvolaplayer3-google-play-music`. All available web app scripts are currently automatically installed when you install Nuvola Player :wink: 

If you use **unofficial** Nuvola Player 3 package and its maintainer doesn't provide packages for web app scripts, you have to install them manualy: Clone repositories linked above and follow instructions in file `README.md`.
