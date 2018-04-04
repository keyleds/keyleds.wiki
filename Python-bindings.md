Python3 bindings are incomplete, but should be workable. They interact with the keyboard directly, using the included C library. That means that, though they will work fine with the service running, changing led state is pointless as the service will change them back immediately. If you want to interact with the service in python, use the [[DBus interface|DBus interface (scripting)]] instead.

To use the bindings, simply build the project and copy `pykeyleds.so` into your python project. It is purposefully not included in prepackaged distributions, to avoid additional dependencies. This is not set in stone though, if there is interest in a packaged version, please open a ticket.

Here is a sample session using most features:
```python
>>> import pykeyleds
>>> dev = pykeyleds.Device('/dev/hidraw1', 1)
>>> dev.name
'Gaming Keyboard G410'
>>> dev.type
'keyboard'
>>> dev.protocol
4
>>> dev.version
DeviceVersion(model=c33000000000, serial=35344708, transport=8, protocols=(
    DeviceProtocol(0, product=0xc330, version='U1 v101.2.14', active=True),
    DeviceProtocol(1, product=0xaabc, version='BOTv114.0.7', active=False)
))

>>> dev.features
(1, 3, 17698, 5, 7680, 17728, 7856, 32864, 193, 6145, 6146, 32896, 32880, 6177)

>>> dev.leds
{'modes': KeyBlock('modes', 0x40, nb_keys=2, color=Color(255, 255, 255)),
 'keys': KeyBlock('keys', 0x01, nb_keys=105, color=Color(255, 255, 255))}

>>> dev.leds['keys'].get_all()
(KeyColor(KEY_A, id=4, Color(0, 205, 255),
 KeyColor(KEY_B, id=5, Color(0, 205, 255),
 ...
 KeyColor(KEY_RALT, id=230, Color(0, 205, 255),
 KeyColor(KEY_RMETA, id=231, Color(0, 205, 255))

>>> dev.leds['keys'].set_all_keys(pykeyleds.Color(63, 191, 127))
>>> dev.commit_leds()
```

All properties are read once at first access and cached. On the other hand, methods in the form `get_*` query the device at every invocation.
