Whack-a-mole game effect.

If you have default keyledsd configuration, you should be able to play right now!

Moles appear on the keyboard. Whack them before they disappear. The F1-F12 keys show how well you're doing. When they turn all red, the game is over. You can see your score in service logs, if running with `-vv` or higher verbosity.

*This effect requires LUA support.*

## Sample configuration
```yaml
effects:
    whack-a-mole:
        groups:
            game: [grave, 1, 2, 3, 4, 5, 6, 7, 8, 9, 0, minus, equal,
                   q, w, e, r, t, y, u, i, o, p, lbrace, rbrace,
                   a, s, d, f, g, h, j, k, l, semicolon, apostrophe, backslash,
                   z, x, c, v, b, n, m, comma, dot, slash,
                   lmeta, lalt, space, ralt, rmeta]
        plugins:
            - effect: fill
              color: black
            - effect: whack-a-mole
              group: game
              endColor: red
```

## Options

* **`group`**: which [[key group]] the game is playable on.
* **`startColor`**: initial color moles appear in.
* **`endColor`**: color moles turn to. When they reach that color, it's too late!

**Have fun!**

In shipped configuration, the game will start every time current window has the word "mole" in it. It must be a distinct word, eg: "molecule" won't work.
