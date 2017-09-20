The command-line tool and the service are compatible: You may use the command line tool even when the service is in control of the keyboard. Note however that setting key lights is useless then as the service will restore them right away.

## Listing connected, supported devices:

```console
$ keyledsctl list
/dev/hidraw1 046d:c330 [111111111111]
```
The number in square brackets is the USB serial number of the device.

## Querying device information:
```console
$ keyledsctl info
Name:           Gaming Keyboard G410
Type:           keyboard
Model:          c33000000000
Serial:         xxxxxxxx
Firmware[c330]: application U1  v1.002 r20 [active]
Firmware[aabc]: bootloader BOT v14.000 r7
Known features: feature version gamemode name reportrate leds led-effects
Report rates:   [1ms] 2ms 4ms 8ms
LED block[01]:  105 keys, max_rgb(255, 255, 255)
LED block[40]:    2 keys, max_rgb(255, 255, 255)
```

## Setting LED state
This subcommand takes a list of directives in the form `key=color` and applies them in order. Keys can be either their name, their number or the special keyword `all`:

```console
$ keyledsctl set-leds all=yellow enter=green f1=ff00cd f2=ff00cd
```
This would set all keys to be yellow, except `enter`, `F1` and `F2`, which would be green and pink respectively. See the [[color]] page for recognized color specifications.

For non-standard keys, a key block can be set with `-b`. It applies for all subsequent directives. For instance, this sets LED-enable key to red, Gamemode-enable key to blue and key “1” to yellow.

```console
$ keyledsctl set-leds -b modes 1=red 2=blue -b keys 1=yellow
```
Known key blocks are: `keys`, ̀media`, `gkeys`, `logo` and `modes`.

Lastly, while special key blocks just use the key number, keys in the `keys` block are looked up in a keycode translation table. This means “1” is recognized as key “1” (actual numeric value 0x02). To force a numeric code, either prepend it with a 0 (`01=yellow`) or use hexadecimal (`x1=yellow`).

## Getting LED state:
```console
$ keyledsctl get-leds
A=#00dcff
B=#00dcff
...
RALT=#00dcff
RMETA=#00dcff
```
Each key is output on a single line. The format is the same that is used by `set-leds`, making it possible to save/restore LED status this way:
```console
# Saving a block of leds, such as keys, modes, gkeys...
$ keyledsctl get-leds -b keys > savedkeys.txt
# Restoring the block of leds
$ xargs <savedkeys.txt keyledsctl set-leds -b keys
```
## Setting blocked keys when game mode is enabled

```console
$ keyledsctl gamemode lmeta rmeta compose
```
To clear the list, simply invoke the command with no key.

## Dealing with multiple devices
Either device path or USB serial can be used:

```console
$ keyledsctl list
/dev/hidraw1 046d:c330 [111111111111]
/dev/hidraw5 046d:c330 [222222222222]
/dev/hidraw7 046d:c330 [333333333333]
$ keyledsctl set-leds -d /dev/hidraw1 all=red
$ keyledsctl set-leds -d 222222222222 all=green
$ export KEYLEDS_DEVICE=333333333333
$ keyledsctl set-leds all=blue
```

This sequence sets the three attached keyboards to turn all red, all green and all blue respectively. Note that if both and environment variable and a command-line option are specified, the command-line option takes precedence.
