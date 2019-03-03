This effect dims the keyboard when not typing.<br>

It will only dim effects that come **before** it, so either:
 * put it at the bottom of the effect list you want it applied to.
 * or put in in the special `__overlay__` [profile](https://github.com/spectras/keyleds/wiki/Configuration-File#profiles), that is automatically appended to all other effects.

## Sample configuration
```yaml
effects:
    inactive-dim:
        plugins:
          - effect: idle-dim
            color: 000000a0
            delay: 60
            fadein: 300
            fadeout: 5000

profiles:
    __overlay__:
        effects: [inactive-dim]
```

## Options

* **`color`**: the [[color]] of the affected keys when dimming is active. Typically you want a translucent color. If omitted, the default value is `000000a0`, that is: it dims towards black, about 60%.
* **`delay`**: the time in seconds of keyboard inactivity that triggers dimming. Defaults to 60 seconds.
* **`fadein`** the time in milliseconds it takes to go back to normal on keypress. Defaults to 300ms.
* **`fadeout`** the time in milliseconds it takes for dimming animation fully dim the keyboard after `delay` expires. Defauts to 5000ms.
