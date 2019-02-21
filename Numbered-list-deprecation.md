You are probably here because you encountered this message when upgrading to keyleds v0.9:
```
numbered lists are deprecated, please check https://github.com/spectras/keyleds/wiki/Numbered-list-deprecation
```

It means in you still have numbered list in your configuration file. You should update them to use the new list format. For instance if you had:
```yaml
old-format:
    color0: red
    color1: green
    color2: blue
```
You have to replace it with either of those formats:
```yaml
new-format-option-1:
    colors:
      - red
      - green
      - blue
```
or
```yaml
new-format-option-2:
    colors: [red, green, blue]
```
