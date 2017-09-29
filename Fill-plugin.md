This plugin implements fixed [[colors|color]] by [[key group]].<br>
It also has the ability to fill all the keyboard with a base color, providing a background for other effects.

## Sample configuration

Turn `arrows` key group green and `function` key group full yellow. This assumes those key group are defined in other part of the configuration file:
```yaml
- plugin: fill
  arrows: green
  functions: yellow
```
Turn the whole keyboard black (useful as first effect in a list, if next effects don't paint all keys:
```yaml
-  plugin: fill
   color: black
```
## Options

* **`color`**: if present, this color will be applied to all keys, before applying group-specific colors. This allows creating a background.
* **`<group name>`**: each of those line must name one [[key group]]. That key group will be applied the given [[color]].

**This plugin does not support transparent color specifications**. Yet.
