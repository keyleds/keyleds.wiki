This plugin implements a breathing effect within a [[key group]].<br>
The target key group goes from the specified [[color]] to full transparent and back to the specified color.

The animation has a transparent background. If nothing is wanted behind, use the [[fill plugin]] with whatever background color you want. Black is usually a good default choice behind a breathing effect.

## Sample configuration

    - plugin: breathe
      group: some-key-group
      period: 4000
      color: green

## Options

* **`group`**: the name of a [[key group]] to play the animation in. If missing, the animation will use the whole keyboard.
* **`period`**: how long the breathing takes, in milliseconds.
* **`color`**: the [[color]] of the affected keys at the beginning and end of the breathing. May be translucide. If omitted, defaults to fully transparent, therefore the breathe plugin has no effect.
