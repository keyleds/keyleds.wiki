Advanced animation service for Logitech keyboards with per-key RGB LEDs.

This project supports all Logitech USB RGB keyboards, on all layouts.

Official [[packages|installing]] available for Ubuntu, OpenSUSE, Fedora and ArchLinux.

## Features

* Flexible **per-application** RGB settings with **[[key groups|Key group]]**.
* Reacts to **window title** changes. Eg it can switch [[profiles|Configuration file#profile]] based on current webpage in browser or open file extension in editors.
* Improved **animations**. Check them out in menu on the right **➡**
* **Create your own effects in [[LUA|lua introduction]]**.
* Several plugins can be active at once, and **[[composited|effect#compositing-plugins]]** to build complex effects.
* Effects can be controlled through the **[[DBus interface|DBus interface (scripting)]]**, if scripting is your thing.
* Supports **multi-keyboard** with per-keyboard configuration.

**And a few goodies:**
* **[[Command-line tool|keyledsctl]]** for your scripting needs and extended configuration (set game-mode keys, change report rate, see USB exchanges…).
* Optimized pure **[C library](https://github.com/spectras/keyleds/blob/master/libkeyleds/include/keyleds.h)**.
* **[[Python3 bindings|Python bindings]]** for the library.

Feedback, feature ideas, pull requests are [welcome](https://github.com/spectras/keyleds/issues)!