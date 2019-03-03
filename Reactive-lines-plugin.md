Responds to keypresses.<br>
When keys are pressed, play a horizontal swiping animation.

The animation should be stacked on top of other plugins, so either:
 * put it at the bottom of the effect list you want it applied to.
 * or put in in the special `__overlay__` [[profile|Configuration File#profiles]], that is automatically appended to all other effects.

*This effect requires LUA support.*
## Sample configuration
```yaml
effects:
    fancy-feedback:
        plugins:
           - effect: reactive-hlines
              color: white
              speed: 0.025
              fadeTime: 0.5
profiles:
    __overlay__:
        effects: [fancy-feedback]
```

## Options
After a key is pressed, keys on both side will flash then slowly go back to normal. The effect propagates until it reaches the sides of the keyboard.

* **`color`**: the [[color]] keys flash to. May be translucide. If omitted, defaults to fully opaque white.
* **`speed`**: the speed at which the effect propagates. The effect propagates to next key every `speed` seconds.
* **`fadeTime`**: how long it takes, in seconds for keys to turn back to normal.

## Limitations

* The list of keys in a line is hardcoded and might not suit your keyboard layout (especially media keys). You can customize this by copying the distributed `reactive-hline.lua` script into `$HOME/.local/share/keyledsd/effects/` and editing the list at the top of the script.
* Some keys such as `fn` do not send events. Those keys therefore cannot trigger feedback.
* Special keys such as G-keys show up as aliases for other keys and might trigger feedback on the wrong key. This can certainly be solved, but I don't have that kind of hardware to test. If you have such device and are open to helping with this, please [open a ticket](https://github.com/spectras/keyleds/issues).
