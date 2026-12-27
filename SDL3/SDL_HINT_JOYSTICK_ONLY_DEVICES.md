# SDL_HINT_JOYSTICK_ONLY_DEVICES

A variable containing a list of devices that should be listed as joysticks but not gamepads.

## Header File

Defined in [<SDL3/SDL_hints.h>](https://github.com/libsdl-org/SDL/blob/main/include/SDL3/SDL_hints.h)

## Syntax

```c
#define SDL_HINT_JOYSTICK_ONLY_DEVICES "SDL_JOYSTICK_ONLY_DEVICES"
```

## Remarks

This would include things like wheel shifters and so on that might show up
with USB Gamepad usage but shouldn't have a gamepad mapping.

This overrides any gamepad mappings this device would normally get.

The format of the string is a comma separated list of USB VID/PID pairs in
hexadecimal form, e.g.

`0xAAAA/0xBBBB,0xCCCC/0xDDDD`

The variable can also take the form of "@file", in which case the named
file will be loaded and interpreted as the value of the variable.

This hint can be set anytime.

## Version

This hint is available since SDL 3.6.0.

## See Also

- [SDL_HINT_JOYSTICK_ONLY_DEVICES_EXCLUDED](SDL_HINT_JOYSTICK_ONLY_DEVICES_EXCLUDED)

----
[CategoryAPI](CategoryAPI), [CategoryAPIMacro](CategoryAPIMacro), [CategoryHints](CategoryHints)

