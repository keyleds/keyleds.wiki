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
**`fade(duration [, startcolor], endcolor)`**
**`print(...)`**
**`thread(function[, ...])`**
**`tocolor(string)`** or **`tocolor(red, green, blue[, alpha])`**
**`wait(duration)`**

### Key
### KeyDatabase
### KeyGroup
### RenderTarget
### RGBAColor
