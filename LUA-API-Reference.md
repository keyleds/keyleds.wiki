In this page:
* [[LUA Environment|LUA API Reference#lua-environment]]
* [[Keyleds API|LUA API Reference#keyleds-api]]

## LUA environment
Keyleds normally uses **luajit** engine, which implements LUA 5.1 with some newer features.

Each script gets an isolated LUA environment, created when the script is enabled for the first time and destroyed when either the keyboard is disconnected, the configuration is reloaded or keyleds exits. If more than one keyboard is connected, one copy per keyboard will be spawned, and they cannot communicate with each other *(this could be added in the future if someone shows interest)*.

The environment in which scripts run does not include all of LUA standard libraries, for three reasons:
* Functions that may block would freeze keyleds, and are therefore disabled.
* Scripts are intended to be shared between users without security concerns. To limit the impact of malicious scripts, all functions that break out of LUA interpreter are disabled. This includes packages `io`, `os` and `package`, as well as `dofile`, `module`, `require` and the `load*` family of functions.
* Lastly, the `debug` package is disabled to prevent circumventing those restrictions. For debugging your own script, you may enable it again by adding `debug: yes` to your script settings in the configuration file. This is for debugging only, do not distribute scripts that rely on this.

Also, LUA scripts are run directly in keyleds's threads: `render` runs in the rendering thread, as do all animations started with `thread()`. All other code runs in the main keyleds thread (synchronization is handled by keyleds automatically). This means LUA scripts should avoid expensive computations, especially in `render`, which is time-critical. If your script needs heavy computation, it should probably go native, using the C++ API.

Lastly, in addition to the keyleds API detailed below, some information about the system is injected in `keyleds` module:
* **`keyleds.deviceName`:** name of the keyboard the script is attached to, as defined in the configuration file.
* **`keyleds.deviceModel`:** model string of the keyboard the script is attached to. Typically, the USB product id, which uniquely identifier a specific keyboard model.
* **`keyleds.deviceSerial`:** serial number of the keyboard the script is attached to. Uniquely identifies the device.
* **`keyleds.config`:** a table containing the effect configuration, from the configuration file.
* **`keyleds.groups`:** a table containing all [[key groups|key group]] defined in the configuration file.
* **`keyleds.db`:** an instance of **[[KeyDatabase|LUA API Reference#keydatabase]]**.

## Keyleds API
*work in progress*

### Globals
* **`fade(duration [, startcolor], endcolor)`:**<br>Create a temporary `fade` description, that can be assigned to a [RenderTarget](#rendertarget) key slot to trigger a transition. That transition will fade from `startcolor` to ̀endcolor` over `duration`seconds. If `startcolor` is missing, it is taken to be whatever color the key is when the transition starts.
* **`print(...)`:**<br>Write an arbitrary list of objects to keyleds' debugging output (as priority I, so it requires using `keyleds -vv` to see the output).
* **`thread(function[, ...])`:**<br>Start a new animation thread. The given `function` will run in the keyleds' rendering thread and be allowed to use `wait()`. This is mostly useful to write animations in a sequential way. Any additional arguments to `thread` are passed to the animation function.
* **`tocolor(string)`** or **`tocolor(red, green, blue[, alpha])`:**<br>Create a color object from the description. It may be either a string, in which case it will be parsed according to [[usual rules|color]], or numeric values between 0 and 1. Return the color, or `nil` on error.
* **`wait(duration)`:**<br>Suspend the calling function for `duration` seconds. Can only be used within functions started using `thread()`. The duration can be non-integer, but it must be positive (zero is allowed, and causes `wait` to do nothing).

### Key
Cannot be created. Used by `KeyDatabase`, `KeyGroup` and `onKeyEvent`.

### KeyDatabase
Cannot be created. One instance is pre-defined as `keyleds.db`.

### KeyGroup
Cannot be created. The table of defined keygroups is pre-defined as `keyleds.groups`.

### RenderTarget
* **`RenderTarget:new()`**:<br>Create a new buffer and return it. The buffer is initially fully transparent.
* **`RenderTarget:blend(source)`**:<br>Blend `source` render target into this target. This uses [alpha compositing](https://en.wikipedia.org/wiki/Alpha_compositing), so that key colors with an alpha value of `1` are completely opaque and copied as is, while key colors with an alpha value of `0` are fully transparent and do not touch the target color at all.

### RGBAColor
Created through `tocolor()` global function.
