While running, keyledsd exposes a [DBus](https://en.wikipedia.org/wiki/D-Bus) interface, allowing external programs and scripts to manipulate it.

**⚠️ For custom animations, you want the [[LUA scripting guide|LUA-Introduction]] instead.⚠️**

* Go straight to [[interface documentation|DBus Interface (scripting)#exposed-interfaces]].
* Or see a few [[examples|DBus Interface (scripting)#dbus-send-examples]].

## Using the DBus interface
There are many APIs out there to connect to DBus, I will focus on those used for scripting: `dbus-send` cli tool and `pydbus` library for python.

### Using dbus-send

* Keyleds DBus interface lives on the session bus, target name `org.etherdream.KeyledsService`. 

Let's start with the most basic command: testing DBus connection to keyleds:
```bash
dbus-send --print-reply --session --dest=org.etherdream.KeyledsService / org.freedesktop.DBus.Peer.Ping
```
This sends a simple `Ping` message to the root object of keyleds. Leftmost arguments tell `dbus-send` we want to print result from our request, that we will use user session bus and that we want to talk to Keyleds. Interesting arguments are the two last ones:

* The `/` is the path to the object we want to talk to, inside the service. Here, the root object. It does nothing, but is a good target for testing.
* The `org.freedesktop.DBus.Peer.Ping` is the name of the method we want to call. Rightmost part is the actual name, everything before is the dot-path of an *interface*, that is a set of properties and methods revolving around one feature or concern.

Most DBus interactions consist of requests like this one. Some of them, link Ping above, take no argument. Others required additional data to work on. In this case, it comes after the method name. For instance, let's set a context value on the `/Service` object, using `setContextValue` request:
```console
$ dbus-send --session --dest=org.etherdream.KeyledsService /Service org.etherdream.keyleds.Service.setContextValue string:my-key string:foobar

# Let's see if it worked... note how we read a property
$ dbus-send --print-reply --session --dest=org.etherdream.KeyledsService /Service org.freedesktop.DBus.Properties.Get string:org.etherdream.keyleds.Service string:context
variant       array [
      dict entry(string "class" string "konsole")
      dict entry(string "instance" string "konsole")
      dict entry(string "my-key" string "foobar")
      dict entry(string "title" string "Konsole")
   ]
$
```
That's it for a primer. See the end of that page for more examples.

### Using pydbus

* Keyleds DBus interface lives on the session bus, target name `org.etherdream.KeyledsService`. 

So let's start with getting our python to test for keyleds service presence:
```pycon
>>> import pydbus
>>> service = pydbus.SessionBus().get('org.etherdream.KeyledsService', '/Service')
>>> service.Ping()
```
Let's see what's going on there:

* we load the `pydbus` module.
* Then we get a proxy to keyleds service, object at path `/Servce`.
* Lastly we invoke method `Ping()` on that interface. If it returns without saying anything, the call was successful (otherwise it would raise an exception).

Most DBus interactions consist of requests like this one. The workflow is always the same: get a reference to the object, then use it. For instance, let's set a context value on the `/Service` object, using `setContextValue` request:
```pycon
>>> import dbus
>>> import pydbus
>>> service = pydbus.SessionBus().get('org.etherdream.KeyledsService', '/Service')
>>> service.setContextValue('my-key', 'foobaz')
>>> print(service.context)
{'instance': 'konsole', 'class': 'konsole', 'title': 'Konsole', 'my-key': 'foobaz'}
```
That's it for a primer. See the end of that page for more examples.

## Exposed Interfaces
* Keyleds DBus interface lives on the session bus, target name `org.etherdream.KeyledsService`. 

### org.etherdream.keyleds.Service
This is the main interface to interact with keyleds. It is exposed on path `/Service` and has the following properties:

* **`configurationPath`** [ro, string]: full path to [[configuration file]].
* **`context`** [ro, dict<string, string>]: contents of the current context, as a dictionary of *key → value* strings. This is the same data that is printed on the log output in verbose mode. It is read-only, to set some context entries, use the `setContextValues` method below.
* **`active`** [rw, boolean]: whether the service is actively watching device events. This property is read-write, setting it to false disables device watching. That is, already active device will continue working, but plugging in new devices will not be detected until this property is set to *true* again.
* **`devices`** [ro, array<objpath>]: the list of currently enabled, supported devices. Each entry in this list is the DBus path to a `Device` endpoint exposing the `DeviceManager` interface (see below).
* **`plugins`** [ro, array<string>]: the list of loaded plugins, both static and dynamic.

Those methods are supported:

* **`setContextValues(dict<string, string>)`**: set some entries in the context. Calling this method merges passed *key → value* pairs with current context and immediately re-evaluates [[lookups|lookup]]. This allows setting custom values from external programs/scripts and matching them in profile rules. To remove a value, simply set it to the empty string.
* **`setContextValue(string, string)`**: convenience method setting a single *key → value* pair. Equivalent to calling `setContextValues` with that pair as the only element.
* **`sendGenericEvent(dict<string, string>)`**: send a notification to effect plugins. All currently running effects will receive the notification with a copy of the data and is free to act is it deems fit. Bundled plugins do not use this feature.
* **`sendKeyEvent(string, int)`**: simulate a key press. First parameter is the serial number of the device and second parameter is the key identifier, as reported by event device. A quick way to get the value for a key identifier is to run this command: `gcc -dM -E /usr/include/linux/input.h|awk '/KEY_/ {print $2,$3}'|column -t`. Alternatively, one can inspect the device's `keys` property through DBus.

### org.etherdream.keyleds.DeviceManager
This interface talks to a single device's manager. Each active device create a sub-directory within `/Device` to expose its interface. To get a list of available paths, read `Service`'s `devices` property. The device manager exposes the following properties:

* **`sysPath`** [ro, string]: the full path to the device's desription in `/sys` filesystem. Can be used to open the device with [libudev](https://www.freedesktop.org/software/systemd/man/libudev.html).
* **`serial`** [ro, string]: the serial number of the device. Uniquely identifies the device.
* **`devNode`** [ro, string]: the full path to raw device node used to communicate with the device.
* **`eventDevices`** [ro, array<string>]: a list of strings, each giving the full path to an event device that this device emits to. There can be more than one, for instance G410s have two event devices, one for regular keys and one for multimedia keys. The systems actually sees those as two independent keyboards.
* **`name`** [ro, string]: descriptive name of the device, eg: *"Gaming Keyboard G810"*
* **`model`** [ro, string]: product identifier uniquely identifying the device's features. Eg: *"c33000000000"* identifies a G410 keyboard.
* **`firmware`** [ro, string]: firmware version currently active on the device, eg: "U1v101.2.14".
* **`paused`** [rw, boolean]: whether the manager is allowed to play animations on the device. Writing *false* here disables animations until *true* is written. Note that switching user session automatically updates this value so that animations are disabled while the device is used by another user. This allows his own service to take over.
* **`keys`** [ro, array<keyinfo>]: the list of all keys on this device. Each key is represented by a structure with the following items:
    - Key identifier (as used by the raw event device, suitable for `sendKeyEvent`).
    - Key name (eg: "A", "SEMICOLON" or "LIGHT").
    - Key bounds in unspecified units. Coordinate (0, 0) is at top left of the keyboard.

The DeviceManager interface has no method.

## DBus-send Examples
### Getting the list of loaded plugins
```console
$ dbus-send --print-reply --session --dest=org.etherdream.KeyledsService /Service org.freedesktop.DBus.Properties.Get string:org.etherdream.keyleds.Service string:plugins
variant       array [
      string "breathe"
      string "feedback"
      string "fill"
      string "wave"
      string "stars"
   ]
```

## PyDBus Examples
### Setting up pydbus
Though it's not usually installed, its main dependency is, which makes it tricky to install correctly. Here is how to setup a [virtualenv](https://virtualenv.pypa.io/en/stable/) for pydbus:
```
$ virtualenv -p python3 --system-site-packages env
$ . env/bin/activate
(env)$ pip install pydbus
```
The key is the `--system-site-packages`, that ensures its dependency is visible from the created environment. This is required as it cannot be installed from `pip`.

### Getting the list of loaded plugins
```pycon
>>> import pydbus
>>> service = pydbus.SessionBus().get('org.etherdream.KeyledsService', '/Service')
>>> service.plugins
['breathe', 'feedback', 'fill', 'wave', 'stars']
```

### Listing the serial of connected devices
```pycon
>>> import pydbus
>>> service = pydbus.SessionBus().get('org.etherdream.KeyledsService', '/Service')
>>> devices = [pydbus.SessionBus().get('org.etherdream.KeyledsService', objpath)
               for objpath in service.devices]
>>> [device.serial for device in devices]
['086D345E1263', '085335581326']
```

### Simulating a keypress on backspace key of first device
```pycon
>>> import pydbus
>>> service = pydbus.SessionBus().get('org.etherdream.KeyledsService', '/Service')
>>> device = pydbus.SessionBus().get('org.etherdream.KeyledsService', service.devices[0])
>>> key_dictionary = dict((key[1], key[0]) for key in device.keys)
>>> service.sendKeyEvent(device.serial, key_dictionary['BACKSPACE'])
```
