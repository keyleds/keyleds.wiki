Userspace service for Logitech keyboards with per-key RGB LEDs.

This project supports all Logitech USB keyboards, on most keyboard layouts. The service is obviously only useful with those featuring per-key light control.

## Features

* Flexible per-application RGB settings with [[key groups|Key group]].
* Can react to window title changes, enabling switching [[profiles|Configuration file#profile]] based on current webpage in browser or open file extension in editors.
* Features improved animation plugins, with key group support:

    * [[Fixed colors|Fill plugin]].
    * [[Breathing effect|Breathe plugin]] (transparency-based).
    * [[Wave effect|Wave plugin]] (fully configurable, with transparency).
    * [[Stars effect|Stars plugin]] (number, color list and light duration configurable).
    * Keypress [[feedback effect|Feedback plugin]].

* Several plugins can be active at once, and [[composited|effect#compositing-plugins]] with alpha blending to build complex effects.
* Effects can be controlled through the [[DBus interface|DBus interface (scripting)]], if scripting is your thing.
* Systemd **session support**, detecting user switches so multiple users can use the service without them fighting over keyboard control.
* Supports **multi-keyboard** with different configuration per keyboard.

**And a few goodies:**
* **[[Command-line tool|keyledsctl]]** for your scripting needs and extended configuration (set game-mode keys, change report rate, see USB exchanges…).
* Optimized pure **[C library](https://github.com/spectras/keyleds/blob/master/libkeyleds/include/keyleds.h)**.
* **[[Python3 bindings|Python bindings]]** for the library.

Feedback, feature ideas, pull requests are [welcome](https://github.com/spectras/keyleds/issues)!