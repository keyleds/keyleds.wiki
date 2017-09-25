This plugin implements a keyboard-wide feedback effect.<br>
When the keys are pressed or released by the user, they turn on in the specified [[color]], then slowly fade back to transparent.

The animation has a transparent background, so it can be stacked on top of other plugins. If nothing is wanted behind, use the [[fill plugin]] with whatever background color you want.

## Sample configuration
```yaml
- plugin: feedback
  duration: 4000
  color: ff3f3f
```

## Options

* **`duration`**: how long the keys take to fade out to complete transparency, in milliseconds.
* **`color`**: the [[color]] of pressed keys at the beginning of the effect. May be translucide. If omitted, defaults to fully opaque white.
