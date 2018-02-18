# Pre-Installation
custard requires libxcb, xcb-util, xcb-util-wm, and xcb-util-xrm to be compiled.

Below is a table that lists the dependency, as well as the package name that it can be installed with for a given distro. If your distro is not listed here, check the repositories for your distro. It would also be helpful if an issue was opened stating the name and package that provides the given dependency.

| Dependency  | Distro | Package Name |
|-------------|--------|--------------|
| xcb         | Arch   | libxcb       |
| xcb-util    | Arch   | xcb-util     |
| xcb-util-wm | Arch   | xcb-util-wm  |
| xcb-util-xrm| Arch   | xcb-util-xrm |

If your distro does not provide one or any of the above dependencies, they can be cloned from various git repositories.

```
$ git clone git://anongit.freedesktop.org/xcb/libxcb
$ git clone git://anongit.freedesktop.org/xcb/util
$ git clone git://anongit.freedesktop.org/xcb/util-wm
$ git clone git://github.com/Airblader/xcb-util-xrm
```

# Installation

There are two methods to installing custard, one manual, and one automatic.

## Automatic

There is a script included with custard that will automatically compile and install custard, as well as copy over configurations to `~/.config/custard`. The script assumes that all dependencies have been met, and you should ensure that they are before running.

Clone the repository, cd into it, and then run `install.sh`.

```
$ git clone https://github.com/Sweets/custard
$ cd custard
$ sh ./install.sh
```

The default configuration files for custard are moved to `~/.config/custard`, and may be modified as necessary.

The default configuration for sxhkd assumes that urxvt is installed. You may either install urxvt, or modify the configuration file for sxhkd which can be found at `~/.config/custard/sxhkdrc`.

## Manual

First, clone custard to your computer, and run compile the program using `make`.

```
git clone https://github.com/Sweets/custard
cd custard
make
sudo make install
```

There are now two new utilities installed to the system: `custard`, and `custardctl`. `custard` is the window manager itself, and `custardctl` sends commands to the window manager.

Default configurations for custard are provided in the `examples` directory in the cloned repository.
From here, it's free range. You're free to configure and setup custard however you feel, though do refer to the configuration page.

Note that when starting custard, you will be met with a black screen with no way to start applications. You must setup a hotkey daemon, and have it run before custard. Be sure to fork it into the background so that it doesn't block X.

# Post-Installation

Now that you've installed custard, be sure to check out the configuration page for details on configuring custard.

To start custard, just execute the command in `~/.xinitrc`. If there is no display manager, then `startx` will  start custard.