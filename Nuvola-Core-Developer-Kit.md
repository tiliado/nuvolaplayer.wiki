**Nuvola Core Developer Kit** (Nuvola CDK) is Flatpak runtime for the development of the Nuvola itself. Major benefits:

* It contains all dependencies to build and run Nuvola.
* It is based on the same GNOME SDK runtime as the Nuvola flatpak package.
* It is easy to install.
* It is mostly isolated from your system.

Instalation
-----------

1. [Install Flatpak](./Flatpaks#step-1-install-flatpak)
2. Add Nuvola Flatpak repository: `flatpak remote-add --from nuvola https://dl.tiliado.eu/flatpak/nuvola.flatpakrepo`
3. Install the runtime: `flatpak install nuvola eu.tiliado.NuvolaCoreDeveloperKit`

Running and set-up
------------------

These instructions assume that you have checked out the Diorite git repository at `~/projects/diorite`, the Nuvola git repository at `~/projects/nuvola` and the Nuvola SDK git repository at `~/projects/nuvolasdk`. Change these paths according to your needs.

### Steps to build Diorite

```
flatpak run --command=bash -d --filesystem=~/projects eu.tiliado.NuvolaCoreDeveloperKit
cd ~/projects/diorite
. setup_env_linux.sh
rebuild
```

### Steps to build Nuvola

```
flatpak run --command=bash -d --filesystem=~/projects eu.tiliado.NuvolaCoreDeveloperKit
cd ~/projects/nuvola
. set_up_env.sh
export DIORITE_PATH="$HOME/projects/diorite"
export PKG_CONFIG_PATH="$DIORITE_PATH/build"
export VAPIDIR="$DIORITE_PATH/build"
export C_INCLUDE_PATH="$DIORITE_PATH/build"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$DIORITE_PATH/build"
export LIBRARY_PATH="$DIORITE_PATH/build"
rebuild
run
run -a test
...
```

Steps to build Nuvola SDK
-------------------------

There is no need to build/install Nuvola SDK. However, you have to set a proper `PYTHONPATH` and use `python3 -m nuvolasdk` instead of a plain `nuvolasdk` (or create an alias). 

```
flatpak run --command=bash -d --filesystem=~/projects eu.tiliado.NuvolaCoreDeveloperKit
export PYTHONPATH="$HOME/projects/nuvolasdk"
alias nuvolasdk="python3 -m nuvolasdk"
```