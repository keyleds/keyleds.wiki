Keyleds features an embedded LUA interpreter to write custom animations.

We will write a simple one together in this guide.

## Enabling LUA support
LUA support comes as a plugin. It has to be manually loaded in the configuration file. Simply add it at the top, in the pre-load list:
```yaml
plugins: [lua]
```
This pre-load list is only read at service startup, so keyleds has to be restarted after adding the line.

Once the LUA plugin is loaded, it wil attempt to load effects mentioned in the configuration file as LUA scripts. Therefore, LUA scripts override regular plugins of the same name. Scripts are searched in keyledsd data directory, under `effects` sub-directory. This means the following paths, in order:
 * User's data path as defined by `$XDG_DATA_HOME`. Usually, `$HOME/.local/share/keyledsd/effects`
 * All directories in `$XDG_DATA_DIRS`.
 * System default directory, usually `/usr/share/keyledsd/effects`. This is where bundled scripts are installed.

The first script found matching effect's name is used. If no LUA script is found, the effect manager will move on to regular plugin loading process.

## Our first LUA effect
Let's start with the most simplistic LUA script. Copy this into `$HOME/.local/share/keyledsd/effects/hello.lua`.
```lua
print('hello')
```
Now, for testing, in your [[configuration file]], let's create a profile that is always loaded and uses our script. Here is a working, albeit simple configuration file for our tests:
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
Let's start keyleds and see whether our script is loaded:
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
* Colors are built using the **[[tocolor|LUA API Reference#tocolor]]** function (it accepts names or 4 numbers between 0 and 1 specifying RGBA values).
* The **[[wait|LUA API Reference#wait]]** function waits for the specified amount of seconds. Values don't need to be integer.

The initialization code needs a bit more explanation. In order to display things, a LUA effect must have a `render` function. Keyleds calls it whenever it wants to refresh LED status. It receives the number of milliseconds elapsed since last call, and a buffer object to draw into, `target`. It is perfectly possible to draw into `target` directly, but it is often inconvenient. `render` is not allowed to wait, it must draw into `target` if it wants to, and return immediately.

So what we do is, we create our own local buffer, start an independent animation routine with **[[thread function|LUA API Reference#thread]]**, telling it to draw into that buffer. Now when keyleds calls our `render`, all it has to do is update the target by [[blending|LUA API Reference#blend]] our local buffer into it.

## More Drawing
Let's modify our `hello.lua`:
```lua
function hello(keyboard, color, delay)
    local transparent = tocolor(0, 0, 0, 0)

    while true do
        for i=1,#keyleds.db do
            local key = keyleds.db[i]
            print("I am ", color, " walker, on key ", key)
            keyboard[key] = color
            wait(delay)
            keyboard[key] = transparent
        end
    end
end

keyboard = RenderTarget:new()
thread(hello, keyboard, tocolor('red'), 0.5)
thread(hello, keyboard, tocolor('green'), 0.7)
thread(hello, keyboard, tocolor('blue'), 0.9)
function render(ms, target) target:blend(keyboard) end
```
Again, restart keyleds to reload the effect. You should now have three lights wandering around your keyboard at different speeds, and plenty output on the console to illustrate some concepts. What's new since previous example?
* We use the `keyleds.db` object. This is a keyleds-provided, read-only object that describes all keys on the keyboard. Keys are in no special order, and they can be accessed by their index.
* Each key is a read-only object that tells the name of the key, its identifier and its physical location on the keyboard.
* It is possible to use a key object to index the keyboard buffer. In fact, it is the preferred way.
* We start three different, co-existing instances of the animation, passing it extra parameters. This is a very powerful technique, allowing fire-and-forget triggering of multiple animations in event handlers. 

# Reacting to events
For now, keyleds exposes three different types of events to LUA effects:
* Key presses (from current keyboard).
* Generic events, sent through [[DBus|DBus Interface (scripting)]].
* Context changes, for instance the user switching active windows. They are seldom used, since keyleds automatically swaps effects in and out depending on configured profiles.

Receiving events is as simple as defining a function for the relevant event:
```lua
buffer = RenderTarget:new()
color = tocolor("green")

function onKeyEvent(key, isPress)
    buffer[key] = fade(2, color)
end

function onGenericEvent(data)
    if data.effect ~= "hello" then return end
    newcolor = tocolor(data.color)
    if newcolor then color = newcolor end
end

function onContextChange(context)
    -- we do not use it in this example
end

function render(ms, target) target:blend(buffer) end
```
In this effect, we don't use the **[[thread|LUA API Reference#thread]]**-based animation system. Rather, whenever a key is pressed, we update the buffer. Noticed also the new **[[fade|LUA API Reference#fade]]** function? It is used to set key color, but it will gradually fade key color over the specified duration.

So this effect, everytime a key is pressed, will slowly turn it to green over 2 seconds. After some typing the whole keyboard will be green, which is not that fancy. Type this command in another terminal:
```console
dbus-send --print-reply  --session --dest=org.etherdream.KeyledsService /Service org.etherdream.keyleds.Service.sendGenericEvent dict:string:string:"effect","hello","color","red"
```
Shazam! All of a sudden, keys run red instead of green. This commands sends a generic event to all running effects, with given data. Here, the event has two data entries: `effect`, which is set to `hello` and `color`, which is set to `red`. Our `onGenericEvent` handler receives the event, and updates the `color` variable with given color.

***

That should be enough to get you going. For more, see the [[API reference|LUA API reference]], or look at bundled [example LUA effects](https://github.com/spectras/keyleds/tree/master/keyledsd/effects).
