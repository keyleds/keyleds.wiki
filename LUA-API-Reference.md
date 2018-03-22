In this page:
* [LUA Environment](#lua-environment)
* [Keyleds API](#keyleds-api)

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
* **`keyleds.db`:** an instance of [`KeyDatabase`](#keydatabase).

## Keyleds API
### Globals
* **`fade(duration [, startcolor], endcolor)`:**<br>Create a temporary `fade` description, that can be assigned to a [`RenderTarget`](#rendertarget) key slot to trigger a transition. That transition will fade from `startcolor` to `endcolor` over `duration`seconds. If `startcolor` is missing, it is taken to be whatever color the key is when the transition starts.
* **`print(...)`:**<br>Write an arbitrary list of objects to keyleds' debugging output (as priority I, so it requires using `keyleds -vv` to see the output).
* **`thread(function[, ...])`:**<br>Start a new animation thread. The given `function` will run in the keyleds' rendering thread and be allowed to use `wait()`. This is mostly useful to write animations in a sequential way. Any additional arguments to `thread` are passed to the animation function.
* **`tocolor(string)`** or **`tocolor(red, green, blue[, alpha])`:**<br>Create a [color object](#rgbacolor) from the description. It may be either a string, in which case it will be parsed according to [[usual rules|color]], or numeric values between 0 and 1. Return the color, or `nil` on error.
* **`wait(duration)`:**<br>Suspend the calling function for `duration` seconds. Can only be used within functions started using `thread()`. The duration can be non-integer, but it must be positive (zero is allowed, and causes `wait` to do nothing).

### Key
Cannot be created. Used by `KeyDatabase`, `KeyGroup` and `onKeyEvent`.
* **`Key.index`**:The position of the key in both [`KeyDatabase`](#keydatabase) and [`RenderTarget`](#rendertarget).
* **`Key.keyCode`**: The key code, as seen with [evtest](http://manpages.ubuntu.com/manpages/precise/man1/evtest.1.html) utility.
* **`Key.name`**: User-readable name, coming either from the layout file or predefined names.
* **`Key.x0`**: Left bound of the key shape.
* **`Key.y0`**: top bound of the key shape.
* **`Key.x1`**: Right bound of the key shape.
* **`Key.y1`**: Bottom bound of the key shape.

### KeyDatabase
Cannot be created. One instance is pre-defined as `keyleds.db`. It behaves as a table of [`Key`](#key) objects. That is:
* **`#keyleds.db`** returns the total number of keys on the keyboard.
* **`keyleds.db[i]`** returns the `Key` object of key at index `i`. As with normal tables, if `i` is negative, it counts from the end of the database.

The `KeyDatabase` object also has the following methods:
* **`KeyDatabase:angle(a, b)`**:<br>Return the angle key `b` is, seen from `a`. For instance, if `b` is on the right side of `a`, that is `0`. If it's right above, that is `π/2`, etc.
* **`KeyDatabase:distance(a, b)`**:<br>Return the distance between two keys.
* **`KeyDatabase:findKeyCode(code)`**:<br>Lookup a linux event code in the database and return either the matching `Key` object or `nil` if connected keyboard does not have such a key.
* **`KeyDatabase:findName(name)`**:<br>Lookup a key name or glyph name in the database and return either the matching `Key` object or `nil` if connected keyboard does not have such a key.

### KeyGroup
Cannot be created. The table of defined `KeyGroup`s is predefined as `keyleds.groups`. It behaves as a table of [`Key`](#key) objects. Therefore if `g` is a `KeyGroup`, then:
* **`#g`** is the number of keys it holds.
* **`g[idx]`** is the key at index `idx`. As with normal tables, if `idx` is negative, it counts from the end of the group.

### RenderTarget
Behaves as a multi-keyed associative table. Therefore, if `t` is a `RenderTarget`, then:
* **`#t`** is the number of keys it holds (it is guaranteed to be the same as `#keyleds.db`).
* **`t[idx]`**, where `idx` is a number, refers to color of key at index `idx` within the buffer. Negative values are not supported.
* **`t[name]`**, where `name` is a string, refers to color of key with name `name` within the buffer. Useful mostly for hard-coded keys, for instance `t.F1 = tocolor("red")`. Note that this will fail with number keys, since they will be understood as `t[idx]` (see above).
* **`t[key]`**, where `key` is a [`Key`](#key) object, refers to color of that key.

When reading a key slot, it returns current color for that key. When writing to it, it accepts either:
* a [`RGBAColor`](#rgbacolor), in which case it copies the color into the buffer.
* or a [`fade()`](#globals) descriptor, in which case it stops a running animation on that key (if any) and starts a fade animation based on the description.

Writing a color to a key slot currently running an animation is undefined.

At last, `RenderTarget` has the following methods:
* **`RenderTarget:new()`**:<br>Create a new buffer and return it. The buffer is initially fully transparent.
* **`RenderTarget:blend(source)`**:<br>Blend `source` render target into this target. This uses [alpha compositing](https://en.wikipedia.org/wiki/Alpha_compositing), so that key colors with an alpha value of `1` are completely opaque and copied as is, while key colors with an alpha value of `0` are fully transparent and do not touch the target color at all.
* **`RenderTarget:fill(color)`**:<br>Fill the buffer with the given color.
* **`RenderTarget:multiply(source)`**:<br>Multiply `source` render target into this target. This is a plain multiplication of red, green and blue channels. Source's alpha channel is unused and target alpha channel is untouched.

### RGBAColor
Created through [`tocolor()`](#globals) global function. It is a regular table, with the following extra properties:
* It always has exactly 4 entries.
* If `c` is a color, then `c.red`, `c.green`, `c.blue` and `c.alpha` are aliases for `c[1]`, `c[2]`, `c[3]` and `c[4]` respectively.
* Color values must be in range *[0, 1]*.
* Colors can be compared for equality: if `a` and `b` are colors, then `a == b` is equivalent to `(a.red == b.red and a.green == b.green and a.blue == b.blue and a.alpha == b.alpha)`. Note those are exact equality comparisons with no epsilon.
* Colors can be added together: `a + b` is equivalent to `tocolor(a.red + b.alpha*b.red, a.green + b.alpha*b.green, a.blue + b.alpha*b.blue, a.alpha)`.
* Colors can be subtracted from one another: `a - b` is equivalent to `tocolor(a.red - b.alpha*b.red, a.green - b.alpha*b.green, a.blue - b.alpha*b.blue, a.alpha)`.
* Colors can be divided or multiplied by a number. The resulting color has all color components divided or multiplied by that number, except alpha channels which remains untouched.
