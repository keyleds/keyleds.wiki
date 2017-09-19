This plugin implements a wave effect within a [[key group]].<br>
The target key group display a moving color wave shifting through a predefined [[color]] list.

If no key group is specified and all colors are fully opaque, then using the [[fill plugin]] before this one is not needed.

## Sample configuration

Display a diagonal wave effect cycling through the color wheel over 4 seconds:

    - plugin: wave
      group: some-key-group
      period: 4000
      length: 2000
      direction: 240
      color0: red
      color1: magenta
      color2: blue
      color3: cyan
      color4: green
      color5: yellow

## Options

* **`group`**: the name of a [[key group]] to play the animation in. If missing, the animation uses the whole keyboard.
* **`period`**: how long it takes the wave to advance its full length, in milliseconds. For instance, if key `A` is red right now and `period` is 4000, then it will be red again in 4 seconds. So the higher this value is, the slower the wave moves.
* **`length`**: the width of the wave, in 1000th of keyboard width. For instance, if `length` is 500 and the left-most key of the keyboard is red, then keys at the exact middle of the keyboard are red too. On the other hand, if `length` is 2000, only half of the configured colors are visible at any given time. Another way to see it is, the lower `length` is, the more packed the wave looks. The higher, the more spread out.
* **`direction`**: the direction the wave moves towards. Given as an angle in degrees: 0 towards the top, 90 towards the right, 180 towards the bottom, 270 towards the left. Intermediate values for diagonals.
* **`colorN`**: with `N` starting at 0. The list of [[colors|color]] to cycle through. Transparency is supported, for instance the list `ff000000, ff0000ff` displays a red wave going from fully opaque to fully transparent.

## Random ideas

Do try playing with transparency and repeating colors. For instance, the following configuration makes a sweeping effect, a single green bar crosses the screen every four seconds.

    - plugin: wave
      period: 4000
      length: 6000
      direction: 255
      color0: 00ff00ff
      color1: 00ff0000
      color2: 00ff0000
      color3: 00ff0000
      color4: 00ff0000
      color5: 00ff0000
      color6: 00ff0000
      color7: 00ff0000

