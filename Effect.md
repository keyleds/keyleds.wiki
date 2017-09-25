An effect is a set of plugins, configured and glued together in a specific order.

## Creating Effects
Effects are created by adding them to the `effects` dictionary, at the root of the [[configuration file]]. They consist of a mapping of an effect name to:
* Effect-specific [[key groups|key group]].
* A plugin list.

Here is a simple effect definition, inefficiently making all keyboard blue except vowels:
```yaml
    learn:
        groups:
            vowels: [a, e, i, o, u, y]
        plugins:
            - plugin: fill
              color: darkblue
            - plugin: fill
              vowels: green
```        

Key groups are detailed in great lengths in their own page. It suffices here to remember that when an effect uses a key group, it is first looked up in its effect-specific group mapping, then in the global mapping.

The plugin list defines which plugins this effect uses, and how they are configured. Each entry of the list loads and configures one plugin with a mapping of key → value settings. The special key `plugin` being the name of the plugin. Thus the general form of plugin configuration:
```yaml
- plugin: plugin-name
  setting: value
  othersetting: value
  ...
```
Refer to each plugin's documentation for the details of what settings they accept and how they use them.

When the list has more than one plugin, they are all loaded and composited.

## Compositing Plugins
What's better than one plugin? Many plugins! Compositing enable the creation of complex, layered effects, by using the basic effect plugins as primitives and combining them. This requires understanding keyleds's rendering model.

### Rendering Model
For each supported keyboard connected and initialized, keyleds creates a virtual keyboard, called a **render target**. That render target holds not only color information (red, green and blue values), but also an alpha channel (transparency information). Under the hood keyleds internals and all plugins work on that render target and not on the actual keyboard.

Several times per second, every time it needs to refresh LED status, keyleds goes through active plugins and lets them draw their current state. At this point, the plugins have two possibilities:
* Either they directly access the render target. This enables them to see what previous plugins have drawn and directly update the target. Think: filter plugin.
* Or they have their own private render target, independent of the main one, and they ask keyleds to merge drawn states. Keyleds uses [alpha blending](https://en.wikipedia.org/wiki/Alpha_compositing) to merge. This means that the plugin can mark keys in its private render target as transparent, half-transparent or fully opaque and keyleds will update drawn state accordingly. This is what most plugins use.

Lastly, once every plugin has the opportunity to contribute, keyleds serializes the render target and sends the data to the actual keyboard to be displayed.

### Alpha Blending
*Skip if you are familiar with alpha blending.*

Since almost all plugins use alpha blending, here is a brief primer. The idea of alpha blending is that in addition to actual color, every pixel (every key for us) is tagged with transparency information. That information is then used in a formula to compute the “seen” color from having this pixel's color in front of another color. For instance, assuming a gray background, then a pure red foreground would result in:
* pure red color if fully opaque: the red color completely hides the gray background.
* gray color if fully transparent: we see the background through it.
* gray with red tint if partially opaque, the strength of that tint depending on actual alpha value.

The exact formula for blending colors _A (R<sub>a</sub>, G<sub>a</sub>, B<sub>a</sub>, α<sub>a</sub>)_ and _B (R<sub>b</sub>, G<sub>b</sub>, B<sub>b</sub>, α<sub>b</sub>)_ is:<br>
&nbsp;![](http://chart.apis.google.com/chart?cht=tx&chl=\begin{array}{lcl}f_R(R_a,%20R_b)=(1-\alpha_b)\times%20R_a%2b\alpha_b\times%20R_b\\\\f_G(G_a,%20G_b)=(1-\alpha_b)\times%20G_a%2b\alpha_b\times%20G_b\\\\f_B(B_a,%20B_b)=(1-\alpha_b)\times%20B_a%2b\alpha_b\times%20B_b\end{array})

Notice how the formula only uses the alpha value of α<sub>b</sub> and not α<sub>a</sub>? This is why the order of plugins in an effect matters. Remember: plugins in the effect go from bottom to top.

*As a sidenote, since this can be computationally intensive, keyleds uses an SSE2-optimized routine when available.*

### Composition Examples
(todo)
