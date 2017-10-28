## Enabling LUA support
LUA support comes as a plugin. It has to be manually loaded in the configuration file. Simply add it to the pre-load list:
```yaml
plugins: [lua]
```
This pre-load list is only read at service startup, so it has to be restarted after adding the line.

Once the lua plugin is loaded, every effect mentioned in the configuration file will attempt to load a matching LUA script. Therefore, lua script override regular plugins of the same name. Scripts are searched in keyledsd data directory, under `effects` sub-directory. This means the following paths, in order:
 * User's data path as defined by `$XDG_DATA_HOME`. Usually, `$HOME/.local/share/keyledsd/effects`
 * All directories in `$XDG_DATA_DIRS`.
 * System default directory, usually `/usr/share/keyledsd/effects`. This is where bundled scripts are installed.

The first lua script found is used. If none is found, the effect manager will move on to regular plugin loading process.

## Our first LUA effect
Let's start with the most simplistic lua script. Copy this into `$HOME/.local/share/keyledsd/effects/hello.lua`.
```lua
print('hello')
```
Now, for testing, in your [[configuration file]], let's create a profile that is always loaded and uses our script:

```yaml
plugins: [lua]
effects:
    blank:
        plugins:
            - effect: fill
              color: black
    dev-test:
        plugins:
            - effect: hello
profiles:
    __default__:
        effect: blank
    __overlay__:
        effect: dev-test
```
Let's start is and see whether it is loaded:
```console
$ killall keyledsd
$ keyledsd -vv
...
<I>dev-manager: selected profile <__default__>
<I>dev-manager: loaded plugin effect fill
<I>effect-service: hello: hello
<I>dev-manager: loaded plugin effect hello
...
```
It works! Keyleds finds our LUA effect and runs it. As we can see from the output, its code is run as part of the loading of the script. This lets it do any setup it needs, such as creating event handlers or starting animations.

## Playing with Lights
Let's modify our `hello.lua`:
```lua
-- Hello!

function hello(keyboard)
    keyboard.H = tocolor('green')
    wait(1)
    keyboard.E = tocolor('green')
    wait(1)
    keyboard.L = tocolor('red')
    wait(1)
    keyboard.L = tocolor('green')
    wait(1)
    keyboard.O = tocolor('green')
end

buffer = RenderTarget:new()
thread(hello, buffer)

function render(ms, target)
    target:blend(buffer)
end
```
Stop keyleds and restart it (effects are not auto-reloaded). Your keyboard should say hello to you! Let's examine what happens in more detail. This script is made of two main parts:
* An animation function, `hello`.
* Initialization code below.

The animation function should be pretty obvious:
* Assigning key names to the `keyboard` object changes that key to the specified color.
* Colors are built using the `tocolor` function (it accepts names or 4 numbers between 0 and 1 specifying RGBA values).
* The `wait` function waits for the specified amount of seconds. Values don't need to be integer.

The initialization code needs a bit more explanation. In order to display things, a LUA effect must have a `render` function. Keyleds calls it whenever it wants to refresh LED status. It receives the number of milliseconds elapsed since last call, and a buffer object to draw into, `target`. It is perfectly possible to draw into `target` directly, but it is often inconvenient. `render` is not allowed to wait, it must draw into `target` if it wants to, and return immediately.

So what we do is, we create our own local buffer, start an independent animation routine telling it to draw into that buffer. Now when keyleds calls `render`, all it has to do is update the target using our local buffer.

## More Drawing
Let's modify our `hello.lua`:
```lua

```
WIP