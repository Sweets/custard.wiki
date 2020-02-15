custard requires 4 major dependencies to be compiled, which may be split across multiple packages depending on your distribution or operating system. Below is a list of packages custard requires to be installed for a given operating system (or distribution in the case of Linux). If yours is not shown here, feel free to open an issue with your OS or distribution, and it will be looked into (providing package names helps as well).

# Linux

|Distribution|Packages|
|-|-|
|Arch Linux  |`libxcb xcb-util xcb-util-wm`                           |
|Debian Linux|`xcb libxcb-ewmh-dev libxcb-icccm4-dev libxcb-util0-dev libxcb-randr0-dev libpcre3-dev`|
|Gentoo Linux|`x11-libs/libxcb x11-libs/xcb-util x11-libs/xcb-util-wm`|
|KISS Linux|`pcre xcb-util xcb-util-wm`|
|Void Linux  |`libxcb-devel xcb-util-devel xcb-util-wm-devel pcre-devel`|

# OpenBSD

`xcb` in ports provides all of the required dependencies. This can be found at `/usr/ports/x11/xcb`, assuming ports is installed.