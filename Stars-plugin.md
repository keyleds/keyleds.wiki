# Stars plugin

This plugin implements a blinking stars animation within a group of keys.<br>
Stars turn on at random locations, using a random color from a configurable list, then slowly decay to transparency.

The animation has a transparent background, letting whatever is below show through unlit areas. If nothing is wanted behind, use the `fill` plugin with whatever background color you want.

## Sample configuration

    - plugin: stars
      group: some-key-group
      number: 20
      duration: 3000
      color0: white
      color1: yellow
      color2: beige

## Options

* **`group`**: the name of a key group to play the animation in. If missing, the animation will use the whole keyboard.
* **`number`**: the number of stars that should be seen at any given time.
* **`duration`**: how long a star takes to decay, in milliseconds. At the end of that duration, the spot it was lighting is fully transparent again and a new star spawns at a random location.
* **`colorN`**: where `N` starts with `0` and increments. The possible colors for a newly born star. If more than one is specified, the color is picked randomly within the list. On the other hand, if no color is specified, a random RGB color is picked.
